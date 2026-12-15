# Smart RTO Intelligence - System Architecture

## 1. Purpose and Scope

This document defines the technical architecture for the Smart RTO Intelligence hackathon prototype. The platform predicts shipment-level RTO risk, identifies operational anomalies and capacity constraints, and presents human-reviewable recommendations for last-mile logistics operations.

The system is a monorepo containing a Next.js frontend, a Node.js/Express API, a Python/FastAPI ML service, MongoDB, shared TypeScript contracts and validation, synthetic data tooling, tests and documentation.

This prototype uses synthetic data. Architecture and feature descriptions must not imply that synthetic model results represent real-world delivery performance. Every synthetic dashboard or report must be visually and textually identified.

## 2. Architecture Principles

- The browser communicates only with the Node.js API.
- Node.js is the only application component that directly accesses MongoDB.
- Node.js is the only application component that calls the internal FastAPI ML service.
- FastAPI is not publicly exposed to browsers or untrusted networks.
- Shared TypeScript types and validation contracts are maintained centrally.
- Credentials and environment-specific configuration are never committed.
- Shipment event history is append-only.
- The original delivery-center assignment is never overwritten.
- ML output is advisory; a human review is required for consequential operational actions.
- Synthetic scenario labels and ground truth are excluded from prediction features.

## 3. High-Level Architecture

```mermaid
flowchart LR
    U[Operations User] --> W[Next.js Web Application]
    W -->|HTTPS REST /api/v1| N[Node.js Express API]
    N -->|Mongoose| M[(MongoDB)]
    N -->|Internal HTTP| P[FastAPI ML Service]
    P -->|Model and feature files| D[Training artifacts / datasets]
    S[Synthetic Data and QA Tools] --> M
    S -. scenario validation .-> N
```

The frontend is presentation and interaction logic. The Node.js API is the authentication boundary, business-rule owner and database gateway. The FastAPI service is an inference and analytics boundary owned by the ML component. MongoDB persists operational, identity, assessment, alert and audit data.

Synthetic data generation is a controlled support process. It may seed MongoDB only through approved scripts and must remain clearly labelled.

## 4. Trust Boundaries

| Boundary | Trusted system | Untrusted or restricted side | Required control |
|---|---|---|---|
| Browser to API | Node.js API | Browser and network | HTTPS, JWT validation, authorization, request validation and CSRF review where applicable |
| API to MongoDB | Node.js API | Database credentials and data store | Least-privilege credentials, server-side-only access and parameter-safe Mongoose operations |
| API to ML | Node.js API | Internal ML network endpoint | Network isolation, timeout, health checks and degraded-mode handling |
| ML to data | FastAPI service | Training artifacts and datasets | Versioned artifacts, synthetic labels, leakage prevention and separate splits |
| Users to actions | Authenticated API user | Any model-derived recommendation | RBAC, human approval and append-only audit history |

No service should cross a trust boundary merely for convenience. The browser must not receive MongoDB credentials or ML endpoints.

## 5. Monorepo Structure

| Path | Responsibility |
|---|---|
| `apps/web/` | Frontend pages, components, API clients and dashboard visualization |
| `services/api/` | Express application, authentication, middleware, modular logistics APIs and Mongoose data access |
| `services/ml-service/` | FastAPI endpoints, features, prediction, anomaly detection, forecasting and training |
| `packages/shared-types/` | Shared TypeScript contracts approved by Member 1 |
| `packages/validation/` | Shared validation contracts and rules |
| `scripts/` | Synthetic data generation, controlled seeding and explicit demo reset |
| `tests/e2e/` | Cross-service end-to-end and scenario workflows |
| `docs/` | Architecture, API, database, ML and testing documentation |

Member ownership boundaries in [README.md](/C:/Users/HP/SMART-RTO-INTELLIGENCE/README.md) remain authoritative. Shared interfaces require coordination before modification.

## 6. Component Responsibilities

### 6.1 Next.js Frontend

The frontend provides:

- Authentication and role-aware navigation
- Shipment and timeline views
- RTO risk dashboards
- Center, rider, pincode and DC-integrity views
- Attempt/NDR review interfaces
- Alert and action review
- Reports and synthetic demo controls
- Loading, empty, permission-denied and error states

The frontend sends REST requests to the Node.js API using the `/api/v1/` base path. It must not:

- Connect directly to MongoDB
- Call the FastAPI ML service
- Store database credentials or ML secrets
- Present synthetic or demo data as real-world data
- Convert model output into an automatic operational action

### 6.2 Node.js API

The Node.js/Express API owns:

- Authentication and authorization
- Request parsing and validation
- Business workflows and logistics rules
- MongoDB access through Mongoose
- Pagination, filtering and analytics
- ML request orchestration
- Alert creation and action approval
- Audit-event creation
- Centralized error handling and logging

The API should use feature modules for shipment, delivery-center, rider, serviceability, attempts/NDR, alerts, actions and analytics. Cross-cutting concerns belong in centralized configuration and middleware.

### 6.3 FastAPI ML Service

The FastAPI service owns:

- RTO probability inference
- Batch prediction
- Anomaly detection
- Capacity forecasting
- Model metadata
- Health and readiness reporting
- Prediction and model version information

The ML service does not own MongoDB access and must not create operational actions. Training code remains separate from inference code. Required endpoints are:

- `POST /predict/rto`
- `POST /predict/batch`
- `POST /detect/anomalies`
- `POST /forecast/capacity`
- `GET /health`
- `GET /model/info`

## 7. Database Access Flow

```mermaid
flowchart TD
    F[Frontend] -->|REST request| API[Node.js API]
    API --> A[Authentication and RBAC middleware]
    A --> V[Validation middleware]
    V --> M[Feature module or service]
    M --> R[Mongoose model and repository]
    R --> DB[(MongoDB)]
    DB --> R
    R --> M
    M --> API
    API --> F
```

MongoDB access follows this data path only:

```text
Frontend -> Node.js API -> Node.js feature module -> Mongoose model -> MongoDB
```

Initial collections include `users`, `shipments`, `shipment_events`, `delivery_centers`, `riders`, `rider_assignments`, `serviceability`, `risk_assessments`, `alerts`, `actions`, `audit_logs` and `simulation_runs`.

Database rules include:

- The original DC remains separate and immutable.
- The current DC and transfer destination are represented separately.
- Every DC transfer corresponds to a shipment event.
- Shipment events are append-only and are never used to simplify implementation by destructive rewriting.
- Risk assessments retain model name, model version and assessment timestamp.
- Alerts are records requiring investigation, not findings of misconduct.
- Actions retain approval, approver, status, timestamp and outcome.
- Sensitive values are protected and indexes are added for frequent queries.
- Destructive demo reset requires explicit human approval.

MongoDB may be replaced or enlarged only through coordinated schema and migration decisions.

## 8. Authentication and Authorization

### 8.1 JWT Authentication

Authentication will use short-lived JWT access tokens and securely handled refresh tokens.

Recommended security review decisions:

- Access and refresh tokens are generated by the Node.js API.
- Access tokens contain only the required subject, role and token metadata.
- Access tokens have a short lifetime and are validated for signature, issuer, audience and expiration.
- Refresh tokens are not stored in browser local storage.
- Prefer an HTTP-only, Secure, SameSite cookie for refresh-token storage.
- Refresh-token secrets and signing keys come from environment variables.
- Refresh tokens are random, revocable server-side records or opaque identifiers, not reusable JWT values.
- Rotation replaces a refresh token on every successful refresh.
- Reuse of a previously consumed refresh token invalidates the corresponding session and is audited.
- Logout revokes the active refresh-token session.
- Token rotation and revocation data is stored and rate-limited.

The frontend must use HTTPS and must never expose signing keys, refresh-token secrets or database credentials.

### 8.2 Role-Based Access Control

Roles are application policy and must be checked on the Node.js server for every protected endpoint. A role alone is not sufficient for every operation; authorization must also consider tenant, center, ownership and record sensitivity where applicable.

Middleware is responsible for:

- Authentication header or secure-cookie extraction
- Access-token validation
- Request user population
- Role and resource authorization
- Audit identity propagation

Planned role categories should remain extensible rather than hard-coded throughout feature modules. Permission definitions must be centralized.

## 9. REST API Design

All public application endpoints use the versioned base path:

```text
/api/v1/
```

The frontend is the only browser-facing API client. Direct access to FastAPI is prohibited.

API conventions:

- REST resources and HTTP verbs
- JSON request and response bodies
- Shared request and response types
- Server-side validation for every mutation
- Pagination for collection endpoints
- Search and filtering parameters with allowlists
- Consistent identifiers and timestamps
- Centralized error envelopes
- Correlation identifiers for cross-service tracing

Typical request flow:

```mermaid
sequenceDiagram
    participant Browser
    participant API as Node.js API
    participant Auth as Auth/RBAC
    participant Mongo as MongoDB
    participant ML as FastAPI ML

    Browser->>API: HTTPS /api/v1/resource
    API->>Auth: Validate access token and authorization
    Auth-->>API: Authenticated principal
    API->>Mongo: Read or write operation
    Mongo-->>API: Data
    API-->>Browser: JSON success or structured error

    Browser->>API: Prediction or assessment request
    API->>ML: Authorized internal request
    alt ML available
        ML-->>API: Prediction and model metadata
        API->>Mongo: Store risk assessment and audit metadata
        API-->>Browser: Risk result or unavailable elements
    else ML unavailable
        ML-->>API: Timeout or service error
        API-->>Browser: Core operation success with prediction unavailable
    end
```

Node.js owns the ML API contract and must translate, validate and normalize FastAPI responses before returning them to the browser.

## 10. ML Prediction and Anomaly Flow

### 10.1 RTO Prediction

```mermaid
flowchart LR
    E[Shipment, center, rider and time context] --> Q[Node.js feature request]
    Q --> G[Backend-owned data retrieval]
    G --> F[Feature package]
    F --> M[FastAPI prediction endpoint]
    M --> R[Probability, score, category and factors]
    R --> V[Response validation]
    V --> DB[(MongoDB risk assessment)]
    V --> UI[Frontend risk display]
```

Possible inputs include payment mode, order-value band, pincode, shipment age, previous attempts, transfer count, center workload, rider workload and time remaining to delivery promise.

The ML response must include:

- Risk probability
- Risk score
- Risk category
- Model name
- Model version
- Assessment timestamp
- Contributing factors
- Data-quality warnings

The model name and version must be persisted with each assessment. Synthetic origin must be labelled in UI and report output.

### 10.2 Batch, Anomaly and Capacity Processing

- Batch prediction is orchestrated by Node.js and validated before storage.
- Anomaly detection identifies repeated transfers, missing receiving evidence, unusual transfer patterns, non-serviceable destinations, dwell-time issues, repeated NDR patterns and workload anomalies.
- Capacity forecasting evaluates incoming volume, rider capacity, shortage risk and backlog.
- Anomaly alerts are review signals requiring evidence and human investigation.
- Missing evidence is not the same as negative evidence.
- GPS absence alone is not proof of a fake attempt.

### 10.3 Degraded ML Behavior

If FastAPI is unavailable or times out:

- Core shipment operations continue normally.
- Existing shipment data remains accessible.
- Prediction status is explicitly reported as `unavailable`.
- The API records or returns a model status and reason without exposing internal details.
- No risk category is fabricated for a failed assessment.
- The frontend displays an unavailable state rather than zero, low or normal risk.
- ML retries must be bounded and must not block core database transactions.

## 11. Security and Data Privacy

Security controls include:

- HTTPS in deployed environments
- JWT signature, issuer, audience and expiration validation
- Short-lived access tokens and secure refresh-token handling
- Environment-only secrets
- Least-privilege database and service credentials
- Server-side authorization
- Input validation and output encoding
- Secure dependency updates
- Internal ML and database network isolation
- Structured logs with secrets, tokens and personal values redacted
- Minimal collection of personal information
- No customer phone numbers or sensitive details in public logs
- Synthetic or properly authorized data only

Consequential operational controls include:

- No automatic shipment cancellation from a model score
- No disciplinary or employment action from model output
- No automatic rider, staff or center assignment change
- No automatic classification of misconduct
- Human approval before consequential actions
- Reason, approver, timestamp and outcome recorded in the action and audit history

## 12. Error Handling and Logging

The Node.js API uses centralized error middleware that maps operational, validation, authentication, authorization and integration errors to a consistent JSON error response.

Recommended response fields:

- `code`
- `message`
- Human-safe `details` or field errors
- `requestId`
- HTTP status

Operational rules:

- Validation failures return `400` or `422`-style responses and do not write partial state.
- Authentication failures return `401`.
- Authorization failures return `403`.
- Missing resources return `404`.
- ML availability failures return service status and do not fail core operations.
- Internal failures do not expose stack traces or credentials.
- Retryable failures use bounded retries and service-specific timeout handling.

Logging should be structured and include:

- Timestamp
- Request or correlation ID
- Authenticated principal ID
- HTTP route and status
- Service and component name
- Model name and version for ML events
- Data-quality or availability status
- Error code

Audit history must include authentication-sensitive events, DC transfers, shipment corrections, alert assignments, recommendations, approvals, rejections and action outcomes.

## 13. Deployment Architecture

The local prototype can use Docker Compose to run:

- Next.js
- Node.js/Express
- FastAPI
- MongoDB

```mermaid
flowchart TB
    subgraph PublicZone[Public-facing zone]
        W[Next.js]
        LB[Reverse proxy or gateway]
    end

    subgraph AppZone[Application zone]
        N[Node.js /api/v1]
        P[FastAPI ML - internal]
    end

    subgraph DataZone[Data zone]
        M[(MongoDB)]
    end

    U[User] --> LB
    LB --> W
    LB -->|REST| N
    W -. no direct ML or database access .-> P
    N --> P
    N --> M
```

Deployment requirements:

- Run the ML service on an internal network.
- Do not publish ML ports to the public browser-facing gateway.
- Keep MongoDB private and restrict Node.js network access.
- Supply credentials through environment variables or a secret provider.
- Include `.env.example` with names only, never values or credentials.
- Configure health checks for web, API and MongoDB.
- Configure FastAPI `/health` and `/model/info` as internal diagnostics.
- Scale stateless web and API containers independently where infrastructure permits.
- Keep model artifacts versioned and traceable.

The Docker Compose setup is intended for local development and the hackathon demonstration. Production hardening requires infrastructure-specific decisions for TLS, secret management, persistence, backups and monitoring.

## 14. Architecture Decisions and Trade-offs

| Decision | Benefit | Trade-off |
|---|---|---|
| REST with `/api/v1/` | Familiar contract, easy browser integration and testability | No streaming or event-driven optimization |
| Node.js as database owner | Centralized data rules and authorization | Backend becomes an integration bottleneck |
| FastAPI as internal ML service | Separates Python tooling from Node.js | Adds network and deployment complexity |
| MongoDB/Mongoose | Flexible document model for evolving prototype | Requires careful indexing and schema coordination |
| Modular monolith API | Fast development and simpler deployment | Feature boundaries depend on team discipline |
| Centralized JWT middleware | Consistent authentication and RBAC | Token lifecycle and revocation require careful implementation |
| Refresh-token rotation | Limits replay risk | More state and session-management complexity |
| Synchronous Node.js-to-ML calls | Straightforward prototype workflow | Availability and latency affect assessment requests |
| Append-only events | Preserves shipment and transfer history | Storage and querying require deliberate indexing |
| Human-reviewed AI actions | Reduces unsafe automation | Requires UI, workflow and approval implementation |

Synchronous ML calls are acceptable for the prototype and must have strict timeouts and degraded-mode behavior. A queue or event-driven architecture may be introduced later if asynchronous assessments or batch workloads become necessary.

## 15. Data and ML Safety

Synthetic data must be clearly tagged in storage and presentation. The synthetic generator must not leak scenario labels or ground truth into model features.

Training datasets must use:

- Time-based splits where applicable
- Separate training, validation and test data
- Explicit leakage prevention
- Model version records
- Honest precision, recall, F1, PR-AUC, ROC-AUC, calibration and false-positive metrics

Synthetic model performance must not be described as real-world performance.

## 16. Cross-Member Coordination

Architecture changes require coordination when they affect:

- Shared TypeScript contracts
- Validation contracts
- MongoDB schemas
- API endpoints or response fields
- Authentication or RBAC
- ML service request/response models
- Synthetic data fixtures
- Root configuration or deployment

Member 1 coordinates shared contracts and integration. Member 3 owns logistics modules and database models. Member 4 owns ML implementation. Member 5 owns synthetic data and testing. Member 2 owns frontend behavior and presentation.

## 17. Phase Alignment

The architecture supports the approved development phases:

1. Phase 0 establishes structure and contracts.
2. Phase 1 establishes schemas, synthetic data and seeding.
3. Phase 2 establishes authentication and core application APIs.
4. Phase 3 establishes operational intelligence.
5. Phase 4 establishes ML predictions and anomaly detection.
6. Phase 5 establishes alerts and reviewed actions.
7. Phase 6 establishes assistant and reporting features.
8. Phase 7 establishes testing and deployment.
