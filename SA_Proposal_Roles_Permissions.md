# System Analysis

## Proposal Roles and Permissions Model

### Purpose

Design a roles and permissions model that protects sensitive data, enforces segregation of duties, supports branch-based operations, and remains simple enough to manage efficiently as the business grows.

### Objectives

- Control who can view, create, edit, approve, and export data.
- Enforce segregation of duties for sensitive processes such as loan approval and disbursement.
- Restrict users to the correct branch, team, or management scope.
- Protect customer personal data, financial data, and audit records.
- Support operational efficiency without excessive permission complexity.
- Provide a clear and auditable access model for internal control and compliance.

### Proposed Access Control Approach

The system should use `role-based access control` with `data scope control`.

- **Role-based access control** determines what actions a user can perform.
- **Data scope control** determines which records a user can see, such as own branch, assigned cases, or company-wide data.

This approach is more practical than assigning permissions one-by-one to each user and is easier to maintain as branches expand.

### Proposed Access Scope Levels

- **Own Cases Only**: User can access only records assigned directly to them.
- **Own Branch Only**: User can access all records within their branch.
- **Multi-Branch Regional Scope**: User can access records in assigned branches.
- **Company-Wide Scope**: User can access all records across the business.
- **Read-Only Audit Scope**: User can view data and logs without changing transactions.

### Proposed Core Roles

#### 1. Branch Staff

Primary responsibility:
- Customer intake.
- Application entry.
- Document collection.
- Basic follow-up support.

Typical permissions:
- Create and edit loan applications before approval.
- Upload and manage customer documents.
- View customers and cases within own branch.
- View application and collection status for own branch.
- Create support tasks and update basic customer notes.

Restrictions:
- Cannot approve loans.
- Cannot approve disbursement.
- Cannot change closed financial transactions.
- Cannot view company-wide executive reports unless separately granted.

#### 2. Asset Inspector

Primary responsibility:
- Site inspection and collateral verification.

Typical permissions:
- View assigned inspection tasks.
- Submit inspection result, geo-location, photos, and notes.
- View limited customer and collateral details needed for inspection.

Restrictions:
- Cannot approve loans.
- Cannot modify loan amount or credit decision.
- Cannot access unrelated branch data.

#### 3. Collector

Primary responsibility:
- Collection follow-up, field visit, and promise-to-pay recording.

Typical permissions:
- View assigned collection and visit tasks.
- Record call follow-up, field visits, and promise-to-pay details.
- Upload visit evidence, customer photo, and signature.
- Record on-site payment information if allowed by policy.

Restrictions:
- Cannot approve fee waivers or adjust financial balances directly.
- Cannot approve disbursement.
- Cannot access unrelated branches unless assigned.

#### 4. Accountant

Primary responsibility:
- Accounting processing, disbursement preparation, reconciliation support.

Typical permissions:
- View approved loans pending disbursement.
- Prepare disbursement batches.
- Generate KTB-compatible transfer files.
- Mark batch status such as `preparing_transfer` and `transferred` based on actual workflow.
- View payment and accounting records needed for reconciliation.

Restrictions:
- Cannot approve their own transfer batch in the maker-checker process.
- Cannot change loan approval decision.
- Cannot edit protected audit logs.

#### 5. Loan Approver

Primary responsibility:
- Credit approval and final loan decision.

Typical permissions:
- Review applications and credit summaries.
- Approve or reject loans.
- View supporting documents, scoring, collateral details, and exceptions.

Restrictions:
- Should not act as accountant for the same disbursement batch.
- Cannot delete approved transaction history.

#### 6. Transfer Approver

Primary responsibility:
- Final approval of transfer release in banking workflow.

Typical permissions:
- View batches marked `preparing_transfer`.
- Review transfer summary.
- Approve final transfer release in `KTB Internet Banking`.
- Mark completion status after release if required by policy.

Restrictions:
- Cannot be the same user as the accountant who prepared the same batch.
- Cannot modify batch content after approval without rework process.

#### 7. Branch Manager

Primary responsibility:
- Manage branch performance and supervise branch operations.

Typical permissions:
- View all operational data for own branch.
- View branch dashboard and SLA performance.
- Review branch exceptions and overdue cases.
- Monitor staff activity and task completion.

Restrictions:
- Cannot automatically access all company branches unless given wider scope.
- Cannot change protected financial history.

#### 8. Management Level

Primary responsibility:
- Company-wide management and decision-making.

Typical permissions:
- View company-wide dashboards and executive reports.
- View branch comparison and portfolio health reports.
- Review high-risk exceptions and major pending cases.

Restrictions:
- Should normally have read-only access for operational transactions unless explicitly assigned a separate operational role.

#### 9. Lawyer

Primary responsibility:
- Legal follow-up and case handling.

Typical permissions:
- View cases escalated to legal process.
- View customer, contract, delinquency, and visit evidence relevant to legal work.
- Record legal action status and legal notes.

Restrictions:
- Cannot approve loans or disbursement.
- Cannot access unrelated operational queues unless relevant to legal cases.

#### 10. Auditor

Primary responsibility:
- Internal or external review.

Typical permissions:
- Read-only access to transactions, logs, approvals, status history, and evidence.
- View audit trails across branches and modules according to audit scope.

Restrictions:
- Cannot create, edit, approve, or delete operational records.

#### 11. Customer

Primary responsibility:
- Use self-service functions for own account.

Typical permissions:
- View own application status, balance, payment history, and notifications.
- Upload own documents.
- Access own QR payment and service requests.

Restrictions:
- Can access only their own data.
- Cannot see internal workflow notes, scoring, or staff comments.

### Proposed Permission Categories

Permissions should be grouped into manageable categories:

- **View**: Read records, dashboards, and evidence.
- **Create**: Create application, task, batch, or request.
- **Edit**: Update allowed records before they are locked.
- **Approve**: Approve loan, transfer, or exception workflow.
- **Export**: Export report, file, or accounting data.
- **Administer**: Manage users, roles, branch assignment, and system settings.
- **Audit View**: Access logs, change history, and evidence without edit rights.

### Segregation of Duties Rules

The model should enforce key control rules:

- Loan approver must be different from transfer batch maker whenever practical.
- Transfer batch maker must be different from transfer approver.
- Auditor must always be read-only.
- Sensitive customer data exports should be limited to authorized roles.
- Critical changes after approval should require re-approval or exception handling.

### Branch and Data Scope Rules

- Branch staff should access only own branch data.
- Branch manager should access only own branch unless regional scope is assigned.
- Collector should access only assigned tasks or assigned branches.
- Management level should have company-wide reporting access.
- Lawyer and auditor should access only records relevant to their case or audit scope.

### User Administration Rules

- Every user must have one primary role.
- Users may have additional roles only when justified by business need.
- Role assignment and branch scope assignment should be controlled by administrator.
- Inactive users must be disabled promptly.
- Privileged role changes must be logged.

### New Roles and Permissions Flowchart

```mermaid
graph TD
    Start[User Login] --> Role[Identify User Role]
    Role --> Scope[Apply Data Scope]
    Scope --> Perm[Apply Permissions]
    Perm --> Action{Requested Action}
    Action -->|Allowed| Access[Grant Access]
    Action -->|Blocked| Deny[Deny Access]
    Access --> Log[Write Audit Log]
    Deny --> Log
```

### Why This Model Is Cost-Efficient

- Role-based control is easier to maintain than user-by-user permission setup.
- Shared permission templates reduce administration effort.
- Branch scope reduces risk without requiring separate systems by branch.
- Read-only executive and audit access reduces operational interference.

### Why This Model Is Time-Efficient

- Users see only the data and actions relevant to their work.
- Cleaner task queues improve daily operational speed.
- Standard roles simplify onboarding of new staff.
- Clear separation reduces confusion in approval and escalation processes.

### Key Design Principles

- **Least privilege**: Users should get only the access needed for their job.
- **Segregation of duties**: Sensitive steps must be split across appropriate roles.
- **Scope-based access**: Data visibility should follow branch, assignment, or company level.
- **Auditability**: Every sensitive access and action must be logged.
- **Simplicity**: Keep the model understandable and maintainable.
- **Scalability**: The model must work as branches and roles grow.

### Recommended Future Enhancements

- Temporary delegated access with expiry.
- Approval workflow for privileged access requests.
- Data masking for highly sensitive fields.
- More granular export control.
- Periodic access review dashboard.

### Target Outcome

The roles and permissions model should protect sensitive data, enforce operational control, support branch-based work, and provide a clear and scalable access framework for all system modules.
