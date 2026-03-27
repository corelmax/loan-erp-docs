# System Analysis

## System Context Diagram

### Purpose

Show the target system in context with its main user groups, external services, and surrounding business systems.

### Objectives

- Clarify the system boundary.
- Identify major internal and external actors.
- Show which parties interact with the platform.
- Support architecture and integration planning.

### System Boundary

The target platform is a centralized loan-operation system supporting onboarding, approval, disbursement, collection, visit follow-up, self-service, agent operations, reporting, and access control.

### Main Internal Users

- Customer
- Agent
- Branch Staff
- Asset Inspector
- Collector
- Accountant
- Loan Approver
- Transfer Approver
- Branch Manager
- Management Level
- Lawyer
- Auditor
- System Administrator

### Main External Systems and Services

- `KTB Internet Banking`
- `QR Payment Gateway`
- `Line Messaging`
- `SMS Provider`
- `Express Accounting`
- `P-Law`
- Future `KYC / Authority Services`

### Context Description

The core platform receives applications and service requests from customers, agents, and internal staff. It manages loan lifecycle workflows internally, then exchanges data with banking, payment, messaging, accounting, legal, and future compliance systems.

### High-Level System Context Diagram

```mermaid
graph TD
    Core[Central Loan Operations Platform]

    Customer[Customer] --> Core
    Agent[Agent] --> Core
    Branch[Branch Staff] --> Core
    Inspector[Asset Inspector] --> Core
    Collector[Collector] --> Core
    Accountant[Accountant] --> Core
    LoanApprover[Loan Approver] --> Core
    TransferApprover[Transfer Approver] --> Core
    Manager[Branch Manager] --> Core
    Exec[Management Level] --> Core
    Lawyer[Lawyer] --> Core
    Auditor[Auditor] --> Core
    Admin[System Administrator] --> Core

    Core --> KTB[KTB Internet Banking]
    Core --> QR[QR Payment Gateway]
    Core --> Line[Line Messaging]
    Core --> SMS[SMS Provider]
    Core --> Express[Express Accounting]
    Core --> PLaw[P-Law]
    Core --> KYC[Future KYC Authority Services]
```

### Interaction Summary

#### Customers

- Submit applications.
- Upload documents.
- Check status and balance.
- Access QR payment.
- Receive notifications.

#### Agents

- Create applications.
- View own application list.
- Monitor pipeline and performance.

#### Branch and Operational Staff

- Process applications.
- Perform inspections.
- Manage collections and visits.
- Prepare disbursement batches.

#### Management and Control Users

- Approve loans.
- Approve transfer release.
- Review dashboards and exceptions.
- Review legal and audit records.

#### External Services

- `KTB Internet Banking`: outbound loan transfer approval and release process.
- `QR Payment Gateway`: inbound repayment processing.
- `Line` and `SMS`: customer and staff notifications.
- `Express Accounting`: accounting export and reconciliation support.
- `P-Law`: legal case integration.
- `KYC / Authority Services`: future compliance and verification integration.

### Context-Level Design Principles

- **Single core platform**: All internal users work through one integrated system.
- **External integration at the edge**: Banking, payment, messaging, accounting, and legal systems connect to the platform through controlled interfaces.
- **Clear system boundary**: Business workflow logic should remain inside the core platform.
- **Shared data model**: Customer, application, loan, payment, and status data should stay consistent across all modules.

### Target Outcome

The system context should make it clear that the business operates through one central platform connected to a small set of external services for banking, payments, messaging, accounting, legal, and future compliance.
