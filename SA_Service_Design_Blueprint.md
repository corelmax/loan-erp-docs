# System Analysis

## Service Design Blueprint

### Purpose

Show how the target service works across customer touchpoints, frontstage staff interactions, backstage operations, support systems, and service evidence.

### Objectives

- Provide one end-to-end service view for business and delivery stakeholders.
- Show what the customer sees and what staff do behind the scenes.
- Clarify how operational modules and support systems enable the service.
- Support service design, process design, and implementation planning.

### Blueprint Overview

The target solution should be designed as an integrated service with:

- customer and agent touchpoints
- visible frontstage interactions
- backstage operational processes
- supporting internal systems and external integrations
- service evidence captured across the full journey

### Blueprint Layers

#### 1. Customer Actions

These are the main actions performed by the customer:

- Apply for loan
- Upload documents
- Receive status updates
- Receive loan disbursement
- Receive payment reminder
- Make payment
- Receive collection follow-up
- Confirm promise to pay when applicable

#### 2. Frontstage Interactions

These are the interactions visible to customer or agent:

- Customer self-service portal
- Agent dashboard and application form
- Branch staff support
- Customer notifications by `Line` or `SMS`
- QR payment access
- Customer-facing status and balance inquiry

#### 3. Backstage Operations

These are the internal activities that support service delivery:

- Onboarding and pre-screening
- Inspection management
- Credit assessment and approval
- Loan account creation
- Disbursement batch preparation and maker-checker flow
- Collection workflow and aging management
- Visit follow-up and promise-to-pay monitoring
- Branch and management review

#### 4. Support Systems

These systems enable the backstage processes:

- Workflow and task engine
- Rules engine
- Notification service
- Roles and permissions
- Audit logging
- Reporting and KPI layer
- Operational database
- Document and evidence storage
- Reporting database

#### 5. External Services

These are external service providers and connected systems:

- `KTB Internet Banking`
- `QR Payment Gateway`
- `Line Messaging`
- `SMS Provider`
- `Express Accounting`
- `P-Law`
- Future `KYC / Authority Services`

#### 6. Service Evidence

These are the records and artifacts produced by the service:

- Application record
- Uploaded documents
- Inspection photos and notes
- Approval record
- Disbursement batch and transfer history
- Payment record and receipt
- Visit evidence, customer photo, and signature
- Promise-to-pay history
- Dashboard KPI and audit logs

### Service Design Blueprint

```mermaid
graph LR
    subgraph A[Customer Actions]
        A1[Apply and Submit]
        A2[Upload Documents]
        A3[Receive Status]
        A4[Receive Funds]
        A5[Receive Reminder]
        A6[Make Payment]
        A7[Follow Up or Promise]
    end

    subgraph B[Frontstage Interactions]
        B1[Self Service Portal]
        B2[Agent Dashboard]
        B3[Branch Staff Support]
        B4[Line SMS Notifications]
        B5[QR Payment Access]
    end

    subgraph C[Backstage Operations]
        C1[Onboarding and Pre Screening]
        C2[Inspection and Review]
        C3[Credit Approval]
        C4[Loan Account Setup]
        C5[Disbursement Processing]
        C6[Collection Management]
        C7[Visit Follow Up]
        C8[Management Review]
    end

    subgraph D[Support Systems]
        D1[Workflow and Task Engine]
        D2[Rules Engine]
        D3[Notification Service]
        D4[Roles and Permissions]
        D5[Audit Logging]
        D6[Operational and Reporting Data]
    end

    subgraph E[External Services]
        E1[KTB Internet Banking]
        E2[QR Payment Gateway]
        E3[Line Messaging]
        E4[SMS Provider]
        E5[Express Accounting]
        E6[P-Law]
        E7[Future KYC Services]
    end

    subgraph F[Service Evidence]
        F1[Application and Document Records]
        F2[Approval and Disbursement Records]
        F3[Payment and Receipt Records]
        F4[Visit and Promise Records]
        F5[Audit and KPI Records]
    end

    A1 --> B1 --> C1
    A2 --> B1 --> C1
    A3 --> B4 --> C3
    A4 --> B4 --> C5
    A5 --> B4 --> C6
    A6 --> B5 --> C6
    A7 --> B3 --> C7

    B2 --> C1
    B3 --> C2
    B3 --> C6

    C1 --> D1
    C2 --> D1
    C3 --> D2
    C5 --> D1
    C6 --> D1
    C7 --> D1
    C8 --> D6

    C1 --> D6
    C2 --> D6
    C3 --> D6
    C4 --> D6
    C5 --> D6
    C6 --> D6
    C7 --> D6

    D3 --> E3
    D3 --> E4
    C5 --> E1
    C6 --> E2
    C5 --> E5
    C7 --> E6
    C1 --> E7

    C1 --> F1
    C3 --> F2
    C5 --> F2
    C6 --> F3
    C7 --> F4
    D5 --> F5
    D6 --> F5
```

### Blueprint Interpretation

#### Customer Actions

- The service starts from customer application and continues through payment and follow-up.
- Customer-facing steps should be simple and clear.

#### Frontstage Interactions

- These are the touchpoints visible to customer and agent.
- This layer shapes service experience and communication quality.

#### Backstage Operations

- These activities are mostly invisible to customer but are critical to service delivery.
- This layer includes approval, collection, visit, and disbursement work.

#### Support Systems

- These systems enable control, automation, security, audit, and reporting.

#### External Services

- These systems are supporting partners outside the core service boundary.

#### Service Evidence

- Evidence is important for audit, control, compliance, and service quality review.
- Every major journey stage should create a traceable record.

### Key Design Principles

- **Customer-centered view**: Start from the service journey, not only from system modules.
- **Frontstage and backstage separation**: Make visible interactions and internal operations distinct.
- **Evidence-based service**: Each important step should produce service evidence.
- **Integrated enablement**: Support systems and integrations should strengthen, not fragment, the service.
- **Operational clarity**: The blueprint should help business and technical teams discuss the same service model.

### Target Outcome

The service design blueprint should help the team understand how customer interactions, staff operations, support systems, external services, and service evidence work together as one integrated loan service.
