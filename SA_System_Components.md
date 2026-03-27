# System Analysis

## Key System Components

### Purpose

Identify the main system components required to support onboarding, collection, visit follow-up, approval and disbursement, self-service, dashboards, and access control across the business.

### Objectives

- Define the major modules of the target system.
- Clarify each component's responsibility.
- Show how components work together.
- Separate business modules from shared platform services.
- Provide a foundation for requirements, architecture, and implementation planning.

### Proposed Component Structure

The target solution should be built as one integrated business platform with multiple functional modules supported by shared services. This approach keeps data consistent, reduces duplicate work, and supports centralized reporting and control.

### Proposed Platform Standard

- **Frontend Standard**: `Next.js`
- **Backend and API Standard**: `Go` with `Encore.go`
- **Deployment Standard**: `GCP`
- **Primary Database Standard**: `PostgreSQL`
- **Cache Standard**: `Redis`
- **Edge and Delivery Standard**: `Cloudflare`

### Core Business Components

#### 1. Customer and Party Management

Purpose:
- Maintain customer master data and related parties.

Main responsibilities:
- Customer profile.
- Contact information.
- Branch association.
- Agent association.
- Customer status.
- Identity and reference data.

Why it is key:
- All other modules depend on a single customer record.

#### 2. Loan Application and Onboarding

Purpose:
- Manage loan application intake and onboarding workflow.

Main responsibilities:
- Application creation.
- Customer data capture.
- Document upload.
- Pre-screening.
- Routing to fast lane or inspection lane.
- Status tracking.

Why it is key:
- This is the entry point for new business and the source of application funnel metrics.

#### 3. Document Management

Purpose:
- Store and manage customer and operational documents.

Main responsibilities:
- Upload and classify documents.
- Store identity and collateral documents.
- Support document completeness checks.
- Link documents to application, customer, inspection, and legal case.

Why it is key:
- Many workflows rely on supporting evidence and document traceability.

#### 4. Collateral and Inspection Management

Purpose:
- Manage collateral details and physical inspection workflow.

Main responsibilities:
- Land or collateral record.
- Inspection task assignment.
- Geo-tagging, photo capture, and site evidence.
- Inspection result and exception notes.

Why it is key:
- High-value or high-risk applications require this component before approval.

#### 5. Credit Assessment and Approval

Purpose:
- Support loan decision-making and approval control.

Main responsibilities:
- Credit summary view.
- Rule-based recommendation.
- Approval or rejection decision.
- Approval conditions and reason capture.
- Approval history.

Why it is key:
- Converts applications into approved or rejected outcomes and controls credit risk.

#### 6. Loan Account and Schedule Management

Purpose:
- Create and maintain the live loan account after approval.

Main responsibilities:
- Loan account creation.
- Installment schedule.
- Outstanding principal and interest tracking.
- Contract type handling.
- Closing account calculation support.

Why it is key:
- This component becomes the source of truth for collections, reporting, and customer balances.

#### 7. Collection Management

Purpose:
- Manage due accounts, overdue handling, and recovery workflow.

Main responsibilities:
- Daily due generation.
- Amount due calculation.
- Late fee and compound-interest handling.
- Reminder scheduling.
- Promise-to-pay tracking.
- Aging bucket escalation.

Why it is key:
- This is the main recovery engine for portfolio performance and cash flow.

#### 8. Payment Management

Purpose:
- Manage incoming loan repayments and payment verification.

Main responsibilities:
- Cash payment recording.
- QR payment reference and callback handling.
- Payment matching.
- Fee handling.
- Receipt generation.
- Ledger update trigger.

Why it is key:
- Payment accuracy directly affects balances, collection status, and accounting.

#### 9. Visit Follow-Up Management

Purpose:
- Manage field collection visits and visit evidence.

Main responsibilities:
- Visit task generation.
- Route grouping.
- Mobile check-in.
- Photo capture.
- Signature capture.
- Visit outcome recording.
- Promise-to-pay acknowledgment.

Why it is key:
- Field work is costly and needs structured control and evidence.

#### 10. Approval and Disbursement Management

Purpose:
- Manage transfer-out preparation and maker-checker control.

Main responsibilities:
- Approved-loan disbursement queue.
- Batch preparation by accountant.
- KTB-compatible file generation.
- Status flow such as `pending_disbursement`, `preparing_transfer`, and `transferred`.
- Disbursement confirmation and history.

Why it is key:
- This controls release of funds and supports operational control over disbursement.

#### 11. Commission and Agent Management

Purpose:
- Manage referral, agent association, and commission-related tracking.

Main responsibilities:
- Agent profile.
- Referral code handling.
- Agent-linked applications.
- Commission eligibility tracking.
- Agent performance metrics.

Why it is key:
- Agent-sourced business and commission control were identified as important business needs.

#### 12. Self-Service Portal

Purpose:
- Provide customer digital access to common services.

Main responsibilities:
- Self-service application.
- Application status view.
- Document resubmission.
- Balance inquiry.
- QR payment access.
- Service request submission.

Why it is key:
- Reduces branch workload and improves customer convenience.

#### 13. Agent Dashboard and Working Area

Purpose:
- Support agent productivity and visibility.

Main responsibilities:
- Create application form.
- My applications list.
- Agent pipeline.
- Disbursement view.
- Portfolio quality view.
- Commission view.

Why it is key:
- Agents need both working tools and performance visibility.

#### 14. Executive and Management Dashboard

Purpose:
- Provide management reporting and KPI visibility.

Main responsibilities:
- Executive KPI summary.
- Branch performance.
- Portfolio health.
- Collection performance.
- SLA monitoring.
- Alerts and exceptions.

Why it is key:
- Management needs one decision-making view across all branches and workflows.

### Shared Platform Components

#### 15. Workflow and Task Engine

Purpose:
- Drive statuses, queues, and assignments across modules.

Main responsibilities:
- Task creation.
- Assignment by role or rule.
- Status transitions.
- SLA tracking.
- Escalation routing.

Why it is key:
- Many modules depend on task-based, status-driven processing.

#### 16. Rules Engine

Purpose:
- Centralize configurable business rules.

Main responsibilities:
- Pre-screening logic.
- Fast-lane and inspection routing.
- Credit recommendation rules.
- Collection fee and late fee logic.
- Escalation rules.
- Permission or threshold rules where needed.

Why it is key:
- Keeps business policy manageable without changing core process structure each time.

#### 17. Notification Service

Purpose:
- Handle outbound customer and internal notifications.

Main responsibilities:
- Line and SMS reminders.
- Application status notifications.
- Near-due and overdue alerts.
- Approver notifications.
- Service confirmations.

Why it is key:
- Communication is a repeated pain point and should not be handled manually.

#### 18. Roles and Permissions Service

Purpose:
- Enforce role-based and scope-based access control.

Main responsibilities:
- User role mapping.
- Branch scope control.
- Maker-checker separation.
- Read-only audit access.
- Permission enforcement.

Why it is key:
- Sensitive operational and financial data requires controlled access.

#### 19. Audit and Activity Logging

Purpose:
- Capture traceable history for control and audit.

Main responsibilities:
- User action log.
- Status change history.
- Approval and rejection history.
- Payment and disbursement trace.
- Evidence access log if required.

Why it is key:
- Auditability is essential for financial operations and compliance.

#### 20. Reporting and KPI Layer

Purpose:
- Convert operational data into management reporting.

Main responsibilities:
- KPI calculations.
- Aggregated reporting tables.
- Trend and historical snapshots.
- Daily, weekly, and monthly report generation.

Why it is key:
- Executive dashboard and branch reporting depend on consistent KPI logic.

### External Integration Components

#### 21. Banking Integration

Purpose:
- Support outbound disbursement and inbound QR payment workflow.

Main responsibilities:
- KTB disbursement file generation.
- QR payment gateway integration.
- Payment status handling.

#### 22. Accounting Integration

Purpose:
- Support downstream financial recording.

Main responsibilities:
- Express-compatible export.
- Reconciliation support.

#### 23. Line and SMS Integration

Purpose:
- Support communication channels.

Main responsibilities:
- Customer reminders.
- Status updates.
- Internal notifications where needed.

#### 24. Future Compliance and External Data Integration

Purpose:
- Support later regulatory and external verification needs.

Main responsibilities:
- KYC integration.
- Legal system integration such as `P-Law`.
- External bureau or authority connections if implemented later.

### Suggested High-Level Component Map

```mermaid
graph TD
    Customer[Customer and Party Management] --> Onboard[Onboarding]
    Onboard --> Credit[Credit and Approval]
    Onboard --> Docs[Document Management]
    Onboard --> Inspect[Collateral and Inspection]
    Credit --> Loan[Loan Account and Schedule]
    Credit --> Disb[Approval and Disbursement]
    Loan --> Collect[Collection Management]
    Collect --> Pay[Payment Management]
    Collect --> Visit[Visit Follow Up]
    Customer --> Self[Self Service Portal]
    Customer --> Agent[Agent Dashboard]
    Loan --> Exec[Executive Dashboard]
    Collect --> Exec
    Disb --> Exec
    Visit --> Exec
    Workflow[Workflow and Task Engine] --> Onboard
    Workflow --> Collect
    Workflow --> Visit
    Workflow --> Disb
    Rules[Rules Engine] --> Onboard
    Rules --> Credit
    Rules --> Collect
    Notify[Notification Service] --> Onboard
    Notify --> Collect
    Notify --> Self
    Access[Roles and Permissions] --> Onboard
    Access --> Collect
    Access --> Disb
    Access --> Exec
    Audit[Audit Logging] --> Onboard
    Audit --> Collect
    Audit --> Visit
    Audit --> Disb
```

### Component Prioritization

#### Phase 1 Critical Components

- Customer and Party Management
- Loan Application and Onboarding
- Document Management
- Credit Assessment and Approval
- Loan Account and Schedule Management
- Collection Management
- Payment Management
- Approval and Disbursement Management
- Workflow and Task Engine
- Roles and Permissions Service
- Notification Service
- Audit and Activity Logging

#### Phase 2 Growth Components

- Visit Follow-Up Management
- Self-Service Portal
- Agent Dashboard and Working Area
- Executive and Management Dashboard
- Commission and Agent Management
- Reporting and KPI Layer enhancement
- Future compliance and legal integrations

### Key Design Principles

- **Integrated platform**: Core modules should share one data foundation.
- **Single source of truth**: Customer, loan, payment, and approval data should not be duplicated across disconnected tools.
- **Modular design**: Each component should have a clear responsibility.
- **Shared services**: Workflow, notification, access control, and audit should support all modules.
- **Scalable rollout**: Components should be deliverable in phases without redesigning the whole system.

### Target Outcome

The system should be structured as one integrated loan-operation platform made up of clear business modules and shared services, so the organization can improve operational speed, reduce manual work, strengthen control, and support future expansion.
