# System Analysis

## Proposal Approval and Disbursement Technology

### Purpose

Define a practical technology proposal for the approval and disbursement process that supports batch preparation, KTB file generation, maker-checker control, and clear status tracking with low operational overhead.

### Proposed Technology

The approval and disbursement solution should use practical, low-maintenance technology that supports accountant batch preparation, KTB-compatible file generation, approver release control, and complete audit logging.

### Proposed Technology Baseline

- **Frontend**: `Next.js`
- **Backend and API Services**: `Go` with `Encore.go`
- **Deployment Platform**: `GCP`
- **Primary Database**: `PostgreSQL`
- **Cache**: `Redis`
- **Edge and Delivery**: `Cloudflare`

### Technology Objectives

- Support accountant preparation of disbursement batches.
- Generate transfer files in the format accepted by `KTB Internet Banking`.
- Track disbursement statuses such as `pending_disbursement`, `preparing_transfer`, and `transferred`.
- Support approver visibility and notification for transfer release.
- Maintain full audit trail for preparation, status change, and transfer completion.
- Reduce manual reconciliation and transfer-entry effort.

### Recommended Technology Stack

#### Frontend

- **Accounting Work Queue**: Screen for accountant to view approved loans pending disbursement.
- **Batch Preparation Screen**: Interface to validate loans, group them into transfer batches, and generate KTB-compatible files.
- **Approval Monitoring Screen**: View for approver to see batches in `preparing_transfer` status.

#### Backend

- **Application Server**: `Encore.go` services for disbursement batch creation, validation, file generation, status control, and audit logging.
- **Workflow Engine**: Status-driven flow for `approved`, `pending_disbursement`, `preparing_transfer`, `transferred`, and `exception`.
- **Rules Engine**: Validation rules for approved amount, bank account, duplicate transfer prevention, and required document checks.

#### Database

- **Relational Database**: `PostgreSQL` for approved loans, disbursement batches, transfer-file records, status history, maker-checker actions, and exception cases.
- **Audit Logging**: Separate logging for file generation, status updates, user actions, and transfer confirmations.

#### Cache

- **Redis Cache**: Use `Redis` for disbursement queue acceleration, temporary batch state, and notification triggers.

#### File Generation and Banking Integration

- **KTB File Generator**: Module that exports transfer files in the exact format required by `KTB Internet Banking`.
- **File Version Control**: Keep file generation history to avoid duplicate or conflicting transfer batches.
- **Import Confirmation Support**: Allow accountant to record that the generated file was imported into KTB before status changes to `preparing_transfer`.

#### Notifications

- **Approver Notification**: Notify approver when a batch changes to `preparing_transfer`.
- **Status Alerting**: Notify relevant users when a batch is returned, rejected, or marked as transferred.
- **Customer Notification**: Send confirmation after disbursement is marked `transferred`.

#### Reporting and Monitoring Layer

- **Disbursement Dashboard**: Monitor pending batches, preparing batches, transferred batches, exceptions, and turnaround time.
- **Exception Monitoring**: Highlight failed validation, rejected batches, changed bank account cases, and duplicate-transfer risks.

### Cost-Efficient Technology Approach

- Use one centralized disbursement module instead of manual spreadsheet preparation.
- Use file-based integration with `KTB Internet Banking` instead of costly direct bank integration in the first phase.
- Reuse existing approval and customer data from the core loan system.
- Use status-based workflow to reduce manual coordination by chat or phone.

### Time-Efficient Delivery Approach

- Deliver batch preparation, KTB file generation, and status tracking first.
- Add approver notification and dashboard visibility in the same phase.
- Keep the workflow simple with a small number of statuses.
- Add reconciliation or deeper bank integration later as a second phase.

### Suggested Phase 1 Technology Scope

- Accounting work queue.
- Disbursement batch preparation screen.
- KTB file generator.
- Status workflow with `pending_disbursement`, `preparing_transfer`, and `transferred`.
- Approver notification.
- Audit trail and exception log.

### Suggested Phase 2 Technology Scope

- Direct status feedback from banking workflow.
- Automatic reconciliation for transferred and failed batches.
- Dual approval support for high-value batches.
- SLA dashboard for disbursement turnaround.
