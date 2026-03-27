# System Analysis

## Proposal Customer Self-Service Area

### Purpose

Design a customer self-service area that reduces branch workload, improves customer convenience, shortens service time, and supports scalable growth with the best balance of cost efficiency and time efficiency.

### Objectives

- Reduce branch staff workload for repetitive customer service tasks.
- Allow customers to access basic services without visiting the branch.
- Improve communication speed between customer and company.
- Reduce manual inquiries about application status, balance, and payment.
- Improve customer experience through faster and more transparent service.
- Create structured digital interaction data for reporting and audit.

### Proposed Self-Service Scope

The customer self-service area should provide a simple digital access point for customers to complete common requests and check important account information without depending on branch staff for every interaction.

### Proposed Self-Service Functions

1. **Loan Application Submission**
   - Customer can start and submit a loan application online.
   - Customer can enter personal details, loan request details, and collateral information.
   - Customer can upload required documents directly.

2. **Application Status Tracking**
   - Customer can check current application status such as:
     - Submitted.
     - Pending document.
     - Under review.
     - Pending inspection.
     - Approved.
     - Rejected.
     - Disbursed.

3. **Document Submission and Re-Submission**
   - Customer can upload missing documents or replace unclear documents.
   - The system should show which documents are still required.

4. **Balance Inquiry**
   - Customer can check:
     - Outstanding principal.
     - Outstanding interest.
     - Current installment due.
     - Due date.
     - Overdue amount if any.

5. **Payment and QR Payment Access**
   - Customer can access QR payment for the current due amount.
   - Customer can view payment history and recent payment status.

6. **Near-Due and Overdue Notifications**
   - Customer receives notifications for:
     - Upcoming due date.
     - Due today.
     - Overdue reminder.
     - Promise-to-pay reminder if applicable.

7. **Promise-to-Pay Confirmation**
   - If allowed by business policy, customer can confirm a promise-to-pay date through the self-service area after discussion with staff.
   - The system should record this confirmation in the collection history.

8. **Request for Branch Contact**
   - Customer can request callback or assistance from branch staff.
   - The system should route the request to the responsible branch or collector.

9. **Profile and Contact Update Request**
   - Customer can request updates to phone number, address, or contact channel.
   - Sensitive changes should require staff verification before approval.

10. **Message and Notification History**
    - Customer can view recent service notifications and payment reminders.

### Proposed Self-Service Flow

1. Customer logs in through a secure self-service channel.
2. System displays account summary and available actions.
3. Customer selects the required function such as apply, upload document, check balance, or pay.
4. System validates the request and records the transaction.
5. If staff action is required, the system creates a task for the responsible branch or role.
6. Customer receives confirmation or status update through the self-service area and `Line/SMS`.

### New Self-Service Flowchart

```mermaid
graph TD
    Start[Customer Access Self Service] --> Login[Login and Verify Identity]
    Login --> Home[View Account Summary]
    Home --> Action{Select Service}

    Action -->|Apply Loan| Apply[Submit Loan Application]
    Action -->|Upload Docs| Docs[Upload or Replace Documents]
    Action -->|Check Status| Status[View Application Status]
    Action -->|Check Balance| Balance[View Balance and Due Amount]
    Action -->|Pay by QR| Pay[Open QR Payment]
    Action -->|Request Help| Help[Send Help Request]
    Action -->|Update Contact| Update[Submit Contact Update Request]

    Apply --> Confirm[Show Confirmation]
    Docs --> Confirm
    Status --> Confirm
    Balance --> Confirm
    Pay --> Confirm
    Help --> StaffTask[Create Staff Follow Up Task]
    Update --> StaffTask

    StaffTask --> Confirm
    Confirm --> End[Send Line SMS Confirmation]
```

### Why This Process Is Cost-Efficient

- Customers handle simple requests themselves without branch staff intervention.
- Fewer phone calls and walk-in inquiries reduce branch operating load.
- Digital document submission reduces paper handling and repeated manual follow-up.
- QR payment access reduces payment-processing effort.
- Staff focus only on exceptions and approval tasks instead of routine inquiries.

### Why This Process Is Time-Efficient

- Customers can act immediately without waiting for staff or branch hours.
- Real-time status visibility reduces back-and-forth communication.
- Missing documents can be resubmitted faster.
- QR payment access shortens the payment process.
- Automatic routing of support requests reduces coordination delays.

### Key Design Principles

- **Self-service first**: Routine tasks should be completed by customers directly whenever practical.
- **Simple and mobile-friendly**: Customers should be able to use the service from mobile devices.
- **Single source of truth**: Customer actions must update the same central system used by staff.
- **Transparent status**: Customers should clearly see current progress and required next actions.
- **Secure access**: Identity verification and access control must protect customer data.
- **Exception-based staff support**: Staff should intervene only where policy or risk requires it.

### Recommended Future Enhancements

- Self-service account closing request.
- Chat support through `Line`.
- Customer e-KYC support.
- Digital contract acknowledgment.
- Branch appointment scheduling.
- Personalized offer or renewal suggestions.

### Target Outcome

The customer self-service area should reduce branch workload, improve customer convenience, shorten service time, and establish a scalable digital service channel that supports onboarding, payment, and account communication.
