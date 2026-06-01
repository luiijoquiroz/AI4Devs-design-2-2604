# PRD — LTI ATS: Serverless AWS

> Documento ejecutable por agentes de codificación (Cursor, Claude Code).  
> Cada fase es atómica, completable en 5-15 min, verificable con comandos concretos.

---

## Resumen del Producto

**LTI ATS** es un Applicant Tracking System (ATS) multi-tenant SaaS que gestiona el ciclo completo de reclutamiento: apertura y aprobación de vacantes, publicación multicanal, screening automático por IA, pipeline Kanban colaborativo en tiempo real, evaluaciones estructuradas, programación de entrevistas y gestión de ofertas. Backend completamente serverless sobre AWS. Operaciones costosas (parsing de CV, scoring, publicación en job boards) son asíncronas vía cola; operaciones interactivas (generación de JD, detección de sesgo) son síncronas. Colaboración en tiempo real via API Gateway WebSocket.

---

## Stack

| Capa | Tecnología |
|---|---|
| **IaC** | Terraform ≥ 1.7, provider hashicorp/aws ~> 5.0 |
| **Runtime** | Node.js 20.x, TypeScript 5.x, AWS SDK v3 (modular) |
| **API REST** | API Gateway REST (v1) |
| **API WebSocket** | API Gateway WebSocket (v2) |
| **Compute** | AWS Lambda |
| **Base de datos** | DynamoDB (single-table design) |
| **Almacenamiento** | S3 |
| **Mensajería async** | SQS (estándar), EventBridge (default bus) |
| **Orquestación IA** | Step Functions (Express Workflows) |
| **Email** | SES |
| **CDN / SPA** | CloudFront + S3 |
| **Testing** | Jest + ts-jest |
| **Frontend** | React (rol colaborativo — fuera del alcance de este PRD) |

---

## Supuestos de Entorno

| ID | Supuesto |
|---|---|
| **S1** | Región: `us-east-1` |
| **S2** | Una sola cuenta AWS; dos Terraform workspaces: `dev` y `prod` |
| **S3** | Naming: `lti-ats-{env}-{recurso}` (ej. `lti-ats-dev-main-table`) |
| **S4** | Bucket S3 `lti-ats-tfstate-{accountId}` y tabla DynamoDB `lti-ats-tf-locks` existen **antes** de la Fase 01 |
| **S5** | Secret en Secrets Manager `lti-ats/{env}/jwt-secret` existe **antes** de la Fase 08 |
| **S6** | Secret en Secrets Manager `lti-ats/{env}/llm-api-key` (OpenAI o Anthropic) existe **antes** de la Fase 21 |
| **S7** | Identidad SES verificada (email o dominio) existe **antes** de la Fase 29 |
| **S8** | Sin Cognito: autenticación JWT custom. La emisión de tokens (login/refresh) está fuera de este PRD |
| **S9** | Sin dominio personalizado: CloudFront usará dominio `*.cloudfront.net` |
| **S10** | Entorno de referencia de todas las fases: `dev`. `prod` replica el mismo plan en su workspace |
| **S11** | `npm run build` (compila TypeScript a `dist/`) se ejecuta **antes** de cada `terraform apply` que incluya una Lambda |

---

## Non-goals

- Módulo de autenticación (login, registro, emisión/refresh de JWT)
- Integraciones reales con job boards externos (LinkedIn, Indeed, InfoJobs) — Fase 35 es stub
- Integración con calendarios externos (Google Calendar, Outlook)
- Integración con HRIS / sistemas de onboarding
- Entrevistas de vídeo asíncronas (grabación/reproducción)
- Aplicación móvil nativa
- Dashboards de analítica y métricas de reclutamiento
- Gestión automatizada de cumplimiento GDPR (consentimientos, anonimización, right-to-erasure)
- Fine-tuning de modelos LLM propios
- Multi-región y disaster recovery
- CI/CD pipeline
- Frontend React

---

## Estructura de Archivos del Proyecto

```
lti-ats/
├── terraform/
│   ├── backend.tf          providers.tf   variables.tf   locals.tf   outputs.tf
│   ├── dynamodb.tf         s3.tf          sqs.tf         iam.tf
│   ├── apigw-rest.tf       apigw-websocket.tf
│   ├── cloudfront.tf       eventbridge.tf  step-functions.tf
│   ├── lambda-layer.tf
│   ├── lambda-authorizer.tf
│   ├── lambda-tenants.tf   lambda-users.tf
│   ├── lambda-requisitions.tf  lambda-postings.tf
│   ├── lambda-applications.tf  lambda-candidates.tf
│   ├── lambda-pipeline.tf
│   ├── lambda-interviews.tf    lambda-scorecards.tf    lambda-offers.tf
│   ├── lambda-cv-parser.tf     lambda-scorer.tf
│   ├── lambda-ai-persistor.tf  lambda-cv-consumer.tf
│   ├── lambda-jd-generator.tf  lambda-bias-detector.tf
│   ├── lambda-notifications.tf
│   ├── lambda-ws-connect.tf    lambda-ws-broadcast.tf
│   └── lambda-integration-hub.tf
├── src/
│   ├── lib/
│   │   ├── types.ts          dynamo-client.ts
│   │   ├── response.ts       errors.ts        event-bus.ts
│   ├── handlers/
│   │   ├── authorizer/       tenants/         users/
│   │   ├── requisitions/     postings/        applications/   candidates/
│   │   ├── pipeline/         interviews/      scorecards/     offers/
│   │   ├── ai/
│   │   │   ├── cv-parser/    scorer/          persistor/
│   │   │   ├── cv-consumer/  jd-generator/    bias-detector/
│   │   ├── notifications/
│   │   ├── websocket/
│   │   │   ├── connect/      broadcast/
│   │   └── integration-hub/
├── package.json    tsconfig.json   tsconfig.build.json   jest.config.ts   .gitignore
```

---

## Fases

---

### Fase 01 — Project Scaffold (Terraform + TypeScript)

**Objetivo:** Crear la estructura base del proyecto con Terraform backend remoto y configuración TypeScript/Jest.

**Dependencias:** ninguna

**Recursos AWS / archivos afectados:**
- `terraform/backend.tf` — S3 backend (`lti-ats-tfstate-{accountId}`) + DynamoDB lock table (`lti-ats-tf-locks`)
- `terraform/providers.tf` — provider AWS ~> 5.0, región `us-east-1`, default_tags `{ Project = "lti-ats", Env = var.env }`
- `terraform/variables.tf` — `var.env` (default: `"dev"`), `var.project` (default: `"lti-ats"`), `var.region` (default: `"us-east-1"`)
- `terraform/locals.tf` — `local.prefix = "${var.project}-${var.env}"`
- `terraform/outputs.tf` — vacío, preparado para outputs futuros
- `package.json` — scripts: `build: tsc -p tsconfig.build.json`, `test: jest`, `lint: tsc --noEmit`; devDependencies: `typescript@^5`, `ts-jest`, `jest`, `@types/node`, `@types/jest`, `@types/aws-lambda`, `@aws-sdk/client-dynamodb`, `@aws-sdk/lib-dynamodb`, `@aws-sdk/client-s3`, `@aws-sdk/client-sqs`, `@aws-sdk/client-sfn`, `@aws-sdk/client-ses`, `@aws-sdk/client-eventbridge`, `@aws-sdk/client-secrets-manager`, `@aws-sdk/client-apigatewaymanagementapi`
- `tsconfig.json` — `target: ES2022`, `module: NodeNext`, `moduleResolution: NodeNext`, `strict: true`, `outDir: dist/`
- `tsconfig.build.json` — extiende `tsconfig.json`, `exclude: ["**/*.test.ts", "**/*.spec.ts"]`
- `jest.config.ts` — preset `ts-jest`, `testEnvironment: node`
- `.gitignore` — `node_modules/`, `dist/`, `*.zip`, `.terraform/`, `*.tfstate`, `*.tfstate.backup`

**No cambiar:** (ninguno — primera fase)

**Criterios de aceptación:**
```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
cd terraform
terraform init -backend-config="bucket=lti-ats-tfstate-${ACCOUNT_ID}" \
               -backend-config="key=lti-ats/dev/terraform.tfstate" \
               -backend-config="region=us-east-1" \
               -backend-config="dynamodb_table=lti-ats-tf-locks"
terraform workspace new dev || terraform workspace select dev
terraform validate          # exit 0
terraform plan -detailed-exitcode   # exit 0 (sin recursos aún)

cd ..
npm install
npx tsc --noEmit            # exit 0
npx jest --passWithNoTests  # exit 0, "Test Suites: 0 passed"
```

**Estimación:** 8 min

---

### Fase 02 — DynamoDB: Main Table

**Objetivo:** Crear la tabla DynamoDB single-table que almacena todas las entidades del ATS.

**Dependencias:** Fase 01

**Recursos AWS / archivos afectados:**
- `terraform/dynamodb.tf` — `aws_dynamodb_table.main`

Esquema de la tabla:
```
Nombre    : lti-ats-{env}-main
Billing   : PAY_PER_REQUEST
PK        : pk  (S)  — HASH key
SK        : sk  (S)  — RANGE key
GSI gsi1  : gsi1pk (S) HASH / gsi1sk (S) RANGE — ALL projection
GSI gsi2  : gsi2pk (S) HASH / gsi2sk (S) RANGE — ALL projection
TTL attr  : ttl
```

Patrones de clave (documentados aquí como contrato invariable):

| pk | sk | Entidad |
|---|---|---|
| `TENANT#{tenantId}` | `METADATA` | Tenant |
| `TENANT#{tenantId}` | `USER#{userId}` | User |
| `TENANT#{tenantId}` | `REQ#{reqId}` | Job Requisition |
| `TENANT#{tenantId}` | `POST#{postId}` | Job Posting |
| `TENANT#{tenantId}` | `STAGE#{stageId}` | Pipeline Stage |
| `POSTING#{postId}` | `APP#{appId}` | Application |
| `CANDIDATE#{candidateId}` | `PROFILE` | Candidate |
| `APP#{appId}` | `CARD#{ISO8601}` | Pipeline Card |
| `APP#{appId}` | `INTERVIEW#{interviewId}` | Interview |
| `INTERVIEW#{interviewId}` | `SCORECARD#{evaluatorId}` | Scorecard |
| `APP#{appId}` | `AI_RESULT` | AI Screening Result |
| `APP#{appId}` | `OFFER` | Offer |
| `CONN#{connectionId}` | `META` | WebSocket Connection |

GSI1 — consultas por tenant + tipo + estado:
- `gsi1pk = TENANT#{tenantId}#TYPE#{entityType}`, `gsi1sk = STATUS#{status}##${entityId}`

GSI2 — consultas por candidato:
- `gsi2pk = CANDIDATE#{candidateId}`, `gsi2sk = APPLIED#{appliedAt}`

`terraform/outputs.tf`: añadir `output "main_table_name"` y `output "main_table_arn"`

**No cambiar:** `backend.tf`, `providers.tf`, `variables.tf`, `locals.tf` (Fase 01)

**Criterios de aceptación:**
```bash
cd terraform && terraform apply -auto-approve
terraform plan -detailed-exitcode   # exit 0

aws dynamodb describe-table --table-name lti-ats-dev-main \
  --query 'Table.{Billing:BillingModeSummary.BillingMode,GSIs:length(GlobalSecondaryIndexes),TTL:TimeToLiveDescription}' \
  --output json
# Esperado: {"Billing":"PAY_PER_REQUEST","GSIs":2,"TTL":{"AttributeName":"ttl","TimeToLiveStatus":"ENABLED"}}
```

**Estimación:** 7 min

---

### Fase 03 — S3: CV Storage Bucket

**Objetivo:** Crear el bucket S3 privado y cifrado para almacenar CVs y documentos adjuntos de candidatos.

**Dependencias:** Fase 01

**Recursos AWS / archivos afectados:**
- `terraform/s3.tf` — `aws_s3_bucket.cv_store`, `aws_s3_bucket_public_access_block.cv_store`, `aws_s3_bucket_server_side_encryption_configuration.cv_store`, `aws_s3_bucket_lifecycle_configuration.cv_store`

Configuración:
```
Nombre       : lti-ats-{env}-cv-store
Acceso       : privado (todos los bloqueos de acceso público activados)
Cifrado      : SSE-S3 (AES256)
Lifecycle    : prefijo "raw/" → INTELLIGENT_TIERING a los 30 días
```

`terraform/outputs.tf`: añadir `output "cv_bucket_name"` y `output "cv_bucket_arn"`

**No cambiar:** `dynamodb.tf`, Fase 01

**Criterios de aceptación:**
```bash
cd terraform && terraform apply -auto-approve
terraform plan -detailed-exitcode   # exit 0

aws s3api get-bucket-encryption --bucket lti-ats-dev-cv-store \
  --query 'ServerSideEncryptionConfiguration.Rules[0].ApplyServerSideEncryptionByDefault.SSEAlgorithm' \
  --output text
# Esperado: AES256

aws s3api get-public-access-block --bucket lti-ats-dev-cv-store \
  --query 'PublicAccessBlockConfiguration' --output json
# Esperado: todos los campos en true
```

**Estimación:** 6 min

---

### Fase 04 — SQS: CV Processing Queue + DLQ

**Objetivo:** Crear la cola SQS y su dead-letter queue para desacoplar la recepción de aplicaciones del pipeline de screening por IA.

**Dependencias:** Fase 01

**Recursos AWS / archivos afectados:**
- `terraform/sqs.tf` — `aws_sqs_queue.cv_dlq`, `aws_sqs_queue.cv_queue`

Configuración:
```
DLQ   : lti-ats-{env}-cv-dlq    — visibility_timeout=60s, message_retention=14d
Queue : lti-ats-{env}-cv-queue  — visibility_timeout=300s, message_retention=4d
        redrive_policy: maxReceiveCount=3, deadLetterTargetArn=cv_dlq
```

`terraform/outputs.tf`: añadir `output "cv_queue_url"` y `output "cv_queue_arn"`

**No cambiar:** `dynamodb.tf`, `s3.tf`, Fase 01

**Criterios de aceptación:**
```bash
cd terraform && terraform apply -auto-approve
terraform plan -detailed-exitcode   # exit 0

aws sqs get-queue-attributes \
  --queue-url $(terraform output -raw cv_queue_url) \
  --attribute-names RedrivePolicy VisibilityTimeout \
  --query 'Attributes' --output json
# RedrivePolicy debe contener maxReceiveCount=3 y deadLetterTargetArn
# VisibilityTimeout debe ser "300"
```

**Estimación:** 6 min

---

### Fase 05 — IAM: Lambda Execution Role Base

**Objetivo:** Crear el rol IAM base que todas las Lambdas asumen, con permisos mínimos de CloudWatch Logs y X-Ray.

**Dependencias:** Fase 01

**Recursos AWS / archivos afectados:**
- `terraform/iam.tf` — `aws_iam_role.lambda_base`, `aws_iam_policy.lambda_logs`, `aws_iam_role_policy_attachment.lambda_logs`

Permisos de la policy adjunta (scope acotado a `lti-ats-*`):
```json
{
  "logs:CreateLogGroup":    "arn:aws:logs:*:*:/aws/lambda/lti-ats-*",
  "logs:CreateLogStream":   "arn:aws:logs:*:*:/aws/lambda/lti-ats-*:*",
  "logs:PutLogEvents":      "arn:aws:logs:*:*:/aws/lambda/lti-ats-*:*",
  "xray:PutTraceSegments":  "*",
  "xray:PutTelemetryRecords": "*"
}
```

Trust policy: `Service: lambda.amazonaws.com`

`terraform/outputs.tf`: añadir `output "lambda_base_role_arn"` y `output "lambda_base_role_name"`

**No cambiar:** `dynamodb.tf`, `s3.tf`, `sqs.tf`, Fase 01

**Criterios de aceptación:**
```bash
cd terraform && terraform apply -auto-approve
terraform plan -detailed-exitcode   # exit 0

aws iam get-role --role-name lti-ats-dev-lambda-base-role \
  --query 'Role.AssumeRolePolicyDocument.Statement[0].Principal.Service' --output text
# Esperado: lambda.amazonaws.com
```

**Estimación:** 5 min

---

### Fase 06 — Lambda Layer: Shared TypeScript Utilities

**Objetivo:** Crear la Lambda Layer con tipos compartidos, cliente DynamoDB, helpers de respuesta HTTP, clases de error y publisher de EventBridge.

**Dependencias:** Fases 01, 02, 05

**Recursos AWS / archivos afectados:**
- `src/lib/types.ts` — interfaces TypeScript de todas las entidades del modelo de datos y sus enums:
  ```typescript
  export type UserRole = 'ADMIN' | 'RECRUITER' | 'HIRING_MGR' | 'VIEWER'
  export type Plan = 'STARTER' | 'PRO' | 'ENTERPRISE'
  export type RequisitionStatus = 'DRAFT' | 'PENDING_APPROVAL' | 'APPROVED' | 'OPEN' | 'CLOSED'
  export type PostingStatus = 'DRAFT' | 'ACTIVE' | 'PAUSED' | 'CLOSED'
  export type ApplicationStatus = 'RECEIVED' | 'SCREENED' | 'INTERVIEWING' | 'OFFERED' | 'HIRED' | 'REJECTED'
  export type InterviewType = 'PHONE' | 'VIDEO' | 'ONSITE' | 'ASYNC_VIDEO'
  export type InterviewStatus = 'SCHEDULED' | 'COMPLETED' | 'CANCELLED'
  export type Recommendation = 'STRONG_YES' | 'YES' | 'NO' | 'STRONG_NO'
  export type OfferStatus = 'DRAFT' | 'SENT' | 'ACCEPTED' | 'REJECTED' | 'EXPIRED'
  export type StageType = 'BUILT_IN' | 'CUSTOM'
  // Una interfaz por entidad (Tenant, User, JobRequisition, JobPosting, Application, Candidate,
  //   PipelineStage, PipelineCard, Interview, Scorecard, ScorecardItem, AiScreeningResult, Offer, WsConnection)
  // Builders de clave tipados: buildTenantPK(tenantId), buildUserSK(userId), buildAppPK(appId), etc.
  ```
- `src/lib/dynamo-client.ts` — `DynamoDBDocumentClient` singleton; helpers: `getItem<T>`, `putItem`, `updateItem`, `deleteItem`, `queryItems<T>`
- `src/lib/response.ts` — funciones `ok(body)`, `created(body)`, `noContent()`, `badRequest(msg)`, `unauthorized()`, `notFound(msg)`, `internalError(msg)` → `APIGatewayProxyResult`
- `src/lib/errors.ts` — `AppError extends Error`; subclases: `NotFoundError`, `ValidationError`, `UnauthorizedError`
- `src/lib/event-bus.ts` — `publishEvent(source: string, detailType: string, detail: Record<string,unknown>)` → `EventBridgeClient.PutEventsCommand`
- `terraform/lambda-layer.tf` — `data.archive_file.shared_layer` (source_dir: `dist/lib`), `aws_lambda_layer_version.shared`
- `terraform/outputs.tf`: añadir `output "lambda_layer_arn"`

**No cambiar:** esquema de claves DynamoDB definido en Fase 02, `iam.tf`, Fase 01

**Criterios de aceptación:**
```bash
npx tsc --noEmit              # exit 0, sin errores de tipo
npm run build                 # tsc -p tsconfig.build.json → dist/ sin errores
npx jest src/lib/ --passWithNoTests   # exit 0

cd terraform && terraform apply -auto-approve
terraform plan -detailed-exitcode   # exit 0

aws lambda list-layer-versions --layer-name lti-ats-dev-shared \
  --query 'LayerVersions[0].LayerVersionArn' --output text
# Debe devolver ARN válido (arn:aws:lambda:us-east-1:...)
```

**Estimación:** 13 min

---

### Fase 07 — API Gateway REST: API Base + Stage dev

**Objetivo:** Crear el API Gateway REST regional, la etapa `dev` con logging habilitado y el deployment base.

**Dependencias:** Fase 01

**Recursos AWS / archivos afectados:**
- `terraform/apigw-rest.tf`:
  - `aws_api_gateway_rest_api.main` — name: `lti-ats-{env}-api`, endpoint REGIONAL
  - `aws_cloudwatch_log_group.apigw_dev` — `/aws/apigateway/lti-ats-{env}`
  - `aws_api_gateway_stage.dev` — `logging_level=INFO`, `metrics_enabled=true`, `xray_tracing_enabled=true`
  - `aws_api_gateway_deployment.main` (triggers redeployment en cambios futuros vía `lifecycle.create_before_destroy`)
- `terraform/outputs.tf`: añadir `output "rest_api_id"`, `output "rest_api_root_resource_id"`, `output "rest_api_execution_arn"`, `output "rest_api_url"`

**No cambiar:** `dynamodb.tf`, `s3.tf`, `sqs.tf`, `iam.tf`, `lambda-layer.tf`, Fase 01

**Criterios de aceptación:**
```bash
cd terraform && terraform apply -auto-approve
terraform plan -detailed-exitcode   # exit 0

aws apigateway get-rest-api --rest-api-id $(terraform output -raw rest_api_id) \
  --query '{Name:name,Endpoint:endpointConfiguration.types[0]}' --output json
# Esperado: {"Name":"lti-ats-dev-api","Endpoint":"REGIONAL"}

curl -s -o /dev/null -w "%{http_code}" $(terraform output -raw rest_api_url)/health
# Esperado: 403 (no hay ruta /health; APIGW devuelve 403 por defecto)
```

**Estimación:** 8 min

---

### Fase 08 — Lambda JWT Authorizer + Configuración API Gateway

**Objetivo:** Implementar el Lambda authorizer JWT y registrarlo en API Gateway para proteger todos los endpoints autenticados.

**Dependencias:** Fases 05, 06, 07

**Recursos AWS / archivos afectados:**
- `src/handlers/authorizer/index.ts` — `APIGatewayTokenAuthorizerHandler`: extrae `Authorization: Bearer {token}`, recupera secreto de Secrets Manager (con caché en memoria), valida JWT, devuelve `APIGatewayAuthorizerResult` con `principalId=userId`, `context.tenantId`, `context.role`; token inválido → `Effect: Deny`
- `src/handlers/authorizer/index.test.ts` — tests: token válido → Allow con context correcto; token expirado → Deny; sin header → Deny
- `terraform/lambda-authorizer.tf`:
  - `aws_lambda_function.authorizer` — env: `JWT_SECRET_ARN=lti-ats/{env}/jwt-secret`, `NODE_OPTIONS=--enable-source-maps`, timeout 10s
  - `aws_iam_role_policy.authorizer_secrets` — inline: `secretsmanager:GetSecretValue` restringido al ARN del secret
  - `aws_iam_role_policy_attachment.authorizer_base` — adjunta `lambda_base_role` a esta Lambda
  - `aws_api_gateway_authorizer.jwt` — type TOKEN, identitySource `method.request.header.Authorization`, authorizerResultTtlInSeconds 300
  - `aws_lambda_permission.apigw_authorizer` — principal `apigateway.amazonaws.com`

`terraform/outputs.tf`: añadir `output "authorizer_id"`

**No cambiar:** `apigw-rest.tf` (no modificar el REST API ni el stage), Fases 01–07

**Criterios de aceptación:**
```bash
npm run build
cd terraform && terraform apply -auto-approve
terraform plan -detailed-exitcode   # exit 0
npx tsc --noEmit                    # exit 0
npx jest src/handlers/authorizer/   # todos los tests en verde

aws lambda get-function-configuration \
  --function-name lti-ats-dev-authorizer \
  --query 'State' --output text
# Esperado: "Active"

aws apigateway get-authorizers --rest-api-id $(terraform output -raw rest_api_id) \
  --query 'items[0].name' --output text
# Esperado: "lti-ats-dev-jwt-authorizer"
```

**Estimación:** 13 min

---

### Fase 09 — Lambda + Rutas: Tenant CRUD

**Objetivo:** Implementar la Lambda de gestión de tenants y sus tres rutas REST.

**Dependencias:** Fases 02, 05, 06, 07, 08

**Recursos AWS / archivos afectados:**
- `src/handlers/tenants/index.ts` — handlers multiplexados por `httpMethod` + `resource`: POST /tenants, GET /tenants/{tenantId}, PATCH /tenants/{tenantId}; escribe `pk=TENANT#{id}`, `sk=METADATA`; rol mínimo ADMIN
- `src/handlers/tenants/index.test.ts` — un test por handler con DynamoDB mockeado via `jest.mock`
- `terraform/lambda-tenants.tf`:
  - `aws_lambda_function.tenants` — layer `lambda_layer_arn`, env: `TABLE_NAME`, timeout 10s
  - `aws_iam_role_policy.tenants_dynamo` — inline: `dynamodb:{GetItem,PutItem,UpdateItem,Query}` sobre `main_table_arn`
  - Recursos API GW: `/tenants` (POST), `/tenants/{tenantId}` (GET, PATCH); authorizer JWT en todos
  - `aws_lambda_permission.apigw_tenants`
  - `aws_api_gateway_deployment.main` — `triggers` actualizado para forzar redeploy

Contrato de API (invariable a partir de esta fase):
```
POST   /tenants              Body: {name, plan}          → 201 {tenantId, name, plan, createdAt}
GET    /tenants/{tenantId}   —                           → 200 {tenantId, name, plan, createdAt}
PATCH  /tenants/{tenantId}   Body: {name?, plan?}        → 200 {tenantId, name, plan}
```

**No cambiar:** `apigw-rest.tf`, `lambda-authorizer.tf`, esquema DynamoDB (Fase 02), Fases 01–08

**Criterios de aceptación:**
```bash
npm run build && cd terraform && terraform apply -auto-approve
terraform plan -detailed-exitcode   # exit 0
npx jest src/handlers/tenants/      # todos en verde

BASE=$(terraform output -raw rest_api_url)
TOKEN="<JWT_ADMIN_VALIDO>"
TENANT_ID=$(curl -s -X POST $BASE/tenants \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name":"Acme Corp","plan":"STARTER"}' | jq -r '.tenantId')
echo $TENANT_ID   # UUID no vacío

curl -s -X GET $BASE/tenants/$TENANT_ID \
  -H "Authorization: Bearer $TOKEN" | jq '.name'
# Esperado: "Acme Corp"
```

**Estimación:** 15 min

---

### Fase 10 — Lambda + Rutas: User CRUD

**Objetivo:** Implementar la Lambda de gestión de usuarios por tenant.

**Dependencias:** Fases 02, 05, 06, 07, 08, 09

**Recursos AWS / archivos afectados:**
- `src/handlers/users/index.ts` — POST/GET(list)/GET(single)/PATCH; escribe `pk=TENANT#{tid}`, `sk=USER#{uid}`; Query por pk para listar
- `src/handlers/users/index.test.ts`
- `terraform/lambda-users.tf` — Lambda + IAM inline `GetItem,PutItem,UpdateItem,Query` + rutas API GW + authorizer JWT

Contrato de API:
```
POST   /tenants/{tid}/users              Body: {email,fullName,role}         → 201 {userId,email,fullName,role}
GET    /tenants/{tid}/users              —                                   → 200 [{userId,email,fullName,role}]
GET    /tenants/{tid}/users/{uid}        —                                   → 200 {userId,email,fullName,role}
PATCH  /tenants/{tid}/users/{uid}        Body: {fullName?,role?}             → 200 {userId,fullName,role}
```

**No cambiar:** contratos de Fases 07–09, esquema DynamoDB

**Criterios de aceptación:**
```bash
npm run build && cd terraform && terraform apply -auto-approve
terraform plan -detailed-exitcode   # exit 0
npx jest src/handlers/users/        # todos en verde
```

**Estimación:** 12 min

---

### Fase 11 — Lambda + Rutas: Job Requisition CRUD

**Objetivo:** Implementar la Lambda de gestión de requisiciones de empleo por tenant.

**Dependencias:** Fases 02, 05, 06, 07, 08

**Recursos AWS / archivos afectados:**
- `src/handlers/requisitions/index.ts` — CRUD; `pk=TENANT#{tid}`, `sk=REQ#{reqId}`; GSI1 para filtrar por status; DELETE = soft delete (status→CLOSED)
- `src/handlers/requisitions/index.test.ts`
- `terraform/lambda-requisitions.tf` — Lambda + IAM `GetItem,PutItem,UpdateItem,Query` + rutas API GW

Contrato de API:
```
POST   /tenants/{tid}/requisitions               Body: {title,department,salaryMin?,salaryMax?}   → 201 {reqId,...}
GET    /tenants/{tid}/requisitions               query: ?status=OPEN                              → 200 [{reqId,...}]
GET    /tenants/{tid}/requisitions/{reqId}       —                                                → 200 {...}
PATCH  /tenants/{tid}/requisitions/{reqId}       Body: {title?,department?,status?,salary...}     → 200 {...}
DELETE /tenants/{tid}/requisitions/{reqId}       —  (soft delete: status=CLOSED)                 → 204
```

GSI1 write pattern: `gsi1pk=TENANT#{tid}#TYPE#REQ`, `gsi1sk=STATUS#{status}##{reqId}`

**No cambiar:** contratos y schemas de Fases 01–10

**Criterios de aceptación:**
```bash
npm run build && cd terraform && terraform apply -auto-approve
terraform plan -detailed-exitcode   # exit 0
npx jest src/handlers/requisitions/ # todos en verde
```

**Estimación:** 12 min

---

### Fase 12 — Lambda + Rutas: Job Posting CRUD

**Objetivo:** Implementar la Lambda de gestión de publicaciones de vacantes (versión publicable de la requisición).

**Dependencias:** Fases 02, 05, 06, 07, 08, 11

**Recursos AWS / archivos afectados:**
- `src/handlers/postings/index.ts` — CRUD; `pk=TENANT#{tid}`, `sk=POST#{postId}`; publicar = status→ACTIVE + publicEvent `posting.published`
- `src/handlers/postings/index.test.ts`
- `terraform/lambda-postings.tf` — Lambda + IAM `GetItem,PutItem,UpdateItem,Query` + IAM `events:PutEvents` + rutas API GW

Contrato de API:
```
POST   /tenants/{tid}/postings               Body: {reqId,description,...}    → 201 {postId,...}
GET    /tenants/{tid}/postings               query: ?status=ACTIVE            → 200 [{postId,...}]
GET    /tenants/{tid}/postings/{postId}      —                                → 200 {...}
PATCH  /tenants/{tid}/postings/{postId}      Body: {description?,status?}     → 200 {...}
```

**No cambiar:** contratos y schemas de Fases 01–11

**Criterios de aceptación:**
```bash
npm run build && cd terraform && terraform apply -auto-approve
terraform plan -detailed-exitcode   # exit 0
npx jest src/handlers/postings/     # todos en verde
```

**Estimación:** 11 min

---

### Fase 13 — Lambda + Ruta: Application Submit (ruta pública, sin auth)

**Objetivo:** Implementar la ruta pública por la que los candidatos envían su aplicación con CV adjunto.

**Dependencias:** Fases 02, 03, 05, 06, 07, 12

**Recursos AWS / archivos afectados:**
- `src/handlers/applications/submit.ts` — POST /postings/{postId}/apply (sin authorizer); valida que postId existe y tiene status ACTIVE; crea/actualiza `CANDIDATE#{candidateId}` (dedup por email); crea `POSTING#{postId}` | `APP#{appId}`; sube CV a S3 `raw/{appId}/{filename}` (base64→Buffer) o genera presigned URL; publica evento `application.received` a EventBridge con `{appId, cvFileKey, postId}`
- `src/handlers/applications/submit.test.ts`
- `terraform/lambda-applications.tf`:
  - `aws_lambda_function.applications` (compartida para submit + management)
  - IAM inline: `dynamodb:{GetItem,PutItem,Query}`, `s3:PutObject` sobre `cv_bucket_arn`, `events:PutEvents`
  - Ruta API GW: `/postings/{postId}/apply` (POST) **sin** authorizer JWT
  - `aws_lambda_permission.apigw_applications`

Contrato de API:
```
POST /postings/{postId}/apply
  Body: {fullName,email,phone?,linkedinUrl?,cvBase64?,cvFileName?}
  → 201 {appId, cvUploadUrl?}
```

**No cambiar:** contratos de Fases 01–12, esquema DynamoDB

**Criterios de aceptación:**
```bash
npm run build && cd terraform && terraform apply -auto-approve
terraform plan -detailed-exitcode   # exit 0
npx jest src/handlers/applications/ # todos en verde

BASE=$(terraform output -raw rest_api_url)
# Nota: requiere un postId ACTIVE existente creado en Fase 12
curl -s -X POST $BASE/postings/POST_ID_ACTIVO/apply \
  -H "Content-Type: application/json" \
  -d '{"fullName":"Jane Doe","email":"jane@example.com","cvBase64":"JVBER..."}' | jq '.appId'
# Debe devolver UUID
```

**Estimación:** 14 min

---

### Fase 14 — Lambda + Rutas: Application Management

**Objetivo:** Añadir los handlers de consulta y actualización de estado de aplicaciones al mismo Lambda de Fase 13.

**Dependencias:** Fases 02, 05, 06, 07, 08, 13

**Recursos AWS / archivos afectados:**
- `src/handlers/applications/manage.ts` — GET(list)/GET(single)/PATCH status; consulta por `pk=POSTING#{postId}` + `begins_with(sk, "APP#")`; PATCH publica evento `application.status_changed`
- `src/handlers/applications/manage.test.ts`
- `terraform/lambda-applications.tf` (actualizar): añadir rutas con authorizer JWT

Contrato de API:
```
GET   /tenants/{tid}/applications          query: ?postId=&status=       → 200 [{appId,...}]
GET   /applications/{appId}               —                              → 200 {...}
PATCH /applications/{appId}/status        Body: {status}                 → 200 {appId,status}
```

**No cambiar:** contrato de POST /postings/{postId}/apply (Fase 13), IAM ya definido, Fases 01–13

**Criterios de aceptación:**
```bash
npm run build && cd terraform && terraform apply -auto-approve
terraform plan -detailed-exitcode   # exit 0
npx jest src/handlers/applications/ # todos en verde (submit + manage)
```

**Estimación:** 11 min

---

### Fase 15 — Lambda + Rutas: Candidate Profile

**Objetivo:** Implementar la Lambda de consulta y actualización de perfiles de candidatos.

**Dependencias:** Fases 02, 05, 06, 07, 08

**Recursos AWS / archivos afectados:**
- `src/handlers/candidates/index.ts` — GET/PATCH; `pk=CANDIDATE#{cid}`, `sk=PROFILE`
- `src/handlers/candidates/index.test.ts`
- `terraform/lambda-candidates.tf` — Lambda + IAM `GetItem,UpdateItem` + rutas API GW con authorizer JWT

Contrato de API:
```
GET   /candidates/{candidateId}      —                                    → 200 {candidateId,email,fullName,...}
PATCH /candidates/{candidateId}      Body: {fullName?,phone?,linkedinUrl?} → 200 {...}
```

**No cambiar:** contratos y schemas de Fases 01–14

**Criterios de aceptación:**
```bash
npm run build && cd terraform && terraform apply -auto-approve
terraform plan -detailed-exitcode   # exit 0
npx jest src/handlers/candidates/   # todos en verde
```

**Estimación:** 10 min

---

### Fase 16 — Lambda + Rutas: Pipeline Stages CRUD

**Objetivo:** Implementar la Lambda de gestión de etapas del pipeline Kanban por tenant.

**Dependencias:** Fases 02, 05, 06, 07, 08

**Recursos AWS / archivos afectados:**
- `src/handlers/pipeline/stages.ts` — CRUD; `pk=TENANT#{tid}`, `sk=STAGE#{stageId}`; DELETE solo permite CUSTOM (BUILT_IN rechazado con 400); al crear tenant se inicializan 5 etapas BUILT_IN: RECEIVED, SCREENING, INTERVIEWING, OFFER_STAGE, HIRED
- `src/handlers/pipeline/stages.test.ts`
- `terraform/lambda-pipeline.tf` — Lambda + IAM `GetItem,PutItem,UpdateItem,DeleteItem,Query` + rutas API GW

Contrato de API:
```
POST   /tenants/{tid}/pipeline/stages              Body: {name,orderIndex}       → 201 {stageId,name,orderIndex,type:CUSTOM}
GET    /tenants/{tid}/pipeline/stages              —                             → 200 [{stageId,name,orderIndex,type}]
PATCH  /tenants/{tid}/pipeline/stages/{stageId}    Body: {name?,orderIndex?}     → 200 {...}
DELETE /tenants/{tid}/pipeline/stages/{stageId}    — (solo CUSTOM)              → 204
```

**No cambiar:** contratos y schemas de Fases 01–15

**Criterios de aceptación:**
```bash
npm run build && cd terraform && terraform apply -auto-approve
terraform plan -detailed-exitcode   # exit 0
npx jest src/handlers/pipeline/     # todos en verde
```

**Estimación:** 11 min

---

### Fase 17 — Lambda + Ruta: Pipeline Card Move

**Objetivo:** Añadir la ruta que mueve una aplicación a una nueva etapa del Kanban y registra el movimiento.

**Dependencias:** Fases 02, 05, 06, 07, 08, 16

**Recursos AWS / archivos afectados:**
- `src/handlers/pipeline/card.ts` — PUT /applications/{appId}/stage: valida que stageId existe, escribe `pk=APP#{appId}`, `sk=CARD#{ISO8601}` con movedById; publica evento `application.stage_changed`
- `src/handlers/pipeline/card.test.ts`
- `terraform/lambda-pipeline.tf` (actualizar): añadir ruta + IAM `events:PutEvents`

Contrato de API:
```
PUT /applications/{appId}/stage   Body: {stageId}   → 200 {appId,stageId,movedAt}
```

**No cambiar:** rutas de Fase 16, IAM ya definido en lambda-pipeline.tf, Fases 01–16

**Criterios de aceptación:**
```bash
npm run build && cd terraform && terraform apply -auto-approve
terraform plan -detailed-exitcode   # exit 0
npx jest src/handlers/pipeline/     # todos en verde (stages + card)
```

**Estimación:** 10 min

---

### Fase 18 — Lambda + Rutas: Interview CRUD

**Objetivo:** Implementar la Lambda de programación y gestión de entrevistas por aplicación.

**Dependencias:** Fases 02, 05, 06, 07, 08

**Recursos AWS / archivos afectados:**
- `src/handlers/interviews/index.ts` — CRUD; `pk=APP#{appId}`, `sk=INTERVIEW#{id}`; POST publica evento `interview.scheduled`
- `src/handlers/interviews/index.test.ts`
- `terraform/lambda-interviews.tf` — Lambda + IAM `GetItem,PutItem,UpdateItem,Query` + IAM `events:PutEvents` + rutas API GW

Contrato de API:
```
POST   /applications/{appId}/interviews          Body: {interviewerId,type,scheduledAt}   → 201 {interviewId,...}
GET    /applications/{appId}/interviews          —                                        → 200 [{interviewId,...}]
PATCH  /interviews/{interviewId}                 Body: {status?,scheduledAt?}             → 200 {...}
```

**No cambiar:** contratos y schemas de Fases 01–17

**Criterios de aceptación:**
```bash
npm run build && cd terraform && terraform apply -auto-approve
terraform plan -detailed-exitcode   # exit 0
npx jest src/handlers/interviews/   # todos en verde
```

**Estimación:** 11 min

---

### Fase 19 — Lambda + Rutas: Scorecard CRUD

**Objetivo:** Implementar la Lambda de evaluaciones estructuradas post-entrevista.

**Dependencias:** Fases 02, 05, 06, 07, 08, 18

**Recursos AWS / archivos afectados:**
- `src/handlers/scorecards/index.ts` — POST/GET; `pk=INTERVIEW#{id}`, `sk=SCORECARD#{evaluatorId}`; items de competencia como lista dentro del item (no entidades separadas en DynamoDB)
- `src/handlers/scorecards/index.test.ts`
- `terraform/lambda-scorecards.tf` — Lambda + IAM `GetItem,PutItem` + rutas API GW

Contrato de API:
```
POST  /interviews/{interviewId}/scorecard
  Body: {recommendation,notes?,items:[{competency,score:1-5,comment?}]}
  → 201 {scorecardId,recommendation,submittedAt}

GET   /interviews/{interviewId}/scorecard   →  200 {recommendation,notes,items}
```

**No cambiar:** contratos y schemas de Fases 01–18

**Criterios de aceptación:**
```bash
npm run build && cd terraform && terraform apply -auto-approve
terraform plan -detailed-exitcode   # exit 0
npx jest src/handlers/scorecards/   # todos en verde
```

**Estimación:** 10 min

---

### Fase 20 — Lambda + Rutas: Offer Management

**Objetivo:** Implementar la Lambda de gestión de ofertas económicas al candidato.

**Dependencias:** Fases 02, 05, 06, 07, 08

**Recursos AWS / archivos afectados:**
- `src/handlers/offers/index.ts` — POST/GET/PATCH; `pk=APP#{appId}`, `sk=OFFER`; PATCH status→SENT publica evento `offer.sent`
- `src/handlers/offers/index.test.ts`
- `terraform/lambda-offers.tf` — Lambda + IAM `GetItem,PutItem,UpdateItem` + IAM `events:PutEvents` + rutas API GW

Contrato de API:
```
POST   /applications/{appId}/offer      Body: {salary,startDate}           → 201 {offerId,status:DRAFT,...}
GET    /applications/{appId}/offer      —                                  → 200 {...}
PATCH  /applications/{appId}/offer      Body: {salary?,startDate?,status?} → 200 {...}
```

**No cambiar:** contratos y schemas de Fases 01–19

**Criterios de aceptación:**
```bash
npm run build && cd terraform && terraform apply -auto-approve
terraform plan -detailed-exitcode   # exit 0
npx jest src/handlers/offers/       # todos en verde
```

**Estimación:** 10 min

---

### Fase 21 — Lambda: CV Parser (Step Functions Task)

**Objetivo:** Implementar la Lambda que extrae el perfil estructurado de un CV vía LLM, como tarea del pipeline de IA.

**Dependencias:** Fases 03, 05, 06

**Recursos AWS / archivos afectados:**
- `src/handlers/ai/cv-parser/index.ts`:
  - Input: `{ appId: string, cvFileKey: string, postId: string }`
  - Lee CV desde S3 `cv_bucket/{cvFileKey}` → Buffer → base64 o texto
  - Llama LLM API (prompt de extracción): devuelve `{ experience[], education[], skills[] }`
  - Output: `{ appId, postId, extractedProfile: { experience, education, skills } }`
  - Timeout Lambda: 60 s (LLM puede tardar 10–20 s)
- `src/handlers/ai/cv-parser/index.test.ts` — mock S3 y LLM API
- `terraform/lambda-cv-parser.tf`:
  - `aws_lambda_function.cv_parser` — env: `CV_BUCKET_NAME`, `LLM_API_KEY_ARN`, memory: 512 MB, timeout: 60 s
  - IAM inline: `s3:GetObject` sobre `cv_bucket_arn`, `secretsmanager:GetSecretValue` sobre ARN del secret LLM
  - **Sin** event source mapping ni trigger — lo conecta la Fase 24

`terraform/outputs.tf`: añadir `output "cv_parser_lambda_arn"`

**No cambiar:** contratos y schemas de Fases 01–20

**Criterios de aceptación:**
```bash
npm run build && cd terraform && terraform apply -auto-approve
terraform plan -detailed-exitcode   # exit 0
npx jest src/handlers/ai/cv-parser/ # todos en verde

aws lambda get-function-configuration \
  --function-name lti-ats-dev-cv-parser \
  --query '{State:State,Timeout:Timeout,MemorySize:MemorySize}' --output json
# Esperado: {"State":"Active","Timeout":60,"MemorySize":512}
```

**Estimación:** 13 min

---

### Fase 22 — Lambda: Candidate Scorer (Step Functions Task)

**Objetivo:** Implementar la Lambda que calcula el fit score de un candidato contra el JD, como tarea del pipeline de IA.

**Dependencias:** Fases 02, 05, 06

**Recursos AWS / archivos afectados:**
- `src/handlers/ai/scorer/index.ts`:
  - Input: `{ appId, postId, extractedProfile }`
  - Lee `JOB_POSTING` de DynamoDB para obtener description/JD
  - Llama LLM API (prompt de scoring): devuelve `overallScore`, `experienceScore`, `skillsScore` (0–100), `summary`, `modelVersion`
  - Output: `{ appId, overallScore, experienceScore, skillsScore, summary, modelVersion }`
- `src/handlers/ai/scorer/index.test.ts`
- `terraform/lambda-scorer.tf`:
  - `aws_lambda_function.scorer` — env: `TABLE_NAME`, `LLM_API_KEY_ARN`, memory: 512 MB, timeout: 60 s
  - IAM inline: `dynamodb:GetItem` sobre `main_table_arn`, `secretsmanager:GetSecretValue`

`terraform/outputs.tf`: añadir `output "scorer_lambda_arn"`

**No cambiar:** contratos y schemas de Fases 01–21

**Criterios de aceptación:**
```bash
npm run build && cd terraform && terraform apply -auto-approve
terraform plan -detailed-exitcode   # exit 0
npx jest src/handlers/ai/scorer/    # todos en verde

aws lambda get-function-configuration \
  --function-name lti-ats-dev-scorer \
  --query 'State' --output text
# Esperado: "Active"
```

**Estimación:** 12 min

---

### Fase 23 — Lambda: AI Results Persistor (Step Functions Task)

**Objetivo:** Implementar la Lambda que persiste el resultado del screening en DynamoDB con trazabilidad de modelo.

**Dependencias:** Fases 02, 05, 06

**Recursos AWS / archivos afectados:**
- `src/handlers/ai/persistor/index.ts`:
  - Input: `{ appId, overallScore, experienceScore, skillsScore, summary, modelVersion }`
  - Escribe `pk=APP#{appId}`, `sk=AI_RESULT` con todos los scores y `createdAt`
  - Output: `{ appId, persisted: true }`
- `src/handlers/ai/persistor/index.test.ts`
- `terraform/lambda-ai-persistor.tf`:
  - `aws_lambda_function.ai_persistor` — env: `TABLE_NAME`, memory: 128 MB, timeout: 10 s
  - IAM inline: `dynamodb:{PutItem,UpdateItem}` sobre `main_table_arn`

`terraform/outputs.tf`: añadir `output "ai_persistor_lambda_arn"`

**No cambiar:** contratos y schemas de Fases 01–22

**Criterios de aceptación:**
```bash
npm run build && cd terraform && terraform apply -auto-approve
terraform plan -detailed-exitcode   # exit 0
npx jest src/handlers/ai/persistor/ # todos en verde
```

**Estimación:** 8 min

---

### Fase 24 — Step Functions: CV Screening State Machine

**Objetivo:** Crear el Express Workflow que orquesta CV Parser → Scorer → Results Persistor.

**Dependencias:** Fases 21, 22, 23

**Recursos AWS / archivos afectados:**
- `terraform/step-functions.tf`:
  - `aws_iam_role.sfn_cv_screening` — trust `states.amazonaws.com`, policy: `lambda:InvokeFunction` sobre los 3 ARNs
  - `aws_sfn_state_machine.cv_screening` — type `EXPRESS`, definición ASL:

```json
{
  "Comment": "LTI ATS CV Screening Pipeline",
  "StartAt": "CVParser",
  "States": {
    "CVParser": {
      "Type": "Task",
      "Resource": "${cv_parser_lambda_arn}",
      "Next": "CandidateScorer",
      "Retry": [{"ErrorEquals":["Lambda.ServiceException","Lambda.TooManyRequestsException"],"MaxAttempts":2,"IntervalSeconds":2}],
      "Catch": [{"ErrorEquals":["States.ALL"],"Next":"HandleError","ResultPath":"$.error"}]
    },
    "CandidateScorer": {
      "Type": "Task",
      "Resource": "${scorer_lambda_arn}",
      "Next": "ResultsPersistor",
      "Retry": [{"ErrorEquals":["Lambda.ServiceException"],"MaxAttempts":2,"IntervalSeconds":2}],
      "Catch": [{"ErrorEquals":["States.ALL"],"Next":"HandleError","ResultPath":"$.error"}]
    },
    "ResultsPersistor": {
      "Type": "Task",
      "Resource": "${ai_persistor_lambda_arn}",
      "End": true
    },
    "HandleError": {
      "Type": "Pass",
      "End": true
    }
  }
}
```

`terraform/outputs.tf`: añadir `output "sfn_cv_screening_arn"`

**No cambiar:** ARNs de las Lambdas de Fases 21–23, schemas de Fases 01–23

**Criterios de aceptación:**
```bash
cd terraform && terraform apply -auto-approve
terraform plan -detailed-exitcode   # exit 0

aws stepfunctions describe-state-machine \
  --state-machine-arn $(terraform output -raw sfn_cv_screening_arn) \
  --query '{Status:status,Type:type}' --output json
# Esperado: {"Status":"ACTIVE","Type":"EXPRESS"}
```

**Estimación:** 10 min

---

### Fase 25 — Lambda: SQS CV Consumer → Step Functions Trigger

**Objetivo:** Implementar la Lambda que consume mensajes de la cola CV y arranca la state machine de screening.

**Dependencias:** Fases 04, 05, 06, 24

**Recursos AWS / archivos afectados:**
- `src/handlers/ai/cv-consumer/index.ts` — `SQSHandler`: por cada record parsea `{ appId, cvFileKey, postId }`, llama `SFNClient.startExecution` con input JSON; errores de parseo se registran y el mensaje se elimina (no reencolar por datos malformados)
- `src/handlers/ai/cv-consumer/index.test.ts`
- `terraform/lambda-cv-consumer.tf`:
  - `aws_lambda_function.cv_consumer` — env: `SFN_ARN`, `TABLE_NAME`, timeout: 30 s
  - IAM inline: `states:StartExecution` sobre `sfn_cv_screening_arn`, `sqs:{ReceiveMessage,DeleteMessage,GetQueueAttributes}` sobre `cv_queue_arn`
  - `aws_lambda_event_source_mapping.cv_queue` — `event_source_arn=cv_queue_arn`, `batch_size=1`, `bisect_batch_on_function_error=true`

**No cambiar:** `sqs.tf` (no modificar la cola), `step-functions.tf`, Fases 01–24

**Criterios de aceptación:**
```bash
npm run build && cd terraform && terraform apply -auto-approve
terraform plan -detailed-exitcode   # exit 0
npx jest src/handlers/ai/cv-consumer/ # todos en verde

aws sqs send-message \
  --queue-url $(terraform output -raw cv_queue_url) \
  --message-body '{"appId":"smoke-test-1","cvFileKey":"raw/test.pdf","postId":"p1"}'
sleep 8
aws stepfunctions list-executions \
  --state-machine-arn $(terraform output -raw sfn_cv_screening_arn) \
  --max-results 1 \
  --query 'executions[0].name' --output text
# Debe devolver un execution name (no None)
```

**Estimación:** 12 min

---

### Fase 26 — Lambda + Ruta: JD Generator (síncrono)

**Objetivo:** Implementar el endpoint síncrono que genera o mejora una descripción de puesto usando el LLM.

**Dependencias:** Fases 05, 06, 07, 08

**Recursos AWS / archivos afectados:**
- `src/handlers/ai/jd-generator/index.ts` — POST /ai/jd-generate con authorizer JWT; Body: `{ role, department, requirements? }`; llama LLM API síncronamente; devuelve `{ generatedJd: string, biasWarnings?: string[] }`
- `src/handlers/ai/jd-generator/index.test.ts` — mock LLM
- `terraform/lambda-jd-generator.tf`:
  - `aws_lambda_function.jd_generator` — env: `LLM_API_KEY_ARN`, timeout: 30 s, memory: 256 MB
  - IAM inline: `secretsmanager:GetSecretValue` sobre ARN del secret LLM
  - Ruta API GW: `/ai/jd-generate` (POST) con authorizer JWT

Contrato de API:
```
POST /ai/jd-generate   Body: {role,department,requirements?}   → 200 {generatedJd,biasWarnings?}
```

**No cambiar:** contratos y schemas de Fases 01–25

**Criterios de aceptación:**
```bash
npm run build && cd terraform && terraform apply -auto-approve
terraform plan -detailed-exitcode   # exit 0
npx jest src/handlers/ai/jd-generator/ # todos en verde
```

**Estimación:** 10 min

---

### Fase 27 — Lambda + Ruta: Bias Detector (síncrono)

**Objetivo:** Implementar el endpoint síncrono que detecta lenguaje sesgado en un texto de oferta.

**Dependencias:** Fases 05, 06, 07, 08

**Recursos AWS / archivos afectados:**
- `src/handlers/ai/bias-detector/index.ts` — POST /ai/bias-check; Body: `{ text: string }`; llama LLM API con prompt de detección de sesgo; devuelve `{ hasBias: boolean, issues: Array<{phrase, suggestion}> }`
- `src/handlers/ai/bias-detector/index.test.ts`
- `terraform/lambda-bias-detector.tf`:
  - `aws_lambda_function.bias_detector` — env: `LLM_API_KEY_ARN`, timeout: 30 s, memory: 256 MB
  - IAM inline: `secretsmanager:GetSecretValue`
  - Ruta API GW: `/ai/bias-check` (POST) con authorizer JWT

Contrato de API:
```
POST /ai/bias-check   Body: {text}   → 200 {hasBias,issues:[{phrase,suggestion}]}
```

**No cambiar:** contratos y schemas de Fases 01–26

**Criterios de aceptación:**
```bash
npm run build && cd terraform && terraform apply -auto-approve
terraform plan -detailed-exitcode   # exit 0
npx jest src/handlers/ai/bias-detector/ # todos en verde
```

**Estimación:** 9 min

---

### Fase 28 — SQS: Notification Queue + DLQ

**Objetivo:** Crear la cola SQS para desacoplar el envío de notificaciones del flujo principal de negocio.

**Dependencias:** Fase 01

**Recursos AWS / archivos afectados:**
- `terraform/sqs.tf` (actualizar): añadir `aws_sqs_queue.notif_dlq` y `aws_sqs_queue.notif_queue`

Configuración:
```
DLQ   : lti-ats-{env}-notif-dlq    — visibility_timeout=60s, retention=14d
Queue : lti-ats-{env}-notif-queue  — visibility_timeout=30s, retention=4d
        redrive_policy: maxReceiveCount=3 → notif_dlq
```

`terraform/outputs.tf`: añadir `output "notif_queue_url"` y `output "notif_queue_arn"`

**No cambiar:** `cv_queue` y `cv_dlq` (Fase 04), Fases 01–27

**Criterios de aceptación:**
```bash
cd terraform && terraform apply -auto-approve
terraform plan -detailed-exitcode   # exit 0

aws sqs get-queue-attributes \
  --queue-url $(terraform output -raw notif_queue_url) \
  --attribute-names RedrivePolicy \
  --query 'Attributes.RedrivePolicy' --output text | jq '.maxReceiveCount'
# Esperado: 3
```

**Estimación:** 5 min

---

### Fase 29 — Lambda: Notification Dispatcher (SQS → SES)

**Objetivo:** Implementar la Lambda que consume la cola de notificaciones y envía emails via SES.

**Dependencias:** Fases 05, 06, 28

**Recursos AWS / archivos afectados:**
- `src/handlers/notifications/index.ts` — `SQSHandler`; parsea `{ type, recipientEmail, templateData }`; selecciona template según `type` (`application.received`, `application.status_changed`, `interview.scheduled`); llama `SESClient.SendEmailCommand`; errores de envío no reencolan (evitar spam): log + commit
- `src/handlers/notifications/index.test.ts` — mock SES
- `terraform/lambda-notifications.tf`:
  - `aws_lambda_function.notifications` — env: `SES_FROM_ADDRESS`, `NOTIF_QUEUE_URL`, timeout: 10 s
  - IAM inline: `ses:SendEmail` (resource `*` acotado por condición `ses:FromAddress`), `sqs:{ReceiveMessage,DeleteMessage,GetQueueAttributes}` sobre `notif_queue_arn`
  - `aws_lambda_event_source_mapping.notif_queue` — `batch_size=10`

**No cambiar:** `notif_queue` (Fase 28), Fases 01–28

**Criterios de aceptación:**
```bash
npm run build && cd terraform && terraform apply -auto-approve
terraform plan -detailed-exitcode   # exit 0
npx jest src/handlers/notifications/ # todos en verde

aws lambda get-function-configuration \
  --function-name lti-ats-dev-notifications \
  --query 'State' --output text
# Esperado: "Active"
```

**Estimación:** 11 min

---

### Fase 30 — EventBridge: Reglas de Enrutamiento de Eventos de Dominio

**Objetivo:** Crear las reglas EventBridge que enrutan eventos de dominio a las colas SQS apropiadas.

**Dependencias:** Fases 04, 28

**Recursos AWS / archivos afectados:**
- `terraform/eventbridge.tf`:
  - Regla 1: `aws_cloudwatch_event_rule.application_received` — pattern `{ "source": ["lti-ats.core"], "detail-type": ["application.received"] }`; target: `cv_queue_arn` con IAM role
  - Regla 2: `aws_cloudwatch_event_rule.notifications` — pattern `{ "source": ["lti-ats.core"], "detail-type": ["application.status_changed","interview.scheduled","offer.sent"] }`; target: `notif_queue_arn`
  - `aws_sqs_queue_policy.cv_queue_eventbridge` — allow `events.amazonaws.com` → `sqs:SendMessage` sobre `cv_queue`
  - `aws_sqs_queue_policy.notif_queue_eventbridge` — idem sobre `notif_queue`
  - IAM roles para EventBridge → SQS

**No cambiar:** `cv_queue`, `notif_queue`, Fases 01–29

**Criterios de aceptación:**
```bash
cd terraform && terraform apply -auto-approve
terraform plan -detailed-exitcode   # exit 0

aws events put-events --entries '[{
  "Source":"lti-ats.core",
  "DetailType":"application.received",
  "Detail":"{\"appId\":\"smoke-1\",\"cvFileKey\":\"raw/test.pdf\",\"postId\":\"p1\"}",
  "EventBusName":"default"
}]' --query 'FailedEntryCount' --output text
# Esperado: 0

sleep 3
aws sqs get-queue-attributes \
  --queue-url $(terraform output -raw cv_queue_url) \
  --attribute-names ApproximateNumberOfMessages \
  --query 'Attributes.ApproximateNumberOfMessages' --output text
# Esperado: "1" (o más)
```

**Estimación:** 10 min

---

### Fase 31 — API Gateway WebSocket: API Base + Stage dev

**Objetivo:** Crear el API Gateway WebSocket API para la colaboración en tiempo real, independiente del REST API.

**Dependencias:** Fase 01

**Recursos AWS / archivos afectados:**
- `terraform/apigw-websocket.tf`:
  - `aws_apigatewayv2_api.websocket` — protocol_type `WEBSOCKET`, route_selection_expression `$request.body.action`
  - `aws_apigatewayv2_stage.ws_dev` — name `dev`, auto_deploy `true`
  - `aws_cloudwatch_log_group.ws_dev`
- `terraform/outputs.tf`: añadir `output "ws_api_id"`, `output "ws_api_endpoint"`, `output "ws_api_execution_arn"`

**No cambiar:** `apigw-rest.tf` (no tocar el REST API), Fases 01–30

**Criterios de aceptación:**
```bash
cd terraform && terraform apply -auto-approve
terraform plan -detailed-exitcode   # exit 0

aws apigatewayv2 get-api --api-id $(terraform output -raw ws_api_id) \
  --query 'ProtocolType' --output text
# Esperado: WEBSOCKET
```

**Estimación:** 7 min

---

### Fase 32 — Lambda: WebSocket $connect / $disconnect

**Objetivo:** Implementar los handlers de conexión y desconexión WebSocket con tracking en DynamoDB.

**Dependencias:** Fases 02, 05, 06, 31

**Recursos AWS / archivos afectados:**
- `src/handlers/websocket/connect/index.ts`:
  - `$connect`: extrae `token` del querystring, valida JWT, escribe `pk=CONN#{connectionId}`, `sk=META` con `userId`, `tenantId`, `ttl=now+86400`
  - `$disconnect`: elimina `pk=CONN#{connectionId}`, `sk=META`
- `src/handlers/websocket/connect/index.test.ts`
- `terraform/lambda-ws-connect.tf`:
  - `aws_lambda_function.ws_connect` — env: `TABLE_NAME`, `JWT_SECRET_ARN`, timeout: 10 s
  - IAM inline: `dynamodb:{PutItem,DeleteItem}` sobre `main_table_arn`, `secretsmanager:GetSecretValue`
  - `aws_apigatewayv2_integration.ws_connect` — integration_type `AWS_PROXY`
  - `aws_apigatewayv2_route.connect` — routeKey `$connect`
  - `aws_apigatewayv2_route.disconnect` — routeKey `$disconnect`
  - `aws_lambda_permission.ws_connect`

**No cambiar:** `apigw-websocket.tf`, esquema DynamoDB, Fases 01–31

**Criterios de aceptación:**
```bash
npm run build && cd terraform && terraform apply -auto-approve
terraform plan -detailed-exitcode   # exit 0
npx jest src/handlers/websocket/connect/ # todos en verde

aws apigatewayv2 get-routes --api-id $(terraform output -raw ws_api_id) \
  --query 'Items[?RouteKey==`$connect`].RouteKey' --output text
# Esperado: "$connect"

aws apigatewayv2 get-routes --api-id $(terraform output -raw ws_api_id) \
  --query 'Items[?RouteKey==`$disconnect`].RouteKey' --output text
# Esperado: "$disconnect"
```

**Estimación:** 12 min

---

### Fase 33 — Lambda: WebSocket Broadcast Handler

**Objetivo:** Implementar la Lambda que envía actualizaciones de pipeline en tiempo real a todos los clientes conectados del tenant.

**Dependencias:** Fases 02, 05, 06, 31, 32

**Recursos AWS / archivos afectados:**
- `src/handlers/websocket/broadcast/index.ts`:
  - Ruta custom `pipeline.update`: recibe `{ action: "pipeline.update", tenantId, payload }`
  - Consulta DynamoDB por todas las conexiones activas del tenant (GSI1 o scan con filter `pk begins_with CONN#` + `tenantId`)
  - Para cada `connectionId`, llama `ApiGatewayManagementApiClient.PostToConnectionCommand`
  - Captura `GoneException` (conexión caducada) → elimina registro de DynamoDB
- `src/handlers/websocket/broadcast/index.test.ts`
- `terraform/lambda-ws-broadcast.tf`:
  - `aws_lambda_function.ws_broadcast` — env: `TABLE_NAME`, `WS_ENDPOINT` (construido como `${ws_api_id}.execute-api.us-east-1.amazonaws.com/${ws_stage}`), timeout: 15 s
  - IAM inline: `dynamodb:{Query,DeleteItem}` sobre `main_table_arn`, `execute-api:ManageConnections` sobre `${ws_api_execution_arn}/*`
  - `aws_apigatewayv2_integration.ws_broadcast`
  - `aws_apigatewayv2_route.pipeline_update` — routeKey `pipeline.update`
  - `aws_lambda_permission.ws_broadcast`

**No cambiar:** `apigw-websocket.tf`, `lambda-ws-connect.tf`, Fases 01–32

**Criterios de aceptación:**
```bash
npm run build && cd terraform && terraform apply -auto-approve
terraform plan -detailed-exitcode   # exit 0
npx jest src/handlers/websocket/broadcast/ # todos en verde

aws apigatewayv2 get-routes --api-id $(terraform output -raw ws_api_id) \
  --query 'Items[?RouteKey==`pipeline.update`].RouteKey' --output text
# Esperado: "pipeline.update"
```

**Estimación:** 13 min

---

### Fase 34 — S3 + CloudFront: SPA Frontend Hosting

**Objetivo:** Crear el bucket S3 y la distribución CloudFront para servir la SPA de React.

**Dependencias:** Fase 01

**Recursos AWS / archivos afectados:**
- `terraform/cloudfront.tf`:
  - `aws_s3_bucket.frontend` — `lti-ats-{env}-frontend`, acceso privado
  - `aws_cloudfront_origin_access_control.frontend`
  - `aws_cloudfront_distribution.frontend`:
    - Origin: S3 frontend bucket vía OAC
    - `default_root_object: index.html`
    - Custom error: `error_code=404` → `response_page_path=/index.html`, `response_code=200` (SPA routing)
    - `viewer_certificate`: default CloudFront cert
    - `price_class: PriceClass_100`
    - `compress: true`
  - `aws_s3_bucket_policy.frontend` — allow CloudFront OAC `s3:GetObject`
- `terraform/outputs.tf`: añadir `output "cloudfront_domain"`, `output "cloudfront_distribution_id"`, `output "frontend_bucket_name"`

**No cambiar:** todos los recursos de Fases 01–33 (CloudFront es independiente del backend)

**Criterios de aceptación:**
```bash
cd terraform && terraform apply -auto-approve   # CloudFront tarda ~5 min en desplegarse
terraform plan -detailed-exitcode   # exit 0

aws cloudfront get-distribution \
  --id $(terraform output -raw cloudfront_distribution_id) \
  --query 'Distribution.Status' --output text
# Esperado: "Deployed"

printf '<!doctype html><html><body>LTI ATS</body></html>' | \
  aws s3 cp - s3://$(terraform output -raw frontend_bucket_name)/index.html \
  --content-type text/html

curl -s https://$(terraform output -raw cloudfront_domain)/ | grep -c "LTI ATS"
# Esperado: 1
```

**Estimación:** 10 min (+ ~5 min de propagación de CloudFront)

---

### Fase 35 — Lambda: Integration Hub Stub (Job Board Publisher)

**Objetivo:** Crear un stub del Integration Hub que recibe eventos `posting.published` y registra el payload que se enviaría a job boards externos, sin hacer llamadas reales.

**Dependencias:** Fases 05, 06, 30

**Recursos AWS / archivos afectados:**
- `src/handlers/integration-hub/index.ts` — `EventBridgeHandler`: extrae `{ postId, boardName, tenantId }` del detail; registra en CloudWatch Logs el payload; devuelve `{ status: "queued", boardName, postId }`
- `src/handlers/integration-hub/index.test.ts`
- `terraform/lambda-integration-hub.tf`:
  - `aws_lambda_function.integration_hub` — timeout: 10 s (solo logs, sin llamadas externas)
  - `aws_cloudwatch_event_rule.posting_published` — pattern `{ "source": ["lti-ats.core"], "detail-type": ["posting.published"] }`
  - `aws_cloudwatch_event_target.integration_hub` — targetId + Lambda ARN
  - `aws_lambda_permission.eventbridge_integration_hub`

**No cambiar:** `eventbridge.tf` (no modificar reglas existentes), Fases 01–34

**Criterios de aceptación:**
```bash
npm run build && cd terraform && terraform apply -auto-approve
terraform plan -detailed-exitcode   # exit 0
npx jest src/handlers/integration-hub/ # todos en verde

aws events put-events --entries '[{
  "Source":"lti-ats.core",
  "DetailType":"posting.published",
  "Detail":"{\"postId\":\"p1\",\"boardName\":\"linkedin\",\"tenantId\":\"t1\"}",
  "EventBusName":"default"
}]' --query 'FailedEntryCount' --output text
# Esperado: 0

sleep 5
aws logs filter-log-events \
  --log-group-name /aws/lambda/lti-ats-dev-integration-hub \
  --start-time $(($(date +%s) - 30))000 \
  --filter-pattern '"posting.published"' \
  --query 'length(events)' --output text
# Esperado: 1 (o más)
```

**Estimación:** 9 min

---

## Resumen de Supuestos Utilizados

| ID | Supuesto | Impacto si es incorrecto |
|---|---|---|
| S1 | Región `us-east-1` | Cambiar la región en `variables.tf` y los ARNs hardcodeados; verificar disponibilidad de servicios |
| S2 | Una sola cuenta AWS con workspaces dev/prod | Multi-cuenta requiere backend por cuenta y roles cross-account |
| S3 | Naming `lti-ats-{env}-{recurso}` | Cambiar `locals.prefix`; IAM scope policies deben actualizarse |
| S4 | S3 + DynamoDB para Terraform state ya existen | Si no existen, crearlos manualmente antes de la Fase 01 |
| S5 | Secret JWT en Secrets Manager ya existe | Si no existe, crearlo: `aws secretsmanager create-secret --name lti-ats/dev/jwt-secret --secret-string '{"secret":"..."}'` |
| S6 | API key del LLM en Secrets Manager ya existe | Sin este secret, las Fases 21–22, 26–27 fallan en runtime |
| S7 | Identidad SES verificada | Sin SES verificado, la Fase 29 devuelve 400 en producción |
| S8 | Autenticación JWT custom (sin Cognito) | Integrar Cognito requiere cambiar el authorizer de Fase 08 y los contratos de token |
| S9 | CloudFront con dominio por defecto | Añadir dominio propio requiere ACM cert + alias en Fase 34 |
| S10 | LLM externo vía API (no modelo propio) | Modelos propios requieren infraestructura GPU y pipeline de entrenamiento |
| S11 | `npm run build` antes de cada `terraform apply` con Lambda | Sin compilar, la Lambda usará el código anterior; automatizar con pre-apply hook en CI/CD |

---

*PRD versión 1.0 — LTI ATS Serverless AWS*  
*35 fases · topológicamente ordenadas · cada una ejecutable en 5–15 min por un agente de codificación*
