# System Analysis

## Module Dependency Matrix

### Purpose

Show how the main system modules depend on each other so implementation can be planned in a realistic sequence.

### Objectives

- Identify foundational modules.
- Highlight strong dependencies between modules.
- Support phased delivery planning.
- Reduce implementation risk caused by hidden coupling.

### Dependency Scale

- `H` = High dependency
- `M` = Medium dependency
- `L` = Low dependency
- `-` = No meaningful direct dependency

### Modules in Scope

1. Customer and Party Management
2. Loan Application and Onboarding
3. Document Management
4. Collateral and Inspection Management
5. Credit Assessment and Approval
6. Loan Account and Schedule Management
7. Collection Management
8. Payment Management
9. Visit Follow-Up Management
10. Approval and Disbursement Management
11. Commission and Agent Management
12. Self-Service Portal
13. Agent Dashboard and Working Area
14. Executive and Management Dashboard
15. Workflow and Task Engine
16. Rules Engine
17. Notification Service
18. Roles and Permissions Service
19. Audit and Activity Logging
20. Reporting and KPI Layer

### Dependency Matrix

| Module | Depends On |
| --- | --- |
| 1. Customer and Party Management | Foundational module |
| 2. Loan Application and Onboarding | `1-H`, `3-H`, `15-H`, `16-H`, `17-M`, `18-H`, `19-M` |
| 3. Document Management | `1-M`, `18-H`, `19-M` |
| 4. Collateral and Inspection Management | `1-M`, `2-H`, `3-M`, `15-H`, `17-M`, `18-H`, `19-M` |
| 5. Credit Assessment and Approval | `1-M`, `2-H`, `3-M`, `4-M`, `15-H`, `16-H`, `18-H`, `19-H` |
| 6. Loan Account and Schedule Management | `1-H`, `5-H`, `16-M`, `18-H`, `19-H` |
| 7. Collection Management | `1-M`, `6-H`, `8-M`, `9-M`, `15-H`, `16-H`, `17-H`, `18-H`, `19-H`, `20-M` |
| 8. Payment Management | `1-M`, `6-H`, `7-H`, `16-M`, `18-H`, `19-H` |
| 9. Visit Follow-Up Management | `1-M`, `7-H`, `15-H`, `17-M`, `18-H`, `19-H` |
| 10. Approval and Disbursement Management | `1-M`, `5-H`, `6-M`, `15-H`, `16-M`, `17-M`, `18-H`, `19-H` |
| 11. Commission and Agent Management | `1-M`, `2-M`, `6-M`, `10-M`, `18-H`, `19-M`, `20-M` |
| 12. Self-Service Portal | `1-H`, `2-M`, `3-M`, `6-M`, `7-M`, `8-M`, `17-H`, `18-H`, `19-M` |
| 13. Agent Dashboard and Working Area | `1-M`, `2-H`, `5-M`, `6-M`, `11-H`, `17-M`, `18-H`, `19-M`, `20-M` |
| 14. Executive and Management Dashboard | `7-M`, `10-M`, `14-`, `18-H`, `19-M`, `20-H` |
| 15. Workflow and Task Engine | Foundational shared service |
| 16. Rules Engine | Foundational shared service |
| 17. Notification Service | `15-M`, `18-M`, `19-M` |
| 18. Roles and Permissions Service | Foundational shared service |
| 19. Audit and Activity Logging | Foundational shared service |
| 20. Reporting and KPI Layer | `2-M`, `5-M`, `6-H`, `7-H`, `8-M`, `9-M`, `10-M`, `11-M`, `12-L`, `13-M`, `19-M` |

### Dependency Interpretation

#### Foundational Modules

These should be established early because many other modules depend on them:

- Customer and Party Management
- Workflow and Task Engine
- Rules Engine
- Roles and Permissions Service
- Audit and Activity Logging

#### Core Transaction Modules

These form the main operational backbone:

- Loan Application and Onboarding
- Credit Assessment and Approval
- Loan Account and Schedule Management
- Collection Management
- Payment Management
- Approval and Disbursement Management

#### Supporting and Growth Modules

These rely on the core backbone and are ideal for later phases or parallel streams:

- Collateral and Inspection Management
- Visit Follow-Up Management
- Commission and Agent Management
- Self-Service Portal
- Agent Dashboard and Working Area
- Executive and Management Dashboard
- Reporting and KPI Layer

### Suggested Implementation Sequence

#### Phase 1

- Customer and Party Management
- Roles and Permissions Service
- Audit and Activity Logging
- Workflow and Task Engine
- Rules Engine
- Loan Application and Onboarding
- Document Management
- Credit Assessment and Approval
- Loan Account and Schedule Management

#### Phase 2

- Approval and Disbursement Management
- Collection Management
- Payment Management
- Notification Service
- Collateral and Inspection Management

#### Phase 3

- Visit Follow-Up Management
- Self-Service Portal
- Commission and Agent Management
- Agent Dashboard and Working Area
- Reporting and KPI Layer
- Executive and Management Dashboard

### Key Design Principles

- **Build foundations first**: Shared services must come before complex business workflows.
- **Protect core data flow**: Customer, application, loan, payment, and approval modules are the backbone.
- **Avoid isolated modules**: Reporting, dashboards, and portals should consume data from core modules rather than create duplicates.
- **Phase by dependency**: Delivery should follow the dependency structure, not only business desire.

### Target Outcome

The module dependency matrix should help the team understand which modules are foundational, which are transaction-critical, and which can be delivered after the core platform is stable.
