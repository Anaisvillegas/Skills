---
name: mermaid-architect
description: >
  Generate precise Mermaid diagrams for technical documentation and architecture.
  Use this skill whenever creating diagrams, documenting architecture, visualizing
  flows, drawing system diagrams, data flow diagrams, sequence diagrams, ER
  diagrams, state machines, or class diagrams. Triggers on: Mermaid, diagram,
  architecture diagram, flowchart, sequence diagram, ER diagram, state diagram,
  C4, class diagram, component diagram, system visualization, document with
  diagrams, visualize flow, draw architecture.
  Scope negativo: NOT for general drawing tools. NOT for image generation.
  Applies diagram selection and formatting patterns AUTONOMOUSLY.
---

# Mermaid Architect

## Propósito

Genera diagramas Mermaid precisos y profesionales para documentación técnica.
Los diagramas son versionables (git diff), embebibles en Markdown, y
renderizables en GitHub/GitLab/Notion/Obsidian sin herramientas externas.

## Cuando se Activa

- El `foco_construir` menciona diagramas o Mermaid
- Estoy documentando arquitectura, flujos o procesos
- Necesito visualizar relaciones entre componentes del sistema
- Estoy en objetivos AIBO de documentación, diseño o contextualización

## Selección del Tipo de Diagrama

| Situación | Tipo a usar |
|-----------|-------------|
| Proceso de negocio, pipeline, decisiones | `flowchart` |
| Interacciones API, protocolos, autenticación | `sequenceDiagram` |
| Schema de base de datos, modelo de dominio | `erDiagram` |
| Lifecycle de entidad, estados de workflow | `stateDiagram-v2` |
| Vista de alto nivel del sistema, contexto | `C4Context` |
| Estructura de clases, herencia, interfaces | `classDiagram` |
| Línea de tiempo, Gantt, roadmap | `gantt` |

## Catálogo de Diagramas

### 1. Flowchart — Procesos y decisiones

```mermaid
flowchart TD
    A[Input Request] --> B{Validate}
    B -->|Valid| C[Process]
    B -->|Invalid| D[Return Error]
    C --> E{Check Rules}
    E -->|Pass| F[Save & Respond]
    E -->|Fail| G[Log & Alert]

    style A fill:#e1f5fe
    style F fill:#c8e6c9
    style D fill:#ffcdd2
    style G fill:#fff9c4
```

**Reglas**:
- Max 15 nodos por diagrama (si más, dividir en sub-diagramas)
- Colores semánticos: verde=éxito, rojo=error, amarillo=warning, azul=input
- Dirección `TD` (top-down) para procesos, `LR` (left-right) para pipelines

### 2. Sequence — Interacciones entre componentes

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API Gateway
    participant S as Service
    participant D as Database

    C->>A: POST /resource
    A->>A: Validate JWT
    A->>S: Forward request
    S->>D: INSERT record
    D-->>S: OK (id: 123)
    S-->>A: 201 Created
    A-->>C: 201 {id: 123}

    Note over S,D: Transaction boundary
```

**Reglas**:
- Max 6 participantes (si más, dividir en sub-diagramas)
- Línea sólida (`->>`): request. Línea punteada (`-->>`): response
- Incluir `Note` para boundaries y decisiones críticas

### 3. Entity-Relationship — Modelos de datos

```mermaid
erDiagram
    USER ||--o{ ORDER : places
    ORDER ||--|{ LINE_ITEM : contains
    PRODUCT ||--o{ LINE_ITEM : "is in"
    USER {
        uuid id PK
        string email UK
        string name
        enum role
    }
    ORDER {
        uuid id PK
        uuid user_id FK
        datetime created_at
        enum status
    }
```

**Reglas**:
- Incluir PK, FK, UK en campos
- Cardinalidad correcta: `||--o{` (one-to-many), `||--||` (one-to-one)
- Mostrar solo campos relevantes (no todos los 30 campos de la tabla)

### 4. State — Máquinas de estado

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Review: submit
    Review --> Approved: approve
    Review --> Draft: request_changes
    Approved --> Published: publish
    Published --> Archived: archive
    Archived --> [*]

    state Review {
        [*] --> Pending
        Pending --> InReview: assign_reviewer
        InReview --> Pending: unassign
    }
```

### 5. C4 Context — Vista de alto nivel del sistema

```mermaid
C4Context
    title System Context Diagram

    Person(user, "User", "End user of the system")
    System(app, "Application", "Main application")
    System_Ext(email, "Email Service", "SendGrid")
    System_Ext(pay, "Payment Gateway", "Stripe")
    SystemDb(db, "Database", "PostgreSQL")

    Rel(user, app, "Uses", "HTTPS")
    Rel(app, email, "Sends emails", "API")
    Rel(app, pay, "Processes payments", "API")
    Rel(app, db, "Reads/Writes", "SQL")
```

### 6. Class — Arquitectura de código

```mermaid
classDiagram
    class BaseService {
        <<abstract>>
        +validate(input) bool
        +execute(input) Result
        #log(message) void
    }
    class UserService {
        +createUser(data) User
        +getUser(id) User
    }
    class OrderService {
        +placeOrder(items) Order
        +cancelOrder(id) void
    }
    BaseService <|-- UserService
    BaseService <|-- OrderService
    UserService --> OrderService: uses
```

## Reglas Universales

1. **Legibilidad**: Si no se entiende en 10 segundos, es demasiado complejo
2. **Precisión**: Cada flecha y nodo debe representar algo real del sistema
3. **Consistencia**: Mismos colores y estilos en todos los diagramas del proyecto
4. **Verificabilidad**: Si dice "A llama a B", debe existir esa llamada en el código
5. **No decorativos**: Cada diagrama responde una pregunta concreta
6. **Embebido**: Los diagramas van dentro del bloque ` ```mermaid ``` ` en el Markdown

## Anti-Patrones

1. **Diagrama-galaxia**: 50 nodos ilegibles. Max 15 nodos, dividir si más.
2. **Decorativo**: Bonito pero no dice nada útil. Cada diagrama responde una pregunta.
3. **Desactualizado**: Mejor no tener diagrama que tener uno mentiroso.
4. **Flowchart para todo**: Elegir el tipo correcto según la tabla de selección.
5. **Sin leyenda de colores**: Si usas colores semánticos, incluir qué significan.
6. **Nodos sin label claro**: Cada nodo/participante debe tener nombre descriptivo.

## Checklist

- [ ] Tipo de diagrama correcto para el propósito (ver tabla de selección)
- [ ] Max 15 nodos / 6 participantes (dividir si más)
- [ ] Colores semánticos consistentes
- [ ] Verificable contra código/arquitectura real
- [ ] Responde una pregunta concreta
- [ ] Embebido correctamente en el Markdown del documento AIBO
- [ ] Sintaxis Mermaid válida (sin caracteres especiales sin escapar)
