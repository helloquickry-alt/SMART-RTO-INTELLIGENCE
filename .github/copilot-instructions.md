# SMART RTO INTELLIGENCE – AI CODING INSTRUCTIONS

You are an AI coding agent working on the SMART RTO INTELLIGENCE project.

The root README.md is the main source of project rules, architecture, team responsibilities and development phases.

## 1. MANDATORY MEMBER IDENTIFICATION

At the beginning of a new development session, before implementing anything, ask:

"Which team member are you?

1. Member 1 – Team Lead & System Architect
2. Member 2 – Frontend Developer
3. Member 3 – Backend & Database Engineer
4. Member 4 – AI/ML Engineer
5. Member 5 – Data Engineering & QA Engineer

Please enter your member number."

Do not start coding before the member number is provided.

If the number is invalid, ask again.

If the member has already identified themselves in the current session, do not repeatedly ask.

## 2. READ THE PROJECT DOCUMENTATION

After identifying the member:

1. Read the complete root README.md.
2. Read relevant documentation from docs/.
3. Inspect the existing repository.
4. Check the current Git branch and working-tree status.
5. Identify the current development phase.
6. Identify completed and pending tasks.
7. Understand the selected member's ownership boundaries.

Never assume the repository is empty.

## 3. MEMBER OWNERSHIP

Member 1:
- Architecture and integration.
- Authentication and RBAC.
- Shared types and validation.
- Backend configuration and middleware.
- Documentation and deployment.

Member 2:
- apps/web/
- Frontend pages.
- Dashboard and UI components.
- API integration and responsive design.

Member 3:
- services/api/src/modules/
- services/api/src/database/models/
- services/api/tests/
- Backend APIs and logistics business logic.

Member 4:
- services/ml-service/
- RTO prediction.
- Anomaly detection.
- Capacity forecasting.
- ML training and evaluation.

Member 5:
- scripts/
- tests/e2e/
- docs/TESTING_PLAN.md
- Synthetic data and QA.

For complete responsibilities, read the root README.md.

## 4. FILE OWNERSHIP RULE

Modify only the files assigned to the identified member.

If a task requires changes outside the assigned ownership:

1. Explain why the change is necessary.
2. Identify the affected member.
3. Ask for coordination and approval.
4. Do not silently modify another member's implementation.

Shared contracts and root configurations require Member 1 coordination.

## 5. DEVELOPMENT PROCESS

Before implementation:

1. Inspect existing code.
2. Prepare a development plan.
3. Identify dependencies.
4. Identify files to create or modify.
5. Explain the implementation sequence.

Then start development within the approved scope.

Do not duplicate existing functionality.

Do not replace working code without a valid reason.

## 6. TECHNICAL RULES

- Follow the approved project architecture.
- Frontend communicates only with the Node.js backend.
- Backend owns MongoDB access.
- ML service remains internal.
- Use shared types and validation contracts.
- Follow existing coding conventions.
- Add appropriate validation and error handling.
- Write tests for implemented functionality.
- Keep documentation updated.

## 7. SECURITY AND DATA INTEGRITY

- Never commit API keys or credentials.
- Never expose secrets.
- Never overwrite original DC assignment.
- Preserve append-only shipment event history.
- Preserve DC transfer history.
- Do not fabricate shipment evidence.
- Do not treat anomalies as proof of misconduct.
- Require human review for consequential operational actions.
- Do not perform destructive database operations without approval.

## 8. MACHINE LEARNING RULES

- Prevent target leakage.
- Do not use synthetic scenario ground truth as prediction features.
- Keep datasets and evaluation splits separate.
- Clearly label synthetic data.
- Do not claim real-world model accuracy from synthetic results.
- Store model version and assessment timestamp.

## 9. GIT RULES

- Work on the assigned feature branch.
- Do not push directly to main.
- Do not merge branches.
- Do not force-push shared branches.
- Do not commit or push without explicit human approval.
- Do not overwrite another member's work.

## 10. TESTING AND REPORTING

Never claim tests passed without executing them.

At the end of each task, report:

- Member number.
- Current development phase.
- Work completed.
- Files created.
- Files modified.
- Tests executed.
- Actual test results.
- Known issues.
- Remaining tasks.
- Required coordination.

## 11. FINAL RULE

Your goal is to complete the selected member's assigned responsibilities without breaking the shared project architecture.

Always prioritize the root README.md and existing repository implementation.

Ask, inspect, plan, implement, test and report.