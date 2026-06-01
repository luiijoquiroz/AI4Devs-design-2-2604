# Historial de Prompts — LTI ATS (LJQR)

**Autor:** Luis Quiroz (LJQR)  
**Repositorio:** AI4Devs-design-2 · carpeta `LTI-LJQR/`

---

## Prompt 1 — Discovery y documento de producto LTI

**Objetivo:** Generar el documento de descubrimiento completo del ATS LTI: descripción, valor añadido, ventajas competitivas, FODA, funcionalidades, beneficios, alternativas, customer journey, casos de uso, preguntas de discovery y modelo de datos.

**Prompt usado:**

```
Actúa como un Product Manager senior con experiencia en HR Tech.
Necesito diseñar un ATS (Applicant Tracking System) SaaS llamado LTI para empresas medianas
(50-500 empleados) que quieren modernizar su proceso de contratación.

Genera un documento de discovery completo que incluya:
1. Descripción del software, valor añadido y ventajas competitivas vs. ATS legacy
2. Análisis FODA completo (Fortalezas, Debilidades, Oportunidades, Amenazas)
3. Listado de funcionalidades principales ordenadas por prioridad descendente (mínimo 15)
4. Beneficios para el cliente (cuantitativos y cualitativos)
5. Alternativas al ATS y cuándo son relevantes
6. Customer Journey completo (desde la detección de necesidad hasta la renovación)
7. Preguntas de discovery adicionales para profundizar (negocio, usuarios, técnico, integraciones, métricas)
8. Casos de uso principales (mínimo 3) con diagramas Mermaid

Formato: Markdown. Usa diagramas Mermaid donde aplique. Marca los supuestos como *(supuesto)*.
```

**Resultado:** Archivo `LTI-LJQR/LTI-LJQR.md` con discovery completo, 18 funcionalidades, 8 fases del customer journey, 3 casos de uso con diagramas Mermaid, y 30+ preguntas de discovery.

**Efectividad:** Alta. La estructura explícita de 8 secciones numeradas y el contexto de dominio (HR Tech, tamaño de empresa) produjeron un documento coherente y completo. La instrucción de marcar supuestos evitó que el modelo inventa datos de mercado como hechos.

---

## Prompt 2 — Modelo de negocio y arquitectura técnica

**Objetivo:** Generar el Lean Canvas, modelo de datos (ERD), arquitectura del sistema (SOA + C4) y diagramas técnicos.

**Prompt usado:**

```
A partir del documento de discovery de LTI ATS generado anteriormente, genera la segunda parte
del documento con el modelo de negocio y la arquitectura técnica:

1. Lean Canvas (9 bloques: Problema, Segmentos, Propuesta de Valor Única, Solución, Canales,
   Ingresos, Costos, Métricas Clave, Ventaja Injusta) con diagrama Mermaid mindmap
2. Modelo de datos completo (ERD con las entidades principales: Tenant, User, Job Requisition,
   Job Posting, Application, Candidate, Pipeline Stage, Pipeline Card, Interview, Scorecard,
   AI Screening Result, Offer) con diagrama Mermaid ER
3. Arquitectura del sistema de alto nivel (SOA con API Gateway, Lambdas, DynamoDB, SQS, 
   Step Functions, EventBridge, S3, SES) con diagrama Mermaid graph
4. Diagrama C4 de componentes para el servicio de IA (CV Parser, Candidate Scorer, 
   JD Generator, Bias Detector, Model Registry, Results Persistor)

Stack técnico: serverless AWS, Node.js/TypeScript, Terraform, React frontend.
Formato: Markdown con diagramas Mermaid. Añadir en archivo separado LTI-LJQR-architecture.md.
```

**Resultado:** Archivo `LTI-LJQR/LTI-LJQR-architecture.md` con Lean Canvas, ERD de 16 entidades, diagrama SOA y C4 del servicio de IA.

**Efectividad:** Alta. Especificar el stack técnico concreto (Lambda, DynamoDB, SQS, Step Functions) hizo que el modelo generara una arquitectura coherente con la pila real en lugar de una genérica. La separación en archivo distinto respetó la instrucción de `CLAUDE.md` de no duplicar contenido.

---

## Prompt 3 — PRD ejecutable por agentes: 35 fases serverless AWS

**Objetivo:** Generar un PRD estructurado en fases atómicas, ejecutable por agentes de codificación (Cursor, Claude Code), con criterios de aceptación verificables y orden topológico estricto.

**Prompt usado:**

```
# Rol
Eres un Technical Product Manager senior y Staff Engineer serverless en AWS, experto en redactar
PRDs (Product Requirements Documents) ejecutables por agentes de IA de codificacion (Cursor,
Claude Code). Dominas Lambda, API Gateway, DynamoDB, Step Functions, EventBridge, SQS/SNS, S3,
CloudFront e IAM, con Terraform como IaC y handlers en Node.js/TypeScript con AWS SDK v3. Conoces
por que fallan los agentes: contexto ambiguo, fases grandes y criterios no verificables.

# Objetivo
Redactar un PRD para un Applicant Tracking System (ATS) sobre arquitectura serverless en AWS,
estructurado en fases secuenciales atomicas, cada una ejecutable por un agente en 5-15 minutos.

# Contexto
Proyecto greenfield (sin codigo previo). Stack: Lambda, API Gateway REST y WebSocket, DynamoDB,
Step Functions, EventBridge, SQS, SNS, S3, CloudFront, IAM; handlers en TypeScript con AWS SDK v3;
Terraform; frontend React (rol colaborativo).

# Instrucciones
1. Divide el trabajo en fases secuenciales numeradas, en orden topologico.
2. Dimensiona cada fase a una primitiva serverless (un Lambda, una tabla, una ruta, una maquina
   de estados o un componente React).
3. Toda fase sigue plantilla fija: ID/titulo | Objetivo | Dependencias | Recursos AWS/archivos
   afectados | No cambiar | Criterios de aceptacion (comandos verificables) | Estimacion.
4. Criterios verificables: terraform validate/plan, tsc, jest, aws CLI describe/get.
5. Cada fase declara que NO debe cambiar (estado Terraform previo, contratos API, key schemas).
6. Incluye seccion "Non-goals" y supuestos de entorno.

# Restricciones
- Toda infraestructura con Terraform; prohibido cambios manuales.
- TypeScript con AWS SDK v3 modular; no aws-sdk v2.
- No uses lenguaje ambiguo; cada criterio debe ser comprobable objetivamente.
- No agrupes multiples primitivas en una sola fase.
- No asumas region, cuenta ni dominios no provistos; declaralos como supuesto.
```

**Resultado:** Archivo `LTI-LJQR/LTI-LJQR-PRD.md` con 35 fases atómicas, 11 supuestos de entorno, sección Non-goals, estructura de archivos completa, tabla de key patterns DynamoDB y ASL de Step Functions.

**Efectividad:** Muy alta. El rol doble (PM + Staff Engineer serverless) fue clave: produjo criterios de aceptación técnicamente precisos (comandos AWS CLI concretos) en lugar de criterios vagos. La restricción "no agrupes múltiples primitivas" fue el parámetro más importante para mantener el granulado correcto de fases (5-15 min cada una).

---

## Prompt 4 — User Stories, Backlog priorizado, Tickets técnicos y Estimación

**Objetivo:** Generar la documentación de implementación completa: User Stories con Gherkin, backlog MoSCoW, análisis de prompts, tickets técnicos para US-05 y estimación Fibonacci.

**Prompt usado:**

```
# Rol
Eres un Product Manager y Business Analyst senior con experiencia en metodologias agiles (Scrum),
especializado en traducir un PRD en artefactos de implementacion: User Stories, backlog priorizado,
tickets tecnicos y estimacion. Dominas INVEST, criterios de aceptacion en Gherkin y refinamiento
de backlog.

# Objetivo
A partir del PRD ya generado para LTI (funcionalidades clave, casos de uso, modelo de datos,
diseno de sistema) y su stack serverless en AWS, preparar la documentacion de implementacion:
User Stories, backlog priorizado, tickets tecnicos y estimacion de esfuerzo.

# Contexto
LTI: ATS serverless en AWS, greenfield (Lambda, API Gateway, DynamoDB, Step Functions, EventBridge,
SQS/SNS, S3, CloudFront, IAM; handlers en TypeScript con SDK v3; Terraform; frontend React).
El PRD basico (funcionalidades, casos de uso, modelo de datos, diseno y C4) fue generado en pasos
previos y es el insumo.

# Instrucciones
1. User Stories: genera al menos 2 (idealmente las que cubran los casos de uso principales).
   Aplica plantilla comun: "Como [rol] quiero [accion] para [beneficio]", criterios Gherkin
   (Given/When/Then) y cumplimiento INVEST.
2. Backlog: organiza en backlog priorizado con metodologia MoSCoW, justifica el orden.
3. Experimentacion de prompts (meta): redacta y prueba 2-3 prompts distintos para generar
   el backlog. Entrega cada prompt integro, indica cual dio mejor resultado y concluye por que.
4. Tickets: elige una User Story y descomponla en tickets tecnicos aterrizados al stack
   (recursos AWS, modulos Terraform, handlers TS), como en sesion de planning; cada ticket con
   tarea, recurso afectado y definicion de hecho.
5. Estimacion: estima el esfuerzo con Fibonacci (story points), declarada y aplicada
   consistentemente.

# Restricciones
- Usa una sola plantilla comun para TODAS las User Stories.
- No inventes funcionalidades fuera del PRD previo; marca los supuestos.
- Criterios de aceptacion verificables y objetivos.
- Tickets tecnicos y especificos del stack (serverless/Terraform/React), no genericos.
- Una unica metodologia de priorizacion y una unica de estimacion.
- Manten coherencia con el modelo de datos y casos de uso ya definidos.
```

**Resultado:** Archivo `LTI-LJQR/UserStories-LJQR.md` con 8 User Stories (INVEST + Gherkin), backlog MoSCoW de 15 ítems, análisis de 3 variantes de prompt para backlog, 8 tickets técnicos para US-05 (screening IA) y tabla de estimación Fibonacci (36 SP total).

**Efectividad:** Muy alta. El rol combinado (PM + BA) con restricción de "no inventar funcionalidades" ancló el output al PRD existente. La instrucción de "experimentación meta de prompts" fue clave para producir la sección 3 con análisis genuino. La User Story elegida para tickets (US-05) fue la más rica técnicamente al cubrir EventBridge, SQS, Step Functions y 3 Lambdas asíncronas.

---

## Análisis transversal de prompts efectivos

| Característica | Impacto en calidad del output |
|---|---|
| **Rol dual (dominio + técnica)** | El modelo adopta el nivel de detalle correcto: ni demasiado abstracto (solo PM) ni demasiado de implementación (solo ingeniero) |
| **Restricciones explícitas de "no hacer"** | Más efectivas que las instrucciones positivas para evitar alucinaciones: "no inventes funcionalidades", "no agrupes múltiples primitivas", "no uses lenguaje ambiguo" |
| **Criterio de verificación concreto** | Pedir "comandos AWS CLI verificables" en lugar de "criterios medibles" produce outputs accionables y reduce ambigüedad |
| **North Star + restricciones de equipo** | Anclar la priorización a una métrica de negocio (time-to-fill ≥25%) y a restricciones reales (4 devs, sprints 2 semanas) produce backlogs más realistas que los basados en "importancia genérica" |
| **Contexto del documento anterior** | Referenciar explícitamente el output del paso previo ("el PRD generado en pasos anteriores") evita que el modelo reinvente el dominio y mantiene coherencia de entidades y patrones de clave DynamoDB |
