# System Analysis

## Optimized Customer Onboarding Flow

### Purpose

Design a customer onboarding flow that minimizes manual work, shortens approval time, reduces branch operating cost, and preserves necessary credit and compliance controls.

### Objectives

- Reduce duplicate data entry across branches.
- Shorten turnaround time from application to approval.
- Lower operating cost by routing only necessary cases to manual review.
- Standardize onboarding steps across all branches.
- Improve data quality for reporting, KPI tracking, and downstream processes.

### Proposed Optimized Flow

1. **Application Initiation**
   - Customer starts the application through a digital channel such as mobile form, Line-assisted form, or branch staff entry.
   - Staff-assisted entry should use the same system as customer self-service to avoid duplicate workflows.

2. **Single Data Capture**
   - System records core information once:
     - Customer identification data.
     - Contact details.
     - Requested loan amount.
     - Loan purpose.
     - Branch.
     - Agent or referral code.
     - Collateral and land title details.

3. **Document Collection**
   - Required documents are uploaded or captured into the system:
     - ID card.
     - House registration.
     - Bank book copy.
     - Land appraisal document.
     - Cadastral map when available.
   - The system should validate document completeness before allowing submission.

4. **Automated Pre-Screening**
   - The system performs initial validation:
     - Mandatory field check.
     - Duplicate customer/application check.
     - Service area validation.
     - Policy threshold check based on requested amount.
     - Basic completeness and consistency review.

5. **Auto-Routing by Case Type**
   - The system routes applications into two processing lanes:
     - **Fast Lane**: Loan less than `100,000 THB`, complete documents, no risk flags.
     - **Inspection Lane**: Loan greater than or equal to `100,000 THB`, incomplete data, or risk/collateral exception.

6. **Fast Lane Processing**
   - For small and clean cases, the system calculates a provisional credit recommendation using appraisal and policy rules.
   - The case is sent directly to the approval queue with a summarized decision view.

7. **Inspection Lane Processing**
   - The system creates a field inspection task for staff.
   - Inspection task should include a structured checklist:
     - Verify deed matches physical site.
     - Check boundary markers and land condition.
     - Check excavation and pond conditions.
     - Capture geo-tagged photos.
     - Record timestamp and visit outcome.

8. **Automated Credit Recommendation**
   - The system computes a recommended loan amount based on:
     - Appraisal value.
     - Configured loan-to-value policy.
     - Collateral adjustments from inspection results.
     - Internal score or rule-based risk classification.

9. **Approval Review**
   - Approver reviews a single summarized screen instead of reviewing fragmented messages or documents.
   - Summary should include:
     - Applicant profile.
     - Collateral details.
     - Inspection result if applicable.
     - Credit recommendation.
     - Exceptions and risk flags.

10. **Accounting Handover**
    - Once approved, the system creates a structured handover to accounting with:
      - Approved amount.
      - Bank transfer details.
      - Customer receiving account.
      - Broker commission flag if applicable.
      - Audit log and approval record.

11. **Disbursement Preparation**
    - Accounting confirms the case in the system.
    - The system prepares data for export or posting to `Express` and payment execution workflows.

12. **Customer Notification**
    - Customer receives automatic status updates for:
      - Submission received.
      - Pending inspection.
      - Approved or rejected.
      - Disbursement completed.

### New Onboarding Process Flowchart

```mermaid
graph TD
    Start[Start Application] --> Entry[Self-Service or Staff Entry]
    Entry --> Capture[Capture Customer and Loan Data]
    Capture --> Docs[Upload Documents]
    Docs --> Validate{Docs Complete?}

    Validate -->|No| Return[Return for Correction]
    Return --> Docs
    Validate -->|Yes| Prescreen[Run Pre-Screening]

    Prescreen --> Dup{Duplicate or Policy Issue?}
    Dup -->|Yes| Reject[Reject or Manual Review]
    Dup -->|No| Service{In Service Area?}

    Service -->|No| Reject
    Service -->|Yes| Route{Fast Lane Eligible?}

    Route -->|Yes| FastLane[Fast Lane]
    FastLane --> FastCalc[Auto Credit Recommendation]
    FastCalc --> ApproveQueue[Approval Queue]

    Route -->|No| InspectLane[Inspection Lane]
    InspectLane --> Task[Create Inspection Task]
    Task --> Visit[Site Visit and Photo Check]
    Visit --> InspectCalc[Recalculate Credit]
    InspectCalc --> ApproveQueue

    ApproveQueue --> Review{Approver Decision}
    Review -->|Reject| NotifyReject[Notify Rejection]
    Review -->|Approve| Handover[Handover to Accounting]

    Handover --> Prepare[Prepare Express and Payment]
    Prepare --> Disburse[Process Disbursement]
    Disburse --> NotifyApprove[Notify Approval and Disbursement]
```

### Why This Flow Is Cost-Efficient

- One-time data capture reduces repeated branch work.
- Automated validation reduces manual checking effort.
- Small, low-risk cases can be processed faster with fewer staff touches.
- Inspection resources are used only for cases that require field verification.
- Structured approvals reduce time spent chasing information through chat and paper.
- Standardized workflow lowers training overhead and branch inconsistency.

### Why This Flow Is Time-Efficient

- Early validation prevents incomplete applications from entering the queue.
- Fast-lane routing accelerates simple cases.
- Auto-generated credit recommendations reduce back-and-forth review.
- Task-based inspection management shortens coordination delays.
- Automatic notifications reduce customer follow-up calls and staff interruptions.

### Key Design Principles

- **Single source of truth**: All onboarding data must be stored in the system, not in chat threads.
- **Exception-based processing**: Human effort should focus on flagged or high-value cases.
- **Mobile-first operation**: Branch staff and inspectors should be able to complete work on mobile devices.
- **Role-based task queues**: Each role should see only its assigned work.
- **Traceability**: Every step should generate timestamps, user logs, and status history.
- **Reusability**: Onboarding data should feed downstream modules such as disbursement, collections, reporting, commissions, and audit.

### Recommended Future Enhancements

- Customer self-service application form.
- Agent referral and tracking code support.
- Credit scoring integration.
- KYC integration with relevant authorities.
- SLA tracking for each onboarding stage.
- Dashboard for approval funnel and processing time.

### Target Outcome

The optimized onboarding flow should reduce operational cost, improve speed and consistency across branches, and establish structured digital data for reporting, compliance, and future automation.
