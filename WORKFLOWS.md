# Operational Workflows

## 1. End-to-End Loan Application Process

```mermaid
graph TD
    Start[Customer Fills Application] --> Docs[Attach Documents]
    Docs -->|ID, House Reg, Bank Book, Appraisal, Map| Submit[Staff Submits via Line]
    Submit --> Assess{Initial Assessment by K.JOP}
    
    Assess -->|Loan < 100,000 THB| SmallLoan[Use Treasury Appraisal]
    SmallLoan --> LoanRatio[Loan 50-70% of Value]
    
    Assess -->|Loan >= 100,000 THB| SiteVisit[Staff Site Inspection]
    SiteVisit --> Verify[Verify Physical vs Deed]
    Verify --> Soil[Check Excavation/Ponds]
    Soil -->|Pond > 1 Ngan| Devalue[Appraise only 3 Ngan]
    Soil -->|Normal| Evidence[Collect Photos & Aerial Map]
    Evidence --> LoanRatio
    Devalue --> LoanRatio

    LoanRatio --> FinalApp{Final Approval by K.JOP's Father}
    FinalApp -->|Review| Checks[Credit Score & Collateral Rating]
    Checks --> Area[Check Service Area]
    
    Area -->|Approved| Accounting[Forward to Accounting before 1:00 PM]
    Accounting --> Express[Record in Express System]
    Express --> KTBSetup[Setup Transfer in KTB Netbank]
    KTBSetup --> KTBApprove[K.JOP Approves Transfer]
    KTBApprove --> Transfer[Transfer Funds to Customer]
    
    Transfer --> Broker{Broker Involved?}
    Broker -->|Yes| Commission[Pay 1% Commission]
    Broker -->|No| End[Process Complete]
    Commission --> End
```

## 2. Collection Process

```mermaid
graph TD
    Start[Start Collection Cycle] --> Calc[Calculate Installment]
    Calc --> PrincipalInterest[Principal + Interest]
    PrincipalInterest --> Late{Late Payment?}
    Late -->|Yes| Fee[Add Late Fees]
    Late -->|No| Type{Contract Type}
    Fee --> Type

    Type -->|Compound Interest| Compound[Add Accrued Interest to Principal]
    Type -->|Normal| Notify[Notify Debtor]
    Compound --> Notify

    Notify --> Pay{Payment Channel}
    Pay -->|Cash| Rec[Receive Payment]
    Pay -->|Bank Transfer| Verify[Staff Verifies Slip]
    Rec --> End[Update Ledger]
    Verify --> End
```

## 3. Debt Follow-up Process

```mermaid
graph TD
    Start[Review Debtor List] --> Check[Identify Due Follow-ups]
    Check --> Call[Contact Customer via Phone]
    Call --> Log[Record Follow-up Activity]
    
    Log --> Method{Follow-up Method}
    Method -->|Phone Call| Fee1[Add 50 THB Fee]
    Method -->|Field Visit| Fee2[Add 250 THB Fee]
    
    Fee1 --> Update[Update Customer Balance]
    Fee2 --> Update
```

## 4. Closing Account Process (การปิดบัญชี)

```mermaid
graph TD
    Request[Customer Requests Closing] --> Type{Contract Type}
    
    Type -->|Declining Balance| Calc1[Calculate Payoff]
    Calc1 --> Principal[Outstanding Principal]
    Principal --> Interest[+ Accrued Interest to Date]
    Interest --> Penalty[+ 3% Early Closing Penalty]
    Penalty --> Total1[Total Payoff Amount]
    
    Type -->|Installment Plan| Calc2[Calculate Payoff]
    Calc2 --> Current[Current Installment Amount]
    Current --> Remaining[+ Remaining Principal]
    Remaining --> Fee[+ 1,000 THB Closing Fee]
    Fee --> Total2[Total Payoff Amount]
    
    Total1 --> Pay[Receive Payment]
    Total2 --> Pay
    Pay --> Close[Close Account]
```
