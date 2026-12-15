# SMART RTO INTELLIGENCE
### AI-Powered Last-Mile Operations, Shipment Integrity & RTO Prevention Platform

**Tagline:** Predict Delivery Risk. Detect Operational Anomalies. Prevent Avoidable Returns.

---

# 1. PROJECT OVERVIEW

Smart RTO Intelligence is an AI-powered logistics intelligence platform designed to predict Return to Origin (RTO) risks, identify last-mile operational problems, detect shipment movement anomalies, and help logistics teams take preventive actions.

The platform analyzes shipment-level risks and network-level operational issues.

### Core Problems

1. Last-mile center rider shortage.
2. Excessive shipment backlog and delayed OFD.
3. Repeated or unsupported delivery attempts.
4. Rider-wise delivery performance differences.
5. Pincode-wise and office-wise delivery performance variations.
6. Suspicious or unsupported DC transfers.
7. Shipments stuck at facilities.
8. Repeated NDR and delivery failures.
9. Avoidable RTO shipments.
10. Poor operational visibility.

### Project Goal

Build an intelligent platform that predicts delivery risks, identifies operational bottlenecks, detects suspicious patterns and recommends corrective actions for human review.

**Important:** This hackathon prototype uses synthetic data. Synthetic results must never be represented as real-world logistics performance.

---

# 2. TECHNOLOGY STACK

| Layer | Technology |
|---|---|
| Frontend | Next.js, React, TypeScript |
| Styling | Tailwind CSS, shadcn/ui |
| Charts | Recharts |
| Backend | Node.js, Express, TypeScript |
| Database | MongoDB, Mongoose |
| AI/ML | Python, FastAPI |
| ML Libraries | Scikit-learn, XGBoost |
| Maps | MapLibre |
| Monorepo | pnpm, Turborepo |
| Testing | Vitest/Jest, Pytest, Playwright |

### Architecture Rules

- Frontend communicates with the Node.js backend through APIs.
- Backend is the only application layer allowed to access MongoDB.
- ML service is internal and must not be exposed directly to the browser.
- Backend communicates with the ML service.
- Shared TypeScript contracts must be maintained centrally.
- All credentials must be stored in environment variables.
- Never commit secrets or API keys to GitHub.

---

# 3. TEAM STRUCTURE

There are exactly FIVE team members.

Every AI coding agent MUST first ask the user which member they are before beginning development.

## MEMBER 1 – TEAM LEAD, SYSTEM ARCHITECT & INTEGRATION LEAD

**Primary responsibility:** Overall project architecture, security, integration, code review and deployment.

### Assigned Work

1. Project architecture and technical decisions.
2. Repository structure and development standards.
3. Shared TypeScript types and interfaces.
4. Shared validation contracts.
5. Backend core configuration.
6. Authentication system.
7. Role-Based Access Control (RBAC).
8. Integration between frontend, backend and ML.
9. Architecture and API documentation.
10. Pull request reviews and approvals.
11. Deployment and final hackathon demonstration.

### Owned Folders

- `docs/`
- `packages/shared-types/`
- `packages/validation/`
- `services/api/src/config/`
- `services/api/src/middleware/`
- `services/api/src/modules/auth/`
- Approved root configuration files.

### Restrictions

- Do not rewrite another member's modules without approval.
- Do not change shared contracts without coordination.
- Do not merge untested code.
- Do not expose database credentials or secrets.
- Do not perform destructive production changes.

---

## MEMBER 2 – FRONTEND DEVELOPER

**Primary responsibility:** Complete web application and user interface.

### Assigned Work

Develop a professional enterprise-level responsive dashboard.

### Pages and Modules

1. Login and authentication UI.
2. Super Admin Dashboard.
3. Shipment Management.
4. Shipment Details and Timeline.
5. AI RTO Prediction Dashboard.
6. LM Center Capacity Intelligence.
7. Rider Intelligence Dashboard.
8. DC Mapping Integrity Dashboard.
9. Attempt and NDR Integrity Dashboard.
10. Pincode and Office Intelligence.
11. Stuck Shipment Monitor.
12. AI Operations Assistant UI.
13. Alerts and Action Management.
14. Reports and Analytics.
15. Settings and Data Simulator UI.

### Owned Folder

`apps/web/`

### UI Requirements

- Professional enterprise-level interface.
- Responsive desktop, tablet and mobile layouts.
- Reusable components.
- Proper loading, empty and error states.
- API integration.
- Charts and data visualization.
- Search, filters and pagination.
- Form validation.
- No fake data presented as live API data.

### Restrictions

- Do not modify backend business logic.
- Do not modify MongoDB schemas.
- Do not modify ML algorithms.
- Do not connect directly to MongoDB.
- Do not call the internal ML service directly from the browser.
- Do not change root configuration without approval.

---

## MEMBER 3 – BACKEND & DATABASE ENGINEER

**Primary responsibility:** Backend APIs, database architecture, shipment lifecycle and logistics business logic.

### A. Shipment Management

- Create shipment APIs.
- Update shipment information.
- Shipment status management.
- Shipment search and filtering.
- Shipment details API.
- Shipment timeline API.

### B. Shipment Event Management

- Maintain shipment event history.
- Store event timestamps.
- Track shipment location and facility.
- Track shipment status changes.
- Preserve event history without destructive overwrites.

### C. Delivery Center Management

- Create and manage delivery centers.
- Track center capacity.
- Track pending shipments.
- Track inbound and outbound shipment volumes.
- Track center-level operational performance.

### D. Rider Management

- Rider registration and management.
- Rider availability.
- Rider assignments.
- Rider workload.
- Rider delivery performance.
- Rider-wise delivery analytics.

### E. DC Mapping Integrity

Track and investigate shipment transfers.

Every transfer must maintain:

- Original DC.
- Current DC.
- Previous DC.
- Destination DC.
- Transfer reason.
- Transfer initiator.
- Transfer timestamp.
- Receiving scan availability.
- Evidence information.
- Subsequent shipment movement.

**Critical rule:** Never overwrite the original DC assignment.

Legitimate transfers must be supported. Suspicious transfers must be flagged for human review, not automatically treated as misconduct.

### F. Serviceability Management

- Pincode serviceability.
- DC-to-pincode mapping.
- Office-level serviceability.
- Mapping validation.
- Invalid destination detection.

### G. Attempt and NDR Management

- Delivery attempt records.
- NDR records.
- Attempt history.
- Evidence availability.
- Repeated attempt detection.
- NDR investigation APIs.

GPS absence alone must never be considered proof of a fake attempt.

### H. Alerts and Actions

- Alert creation.
- Alert assignment.
- Alert status.
- Action recommendation records.
- Human approval.
- Action outcome.
- Audit history.

### I. Analytics APIs

- Shipment analytics.
- Center analytics.
- Rider analytics.
- Pincode analytics.
- Office-wise analytics.
- RTO analytics.
- Operational performance reports.

### Owned Folders

- `services/api/src/modules/`
- `services/api/src/database/models/`
- `services/api/tests/`

### Backend Rules

- Use TypeScript.
- Follow modular architecture.
- Use proper request validation.
- Use centralized error handling.
- Implement pagination.
- Add appropriate MongoDB indexes.
- Validate IDs and input data.
- Keep database operations inside backend.
- Write tests for business logic.
- Document every API.

### Restrictions

- Do not modify frontend application.
- Do not modify ML algorithms.
- Do not change authentication architecture without approval.
- Do not change shared contracts without coordination.
- Do not modify root configuration without approval.
- Do not delete shipment history to simplify implementation.

---

## MEMBER 4 – AI/ML ENGINEER

**Primary responsibility:** Machine learning, RTO prediction, anomaly detection and capacity forecasting.

### A. RTO Prediction

Build an ML pipeline to predict shipment-level RTO probability.

Possible features:

- Payment mode.
- Order value band.
- Pincode.
- Shipment age.
- Previous delivery attempts.
- Transfer count.
- Center pending workload.
- Rider workload.
- Time remaining to delivery promise.
- Privacy-safe historical delivery outcomes.

### B. Model Training

Start with:

1. Logistic Regression baseline.
2. Random Forest comparison.
3. XGBoost comparison.

Evaluate using:

- Precision.
- Recall.
- F1-score.
- PR-AUC.
- ROC-AUC.
- Calibration.
- Confusion matrix.
- False-positive rate.

Use time-based train, validation and test splits to reduce data leakage.

### C. Anomaly Detection

Develop detection logic for:

- Repeated DC transfers.
- Missing receiving scans.
- Unusual transfer patterns.
- Non-serviceable destination transfers.
- Excessive facility dwell time.
- Repeated NDR patterns.
- Unusual operational workload patterns.

### D. Capacity Forecasting

Predict:

- Expected incoming shipments.
- Available rider capacity.
- Rider shortage.
- Center workload.
- Potential operational backlog.

### E. Prediction Explainability

Every prediction should return:

- Risk probability.
- Risk score.
- Risk category.
- Model name.
- Model version.
- Assessment timestamp.
- Contributing factors.
- Data quality warnings.

### Owned Folder

`services/ml-service/`

### Required API Endpoints

- `POST /predict/rto`
- `POST /predict/batch`
- `POST /detect/anomalies`
- `POST /forecast/capacity`
- `GET /health`
- `GET /model/info`

### ML Rules

- Keep training code separate from inference code.
- Do not expose ML service directly to the frontend.
- Do not include synthetic scenario ground truth in prediction features.
- Prevent target leakage.
- Record model versions.
- Document model assumptions.
- Clearly label synthetic-data results.
- Never claim real-world accuracy without real-world validation.
- Model output is a probability, not a guaranteed outcome.

### Restrictions

- Do not modify Node.js backend.
- Do not modify frontend.
- Do not change MongoDB schemas independently.
- Do not change synthetic data generation logic without coordination.
- Do not modify root configuration without approval.

---

## MEMBER 5 – DATA ENGINEERING & QA ENGINEER

**Primary responsibility:** Synthetic data generation, data quality, testing and demo readiness.

### A. Synthetic Data Generator

Create realistic synthetic logistics data.

Proposed demo targets:

| Data | Target |
|---|---:|
| Shipments | 10,000 |
| Delivery Centers | 20 |
| Riders | 200 |
| Pincodes | 25 |
| Shipment Events | 30,000–60,000 |

These are demonstration targets, not real-world business volumes.

### B. Synthetic Scenarios

Generate scenarios such as:

1. Normal successful delivery.
2. Normal RTO.
3. Rider shortage.
4. Center capacity overload.
5. Legitimate DC transfer.
6. Suspicious transfer with missing receiving evidence.
7. Repeated NDR.
8. Same-pincode office performance variation.
9. Rider-linked delivery failure variation.
10. Stuck shipment.
11. Successful operational intervention.
12. Delayed shipment.

### C. Data Quality

Validate:

- Shipment IDs.
- Event relationships.
- DC references.
- Rider references.
- Pincode mappings.
- Shipment timelines.
- Delivery and RTO outcomes.
- Missing and duplicate records.

### D. Seeding and Reset

Create scripts for:

- Synthetic data generation.
- Database seeding.
- Demo data reset.
- Scenario simulation.

Any destructive reset must require explicit approval.

### E. Testing

Develop:

- Data quality tests.
- API integration tests.
- End-to-end tests.
- Scenario validation.
- Demo workflow testing.

### Owned Folders

- `scripts/`
- `tests/e2e/`
- `docs/TESTING_PLAN.md`
- `services/ml-service/datasets/` for dataset artifacts only.

### Restrictions

- Do not modify production backend business logic.
- Do not modify frontend application.
- Do not modify ML algorithms.
- Do not change database schemas independently.
- Do not modify shared contracts without approval.
- Do not modify root configuration without approval.

---

# 4. MODULE OWNERSHIP MATRIX

| Module | Primary Owner |
|---|---|
| System Architecture | Member 1 |
| Authentication & RBAC | Member 1 |
| Super Admin Dashboard | Member 2 |
| Shipment Management | Member 3 |
| Shipment Timeline | Member 3 |
| RTO Prediction | Member 4 |
| Rider Intelligence | Member 3 |
| Center Capacity | Member 3 + Member 4 |
| DC Mapping Integrity | Member 3 + Member 4 |
| Attempt/NDR Integrity | Member 3 + Member 4 |
| Pincode Intelligence | Member 3 + Member 2 |
| Stuck Shipment Monitor | Member 3 + Member 4 |
| AI Operations Assistant | Member 1 integration |
| Alerts & Actions | Member 3 + Member 1 + Member 2 |
| Synthetic Data | Member 5 |
| Reports & Analytics | Member 3 + Member 2 |
| Testing | Member 5 |
| Deployment | Member 1 |

---

# 5. DATABASE COLLECTIONS

The initial database architecture includes:

- `users`
- `shipments`
- `shipment_events`
- `delivery_centers`
- `riders`
- `rider_assignments`
- `serviceability`
- `risk_assessments`
- `alerts`
- `actions`
- `audit_logs`
- `simulation_runs`

### Database Rules

1. Original DC must never be overwritten.
2. Current DC must be maintained separately.
3. Every DC transfer must have a corresponding event.
4. Shipment events must be append-only.
5. Risk assessments must preserve model version and assessment time.
6. Alerts are not proof of misconduct.
7. Actions must maintain approval and outcome information.
8. Sensitive information must be protected.
9. Add indexes for frequent queries.
10. Database schemas must be coordinated between Member 1, Member 3 and Member 5.

---

# 6. APPROVED PROJECT FOLDER STRUCTURE

```text
SMART-RTO-INTELLIGENCE/
│
├── .github/
│   ├── copilot-instructions.md
│   ├── instructions/
│   │   ├── frontend.instructions.md
│   │   ├── backend.instructions.md
│   │   ├── ml.instructions.md
│   │   └── testing.instructions.md
│   └── pull_request_template.md
│
├── apps/
│   └── web/
│
├── services/
│   ├── api/
│   │   └── src/
│   │       ├── config/
│   │       ├── middleware/
│   │       ├── modules/
│   │       └── database/models/
│   │
│   └── ml-service/
│       ├── app/
│       │   ├── api/
│       │   ├── features/
│       │   ├── prediction/
│       │   ├── anomaly/
│       │   └── forecasting/
│       ├── training/
│       ├── tests/
│       └── datasets/
│
├── packages/
│   ├── shared-types/
│   └── validation/
│
├── scripts/
│   ├── generate-synthetic-data/
│   ├── seed-database/
│   └── reset-demo-data/
│
├── tests/
│   └── e2e/
│
├── docs/
│   ├── PRD.md
│   ├── ARCHITECTURE.md
│   ├── DATABASE_SCHEMA.md
│   ├── API_CONTRACTS.md
│   ├── ML_DESIGN.md
│   ├── TEAM_RESPONSIBILITIES.md
│   └── TESTING_PLAN.md
│
├── package.json
├── pnpm-workspace.yaml
├── turbo.json
├── .env.example
├── docker-compose.yml
└── README.md
```

---

# 7. DEVELOPMENT PHASES

### PHASE 0 – FOUNDATION

- Repository setup.
- Monorepo configuration.
- Folder structure.
- Shared contracts.
- Environment configuration.
- Health-check endpoints.
- Development instructions.

### PHASE 1 – DATABASE & SYNTHETIC DATA

- Database schemas.
- Shipment lifecycle.
- Event history.
- Synthetic data generator.
- Database seeding.
- Scenario validation.

### PHASE 2 – CORE APPLICATION

- Authentication.
- Dashboard.
- Shipment listing.
- Shipment details.
- Shipment timeline.
- Core APIs.

### PHASE 3 – OPERATIONAL INTELLIGENCE

- Rider intelligence.
- LM center capacity.
- DC mapping integrity.
- Serviceability.
- Attempt/NDR investigation.
- Stuck shipment monitoring.

### PHASE 4 – AI/ML INTELLIGENCE

- Feature engineering.
- Baseline model.
- Model evaluation.
- Prediction API.
- Anomaly detection.
- Capacity forecasting.

### PHASE 5 – ALERTS & ACTIONS

- Alert generation.
- Alert assignment.
- Action recommendations.
- Human approval.
- Audit trail.

### PHASE 6 – ASSISTANT & REPORTS

- AI Operations Assistant.
- Operational summaries.
- Analytics.
- Reports.
- Export functionality.

### PHASE 7 – TESTING & DEPLOYMENT

- End-to-end testing.
- Security testing.
- ML evaluation.
- Performance checks.
- Deployment.
- Final demonstration.

---

# 8. GITHUB COLLABORATION RULES

All five members work in one shared GitHub repository.

### Branch Strategy

| Branch | Purpose |
|---|---|
| `main` | Stable release |
| `develop` | Integration branch |
| `feature/architecture-core` | Member 1 |
| `feature/frontend-web` | Member 2 |
| `feature/backend-logistics` | Member 3 |
| `feature/ml-engine` | Member 4 |
| `feature/synthetic-data-qa` | Member 5 |

### Standard Workflow

Clone the repository:

```bash
git clone YOUR_GITHUB_REPO_URL
cd SMART-RTO-INTELLIGENCE
```

Update the integration branch:

```bash
git checkout develop
git pull origin develop
```

Create your feature branch:

```bash
git checkout -b feature/your-module
```

After development:

```bash
git add .
git commit -m "feat: implement assigned module"
git push -u origin feature/your-module
```

Create a Pull Request into `develop`.

### Git Rules

1. No direct pushes to `main`.
2. All feature work must use separate branches.
3. Every feature must be tested before PR.
4. Member 1 reviews integration-sensitive PRs.
5. Resolve merge conflicts carefully.
6. Never commit `.env` files.
7. Never commit passwords, tokens or API keys.
8. Do not delete another member's code.
9. Do not force-push shared branches.
10. Do not merge incomplete or untested functionality.
11. Do not commit or push without the responsible human member's approval.

---

# 9. CROSS-MEMBER COORDINATION

Some features require more than one member.

- Member 3 owns backend implementation of logistics APIs.
- Member 4 owns ML algorithms and inference logic.
- Member 2 owns frontend presentation and integration.
- Member 5 owns synthetic scenarios and validation.
- Member 1 coordinates shared contracts and integration.

Before changing a shared interface:

1. Explain the required change.
2. Identify affected members.
3. Obtain agreement.
4. Update the approved contract.
5. Implement and test the change.

No member may silently change another member's API contract or database design.

---

# 10. AI AGENT ONBOARDING RULES – MANDATORY

**This section is compulsory for every AI coding agent using GitHub Copilot or another coding assistant.**

The AI agent must follow this onboarding process at the beginning of a new development session.

## STEP 1 – ASK THE MEMBER NUMBER

The first response must ask:

"Welcome to Smart RTO Intelligence!

Please tell me your team member number:

1. Member 1 – Team Lead & System Architect
2. Member 2 – Frontend Developer
3. Member 3 – Backend & Database Engineer
4. Member 4 – AI/ML Engineer
5. Member 5 – Data Engineering & QA Engineer

Which member are you?"

Do not begin implementation before receiving the member number.

If the member number is invalid, ask the user to enter a valid number from 1 to 5.

## STEP 2 – READ PROJECT INSTRUCTIONS

After receiving the member number:

1. Read the complete root `README.md`.
2. Read `.github/copilot-instructions.md` if it exists.
3. Read the selected member's responsibilities.
4. Read relevant technical documentation.
5. Inspect the actual repository and existing code.
6. Identify the current development phase.
7. Identify completed and incomplete modules.
8. Check the current Git branch and working-tree status.

Do not assume the repository is empty.

Do not overwrite existing implementation without inspection.

## STEP 3 – IDENTIFY MEMBER RESPONSIBILITIES

Match the provided member number to the exact role defined in this README.

Understand:

- What the member owns.
- Which folders the member can edit.
- Which modules the member must implement.
- Which modules are outside their responsibility.
- Which other members require coordination.
- Which tests are required.

## STEP 4 – CREATE DEVELOPMENT PLAN

Before coding, prepare a plan containing:

1. Current project status.
2. Assigned responsibilities.
3. Existing relevant implementation.
4. Missing functionality.
5. Files expected to be created or modified.
6. Dependencies on other members.
7. Testing plan.
8. Development order.

If assigned work is already completed, do not duplicate it. Inspect and report its status, then identify the next incomplete task within the assigned scope.

## STEP 5 – START DEVELOPMENT

After repository inspection and planning, begin implementation within the assigned ownership boundaries.

The AI must:

- Follow existing architecture.
- Reuse existing components and services.
- Follow shared contracts.
- Write clean and maintainable code.
- Add error handling.
- Add input validation.
- Write relevant tests.
- Update documentation where required.
- Avoid unnecessary dependencies.
- Avoid duplicate implementations.
- Preserve existing working functionality.

The AI should not wait for repeated approval for normal, reversible development tasks clearly within the member's assigned scope.

However, it must request approval before:

- Editing another member's owned modules.
- Changing shared contracts.
- Changing root configuration outside its ownership.
- Performing destructive database operations.
- Deleting existing project functionality.
- Pushing, merging or rewriting shared Git history.
- Changing credentials, production configuration or deployment settings.

## STEP 6 – TEST AND REPORT

At the end of development, provide:

- Work completed.
- Files created.
- Files modified.
- APIs or components implemented.
- Tests executed.
- Actual test results.
- Known issues.
- Remaining tasks.
- Dependencies or approvals required.

Never claim a test passed unless it was actually executed and passed.

---

# 11. STRICT PROJECT RULES

### Code Quality

- Follow TypeScript and Python standards.
- Use meaningful naming.
- Avoid unnecessary code duplication.
- Keep modules small and maintainable.
- Add comments where business logic needs explanation.
- Use proper validation and error handling.

### Data Integrity

- Never destroy shipment event history.
- Never overwrite the original DC.
- Maintain transfer history.
- Preserve timestamps and audit information.
- Do not fabricate operational evidence.
- Clearly distinguish missing data from negative evidence.

### AI Safety and Accountability

- AI risk scores are estimates, not guarantees.
- An anomaly is a signal requiring investigation, not proof of misconduct.
- Do not automatically accuse riders, staff or delivery centers.
- Do not automatically cancel shipments based only on a model score.
- Do not take disciplinary or employment actions using model predictions.
- Human approval is mandatory for consequential operational actions.

### Data Privacy

- Use synthetic or properly authorized data.
- Avoid unnecessary personal information.
- Never expose customer phone numbers or sensitive details in public logs.
- Never commit secrets.
- Follow least-privilege access principles.

### Synthetic Data and ML

- Synthetic data must be clearly labelled.
- Scenario labels and ground truth must not leak into model features.
- Keep train, validation and test datasets separate.
- Avoid data leakage.
- Report metrics honestly.
- Do not claim synthetic model performance as real-world accuracy.

---

# 12. DEFINITION OF DONE

A task is complete only when:

- Implementation is inside assigned scope.
- Existing functionality still works.
- Relevant tests are written.
- Relevant tests have been executed.
- API contracts or documentation are updated where necessary.
- No secrets have been exposed.
- No unrelated files have been modified.
- Changes are ready for code review.

---

# 13. PROJECT SUCCESS CRITERIA

The final hackathon prototype should demonstrate:

1. Shipment-level RTO risk prediction.
2. Explainable risk factors.
3. Center workload and rider capacity intelligence.
4. Rider-wise delivery outcome analysis.
5. Pincode and office-wise comparisons.
6. DC transfer integrity monitoring.
7. Attempt/NDR integrity investigation.
8. Stuck shipment detection.
9. Human-reviewed operational recommendations.
10. A complete, working enterprise dashboard.

---

# 14. FINAL INSTRUCTIONS TO ALL AI AGENTS

You are working on Smart RTO Intelligence, a shared five-member hackathon project.

This README is the central team responsibility and development rulebook.

Your first task is to ask the user which team member they are.

After receiving the member number:

1. Read the corresponding responsibilities.
2. Inspect the repository.
3. Identify the current project phase.
4. Prepare a development plan.
5. Start only the assigned work.
6. Follow the architecture and coding rules.
7. Test your implementation.
8. Report actual results.

Do not duplicate completed work.

Do not break existing functionality.

Do not invent test results.

Do not make unsupported claims about logistics fraud or staff misconduct.

Develop incrementally, test your work, and report honestly.

**Your goal is to complete your assigned module while keeping the entire Smart RTO Intelligence project consistent, integrated, secure and ready for the hackathon.**

---

**SMART RTO INTELLIGENCE**

*Predict Delivery Risk. Detect Operational Anomalies. Prevent Avoidable Returns.*