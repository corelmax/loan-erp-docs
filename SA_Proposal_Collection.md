# System Analysis

## Proposal Optimized Collection Process

### Purpose

Design a collection process that minimizes manual work, reduces collection delay, improves payment accuracy, and increases recovery performance with the best balance of cost efficiency and time efficiency.

### Objectives

- Reduce manual calculation of installment, penalties, and outstanding balance.
- Reduce staff time spent verifying payment slips and chasing customers manually.
- Standardize follow-up activities across branches.
- Improve visibility of due, overdue, and high-risk accounts.
- Improve recovery speed while maintaining accurate financial records.
- Create structured data for reporting, KPI tracking, and audit.

### Proposed Optimized Collection Flow

1. **Daily Auto-Generation of Due Accounts**
   - The system generates a daily list of accounts due today, upcoming due accounts, and overdue accounts.
   - Accounts are prioritized by due date, overdue age, branch, assigned collector, and risk level.

2. **Automatic Amount Calculation**
   - The system calculates the amount due automatically for each account:
     - Principal.
     - Interest.
     - Late fee if applicable.
     - Compound-interest adjustment if applicable.
     - Prior collection fee if still unpaid.
   - The system must calculate the amount as of the current business date.

3. **Automated Customer Notification**
   - The system sends payment reminders automatically when payment is near due date and on due date.
   - Overdue reminders should continue based on configurable schedules.
   - Near-due notifications should be sent by `Line` or `SMS`.
   - Overdue notifications should also support `Line` and `SMS`.

4. **Structured Payment Collection**
   - Customer can pay through approved channels such as cash or QR payment.
   - The system records expected payment reference information for easier matching.

5. **Payment Verification Optimization**
   - Cash payments entered by branch staff are recorded directly in the system.
   - For QR payments, the system should support:
     - Payment gateway callback or transaction reference capture.
     - Matching against expected amount and payment reference.
     - Queue-based exception handling for unmatched or suspicious payments.
     - Recording of payment gateway or transaction fees when applicable.
   - If a payment fee is charged, the system should distinguish between:
     - Gross payment amount paid by customer.
     - Gateway or transaction fee.
     - Net amount received by the company.
   - Business rules should define whether the fee is absorbed by the company or charged to the customer.
   - Staff should review only exception cases instead of all transfers.

6. **Automatic Ledger Update**
   - Once payment is confirmed, the system updates:
     - Installment status.
     - Outstanding principal.
     - Outstanding interest.
     - Late fees.
     - Collection fee balances if any.
   - Receipt and transaction history should be generated immediately.

7. **Follow-Up Task Routing**
   - If payment is not received by due date, the system creates follow-up tasks automatically.
   - Tasks are assigned by rules such as branch, collector, overdue bucket, or customer priority.

8. **Standardized Collection Actions**
   - Collectors select a follow-up method in the system:
     - Phone call.
     - Field visit.
     - Promise to pay.
     - Unable to contact.
     - Escalation.
   - Applicable collection fees are added automatically:
     - `50 THB` for phone call.
     - `250 THB` for field visit.

9. **Field Collection Support**
   - For field visits, staff should be able to:
     - Check in by location.
     - Upload visit photos.
     - Record visit result.
     - Record timestamp.
   - This reduces false reporting and strengthens audit evidence.

10. **Promise-to-Pay Monitoring**
    - If customer promises to pay later, the system records the promised date and amount.
    - The account is monitored automatically and re-routed if the promise is broken.

11. **Escalation by Aging Bucket**
    - The system escalates accounts based on aging:
      - `1-30 days overdue`: reminder and light follow-up.
      - `30-90 days overdue`: intensified follow-up and branch review.
      - `> 90 days overdue`: management escalation and high-risk handling.

12. **Collection Dashboard and Controls**
    - Supervisors and management can monitor:
      - Due accounts.
      - Overdue accounts.
      - Collection completion.
      - Recovery amount.
      - Broken promises to pay.
      - Follow-up productivity by branch and collector.

### New Collection Process Flowchart

```mermaid
graph TD
    Start[Start Daily Collection] --> Due[Generate Due and Overdue List]
    Due --> Calc[Auto Calculate Amount Due]
    Calc --> Notify[Send Near Due Line SMS]
    Notify --> Pay{Payment Received?}

    Pay -->|Yes| Channel{Payment Channel}
    Channel -->|Cash| Cash[Record Cash Payment]
    Channel -->|QR| Match[Match QR Payment]

    Cash --> Update[Update Ledger and Balance]
    Match --> Exception{Matched?}
    Exception -->|Yes| Update
    Exception -->|No| Review[Manual Exception Review]
    Review --> Update

    Pay -->|No| Task[Create Follow-Up Task]
    Task --> Action{Follow-Up Type}
    Action -->|Call| Call[Log Call and Add 50 THB]
    Action -->|Visit| Visit[Log Visit and Add 250 THB]
    Action -->|Promise| PTP[Record Promise to Pay]
    Action -->|No Contact| Retry[Schedule Retry]

    Call --> Check[Check Payment Status]
    Visit --> Check
    PTP --> Check
    Retry --> Check

    Check --> Paid{Paid After Follow-Up?}
    Paid -->|Yes| Update
    Paid -->|No| Aging[Escalate by Aging Bucket]
    Aging --> Task
```

### Why This Process Is Cost-Efficient

- Automatic due calculation removes repetitive manual work.
- Scheduled reminders reduce staff time spent on basic follow-up.
- Exception-based payment verification reduces manual slip checking.
- Rule-based task assignment lowers branch coordination overhead.
- Automatic fee application avoids manual recalculation mistakes.
- Standardized follow-up logging improves reporting without extra admin work.

### Why This Process Is Time-Efficient

- Daily auto-generated worklists let staff start collections immediately.
- Automated reminders contact customers earlier and more consistently.
- Immediate ledger update reduces reconciliation delay.
- Promise-to-pay tracking reduces missed follow-up timing.
- Aging-based escalation helps staff focus on the highest-risk cases quickly.

### Key Design Principles

- **Automate first**: System should automate all repeatable calculations and reminders.
- **Exception-based review**: Staff should review only unmatched payments or high-risk cases.
- **Task-driven operation**: Collectors should work from assigned queues, not ad hoc lists.
- **Mobile-first field work**: Visits should be logged from mobile devices in real time.
- **Full traceability**: Every payment, follow-up action, and status change must be auditable.
- **Shared data foundation**: Collection data should support dashboards, accounting, branch KPI, and audit.

### Recommended Future Enhancements

- Auto-reconciliation with bank statement data.
- Collector performance scoring.
- Predictive risk scoring for likely delinquency.
- Integration with legal follow-up workflows for severe delinquency cases.

### Target Outcome

The optimized collection process should lower manual effort, shorten recovery cycles, improve payment accuracy, standardize branch operations, and provide reliable collection data for management, accounting, and audit.
