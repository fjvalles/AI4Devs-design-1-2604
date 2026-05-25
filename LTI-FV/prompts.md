# Prompts utilizados — LTI ATS (FV)

> Asistente: **Claude (Opus 4.7)** vía Claude Code
> Estrategia: combinación de **system prompts con rol** ("actúa como X"), **few-shot estructurado** y **refinamiento iterativo**. Cada bloque incluye el prompt, por qué se hizo así y qué se ajustó después.

---

## 0. Meta-prompt inicial (encuadre)

```
Actúa como un Principal Software Engineer + Product Engineer + Product Manager
senior. Vas a producir los entregables de la fase de definición y diseño de un
nuevo producto ATS llamado LTI, siguiendo el ejercicio descrito en el README de
LIDR-academy/AI4Devs-design-1-2604 y el marco metodológico del PDF de la lección
"Primeros pasos en un proyecto de software: definición y diseño".

Restricciones:
- Documento único en Markdown, en español.
- Diagramas reproducibles: Mermaid donde sea posible, PlantUML para casos de uso.
- Decisiones justificadas con trade-offs explícitos, no afirmaciones sin soporte.
- Profundidad senior, no descripción superficial.
- Foco diferenciador: AI-native, colaboración real-time, explainability.
```

**Por qué:** fijar rol, alcance y criterios de calidad antes de generar evita salidas genéricas. Mezclar los tres roles (eng/product/PM) fuerza al modelo a integrar perspectivas en lugar de quedarse en una sola.

---

## 1. Investigación y análisis de requisitos

### 1.1 Discovery del dominio ATS

```
Eres un experto en producto con experiencia en sistemas ATS (Applicant Tracking
Systems). Quiero diseñar el ATS del futuro para una startup llamada LTI, con
foco en: (1) eficiencia para HR, (2) colaboración real-time recruiter-manager,
(3) automatizaciones, (4) IA asistente.

Responde:
1. ¿Qué funcionalidades básicas tiene un ATS hoy?
2. ¿Cuáles son los dolores actuales de los recruiters con Greenhouse, Lever,
   Workday Recruiting?
3. ¿Dónde puede un ATS AI-native ganar ventaja real (no marketing)?
4. ¿Qué journey sigue un candidato desde que ve la oferta hasta que firma?
   Paso a paso.
5. ¿Qué métricas de éxito usa el HR de una scaleup tech?

Listado, mayor a menor prioridad, justificando cada punto.
```

### 1.2 Buy vs build — Inspiración competitiva

```
Compara Greenhouse, Lever, Ashby, Workable y Workday Recruiting en:
- Modelo de pricing
- Diferenciador principal
- Punto débil reconocido por usuarios (busca reviews G2/Capterra)
- Madurez de su capa de IA

Termina con: ¿qué hueco real existe para un nuevo entrante AI-native en 2026?
```

### 1.3 Lean Canvas

```
Genera un Lean Canvas completo para LTI ATS (los 9 bloques: problema, segmentos
de cliente, propuesta única de valor, solución, canales, fuentes de ingresos,
estructura de costes, métricas clave, ventaja competitiva).

Restricciones:
- UVP en formato "high-concept pitch" tipo "X para Y".
- Métricas accionables, no vanity.
- Ventaja competitiva real y defendible (no "tenemos mejor UX").
- Salida en Mermaid flowchart con los 9 bloques posicionados como un canvas
  visual (3 filas).
```

**Refinamiento aplicado:** el primer Mermaid usaba `graph LR` y se veía descolocado. Pedí re-render como `flowchart TB` con `classDef` para estilo uniforme y agrupando bloques relacionados por adyacencia (problema↔solución, UVP↔ventaja).

---

## 2. Casos de uso

### 2.1 Identificación

```
Eres un analista de software experto en ATS. Lista los 8-10 casos de uso más
importantes del MVP de LTI ATS, marcando cuáles son commodity y cuáles son
diferenciales. Para cada uno: actor primario, precondición, valor de negocio
en una frase.

Luego selecciona los 3 que mejor representan el valor diferencial (no logins
ni CRUDs evidentes) y describe cada uno con: actor primario, actores
secundarios, precondición, postcondición, flujo principal numerado, 1-2 flujos
alternativos, y reglas de negocio críticas.
```

**Refinamiento:** la primera tanda incluía "Login" y "Crear cuenta" como casos diferenciales. Insistí: *"descarta casos triviales; quiero los que un Director of Talent contaría como razón para cambiar de ATS"*. Salieron: publicación multi-canal, screening colaborativo con IA, scheduling agéntico.

### 2.2 Diagramado UML

```
Para cada uno de los 3 casos de uso, genera el diagrama UML de casos de uso en
PlantUML. Requisitos:
- Sintaxis PlantUML válida (renderizable en planttext.com sin errores).
- Diferencia <<include>> (obligatorio) vs <<extend>> (opcional/condicional).
  Recuerda: <<include>> apunta al caso incluido; <<extend>> al caso base.
- Actores externos (sistemas) representados con `actor` también.
- left to right direction para legibilidad.
```

**Refinamiento:** la primera versión confundió `<<include>>` con `<<extend>>` en el caso de scheduling — corregí manualmente; me apoyé en la lección del PDF que avisa precisamente de este error común con UML.

---

## 3. Modelado de datos

### 3.1 Entidades iniciales (zero-shot)

```
Eres arquitecto de datos. ¿Cuáles son las 4-5 entidades núcleo de un ATS?
Dame campos esenciales y relaciones, sin entrar en tablas auxiliares.
```

### 3.2 Refinamiento y ampliación

```
He definido las entidades: Organization, User, Job, Candidate, Application,
Interview, Scorecard, Offer. ¿Qué entidades faltan para soportar:
- Multi-tenant con aislamiento por organización
- Scoring con IA explicable y versionado de modelos
- Búsqueda semántica de candidatos
- Workflows configurables por el cliente
- Comunicación multicanal con candidatos
- Auditoría regulatoria (EU AI Act)

Para cada entidad nueva: justificación y campos clave (nombre + tipo).
Identifica qué relaciones se añaden y de qué cardinalidad.
```

### 3.3 ERD final en Mermaid

```
Genera el ERD completo en sintaxis Mermaid `erDiagram` con:
- PK/FK explícitos
- Tipos (uuid, string, text, int, decimal, timestamp, json, vector)
- Cardinalidades correctas (||--o{, }o--||, ||--o|)
- Comentarios entre comillas en campos que lo requieran (enums, anotaciones)
- Sin entidades auxiliares (audit_log, notification, webhook_event) para
  mantener el diagrama legible

Después del diagrama, escribe 5-7 decisiones de modelado con su trade-off
explícito.
```

**Refinamiento:** Mermaid no soporta `vector(1536)` como tipo nativo; lo dejé como `vector` con comentario `"pgvector(1536)"`. También quité campos de auditoría (created_at en todas las tablas) para reducir ruido visual y los mencioné en texto.

---

## 4. Diseño de alto nivel y arquitectura

### 4.1 Elección de patrón arquitectónico

```
Eres arquitecto/a senior. Para un SaaS multi-tenant tipo ATS, con equipo de
8-15 ingenieros pre-PMF, que necesita: realtime, integraciones externas,
inferencia LLM, multi-región a futuro...

¿Monolito modular, microservicios desde día 0, o híbrido? Argumenta con
trade-offs concretos (coste operativo, velocidad de iteración, escalabilidad
real esperada). Cita la regla práctica que usarías para extraer un microservicio
del monolito cuando llegue el momento.
```

### 4.2 Diagrama de contexto

```
Genera un diagrama de arquitectura de alto nivel en Mermaid `flowchart LR` con
subgraphs por capa: Edge, Frontend, Backend, Data, Integraciones externas.
Muestra el flujo principal de un request de usuario hasta DB e integraciones.
Usa emojis sobrios para encabezados de subgraph para que se lea de un vistazo.
```

### 4.3 Decisiones arquitectónicas tipo ADR (resumen)

```
Lista 7 decisiones arquitectónicas clave de este sistema en formato tabla:
decisión / por qué la elegimos / trade-off aceptado. Aplica el formato resumido
de ADR de Michael Nygard (contexto-decisión-consecuencia comprimido en una fila).

Cubre al menos: DB principal, lenguaje backend, separación AI Service, bus de
eventos, realtime, multi-tenant, proveedor LLM.
```

---

## 5. Diagrama C4 — Zoom en el AI Service

### 5.1 Elección del componente para profundizar

```
De estos contenedores del sistema (Web App, Core API, AI Service, Realtime,
Worker, DB, Cache, S3), ¿cuál es el que más merece un C4 nivel 3 para un
lector senior? Criterios: complejidad técnica, novedad, riesgo, donde se
concentra el diferencial competitivo. Justifica brevemente.
```

**Resultado:** AI Service por concentración de novedad técnica + riesgo regulatorio + diferencial. Coincidió con mi intuición.

### 5.2 Generación de C4 Nivel 1, 2 y 3

```
Genera 3 diagramas:

1. C4 Context (nivel 1) en Mermaid `C4Context`: LTI ATS y todos los sistemas
   externos con los que interactúa, indicando protocolo en cada relación.

2. C4 Container (nivel 2) en Mermaid `C4Container`: contenedores internos
   centrados en cómo AI Service se conecta con Core API, Worker, Postgres,
   Redis, S3 y proveedores LLM. Incluye tecnología por contenedor.

3. Componentes del AI Service (nivel 3) en Mermaid `flowchart TB` (la sintaxis
   C4Component de Mermaid sigue siendo experimental, prefiero flowchart con
   subgraphs). Agrupa componentes en capas: Interface, Orchestration, Skills
   (cada caso de uso de IA como skill encapsulado), Core (LLM client, cache,
   guardrails, eval, telemetry) y Data Access. Marca con classDef las
   dependencias externas.

Luego, tabla con responsabilidad de cada componente y justificación de su
existencia (por qué no está fusionado con otro).
```

### 5.3 Diagrama de secuencia para validar el diseño

```
Genera un diagrama de secuencia Mermaid para el flujo "Recruiter solicita
scoring de candidato" que recorra: SPA → Core API → AI Service → Scoring Skill
→ Prompt Registry → Model Router → Semantic Cache → LLM Provider → Guardrails
→ Postgres. Incluye una rama alt/else para cache hit vs miss.

Objetivo: demostrar que los componentes del C4 nivel 3 colaboran como debería
en un caso real.
```

**Por qué este prompt:** un diagrama estático puede esconder dependencias circulares o componentes inútiles. El sequence diagram es un *smoke test* del diseño.

---

## 6. Cierre — Roadmap y riesgos

```
Como Product Engineer, propón un roadmap por hitos (M0..M4 + GA) para llegar a
v1 con el equipo descrito. Cada hito: alcance, duración estimada. Sé realista,
no optimista. Después, lista 5 riesgos top con probabilidad/impacto/mitigación.

Restricción: nada de "hito de polish/refinement" que no añade valor; cada hito
entrega valor cliente claro.
```

---

## 7. Técnicas usadas (meta)

- **Role prompting** ("actúa como X senior con experiencia en Y") para subir el listón de la respuesta.
- **Few-shot estructural** (cuando pedía formato, daba el esqueleto: "actor primario / precondición / flujo...").
- **Critique-and-revise** iterativo: tras cada generación, pedir *"¿qué falla en esto desde el punto de vista de un Principal Engineer revisando un design doc?"*.
- **Output constraints** explícitos (formato Mermaid/PlantUML, longitud, prohibición de bullets vacíos).
- **Smoke tests** con diagramas de secuencia para validar diseños estáticos.
- **Trade-off forcing**: cada decisión va con su trade-off — evita respuestas tipo "elegimos X porque es lo mejor".
- **Refinamiento manual** en los puntos en que la IA fallaba (UML include/extend, tipos en Mermaid). La lección del PDF lo advierte: saber cuándo dejar la IA y editar a mano.

---

*Estos prompts son reproducibles. Pegar en Claude/ChatGPT secuencialmente debería generar artefactos equivalentes (con variación esperable por temperatura del modelo).*
