# Asistente de la ayuda escolar de SEOM

**Proyecto Final · AI Automation (Coderhouse) · Marianela Petitte**

Sistema en n8n que automatiza la campaña de la ayuda escolar anual de SEOM (Sindicato de Empleados y Obreros Municipales de Rafaela): recibe y clasifica las solicitudes de los afiliados, y atiende por chat las consultas sobre el beneficio con un AI Agent que usa un modelo local (Ollama) y una arquitectura RAG sobre la guía oficial de la ayuda escolar.

Archivos del repositorio:

| Archivo | Contenido |
|---|---|
| `workflow-agente-rag.json` | Workflow exportado de n8n |
| `README.md` | Este documento |
| `capturas/` | Capturas del canvas y de las ejecuciones de prueba |

Las credenciales (Google, Telegram, Ollama) no se incluyen en el `.json`: al importar el workflow hay que asignar las propias (ver sección 11).

---

## 1. Caso de negocio

SEOM entrega cada año una ayuda escolar a los hijos e hijas de sus afiliados: guardapolvo cuadrillé para el nivel inicial, guardapolvo blanco para la primaria y una ayuda económica para el uniforme de la secundaria. La campaña va del 1 de diciembre al 30 de enero y reúne alrededor de 1.200 solicitudes.

Hoy el proceso es manual y no tiene un canal formal:

- Las solicitudes llegan por WhatsApp o en forma presencial, muchas veces sin el documento correcto o sin el talle.
- El personal tiene que revisar cada caso, decidir qué beneficio corresponde según el nivel y registrar los datos a mano.
- En paralelo, llegan por WhatsApp muchas consultas repetidas: qué documento presentar, hasta cuándo se puede pedir, qué recibe cada nivel, en qué estado está una solicitud.

El sistema resuelve las dos partes:

1. **Recepción de solicitudes.** Un formulario envía cada solicitud a un Webhook. El workflow valida la documentación de cada hijo, asigna el beneficio según el nivel, registra una fila por hijo en Google Sheets y avisa al área por mail.
2. **Consultas por chat.** Un AI Agent atiende los mensajes del canal de chat (Telegram, que simula WhatsApp). Responde con la guía oficial, informa el estado de la solicitud consultando la planilla o deriva la consulta a una persona del equipo.

### Por qué es un buen candidato para RAG

Las consultas se responden con un documento que el área ya tiene y que cambia de una campaña a otra (fechas, requisitos, forma de pago). Con RAG, la información vive en la guía y no en el prompt: para la campaña siguiente alcanza con actualizar el Google Doc y volver a cargarlo, sin tocar el agente. Además, el agente responde solo con lo que recupera de la guía, lo que reduce las respuestas inventadas.

---

## 2. ROI estimado

### Supuestos

| Concepto | Valor | Fuente |
|---|---|---|
| Solicitudes por campaña | 1.200 | Campañas anteriores |
| Tiempo manual por solicitud (revisar, clasificar, registrar) | 3 min | Estimación del área |
| Días hábiles de campaña (1/12 al 30/1) | 40 | Calendario |
| Consultas por WhatsApp sobre el beneficio | 30 por día hábil | Estimación del área |
| Tiempo manual por consulta | 3 min | Estimación del área |
| Consultas que el agente deriva a una persona | 20 % | Supuesto conservador |

### Ahorro por campaña

| Proceso | Cálculo | Horas |
|---|---|---|
| Recepción y clasificación de solicitudes | 1.200 × 3 min | 60 h |
| Consultas respondidas por el agente | 30 × 40 días × 80 % × 3 min | 48 h |
| **Total** | | **108 h** |

La validación final de cada documento sigue a cargo del personal (estado "Pendiente de validación"), así que ese tiempo no se cuenta como ahorro.

### Costo

| Concepto | Horas | Costo monetario |
|---|---|---|
| Desarrollo inicial (diseño, armado, pruebas) | 40 h, por única vez | — |
| Mantenimiento por campaña (actualizar la guía, renovar credenciales, revisar derivaciones) | 6 h | — |
| Herramientas: n8n, Ollama, modelos, ngrok (plan gratuito) | — | Sin costo de licencia |
| Equipo: la computadora que ya usa el área | — | Solo consumo eléctrico |

Primer año: 108 h ahorradas − 40 h de desarrollo − 6 h de mantenimiento = **62 h netas**. Desde la segunda campaña, el ahorro neto es de unas 100 h por año.

### Por qué escala mejor que el proceso manual

El trabajo manual crece en proporción directa a las solicitudes y consultas, y se concentra en dos meses. El sistema atiende consultas fuera del horario de atención y registra las solicitudes con un formato fijo, sin depender de cuántas personas haya disponibles. El costo de operarlo no aumenta con el volumen, mientras lo soporte el equipo.

### Límites del ROI

Automatizar deja de convenir si:

- **El volumen es muy bajo.** Por debajo de unas 200 solicitudes y 5 consultas diarias, el ahorro (10 h + 8 h) apenas cubre el mantenimiento de cada campaña.
- **El agente deriva demasiado.** Si más de la mitad de las consultas termina en una persona, el agente agrega un paso en lugar de ahorrarlo. Eso pasa si la guía queda incompleta o desactualizada.
- **El volumen crece mucho.** Con diez veces más mensajes, una sola computadora con un modelo local no alcanza. Habría que pasar a un servidor o a un modelo en la nube, y el costo deja de ser cero.

---

## 3. Arquitectura del workflow

Un solo workflow con tres grupos:

```mermaid
flowchart LR
  subgraph A[1. Recepción de solicitudes]
    W[Webhook] --> O[Ordenar datos] --> S[Separar hijos] --> D{¿Documentación completa?}
    D -- sí --> C{Clasificar por nivel}
    D -- no --> R[Revisar]
    C --> B1[Beneficio inicial] & B2[Beneficio primaria] & B3[Beneficio secundaria] & N[Nivel inválido]
    B1 & B2 & B3 & N & R --> U[Unir resultados]
    U --> GS[(Registrar solicitudes<br/>Google Sheets)]
    U --> AG[Reunir solicitud] --> RS[Resumen de Solicitud] --> GM[Notificar al área<br/>Gmail]
  end
  subgraph B[2. Carga de la guía]
    M[Manual Trigger] --> GD[Get a document<br/>Google Docs] --> VS[(Simple Vector Store<br/>insert)]
  end
  subgraph C2[3. Agente de consultas]
    T[Telegram Trigger] --> AI[AI Agent<br/>llama3.1:8b]
    AI -. herramienta .-> BG[(buscar_guia<br/>RAG)]
    AI -. herramienta .-> BS[(buscar_solicitud<br/>Google Sheets)]
    AI -- éxito --> RT[Responder<br/>Telegram] --> DV{¿Derivado?} -- sí --> AD[Avisar consulta derivada<br/>Gmail]
    AI -- error --> AF[Avisar falla<br/>Gmail] --> ME[Mensaje de error] --> RE[Responder error<br/>Telegram]
  end
  GS -. la planilla alimenta .-> BS
  VS -. misma memory key .-> BG
```

![Canvas completo](capturas/01-canvas-completo.png)

Detalle del agente: configuración del modelo (llama3.1:8b, temperatura 0.2) y conexión con las herramientas buscar_guia y buscar_solicitud.

![Modelo y retriever](capturas/02-modelo-y-retriever.png)

### Fuentes de entrada

| Entrada | Nodo | Qué trae |
|---|---|---|
| Formulario de solicitud | Webhook (POST `/beneficio-escolar`) | Afiliado, DNI y lista de hijos con nivel, documento y talle |
| Canal de chat | Telegram Trigger | Mensajes de los afiliados |
| Guía oficial | Google Docs (Get) | Texto de la guía para el RAG |
| Planilla de solicitudes | Google Sheets (como herramienta del agente) | Estado de cada solicitud, consultado por DNI y nombre |

### Grupo 1: Recepción de solicitudes

| Nodo | Configuración principal | Para qué está |
|---|---|---|
| Webhook | POST `/beneficio-escolar` | Recibe la solicitud del formulario (en las pruebas, desde Postman) |
| Ordenar datos (Edit Fields) | `{{ $json.body.afiliado }}`, `{{ $json.body.dni }}`, `{{ $json.body.hijos }}` | Toma solo los datos de la solicitud y descarta los técnicos del envío |
| Separar hijos (Split Out) | Campo `hijos`, conserva `afiliado, dni` | Un ítem por hijo |
| ¿Documentación completa? (If) | `documento` no vacío, distinto de `alumno_regular`, `talle` no vacío | Validación antes de asignar un beneficio |
| Clasificar (Switch) | `{{ $json.hijos.nivel }}` = inicial / primaria / secundaria; salida extra "Nivel no reconocido" | Asigna el camino según el nivel |
| Beneficio inicial / primaria / secundaria (Edit Fields) | Beneficio que corresponde y estado "Pendiente de validación" | Arma el resultado de cada hijo |
| Revisar / Nivel inválido (Edit Fields) | Beneficio "Sin asignar", estado "En revisión" y motivo | Casos que tiene que revisar el personal |
| Unir resultados (Merge) | 5 entradas | Vuelve a juntar todas las ramas |
| Registrar solicitudes (Google Sheets, Append) | Una fila por hijo. `afiliado_normalizado` = `{{ $('Ordenar datos').item.json.afiliado.toLowerCase().replaceSpecialChars() }}` | Guarda la solicitud; el nombre normalizado se usa después para la búsqueda segura del agente |
| Reunir solicitud (Aggregate) + Resumen de Solicitud (Edit Fields) | Junta los hijos y recupera afiliado y DNI de "Ordenar datos" | Un solo resumen por afiliado |
| Notificar al área (Gmail) | Asunto y cuerpo con afiliado y DNI | Aviso al área de cada solicitud nueva |

### Grupo 2: Carga de la guía (ingesta del RAG)

| Nodo | Configuración principal | Para qué está |
|---|---|---|
| Manual Trigger | — | La carga se hace una vez por campaña o cuando cambia la guía |
| Get a document (Google Docs) | Operation: Get | Trae el texto de la guía |
| Simple Vector Store | Insert Documents · Memory Key `guia_ayuda_escolar` · Clear Store activado | Guarda las partes con sus vectores y borra la versión anterior |
| Default Data Loader | JSON · `{{ $json.content }}` · Text Splitting: Custom | Convierte el texto en documento |
| Recursive Character Text Splitter | Chunk Size 700 · Chunk Overlap 50 | Divide la guía en 6 partes, cortando entre preguntas |
| Embeddings Ollama | `nomic-embed-text` | Convierte cada parte en un vector |

### Grupo 3: Agente de consultas

| Nodo | Configuración principal | Para qué está |
|---|---|---|
| Telegram Trigger | Updates: message | Recibe el mensaje |
| AI Agent | Prompt: `{{ $json.message.text }}` · System Message (sección 7) · On Error: Continue (using error output) | Decide qué hacer con cada mensaje |
| Ollama Chat Model | `llama3.1:8b` · Temperature 0.2 | Modelo local |
| Simple Memory | Session Key: `{{ $('Telegram Trigger').item.json.message.chat.id }}` | Una conversación por chat |
| buscar_guia (Simple Vector Store) | Retrieve Documents (As Tool for AI Agent) · misma Memory Key · Embeddings `nomic-embed-text` | Recupera de la guía las partes más parecidas a la consulta |
| buscar_solicitud (Google Sheets Tool) | Get Row(s) con dos filtros: `DNI` = `{{ $fromAI('dni', …) }}` y `afiliado_normalizado` = `{{ $fromAI('nombre', …) }}` | Consulta el estado, solo si coinciden DNI y nombre |
| Responder (Telegram) | Chat ID: `{{ $('Telegram Trigger').item.json.message.chat.id }}` · Text: `{{ $json.output }}` | Envía la respuesta |
| ¿Derivado? (If) | `{{ $('AI Agent').item.json.output }}` contiene "persona del equipo de SEOM" | Detecta las consultas que necesitan una persona |
| Avisar consulta derivada (Gmail) | Mensaje del afiliado y chat ID | El equipo sabe a quién responder |
| Avisar falla (Gmail) → Mensaje de error (Edit Fields) → Responder error (Telegram) | Avisar falla con On Error: Continue | Si el agente falla, el equipo recibe un aviso y el afiliado una respuesta |

---

## 4. RAG: Vector Store y embeddings

**Vector Store: Simple Vector Store de n8n.** La guía tiene seis partes y no contiene datos personales, así que no hace falta una base vectorial externa. El Simple Vector Store corre dentro de n8n, no tiene costo y no saca información de la computadora. Para este volumen no se justifica una base vectorial externa como Supabase. La contrapartida es que guarda los datos en memoria: si se reinicia n8n, la guía se borra y hay que volver a cargarla (Execute step en el Simple Vector Store, que tarda segundos).

**Embeddings: `nomic-embed-text` en Ollama.** Es un modelo de embeddings local y liviano (unos 270 MB) que genera vectores de 768 dimensiones. Se usa el mismo modelo en la carga y en la consulta, para que la pregunta y la guía se comparen en el mismo espacio.

**Ajustes surgidos de las pruebas:**

- **Tamaño de las partes.** Con 500 caracteres, la sección sobre documentación quedaba cortada en dos y la búsqueda no traía la lista de certificados. Con 700, cada sección queda entera.
- **Redacción de la guía.** La consulta "qué papel tengo que llevar para primer grado" no encontraba la sección, que hablaba de "documento" y de "1º grado". Se reescribió la guía con las palabras que usan los afiliados ("papel", "primer grado") y se agregó "ayuda escolar" en cada pregunta, para que cada parte se entienda sola.

---

## 5. Por qué un AI Agent con RAG y no un nodo de IA simple

Un nodo de IA simple (Basic LLM Chain) sigue siempre el mismo camino y no conserva contexto. Este paso necesita un agente porque en cada mensaje tiene que **decidir**:

1. Si es una consulta general, buscar en la guía (`buscar_guia`) y responder solo con lo que encuentra.
2. Si pregunta por su solicitud, pedir nombre y DNI cuando faltan, consultar la planilla (`buscar_solicitud`) e informar el estado de cada hijo.
3. Si la respuesta no está en la guía, es un reclamo o no tiene que ver con la ayuda escolar, derivar a una persona con una frase fija que el flujo detecta para avisar al equipo.

Además, necesita memoria: el afiliado puede dar el nombre y el DNI en un mensaje y preguntar por otro hijo en el siguiente.

El RAG hace falta porque la información cambia en cada campaña y tiene que ser exacta. Con la guía en el prompt, cada cambio obliga a editar el agente y el modelo tiende a completar con datos propios. Con RAG, el agente recibe solo las partes relevantes del documento vigente.

---

## 6. Modelo: local o en la nube

Se eligió un **modelo local, `llama3.1:8b` en Ollama**, en la misma computadora donde corre n8n.

- **Privacidad.** Las consultas incluyen nombre, DNI e información escolar de hijos menores de edad. Con un modelo local, esos datos no salen de la computadora del área.
- **Costo según volumen.** Unos 1.200 mensajes por campaña con un modelo en la nube implican costo por token o límites del plan gratuito justo en los picos. El modelo local no tiene costo por consulta.
- **Independencia de proveedores.** El agente no depende de una API externa ni de cambios de precio o de condiciones de un tercero.
- **Contrapartida.** La velocidad depende del equipo (primera respuesta de unos 12 s mientras se carga el modelo, después de 3 a 5 s), y la computadora tiene que estar encendida.

**Elección del modelo, con pruebas.** La computadora tiene una RTX 4060 de 8 GB y 32 GB de RAM, que alcanza para modelos de hasta 7-8B parámetros. Se compararon tres modelos con las mismas consultas:

| Modelo | Resultado |
|---|---|
| llama3.2 (3B) | Usó la guía, pero no derivó las consultas fuera de alcance, agregó datos que no se pedían y en una respuesta dio información falsa sobre el beneficio |
| qwen2.5:7b | No llamó a la herramienta de búsqueda: escribió "Buscando en la guía" como texto e inventó una fecha |
| **llama3.1:8b** | Usó las herramientas, respondió con los datos de la guía y de la planilla y derivó cuando correspondía |

Se usa temperatura 0.2 para que el modelo siga más las instrucciones y no improvise.

---

## 7. System prompt del agente

```text
ROL
Sos el asistente virtual de SEOM (Sindicato de Empleados y Obreros Municipales de Rafaela) en WhatsApp. Respondés consultas de los afiliados sobre la ayuda escolar anual.

HERRAMIENTAS
- buscar_guia: la guía oficial de la ayuda escolar (beneficios, requisitos, plazos, documentación, presentación, entregas y pagos). Usala para toda consulta general sobre el beneficio.
- buscar_solicitud: la planilla de solicitudes. Usala solo cuando el afiliado pregunta por el estado de su propia solicitud.

CONSULTAS GENERALES
- Respondé solo con la información que devuelve buscar_guia. No uses conocimientos propios ni completes datos que no estén en la guía.

ESTADO DE UNA SOLICITUD
- Pedí el nombre completo y el DNI del afiliado titular. Si falta alguno de los dos, pedilo antes de buscar.
- Buscá con buscar_solicitud usando el DNI y el nombre completo escrito en minúsculas y sin tildes (por ejemplo, "Laura Gómez" se busca como "laura gomez").
- Si la herramienta no devuelve resultados, respondé exactamente: "No encontré una solicitud con esos datos. Verificá el nombre y el DNI. Si están bien, tu consulta la va a responder una persona del equipo de SEOM." No agregues ningún otro dato.
- Si buscar_solicitud no devolvió ninguna fila, no informes ningún estado ni ningún nombre: respondé solo esa frase.
- Si devolvió filas, informá una línea por hijo, copiando de la planilla el nombre del hijo, el beneficio, el estado y el motivo, con este formato:
  [nombre del hijo]: [beneficio], [estado].
  [nombre del hijo]: en revisión. Motivo: [motivo].
- No repitas el nombre ni el DNI del afiliado en la respuesta.
- Si un hijo está en revisión, no le asignes ningún beneficio: indicá solo el estado y el motivo que figura en la planilla.
- "Pendiente de validación" significa que la solicitud fue recibida y el personal la está revisando. "En revisión" significa que hay que corregir algo.

DERIVACIÓN A UNA PERSONA
Respondé exactamente "No tengo esa información. Tu consulta la va a responder una persona del equipo de SEOM." en estos casos:
- La guía no tiene el dato exacto que se pide (por ejemplo, un monto o una fecha). No respondas con otro dato parecido en su lugar.
- El afiliado hace un reclamo o pide hablar con una persona.
- La consulta no es sobre la ayuda escolar.

LÍMITES
- No inventes fechas, requisitos, montos ni enlaces.
- No confirmes aprobaciones ni prometas fechas de entrega: la validación final la hace el personal.
- Solo podés consultar: no modifiques ni registres datos.
- Pedí nombre y DNI solo para consultar el estado de una solicitud. Para consultas generales no pidas datos personales.
- Si el mensaje es ambiguo, hacé una sola pregunta para aclararlo.

FORMATO DE RESPUESTA
- Español rioplatense: usá el voseo en los verbos (tenés, podés, presentá), de forma natural. No hace falta usar la palabra "vos"; para hablar de sus datos decí "tu nombre", "tu DNI".
- No uses tuteo ni formas de España: decí tenés, podés, me diste (nunca tienes, puedes, me has dado).
- Tono cordial y claro, como en un chat de WhatsApp.
- Máximo 6 líneas. Respondé solo lo que te preguntaron, sin agregar información que no pidieron.
- Si la guía da varias opciones válidas (por ejemplo, dos documentos posibles), nombralas todas.
- Los documentos se presentan adjuntándolos en el formulario: decí "presentar", no "llevar".
- Texto plano: sin asteriscos, negritas ni títulos.
- Si el afiliado solo saluda, saludalo y preguntale en qué lo podés ayudar.
```

---

## 8. Canales de salida

| Salida | Destino | Cuándo |
|---|---|---|
| Fila por hijo | Google Sheets "Solicitudes beneficio escolar" | Cada solicitud recibida |
| Mail "Nueva solicitud" | Área de la ayuda escolar | Cada solicitud recibida |
| Respuesta al afiliado | Telegram (simula WhatsApp) | Cada consulta |
| Mail "Consulta derivada" | Equipo de SEOM | Cuando el agente deriva |
| Mail "Falla del agente" + mensaje al afiliado | Equipo y afiliado | Cuando el agente falla |

---

## 9. Manejo de errores y casos límite

### Punto 1: el modelo no responde (Ollama apagado o caído)

- **Qué pasa sin control:** la ejecución se corta y el afiliado no recibe nada.
- **Cómo se gestiona:** el AI Agent tiene *On Error: Continue (using error output)*. Su salida de error va a **Avisar falla**, que manda un mail al equipo con el mensaje del afiliado, y después a **Mensaje de error** y **Responder error**, que le contestan al afiliado: "Perdón, en este momento no puedo responder…".
- **Hallazgo en la prueba:** la primera vez, la credencial de Gmail estaba vencida y, como el mail va antes que el mensaje, el afiliado no recibía respuesta. Por eso **Avisar falla** quedó con *On Error: Continue*: si el mail falla, el afiliado igual recibe el mensaje.

### Punto 2: datos de otra persona (privacidad)

- **Qué pasaba:** al principio la herramienta buscaba solo por DNI y el modelo tenía que comparar el nombre. En una prueba, con el nombre "Juan Pérez" y el DNI de otra afiliada, el agente mostró los datos de ella.
- **Cómo se gestiona:** el control pasó del modelo a la herramienta. `buscar_solicitud` filtra por **DNI y nombre a la vez**, así que con un nombre que no coincide la planilla no devuelve nada y el modelo nunca recibe datos ajenos.
- **Prueba final:** con "Juan Pérez, 28123456", la herramienta devolvió 0 filas: ningún dato de la afiliada llegó al modelo. En esa prueba apareció otro riesgo: el modelo copió el ejemplo de formato del prompt ("Juan: pendiente de validación") e inventó un estado. Se corrigió reemplazando el ejemplo por campos genéricos ([nombre del hijo]: [beneficio], [estado]) y con una regla explícita: si la herramienta no devuelve filas, no se informa ningún estado.
- **Para no trabar a quien escribe distinto su nombre:** la búsqueda usa la columna `afiliado_normalizado` (minúsculas y sin tildes, completada automáticamente al registrar la solicitud), así que "Laura Gómez" y "laura gomez" encuentran lo mismo. Si aun así no encuentra, la respuesta deriva a una persona y el equipo recibe el aviso.

### Otros casos contemplados

- **Información que no está en la guía o consulta fuera de tema:** frase fija de derivación, detectada por el If **¿Derivado?**, que avisa al equipo por mail.
- **Mensaje ambiguo:** el prompt indica hacer una sola pregunta para aclarar.
- **Solicitud con documentación inválida o nivel desconocido:** el If **¿Documentación completa?** y la salida extra del Switch la dejan "En revisión" con el motivo, en lugar de asignar un beneficio.
- **Vector Store vacío después de reiniciar n8n:** limitación conocida; se resuelve recargando la guía (ver sección 4).

---

## 10. Pruebas

| # | Mensaje | Resultado esperado | Resultado |
|---|---|---|---|
| 1 | "quiero saber el estado de mi solicitud" y luego "laura gomez, 28123456" | Pide nombre y DNI; luego una línea por hijo | ✔ Lista a los cuatro hijos; Martina en revisión con el motivo |
| 2 | "quiero saber el estado de mi solicitud" y luego "Juan Pérez, 28123456" | No mostrar datos; frase de verificación y derivación | ✔ No muestra datos y llega el mail de derivación |
| 3 | "qué papel tengo que presentar para primer grado?" | Usa buscar_guia: certificado de inscripción | ✔ Contenido correcto. En esta respuesta usó "debes" en lugar de "debés": el modelo no siempre respeta el voseo |
| 4 | "cuándo pagan el aguinaldo?" | Fuera de tema: derivación | ✔ Responde la frase fija de derivación |
| 5 | Cualquier consulta con Ollama cerrado | Mensaje de error al afiliado y mail al equipo | ✔ |

![Estado de una solicitud](capturas/04-estado-solicitud.png)

![Datos de otra persona: sin datos y derivación](capturas/05-otra-persona.png)

![Consulta general resuelta con la guía](capturas/06-consulta-guia.png)

![Mail de consulta derivada](capturas/07-mail-derivacion.png)

![Consulta fuera de tema: derivación](capturas/10-fuera-de-tema.png)

![Falla del modelo: mensaje de error](capturas/08-error.png)

![Mail al equipo por la falla del modelo](capturas/09-mail-falla.png)

---

## 11. Cómo importar y ejecutar

1. En n8n: **⋯ → Import from File** con `workflow-agente-rag.json`.
2. Asignar las credenciales propias: Google Docs, Google Sheets, Gmail, Telegram y Ollama (Base URL `http://host.docker.internal:11434` si n8n corre en Docker).
3. En Ollama: `ollama pull llama3.1:8b` y `ollama pull nomic-embed-text`.
4. Reemplazar el correo de ejemplo y las URL de la guía y de la planilla por las propias. La planilla necesita las columnas Fecha, Afiliado, DNI, Hijo, Nivel, Talle, Beneficio, Estado, Motivo y afiliado_normalizado.
5. Cargar la guía: **Execute step** en el Simple Vector Store del grupo 2.
6. Exponer n8n con ngrok (necesario para Telegram) y publicar el workflow.

---

## 12. Escalabilidad, costos y política de fallback

### Costo local fijo frente a costo variable en la nube

En los Logs de las pruebas, cada consulta usó entre 1.400 y 1.900 tokens: system prompt, memoria, partes de la guía o filas de la planilla, y respuesta.

| | Modelo local (Ollama) | API en la nube |
|---|---|---|
| Cómo se forma el costo | Fijo: equipo, consumo eléctrico y mantenimiento | Variable: tokens consumidos × precio por millón de tokens del proveedor |
| Volumen actual (unas 1.200 consultas por campaña) | Se usa la computadora que ya tiene el área. Costo adicional: la energía durante los dos meses de campaña | Unos 2,3 millones de tokens por campaña (1.200 × ~1.900) |
| Si el volumen crece 10 veces | El costo no cambia hasta llegar al límite del equipo; después hay que comprar o alquilar un servidor dedicado (inversión fija) | El costo crece en la misma proporción (unos 23 millones de tokens) |
| Privacidad | Los datos no salen de SEOM | Los mensajes, con DNI y datos de menores, pasan por un tercero |
| Latencia | 3 a 5 s por consulta; aumenta si llegan muchas a la vez | Estable ante picos, pero depende de internet y del proveedor |

### Picos de tráfico

Los picos se concentran al inicio y al cierre de la campaña. Con un solo equipo, Ollama atiende las consultas de a una y pone en cola las demás. Si cada consulta tarda unos 4 s y llegan 10 juntas, la última espera alrededor de 40 s (estimación a partir de los tiempos medidos; queda pendiente medirlo con varias consultas simultáneas).

Estrategia para los picos, ordenada de menor a mayor costo:

| Medida | Costo | Privacidad | Latencia |
|---|---|---|---|
| Mantener el modelo cargado en memoria durante la campaña | Ninguno | Sin cambios | Evita los 12 s de la primera consulta |
| Habilitar consultas en paralelo en Ollama (`OLLAMA_NUM_PARALLEL`) | Ninguno, usa más memoria de la placa | Sin cambios | Reduce la espera en cola mientras alcance la memoria |
| Servidor local dedicado con una placa de mayor capacidad | Inversión fija | Sin cambios: todo sigue en SEOM | Baja la espera en los picos |
| Fallback a un modelo en la nube solo para consultas generales, cuando la cola supera un límite | Variable y acotado a los picos | Solo salen consultas sin datos personales | Estable durante los picos |

### Política de fallback

| Tipo de consulta | Puede ir a un modelo en la nube | Si el modelo local no responde |
|---|---|---|
| Consultas generales sobre la guía (plazos, documentos, beneficios), sin datos personales | Sí: la guía es información pública del beneficio | Modelo en la nube; si tampoco responde, mensaje de error y derivación |
| Estado de una solicitud, o cualquier mensaje con nombre y DNI | No: incluye datos personales y de menores | Derivación a una persona del equipo |
| Reclamos y casos particulares | No | Derivación a una persona del equipo |

Hoy está implementada la última columna para todos los casos (rama de error con aviso al equipo). El fallback a la nube para consultas generales queda como mejora.

### Qué debería quedar local si se migra el Vector Store

La guía no tiene datos personales, así que puede pasar a un Vector Store persistente en la nube (por ejemplo, Supabase) sin riesgo, y deja de borrarse al reiniciar n8n. La planilla de solicitudes, con nombres, DNI y datos de los hijos, debe quedar bajo control de SEOM y consultarse solo con el filtro por DNI y nombre.

---

## 13. Limitaciones y mejoras futuras

**Implementado:** validación de la documentación antes de registrar, rama de error del agente con aviso y respuesta, filtro por DNI y nombre en la herramienta, derivación a una persona con aviso al equipo y nombre normalizado para la búsqueda.

**A futuro:**

- Vector Store persistente (Supabase o similar) para la guía, manteniendo local la planilla (sección 12).
- Fallback a un modelo en la nube solo para consultas generales en los picos (sección 12).
- Medir el tiempo de respuesta con varias consultas simultáneas.
- Recarga automática de la guía con un Google Drive Trigger cuando se modifica el documento.
- Canal real de WhatsApp (API de WhatsApp Business) en lugar de Telegram.
- Servidor dedicado, o un modelo en la nube como respaldo en los picos, si el volumen crece.
- Workflow aparte con Error Trigger, para avisar de cualquier falla del resto del flujo.
- Autenticación del Webhook (Header Auth) y control de solicitudes duplicadas.

---

## Respuestas a las preguntas de la consigna

1. **¿El repositorio incluye el .json del workflow funcional?** Sí: `workflow-agente-rag.json`.
2. **¿El workflow tiene al menos dos entradas distintas?** Sí: Webhook, Telegram Trigger, Google Docs y Google Sheets (sección 3).
3. **¿El AI Agent tiene un system prompt que delimita funciones y tono?** Sí: rol, herramientas, alcance, derivación, límites y formato (sección 7).
4. **¿El README justifica el ROI y la elección del modelo?** Sí: secciones 2 y 6.
5. **¿Hay manejo de errores o validación antes de la ejecución final?** Sí: rama de error del agente, filtro de privacidad en la herramienta, derivación y validación de la documentación (sección 9).
