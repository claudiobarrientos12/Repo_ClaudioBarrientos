# Checkpoint 4 - Sincronización del cerebro agéntico con ecosistemas de negocio

**Autor:** Claudio Barrientos
**Archivo principal:** `checkpoint4_claudio_barrientos.json` (exportado desde n8n con *Workflow > Download*)

Este workflow es la evolución del proyecto integrador de **gestión integral de pólizas**. Parte del workflow del Módulo 3 (memoria y contexto en Airtable, agente con herramientas y summarization) y le suma tres integraciones con herramientas reales, conectadas vía OAuth2: una casilla de correo, un CRM y un canal del equipo.

## Qué hace

1. Recibe un correo nuevo en Gmail.
2. Descarta las respuestas automáticas para evitar bucles infinitos.
3. Limpia el payload y valida el remitente.
4. Busca al remitente en el CRM; si no existe, lo crea (sin duplicar).
5. Recupera la memoria de la sesión desde Airtable (una sesión por cliente).
6. Un agente de IA (Tools Agent) analiza la consulta con apoyo de dos Workers: consulta de estado de póliza y búsqueda del PDF en Drive.
7. Actualiza la memoria y, al superar 5 intercambios, la resume en un JSON.
8. Redacta una respuesta y la deja como **borrador** en Gmail, sin enviarla.
9. Avisa al equipo en Slack con un mensaje corto.

## Conectores (uno por rol)

| Rol | Herramienta | Lectura (pasado) | Escritura (futuro) |
|---|---|---|---|
| Casilla de correo | Gmail | Gmail Trigger (correos no leídos) | Create Draft (borrador) |
| CRM | Google Sheets (pestaña `Clientes`) | Get Row(s) filtrando por `Email` | Append Row |
| Canal del equipo | Slack | - | Post message |

Además se usan Airtable (memoria de largo plazo), Google Sheets (registro de ejecuciones y base de pólizas) y Google Gemini (modelos de lenguaje).

## Evidencia de credenciales (OAuth2)

Captura de la sección **Credentials** de n8n con las tres conexiones del proyecto activas, una por rol:

![Credenciales conectadas en n8n](images/credenciales-n8n.png)

| Rol | Credencial en n8n | Tipo | Estado |
|---|---|---|---|
| Casilla de correo | Gmail account | Gmail OAuth2 API | Conectada (*Account connected*) |
| CRM | Google Sheets account | Google Sheets OAuth2 API | Conectada (*Account connected*) |
| Canal del equipo | Slack account | Slack OAuth2 API | Conectada (*Account connected*) |

Las credenciales de Airtable (token de acceso personal) y de Gemini (clave de API) completan el proyecto, pero no forman parte de las tres conexiones OAuth2 evaluadas en este checkpoint.

## Diagrama

```mermaid
flowchart TD
    A[Gmail Trigger] --> B{¿Es respuesta automática?}
    B -- Sí --> Z[Stop]
    B -- No --> C[Set: limpiar payload]
    C --> D[Validar entrada]
    D --> E[Look up en CRM Sheets]
    E --> F{¿Existe el contacto?}
    F -- Sí --> G[Contacto existente]
    F -- No --> H[Create en CRM Sheets] --> I[Contacto nuevo]
    G --> J[Leer memoria Airtable]
    I --> J
    J --> K{¿Existe el usuario?}
    K -- Sí --> L[Variables de contexto]
    K -- No --> M[Registrar cliente nuevo] --> N[Variables usuario nuevo]
    L --> O[AI Agent - Tools Agent]
    N --> O
    O --> P[Actualizar historial]
    P --> Q{¿Superó 5 mensajes?}
    Q -- Sí --> R[Resumir con LLM] --> S[Parsear JSON]
    Q -- No --> T[Registro sin resumir]
    S --> U[Guardar memoria Airtable]
    T --> U
    U --> V[Preparar reporte]
    V --> W[Registro en Google Sheets]
    V --> X[Redactar borrador IA]
    X --> Y[Crear borrador Gmail]
    Y --> AA[Set mínimo para Slack] --> AB[Avisar por Slack]
```

## Los 4 nodos clave de la rúbrica

| # | Nodo | Qué resuelve |
|---|---|---|
| 1 | `¿Es respuesta automática?` (IF) | Corta correos con `Auto-reply`, `Out of office`, `Undeliverable` (y variantes en español) o remitentes `no-reply@`, `noreply@`, `mailer-daemon`, `postmaster@`. La rama *true* termina en `Stop`. |
| 2 | `Look up: buscar contacto en CRM (Sheets)` + `¿Existe el contacto?` | Busca antes de crear: el contacto solo se agrega si no existe. Previene duplicados (error 409). |
| 3 | `Crear borrador (Human-in-the-loop)` | Usa solo la operación *Create Draft*. Nada se envía sin aprobación humana. |
| 4 | `Set - limpiar payload (From, Subject, BodyText)` y `Mensaje mínimo para Slack` | Deja solo los campos necesarios (sin adjuntos ni binarios) y el nodo `Validar entrada` verifica que el email sea válido (previene el error 400). El aviso a Slack es un único campo de texto de hasta 500 caracteres. |

## Mínimo privilegio (OAuth2)

| Servicio | Permisos que se conceden |
|---|---|
| Gmail | Lectura de mensajes y creación de borradores (`gmail.readonly`, `gmail.compose`) |
| Google Sheets | Solo los permisos de hojas de cálculo que solicita la credencial de n8n |
| Slack | Bot scopes `chat:write` (y `channels:read` opcional) |
| Airtable | Token con `data.records:read`, `data.records:write`, `schema.bases:read`, limitado a una sola base |

## Requisitos previos

### Google Sheets (una hoja de cálculo con tres pestañas)
- **Pestaña de pólizas** (la primera): columna `Numero de poliza`.
- **`Clientes`** (el CRM): `Email`, `Nombre`, `Fecha_Alta`, `Origen`.
- **`Solicitudes`** (registro): `sessionId`, `usuario`, `tipoTramite`, `polizaId`, `solicitud`, `respuestaAgente`, `intercambiosSesion`, `resumenGenerado`, `estadoCaso`, `fechaEjecucion`, `canalNotificacion`, `contactoCRM`.

Los encabezados deben coincidir exactamente con estos nombres, sin espacios al final.

### Airtable (tabla `Memoria_Sesiones`)

| Campo | Tipo |
|---|---|
| `Session_ID` | Single line text (campo principal) |
| `nombre_Usuario` | Single line text |
| `Estado_Caso` | Single line text |
| `Resumen_Consolidado` | Long text (JSON: `asunto_principal`, `puntos_clave`, `accion_requerida`) |
| `Historial` | Long text (array JSON de mensajes) |
| `Contador_Mensajes` | Number |
| `Actualizado` | Single line text (ISO-8601) |

### Slack
Una app con los permisos anteriores, instalada en el workspace, y el bot invitado al canal de avisos.

### Workers (sub-workflows)
El agente usa dos Workers como herramientas. Importarlos y **publicarlos** antes de elegirlos en los nodos `consultar_estado_poliza` y `buscar_pdf_poliza`:
- `workers/worker1_consulta_estado.json`: consulta el estado de una póliza en Google Sheets.
- `workers/worker2_buscar_pdf.json`: busca el PDF de la póliza en una carpeta de Drive y devuelve su texto.

## Cómo usarlo

1. Importar `checkpoint4_claudio_barrientos.json` en n8n (*Workflow > Import from file*).
2. Importar y publicar los dos Workers.
3. Conectar las credenciales: Gmail, Google Sheets, Slack, Airtable y Gemini. Cada una debe mostrar *Account connected*.
4. Elegir en los nodos: el canal de Slack, la base y la tabla de Airtable, y los Workers en las dos herramientas del agente.
5. Ejecutar el test manual: en el Gmail Trigger usar *Fetch Test Event* y luego *Execute workflow*.

## Test de regresión sugerido

| Caso | Resultado esperado |
|---|---|
| Correo con asunto `Out of office` o remitente `no-reply@` | Termina en `Stop`; no se crea nada. |
| Remitente que ya está en `Clientes` | Rama *true*; no se agrega una fila nueva. |
| Remitente nuevo | Se agrega una fila en `Clientes`. |
| El mismo remitente otra vez | No se duplica; se lee la memoria de la sesión. |
| Consulta con número de póliza real | El agente consulta el Worker; queda un borrador en Gmail y un aviso en Slack. |
| 6.º intercambio de la misma sesión | Se activa la summarization y se guarda el JSON del resumen. |

## Seguridad

- Este repositorio **no contiene credenciales ni secretos**: n8n exporta solo referencias a las credenciales.
- El JSON incluye identificadores de recursos (IDs de hojas, base y tabla de Airtable, canal de Slack). No dan acceso por sí solos, pero conviene no reutilizarlos en otros entornos.
- Human-in-the-loop: el workflow **nunca envía correos**; solo crea borradores que una persona revisa y envía.

## Estructura del repositorio

```
.
├── README.md
├── checkpoint4_claudio_barrientos.json
├── images/
│   └── credenciales-n8n.png
└── workers/
    ├── worker1_consulta_estado.json
    └── worker2_buscar_pdf.json
```
