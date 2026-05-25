# LTI — Applicant Tracking System (ATS) del futuro

> Autor: **FV** — Ejercicio AI4Devs 2026/04 · Definición y diseño del sistema
> Stack documental: Markdown + Mermaid + PlantUML (renderiza en GitHub / mermaid.live / planttext.com)

---

## 1. Descripción breve, valor añadido y ventajas competitivas

**LTI** es un **Applicant Tracking System (ATS)** SaaS multi-tenant diseñado para equipos de Talent Acquisition modernos que viven en la intersección entre **velocidad de contratación**, **colaboración cross-funcional** y **decisiones asistidas por IA**.

A diferencia de los ATS tradicionales (Greenhouse, Lever, Workday Recruiting), construidos como "bases de datos de candidatos con workflow encima", LTI está concebido como un **copiloto de contratación**: una capa de agentes de IA que automatiza el trabajo repetitivo (screening, scheduling, redacción de feedback, comunicación con candidatos) y libera al equipo humano para lo que de verdad mueve la aguja —entrevistar, decidir, cerrar—.

### Valor añadido

| Eje | Cómo lo entregamos |
|---|---|
| **Eficiencia HR** | Screening automático de CVs con LLMs + scoring explicable, scheduling con agentes que negocian huecos vía email/calendar, redacción asistida de descripciones de puesto y feedback de entrevistas. |
| **Colaboración real-time** | Pipeline kanban colaborativo tipo Linear/Figma (presencia, cursores, comentarios resueltos, menciones, hilos por candidato). Scorecards compartidas con consenso visible. |
| **Automatizaciones** | Workflow builder visual (triggers → condiciones → acciones) sin código: mover etapa al recibir scorecard, enviar rejection a las 48h, sincronizar con HRIS al firmar oferta. |
| **IA asistente** | Match candidato↔puesto explicable, generación de preguntas de entrevista por competencia, resumen de calls (Zoom/Meet), detección de sesgo en job descriptions, agente que responde dudas de candidatos 24/7. |

### Ventajas competitivas defendibles

1. **AI-native, no AI-bolted-on.** Modelo de datos diseñado desde el día 1 para almacenar embeddings, prompts, trazas de decisión y feedback de modelos. Los competidores legacy retrofittean LLMs sobre esquemas pensados para reportes.
2. **Explainability by default.** Cada decisión asistida por IA viene con su justificación (qué señales del CV pesaron, qué requisitos del job match), auditable y exportable —crítico para compliance EEOC/GDPR/EU AI Act.
3. **Time-to-hire como métrica de producto.** El producto se optimiza activamente para reducir días hasta oferta firmada; cada feature se mide contra esa estrella polar.
4. **API-first y abierto.** Webhooks, eventos, GraphQL público y un marketplace de integraciones desde el día 1. Los ATS clásicos son cárceles de datos.
5. **Pricing por contratación exitosa**, no por usuario/mes. Alineamos incentivos con el cliente.

---

## 2. Funciones principales

1. **Gestión de Vacantes (Jobs).** Crear, publicar y distribuir ofertas a múltiples job boards (LinkedIn, Indeed, InfoJobs) desde un único formulario. Plantillas con IA y detector de lenguaje sesgado.
2. **Sourcing y Captura de Candidatos.** Carrer site, formularios públicos, parseo automático de CVs (PDF/DOCX), importación desde LinkedIn/email, referidos con tracking.
3. **Pipeline Colaborativo.** Tablero kanban por vacante con etapas configurables (Applied → Screen → Interview → Offer → Hired). Drag & drop, presencia en tiempo real, comentarios, menciones.
4. **Screening con IA.** Scoring de candidatos contra requisitos del puesto, ranking explicable, detección de duplicados y de candidatos previos en BBDD.
5. **Scheduling de Entrevistas.** Integración con Google/Outlook Calendar, propuesta automática de huecos, gestión de paneles de entrevistadores, recordatorios y reschedules sin fricción.
6. **Scorecards y Feedback Estructurado.** Plantillas por competencia/nivel, scoring numérico + cualitativo, agregación automática, asistente IA para redactar feedback a partir de notas.
7. **Comunicación con Candidatos.** Inbox unificado (email + SMS + WhatsApp), plantillas, secuencias automáticas, chatbot 24/7 para FAQ del proceso.
8. **Ofertas y Onboarding.** Generación de ofertas desde plantilla, firma electrónica integrada (DocuSign/Signaturit), handoff automático al HRIS al aceptar.
9. **Workflow Builder.** Editor visual de automatizaciones cross-vacante.
10. **Analytics y Reporting.** Embudo de conversión por etapa, time-to-hire, source-of-hire, diversidad, costes. Dashboards y export a BI.
11. **Administración y Compliance.** Roles & permisos granulares (RBAC), audit log, GDPR (derecho al olvido, consentimientos), EEOC reporting, residencia de datos por región.

---

## 3. Lean Canvas

```mermaid
%%{init: {'theme':'default', 'flowchart':{'htmlLabels':true}}}%%
flowchart TB
  classDef block fill:#fff,stroke:#333,stroke-width:1px,color:#111,font-size:12px

  P["<b>1. PROBLEMA</b><br/>• Time-to-hire alto (avg 44 días)<br/>• Coordinación email/Slack/Sheets caótica<br/>• Screening manual no escala<br/>• ATS legacy lentos y feos<br/>• Decisiones sin trazabilidad"]:::block
  CS["<b>2. SEGMENTOS DE CLIENTE</b><br/>• <b>Early adopters:</b> Startups tech 50-500 empleados<br/>• Scaleups con &gt;30 reqs abiertos/trim<br/>• Talent partners y RPOs<br/>• <b>Later:</b> Mid-market (500-5000)"]:::block
  UVP["<b>3. PROPUESTA ÚNICA DE VALOR</b><br/><b>El primer ATS AI-native</b><br/>que reduce un 40% el time-to-hire<br/>y devuelve a tu equipo<br/>10h/semana de trabajo manual.<br/><i>High-concept:</i> Linear + Copilot<br/>para contratación."]:::block
  SOL["<b>4. SOLUCIÓN</b><br/>• Pipeline colaborativo real-time<br/>• Screening + scoring con LLM<br/>• Scheduling agéntico<br/>• Scorecards + feedback IA<br/>• Workflow builder no-code<br/>• Integraciones HRIS/Calendar/Boards"]:::block
  UA["<b>9. VENTAJA COMPETITIVA<br/>(NO COPIABLE)</b><br/>• Modelo de datos AI-native<br/>• Dataset propio de scorecards<br/>etiquetadas (RLHF loop)<br/>• Explainability + compliance EU AI Act<br/>• Marca y comunidad de TA modernos"]:::block
  CH["<b>5. CANALES</b><br/>• Outbound a Head of Talent<br/>• Content/SEO (blog de TA)<br/>• Partnerships con bootcamps<br/>y comunidades tech<br/>• Marketplace de integraciones<br/>• PLG: free para &lt;3 vacantes"]:::block
  KM["<b>8. MÉTRICAS CLAVE</b><br/>• Time-to-hire (TTH)<br/>• Activación: 1ª vacante publicada &lt;24h<br/>• Retención NRR &gt; 115%<br/>• Hires/mes por cliente<br/>• AI acceptance rate (% sugerencias usadas)"]:::block
  CR["<b>6. ESTRUCTURA DE COSTES</b><br/>• Infra cloud (AWS) + GPU inference<br/>• Salarios equipo (eng/product/GTM)<br/>• Tokens LLM (OpenAI/Anthropic + open)<br/>• Job board fees (pass-through)<br/>• Compliance & seguridad (SOC2, ISO27001)"]:::block
  RS["<b>7. FUENTES DE INGRESOS</b><br/>• <b>Subscripción</b> por vacante activa<br/>(€149-€399/mes/vacante)<br/>• <b>Success fee</b> opcional: %<br/>del salario al contratar<br/>• Add-ons: IA premium, SSO,<br/>data residency, sourcing"]:::block

  P --- CS
  P --- SOL
  SOL --- UVP
  UVP --- CS
  SOL --- KM
  UVP --- UA
  UA --- CH
  CH --- CS
  CR --- RS
```

---

## 4. Casos de uso principales

He seleccionado los **3 casos de uso** que mejor representan el valor diferencial del producto, no los más triviales (login, registro). El criterio: cada uno toca un eje distinto de la propuesta de valor (eficiencia, colaboración, IA).

### 4.1 UC-01 — Publicar una nueva vacante multi-canal

**Actor primario:** Recruiter
**Actores secundarios:** Hiring Manager (aprobador), Sistemas externos (LinkedIn, Indeed), Servicio IA (sugerencias)
**Precondición:** Usuario autenticado con rol Recruiter o superior, organización con job boards conectados.
**Postcondición:** Vacante publicada en N canales y candidatos pueden aplicar.

**Flujo principal:**
1. Recruiter abre "Nueva vacante" y selecciona plantilla o parte de cero.
2. Rellena título, equipo, ubicación, modalidad, rango salarial, descripción.
3. IA sugiere mejoras (lenguaje inclusivo, requisitos faltantes) y genera un *job summary*.
4. Asigna Hiring Manager y panel de entrevistadores.
5. Envía a aprobación → HM recibe notificación, revisa y aprueba.
6. Recruiter selecciona job boards destino y publica.
7. Sistema sincroniza con cada board vía API y devuelve URLs.
8. Vacante queda en estado `Published`; se crea el pipeline kanban.

**Flujo alternativo A — HM rechaza:** vuelve a estado `Draft` con comentarios; recruiter edita y reenvía.
**Flujo alternativo B — Fallo de sincronización con un board:** se publica parcialmente, se loggea el error y se notifica.

```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle

actor "Recruiter" as R
actor "Hiring Manager" as HM
actor "Servicio IA" as AI
actor "Job Boards\n(LinkedIn, Indeed...)" as JB

rectangle "LTI ATS — Publicar Vacante" {
  usecase "Crear borrador de vacante" as UC1
  usecase "Sugerir mejoras de copy\n(lenguaje inclusivo, gaps)" as UC2
  usecase "Solicitar aprobación" as UC3
  usecase "Aprobar / Rechazar vacante" as UC4
  usecase "Publicar en job boards" as UC5
  usecase "Sincronizar con board externo" as UC6
}

R --> UC1
UC1 ..> UC2 : <<include>>
UC2 --> AI
R --> UC3
UC3 --> HM
HM --> UC4
R --> UC5
UC5 ..> UC6 : <<include>>
UC6 --> JB
@enduml
```

---

### 4.2 UC-02 — Screening asistido por IA y avance colaborativo en pipeline

**Actor primario:** Recruiter
**Actores secundarios:** Hiring Manager (revisor), Servicio IA (scoring)
**Precondición:** Vacante publicada con candidatos en etapa `Applied`.
**Postcondición:** Candidatos rankeados, top-N movidos a `Screen` con justificación visible para todo el equipo.

**Flujo principal:**
1. Recruiter abre el pipeline kanban de la vacante.
2. Solicita "Score all applicants" → la IA puntúa cada candidato (0-100) contra los requisitos del job, generando una explicación con señales positivas/negativas.
3. Recruiter ve el ranking, abre los top candidatos y revisa la justificación.
4. Comenta y menciona al HM (`@maria`) sobre 3 perfiles dudosos → HM recibe notificación.
5. HM entra al perfil en tiempo real, ve los comentarios, añade su opinión (presencia visible: "Maria está viendo este candidato").
6. De forma colaborativa deciden y mueven 5 candidatos a `Screen` (drag & drop) → se disparan workflows automáticos (email "estás en proceso", invitación a auto-scheduling).
7. Los descartados pasan a `Rejected` con plantilla de email personalizada por IA según motivo.

**Reglas de negocio clave:**
- El recruiter **siempre** puede override del score IA; la decisión final queda etiquetada como humana o IA-asistida para auditoría.
- Si el score IA marca posible sesgo (e.g. ratio de rechazos por género > umbral), el sistema avisa.

```plantuml
@startuml
left to right direction

actor "Recruiter" as R
actor "Hiring Manager" as HM
actor "Servicio IA\n(LLM + Scoring)" as AI

rectangle "LTI ATS — Screening colaborativo" {
  usecase "Ver pipeline de vacante" as UC1
  usecase "Solicitar scoring IA\nde candidatos" as UC2
  usecase "Generar score + explicación\npor candidato" as UC3
  usecase "Comentar y mencionar\nen perfil de candidato" as UC4
  usecase "Revisar candidato\n(presencia real-time)" as UC5
  usecase "Mover candidato de etapa" as UC6
  usecase "Disparar workflow automático\n(email, scheduling)" as UC7
  usecase "Detectar posible sesgo\nen el funnel" as UC8
}

R --> UC1
R --> UC2
UC2 ..> UC3 : <<include>>
UC3 --> AI
R --> UC4
UC4 --> HM
HM --> UC5
R --> UC6
HM --> UC6
UC6 ..> UC7 : <<include>>
UC2 ..> UC8 : <<extend>>
@enduml
```

---

### 4.3 UC-03 — Scheduling agéntico de panel de entrevistas

**Actor primario:** Candidato
**Actores secundarios:** Agente IA de scheduling, Entrevistadores (3-5), Calendar (Google/Outlook), Recruiter (supervisor)
**Precondición:** Candidato en etapa `Interview`, panel definido, integración con calendars activa.
**Postcondición:** Entrevista agendada en calendario de todos los participantes, con evento de videollamada y briefing enviado.

**Flujo principal:**
1. Recruiter mueve candidato a `Interview` y selecciona "Auto-schedule panel".
2. El **agente IA** consulta la disponibilidad de los N entrevistadores (calendar API), aplica reglas (no Fridays after 4pm, slots de 60min, mismo día contiguo si es panel) y calcula los mejores slots.
3. Envía al candidato un link con 3 opciones, expira en 48h.
4. Candidato elige → agente bloquea el slot en todos los calendars, crea evento con Google Meet/Zoom, envía invitación con scorecard adjunta y briefing del candidato a los entrevistadores.
5. T-24h: recordatorio automático a todos.
6. T-1h: agente verifica conflictos; si alguien tiene conflicto urgente, propone reschedule.
7. Tras la entrevista: agente notifica al entrevistador para completar scorecard; si no lo hace en 24h, recordatorio.

**Flujo alternativo A — Sin slots compatibles:** agente avisa al recruiter y propone relajar restricciones o reducir el panel.
**Flujo alternativo B — Candidato no elige en 48h:** recordatorio + escalado a recruiter.

```plantuml
@startuml
left to right direction

actor "Candidato" as C
actor "Recruiter" as R
actor "Entrevistadores" as I
actor "Agente IA\nde Scheduling" as A
actor "Calendar API\n(Google/Outlook)" as CAL

rectangle "LTI ATS — Scheduling de panel" {
  usecase "Solicitar auto-schedule\nde panel" as UC1
  usecase "Calcular slots óptimos" as UC2
  usecase "Consultar disponibilidad" as UC3
  usecase "Proponer 3 slots al candidato" as UC4
  usecase "Confirmar slot" as UC5
  usecase "Reservar evento y crear\nvideollamada" as UC6
  usecase "Enviar briefing\na entrevistadores" as UC7
  usecase "Reprogramar por conflicto" as UC8
  usecase "Recordar completar scorecard" as UC9
}

R --> UC1
UC1 ..> UC2 : <<include>>
UC2 --> A
UC2 ..> UC3 : <<include>>
UC3 --> CAL
A --> UC4
C --> UC5
UC5 ..> UC6 : <<include>>
UC6 --> CAL
UC6 ..> UC7 : <<include>>
UC7 --> I
UC6 ..> UC8 : <<extend>>
I --> UC9
@enduml
```

---

## 5. Modelo de datos

Modelo lógico (independiente de motor; se implementaría en PostgreSQL + pgvector para embeddings + S3 para blobs). Se incluyen sólo las entidades núcleo del MVP; quedan fuera audit log, notificaciones, webhooks y eventos por brevedad.

```mermaid
erDiagram
    ORGANIZATION ||--o{ USER : "tiene"
    ORGANIZATION ||--o{ JOB : "publica"
    ORGANIZATION ||--o{ CANDIDATE : "almacena"
    ORGANIZATION ||--o{ WORKFLOW : "define"

    USER ||--o{ APPLICATION_NOTE : "escribe"
    USER ||--o{ INTERVIEW : "participa"
    USER ||--o{ SCORECARD : "rellena"

    JOB ||--o{ JOB_STAGE : "tiene"
    JOB ||--o{ APPLICATION : "recibe"
    JOB ||--o{ JOB_BOARD_POSTING : "publica_en"
    JOB }o--|| USER : "hiring_manager"

    CANDIDATE ||--o{ APPLICATION : "presenta"
    CANDIDATE ||--o{ RESUME : "adjunta"
    CANDIDATE ||--o{ COMMUNICATION : "recibe/envía"

    APPLICATION }o--|| JOB_STAGE : "está_en"
    APPLICATION ||--o{ INTERVIEW : "tiene"
    APPLICATION ||--o{ APPLICATION_NOTE : "lleva"
    APPLICATION ||--o{ AI_SCORE : "es_evaluada"
    APPLICATION ||--o| OFFER : "puede_recibir"

    INTERVIEW ||--o{ SCORECARD : "produce"
    INTERVIEW }o--|| SCORECARD_TEMPLATE : "usa"

    WORKFLOW ||--o{ WORKFLOW_RULE : "contiene"

    ORGANIZATION {
        uuid id PK
        string name
        string slug
        string plan
        string region
        timestamp created_at
    }
    USER {
        uuid id PK
        uuid organization_id FK
        string email
        string full_name
        string role "admin|recruiter|hiring_manager|interviewer"
        timestamp last_login_at
    }
    JOB {
        uuid id PK
        uuid organization_id FK
        uuid hiring_manager_id FK
        string title
        string department
        string location
        string employment_type "full_time|part_time|contract"
        string remote_policy "onsite|hybrid|remote"
        text description_md
        int salary_min
        int salary_max
        string currency
        string status "draft|pending_approval|published|closed"
        timestamp published_at
        timestamp created_at
    }
    JOB_STAGE {
        uuid id PK
        uuid job_id FK
        string name "Applied|Screen|Interview|Offer|Hired|Rejected"
        int position
        boolean is_terminal
    }
    JOB_BOARD_POSTING {
        uuid id PK
        uuid job_id FK
        string board "linkedin|indeed|infojobs|career_site"
        string external_id
        string external_url
        string status "pending|live|error"
        timestamp synced_at
    }
    CANDIDATE {
        uuid id PK
        uuid organization_id FK
        string first_name
        string last_name
        string email
        string phone
        string linkedin_url
        string location
        text summary
        vector embedding "pgvector(1536)"
        timestamp created_at
    }
    RESUME {
        uuid id PK
        uuid candidate_id FK
        string s3_key
        string mime_type
        text parsed_text
        json parsed_structure
        timestamp uploaded_at
    }
    APPLICATION {
        uuid id PK
        uuid job_id FK
        uuid candidate_id FK
        uuid current_stage_id FK
        string source "career_site|linkedin|referral|sourcing"
        uuid referred_by_user_id FK "nullable"
        string status "active|hired|rejected|withdrawn"
        timestamp applied_at
        timestamp last_activity_at
    }
    AI_SCORE {
        uuid id PK
        uuid application_id FK
        int score "0-100"
        json signals "{pros:[], cons:[], skill_match:0.0}"
        text explanation
        string model_version
        timestamp scored_at
    }
    APPLICATION_NOTE {
        uuid id PK
        uuid application_id FK
        uuid author_id FK
        text body_md
        json mentions
        timestamp created_at
    }
    INTERVIEW {
        uuid id PK
        uuid application_id FK
        string kind "screen|technical|behavioral|onsite|final"
        timestamp scheduled_at
        int duration_min
        string meeting_url
        string status "scheduled|completed|no_show|cancelled"
    }
    SCORECARD_TEMPLATE {
        uuid id PK
        uuid organization_id FK
        string name
        json competencies "[{name, weight, scale}]"
    }
    SCORECARD {
        uuid id PK
        uuid interview_id FK
        uuid interviewer_id FK
        json ratings "{competency: 1-5}"
        text feedback_md
        string recommendation "strong_hire|hire|no_hire|strong_no_hire"
        timestamp submitted_at
    }
    OFFER {
        uuid id PK
        uuid application_id FK
        int salary
        string currency
        date start_date
        text terms_md
        string status "draft|sent|accepted|declined|expired"
        timestamp sent_at
    }
    COMMUNICATION {
        uuid id PK
        uuid candidate_id FK
        string channel "email|sms|whatsapp"
        string direction "in|out"
        string subject
        text body
        timestamp sent_at
    }
    WORKFLOW {
        uuid id PK
        uuid organization_id FK
        string name
        string trigger_event "stage_changed|candidate_applied|interview_completed"
        boolean is_active
    }
    WORKFLOW_RULE {
        uuid id PK
        uuid workflow_id FK
        json conditions
        json actions "[{type, params}]"
        int order
    }
```

**Decisiones de modelado destacadas:**
- **Multi-tenant por `organization_id`** en cada tabla (row-level security en Postgres). Trade-off: simplicidad operativa > silos físicos. Para clientes enterprise con requisito de aislamiento, schema-per-tenant o cluster dedicado.
- `CANDIDATE` desacoplado de `APPLICATION`: un candidato puede aplicar a varias vacantes y reaparecer en años distintos. La unicidad blanda es por email + organization.
- `AI_SCORE` con `model_version` para A/B testing y auditoría regulatoria.
- `embedding` en `CANDIDATE` con `pgvector` para búsqueda semántica ("encuentra candidatos parecidos a este").
- `WORKFLOW_RULE.actions` como JSON: trade-off flexibilidad vs constraints; mitigado con schema validation a nivel app.

---

## 6. Diseño del sistema de alto nivel

### 6.1 Patrón arquitectónico elegido

**Monolito modular** en backend (Hexagonal por módulo de negocio) detrás de un **API Gateway**, con **servicios satélite** únicamente para cargas que escalan/fallan distinto: el **AI Service** (inferencia con LLMs, latencia variable, dependencias externas) y el **Worker** asíncrono (jobs largos, retries). Frontend SPA con backend-for-frontend ligero.

**Por qué no microservicios desde el día 0:** somos una startup pre-PMF; el coste operativo de microservicios (devops, observabilidad distribuida, contratos entre equipos) supera el beneficio cuando el equipo es <15 ingenieros. Monolito modular nos permite extraer servicios cuando un módulo lo justifique (regla: cuando tenga su propio equipo o requisitos no-funcionales distintos).

### 6.2 Diagrama de contexto (alto nivel)

```mermaid
flowchart LR
  subgraph Users["👥 Usuarios"]
    R["Recruiter / HM"]
    C["Candidato"]
    I["Entrevistador"]
  end

  subgraph Edge["🌐 Edge"]
    CDN["CloudFront CDN<br/>(assets, SSR cache)"]
    WAF["WAF + DDoS"]
  end

  subgraph Web["💻 Frontend"]
    SPA["LTI Web App<br/>(Next.js, React)"]
    CS["Career Site<br/>(público, SSR)"]
  end

  subgraph Core["⚙️ Backend"]
    GW["API Gateway<br/>(rate-limit, authN)"]
    API["LTI Core API<br/>(Monolito modular,<br/>Node.js + TypeScript)"]
    RT["Realtime Service<br/>(WebSockets, presencia)"]
    AI["AI Service<br/>(Python, FastAPI,<br/>LLM orchestration)"]
    W["Worker / Scheduler<br/>(BullMQ, agentes)"]
  end

  subgraph Data["💾 Datos"]
    PG[(PostgreSQL<br/>+ pgvector)]
    REDIS[(Redis<br/>cache + pubsub + queues)]
    S3[(S3<br/>CVs, attachments)]
    DW[(Data Warehouse<br/>BigQuery/Snowflake)]
  end

  subgraph External["🔌 Integraciones externas"]
    JB["Job Boards<br/>LinkedIn, Indeed..."]
    CAL["Calendar APIs<br/>Google, MS Graph"]
    LLM["LLM providers<br/>OpenAI, Anthropic,<br/>self-hosted"]
    HRIS["HRIS<br/>Workday, BambooHR"]
    SIGN["e-Signature<br/>DocuSign, Signaturit"]
    MAIL["Email/SMS<br/>Postmark, Twilio"]
  end

  R & I --> CDN
  C --> CDN
  CDN --> SPA & CS
  SPA --> WAF --> GW
  CS --> WAF
  SPA <--> RT
  GW --> API
  API <--> PG
  API <--> REDIS
  API --> S3
  API --> AI
  API --> W
  RT <--> REDIS
  W --> PG
  W --> AI
  W --> JB & CAL & MAIL & HRIS & SIGN
  AI --> LLM
  AI --> PG
  API --> DW
```

### 6.3 Decisiones clave (extracto de ADRs)

| # | Decisión | Por qué | Trade-off aceptado |
|---|---|---|---|
| 1 | **PostgreSQL** como DB primaria con `pgvector` | Un solo motor para relacional + búsqueda semántica reduce ops; pgvector es production-ready hasta millones de vectores | A escala >10M vectores migraremos a Pinecone/Weaviate |
| 2 | **Monolito modular en TypeScript** | Productividad de equipo pequeño, contratos de tipo end-to-end con frontend (tRPC/Zod) | Tiempo de build crecerá; mitigado con esbuild + nx |
| 3 | **AI Service en Python separado** | Ecosistema ML maduro, escalado independiente, no contamina el deploy del core con dependencias pesadas | Sobrecarga RPC; aceptable porque las llamadas IA ya son lentas (>500ms) |
| 4 | **Eventos vía Redis Streams** (no Kafka aún) | YAGNI: Redis ya está en el stack, suficiente para nuestro throughput inicial (<10k eventos/s) | Migración futura a Kafka cuando aparezcan consumidores con replay/retention de días |
| 5 | **Realtime con WebSockets propios** (no Pusher/Ably) | Control de coste y latencia; presencia y cursores son features core | Operar el cluster WS; mitigado con servicio gestionado (Soketi en Fly.io) |
| 6 | **Multi-tenant lógico** con RLS de Postgres | Coste/cliente óptimo, onboarding instantáneo | Riesgo de fuga si RLS mal aplicado; mitigado con tests por defecto y revisión obligatoria |
| 7 | **LLM provider-agnóstico** vía capa de abstracción | Evitar lock-in, poder mezclar (Claude para razonamiento, OpenAI para embeddings, Llama self-hosted para PII) | Pierde features propietarias; mitigado dejando "escape hatches" |

### 6.4 Requisitos no funcionales y cómo se cumplen

- **Disponibilidad 99.9%:** multi-AZ, health checks, blue/green deploy, circuit breakers a integraciones externas.
- **Latencia P95 < 300ms** en operaciones de lectura: caché Redis para pipelines y CDN para assets.
- **Seguridad:** TLS 1.3, AES-256 at-rest, secrets en KMS, SAST/DAST en CI, pen-test anual, SOC2 type II como meta año 1.
- **Privacidad/Compliance:** GDPR (DSR endpoints, retention policies), EEOC reporting, EU AI Act (sistema de scoring clasificado como de alto riesgo → logging extendido, human-in-the-loop obligatorio).
- **Escalabilidad:** API stateless detrás de ALB, autoscaling por CPU/RPS; workers escalan por longitud de cola; DB primero vertical, luego read replicas + sharding por `organization_id` si hace falta.
- **Observabilidad:** OpenTelemetry end-to-end, logs estructurados a Loki, métricas en Prometheus/Grafana, errores en Sentry, traces en Tempo.

---

## 7. Diagrama C4 — Componente: **AI Service**

Hago zoom en el **AI Service**, el componente más diferencial del producto y donde la complejidad técnica/regulatoria es mayor.

### 7.1 C4 Nivel 1 — Contexto

```mermaid
C4Context
  title C4 Nivel 1 — Contexto de LTI ATS

  Person(recruiter, "Recruiter / Hiring Manager", "Usa LTI para gestionar el proceso de contratación")
  Person(candidate, "Candidato", "Aplica a vacantes vía career site")

  System(lti, "LTI ATS", "Plataforma SaaS de Applicant Tracking AI-native")

  System_Ext(jobBoards, "Job Boards", "LinkedIn, Indeed, InfoJobs")
  System_Ext(calendar, "Calendar Providers", "Google Calendar, Microsoft Graph")
  System_Ext(llm, "LLM Providers", "OpenAI, Anthropic, modelos self-hosted")
  System_Ext(hris, "HRIS", "Workday, BambooHR, Personio")
  System_Ext(esign, "e-Signature", "DocuSign, Signaturit")
  System_Ext(mailing, "Email/SMS", "Postmark, Twilio")

  Rel(recruiter, lti, "Gestiona vacantes y pipeline", "HTTPS")
  Rel(candidate, lti, "Aplica y agenda entrevistas", "HTTPS")
  Rel(lti, jobBoards, "Publica vacantes", "REST")
  Rel(lti, calendar, "Lee disponibilidad y crea eventos", "OAuth + REST")
  Rel(lti, llm, "Scoring, generación, embeddings", "HTTPS")
  Rel(lti, hris, "Sincroniza nuevas contrataciones", "REST/Webhook")
  Rel(lti, esign, "Envía ofertas para firma", "REST")
  Rel(lti, mailing, "Envía comunicaciones", "REST")
```

### 7.2 C4 Nivel 2 — Contenedores (foco en AI Service y su entorno)

```mermaid
C4Container
  title C4 Nivel 2 — Contenedores de LTI ATS (foco AI)

  Person(user, "Usuario LTI", "Recruiter, HM, Interviewer")

  System_Boundary(lti, "LTI ATS") {
    Container(spa, "Web App", "Next.js / React", "SPA del producto")
    Container(api, "Core API", "Node.js + TypeScript", "Monolito modular: jobs, applications, scheduling, workflows")
    Container(ai, "AI Service", "Python + FastAPI", "Orquesta LLMs: scoring, generación, embeddings, agentes")
    Container(rt, "Realtime Service", "Node.js + WebSockets", "Presencia, cursores, eventos colaborativos")
    Container(worker, "Worker / Scheduler", "Node.js + BullMQ", "Jobs asíncronos, agentes long-running, integraciones")
    ContainerDb(pg, "PostgreSQL", "Postgres 16 + pgvector", "Datos relacionales + embeddings")
    ContainerDb(redis, "Redis", "Redis 7", "Cache, queues, pubsub")
    ContainerDb(s3, "Object Storage", "AWS S3", "CVs, attachments, logs de prompts")
  }

  System_Ext(llm, "LLM Providers", "OpenAI, Anthropic, Llama self-hosted")

  Rel(user, spa, "Usa", "HTTPS")
  Rel(spa, api, "REST/tRPC", "HTTPS")
  Rel(spa, rt, "WebSocket", "WSS")
  Rel(api, pg, "Lee/escribe", "SQL")
  Rel(api, redis, "Cache + pubsub", "RESP")
  Rel(api, ai, "Solicita scoring, generación", "gRPC")
  Rel(api, worker, "Encola jobs", "Redis queue")
  Rel(worker, ai, "Tareas IA batch", "gRPC")
  Rel(worker, pg, "Persiste resultados", "SQL")
  Rel(ai, llm, "Inferencia", "HTTPS")
  Rel(ai, pg, "Lee contexto + escribe scores/embeddings", "SQL")
  Rel(ai, s3, "Lee CVs, escribe trazas", "HTTPS")
```

### 7.3 C4 Nivel 3 — Componentes del **AI Service**

```mermaid
flowchart TB
  subgraph AI["AI Service (Python · FastAPI · gRPC)"]
    direction TB

    subgraph API_LAYER["🚪 Interface Layer"]
      GRPC["gRPC Server<br/>(score, generate, embed, agent_run)"]
      REST["REST Admin<br/>(prompts, evals, model registry)"]
    end

    subgraph ORCH["🎯 Orchestration"]
      AGENT["Agent Orchestrator<br/>(LangGraph)<br/>scheduling, communication, sourcing agents"]
      ROUTER["Model Router<br/>(elige provider por tarea,<br/>coste, latencia, PII)"]
      PROMPT["Prompt Registry<br/>(versionado, A/B, templates)"]
    end

    subgraph SKILLS["🧠 Skills / Use Cases"]
      SCORE["Candidate Scoring<br/>Skill"]
      RANK["Semantic Ranking<br/>Skill"]
      GEN_JD["Job Description<br/>Generation"]
      GEN_FB["Feedback Drafting<br/>Skill"]
      PARSE["Resume Parser<br/>(struct extraction)"]
      BIAS["Bias Detector<br/>(JD + decisiones)"]
      EMBED["Embedding Generator<br/>(candidatos, jobs)"]
    end

    subgraph CORE_AI["⚙️ Core"]
      LLM_CLIENT["LLM Client<br/>(OpenAI, Anthropic,<br/>vLLM self-hosted)"]
      CACHE["Semantic Cache<br/>(Redis + embeddings)"]
      GUARD["Guardrails<br/>(PII redaction,<br/>output validation,<br/>jailbreak detection)"]
      EVAL["Eval Harness<br/>(golden set, drift,<br/>scoring fairness)"]
      OBS["Telemetry<br/>(OpenTelemetry,<br/>LangSmith/Helicone)"]
    end

    subgraph DATA_LAYER["💾 Data Access"]
      REPO["Repositories<br/>(candidates, jobs,<br/>applications, scores)"]
      VECT["Vector Store Client<br/>(pgvector)"]
      BLOB["Blob Client<br/>(S3 — CVs, traces)"]
    end
  end

  EXT_LLM["LLM Providers"]:::ext
  EXT_PG[("PostgreSQL<br/>+ pgvector")]:::ext
  EXT_REDIS[("Redis")]:::ext
  EXT_S3[("S3")]:::ext
  EXT_API["Core API"]:::ext
  EXT_WORKER["Worker"]:::ext

  classDef ext fill:#fef3c7,stroke:#92400e,color:#111

  EXT_API --> GRPC
  EXT_WORKER --> GRPC
  GRPC --> AGENT
  GRPC --> SCORE & RANK & GEN_JD & GEN_FB & PARSE & BIAS & EMBED
  REST --> PROMPT & EVAL

  AGENT --> ROUTER
  SCORE & RANK & GEN_JD & GEN_FB & PARSE & BIAS & EMBED --> ROUTER
  SCORE & GEN_JD & GEN_FB --> PROMPT
  ROUTER --> LLM_CLIENT
  ROUTER --> CACHE
  LLM_CLIENT --> GUARD
  LLM_CLIENT --> EXT_LLM
  CACHE --> EXT_REDIS
  GUARD --> OBS

  SCORE & RANK & EMBED --> VECT
  PARSE --> BLOB
  SCORE & RANK & GEN_JD & GEN_FB & PARSE & BIAS & EMBED --> REPO
  REPO --> EXT_PG
  VECT --> EXT_PG
  BLOB --> EXT_S3
  OBS --> EXT_S3

  EVAL -.->|"valida periódicamente"| SCORE & BIAS
```

### 7.4 Responsabilidades de cada componente

| Componente | Responsabilidad | Justificación |
|---|---|---|
| **gRPC Server** | Entrada síncrona desde Core API/Worker. Tipado fuerte vía protobuf. | gRPC > REST por bidireccionalidad y schema enforcement; las llamadas son service-to-service. |
| **REST Admin** | Gestión humana de prompts, evals, registro de modelos. | Operación interna, no necesita la performance de gRPC. |
| **Agent Orchestrator (LangGraph)** | Coordina agentes multi-step (scheduling, sourcing, comunicación con candidato). | LangGraph aporta state machine para flujos que necesitan memoria y branching condicional. |
| **Model Router** | Decide qué modelo usar por tarea según coste, latencia, sensibilidad (PII → on-prem). | Evita lock-in, optimiza coste y compliance simultáneamente. |
| **Prompt Registry** | Versionado, A/B testing y rollback de prompts como código. | Los prompts son comportamiento del sistema; deben tener el mismo rigor que código (PRs, tests, versionado). |
| **Skills (Scoring, Ranking, JD Gen, Feedback, Parser, Bias, Embed)** | Cada skill encapsula un caso de uso de IA con su prompt, postprocesado y validaciones. | Cohesión alta, acoplamiento bajo; nuevo skill = nuevo módulo, sin tocar el resto. |
| **LLM Client** | Capa única de acceso a providers (OpenAI/Anthropic/vLLM). Retries, fallbacks, streaming. | Single point para observabilidad, rate-limiting y rotación de keys. |
| **Semantic Cache** | Cachea respuestas por similitud de embedding del prompt. | 30-50% de queries de scoring son cuasi-idénticas; ahorra coste y latencia. |
| **Guardrails** | Redacción de PII en logs, validación de output (JSON schema), detección de prompt injection. | Crítico para GDPR (CVs llevan PII) y para fiabilidad del output estructurado. |
| **Eval Harness** | Suite de evaluación continua: golden sets, drift, fairness audits por género/edad/origen. | EU AI Act exige monitoring; además protege la marca contra incidentes de sesgo. |
| **Telemetry** | Trazas, métricas y logs de prompts (LangSmith/Helicone). | Sin observabilidad de LLM no se puede depurar producción. |
| **Repositories / Vector Store / Blob Clients** | Aíslan la persistencia. | Permite testear skills con repos en memoria; sigue Hexagonal. |

### 7.5 Flujo de ejemplo — Scoring de candidato (extremo a extremo)

```mermaid
sequenceDiagram
  autonumber
  participant U as Recruiter (SPA)
  participant API as Core API
  participant AI as AI Service · gRPC
  participant SK as Scoring Skill
  participant PR as Prompt Registry
  participant RT as Model Router
  participant CA as Semantic Cache
  participant LLM as LLM Provider
  participant G as Guardrails
  participant DB as Postgres (pgvector)

  U->>API: POST /applications/:id/score
  API->>AI: ScoreCandidate(application_id)
  AI->>SK: run(application_id)
  SK->>DB: SELECT job, candidate, resume
  SK->>PR: get_prompt("scoring", version="prod")
  PR-->>SK: prompt + schema
  SK->>RT: route(task=scoring, pii=true)
  RT->>CA: lookup(embedding(prompt+context))
  alt Cache hit
    CA-->>RT: cached_response
  else Miss
    RT->>LLM: completion(prompt, json_schema)
    LLM-->>RT: raw_response
    RT->>G: validate + redact
    G-->>RT: clean_response
    RT->>CA: store(embedding, response)
  end
  RT-->>SK: structured_score
  SK->>DB: INSERT ai_scores (score, signals, model_version)
  SK-->>AI: ScoreResult
  AI-->>API: ScoreResult
  API-->>U: 200 OK + payload
  Note over API,U: Realtime Service emite evento<br/>para colaboradores en vivo
```

---

## 8. Roadmap mínimo (de MVP a v1)

| Fase | Alcance | Duración |
|---|---|---|
| **M0 — Spike técnico** | Auth, multi-tenant, modelo de datos núcleo, scoring básico con OpenAI | 4 sem |
| **M1 — MVP cerrado (10 design partners)** | Jobs CRUD, career site, pipeline, scoring IA, scorecards manuales | 8 sem |
| **M2 — Colaboración + scheduling** | Realtime, comentarios, scheduling agéntico, integración calendar | 8 sem |
| **M3 — Automatizaciones + integraciones** | Workflow builder, job boards, HRIS, e-signature | 10 sem |
| **M4 — Analytics + compliance** | Dashboards, EEOC, GDPR DSR, SOC2 type I | 8 sem |
| **v1 GA** | Pricing público, marketplace de integraciones | — |

---

## 9. Riesgos clave y mitigación

| Riesgo | Probabilidad | Impacto | Mitigación |
|---|---|---|---|
| Modelos LLM cambian/encarecen | Alta | Medio | Capa de abstracción, multi-provider, opción self-hosted |
| Demanda regulatoria (EU AI Act) sobre sistemas de scoring | Alta | Alto | Diseño "explainable by default", human-in-the-loop obligatorio, audit log, evals de fairness desde día 1 |
| Sesgo en scoring → daño reputacional | Media | Muy alto | Eval harness con métricas por grupo, sample reviews humanas, kill-switch del skill |
| Lock-in de un job board (LinkedIn cierra API) | Media | Medio | Adapter pattern, contingencia con scraping legalmente conforme, partnerships con boards alternativos |
| Concentración en pocos clientes grandes | Media | Alto | PLG para SMB en paralelo a sales enterprise |

---

*Fin del documento. Diagramas Mermaid renderizan en GitHub. Diagramas PlantUML pueden visualizarse en [planttext.com](https://www.planttext.com) o [plantuml.com/plantuml](https://www.plantuml.com/plantuml).*
