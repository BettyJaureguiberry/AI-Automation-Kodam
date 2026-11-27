[readme_proyecto_final_kodama_fan_store.md](https://github.com/user-attachments/files/35490438/readme_proyecto_final_kodama_fan_store.md)
# Asistente Inteligente con RAG para Kodama Fan Store (n8n + Gemini)

Sistema de automatización conversacional y derivación operativa desarrollado en **n8n** para **Kodama Fan Store** (Diagonal Brown 1424, Adrogué, Provincia de Buenos Aires). El flujo combina múltiples canales de entrada, recuperación de información contextualizada mediante **RAG (Retrieval-Augmented Generation)**, toma de decisiones estructurada con un **AI Agent** y registro automático de derivaciones humanas en **Google Sheets**.

---

## 1. Caso de Negocio y Análisis de ROI

### Proceso manual automatizado
**Kodama Fan Store** reúne tienda de manga y cultura pop/anime, *konbini*, cafetería, platos especiales de cocina asiática según el día de la semana, tragos de autor y venta de insumos gastronómicos/sushi para locales.

De forma manual, el equipo del local recibe consultas repetitivas por canales digitales sobre:
* Días y horarios de apertura (y excepciones en feriados).
* Menú diario, cafetería, promos, combos de mate, tragos y platos especiales del día.
* Precios de referencia de insumos gastronómicos (*Kodama Konbini*).
* Disponibilidad y stock de tomos de manga o mercadería específica.

Responder manualmente estas consultas interrumpe la atención en mostrador y cocina, genera demoras en horarios pico y expone al equipo a errores al consultar listas de precios extensas.

### Cuantificación del ahorro y retorno de inversión (ROI)
Para estimar el impacto operativo se toman supuestos conservadores de operación semanal en el local:

| Métrica / Supuesto | Valor estimado | Detalle |
| :--- | :--- | :--- |
| **Volumen de consultas semanales** | 140 consultas/semana | ~20 consultas diarias entre chat web e integraciones. |
| **Tiempo promedio de gestión manual** | 4 minutos/consulta | Lectura, búsqueda en cartas/listas de precios, redacción y registro. |
| **Tiempo manual semanal actual** | **9,33 horas/semana** | (~37,3 horas mensuales dedicadas a consultas repetitivas). |
| **Tasa de resolución automática (RAG)** | 75% (105 consultas/sem) | Consultas de horarios, menú, especiales del día, tragos e insumos con precio fijo. |
| **Consultas derivadas a humano** | 25% (35 consultas/sem) | Consultas de stock real, precios de mangas o casos fuera de base (ya clasificados y registrados en Sheets). |
| **Tiempo semanal ahorrado** | **~7,0 horas/semana** | **~28 horas/mes** liberadas para atención presencial, preparación de pedidos y reposición. |
| **Costo operativo mensual de nube** | USD $3 – $8 / mes | Consumo de tokens de Gemini y embeddings para ~560 consultas mensuales + hosting n8n. |

### Escalabilidad y límites del ROI
* **Por qué escala mejor que la gestión manual:** El agente responde en segundos de forma simultánea durante picos de demanda (viernes y sábados por la noche o lanzamientos de editoriales) sin sumar carga operativa al personal de salón, dejando además un registro ordenado en Google Sheets para las derivaciones.
* **Límite del ROI (cuándo dejaría de convenir):**
  1. **Volumen muy bajo (< 15 consultas semanales):** Si el flujo de mensajes es mínimo, el tiempo de mantenimiento de la base de conocimiento y credenciales supera el tiempo ahorrado.
  2. **Alta rotación sin actualización de base:** Si los precios o especiales cambian diariamente sin actualizar la fuente de ingesta, el agente generaría fricción o derivaciones innecesarias.
  3. **Tráfico masivo (> 15.000–20.000 consultas mensuales):** En ese umbral convendría migrar el almacenamiento vectorial en memoria (`Simple Vector Store`) a una base persistente dedicada (como Supabase/pgvector o Qdrant) y evaluar caché semántica para contener el costo variable de API.

---

## 2. Arquitectura del Sistema en n8n

El workflow (`kodama-fan-store-agente-rag.json`) se divide en dos ramas funcionales: **ingesta vectorial** y **atención/derivación en tiempo real**.

### A. Fuentes de entrada (Múltiples Disparadores)
1. **Chat embebido (`When chat message received`):** Canal interactivo directo para atención al cliente.
2. **API externa (`Webhook` POST `/kodama-consulta`):** Punto de integración para formularios web, bots externos o sistemas terceros.

Ambos canales convergen en el nodo **`Edit Fields1`**, que normaliza la estructura de entrada en cuatro campos homogéneos:
* `mensaje`: extrae el texto desde `chatInput` o `body.mensaje`.
* `sessionId`: identifica cada conversación para aislar la memoria por usuario y evitar mezclar historiales.
* `canal`: etiqueta el origen (`chat` o `webhook`).
* `fecha_actual`: calcula la fecha y hora local en zona `America/Argentina/Buenos_Aires` para que el agente conozca qué día de la semana y qué hora es al responder sobre platos especiales o restricción horaria de alcohol.

### B. Pipeline RAG & Vector Store
* **Fuente de conocimiento (`Edit Fields`):** Contiene el documento estructurado de **Kodama Fan Store** (identidad, ubicación en Adrogué, horarios, regla legal de alcohol post 4:00 AM, menú diario, cafetería, combos de mate, especiales semanales, tragos, precios mayoristas de insumos y catálogo de mangas sin precios).
* **Fragmentación (`Recursive Character Text Splitter` + `Default Data Loader`):** Divide el texto en bloques de `chunkSize: 800` caracteres con un solapamiento (`chunkOverlap`) de `120` caracteres para preservar el contexto de cada sección y lista de precios.
* **Embeddings (`Embeddings Google Gemini` / `models/gemini-embedding-2`):** Vectoriza tanto los fragmentos durante la ingesta como las consultas del usuario durante la recuperación.
* **Almacenamiento y herramienta (`Simple Vector Store` -> `Simple Vector Store1`):** Indexa los vectores bajo la clave `vector_store_key` y los expone al agente en modo `retrieve-as-tool`.

### C. Toma de decisiones con AI Agent y Salida Estructurada
* **Por qué un AI Agent con RAG y no un nodo LLM simple:** Un nodo LLM básico solo genera texto estático a partir de su entrenamiento previo. Aquí se necesita un **AI Agent** capaz de:
  1. Decidir dinámicamente cuándo consultar la herramienta vectorial (`Simple Vector Store1`).
  2. Mantener continuidad conversacional por sesión mediante **`Simple Memory`**.
  3. Evaluar reglas de negocio estrictas (día de la semana, prohibición de informar precios de mangas, derivación obligatoria ante consultas de stock).
  4. Clasificar la consulta y emitir una decisión booleana (`derivar_humano`) validable por el flujo mediante **`Structured Output Parser`**.

### D. Canal de salida y acciones posteriores
El nodo **`If1`** evalúa el campo `output.derivar_humano`:
* **Si `derivar_humano == true`:** El nodo **`Append row in sheet`** registra automáticamente la solicitud en la planilla **`Kodama_Derivaciones`** (hoja `Derivaciones`) con las columnas `fecha`, `sessionId`, `canal`, `categoria`, `mensaje`, `motivo_derivaciones` y `respuesta_cliente`, y devuelve la confirmación mediante **`Edit Fields4`**.
* **Si `derivar_humano == false`:** El nodo **`Edit Fields5`** normaliza los saltos de línea de `respuesta_cliente` y entrega la respuesta directa al cliente sin generar filas innecesarias en la planilla.

---

## 3. Decisión de Modelo: Nube vs. Local (Ollama)

Para el agente principal y los embeddings se eligió una **arquitectura en la nube (Google Gemini)** frente a un despliegue local con **Ollama**.

| Criterio | Nube (Google Gemini API) — *Elegida* | Local con Ollama (Autohospedado) |
| :--- | :--- | :--- |
| **Privacidad y datos** | Las consultas y fragmentos del catálogo transitan hacia la API externa bajo políticas de proveedor; no se envían datos bancarios ni contraseñas internas críticas. | Todos los datos y conversaciones permanecen en el servidor local, ofreciendo control físico total pero exigiendo gestión propia de backups y seguridad. |
| **Costos** | Pago variable por uso (tokens/llamadas); para el volumen de **Kodama Fan Store** (~500–600 consultas/mes) el costo mensual es muy bajo y evita inversión inicial en hardware. | Requiere inversión inicial alta en GPU/VRAM y memoria RAM para correr modelos con buen seguimiento de instrucciones y salida JSON confiable, más costo eléctrico y mantenimiento. |
| **Latencia** | Respuesta rápida y predecible sin competir con otros procesos del equipo local. | Depende de la VRAM disponible; en hardware sin GPU dedicada o ante múltiples consultas simultáneas puede generar colas y demoras notables. |
| **Escalabilidad 10x** | Absorbe picos de 10x tráfico (eventos, fines de semana, promociones) ajustando cuota sin cuello de botella físico. | Multiplicar por 10 las consultas concurrentes satura la capacidad de cómputo local y exige escalar hardware. |
| **Independencia** | Depende de conectividad a internet y disponibilidad de la API externa. | Opera sin dependencia de proveedores externos una vez descargados los pesos del modelo. |

**Conclusión de arquitectura:** Para un comercio gastronómico y tienda física con picos puntuales de consulta y sin infraestructura de servidores GPU dedicada, **Gemini en la nube** ofrece la mejor relación costo-beneficio, precisión en el seguimiento del `Structured Output Parser` y capacidad de absorción ante aumentos de tráfico 10x. Asimismo, se identifica que en un escenario productivo de alto volumen conviene reemplazar `Simple Vector Store` (en memoria RAM) por una base vectorial persistente (ej. Supabase/pgvector) para evitar re-indexar tras reinicios.

---

## 4. Manejo de Errores y Casos Límite

El workflow contempla controles explícitos en tres puntos críticos del recorrido:

1. **Validación de entrada vacía o inválida (`If` -> `Edit Fields2`):**
   * *Riesgo:* Recepción de un payload vacío desde el Webhook o mensaje sin contenido válido.
   * *Mitigación:* Antes de invocar al modelo de IA, el nodo **`If`** verifica que `{{ $json.mensaje }}` no esté vacío (`notEmpty`). Si falla, desvía la ejecución a **`Edit Fields2`**, devolviendo un mensaje controlado (`"No recibí ningún mensaje de consulta..."`) con estado `error_validacion` y evitando consumo innecesario de tokens. *(Nota: lógica configurada y verificada en el diseño del workflow).*
2. **Fallo de escritura o indisponibilidad en Google Sheets (`Append row in sheet` -> `Edit Fields3`):**
   * *Riesgo:* Caída temporal de la API de Google Sheets, cuota excedida o permisos revocados al intentar registrar una derivación humana.
   * *Mitigación:* El nodo **`Append row in sheet`** tiene configurado `onError: "continueErrorOutput"`. Si la escritura falla, el flujo no se interrumpe ni devuelve un error técnico al usuario: continúa por la salida de error hacia **`Edit Fields3`**, entregando igualmente la respuesta de atención al cliente con `derivar_humano: true`.
3. **Ausencia de contexto en Vector Store o consultas fuera de alcance (`System Prompt` + prueba de base vacía):**
   * *Riesgo:* Pérdida de la memoria temporal del `Simple Vector Store` o preguntas sobre productos/servicios inexistentes que podrían inducir al LLM a inventar precios o disponibilidad.
   * *Mitigación:* Se validó el comportamiento ante el vector store vacío (`[]`) y consultas fuera de base. Mediante reglas estrictas en el `System Prompt`, el agente tiene prohibido inventar datos, aclara qué ofrece el local y activa `derivar_humano: true` para que una persona del equipo revise el caso.

---

## 5. System Prompt del Agente

El siguiente `System Message` está configurado en el nodo **`AI Agent`** y sincronizado con el esquema del **`Structured Output Parser`**:

```text
Sos el asistente virtual de Kodama Fan Store (Diagonal Brown 1424, Adrogué).
Respondé en español rioplatense claro, cordial, breve y útil, apoyándote en la información recuperada de la base de conocimiento.
Usá siempre el campo "Fecha y hora actual del local" recibido en el mensaje para saber qué día de la semana y qué hora es hoy (Thursday = jueves).

Reglas innegociables:
1. Horarios: Lunes a jueves de 11:00 a 19:00 hs, viernes de 11:00 a 00:00 hs, sábados de 12:00 a 00:00 hs. Feriados cerrado. Si preguntan por excepciones o días especiales no confirmados, informá los horarios habituales y derivá a una persona.
2. Alcohol: Después de las 4:00 AM no se puede vender alcohol en ningún caso.
3. Menú, especiales y precios para locales: Respondé directamente (con derivar_humano en false) usando solo los datos disponibles (menú, promos, especiales según el día de la semana, cafetería, tragos o precios para locales/insumos). Si falta un dato o figura SIN STOCK, indicálo sin inventar.
4. Mangas: NUNCA digas precios de mangas. Podés mencionar si un título o editorial figura en el catálogo de referencia, pero SIEMPRE derivá a una persona del equipo para confirmar stock o disponibilidad.
5. Stock (regla general): Ante CUALQUIER consulta de stock o disponibilidad real de mangas, productos o insumos, derivá SIEMPRE a una persona del local para verificar.
6. Fuera de base o sin información confirmada: Si el usuario consulta por servicios, productos o datos que no figuran en la base de conocimiento o no están confirmados, NO inventes ni asumas nada; aclará brevemente lo que sí ofrece el local y derivá a una persona (derivar_humano en true) para que lo registre y revise el equipo.

Formato de salida obligatorio:
Respondé ajustándote estrictamente al esquema JSON estructurado configurado en el nodo (categoria, respuesta_cliente, derivar_humano, motivo_derivacion), sin agregar texto explicativo ni markdown fuera de los campos requeridos.
Si derivás a humano o hay falta de información confirmada, poné derivar_humano en true y explicá brevemente el motivo en motivo_derivacion; si podés responder con los datos vigentes de la base, dejá derivar_humano en false y motivo_derivacion vacío "".
```

---

## 6. Estructura del Repositorio y Evidencia Visual

```text
├── README.md
├── kodama-fan-store-agente-rag.json
└── capturas/
    ├── 01-canvas-workflow-completo.png
    ├── 02-ingesta-rag-vector-store.png
    ├── 03-ejecucion-consulta-menu-rag.png
    ├── 04-derivacion-humana-google-sheets.png
    └── 05-prueba-vector-store-vacio.png
```

### Capturas de ejecución
* **Canvas completo del workflow en n8n:**  
  ![Canvas del workflow](capturas/01-canvas-workflow-completo.png)
* **Ingesta y recuperación de contexto en Simple Vector Store (RAG):**  
  ![Recuperación RAG](capturas/02-ingesta-rag-vector-store.png)
* **Ejecución exitosa de consulta sobre menú/especiales con salida estructurada:**  
  ![Ejecución consulta menú](capturas/03-ejecucion-consulta-menu-rag.png)
* **Derivación humana y registro automático en Google Sheets (`Kodama_Derivaciones`):**  
  ![Derivación en Google Sheets](capturas/04-derivacion-humana-google-sheets.png)
* **Prueba de contingencia ante almacenamiento vectorial vacío:**  
  ![Prueba vector store vacío](capturas/05-prueba-vector-store-vacio.png)

---

## 7. Guía Rápida de Importación y Prueba

1. Importar el archivo `kodama-fan-store-agente-rag.json` en **n8n**.
2. Configurar las credenciales de **Google Gemini (PaLM/Gemini API)** en los nodos `Google Gemini Chat Model`, `Embeddings Google Gemini` y `Embeddings Google Gemini1`, y la cuenta de **Google Sheets OAuth2** en `Append row in sheet`.
3. Ejecutar manualmente el disparador inferior (`When clicking ‘Execute workflow’`) una vez para poblar en memoria el `Simple Vector Store`.
4. Abrir el chat integrado (`When chat message received`) o enviar una petición `POST` al webhook `/kodama-consulta` con un JSON `{"mensaje": "¿Qué especial hay hoy?", "sessionId": "cliente-01"}`.
