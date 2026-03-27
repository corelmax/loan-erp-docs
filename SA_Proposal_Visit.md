# System Analysis

## Proposal Optimized Visit Follow-Up Process

### Purpose

Design a visit follow-up process that minimizes unnecessary travel, reduces manual reporting, improves collector productivity, and increases field recovery effectiveness with the best balance of cost efficiency and time efficiency.

### Objectives

- Reduce wasted field visits through better account prioritization.
- Reduce travel cost by grouping visits by area and route.
- Improve the quality and reliability of field visit evidence.
- Standardize visit procedures across branches.
- Improve recovery tracking, collector accountability, and management visibility.
- Create structured visit data for audit, dashboard, and legal follow-up.

### Proposed Optimized Visit Follow-Up Flow

1. **Daily Visit Candidate Generation**
   - The system generates a daily list of accounts eligible for field visit based on collection rules.
   - Candidate selection should consider:
     - Overdue bucket.
     - Broken promise-to-pay.
     - High-risk accounts.
     - Recent failed phone follow-up.
     - Branch responsibility area.

2. **Visit Prioritization**
   - The system scores and prioritizes visit candidates by:
     - Amount overdue.
     - Days overdue.
     - Collection history.
     - Distance from branch or collector route.
     - Probability of successful contact.
   - This ensures collectors visit the highest-value and most actionable cases first.

3. **Route-Based Task Assignment**
   - Visit tasks are grouped by geographic area to reduce travel time and fuel cost.
   - Supervisor assigns visit batches to collectors by branch, zone, and route.
   - The system should avoid duplicate assignment to multiple collectors.

4. **Pre-Visit Preparation**
   - Before leaving, collector receives:
     - Customer and account summary.
     - Outstanding amount.
     - Last follow-up result.
     - Promise-to-pay history.
     - Map location and visit notes.
   - This reduces time wasted on preparation and incomplete information.

5. **Mobile Check-In and Visit Execution**
   - Collector performs visit using mobile device.
   - The system should support:
     - Geo-location check-in.
     - Timestamp capture.
     - Visit status entry.
     - Photo upload as proof of visit.
     - Notes on customer condition and discussion outcome.

6. **Standardized Visit Result Capture**
   - Collector selects a standard result such as:
     - Met customer.
     - Did not meet customer.
     - Customer promised to pay.
     - Customer paid immediately.
     - Wrong address or customer moved.
     - Escalate case.
   - Applicable field visit fee is added automatically:
     - `250 THB` for field visit.

7. **On-Site Payment Handling**
   - If payment is received during the visit, collector records:
     - Cash received, or
     - QR payment completed by customer.
   - Payment should sync immediately or queue for sync once connectivity is available.

8. **Automatic Status Update**
   - After visit submission, the system updates:
     - Account collection status.
     - Follow-up history.
     - Promise-to-pay record if any.
     - Next action date.
     - Aging or escalation status if required.

9. **Supervisor Review and Exception Handling**
   - Supervisors review only exception cases such as:
     - Missing evidence.
     - Suspicious visit pattern.
     - Wrong location.
     - Repeated unsuccessful visits.
     - Customer dispute or complaint.

10. **Next-Step Automation**
    - Based on visit result, the system automatically creates the next step:
      - Close task if paid.
      - Schedule reminder if promise-to-pay was made.
      - Create retry visit if customer was absent.
      - Escalate to management or legal queue if serious delinquency continues.

### Proposed Promise-to-Pay Evidence Method

To keep reliable evidence of a customer's promise to pay, the system should require a structured promise-to-pay record instead of free-text notes only.

### Required Promise-to-Pay Evidence

- Promise date.
- Promised payment date.
- Promised amount.
- Payment method expected from customer such as cash or QR payment.
- Collector who recorded the promise.
- Timestamp of the agreement.
- Geo-location if the promise was collected during a field visit.
- Short summary note of the customer's statement.

### Recommended Evidence Options

The system should require both of the following evidence methods for promise-to-pay acknowledgment during field visit:

- **Photo evidence of customer**: Required as proof that the collector met the customer during the visit.
- **Sign on mobile screen**: Required as customer acknowledgment of the promise to pay details.

### Recommended Operational Rule

- Every promise to pay must be recorded in the system on the same day.
- During field visit, collector must first capture a photo of the customer as evidence of visit.
- After the photo is captured, the customer must sign on the mobile screen to acknowledge the promise-to-pay details.
- The system should store both the customer photo and signature in the same promise-to-pay record.
- If customer refuses to sign, the collector should save the visit record with customer photo, timestamp, location, and visit note, then mark the promise as unacknowledged.
- The system should auto-create a follow-up task for the promised payment date.
- If the promise is broken, the system should keep the original promise record for history and escalation review.

### Why This Evidence Method Is Practical

- Customer photo provides direct evidence that the visit actually occurred with the customer.
- Mobile-screen signature provides direct acknowledgment of the payment promise without requiring paper forms.
- Timestamp and location strengthen field-visit credibility.
- Stored promise history helps management identify chronic broken promises and improve escalation decisions.

### New Visit Follow-Up Process Flowchart

```mermaid
graph TD
    Start[Start Daily Visit Planning] --> List[Generate Visit Candidates]
    List --> Score[Prioritize by Risk and Value]
    Score --> Route[Group by Area and Route]
    Route --> Assign[Assign Visit Tasks]
    Assign --> Prep[Prepare Customer Visit Info]
    Prep --> Checkin[Mobile Check In]
    Checkin --> Visit[Perform Visit and Record Result]
    Visit --> Result{Visit Result}

    Result -->|Paid| Payment[Record Cash or QR Payment]
    Result -->|Promise| Promise[Record Promise to Pay]
    Result -->|Absent| Retry[Schedule Retry Visit]
    Result -->|Wrong Address| UpdateAddr[Flag Address Issue]
    Result -->|Escalate| Escalate[Escalate Case]

    Payment --> Update[Update Account and History]
    Promise --> Update
    Retry --> Update
    UpdateAddr --> Update
    Escalate --> Update

    Update --> Review{Exception Case?}
    Review -->|Yes| Supervisor[Supervisor Review]
    Review -->|No| End[Close or Continue Next Step]
    Supervisor --> End
```

### Why This Process Is Cost-Efficient

- Route-based batching reduces fuel cost and travel time.
- Visit prioritization prevents low-value or unnecessary field trips.
- Standardized result capture reduces supervisor rework.
- Mobile submission reduces paper handling and duplicate entry.
- Exception-based review means supervisors check only abnormal cases.

### Why This Process Is Time-Efficient

- Daily pre-generated visit tasks reduce manual planning time.
- Collectors receive all required account information before leaving.
- Real-time mobile updates reduce reporting delay after visits.
- Automatic next-step creation prevents cases from being forgotten.
- Structured results speed up follow-up, promise tracking, and escalation.

### Key Design Principles

- **Visit only when justified**: Field visits should be triggered by clear rules and business value.
- **Route before dispatch**: Travel optimization should happen before task assignment.
- **Mobile-first execution**: All visit work should be completed from mobile devices.
- **Evidence-based reporting**: Every visit should have timestamp, location, and result evidence.
- **Exception-based supervision**: Supervisors should review only unusual or risky field cases.
- **Integrated collection flow**: Visit follow-up must connect directly to payment, promise-to-pay, and escalation workflows.

### Recommended Future Enhancements

- Route optimization with map integration.
- Offline mobile support for low-signal areas.
- Digital signature or acknowledgment capture.
- Repeat visit heatmap by area.
- Collector productivity dashboard.
- Legal handoff integration for unresolved severe delinquency cases.

### Target Outcome

The optimized visit follow-up process should reduce travel cost, improve field collector productivity, increase recovery visibility, strengthen audit evidence, and ensure that field work is targeted only where it creates real collection value.
