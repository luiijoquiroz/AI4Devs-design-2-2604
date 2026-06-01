# User Stories, Backlog y Tickets de Trabajo — LTI ATS

**Autor:** Luis Quiroz (LJQR)  
**Fecha:** 2026-05-31  
**Fuentes:** `LTI-LJQR.md`, `LTI-LJQR-architecture.md`, `LTI-LJQR-PRD.md`  
**Stack de referencia:** Lambda + API Gateway + DynamoDB + Step Functions + EventBridge + SQS + SES + S3 + CloudFront — Node.js/TypeScript + AWS SDK v3 — Terraform — React (frontend, rol colaborativo)

---

## Sección 1 — User Stories

### Plantilla común (aplicada uniformemente a todas las User Stories)

```
ID          : US-XX
Título      : [nombre corto descriptivo]
Historia    : Como [rol], quiero [acción] para [beneficio].
Criterios de aceptación:
  Escenario A — [descripción]:
    Given  [precondición]
    When   [acción]
    Then   [resultado esperado]
  (repetir por cada escenario relevante)
INVEST:
  - Independiente : [sí/no — justificación]
  - Negociable    : [sí/no — justificación]
  - Valiosa       : [sí/no — justificación]
  - Estimable     : [sí/no — justificación]
  - Small         : [sí/no — justificación]
  - Testeable     : [sí/no — justificación]
Prioridad MoSCoW : [Must / Should / Could / Won't]
Referencia PRD   : [fases y casos de uso relacionados]
```

---

### US-01 — Crear y aprobar requisición de empleo

```
ID          : US-01
Título      : Crear y aprobar requisición de empleo
Historia    : Como Reclutador, quiero crear una requisición de empleo con título, departamento,
              perfil requerido y rango salarial para iniciar formalmente el proceso de contratación
              con la aprobación del Hiring Manager.
```

**Criterios de aceptación:**

**Escenario A — Creación exitosa de requisición:**
```gherkin
Given  un Reclutador autenticado con rol RECRUITER en tenant T-001
When   envía POST /tenants/{tenantId}/requisitions con body válido
       { title, department, required_profile, salary_min, salary_max }
Then   se crea un registro en DynamoDB con
         pk = "TENANT#T-001", sk = "REQ#{reqId}"
         status = "DRAFT"
       y la respuesta HTTP es 201 con { requisitionId, status: "DRAFT" }
```

**Escenario B — Notificación al Hiring Manager:**
```gherkin
Given  una requisición en estado DRAFT existe para el tenant T-001
When   el Reclutador la envía a aprobación (PUT /requisitions/{reqId}/submit)
Then   el Sistema publica un evento "requisition.submitted" en EventBridge
       y el Hiring Manager recibe una notificación por email con enlace de revisión
```

**Escenario C — Aprobación por el Hiring Manager:**
```gherkin
Given  una requisición en estado PENDING_APPROVAL
When   el Hiring Manager llama PUT /requisitions/{reqId}/approve
Then   el estado cambia a APPROVED en DynamoDB
       y el Reclutador recibe notificación de aprobación
       y la respuesta HTTP es 200 con { status: "APPROVED" }
```

**Escenario D — Rechazo con comentario:**
```gherkin
Given  una requisición en estado PENDING_APPROVAL
When   el Hiring Manager llama PUT /requisitions/{reqId}/reject con { comment }
Then   el estado cambia a REJECTED y el campo rejection_comment queda persistido
       y el Reclutador recibe el comentario de rechazo
```

**Escenario E — Validación de campos obligatorios:**
```gherkin
Given  un Reclutador autenticado
When   envía POST /requisitions con body incompleto (title ausente)
Then   la respuesta es 400 con { error: "VALIDATION_ERROR", fields: ["title"] }
       y no se crea ningún registro en DynamoDB
```

```
INVEST:
  - Independiente : Sí — no depende de vacante publicada ni de candidatos; es el punto de entrada del flujo.
  - Negociable    : Sí — el flujo de aprobación puede simplificarse (auto-aprobación) en configuraciones de tenant.
  - Valiosa       : Sí — habilita el flujo de contratación completo; sin US-01 no hay vacante.
  - Estimable     : Sí — 2 Lambdas (requisition CRUD + notificación), DynamoDB, EventBridge.
  - Small         : Sí — cabe en un sprint de 2 semanas.
  - Testeable     : Sí — criterios en Gherkin objetivamente verificables con comandos AWS CLI y tests unitarios.
Prioridad MoSCoW : Must
Referencia PRD   : UC-01, Feature #1, Fases 09 (Lambda Tenants), 10 (Lambda Requisitions)
```

---

### US-02 — Generar Job Description con asistente IA y detección de sesgo

```
ID          : US-02
Título      : Generar JD asistido por IA con detección de sesgo
Historia    : Como Reclutador, quiero generar automáticamente una descripción de puesto (JD) a partir
              de la requisición aprobada, con detección de lenguaje sesgado incluida, para publicar
              ofertas más inclusivas en menos tiempo.
```

**Criterios de aceptación:**

**Escenario A — Generación exitosa de JD:**
```gherkin
Given  una requisición en estado APPROVED con { title, department, required_profile }
When   el Reclutador llama POST /requisitions/{reqId}/generate-jd
Then   la Lambda JD Generator invoca la API LLM con los datos de la requisición
       y devuelve { job_description: string, detected_biases: string[], suggestions: string[] }
       en respuesta HTTP 200 en menos de 10 segundos
```

**Escenario B — Detección de sesgo identificado:**
```gherkin
Given  una requisición cuyo required_profile contiene frases con potencial sesgo de género
When   se llama el endpoint de generación de JD
Then   detected_biases contiene al menos una entrada con { phrase, category, suggestion }
       y suggestions contiene alternativas neutras para cada sesgo detectado
```

**Escenario C — Fallo del proveedor LLM:**
```gherkin
Given  la API LLM no está disponible (timeout o error 5xx)
When   se llama POST /requisitions/{reqId}/generate-jd
Then   la respuesta es 502 con { error: "AI_SERVICE_UNAVAILABLE" }
       y no se persiste ningún JD en DynamoDB
```

```
INVEST:
  - Independiente : Sí — es un flujo síncrono aislado; el JD generado puede editarse manualmente.
  - Negociable    : Sí — puede entregarse primero sin detección de sesgo y añadirse en iteración posterior.
  - Valiosa       : Sí — reduce tiempo de redacción de JD y mejora inclusión (diferencial competitivo de LTI).
  - Estimable     : Sí — 1 Lambda síncrona + integración LLM API + manejo de errores.
  - Small         : Sí — alcance acotado: 1 endpoint REST, 1 Lambda.
  - Testeable     : Sí — criterios verificables con mocks del LLM en tests unitarios y respuesta HTTP comprobable.
Prioridad MoSCoW : Should
Referencia PRD   : Feature #16, UC-01 paso 2, Fase 26 (lambda-jd-generator)
```

---

### US-03 — Publicar vacante en múltiples job boards con un clic

```
ID          : US-03
Título      : Publicar vacante en job boards con un clic
Historia    : Como Reclutador, quiero publicar una vacante aprobada en los job boards configurados
              con una sola acción para maximizar el alcance sin trabajo duplicado en cada plataforma.
```

**Criterios de aceptación:**

**Escenario A — Publicación exitosa:**
```gherkin
Given  una requisición en estado APPROVED y un Reclutador autenticado
When   el Reclutador llama POST /requisitions/{reqId}/postings
       con body { channels: ["linkedin", "indeed", "careers_page"] }
Then   se crea un registro JOB_POSTING en DynamoDB con
         pk = "TENANT#{tenantId}", sk = "POST#{postId}"
         status = "PUBLISHED"
       y se envía un evento a EventBridge para que el Integration Hub
       procese la publicación en cada canal de forma asíncrona
       y la respuesta HTTP es 201 con { postingId, status: "PUBLISHED" }
```

**Escenario B — Confirmación de publicación externa (supuesto):**
```gherkin
Given  el Integration Hub recibe el evento de publicación
When   el Lambda integration-hub procesa el evento para cada canal
Then   actualiza el campo channel_status del JOB_POSTING con
       { channel: "linkedin", status: "CONFIRMED" | "FAILED", external_id }
       (* supuesto: la integración real con job boards está fuera de alcance del MVP;
          el stub registra CONFIRMED para todos los canales configurados)
```

**Escenario C — Intento de publicar sin aprobación:**
```gherkin
Given  una requisición en estado DRAFT o PENDING_APPROVAL
When   el Reclutador intenta crear un posting
Then   la respuesta es 409 con { error: "REQUISITION_NOT_APPROVED" }
       y no se crea ningún JOB_POSTING
```

```
INVEST:
  - Independiente : Sí — requiere US-01 (requisición aprobada) pero no depende de US-02 ni US-04.
  - Negociable    : Sí — la integración real con job boards es un stub en MVP; la publicación en portal de carreras es el mínimo.
  - Valiosa       : Sí — sin publicación no hay candidatos; es el paso que abre el embudo.
  - Estimable     : Sí — 1 Lambda, DynamoDB write, evento EventBridge, stub Integration Hub.
  - Small         : Sí — cabe en sprint, la integración real de job boards está declarada fuera de alcance.
  - Testeable     : Sí — JOB_POSTING verificable en DynamoDB con AWS CLI; evento comprobable en EventBridge.
Prioridad MoSCoW : Must
Referencia PRD   : Feature #4, UC-01 pasos 4-6, Fases 11 (lambda-postings), 35 (integration-hub stub)
```

---

### US-04 — Aplicar a una vacante y recibir confirmación automática

```
ID          : US-04
Título      : Aplicar a vacante y recibir confirmación automática
Historia    : Como Candidato, quiero aplicar a una vacante publicada completando un formulario
              y adjuntando mi CV para recibir confirmación inmediata de que mi candidatura fue recibida.
```

**Criterios de aceptación:**

**Escenario A — Aplicación exitosa:**
```gherkin
Given  una vacante publicada con postingId P-001 accesible sin autenticación
When   el Candidato envía POST /postings/{postId}/applications
       con multipart/form-data: { name, email, phone, cv_file (PDF ≤ 5 MB), answers[] }
Then   el CV es almacenado en S3 bajo la clave "raw/{tenantId}/{appId}/cv.pdf"
       y se crea APPLICATION en DynamoDB con
         pk = "POSTING#P-001", sk = "APP#{appId}"
         status = "RECEIVED"
       y se publica evento "application.received" en EventBridge
       y la respuesta HTTP es 201 con { applicationId }
```

**Escenario B — Envío de email de confirmación al candidato:**
```gherkin
Given  un evento "application.received" fue publicado
When   la Lambda de notificaciones procesa el evento
Then   el Candidato recibe un email via SES con:
       asunto "Hemos recibido tu candidatura para [título de la vacante]"
       y cuerpo con applicationId visible
       en menos de 30 segundos tras la aplicación
```

**Escenario C — Rechazo por tamaño de archivo:**
```gherkin
Given  una vacante publicada
When   el Candidato adjunta un CV de más de 5 MB
Then   la respuesta es 413 con { error: "FILE_TOO_LARGE", max_bytes: 5242880 }
       y no se almacena ningún archivo en S3 ni se crea ningún registro en DynamoDB
```

**Escenario D — Candidatura duplicada:**
```gherkin
Given  el Candidato con email "test@example.com" ya tiene una APPLICATION ACTIVE
       para el postingId P-001
When   intenta aplicar de nuevo al mismo posting
Then   la respuesta es 409 con { error: "DUPLICATE_APPLICATION" }
```

```
INVEST:
  - Independiente : Sí — el candidato aplica sin necesidad de que exista el pipeline de IA.
  - Negociable    : Sí — la confirmación por email puede diferirse; el mínimo es el 201 + DynamoDB write.
  - Valiosa       : Sí — es el punto de entrada de candidatos; sin US-04 no hay embudo de selección.
  - Estimable     : Sí — 1 Lambda pública (sin auth), S3 upload, DynamoDB write, EventBridge publish, SES email.
  - Small         : Sí — alcance acotado aunque tiene varias integraciones, cabe en sprint.
  - Testeable     : Sí — todos los criterios verificables con comandos AWS CLI y HTTP responses.
Prioridad MoSCoW : Must
Referencia PRD   : Feature #5, UC-03 pasos 1-2, Fases 13 (lambda-applications public), 28-29 (notifications)
```

---

### US-05 — Screening automático por IA: parsing de CV y scoring de candidatos

```
ID          : US-05
Título      : Screening automático por IA: parsing de CV y fit scoring
Historia    : Como Reclutador, quiero que el sistema analice automáticamente cada CV recibido,
              extraiga el perfil del candidato y calcule un fit score respecto a los requisitos
              de la vacante para revisar primero los candidatos más adecuados sin leer cada CV
              manualmente.
```

**Criterios de aceptación:**

**Escenario A — Activación del pipeline IA tras recibir aplicación:**
```gherkin
Given  se publicó el evento "application.received" en EventBridge con { applicationId, postingId }
When   la regla de EventBridge enruta el evento a la cola SQS lti-ats-{env}-cv-queue
Then   el mensaje aparece en la cola SQS en menos de 5 segundos
       con body { applicationId, tenantId, postingId }
```

**Escenario B — Ejecución completa del pipeline Step Functions:**
```gherkin
Given  la Lambda cv-consumer recibe un mensaje de la cola SQS
When   invoca sfn:StartExecution con el ARN de la Express Workflow
Then   la máquina de estados ejecuta las tres tareas en secuencia:
       CvParser → CandidateScorer → ResultsPersistor
       y el estado final de la ejecución es SUCCEEDED en menos de 60 segundos
```

**Escenario C — Persistencia del resultado de IA:**
```gherkin
Given  la ejecución del Step Functions fue SUCCEEDED
When   la Lambda results-persistor escribe el resultado
Then   existe un ítem en DynamoDB con
         pk = "APP#{appId}", sk = "AI_RESULT"
         con atributos: fit_score (número 0-100), parsed_skills (lista),
         experience_years (número), score_explanation (string)
       y el ítem APPLICATION tiene el campo ai_score actualizado
```

**Escenario D — Knockout automático previo al pipeline IA:**
```gherkin
Given  el posting P-001 tiene knockout_rules: [{ field: "work_permit", required: true }]
  And  el Candidato respondió work_permit = false en el formulario
When   la Lambda de aplicaciones evalúa las knockout rules
Then   APPLICATION.status = "AUTO_DISQUALIFIED"
       y no se publica el evento "application.received" (no se activa el pipeline IA)
       y se publica el evento "application.disqualified" para envío de email de rechazo
```

**Escenario E — Reintento ante fallo del proveedor LLM:**
```gherkin
Given  la Lambda cv-parser recibe un error 429 o 5xx de la API LLM
When   Step Functions aplica la política de retry (MaxAttempts=2, BackoffRate=2)
Then   reintenta la tarea hasta 2 veces con espera exponencial
       y si los 2 reintentos fallan, la ejecución termina en estado FAILED
       y el APPLICATION.status se actualiza a "AI_PROCESSING_FAILED"
```

```
INVEST:
  - Independiente : Sí — el pipeline asíncrono se activa por evento; no bloquea el flujo de aplicación.
  - Negociable    : Sí — el fit score puede entregarse primero sin score_explanation; el ranking se añade luego.
  - Valiosa       : Sí — es el diferencial principal de LTI; elimina el screening manual, mayor ahorro de tiempo.
  - Estimable     : Sí — 5 componentes identificados (EventBridge rule, SQS consumer, 3 Lambdas de Step Functions) + ASL.
  - Small         : Sí — el pipeline está desacoplado; cada Lambda es un ticket independiente.
  - Testeable     : Sí — criterios verificables: Step Functions execution status, DynamoDB item, SQS queue depth.
Prioridad MoSCoW : Must
Referencia PRD   : Feature #3, Feature #9, UC-03, Fases 21-25 (cv-parser, scorer, persistor, state machine, consumer)
```

---

### US-06 — Gestionar candidatos en pipeline Kanban colaborativo en tiempo real

```
ID          : US-06
Título      : Gestionar candidatos en pipeline Kanban con visibilidad en tiempo real
Historia    : Como Reclutador, quiero ver el estado de todos los candidatos en un tablero Kanban
              compartido y moverlos entre etapas para que el Hiring Manager y yo tengamos siempre
              la misma vista actualizada del proceso sin necesidad de enviar emails de estado.
```

**Criterios de aceptación:**

**Escenario A — Mover candidato a siguiente etapa:**
```gherkin
Given  un Reclutador autenticado y una APPLICATION en etapa "SCREENING"
When   llama PUT /applications/{appId}/pipeline-card
       con body { targetStageId, comment? }
Then   se crea un PIPELINE_CARD en DynamoDB con
         pk = "APP#{appId}", sk = "CARD#{ISO8601timestamp}"
         stageId = targetStageId, moved_by = userId
       y se publica evento "card.moved" en EventBridge
       y la respuesta HTTP es 200 con { cardId, stageId }
```

**Escenario B — Actualización en tiempo real via WebSocket:**
```gherkin
Given  el Hiring Manager tiene una conexión WebSocket activa registrada en DynamoDB
  And  el Reclutador mueve un candidato de etapa
When   la Lambda broadcast recibe el evento "card.moved"
Then   la Lambda envía el payload { applicationId, candidateName, fromStage, toStage }
       a todos los connectionIds activos del tenant via ApiGatewayManagementApiClient
       y el cliente React del Hiring Manager actualiza el board sin recargar la página
```

**Escenario C — Limpieza de conexiones obsoletas:**
```gherkin
Given  un connectionId registrado en DynamoDB con TTL expirado (24h inactivo)
When   la Lambda broadcast intenta enviarle un mensaje y recibe GoneException
Then   elimina el ítem de DynamoDB para ese connectionId
       y continúa el broadcast al resto de conexiones activas
```

```
INVEST:
  - Independiente : Sí — el Kanban funciona sin el pipeline IA; el score de IA es una columna adicional opcional.
  - Negociable    : Sí — la actualización en tiempo real (WebSocket) puede diferirse; el Kanban puede funcionar con polling primero.
  - Valiosa       : Sí — es la funcionalidad más usada diariamente y el principal driver de adopción según Feature #2.
  - Estimable     : Sí — Lambda CRUD pipeline card + EventBridge + WebSocket broadcast; arquitectura clara en el PRD.
  - Small         : Sí — el Kanban CRUD y el WebSocket son stories separadas; esta cubre el CRUD + broadcast.
  - Testeable     : Sí — DynamoDB item, HTTP 200, WebSocket message entregado verificables.
Prioridad MoSCoW : Must
Referencia PRD   : Feature #2, UC-02, Fases 19 (lambda-pipeline), 31-33 (WebSocket connect/broadcast)
```

---

### US-07 — Evaluar candidato con scorecard estructurado

```
ID          : US-07
Título      : Evaluar candidato con scorecard estructurado
Historia    : Como Hiring Manager, quiero completar un scorecard de evaluación por competencias
              para un candidato entrevistado para que el Reclutador consolide todas las evaluaciones
              en un solo lugar y la decisión de avance sea objetiva y documentada.
```

**Criterios de aceptación:**

**Escenario A — Creación de scorecard:**
```gherkin
Given  un Hiring Manager autenticado y una INTERVIEW con interviewId I-001 en estado COMPLETED
When   llama POST /interviews/{interviewId}/scorecards
       con body { competencies: [{ name, score (1-5), comment }] }
Then   se crea un SCORECARD en DynamoDB con
         pk = "INTERVIEW#I-001", sk = "SCORECARD#{evaluatorId}"
       y la respuesta HTTP es 201 con { scorecardId }
```

**Escenario B — Solo un scorecard por entrevistador:**
```gherkin
Given  el Hiring Manager ya creó un scorecard para interviewId I-001
When   intenta crear un segundo scorecard para la misma entrevista
Then   la respuesta es 409 con { error: "SCORECARD_ALREADY_EXISTS" }
```

**Escenario C — Consolidación de puntuaciones:**
```gherkin
Given  existen 2 scorecards para la misma APPLICATION (de Reclutador e Hiring Manager)
When   el Reclutador llama GET /applications/{appId}/scorecard-summary
Then   la respuesta incluye { average_score, scorecards: [...], recommendation: "ADVANCE" | "REJECT" | "HOLD" }
```

```
INVEST:
  - Independiente : Sí — no depende de US-05 (el score IA es complementario al scorecard humano).
  - Negociable    : Sí — la recomendación automática puede eliminarse; la consolidación manual es suficiente para MVP.
  - Valiosa       : Sí — elimina el feedback informal por email; estructura la decisión colaborativa.
  - Estimable     : Sí — 1 Lambda interviews + 1 Lambda scorecards; DynamoDB well-defined key patterns.
  - Small         : Sí — alcance acotado a 2 endpoints y sus modelos de datos.
  - Testeable     : Sí — DynamoDB items verificables; respuestas HTTP con criterios numéricos objetivos.
Prioridad MoSCoW : Should
Referencia PRD   : Feature #6, UC-02 pasos 5-6, Fases 17 (lambda-interviews), 18 (lambda-scorecards)
```

---

### US-08 — Generar y gestionar oferta económica al candidato seleccionado

```
ID          : US-08
Título      : Generar y enviar oferta económica al candidato
Historia    : Como Reclutador, quiero generar una carta de oferta para el candidato seleccionado,
              obtener la aprobación interna y enviarla por email para cerrar el proceso de
              contratación dentro del mismo sistema sin herramientas externas.
```

**Criterios de aceptación:**

**Escenario A — Creación de oferta:**
```gherkin
Given  una APPLICATION en etapa "FINAL_INTERVIEW" y un Reclutador autenticado
When   llama POST /applications/{appId}/offers
       con body { salary, start_date, benefits, expiry_date }
Then   se crea un OFFER en DynamoDB con
         pk = "APP#{appId}", sk = "OFFER"
         status = "PENDING_APPROVAL"
       y la respuesta HTTP es 201 con { offerId }
```

**Escenario B — Envío de oferta al candidato:**
```gherkin
Given  una OFFER en estado APPROVED
When   el Reclutador llama POST /offers/{offerId}/send
Then   se envía email via SES al Candidato con el PDF de la carta de oferta
       y OFFER.status cambia a "SENT"
       y se registra sent_at en el ítem de DynamoDB
```

**Escenario C — Aceptación de oferta por el candidato:**
```gherkin
Given  el Candidato accede al enlace de respuesta de la oferta
When   confirma la aceptación (PUT /offers/{offerId}/respond con { decision: "ACCEPTED" })
Then   OFFER.status = "ACCEPTED"
       y APPLICATION.status = "HIRED"
       y se publica evento "offer.accepted" en EventBridge
       y el Reclutador recibe notificación de aceptación
```

**Escenario D — Expiración de oferta:**
```gherkin
Given  una OFFER con expiry_date en el pasado y status = "SENT"
When   la Lambda de ofertas evalúa la expiración (invocada por EventBridge schedule)
Then   OFFER.status cambia a "EXPIRED"
       y el Reclutador recibe notificación de oferta expirada sin respuesta
```

```
INVEST:
  - Independiente : Sí — no depende de US-05 ni US-07; puede usarse con decisiones de avance manuales.
  - Negociable    : Sí — el PDF de la carta y la firma electrónica son opcionales para MVP; el email con contenido inline es suficiente.
  - Valiosa       : Sí — cierra el ciclo dentro del ATS; sin gestión de oferta el proceso termina fuera del sistema.
  - Estimable     : Sí — 1 Lambda offers, SES, EventBridge schedule, DynamoDB writes bien definidos.
  - Small         : Sí — alcance claro; la generación de PDF es negociable y puede diferirse.
  - Testeable     : Sí — DynamoDB status, SES email, HTTP responses verificables.
Prioridad MoSCoW : Should
Referencia PRD   : Feature #11, Customer Journey Fase 5, Fase 20 (lambda-offers)
```

---

## Sección 2 — Product Backlog Priorizado

**Metodología:** MoSCoW (Must Have / Should Have / Could Have / Won't Have)

**Criterios de clasificación:**
- **Must:** sin esta US el flujo mínimo viable de reclutamiento (apertura → publicación → aplicación → screening → oferta) no puede completarse.
- **Should:** mejora significativa de calidad de decisión o experiencia de usuario; no bloquea el MVP pero su ausencia reduce la propuesta de valor diferencial de LTI.
- **Could:** añade valor diferencial avanzado; técnicamente viable pero diferible sin riesgo sobre el MVP.
- **Won't (now):** explícitamente fuera de alcance del primer ciclo de entrega, declarado en los Non-goals del PRD.

| # | User Story | Categoría | Criterio principal | Dependencias | Justificación |
|---|---|---|---|---|---|
| 1 | US-01 — Crear y aprobar requisición | **Must** | Punto de entrada del proceso; sin vacante no hay embudo | — | Todo el flujo depende de que exista una requisición aprobada |
| 2 | US-03 — Publicar vacante en job boards | **Must** | Sin publicación no hay candidatos; abre el embudo | US-01 | La publicación (aunque sea stub) es necesaria para recibir aplicaciones |
| 3 | US-04 — Aplicar a vacante + confirmación | **Must** | Punto de entrada del candidato; sin aplicación no hay pipeline | US-03 | Es el único punto de contacto del Candidato con el sistema |
| 4 | US-05 — Screening automático IA (parsing + scoring) | **Must** | Diferencial principal de LTI; elimina el screening manual | US-04 | Sin IA el sistema es un ATS tradicional sin ventaja competitiva |
| 5 | US-06 — Pipeline Kanban en tiempo real | **Must** | Funcionalidad más usada diariamente; driver de adopción | US-04 | Sin pipeline el Reclutador no puede gestionar el avance de candidatos |
| 6 | US-07 — Scorecard estructurado | **Should** | Estructura la evaluación humana; complementa el score IA | US-06 | Elimina feedback informal; necesario para decisiones de calidad pero el proceso funciona sin él |
| 7 | US-08 — Oferta económica y cierre | **Should** | Cierra el ciclo dentro del ATS; sin ello el cierre es manual | US-06 | Alto valor de completitud del ciclo; diferible si el equipo puede usar email externo temporalmente |
| 8 | US-02 — JD con IA y detección de sesgo | **Should** | Diferencial de calidad de oferta; mejora inclusión | US-01 | Aporta ventaja competitiva en inclusión pero el JD puede redactarse manualmente |
| 9 | Comunicaciones automatizadas con candidatos | **Could** | Mejora experiencia del candidato; libera tiempo de HR | US-04 | Las notificaciones básicas (confirmación de aplicación) son Must; las plantillas avanzadas son Could |
| 10 | Portal de carreras con marca empleadora | **Could** | Refuerza employer brand; aplicaciones directas sin job board | US-03 | S3 + CloudFront ya están en el PRD (Fase 34); requiere trabajo de diseño adicional |
| 11 | Detección de sesgo en tiempo real en formularios | **Could** | Extensión de US-02; bias detection en campos de texto | US-02 | La Fase 27 (lambda-bias-detector) está en el PRD; requiere integración frontend adicional |
| 12 | Analítica de reclutamiento (dashboards) | **Won't** | Declarado Non-goal en el PRD | — | Requiere datos acumulados + capa de reporting; fuera de alcance MVP |
| 13 | Integración real con job boards (LinkedIn, Indeed) | **Won't** | Declarado Non-goal en el PRD (Fase 35 es stub) | — | Requiere contratos con proveedores y APIs propietarias |
| 14 | Módulo de autenticación (login, refresh JWT) | **Won't** | Declarado Non-goal en el PRD (Supuesto S8) | — | JWT secret externo gestionado fuera del scope del ATS |
| 15 | Integración con HRIS y onboarding | **Won't** | Declarado Non-goal en el PRD | — | Complejidad de integraciones enterprise fuera del MVP |

---

## Sección 3 — Experimentación de Prompts para Generación del Backlog

A continuación se presentan tres variantes de prompt utilizadas para generar el backlog priorizado de esta sección, con análisis comparativo y conclusiones.

---

### Prompt A — Minimal / Genérico

```
Dado el siguiente listado de funcionalidades de un ATS SaaS llamado LTI,
genera un product backlog priorizado usando metodología MoSCoW.

Funcionalidades:
1. Gestión de vacantes y requisiciones
2. Pipeline visual Kanban por etapas
3. Parsing de CV y extracción de datos
4. Publicación multicanal de ofertas
5. Formularios de aplicación y knockout questions
6. Herramientas de colaboración (scorecards, comentarios)
7. Comunicaciones automatizadas
8. Programación de entrevistas
9. IA en screening y ranking
10. Portal de carreras
11. Gestión de ofertas económicas
12. Analítica de reclutamiento
```

**Resultado observado:** El modelo genera una tabla MoSCoW con clasificaciones razonables pero genéricas. Sin contexto del stack técnico ni de las dependencias entre funcionalidades, mezcla Must y Should sin justificación de negocio. Clasifica "Programación de entrevistas" como Must (incorrecto para MVP) y omite las dependencias topológicas entre funcionalidades.

---

### Prompt B — Estructurado con metodología explícita

```
Eres un Product Manager. A partir de las User Stories y casos de uso del LTI ATS
(ATS SaaS serverless para empresas de 50-500 empleados), genera un product backlog
priorizado usando metodología MoSCoW. 

Para cada ítem incluye:
- Título de la User Story
- Categoría MoSCoW
- Criterio principal de clasificación (1 frase)
- Dependencias (qué otras US deben completarse antes)

Criterio Must: sin esta US el flujo mínimo de reclutamiento
(apertura de vacante → publicación → aplicación → screening → oferta) no puede completarse.

User Stories:
[US-01 a US-08 con descripciones completas]
```

**Resultado observado:** Produce una tabla estructurada con dependencias explícitas y justificaciones coherentes con el flujo mínimo. Sin embargo, sin conocer el stack técnico, el modelo no puede diferenciar entre "técnicamente fácil pero diferible" y "técnicamente complejo y Must". El resultado es correcto pero le faltan matices de estimación y contexto de restricciones del equipo.

---

### Prompt C — Context-rich con north star, actores y restricciones de equipo

```
Actúa como Product Manager senior de LTI ATS, un sistema de seguimiento de candidatos
SaaS serverless (Lambda + API Gateway + DynamoDB + Step Functions + EventBridge, 
handlers TypeScript, Terraform) para empresas de 50-500 empleados.

North Star Metric: reducir el time-to-fill del cliente en ≥25% durante el primer
trimestre de uso respecto a su proceso anterior.

Actores y frecuencia de uso:
- Reclutador: usuario diario (gestión del pipeline, screening, comunicaciones)
- Hiring Manager: usuario ocasional (revisión de perfiles, scorecards, aprobaciones)
- Candidato: usuario externo único (aplica una vez)
- Sistema/IA: automatización sin intervención humana

Restricciones:
- Equipo de 4 desarrolladores fullstack, sprints de 2 semanas
- Stack serverless AWS ya definido en PRD; Terraform como IaC obligatorio
- Integraciones reales con job boards y HRIS fuera de alcance MVP (declarado en Non-goals)
- Autenticación JWT custom (login fuera de scope del PRD)

Criterios de clasificación MoSCoW:
- Must:    sin esta US el flujo mínimo viable (apertura → publicación → aplicación → 
           screening IA → kanban → oferta) no puede completarse end-to-end.
- Should:  mejora significativa de adopción o calidad de decisión; su ausencia no 
           rompe el MVP pero reduce el diferencial competitivo de LTI.
- Could:   valor añadido diferencial avanzado; técnicamente viable según el PRD pero 
           diferible sin riesgo al MVP ni al north star.
- Won't:   explícitamente fuera de alcance per Non-goals del PRD.

Genera tabla: US | MoSCoW | Criterio principal | Dependencias | Sprint estimado.

User Stories a priorizar:
[US-01 a US-08 con historias, criterios Gherkin y notas INVEST completos]
```

**Resultado observado:** Produce el backlog más preciso. Al especificar la North Star Metric, el modelo alinea cada clasificación con impacto en time-to-fill. Al incluir actores con frecuencia de uso, distingue correctamente que US-06 (Kanban) es Must porque es el artefacto de uso diario del Reclutador, mientras que US-07 (Scorecard) es Should porque el Hiring Manager es ocasional. Las dependencias topológicas quedan correctamente ordenadas y el sprint estimado es consistente con las dependencias declaradas.

---

### Comparación y Conclusiones

| Criterio | Prompt A | Prompt B | Prompt C |
|---|---|---|---|
| Justificación de negocio | Genérica | Parcial | Precisa (north star) |
| Dependencias técnicas | No detectadas | Detectadas | Detectadas + sprint estimado |
| Diferenciación actor diario vs ocasional | No | No | Sí |
| Coherencia con Non-goals del PRD | No | Parcial | Total |
| Accionabilidad del output | Baja | Media | Alta |

**Conclusión:** El Prompt C fue el más efectivo por tres razones:

1. **North Star como ancla de priorización**: al declarar que el objetivo es reducir el time-to-fill ≥25%, el modelo puede jerarquizar funcionalidades por su impacto directo en esa métrica, no por importancia genérica.

2. **Restricciones explícitas eliminan ambigüedad**: definir el equipo (4 devs, sprints de 2 semanas), los Non-goals y el stack técnico evita que el modelo proponga Must items que técnicamente dependen de integraciones declaradas fuera de scope.

3. **Actor + frecuencia de uso = prioridad de adopción correcta**: al indicar que el Reclutador es usuario diario y el Hiring Manager ocasional, el modelo prioriza correctamente US-06 (Kanban, herramienta diaria del Reclutador) sobre US-07 (Scorecards, herramienta del Hiring Manager), alineado con el driver de adopción del producto.

---

## Sección 4 — Tickets de Trabajo: US-05 (Screening Automático IA)

**User Story seleccionada:** US-05 — Screening automático por IA: parsing de CV y fit scoring  
**Justificación de selección:** Es la US con mayor riqueza técnica del stack LTI (EventBridge, SQS, Step Functions Express Workflow, 3 Lambdas asíncronas, DynamoDB) y el diferencial competitivo principal del producto.

---

### T-01 — Application submission Lambda: endpoint público de aplicación

**Tarea:** Implementar `POST /postings/{postId}/applications` (endpoint público, sin JWT Authorizer).

**Recursos AWS / archivos afectados:**
- `src/handlers/applications/submit.ts` — handler principal
- `terraform/lambda-applications.tf` — `aws_lambda_function.applications_public` (nueva función), `aws_api_gateway_resource` para la ruta pública, `aws_api_gateway_method` (POST, sin autorización)
- `terraform/iam.tf` — inline policy: `dynamodb:PutItem` sobre main table, `s3:PutObject` sobre cv-store bucket, `events:PutEvents` sobre EventBridge default bus

**Comportamiento:**
1. Valida campos obligatorios (name, email, cv_file). Devuelve 400 si incompleto.
2. Sube el CV a S3: `raw/{tenantId}/{appId}/cv.pdf`.
3. Escribe APPLICATION en DynamoDB: `pk=POSTING#{postId}`, `sk=APP#{appId}`, `status=RECEIVED`.
4. Publica evento `application.received` via `event-bus.ts` del Lambda Layer.
5. Devuelve 201 `{ applicationId }`.

**Definición de hecho:**
- `npx tsc --noEmit` sin errores.
- Tests unitarios en `src/handlers/applications/submit.test.ts` cubren: aplicación válida (201), campos faltantes (400), CV >5MB (413).
- `terraform plan -detailed-exitcode` sin diff tras `terraform apply`.
- `aws apigateway get-resources` muestra la ruta `/postings/{postId}/applications` con método POST.
- `aws lambda get-function --function-name lti-ats-dev-applications-public` retorna estado Active.

---

### T-02 — Knockout evaluation: lógica de descarte automático en T-01

**Tarea:** Añadir evaluación de knockout rules al handler `submit.ts` antes de persistir la aplicación.

**Recursos AWS / archivos afectados:**
- `src/handlers/applications/submit.ts` — función `evaluateKnockouts(answers, knockoutRules)` inline
- `src/handlers/applications/submit.test.ts` — escenarios adicionales de knockout
- `terraform/eventbridge.tf` — nuevo evento `application.disqualified` (solo documentado; no requiere nueva regla en esta fase)

**Comportamiento:**
1. Lee `knockout_rules` del ítem JOB_POSTING en DynamoDB (`pk=TENANT#{tenantId}`, `sk=POST#{postId}`).
2. Evalúa cada regla contra `answers[]` del body.
3. Si falla ≥1 regla: `APPLICATION.status = AUTO_DISQUALIFIED`; publica `application.disqualified`; **no** publica `application.received`.
4. Si pasa todas: flujo normal (T-01).

**Definición de hecho:**
- Tests unitarios cubren: sin reglas definidas (pasa), 1 regla cumplida (pasa), 1 regla incumplida (descarta), múltiples reglas con 1 incumplida (descarta).
- `APPLICATION.status = AUTO_DISQUALIFIED` verificable en DynamoDB con `aws dynamodb get-item`.
- `application.received` **no** aparece en CloudWatch Logs cuando hay descarte por knockout.

---

### T-03 — EventBridge rule: `application.received` → SQS CV queue

**Tarea:** Crear la regla de EventBridge que enruta el evento `application.received` a la cola SQS `lti-ats-{env}-cv-queue`.

**Recursos AWS / archivos afectados:**
- `terraform/eventbridge.tf` — `aws_cloudwatch_event_rule.application_received`, `aws_cloudwatch_event_target.cv_queue`
- `terraform/sqs.tf` — `aws_sqs_queue_policy.cv_queue` (añadir Statement que permite `events.amazonaws.com` invocar `sqs:SendMessage`)

**Comportamiento:**  
Regla en default bus: `{ "source": ["lti.ats"], "detail-type": ["application.received"] }` → Target: SQS `lti-ats-{env}-cv-queue`.

**Definición de hecho:**
- `terraform plan -detailed-exitcode` sin diff tras apply.
- `aws events describe-rule --name lti-ats-dev-application-received` retorna `State: ENABLED`.
- `aws events list-targets-by-rule --rule lti-ats-dev-application-received` muestra ARN de la cola SQS.
- `aws sqs get-queue-attributes` confirma que la queue policy permite `events.amazonaws.com`.

---

### T-04 — CV consumer Lambda: SQS trigger → Step Functions StartExecution

**Tarea:** Implementar la Lambda que consume mensajes de la cola SQS e inicia ejecuciones del Express Workflow.

**Recursos AWS / archivos afectados:**
- `src/handlers/ai/cv-consumer/index.ts` — handler SQS consumer
- `terraform/lambda-cv-consumer.tf` — `aws_lambda_function.cv_consumer`, `aws_lambda_event_source_mapping` (SQS trigger, batch_size=1), inline policy `states:StartExecution`

**Comportamiento:**
1. Lee `applicationId`, `tenantId`, `postingId` del body del mensaje SQS.
2. Llama `sfn:StartExecution` con el ARN del Express Workflow y `input = JSON.stringify({ applicationId, tenantId, postingId })`.
3. Borra el mensaje de SQS implícitamente al retornar sin error.
4. En caso de error: lanza excepción para que SQS reintente (hasta maxReceiveCount de la DLQ).

**Definición de hecho:**
- `npx tsc --noEmit` sin errores.
- Test unitario con SQS event mock: verifica que `sfn:StartExecution` es llamado con el ARN correcto y el input esperado.
- `aws lambda list-event-source-mappings --function-name lti-ats-dev-cv-consumer` muestra State `Enabled`.
- Ejecutar el flujo end-to-end (POST aplicación) y verificar ejecución en Step Functions console con estado `RUNNING` o `SUCCEEDED`.

---

### T-05 — CV Parser Lambda: tarea Step Functions — extracción de perfil con LLM

**Tarea:** Implementar la Lambda que parsea el CV via LLM API y devuelve el perfil estructurado del candidato.

**Recursos AWS / archivos afectados:**
- `src/handlers/ai/cv-parser/index.ts` — handler
- `terraform/lambda-cv-parser.tf` — `aws_lambda_function.cv_parser`, inline policy `s3:GetObject` sobre cv-store, `secretsmanager:GetSecretValue` para `lti-ats/{env}/llm-api-key`, `timeout = 30`
- `src/lib/llm-client.ts` — cliente LLM reutilizable (nuevo archivo en la shared lib)

**Comportamiento:**
1. Recibe `{ applicationId, tenantId, postingId }` como input del Step Functions state.
2. Recupera la clave LLM API desde Secrets Manager (con caché en memoria entre invocaciones tibias).
3. Descarga CV desde S3: `raw/{tenantId}/{appId}/cv.pdf`.
4. Llama LLM API con prompt de extracción estructurada.
5. Devuelve `{ applicationId, tenantId, postingId, parsedProfile: { skills, experience_years, education, raw_text } }`.

**Definición de hecho:**
- `npx tsc --noEmit` sin errores.
- Tests unitarios con LLM API mockeada: extracción correcta de skills y experience_years; manejo de respuesta LLM malformada (lanza `AppError`).
- `aws lambda get-function-configuration --function-name lti-ats-dev-cv-parser` muestra `Timeout: 30`.
- Ejecución manual de la Lambda con evento de prueba retorna `parsedProfile` con estructura `{ skills: string[], experience_years: number }`.

---

### T-06 — Candidate Scorer Lambda: tarea Step Functions — cálculo de fit score

**Tarea:** Implementar la Lambda que calcula el fit score del candidato comparando su perfil con los requisitos del JD.

**Recursos AWS / archivos afectados:**
- `src/handlers/ai/scorer/index.ts` — handler
- `terraform/lambda-scorer.tf` — `aws_lambda_function.candidate_scorer`, inline policy `dynamodb:GetItem` sobre main table (para leer JD del posting), inline policy `secretsmanager:GetSecretValue`, `timeout = 30`

**Comportamiento:**
1. Recibe el output de T-05 (incluyendo `parsedProfile`).
2. Lee el JD del posting desde DynamoDB: `pk=TENANT#{tenantId}`, `sk=POST#{postId}`.
3. Llama LLM API con prompt de scoring: perfil del candidato vs. requisitos del JD.
4. Devuelve `{ ...input, aiResult: { fit_score (0-100), score_explanation, key_matches: string[], gaps: string[] } }`.

**Definición de hecho:**
- `npx tsc --noEmit` sin errores.
- Tests unitarios con LLM y DynamoDB mockeados: `fit_score` siempre en rango 0-100; `key_matches` y `gaps` son arrays (pueden estar vacíos).
- Si la llamada LLM devuelve `fit_score` fuera de rango, el handler lo normaliza a [0,100] y registra warning en CloudWatch Logs.
- Test de contrato: el output de T-06 contiene todos los campos requeridos por T-07 (`applicationId`, `aiResult`).

---

### T-07 — Results Persistor Lambda: tarea Step Functions — persistencia del resultado IA

**Tarea:** Implementar la Lambda que persiste el AI_RESULT en DynamoDB y actualiza el status de la APPLICATION.

**Recursos AWS / archivos afectados:**
- `src/handlers/ai/persistor/index.ts` — handler
- `terraform/lambda-ai-persistor.tf` — `aws_lambda_function.ai_persistor`, inline policy `dynamodb:PutItem` + `dynamodb:UpdateItem` sobre main table

**Comportamiento:**
1. Recibe el output de T-06.
2. Escribe AI_RESULT: `pk=APP#{appId}`, `sk=AI_RESULT`, atributos del `aiResult` + `processed_at`.
3. Actualiza APPLICATION: añade `ai_score = fit_score` y `status = AI_PROCESSED` con `UpdateItem` condicional (solo si `status = RECEIVED`).
4. Devuelve `{ applicationId, fit_score, status: "AI_PROCESSED" }`.

**Definición de hecho:**
- `npx tsc --noEmit` sin errores.
- Tests unitarios: escritura correcta de AI_RESULT; UpdateItem condicional falla elegantemente si el status no es RECEIVED.
- `aws dynamodb get-item --key '{"pk":{"S":"APP#..."},"sk":{"S":"AI_RESULT"}}' --table-name lti-ats-dev-main` retorna el ítem con `fit_score`.
- `APPLICATION.ai_score` actualizado verificable en DynamoDB.

---

### T-08 — Step Functions Express Workflow: definición ASL y Terraform

**Tarea:** Crear la máquina de estados Express Workflow que orquesta T-05 → T-06 → T-07 con retry y error handling.

**Recursos AWS / archivos afectados:**
- `terraform/step-functions.tf` — `aws_sfn_state_machine.cv_screening`, `aws_iam_role.sfn_execution` con policy `lambda:InvokeFunction` sobre los 3 ARNs
- ASL inline en Terraform (heredoc JSON)

**ASL resumido:**
```json
{
  "StartAt": "CvParser",
  "States": {
    "CvParser": {
      "Type": "Task",
      "Resource": "${cv_parser_arn}",
      "Retry": [{ "ErrorEquals": ["Lambda.ServiceException","Lambda.AWSLambdaException","Lambda.SdkClientException"], "IntervalSeconds": 5, "MaxAttempts": 2, "BackoffRate": 2 }],
      "Catch": [{ "ErrorEquals": ["States.ALL"], "Next": "HandleError", "ResultPath": "$.error" }],
      "Next": "CandidateScorer"
    },
    "CandidateScorer": { "...similar a CvParser...", "Next": "ResultsPersistor" },
    "ResultsPersistor": { "...similar...", "End": true },
    "HandleError": {
      "Type": "Task",
      "Resource": "${ai_persistor_arn}",
      "Parameters": { "applicationId.$": "$.applicationId", "aiResult": { "fit_score": -1, "status": "AI_PROCESSING_FAILED" } },
      "End": true
    }
  }
}
```

**Definición de hecho:**
- `terraform plan -detailed-exitcode` sin diff tras apply.
- `aws stepfunctions describe-state-machine --state-machine-arn <ARN>` retorna `status: ACTIVE`.
- `aws stepfunctions start-execution --state-machine-arn <ARN> --input '{"applicationId":"test-001","tenantId":"T-001","postingId":"P-001"}'` retorna un `executionArn`.
- La ejecución con inputs mockeados (Lambdas retornando outputs de prueba) termina en estado `SUCCEEDED`.
- La ejecución con CV Parser mockeado para lanzar error termina en `SUCCEEDED` (HandleError ejecutó correctamente).

---

## Sección 5 — Estimación de Esfuerzo

**Metodología:** Fibonacci (Story Points)  
**Unidad:** Puntos de historia (SP)  
**Escala de referencia:**  
- 1 SP: cambio trivial, 1 archivo, sin lógica de negocio  
- 2 SP: tarea simple, 1-2 archivos, lógica directa  
- 3 SP: tarea moderada, integración conocida, sin incertidumbre  
- 5 SP: tarea compleja, múltiples integraciones o lógica de negocio no trivial  
- 8 SP: tarea compleja con incertidumbre técnica (LLM, prompt engineering, comportamiento externo)  
- 13 SP: historia demasiado grande; candidata a división  

| Ticket | Descripción | Estimación | Justificación |
|---|---|---|---|
| T-01 | Application submission Lambda (endpoint público) | **5 SP** | 4 integraciones (S3, DynamoDB, EventBridge, validaciones) + manejo de multipart; sin incertidumbre de algoritmo |
| T-02 | Knockout evaluation (lógica de descarte) | **3 SP** | Lógica de reglas inline en T-01; complejidad en los escenarios de test, no en la integración |
| T-03 | EventBridge rule → SQS (Terraform) | **2 SP** | Solo Terraform: regla + target + SQS policy; sin código de aplicación |
| T-04 | CV consumer Lambda (SQS → Step Functions) | **3 SP** | SQS trigger + `sfn:StartExecution`; lógica mínima, integración conocida |
| T-05 | CV Parser Lambda (LLM + S3) | **8 SP** | Integración LLM con prompt engineering + output estructurado + Secrets Manager; incertidumbre alta en calidad de extracción |
| T-06 | Candidate Scorer Lambda (LLM + DynamoDB) | **8 SP** | Scoring con LLM requiere prompt engineering + normalización de score + lectura de JD; incertidumbre similar a T-05 |
| T-07 | Results Persistor Lambda (DynamoDB writes) | **2 SP** | DynamoDB PutItem + UpdateItem condicional; lógica simple y bien definida |
| T-08 | Step Functions ASL + Terraform | **5 SP** | ASL con retry/catch/error-handler; Terraform heredoc; integración con 3 ARNs; testing end-to-end |
| **Total US-05** | | **36 SP** | Equivalente a ~3 sprints de 2 semanas para un equipo de 2 devs (velocidad estimada ~12-15 SP/sprint/dev) |

**Notas de estimación:**
- T-05 y T-06 son los tickets de mayor riesgo. Se recomienda empezar por ellos (spike de 1-2 horas) para validar la calidad del output del LLM antes de diseñar el contrato de datos del AI_RESULT.
- T-03 y T-07 pueden completarse en paralelo con T-01/T-02 sin dependencias de bloqueo.
- T-08 depende de T-05, T-06 y T-07 (necesita los ARNs de las 3 Lambdas); se recomienda dejar T-08 para el final del sprint.

---

## Resumen de Supuestos Utilizados

| # | Supuesto | Impacto si es incorrecto |
|---|---|---|
| A1 | Los Hiring Managers aprueban requisiciones de forma asíncrona dentro del ATS (no hay flujo de aprobación por email externo) | Si la aprobación es por email, US-01 necesita un módulo de email-to-approval que está fuera del stack actual |
| A2 | Las knockout rules se almacenan como atributo JSON en el ítem JOB_POSTING de DynamoDB (no como entidad separada) | Si se requiere gestión de reglas independiente, se necesita una entidad KNOCKOUT_RULE con su propia clave en DynamoDB |
| A3 | El fit score LLM retorna un JSON estructurado (no texto libre); el proveedor LLM soporta structured outputs (OpenAI function calling o Anthropic tool_use) | Si no hay structured outputs, se requiere parsing de texto libre con mayor probabilidad de error y mayor incertidumbre (T-05 y T-06 aumentarían a 13 SP) |
| A4 | El candidato aplica via portal web (JSON/multipart HTTP); no se contemplan aplicaciones por email ni LinkedIn Easy Apply en este MVP | Si hay aplicaciones por email, se requiere un inbox parser (fuera de scope del PRD per Non-goals) |
| A5 | La expiración de ofertas se detecta via polling con EventBridge Scheduler (cron diario) y no en tiempo real | Si se requiere expiración exacta a la hora, se necesita Step Functions Wait State con timestamp dinámico |
| A6 | Los WebSocket clients del Hiring Manager mantienen la conexión activa durante la sesión de trabajo; el TTL de 24h es suficiente para el caso de uso de revisión de pipeline | Si los managers usan sesiones muy cortas o intermitentes, se necesita un mecanismo de reconnect con state recovery en el cliente React |
| A7 | El frontend React llama a las APIs con el JWT en el header `Authorization: Bearer`; el JWT Authorizer devuelve `tenantId` en el contexto de autorización | Si el esquema de token cambia, el Lambda Authorizer (Fase 08 del PRD) requiere modificación sin impacto en las demás Lambdas |
| A8 | La generación de PDF de carta de oferta no es requerida en MVP; el email de oferta se envía con contenido HTML inline via SES | Si se requiere PDF firmado digitalmente, se necesita una integración con un servicio de generación de PDF (fuera de scope del PRD) |
