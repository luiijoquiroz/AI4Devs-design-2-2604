# LTI ATS — Discovery, Modelo de Negocio y Arquitectura

---

## 0. Descripción del Software, Valor Añadido, Ventajas Competitivas y Matriz FODA

### Descripción

**LTI** es una plataforma SaaS de Applicant Tracking System (ATS — sistema para gestionar el ciclo completo de reclutamiento, desde la apertura de una vacante hasta la incorporación del candidato) diseñada para empresas que quieren modernizar su proceso de contratación. A diferencia de los ATS tradicionales, que fueron concebidos como repositorios de CVs, LTI nace como una plataforma colaborativa e inteligente centrada en tres pilares: **velocidad**, **calidad de decisión** y **experiencia de todos los actores** (reclutador, manager, candidato).

El producto está orientado a departamentos de Recursos Humanos de empresas medianas y grandes que contratan de forma recurrente y sufren fricciones por herramientas fragmentadas, procesos manuales y falta de visibilidad en tiempo real.

### Valor Añadido

| Dimensión | Propuesta de valor |
|---|---|
| Eficiencia operativa | Automatización del trabajo repetitivo (publicación, screening inicial, comunicaciones, recordatorios) para que el equipo de HR se concentre en trabajo de alto valor |
| Colaboración | Panel compartido en tiempo real para que reclutadores y hiring managers evalúen candidatos, dejen comentarios y tomen decisiones de forma asíncrona o sincrónica, sin depender del correo electrónico |
| Inteligencia artificial aplicada | Asistencia de IA en la redacción de descripciones de puesto, ranking de candidatos, detección de sesgos, sugerencia de preguntas de entrevista y resumen automático de perfiles |
| Experiencia del candidato | Comunicaciones personalizadas y automatizadas, portal de candidato transparente y accesible, reducción de tiempos de respuesta |
| Analítica accionable | Dashboards con métricas de embudo de selección (tiempo hasta contratar, coste por contratación, fuente de candidatos, tasa de conversión por etapa) que permiten mejorar continuamente el proceso |

### Ventajas Competitivas

1. **IA integrada de fábrica** — no como módulo adicional, sino embebida en cada paso del flujo, desde el JD (Job Description, descripción del puesto) hasta la oferta.
2. **Colaboración en tiempo real** — modelo de trabajo similar a Notion o Figma aplicado al reclutamiento: varios actores trabajan sobre el mismo candidato al mismo tiempo.
3. **Time-to-value bajo** — configuración inicial rápida, sin proyectos de implementación de meses, pensada especialmente para empresas sin grandes equipos de IT.
4. **UX moderna y mobile-first** — interfaz diseñada para el contexto actual, donde los managers aprueban candidatos desde el móvil entre reuniones.
5. **Precio accesible para PyMEs y escalable para enterprise** — modelo de precios por uso o por número de vacantes activas que no penaliza a empresas con contratación estacional.

---

### Matriz FODA

#### Fortalezas (internas, actuales)

- Diseño desde cero sin deuda técnica: arquitectura moderna y decisiones tecnológicas actuales
- Enfoque en IA y automatización como diferencial central desde el inicio del producto
- Equipo fundador con visión clara del problema *(supuesto: experiencia en HR Tech o reclutamiento)*
- Modelo SaaS con iteración rápida y despliegue continuo

#### Debilidades (internas, actuales)

- Sin base de clientes ni track record: difícil generar confianza inicial en grandes cuentas
- Sin integraciones nativas con los HRIS más populares al lanzamiento
- Equipo reducido *(supuesto)*: limitación en soporte, ventas y desarrollo simultáneo
- Sin datos históricos propios para entrenar o mejorar los modelos de IA en etapas tempranas

#### Oportunidades (externas)

- Alta insatisfacción con ATS legacy (Taleo, iCIMS, Cornerstone): coste de cambio percibido alto pero dolor real muy alto
- Crecimiento del trabajo remoto que amplía el mercado geográfico de candidatos y obliga a digitalizar procesos
- Regulación de IA en RRHH (EU AI Act) que favorece a soluciones que nacen "compliance by design"
- Tendencia a la reducción de headcount en HR: equipos más pequeños necesitan mayor automatización
- Mercado ATS global estimado en crecimiento sostenido *(supuesto — validar con fuentes como Gartner o IDC)*

#### Amenazas (externas)

- Competidores consolidados con alta financiación: Greenhouse, Lever, Workday Recruiting, SmartRecruiters
- Grandes plataformas generalistas (LinkedIn, Indeed) expandiendo funcionalidades de ATS nativas
- Ciclos de ventas largos en HR Tech, especialmente en enterprise
- Resistencia al cambio en equipos de RRHH con procesos establecidos
- Riesgo regulatorio en el uso de IA para la selección de candidatos (discriminación algorítmica)

---

## 1. Funcionalidades Básicas (Core), por Prioridad Descendente

Las funcionalidades están ordenadas de mayor a menor prioridad según su impacto en el valor entregado al cliente desde el primer día. Esta priorización puede ajustarse según el segmento objetivo (PyME vs. enterprise).

1. **Gestión de vacantes y requisiciones de empleo**
   Creación, edición, aprobación y cierre de vacantes, con flujo de autorización configurable. Es el punto de entrada de todo el proceso; sin ello no existe el sistema.

2. **Pipeline visual de candidatos por etapas (Kanban)**
   Tablero tipo Kanban donde cada candidato avanza por etapas configurables (Recibido → Screening → Entrevista → Oferta → Contratado/Descartado). Es la funcionalidad más usada a diario y define la adopción del producto.

3. **Parsing de CV y extracción automática de datos**
   Parsing de CV: proceso automático de leer un currículum (PDF, Word, LinkedIn) y extraer datos estructurados (nombre, experiencia, educación, habilidades) sin intervención manual. Reduce horas de carga de datos y errores humanos.

4. **Publicación multicanal de ofertas de empleo**
   Difusión automática de vacantes a múltiples job boards (portales de empleo) y redes sociales desde un único panel. Maximiza el alcance del proceso sin multiplicar el trabajo del reclutador.

5. **Formularios de aplicación configurables y preguntas knockout**
   Preguntas knockout: filtros previos al screening humano que descartan automáticamente candidatos que no cumplen requisitos indispensables (ej. "¿Tienes permiso de trabajo en este país?"). Ahorra tiempo en el screening y mejora la calidad del embudo.

6. **Herramientas de colaboración (comentarios, scorecards, menciones)**
   Scorecard: formulario estructurado de evaluación donde cada entrevistador puntúa competencias específicas. Permite que reclutadores y managers trabajen sobre el mismo candidato, evita el email como canal de feedback y acelera la toma de decisiones.

7. **Comunicaciones automatizadas con candidatos**
   Plantillas de correo y mensajes automáticos para confirmaciones, rechazos, recordatorios de entrevista y actualizaciones de estado. Mejora la experiencia del candidato y libera tiempo al equipo de HR.

8. **Programación de entrevistas con integración de calendario**
   Sincronización con Google Calendar y Outlook para coordinar entrevistas sin intercambio manual de correos. Uno de los mayores cuellos de botella del proceso de selección.

9. **Asistencia de IA en screening y ranking de candidatos**
   Modelo que puntúa y ordena candidatos según su ajuste al perfil del puesto, basándose en el JD y el histórico de contrataciones exitosas. Reduce el tiempo de revisión cuando el volumen de aplicaciones es alto.

10. **Portal de carreras con marca empleadora**
    Página pública configurable, alojada en el dominio del cliente, donde los candidatos ven las vacantes y aplican. Refuerza la marca empleadora (employer brand) y centraliza las aplicaciones directas.

11. **Gestión de ofertas económicas y cartas de oferta**
    Generación, envío y seguimiento del estado de las ofertas formales (aceptada, rechazada, en negociación). Cierra el ciclo del proceso dentro del mismo sistema.

12. **Informes y analítica de reclutamiento**
    Dashboards con métricas clave: tiempo hasta contratar (time-to-fill), coste por contratación, efectividad de cada fuente de candidatos, tasa de conversión por etapa. Imprescindible para justificar el valor del sistema ante la dirección.

13. **Gestión del cumplimiento legal y GDPR**
    GDPR (Reglamento General de Protección de Datos): regulación europea que obliga a gestionar el consentimiento y la retención de datos personales. Incluye políticas de retención de datos de candidatos, anonimización y registro de consentimientos. Crítico para operar en Europa; diferido para mercados sin regulación equivalente.

14. **Integración con HRIS / sistemas de onboarding**
    Conexión con plataformas de gestión de empleados (Workday, SAP SuccessFactors, BambooHR) para transferir los datos del candidato contratado sin reingreso manual. Mayor prioridad en enterprise que en PyME.

15. **Aplicación móvil para revisión y aprobación**
    Acceso desde smartphone para que los hiring managers puedan revisar perfiles, dejar feedback y aprobar avances de candidatos. Acelera el proceso en contextos donde los managers no están frente al ordenador.

16. **IA para redacción de descripciones de puesto**
    Asistente que genera o mejora el JD a partir de una breve descripción del rol, detecta lenguaje sesgado y sugiere mejoras de inclusión. Ahorra tiempo y mejora la calidad de las ofertas publicadas.

17. **Gestión de banco de talento (talent pool)**
    Talent pool: base de candidatos previos o proactivos que pueden ser contactados para futuras vacantes. Reduce el coste y tiempo de búsqueda en nuevas contrataciones.

18. **Entrevistas en vídeo asíncronas integradas**
    Módulo que permite al candidato grabar respuestas a preguntas de vídeo en su propio horario. Útil para primer filtro remoto sin coordinación de agenda.

---

## 2. Beneficios para el Cliente

### Reducción del tiempo de contratación (Time-to-Fill / Time-to-Hire)

**Dolor:** Los procesos manuales (correos, hojas de Excel, coordinación de agendas por teléfono) alargan innecesariamente el ciclo de selección. Cada semana de vacante abierta tiene un coste de productividad para el negocio.

**Beneficio LTI:** La automatización de publicaciones, el screening por IA, la programación de entrevistas integrada y los flujos de aprobación reducen las fricciones entre etapas. *Supuesto de referencia de mercado:* ATS modernos reportan reducciones de entre 20% y 40% en el time-to-fill respecto a procesos manuales (validar con benchmarks de SHRM o Bersin).

---

### Reducción del coste por contratación (Cost-per-Hire)

**Dolor:** La dependencia de agencias de selección externas o la publicación manual en múltiples job boards de pago representa un gasto significativo, especialmente en empresas con alta rotación o crecimiento rápido.

**Beneficio LTI:** La publicación multicanal centralizada, el talent pool propio y la mejora de la tasa de conversión del embudo (menos candidatos descartados por mala coordinación) reducen la dependencia de canales de pago y agencias. *Supuesto:* ahorro variable según tamaño de empresa y sector; mayor impacto en empresas que contratan volumen.

---

### Mejora de la calidad de los candidatos contratados

**Dolor:** La toma de decisiones informal, sin evaluaciones estructuradas ni datos históricos, genera contrataciones inconsistentes y alta rotación temprana.

**Beneficio LTI:** Los scorecards estructurados, el ranking de IA basado en perfiles exitosos anteriores y la reducción del sesgo en el JD producen decisiones más objetivas y consistentes. La mejora en la calidad de contratación se traduce directamente en menor rotación a 90 días (early attrition).

---

### Cumplimiento legal y reducción de riesgo regulatorio

**Dolor:** La gestión de datos de candidatos por correo y hojas de cálculo es difícilmente auditable, expone a la empresa a sanciones por incumplimiento del GDPR (hasta 4% de la facturación anual global) o regulaciones de igualdad de oportunidades.

**Beneficio LTI:** Gestión centralizada del consentimiento, políticas de retención automatizadas, anonimización de datos y logs de auditoría. Especialmente crítico para empresas con operaciones en Europa o que cotizan en bolsa.

---

### Mejora de la experiencia del candidato (Candidate Experience)

**Dolor:** Los candidatos perciben procesos lentos, sin feedback y desorganizados como una señal negativa de la cultura de la empresa, lo que daña la marca empleadora y reduce la tasa de aceptación de ofertas.

**Beneficio LTI:** Comunicaciones automáticas y personalizadas, portal de candidato con estado visible del proceso y tiempos de respuesta más cortos. Una mejor experiencia del candidato aumenta la tasa de aceptación de ofertas y genera referencias positivas (employer branding orgánico).

---

### Eficiencia del equipo de HR

- **PyME:** Un equipo de 1-2 personas de HR puede gestionar procesos que antes requerirían más recursos, o dedicar tiempo a iniciativas estratégicas en lugar de administración.
- **Enterprise:** Reducción de tiempo de coordinación entre múltiples reclutadores, geografías y business units; visibilidad centralizada para el CHRO (Chief Human Resources Officer) sobre el estado de todas las posiciones abiertas.

---

## 3. Alternativas a un ATS

- **Hojas de cálculo (Excel / Google Sheets)**
  Registro manual de candidatos con columnas de estado y comentarios. Relevante en empresas con menos de 5-10 contrataciones al año, sin requisitos de colaboración y con un solo reclutador. Suficiente cuando el volumen es muy bajo y no hay necesidad de reporting ni cumplimiento regulatorio estricto.

- **Correo electrónico (Gmail / Outlook) + carpetas**
  Gestión del proceso mediante cadenas de correo y archivos adjuntos. Relevante como complemento de otras herramientas o en microempresas con contratación muy esporádica. Insuficiente en cuanto hay más de un reclutador o más de una vacante activa simultáneamente, por la falta de visibilidad compartida.

- **Job boards con gestión integrada (LinkedIn Jobs, InfoJobs, Indeed)**
  Algunos portales de empleo ofrecen funcionalidades básicas de gestión de candidatos (etiquetado, notas, mensajería). Relevante cuando la empresa publica en un único canal y el volumen es bajo. No sustituye a un ATS en cuanto hay múltiples fuentes de candidatos o el proceso tiene más de 2-3 etapas.

- **Agencias y headhunters de selección**
  Externalización completa o parcial del proceso de reclutamiento a terceros. Relevante para posiciones de alto nivel (C-suite, directivos), perfiles muy especializados con poca oferta de mercado, o empresas sin equipo interno de HR. No escalable por coste ni adecuado para contratación recurrente de volumen.

- **CRM genérico adaptado (HubSpot, Salesforce)**
  CRM (Customer Relationship Management): herramienta de gestión de relaciones que algunas empresas adaptan para gestionar candidatos como si fueran "leads". Relevante en equipos de ventas con contrataciones frecuentes de perfiles similares, o en empresas que ya tienen un CRM y quieren minimizar herramientas. Limitado porque carece de funcionalidades específicas de HR (parsing de CV, integraciones con job boards, scorecards, cumplimiento GDPR).

- **Plataformas de gestión de proyectos (Trello, Asana, Notion)**
  Uso de tableros Kanban o bases de datos para trazar el avance de candidatos. Relevante como solución temporal o en startups muy pequeñas con equipos técnicos acostumbrados a estas herramientas. No escala ni cubre comunicación con candidatos, parsing ni analítica.

- **Procesos en papel / presenciales**
  Relevante únicamente en contextos muy específicos: sectores altamente regulados sin adopción digital, o mercados emergentes con baja penetración tecnológica. No recomendable como solución sostenible.

---

## 4. Customer Journey del ATS LTI

### Fase 0 — Antes del ATS: Detección de la necesidad

1. **[Hiring Manager]** Identifica una necesidad de incorporación (nueva posición o reemplazo) y lo comunica a HR formal o informalmente.
2. **[HR / Reclutador]** Evalúa si el proceso actual (correo, Excel) puede gestionar la carga. Si no, o si hay una acumulación de vacantes, surge la necesidad de una herramienta.
3. **[HR Manager / Dirección]** Evalúa soluciones del mercado, solicita demos y compara opciones. LTI entra en el proceso de evaluación.
4. **[HR Manager / Admin / IT]** Toma la decisión de compra, negocia términos y firma contrato con LTI.

### Fase 1 — Implementación y configuración

5. **[Admin / HR Manager]** Configura la cuenta: estructura organizativa, departamentos, usuarios y roles (reclutador, hiring manager, admin, visor).
6. **[Admin]** Configura las integraciones iniciales: correo corporativo, calendario (Google/Outlook), job boards (LinkedIn, Indeed, portal propio).
7. **[HR Manager / Reclutador]** Define las etapas del pipeline (Kanban) adaptadas al proceso de selección de la empresa.
8. **[Admin / HR]** Configura las plantillas de comunicación con candidatos y los formularios de aplicación base.
9. **[Admin]** Configura políticas de retención de datos y consentimiento GDPR (si aplica).

### Fase 2 — Apertura de vacante

10. **[Hiring Manager]** Solicita la apertura de una nueva vacante a través del ATS, completando el formulario de requisición (título, departamento, perfil requerido, rango salarial, urgencia).
11. **[HR / Reclutador]** Revisa y complementa la requisición. Opcionalmente, usa el asistente de IA para generar o mejorar el JD.
12. **[HR Manager / Dirección]** *(Enterprise)* Aprueba la requisición a través del flujo de aprobación configurado.
13. **[Reclutador]** Configura el formulario de aplicación específico para esta vacante, incluyendo preguntas knockout si aplica.
14. **[Reclutador]** Publica la vacante en los canales seleccionados (job boards, portal de carreras, redes sociales) con un solo clic desde el ATS.

### Fase 3 — Recepción y screening de candidatos

15. **[Candidato]** Encuentra la oferta en un job board o en el portal de carreras de la empresa y aplica completando el formulario.
16. **[Sistema / IA]** Procesa la aplicación: parsing del CV, evaluación de preguntas knockout (descarte automático si no cumple requisitos mínimos), scoring inicial de ajuste al perfil.
17. **[Candidato]** Recibe confirmación automática de recepción de su candidatura.
18. **[Reclutador]** Revisa el pipeline con los candidatos recibidos, ordenados por score de IA. Filtra, etiqueta y descarta candidatos en masa o individualmente.
19. **[Reclutador]** Envía comunicaciones de descarte a candidatos no seleccionados (automáticas o personalizadas).

### Fase 4 — Evaluación y entrevistas

20. **[Reclutador]** Avanza a los candidatos seleccionados a la etapa de entrevista telefónica o previa. Programa la entrevista a través del módulo de calendario del ATS.
21. **[Candidato]** Recibe invitación de entrevista con enlace de confirmación y recordatorio automático.
22. **[Reclutador]** Realiza la entrevista inicial y registra su evaluación en el scorecard del candidato dentro del ATS.
23. **[Reclutador]** Comparte el perfil del candidato con el hiring manager a través del ATS (no por correo), incluyendo el CV, la evaluación y notas.
24. **[Hiring Manager]** Revisa el perfil desde su panel (o aplicación móvil), deja comentarios o puntuaciones y aprueba o rechaza el avance.
25. **[Reclutador]** Programa entrevista con el hiring manager y el candidato. El sistema sincroniza los calendarios de todos los participantes.
26. **[Candidato]** Asiste a la entrevista y recibe comunicación de estado tras la misma.
27. **[Hiring Manager]** Completa el scorecard tras la entrevista.
28. **[Reclutador + Hiring Manager]** *(si aplica)* Realizan una reunión de debrief o deciden de forma asíncrona sobre el candidato a través del ATS.

### Fase 5 — Oferta y cierre

29. **[Reclutador / HR Manager]** Genera la carta de oferta desde el ATS, con los datos del candidato y las condiciones económicas acordadas.
30. **[HR Manager / Dirección]** *(Enterprise)* Aprueba la oferta en el sistema.
31. **[Candidato]** Recibe la oferta formal por correo desde el ATS, puede aceptarla o rechazarla a través del portal del candidato.
32. **[Sistema]** Registra la decisión del candidato. Si acepta: actualiza el estado a "Contratado". Si rechaza: notifica al reclutador para retomar el proceso.
33. **[Candidato]** Recibe comunicaciones de bienvenida e instrucciones para el proceso de onboarding.

### Fase 6 — Handoff a onboarding e HRIS

34. **[Admin / HR]** Transfiere los datos del candidato contratado al HRIS o sistema de onboarding (manual o via integración automática).
35. **[Reclutador]** Cierra la vacante en el ATS y agrega al candidato descartado con mayor potencial al talent pool para futuras oportunidades.

### Fase 7 — Análisis y mejora continua

36. **[HR Manager / CHRO]** Revisa los dashboards de analítica del ATS: time-to-fill, fuentes de mejor conversión, etapas con mayor abandono, coste por contratación.
37. **[Reclutador]** Ajusta el proceso (etapas del pipeline, plantillas, criterios de scoring) basándose en los datos.
38. **[HR Manager]** Comparte métricas con dirección para justificar el ROI del ATS y planificar la capacidad de contratación futura.

### Fase 8 — Fidelización y renovación

39. **[HR Manager]** Evalúa el valor obtenido del ATS al acercarse la renovación del contrato.
40. **[Customer Success de LTI]** *(supuesto: si existe este rol)* Realiza una revisión de uso, identifica funcionalidades no utilizadas y propone mejoras o nuevos módulos.
41. **[HR Manager / Dirección]** Decide renovar, ampliar el número de licencias/módulos o dar de baja el servicio.

---

## 5. Preguntas Adicionales para Profundizar el Discovery

### Negocio

- ¿Cuál es el tamaño objetivo del cliente de LTI: microempresa (<50 empleados), PyME (50-500) o enterprise (>500)? ¿O se apunta a varios segmentos con precios diferenciados?
- ¿Cuál es el modelo de ingresos previsto: por usuario, por vacante activa, por módulo, freemium con upgrades?
- ¿Existe un plan de expansión geográfica que determine qué regulaciones laborales y de protección de datos deben soportarse desde el inicio (GDPR Europa, EEOC EE.UU., LGPD Brasil)?
- ¿Qué sectores industriales son prioritarios para la captación inicial? (Retail, Tech, Salud, Manufactura tienen perfiles de contratación muy diferentes.)
- ¿Se contempla un canal de ventas directo, via partners de consultoría de RRHH, o marketplace de integraciones?
- ¿Cuál es el plazo para lanzar un MVP y cuál es el criterio de éxito para ese lanzamiento?

### Usuarios

- ¿Cuántos tipos de usuario distintos se esperan en el sistema? (Reclutador, Hiring Manager, HRBP, Admin, Candidato, Ejecutivo/viewer.) ¿Qué permisos tiene cada uno?
- ¿Cuál es el nivel de alfabetización digital del usuario tipo de HR en el segmento objetivo? ¿Se espera un onboarding autoservicio o asistido?
- ¿Con qué frecuencia usan el ATS los hiring managers hoy? ¿Es un usuario recurrente o esporádico? Esto condiciona el diseño de la UX para usuarios ocasionales.
- ¿Cuáles son los principales "puntos de dolor" que han expresado los equipos de HR en entrevistas previas? (Si no se han realizado entrevistas, ¿se planea hacerlas antes del diseño?)
- ¿Qué dispositivos utiliza principalmente el equipo de HR y los managers? (Desktop corporativo, laptop personal, smartphone.)

### Técnico

- ¿Se prevé una arquitectura multi-tenant (varios clientes en la misma infraestructura compartida) o single-tenant (infraestructura dedicada por cliente)? Esto afecta a costes y modelo de precios.
- ¿Cuáles son los requisitos de disponibilidad del servicio (SLA)? ¿Se espera disponibilidad 99.9% o superior?
- ¿Existen restricciones sobre dónde se almacenan los datos (data residency)? Por ejemplo, datos de candidatos europeos deben residir en servidores de la UE.
- ¿Se contempla soporte para SSO (Single Sign-On — inicio de sesión único con el proveedor de identidad corporativo, como Okta o Azure AD)? ¿Es requisito para acceder a clientes enterprise?
- ¿Qué política de retención y backup de datos se requiere? ¿Los clientes necesitan exportar sus datos en cualquier momento?
- ¿Cuál es el stack tecnológico previsto o las restricciones tecnológicas del equipo fundador?

### Integraciones

- ¿Qué job boards son prioritarios para la integración de publicación multicanal en los mercados objetivo? (LinkedIn, Indeed, Glassdoor, InfoJobs, Computrabajo, etc.)
- ¿Con qué HRIS o sistemas de nómina deben integrarse los primeros clientes objetivo? (BambooHR, Workday, SAP, Personio, A3, Meta4.)
- ¿Se requiere integración con herramientas de videoconferencia para entrevistas? (Google Meet, Zoom, Microsoft Teams.)
- ¿Los clientes objetivo usan plataformas de assessment o pruebas técnicas externas que deban conectarse? (HackerRank, Codility, Mercer Mettl, TestGorilla.)
- ¿Se contempla una API pública o marketplace de integraciones para que terceros conecten sus herramientas al ATS de LTI?
- ¿Cómo se gestionarán las candidaturas recibidas por correo electrónico directo (no a través del portal)? ¿Hay un plan de forwarding o inbox de parsing?

### Métricas de Éxito

- ¿Cuáles son los KPIs (Key Performance Indicators — indicadores clave de rendimiento) que LTI utilizará para medir el éxito del producto con sus clientes? (Tiempo medio de contratación, tasa de adopción, NPS del reclutador, tasa de renovación.)
- ¿Con qué benchmark del mercado se medirá el impacto del ATS? ¿Se realizarán estudios de caso con los primeros clientes?
- ¿Cuál es el NPS (Net Promoter Score — métrica de lealtad) objetivo para el producto en el primer año?
- ¿Cómo se medirá la calidad de las contrataciones asistidas por IA frente a las realizadas sin asistencia?
- ¿Qué nivel de reducción del time-to-fill sería considerado un éxito por los clientes tipo?
- ¿Cómo medirá LTI el churn (tasa de cancelación) y qué señales tempranas de riesgo de abandono se monitorizarán?

---

## Supuestos del Discovery

| # | Supuesto | Impacto si es incorrecto |
|---|---|---|
| 1 | LTI apunta inicialmente a empresas medianas (50-500 empleados) con equipos de HR propios | Cambia la prioridad de features (enterprise requiere SSO, aprobaciones multinivel, HRIS avanzados) |
| 2 | El mercado geográfico inicial es España/Latinoamérica o Europa, lo que implica relevancia del GDPR | Si es solo LATAM fuera de Europa, la prioridad de GDPR baja |
| 3 | El equipo fundador tiene experiencia en HR Tech o reclutamiento | Sin ese conocimiento de dominio, el tiempo de discovery y definición de producto aumenta |
| 4 | No existe todavía ningún cliente ni entrevista exploratoria realizada | Si hay entrevistas previas, los datos reales reemplazarían los supuestos de mercado usados aquí |
| 5 | Las cifras de reducción de time-to-fill (20-40%) son benchmarks de mercado, no datos propios de LTI | Validar con estudios de SHRM, Bersin, Gartner antes de usar en materiales comerciales |
| 6 | El modelo de negocio es SaaS con suscripción recurrente | Un modelo por uso o freemium cambiaría las prioridades de monetización y el roadmap |
| 7 | LTI contará con un equipo de Customer Success para la fase de onboarding de clientes | Sin este rol, las funcionalidades de self-service y documentación toman mayor prioridad |
| 8 | El stack de IA será basado en LLMs (Large Language Models) de terceros vía API, no modelos propios | Si se desarrollan modelos propios, el tiempo y coste de lanzamiento se incrementan significativamente |

---

# Parte II — Modelo de Negocio y Arquitectura

---

## 6. Lean Canvas

El **Lean Canvas** (lienzo de negocio ágil) es una herramienta de modelado de una sola página creada por Ash Maurya como adaptación del Business Model Canvas de Osterwalder. Organiza las hipótesis clave del negocio en 9 bloques para ser validadas rápidamente antes de construir el producto. A diferencia del Business Model Canvas, reemplaza socios, actividades y recursos clave por **problema, solución y ventaja injusta**, priorizando la validación del problema sobre la operativa empresarial.

| Bloque | Contenido LTI |
|---|---|
| **Problema** | 1. Visibilidad nula entre HR y hiring managers sobre el estado del proceso. 2. Screening manual consume ~60-70% del tiempo del reclutador *(supuesto)*. 3. Coordinación de entrevistas y feedback por email genera cuellos de botella. |
| **Segmentos** | Primario: PyMEs 50-500 empleados con equipo HR propio (1-5 reclutadores). Secundario: Enterprise >500 empleados con múltiples business units. |
| **Propuesta de Valor Única** | «El ATS que piensa y colabora: IA nativa + colaboración en tiempo real = decisiones de contratación más rápidas y objetivas.» |
| **Solución** | 1. Pipeline Kanban colaborativo con visibilidad compartida en tiempo real. 2. IA de scoring y ranking automático de candidatos. 3. Automatización de publicaciones, comunicaciones y tareas repetitivas. |
| **Canales** | Venta directa SaaS (inbound), content marketing para HR, partnerships con consultoras de RRHH, marketplace de integraciones HRIS. |
| **Ingresos** | Suscripción mensual/anual por tier (Starter / Pro / Enterprise). Módulos IA premium opcionales. Alternativa: por vacantes activas *(supuesto a validar)*. |
| **Costos** | Infraestructura cloud, equipo de desarrollo, APIs de modelos de IA (LLM), Sales & Marketing, Customer Success. |
| **Métricas Clave** | Time-to-fill, cost-per-hire, NPS reclutador, tasa de conversión por etapa de pipeline, churn mensual. |
| **Ventaja Injusta** | Arquitectura IA-first sin deuda técnica. Datos propios de contrataciones acumulados para retroalimentar los modelos con el tiempo. |

```mermaid
mindmap
  root((LTI ATS
LEAN CANVAS))
    Problema
      Visibilidad nula entre HR y managers
      Screening manual lento y sesgado
      Coordinacion de entrevistas por email
    Solucion
      Pipeline Kanban colaborativo RT
      IA scoring y ranking automatico
      Automatizacion de comunicaciones
    Propuesta de Valor Unica
      El ATS que piensa y colabora
      IA nativa desde dia uno
      Contratar mas rapido con objetividad
    Ventaja Injusta
      Arquitectura IA-first sin deuda tecnica
      Datos propios para mejora continua del modelo
    Segmentos
      PyME 50 a 500 empleados primario
      Enterprise mas de 500 secundario
    Metricas Clave
      Time-to-fill
      Cost-per-hire
      NPS reclutador
      Churn rate
    Canales
      Venta directa SaaS
      Partners consultoras HR
      Marketplace HRIS
    Ingresos
      Suscripcion tier mensual y anual
      Modulos IA premium
    Costos
      Infraestructura cloud
      APIs de IA LLM
      Desarrollo y producto
      Sales y Customer Success
```

---

## 7. Casos de Uso Principales

Los actores del sistema son: **Reclutador** (equipo HR), **Hiring Manager** (responsable del área), **Candidato** y **Sistema** (automatización e IA).

---

### UC-01: Gestionar Apertura y Publicación de Vacante

**Actor principal:** Reclutador | **Actores secundarios:** Hiring Manager, Sistema
**Objetivo:** Definir, aprobar y publicar una vacante para comenzar a recibir candidatos.

**Flujo principal:**
1. El Reclutador crea una nueva requisición con título, departamento, perfil requerido y rango salarial.
2. El asistente de IA sugiere mejoras al JD (Job Description — descripción del puesto) y detecta lenguaje potencialmente sesgado.
3. El Hiring Manager recibe notificación y aprueba (o devuelve con comentarios) la requisición.
4. El Reclutador configura el formulario de aplicación y las knockout questions (preguntas de filtro automático).
5. El Reclutador publica la vacante en los job boards seleccionados con un solo clic.
6. El Sistema confirma las publicaciones externas y activa la recepción de aplicaciones.

```mermaid
graph LR
    REC(["Reclutador"])
    HM(["Hiring Manager"])
    SIS(["Sistema / IA"])

    subgraph UC01["UC-01: Gestionar Apertura y Publicacion de Vacante"]
        U1("Crear requisicion\nde empleo")
        U2("Redactar y mejorar\nJD con asistente IA")
        U3("Aprobar\nrequisicion")
        U4("Configurar formulario\ny knockout questions")
        U5("Publicar en\njob boards")
        U6("Confirmar publicaciones\ny activar recepcion")
    end

    REC --> U1
    REC --> U2
    HM --> U3
    REC --> U4
    REC --> U5
    SIS --> U6

    U2 -.->|include| U1
    U3 -.->|extend| U1
    U5 -.->|include| U4
    U6 -.->|include| U5
```

---

### UC-02: Evaluar Candidatos en Colaboración

**Actor principal:** Reclutador | **Actor secundario:** Hiring Manager
**Objetivo:** Revisar perfiles, recopilar evaluaciones estructuradas y tomar decisiones de avance o descarte de forma colaborativa.

**Flujo principal:**
1. El Reclutador abre el perfil de un candidato en el pipeline y revisa CV, datos extraídos y score de IA.
2. El Reclutador comparte el perfil con el Hiring Manager, quien recibe notificación.
3. El Hiring Manager revisa el perfil desde su panel (o app móvil) y deja comentario o puntuación.
4. El Reclutador programa una entrevista sincronizando los calendarios de todos los participantes.
5. Tras la entrevista, el Hiring Manager completa un scorecard (formulario de evaluación por competencias).
6. El Reclutador consolida los scorecards y comentarios para decidir el avance o descarte.

```mermaid
graph LR
    REC2(["Reclutador"])
    HM2(["Hiring Manager"])

    subgraph UC02["UC-02: Evaluar Candidatos en Colaboracion"]
        V1("Revisar perfil\ny score IA")
        V2("Compartir perfil\ncon Hiring Manager")
        V3("Dejar comentario\no puntuacion")
        V4("Programar\nentrevista")
        V5("Completar\nscorecard")
        V6("Decidir avance\no descarte")
    end

    REC2 --> V1
    REC2 --> V2
    HM2 --> V3
    REC2 --> V4
    HM2 --> V5
    REC2 --> V6

    V1 -.->|include| V2
    V4 -.->|extend| V2
    V5 -.->|include| V4
    V6 -.->|include| V5
```

---

### UC-03: Screening Automático con IA

**Actor principal:** Sistema (IA) | **Actores secundarios:** Candidato, Reclutador
**Objetivo:** Procesar automáticamente cada nueva aplicación, filtrar candidatos que no cumplen requisitos mínimos y priorizar los más adecuados para revisión humana.

**Flujo principal:**
1. El Candidato completa el formulario de aplicación y adjunta su CV.
2. El Sistema evalúa las knockout questions; si el candidato no supera un filtro obligatorio, es descartado y notificado automáticamente.
3. El Sistema realiza el parsing del CV (extracción estructurada de experiencia, educación y habilidades).
4. El Sistema calcula un fit score (puntuación de ajuste) comparando el perfil extraído con los requisitos del JD.
5. El Sistema rankea a todos los candidatos activos de esa vacante en el pipeline.
6. El Reclutador recibe una vista priorizada ordenada por score de IA con resumen de cada perfil.

```mermaid
graph LR
    CAN3(["Candidato"])
    SIS3(["Sistema / IA"])
    REC3(["Reclutador"])

    subgraph UC03["UC-03: Screening Automatico con IA"]
        S1("Aplicar a vacante\ny adjuntar CV")
        S2("Evaluar knockout\nquestions")
        S3("Parsear CV y\nextraer perfil")
        S4("Calcular fit score\nvs requisitos JD")
        S5("Rankear candidatos\nen pipeline")
        S6("Revisar pipeline\npriorizado por IA")
        S7("Notificar descarte\nautomatico")
    end

    CAN3 --> S1
    SIS3 --> S2
    SIS3 --> S3
    SIS3 --> S4
    SIS3 --> S5
    REC3 --> S6
    SIS3 --> S7

    S1 -.->|include| S2
    S2 -.->|extend| S7
    S3 -.->|include| S2
    S4 -.->|include| S3
    S5 -.->|include| S4
```

---

## 8. Modelo de Datos

El **ERD** (Entity-Relationship Diagram — Diagrama Entidad-Relación) describe las entidades del sistema, sus atributos tipados y las relaciones entre ellas.

### Entidades, Atributos y Tipos

| Entidad | Atributo | Tipo | Notas |
|---|---|---|---|
| **TENANT** | id | UUID PK | |
| | name | STRING | Nombre de la empresa cliente |
| | plan | ENUM | STARTER, PRO, ENTERPRISE |
| | createdAt | DATETIME | |
| **USER** | id | UUID PK | |
| | tenantId | UUID FK | |
| | email | STRING | Único por tenant |
| | fullName | STRING | |
| | role | ENUM | ADMIN, RECRUITER, HIRING_MGR, VIEWER |
| **JOB_REQUISITION** | id | UUID PK | |
| | tenantId | UUID FK | |
| | requestedById | UUID FK → USER | |
| | title | STRING | |
| | department | STRING | |
| | status | ENUM | DRAFT, PENDING_APPROVAL, APPROVED, OPEN, CLOSED |
| | salaryMin / salaryMax | DECIMAL | Supuesto: campos opcionales |
| **JOB_POSTING** | id | UUID PK | Versión publicable de la requisición |
| | requisitionId | UUID FK | |
| | description | TEXT | JD completo, puede ser generado por IA |
| | status | ENUM | DRAFT, ACTIVE, PAUSED, CLOSED |
| | publishedAt | DATETIME | |
| **JOB_BOARD_PUBLICATION** | id | UUID PK | |
| | jobPostingId | UUID FK | |
| | boardName | STRING | LinkedIn, Indeed, InfoJobs, etc. |
| | externalUrl | STRING | |
| | publishedAt | DATETIME | |
| **KNOCKOUT_QUESTION** | id | UUID PK | |
| | jobPostingId | UUID FK | |
| | question | TEXT | |
| | expectedAnswer | STRING | |
| | isDisqualifying | BOOLEAN | Si fallar descarta automáticamente |
| | orderIndex | INTEGER | |
| **CANDIDATE** | id | UUID PK | No vinculado a un tenant concreto |
| | email | STRING | Identificador único global |
| | fullName | STRING | |
| | phone | STRING | |
| | linkedinUrl | STRING | |
| **APPLICATION** | id | UUID PK | Candidatura de un Candidate a un JobPosting |
| | jobPostingId | UUID FK | |
| | candidateId | UUID FK | |
| | status | ENUM | RECEIVED, SCREENED, INTERVIEWING, OFFERED, HIRED, REJECTED |
| | cvFileUrl | STRING | Ruta al CV en File Storage |
| | appliedAt | DATETIME | |
| **KNOCKOUT_ANSWER** | id | UUID PK | |
| | applicationId | UUID FK | |
| | questionId | UUID FK | |
| | answer | TEXT | |
| | passed | BOOLEAN | |
| **AI_SCREENING_RESULT** | id | UUID PK | |
| | applicationId | UUID FK | |
| | overallScore | FLOAT | 0-100 |
| | experienceScore | FLOAT | 0-100 |
| | skillsScore | FLOAT | 0-100 |
| | summary | TEXT | Resumen generado por IA |
| | modelVersion | STRING | Para auditoría y trazabilidad |
| | createdAt | DATETIME | |
| **PIPELINE_STAGE** | id | UUID PK | |
| | tenantId | UUID FK | |
| | name | STRING | Ej: "Screening", "Entrevista técnica" |
| | orderIndex | INTEGER | Posición en el tablero Kanban |
| | type | ENUM | BUILT_IN, CUSTOM |
| **PIPELINE_CARD** | id | UUID PK | Registro de cada movimiento de una Application |
| | applicationId | UUID FK | |
| | stageId | UUID FK | |
| | movedById | UUID FK → USER | |
| | movedAt | DATETIME | |
| **INTERVIEW** | id | UUID PK | |
| | applicationId | UUID FK | |
| | interviewerId | UUID FK → USER | |
| | type | ENUM | PHONE, VIDEO, ONSITE, ASYNC_VIDEO |
| | status | ENUM | SCHEDULED, COMPLETED, CANCELLED |
| | scheduledAt | DATETIME | |
| **SCORECARD** | id | UUID PK | Evaluación estructurada post-entrevista |
| | interviewId | UUID FK | |
| | evaluatorId | UUID FK → USER | |
| | recommendation | ENUM | STRONG_YES, YES, NO, STRONG_NO |
| | notes | TEXT | |
| | submittedAt | DATETIME | |
| **SCORECARD_ITEM** | id | UUID PK | Ítem de competencia individual |
| | scorecardId | UUID FK | |
| | competency | STRING | Ej: "Comunicación", "Liderazgo" |
| | score | INTEGER | 1-5 |
| | comment | TEXT | |
| **COMMENT** | id | UUID PK | Comentario colaborativo sobre una Application |
| | applicationId | UUID FK | |
| | authorId | UUID FK → USER | |
| | body | TEXT | |
| | createdAt | DATETIME | |
| **OFFER** | id | UUID PK | |
| | applicationId | UUID FK | |
| | salary | DECIMAL | |
| | startDate | DATE | |
| | status | ENUM | DRAFT, SENT, ACCEPTED, REJECTED, EXPIRED |
| | sentAt | DATETIME | |

### Diagrama Entidad-Relación (ERD)

```mermaid
erDiagram
    TENANT {
        uuid id PK
        string name
        enum plan
        datetime createdAt
    }
    USER {
        uuid id PK
        uuid tenantId FK
        string email
        string fullName
        enum role
    }
    JOB_REQUISITION {
        uuid id PK
        uuid tenantId FK
        uuid requestedById FK
        string title
        string department
        enum status
        decimal salaryMin
        decimal salaryMax
    }
    JOB_POSTING {
        uuid id PK
        uuid requisitionId FK
        text description
        enum status
        datetime publishedAt
    }
    JOB_BOARD_PUBLICATION {
        uuid id PK
        uuid jobPostingId FK
        string boardName
        string externalUrl
        datetime publishedAt
    }
    KNOCKOUT_QUESTION {
        uuid id PK
        uuid jobPostingId FK
        text question
        string expectedAnswer
        boolean isDisqualifying
        int orderIndex
    }
    CANDIDATE {
        uuid id PK
        string email
        string fullName
        string phone
        string linkedinUrl
    }
    APPLICATION {
        uuid id PK
        uuid jobPostingId FK
        uuid candidateId FK
        enum status
        string cvFileUrl
        datetime appliedAt
    }
    KNOCKOUT_ANSWER {
        uuid id PK
        uuid applicationId FK
        uuid questionId FK
        text answer
        boolean passed
    }
    AI_SCREENING_RESULT {
        uuid id PK
        uuid applicationId FK
        float overallScore
        float experienceScore
        float skillsScore
        text summary
        string modelVersion
        datetime createdAt
    }
    PIPELINE_STAGE {
        uuid id PK
        uuid tenantId FK
        string name
        int orderIndex
        enum type
    }
    PIPELINE_CARD {
        uuid id PK
        uuid applicationId FK
        uuid stageId FK
        uuid movedById FK
        datetime movedAt
    }
    INTERVIEW {
        uuid id PK
        uuid applicationId FK
        uuid interviewerId FK
        enum type
        enum status
        datetime scheduledAt
    }
    SCORECARD {
        uuid id PK
        uuid interviewId FK
        uuid evaluatorId FK
        enum recommendation
        text notes
        datetime submittedAt
    }
    SCORECARD_ITEM {
        uuid id PK
        uuid scorecardId FK
        string competency
        int score
        string comment
    }
    COMMENT {
        uuid id PK
        uuid applicationId FK
        uuid authorId FK
        text body
        datetime createdAt
    }
    OFFER {
        uuid id PK
        uuid applicationId FK
        decimal salary
        date startDate
        enum status
        datetime sentAt
    }

    TENANT ||--o{ USER : "tiene"
    TENANT ||--o{ JOB_REQUISITION : "abre"
    TENANT ||--o{ PIPELINE_STAGE : "configura"
    USER ||--o{ JOB_REQUISITION : "solicita"
    JOB_REQUISITION ||--o| JOB_POSTING : "genera"
    JOB_POSTING ||--o{ JOB_BOARD_PUBLICATION : "publica en"
    JOB_POSTING ||--o{ KNOCKOUT_QUESTION : "incluye"
    JOB_POSTING ||--o{ APPLICATION : "recibe"
    CANDIDATE ||--o{ APPLICATION : "realiza"
    APPLICATION ||--o{ KNOCKOUT_ANSWER : "tiene"
    KNOCKOUT_QUESTION ||--o{ KNOCKOUT_ANSWER : "responde en"
    APPLICATION ||--o| AI_SCREENING_RESULT : "genera"
    APPLICATION ||--o{ PIPELINE_CARD : "avanza por"
    PIPELINE_STAGE ||--o{ PIPELINE_CARD : "contiene"
    USER ||--o{ PIPELINE_CARD : "mueve"
    APPLICATION ||--o{ INTERVIEW : "agenda"
    USER ||--o{ INTERVIEW : "conduce"
    INTERVIEW ||--o| SCORECARD : "genera"
    USER ||--o{ SCORECARD : "completa"
    SCORECARD ||--o{ SCORECARD_ITEM : "incluye"
    APPLICATION ||--o{ COMMENT : "recibe"
    USER ||--o{ COMMENT : "escribe"
    APPLICATION ||--o| OFFER : "culmina en"
```

---

## 9. Diseño de Sistema (Alto Nivel)

El sistema sigue una **arquitectura orientada a servicios** (SOA — Service-Oriented Architecture) con separación clara entre la capa de presentación, los servicios de negocio y la capa de datos. Los flujos pesados (parsing de CV, scoring de IA, publicación en job boards) son **asíncronos** y se coordinan a través de una cola de mensajes (Message Queue), mientras que las operaciones ligeras (generación de JD, detección de sesgo) son síncronas.

La **colaboración en tiempo real** se gestiona mediante un servidor WebSocket independiente del API principal, evitando que el tráfico de larga duración afecte al rendimiento de las peticiones HTTP convencionales.

El diseño es **multi-tenant**: todos los datos llevan `tenantId` como campo de partición, garantizando el aislamiento de datos entre clientes en la misma infraestructura compartida *(supuesto: arquitectura multi-tenant lógica, no física por cliente)*.

**Decisiones de diseño destacadas:**
- **Search Index separado** (ej. Elasticsearch/OpenSearch): Las búsquedas de candidatos por texto libre no se realizan contra la base de datos principal para no degradar el rendimiento transaccional.
- **File Storage externo** (ej. S3-compatible): Los CVs y documentos adjuntos no se almacenan en la base de datos relacional.
- **Job Processor** desacoplado: La publicación en portales externos y el scoring en batch son tareas que pueden fallar y reintentar sin afectar la experiencia del usuario.

```mermaid
graph TD
    subgraph CLIENTS["Capa de Cliente"]
        WEB["SPA Web\nReclutador / HM / Admin"]
        MOB["App Movil\nHiring Manager"]
        CPO["Portal Candidato\nAplicar y ver estado"]
    end

    subgraph EDGE["Capa de Entrada"]
        GW["API Gateway\nAuth · Rate Limiting · Routing"]
        WS["WebSocket Server\nColaboracion en tiempo real"]
    end

    subgraph SERVICES["Servicios de Negocio"]
        API["Core API\nVacantes · Aplicaciones\nPipeline · Candidatos · Ofertas"]
        AI["AI Service\nCV Parsing · Scoring\nJD Generation · Bias Detection"]
        NOTIF["Notification Service\nEmail · Push · In-app"]
        INTEG["Integration Hub\nJob Boards · Calendarios · HRIS"]
        JOBS["Job Processor\nTareas asincronas en batch"]
    end

    subgraph DATA["Capa de Datos"]
        DB[("Primary DB\nPostgreSQL")]
        IDX[("Search Index\nFull-text candidatos")]
        CACHE[("Cache\nSesiones · Hot data")]
        FS["File Storage\nCVs · Documentos"]
        MQ["Message Queue\nEvent Bus"]
    end

    subgraph EXT["Sistemas Externos"]
        BOARDS["Job Boards\nLinkedIn · Indeed · InfoJobs"]
        CAL["Calendarios\nGoogle · Outlook"]
        HRIS["HRIS\nBambooHR · Workday · Personio"]
        LLM["LLM API Provider\nsupuesto: OpenAI / Anthropic"]
    end

    WEB & MOB & CPO -->|HTTPS| GW
    WEB <-->|WSS| WS
    GW -->|REST / GraphQL| API
    GW --> WS

    API --> DB
    API --> CACHE
    API --> IDX
    API -->|publica eventos| MQ
    API --> FS

    MQ -->|consume| JOBS
    MQ -->|consume| AI
    MQ -->|consume| NOTIF

    AI -->|HTTPS| LLM
    AI --> FS
    AI --> DB

    JOBS --> INTEG
    NOTIF -->|email / push| CLIENTS

    INTEG --> BOARDS
    INTEG --> CAL
    INTEG --> HRIS
```

---

## 10. Diagrama C4 — AI Service (Nivel: Component)

### Componente elegido y justificación

**C4** es un modelo de diagramación de arquitectura de software creado por Simon Brown. Define cuatro niveles de abstracción: **Context** (sistema en su entorno), **Container** (unidades desplegables), **Component** (módulos internos de un container) y **Code** (clases e interfaces). Cada nivel amplía el anterior.

Se elige el **AI Service** para el nivel Component porque es el principal diferenciador técnico de LTI y el más complejo internamente: orquesta múltiples modelos de IA para tareas distintas (extracción, scoring, generación, análisis), gestiona versionado de prompts y mantiene un trail de auditoría de todos sus outputs. Entender su estructura interna es crítico para estimar esfuerzo, definir contratos entre componentes y diseñar la estrategia de testing.

Las entidades `AI_SCREENING_RESULT`, `APPLICATION` y `JOB_POSTING` del modelo de datos (sección 8) están reflejadas en los componentes de este diagrama.

### Decisiones de diseño y trade-offs

| Decisión | Razonamiento | Trade-off |
|---|---|---|
| CV Parsing y Scoring son **asíncronos** (via cola) | El tiempo de respuesta de un LLM externo (2-10 s) no puede bloquear la petición HTTP del candidato al aplicar | Latencia perceptible hasta que el score aparece en el pipeline; requiere UI optimista |
| JD Generation y Bias Detection son **síncronos** | El reclutador espera activamente el resultado mientras redacta; latencia aceptable y controlable | Si el LLM falla, la petición HTTP falla; requiere timeout y fallback claro |
| **Model Registry** centralizado | Permite cambiar versiones de prompts y modelos sin redeploy de código; facilita A/B testing de prompts | Introduce un componente adicional a mantener y una dependencia en el critical path |
| **Results Persistor** separado de la lógica de scoring | Desacopla el almacenamiento del cálculo; permite replay de eventos si el DB falla momentáneamente | Consistencia eventual entre el score calculado y el score visible en la UI |
| Un único AI Service vs. micro-servicios por función | Menor complejidad operativa en etapa inicial *(supuesto: equipo pequeño)* | A escala alta, CV Parsing y Scoring pueden necesitar escalar independientemente |

### Diagrama C4 — Nivel Component: AI Service

```mermaid
C4Component
    title Diagrama C4 Nivel Component: AI Service | LTI ATS

    Container(coreApi, "Core API", "REST/GraphQL", "Orquesta logica de negocio; dispara eventos y llama sincrono al AI Service segun el caso")
    Container(msgQueue, "Message Queue", "Event Bus", "Enruta eventos asincronos: cv_uploaded, application_received")
    ContainerDb(db, "Primary DB", "PostgreSQL", "Almacena AI_SCREENING_RESULT, perfiles extraidos y audit trail")
    Container(fileStorage, "File Storage", "Object Storage", "Almacena CVs y documentos de candidatos referenciados por APPLICATION.cvFileUrl")
    System_Ext(llmProvider, "LLM API Provider", "Proveedor externo de modelos de lenguaje — supuesto: OpenAI o Anthropic")

    Container_Boundary(aiService, "AI Service") {
        Component(cvParser, "CV Parser", "Modulo NLP", "Lee el CV desde File Storage, invoca prompt de extraccion en LLM y devuelve perfil estructurado: experiencia, educacion, habilidades")
        Component(candidateScorer, "Candidate Scorer", "Modulo de Scoring", "Recibe perfil estructurado mas JD; calcula overallScore, experienceScore y skillsScore 0-100 por CANDIDATE vs JOB_POSTING")
        Component(jdGenerator, "JD Generator", "Modulo de Generacion", "Genera o mejora un JD a partir de un resumen breve del rol e historico de vacantes similares del mismo TENANT")
        Component(biasDetector, "Bias Detector", "Modulo de Analisis", "Analiza el texto del JD en busca de lenguaje sesgado por genero, edad u origen y sugiere alternativas neutras")
        Component(modelRegistry, "Model Registry", "Modulo de Configuracion", "Gestiona versiones de prompts, parametros de temperatura y criterios de evaluacion; permite rollback sin redeploy")
        Component(resultsPersistor, "Results Persistor", "Modulo de Persistencia", "Persiste outputs de IA en AI_SCREENING_RESULT con modelVersion y timestamp para auditoria y feedback loop futuro")
    }

    Rel(msgQueue, cvParser, "Evento: cv_uploaded", "async")
    Rel(msgQueue, candidateScorer, "Evento: cv_parsed", "async")
    Rel(coreApi, jdGenerator, "POST /ai/jd-generate", "sync / REST")
    Rel(coreApi, biasDetector, "POST /ai/bias-check", "sync / REST")

    Rel(cvParser, fileStorage, "GET cv_file por cvFileUrl", "sync / HTTP")
    Rel(cvParser, modelRegistry, "GET prompt: cv_extraction_v{n}", "sync")
    Rel(cvParser, llmProvider, "Llama extraction prompt", "sync / HTTPS")
    Rel(cvParser, resultsPersistor, "Envia perfil extraido", "async")

    Rel(candidateScorer, modelRegistry, "GET prompt: scoring_v{n} + criterios", "sync")
    Rel(candidateScorer, llmProvider, "Llama scoring prompt", "sync / HTTPS")
    Rel(candidateScorer, resultsPersistor, "Envia AI_SCREENING_RESULT", "async")

    Rel(jdGenerator, modelRegistry, "GET prompt: jd_generation_v{n}", "sync")
    Rel(jdGenerator, llmProvider, "Llama generation prompt", "sync / HTTPS")

    Rel(biasDetector, modelRegistry, "GET prompt: bias_patterns_v{n}", "sync")
    Rel(biasDetector, llmProvider, "Llama bias analysis prompt", "sync / HTTPS")

    Rel(resultsPersistor, db, "INSERT AI_SCREENING_RESULT", "sync")

    UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
```

---

## Supuestos de Arquitectura

| # | Supuesto | Impacto si es incorrecto |
|---|---|---|
| 1 | Segmento inicial: PyMEs 50-500 empleados | Enterprise requiere SSO, RBAC avanzado y aislamiento de datos por tenant físico |
| 2 | Arquitectura multi-tenant lógica (shared DB con tenantId) | Si se requiere isolación física por cliente, el modelo de datos y el despliegue cambian significativamente |
| 3 | El stack de IA usa LLMs externos vía API (no modelos propios) | Modelos propios implican infraestructura GPU, equipo de ML y tiempos de entrenamiento muy superiores |
| 4 | El proveedor LLM es OpenAI o Anthropic | Cambiar de proveedor sólo requiere actualizar el Model Registry si se abstrae bien la capa de llamada |
| 5 | El screening manual ocupa ~60-70% del tiempo del reclutador | Cifra orientativa de mercado; validar con entrevistas a usuarios antes de usarla en materiales comerciales |
| 6 | CV Parsing y Scoring son suficientemente precisos desde el inicio con prompting | Si la calidad del LLM no es suficiente, puede requerirse fine-tuning o un pipeline de ML especializado |
| 7 | Un único AI Service es suficiente para el volumen inicial | A escala alta, CV Parser y Candidate Scorer pueden necesitar escalar independientemente como micro-servicios |
| 8 | La publicación en job boards usa APIs estándar disponibles (LinkedIn, Indeed) | Algunos portales tienen APIs de pago o acceso restringido; puede requerir acuerdos comerciales previos |
| 9 | El modelo de ingresos es suscripción por tier | Un modelo por vacante activa cambiaría las métricas de pricing y el roadmap de monetización |

---

*Documento preparado para el equipo de producto y arquitectura de LTI — versión 1.0.*
*Próximo paso recomendado: revisión de arquitectura con el equipo técnico fundador y validación del modelo de datos contra los casos de uso antes de iniciar el diseño detallado.*
