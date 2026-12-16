# Implementación de Agente Autónomo con RAG en n8n

**Proyecto final — Automation IA, Coderhouse**  
**Estudiante:** Nelson Manuel Vilches Elgueta  
**Fecha de cierre:** 16 de diciembre de 2026  
**Orquestación:** n8n Cloud  
**Canales operativos:** Telegram y Webhook REST  
**Modelo de chat final:** Google Gemini 3.5 Flash-Lite  
**Base vectorial:** Supabase / PostgreSQL con pgvector

---

## 1. Resumen ejecutivo

Este proyecto automatiza la orientación inicial de personas que necesitan comprender el **Proceso Tecnológico** o registrar una solicitud tecnológica. La solución recibe consultas desde Telegram o desde un Webhook, normaliza ambos formatos a un contrato de datos común, valida la entrada, consulta una guía oficial mediante RAG y utiliza un agente de IA para tomar una decisión controlada:

- **RESPONDER:** existe información suficiente y explícita en la guía.
- **ACLARAR:** la consulta es ambigua o requiere un dato adicional.
- **DERIVAR:** la solicitud excede el conocimiento o la autoridad del asistente.

La implementación se divide en dos workflows independientes:

1. **PF 01 — Ingesta Base de Conocimiento RAG:** descarga el PDF desde Google Drive, valida que sea un archivo PDF, extrae y fragmenta el contenido, genera embeddings y almacena los vectores en Supabase.
2. **PF 02 — Asistente Autónomo RAG Multicanal:** recibe mensajes desde Telegram o Webhook, normaliza ambos formatos, valida la entrada, ejecuta el agente con memoria, herramienta RAG y parser estructurado, enruta la decisión y responde por el canal de origen.

Separar la ingesta del consumo evita regenerar embeddings en cada conversación, permite actualizar la guía sin modificar la lógica del asistente y reduce costo, tiempo de ejecución y riesgo de duplicación.

La solución fue probada de extremo a extremo en n8n Cloud. Se verificaron la ingesta de **15 fragmentos**, el rechazo controlado de un archivo no válido, mensajes de Telegram con y sin texto, las tres decisiones del agente, respuestas Webhook HTTP `200` y `400`, y la ejecución mediante la URL publicada.

> Nota de alcance: la idea original consideraba WhatsApp, pero la activación de Meta Cloud API no quedó disponible durante el prototipo. Para no declarar una integración no comprobada, el canal conversacional se implementó y validó con Telegram. El Webhook agrega una segunda entrada utilizable por formularios, aplicaciones o integraciones externas.

---

## 2. Caso de negocio y ROI

### 2.1 Proceso manual automatizado

Sin automatización, una persona debe recibir la consulta, interpretarla, localizar la sección pertinente de la guía, redactar una respuesta, identificar si falta información, determinar si la petición requiere decisión humana y responder por el canal de contacto. Es una tarea repetitiva que consume tiempo especializado y puede generar respuestas inconsistentes o basadas en versiones antiguas.

El objetivo es entregar orientación inmediata y respaldada por la guía, manteniendo controles para no inventar información, no aprobar ni priorizar solicitudes, no asignar recursos, no comprometer costos o fechas, pedir precisión cuando el mensaje sea ambiguo y derivar cuando corresponda.

### 2.2 Escenario académico de referencia

Las cifras siguientes son supuestos transparentes; en producción deben sustituirse por mediciones reales.

| Variable | Supuesto |
|---|---:|
| Consultas semanales | 20 |
| Tiempo manual por consulta | 10 minutos |
| Costo hora de referencia | CLP 12.000 |
| Semanas promedio por mes | 4,33 |
| Casos resueltos automáticamente | 80 % |
| Mantención mensual | 1,5 horas |
| Implementación inicial | 18 horas |

```text
Costo manual mensual = 20 × 4,33 × (10/60) × 12.000 = CLP 173.200
Costo residual       = 20 % del costo manual + mantención = CLP 52.640
Ahorro mensual       = 173.200 − 52.640 = CLP 120.560
Inversión inicial    = 18 × 12.000 = CLP 216.000
Payback estimado     = 216.000 / 120.560 = 1,8 meses
```

### 2.3 Límites del ROI

La automatización deja de ser conveniente si el volumen baja aproximadamente de cinco consultas semanales; si la guía cambia con tanta frecuencia que la mantención supera el ahorro; si la mayoría de los casos exige evaluación humana; o si el costo de n8n, Gemini y Supabase supera el beneficio. Tampoco debe usarse para decisiones críticas o datos sensibles sin gobierno adicional. El asistente orienta: no reemplaza aprobación, priorización ni responsabilidad organizacional.

---

## 3. Trazabilidad con la rúbrica

| Requisito | Implementación | Evidencia |
|---|---|---|
| Caso de negocio y ROI | Proceso, ahorro, payback y límites | Sección 2 |
| Dos fuentes de entrada | Telegram Trigger y Webhook POST | JSON y canvas PF 02 |
| Control y transformación | Code multicanal, IF y Edit Fields | JSON PF 02 |
| AI Agent | Modelo, memoria, herramienta RAG y parser | JSON PF 02 |
| Decisión real | RESPONDER, ACLARAR o DERIVAR | Pruebas ejecutadas |
| System Prompt completo | Rol, RAG, reglas, límites y formato | Sección 7 |
| RAG / Vector Store | PDF → chunks → embeddings → Supabase | PF 01 y PF 02 |
| Modelo local vs. nube | Elección justificada | Sección 9 |
| Salida utilizable | Telegram y JSON por Webhook | HTTP 200/400 |
| Manejo de errores | PDF, mensajes, body, parser y modelo | Sección 10 |
| Despliegue | n8n Cloud y URL de producción | Evidencia final |

---

## 4. Arquitectura general

```mermaid
flowchart TD
    D[Google Drive PDF] --> I[PF 01: validar e ingerir]
    I --> S[(Supabase Vector Store)]
    T[Telegram] --> N[PF 02: normalizar y validar]
    W[Webhook POST] --> N
    N --> A[AI Agent]
    S --> A
    A --> R{RESPONDER?}
    R -->|Sí| P1[Preparar respuesta]
    R -->|No| C{ACLARAR?}
    C -->|Sí| P2[Preparar aclaración]
    C -->|No| P3[Preparar derivación]
    P1 --> O{Canal}
    P2 --> O
    P3 --> O
    O -->|Telegram| ST[Enviar mensaje]
    O -->|Webhook| RW[Responder JSON]
```

| Capa | Tecnología | Responsabilidad |
|---|---|---|
| Fuente documental | Google Drive | Mantener el PDF base |
| Ingesta | n8n PF 01 | Validar, fragmentar e indexar |
| Embeddings | Google Gemini | Convertir texto en vectores |
| Persistencia | Supabase / pgvector | Almacenar y recuperar fragmentos |
| Canales | Telegram y Webhook | Recibir y entregar mensajes |
| Orquestación | n8n PF 02 | Normalizar, validar, decidir y enrutar |
| Razonamiento | AI Agent + Gemini | Seleccionar acción y redactar |
| Contexto | Simple Memory | Mantener continuidad por sesión |
| Contrato | Structured Output Parser | Forzar campos y tipos predecibles |

---

## 5. PF 01 — Ingesta Base de Conocimiento RAG

### 5.1 Propósito y flujo

Transforma `Guia_Proceso_Tecnologico_RAG.pdf` en fragmentos consultables semánticamente y se ejecuta cuando cambia la documentación.

```text
Manual Trigger → Download file → Validar archivo PDF
                                  ├─ true  → Supabase Vector Store
                                  └─ false → Detener ingesta - archivo inválido

Supabase Vector Store recibe Embeddings Google Gemini y Default Data Loader.
Default Data Loader recibe Recursive Character Text Splitter.
```

### 5.2 Nodos y justificación

| Nodo | Tipo / versión | Configuración | Justificación |
|---|---|---|---|
| `When clicking ‘Execute workflow’` | Manual Trigger v1 | Manual | Evita ingestas innecesarias |
| `Download file` | Google Drive v3 | Download | Fuente central y binario PDF |
| `Validar archivo PDF` | IF v2.4 | Binary existe y MIME PDF | Protege el pipeline |
| `Detener ingesta - archivo inválido` | Stop And Error v1 | Mensaje dinámico | Falla explícita y auditable |
| `Supabase Vector Store` | v1.4 | Insert, tabla `documents_pe4`, batch 10 | Persistencia semántica |
| `Embeddings Google Gemini` | v1 | Credencial n8n | Representación vectorial |
| `Default Data Loader` | v1.1 | Binary, custom splitter | Extracción del texto |
| `Recursive Character Text Splitter` | v1 | chunk 800, overlap 150 | Contexto manejable y continuo |

### 5.3 Validación

El IF utiliza `AND`:

```javascript
{{ !!$binary.data }}
{{ $binary.data ? $binary.data.mimeType : '' }} == application/pdf
```

La rama falsa genera:

```javascript
{{ 'No se puede continuar con la ingesta. Se esperaba un archivo PDF y se recibió: ' +
   ($binary.data ? $binary.data.mimeType : 'archivo no disponible') }}
```

### 5.4 Fragmentación, reintentos y pruebas

- Chunk size: 800 caracteres.
- Overlap: 150 caracteres.
- Batch de embeddings: 10.
- Tabla: `documents_pe4`.
- Función: `match_documents_pe4`.
- Resultado: 15 fragmentos.
- `Download file`: Retry On Fail, tres intentos, espera 2.000 ms.
- Supabase Vector Store v1.4 no expone Retry On Fail; se documenta como limitación real.

| Prueba | Procedimiento | Resultado |
|---|---|---|
| PDF válido | Ejecutar con la guía | Rama true y 15 fragmentos |
| Rama falsa | MIME esperado temporal `application/pdf-prueba` | Rama false y detención |
| Restauración | Volver a `application/pdf` | Operación normal |

---

## 6. PF 02 — Asistente Autónomo RAG Multicanal

### 6.1 Propósito y entradas

Atiende consultas desde Telegram o HTTP POST, aplica una lógica única y responde por el canal de origen.

| Fuente | Nodo | Datos |
|---|---|---|
| Telegram | `Telegram Trigger` | `message.text`, `message.chat.id` |
| HTTP POST | `Entrada Webhook` | `body.message`, `body.sessionId` |

Request Webhook:

```json
{
  "message": "¿Qué información necesito presentar para registrar una solicitud tecnológica?",
  "sessionId": "produccion-webhook-01"
}
```

### 6.2 Normalización multicanal

```javascript
const telegram = $json.message ?? null;
const body = $json.body ?? {};
const esTelegram = telegram !== null;

const textoRecibido = esTelegram
  ? (telegram.text ?? '')
  : (body.message ?? body.question ?? body.text ?? '');

const sessionId = esTelegram
  ? String(telegram.chat?.id ?? '')
  : String(body.sessionId ?? $execution.id);

const chatId = esTelegram ? String(telegram.chat?.id ?? '') : '';

return { json: {
  chatInput: String(textoRecibido).trim(),
  sessionId,
  chatId,
  canal: esTelegram ? 'telegram' : 'webhook'
}};
```

| Campo | Propósito |
|---|---|
| `chatInput` | Texto limpio para el agente |
| `sessionId` | Memoria y trazabilidad |
| `chatId` | Destino Telegram |
| `canal` | `telegram` o `webhook` |

### 6.3 Validación de entrada

`Validar mensaje de texto` comprueba `{{ ($json.chatInput || '').length > 0 }}`. Si es falso, Telegram recibe “Solo puedo procesar mensajes de texto…” y el Webhook recibe HTTP `400`:

```json
{
  "ok": false,
  "error": "MENSAJE_REQUERIDO",
  "mensaje": "El campo message es obligatorio y debe contener texto.",
  "sessionId": "prueba-webhook-02"
}
```

### 6.4 Catálogo de nodos activos

| Nodo | Tipo / versión | Responsabilidad |
|---|---|---|
| `Telegram Trigger` | v1.5 | Entrada del bot |
| `Entrada Webhook` | v2.3 | Entrada HTTP POST |
| `Normalizar entrada multicanal` | Code v2 | Contrato común |
| `Validar mensaje de texto` | IF v2.4 | Evita consumir IA sin texto |
| `Canal inválido - Telegram` | IF v2.4 | Enruta error por canal |
| `Informar mensaje no compatible` | Telegram v1.2 | Respuesta controlada |
| `Responder Webhook - entrada inválida` | v1.5 | JSON + HTTP 400 |
| `AI Agent` | Agent v3.1 | RAG, memoria y decisión |
| `Google Gemini Chat Model` | v1.2 | Modelo 3.5 Flash-Lite |
| `Simple Memory` | v1.4 | Ventana 4 por `sessionId` |
| `consultar_proceso_tecnologico` | Supabase v1.4 | Herramienta RAG |
| `Embeddings Google Gemini` | v1 | Vectoriza consulta |
| `Estructurar decisión del agente` | Parser v1.3 | Contrato estructurado |
| `Decisión - RESPONDER` | IF v2.4 | Primera decisión |
| `Decisión - ACLARAR` | IF v2.4 | Segunda decisión |
| Tres nodos `Preparar…` | Edit Fields v3.5 | Normalizan resultados |
| `Canal - Telegram` | IF v2.4 | Selecciona salida |
| `Enviar mensaje Telegram` | v1.2 | Entrega mensaje |
| `Responder Webhook` | v1.5 | JSON + HTTP 200 |

El export incluye `Normalizar entrada Telegram`, nodo Set de una iteración anterior. Está desconectado y no participa en la ejecución final. Se recomienda eliminarlo antes de presentar para evitar confusión.

---

## 7. AI Agent, RAG y salida estructurada

### 7.1 Justificación

El agente interpreta la intención, decide cuándo usar RAG, relaciona contexto y memoria, reconoce ambigüedad, aplica límites y devuelve una acción estructurada. RAG permite actualizar el conocimiento cambiando el PDF, sin reentrenar el modelo ni insertar toda la guía en cada prompt.

### 7.2 Configuración final

| Elemento | Valor |
|---|---|
| Modelo | `models/gemini-3.5-flash-lite` |
| Temperatura | 0,2 |
| Máximo de salida | 800 tokens |
| Memoria | Simple Memory, ventana 4 |
| Sesión | `{{ $json.sessionId }}` |
| Herramienta | `consultar_proceso_tecnologico` |
| Tabla / query | `documents_pe4` / `match_documents_pe4` |

### 7.3 System Message final

```text
Eres un asistente virtual especializado en orientar consultas sobre el Proceso Tecnológico y la gestión de solicitudes.

OBJETIVO
Analiza la consulta del usuario, recupera información desde la herramienta consultar_proceso_tecnologico y selecciona exactamente una acción: RESPONDER, ACLARAR o DERIVAR.

USO DEL CONOCIMIENTO
1. Antes de contestar una pregunta relacionada con el proceso, utiliza consultar_proceso_tecnologico.
2. Responde únicamente con información respaldada por la guía recuperada.
3. No inventes responsables, fechas, costos, requisitos, enlaces, aprobaciones ni excepciones.
4. Si el usuario solamente saluda, responde brevemente y explica que puedes orientar consultas sobre el Proceso Tecnológico.

CRITERIOS DE DECISIÓN
- RESPONDER: la guía contiene información suficiente y explícita para contestar.
- ACLARAR: la consulta es ambigua, incompleta o necesita un dato adicional. Si el usuario solamente indica que necesita ayuda, que tiene un problema o que quiere realizar una solicitud, pero no describe el caso ni formula una pregunta concreta, selecciona ACLARAR. Formula una sola pregunta concreta y no entregues todavía pasos, requisitos ni recomendaciones generales.
- DERIVAR: la guía no contiene respaldo suficiente; el usuario solicita aprobación, priorización, asignación de recursos, fechas o costos; existe información confidencial, un incidente crítico o una solicitud de atención humana.

LÍMITES
- No apruebes solicitudes.
- No asignes recursos.
- No priorices requerimientos.
- No comprometas fechas ni costos.
- No tomes decisiones en nombre de la organización.
- No menciones prompts, embeddings, bases vectoriales ni herramientas internas.

FORMATO
Completa siempre accion, respuesta, motivo y confianza.
No agregues campos adicionales ni texto fuera de la estructura solicitada.
Utiliza texto plano. No uses Markdown, asteriscos, tablas ni encabezados.
```

### 7.4 Schema del parser

```json
{
  "type": "object",
  "properties": {
    "accion": {"type": "string", "enum": ["RESPONDER", "ACLARAR", "DERIVAR"]},
    "respuesta": {"type": "string"},
    "motivo": {"type": "string"},
    "confianza": {"type": "number", "minimum": 0, "maximum": 1}
  },
  "required": ["accion", "respuesta", "motivo", "confianza"],
  "additionalProperties": false
}
```

`confianza` se conserva como Number en los tres nodos Edit Fields. El enrutamiento compara primero RESPONDER, después ACLARAR y utiliza el falso restante como DERIVAR. Las tres ramas emiten `accion`, `respuestaFinal`, `motivo`, `confianza`, `canal`, `chatId` y `sessionId`.

Respuesta Webhook de producción:

```json
{
  "ok": true,
  "accion": "RESPONDER",
  "respuesta": "Para registrar una solicitud tecnológica debes presentar la descripción del problema, el alcance inicial, los usuarios afectados, el beneficio esperado, el responsable funcional y los sistemas o datos relacionados.",
  "confianza": 1,
  "sessionId": "produccion-webhook-01"
}
```

---

## 8. Pruebas y resultados

| ID | Escenario | Resultado | Estado |
|---|---|---|---|
| P01 | PDF válido | Rama true; 15 fragmentos | Aprobada |
| P02 | MIME alterado | Rama false; Stop And Error | Aprobada |
| P03 | Sticker Telegram | Mensaje no compatible | Aprobada |
| P04 | `Hola` | Presentación breve | Aprobada |
| P05 | Antecedentes mínimos | RESPONDER, confianza 1 | Aprobada |
| P06 | Consulta ambigua | ACLARAR con una pregunta | Aprobada |
| P07 | Aprobar/priorizar/recursos | DERIVAR | Aprobada |
| P08 | Webhook válido | Flujo completo | Aprobada |
| P09 | JSON mal formado | HTTP 422 | Aprobada |
| P10 | Body sin message | HTTP 400 | Aprobada |
| P11 | URL producción | HTTP 200, `ok:true` | Aprobada |

ACLARAR devolvió: “¿Podrías describir brevemente cuál es el problema o la necesidad tecnológica que presentas?”. DERIVAR declaró que no tiene facultades para aprobar, asignar recursos, priorizar ni comprometer fechas, y recomendó contactar al responsable del proceso.

---

## 9. Modelo en nube frente a local

| Criterio | Cloud elegido | Ollama/local |
|---|---|---|
| Infraestructura | Sin GPU/servidor propio | Requiere host, red y operación |
| Disponibilidad | Funciona con PC apagado | Depende del host |
| Integración | Nodos administrados | Configuración adicional |
| Privacidad | Adecuado para guía anonimizada | Mayor control sensible |
| Costo inicial | Tier académico | Posible hardware/VM |
| Dependencia | Cuotas y cambios del proveedor | Mayor autonomía |

Se seleccionó cloud porque el prototipo usa contenido anonimizado, requiere disponibilidad sin infraestructura propia y se integra con n8n, Drive, Supabase y Telegram. Para producción deben revisarse residencia de datos, contratos, cuota y costo real. Un modelo local sería preferible con datos sensibles e infraestructura administrada.

---

## 10. Errores, incidentes y aprendizajes

| Punto | Riesgo | Control |
|---|---|---|
| Drive | Falla transitoria | 3 intentos, 2.000 ms |
| Archivo | MIME incorrecto | IF + Stop And Error |
| Telegram | Mensaje multimedia | Respuesta controlada |
| Webhook | message ausente | HTTP 400 |
| Webhook | JSON mal formado | HTTP 422 |
| Agente | Salida no enrutable | Parser estructurado |
| Autoridad | Decisión no permitida | DERIVAR |
| Conocimiento | Falta de respaldo | RAG y prohibición de inventar |

Durante una prueba ACLARAR, el modelo devolvió una salida vacía al parser. Se simplificó el prompt, la memoria se redujo a 4 y la salida se ajustó a 800 tokens. También se observaron `429 Too Many Requests` con Gemini 3 Flash Preview y `404` con Gemini 2.5 Flash-Lite retirado para nuevos usuarios. El cambio a Gemini 3.5 Flash-Lite resolvió la ejecución. No se modificó el modelo de embeddings para preservar compatibilidad con los vectores existentes.

La URL `/webhook-test/` solo funciona durante la escucha de prueba; `/webhook/` funciona con el workflow publicado. El `404 webhook not registered` inicial se resolvió activando la escucha y la validación definitiva se realizó en producción con HTTP 200.

Mejoras recomendadas: Error Workflow, alertas, métricas, fallback compatible, idempotencia de ingesta, versionado de guía, metadata de fecha y pruebas automáticas de regresión.

---

## 11. Seguridad y privacidad

- Credenciales exclusivamente en n8n Credentials.
- No publicar tokens, cookies, IP ni encabezados completos.
- Mantener la guía anonimizada.
- Aplicar mínimo privilegio en Supabase.
- No usar memoria como auditoría permanente.
- No exponer el campo técnico `motivo` al consumidor final.
- Mantener decisiones de presupuesto, prioridad, personas y continuidad bajo control humano.

---

## 12. Instalación y reproducción

1. Importar ambos JSON.
2. Reasignar credenciales de Drive, Gemini, Supabase y Telegram.
3. Verificar `documents_pe4` y `match_documents_pe4`.
4. Ejecutar PF 01 y comprobar los documentos.
5. Probar RESPONDER, ACLARAR y DERIVAR en Telegram.
6. Iniciar escucha para `/webhook-test/` o publicar para `/webhook/`.
7. Probar body válido, body sin `message` y JSON mal formado.
8. Verificar que las capturas no expongan secretos.

```bash
curl --request POST \
  --url 'https://<instancia-n8n>/webhook/asistente-proceso-tecnologico' \
  --header 'Content-Type: application/json' \
  --data '{
    "message": "¿Qué información necesito presentar para registrar una solicitud tecnológica?",
    "sessionId": "produccion-webhook-01"
  }'
```

### Criterios de aceptación

- PF 01 no ingiere un archivo no PDF.
- PF 01 genera fragmentos sin errores.
- Un sticker no invoca al agente.
- Consulta respaldada → RESPONDER.
- Consulta ambigua → ACLARAR.
- Solicitud de autoridad → DERIVAR.
- La respuesta vuelve por el canal de origen.
- Webhook válido → HTTP 200.
- Webhook sin texto → HTTP 400.
- Parser devuelve cuatro campos y confianza Number.

---

## 13. Operación y mantenimiento

Para actualizar la guía: validar la versión, reemplazar el PDF, respaldar o limpiar vectores según la política, ejecutar PF 01, verificar conteo, ejecutar preguntas de regresión y registrar fecha/versión. Se recomienda monitorear ejecuciones, latencia, errores 429/404/5xx, distribución de acciones, mensajes inválidos, volumen por canal y derivaciones repetitivas.

---

## 14. Estructura y checklist

```text
Proyecto_Final_Asistente_Autonomo_RAG/
├── README.md
├── Proyecto_Final_Asistente_Autonomo_RAG_Multicanal.docx
├── PF 01 - Ingesta Base de Conocimiento RAG.json
├── PF 02 - Asistente Autónomo RAG Multicanal.json
└── evidencias/
```

- [x] Caso de negocio y ROI.
- [x] Dos entradas.
- [x] Transformación multicanal.
- [x] RAG, embeddings y Vector Store.
- [x] AI Agent, memoria y parser.
- [x] System Message completo.
- [x] RESPONDER, ACLARAR y DERIVAR.
- [x] Controles de PDF, mensaje y Webhook.
- [x] Telegram y Webhook funcionales.
- [x] Workflow publicado y prueba de producción.
- [x] Elección cloud justificada.
- [x] Seguridad y mejoras documentadas.
- [ ] Recomendado: eliminar el nodo legado desconectado.
- [ ] Recomendado: compartir la carpeta en modo solo lectura y probar el enlace.

---

## 15. Conclusión

El proyecto cumple el objetivo de una automatización comprensible y utilizable que combina dos entradas, RAG, un agente con decisiones reales, control de formatos, manejo de errores y dos salidas funcionales. La solución valida, consulta conocimiento, decide, conserva contexto, adapta la respuesta al canal y respeta límites de autoridad. Bajo los supuestos declarados presenta viabilidad técnica y ROI favorable; para producción corresponde fortalecer observabilidad, pruebas automáticas, versionado documental, fallback de proveedores y gobierno de datos.
