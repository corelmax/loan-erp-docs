# System Analysis

## Proposal Optimized Approval and Loan Disbursement Process

### Purpose

Design a simple approval and loan disbursement process that reduces delay, keeps fund release under control, and applies a practical maker-checker pattern through `accountant preparation` and `approver release`.

### Objectives

- Separate preparation, approval, and fund-release duties to reduce control risk.
- Reduce manual handoff delays between approval and accounting.
- Standardize approval and disbursement across branches.
- Ensure every transfer-out action is fully traceable and auditable.
- Prevent unauthorized or incomplete disbursement.
- Improve turnaround time from approved loan to actual transfer.

### Proposed Approval and Disbursement Flow

1. **Loan Approval**
   - Authorized approver approves the loan.
   - Approval must clearly state:
     - Approved amount.
     - Customer receiving account.
     - Any special condition.

2. **Disbursement List Preparation**
   - Accountant acts as the `maker`.
   - Accountant views the list of approved loans waiting for disbursement.
   - Accountant prepares the disbursement list by confirming:
     - Approved amount.
     - Customer bank account.
     - Required documents are complete.

3. **System Validation**
   - Before file generation, the system checks:
     - Loan approval exists.
     - Amount matches the approved amount.
     - Bank account is available.
     - Transfer is not duplicated.

4. **KTB File Generation**
   - System generates the transfer file in the format accepted by `KTB Internet Banking`.
   - Accountant downloads the file and imports it into `KTB Internet Banking`.

5. **Preparing Transfer Status**
   - After importing the file into `KTB Internet Banking`, accountant marks the disbursement list status as `preparing_transfer`.
   - This status means the transfer list is ready for approver action in KTB.

6. **Approver Review in KTB**
   - Approver acts as the `checker`.
   - Approver is notified or can view the list with status `preparing_transfer`.
   - Approver reviews and approves the transfers in `KTB Internet Banking`.

7. **Transferred Status**
   - After approval in `KTB Internet Banking`, staff marks the disbursement list status as `transferred`.
   - The system records:
     - Transfer status.
     - Transfer date and time.
     - Maker and checker history.
   - Customer receives confirmation automatically.

8. **Exception Handling**
   - Failed transfer, wrong account, rejected file, or changed data must go to exception review.
   - No exception should be bypassed without logged approval.

### Proposed Maker-Checker Pattern

The disbursement process should follow a strict maker-checker control model.

### Roles

- **Approver**: Approves the loan and approves transfer in `KTB Internet Banking`.
- **Accountant / Maker**: Prepares the disbursement list and generates the KTB file.
- **Checker**: The transfer approver in `KTB Internet Banking`.

### Core Control Rules

- The same user must not act as both maker and checker for the same transfer batch.
- Approved amount and receiving account must come from the approved loan record.
- Accountant can prepare and generate the KTB file, but cannot act as final transfer approver in KTB.
- Transfer list must be marked `preparing_transfer` only after file import to KTB.
- Transfer list must be marked `transferred` only after approval is completed in KTB.
- Every preparation, status change, and transfer confirmation must be timestamped and logged.

### Recommended Control Rule

- Normal cases should use one accountant as maker and one approver as checker.
- High-value or exception cases may require an additional approval.
- Changed bank account after approval must require re-verification.

### New Approval and Disbursement Flowchart

```mermaid
graph TD
    Start[Loan Approved] --> List[Accountant View List]
    List --> Maker[Prepare List]
    Maker --> Validate[Validate Request]
    Validate --> Valid{Valid Complete?}

    Valid -->|No| Return[Return to Maker]
    Return --> Maker
    Valid -->|Yes| File[Generate KTB File]
    File --> Import[Import to KTB]
    Import --> Preparing[Mark Preparing Transfer]
    Preparing --> Checker[Approver Review in KTB]
    Checker --> Approved{Approved in KTB?}
    Approved -->|No| Return
    Approved -->|Yes| Transfer[Mark Transferred]
    Transfer --> Notify[Notify Customer]
```

### Why This Process Is Cost-Efficient

- Standardized maker-checker workflow reduces costly operational errors and fraud exposure.
- File generation from system data reduces manual banking-entry effort.
- Queue-based processing reduces coordination effort between approver and accountant.
- Separate commission handling reduces reconciliation complexity.
- Exception-based review allows managers to focus only on abnormal cases.

### Why This Process Is Time-Efficient

- Accountant prepares transfer in batch instead of one-by-one manual entry.
- System validation catches issues before human review.
- Approver reviews only lists already prepared in KTB.
- Status updates improve customer communication and accounting speed.

### Key Design Principles

- **Segregation of duties**: Accountant prepares, approver releases.
- **No transfer without approval**: Fund release must be blocked until control steps are complete.
- **Single source of truth**: Approval and disbursement data must come from the same core system.
- **Exception-based control**: Normal cases should move quickly; abnormal cases should be escalated.
- **Full traceability**: Every user action must be auditable.
- **Controlled change management**: Any bank-account change must force re-review.

### Recommended Future Enhancements

- Direct integration with `KTB Internet Banking` status feedback.
- Auto-reconciliation of successful and failed transfers.
- Dual checker rule for very high-value disbursement.
- Dashboard for approval turnaround and transfer SLA.

### Target Outcome

The optimized approval and loan disbursement process should let accountant prepare transfer batches efficiently, let approver control final release in `KTB Internet Banking`, and provide a simple but reliable maker-checker model for loan transfer-out.
