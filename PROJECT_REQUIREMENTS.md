# Loan Management System Modernization
## Project Initiation Document

**Date:** 2026-01-03  
**Stakeholders:**  
- **Client Representative:** K.JOP  
- **System Analyst:** Anucha Petchagun  

---

## 1. Executive Summary
The organization, a financial services provider specializing in land loans with approximately 13 branches in North-East Thailand, seeks to modernize its loan management operations. The current manual and fragmented processes have led to inefficiencies, duplicate work, and difficulty in scaling. This project aims to deploy a centralized, cloud-based solution that streamlines end-to-end workflows, enhances reporting capabilities, ensures regulatory compliance, and supports future expansion while replacing the existing ShiftSoft system.

## 2. Business Objectives
*   **Process Optimization:** Eliminate redundant workflows and manual calculations aimed at reducing operational costs.
*   **Scalability:** Support business expansion through a robust cloud infrastructure.
*   **Data Integrity & Reporting:** Provide accurate, real-time dashboards for KPI, financial, and operational tracking.
*   **Compliance:** Ensure full adherence to DOPA, AMLO, BOT, NCB, and Revenue Department regulations.

## 3. Current Pain Points
*   **Operational Inefficiencies:** High dependency on manual processes (commission calculation, asset inspection, contracting) and unsystematic task delegation.
*   **Lack of Visibility:** Inability to track process bottlenecks or calculate accurate KPIs.
*   **Reporting Gaps:** Existing reports fail to meet business needs; lump-sum payments distort performance data.
*   **Field Operations:** Lack of tools for real-time field data collection (asset inspection, debt collection).
*   **Resource Constraints:** Single points of failure in branch staffing.

## 4. Proposed Solution: Functional Requirements

### 4.1. Core Loan Lifecycle Management
The system must support the complete lifecycle from application to closing.

#### A. Loan Application & Origination
*   **Digital Intake:** Digital application forms (replacing paper) with support for self-service customer applications and agent-assisted submissions.
*   **Document Management:** Storage for ID Cards, House Registration, Bank Books, Land Appraisal Docs, and Cadastral Maps.
*   **Assessment Logic:**
    *   *Micro-loans (<100k THB):* Auto-valuation using Treasury Dept appraisal prices.
    *   *Standard loans (≥100k THB):* Workflow for mandatory site inspection details (boundary verification, soil condition/pond assessment, photo evidence).
*   **Approval Workflow:** Multi-stage approval (Initial Assessment -> Review (Credit/Collateral/Area) -> Final Approval).

#### B. Accounting & Disbursement
*   **Integration:** Daily batch export/handover to **Express Accounting System** (Excel format).
*   **Disbursement:** Workflow integration with KTB Internet Banking for transfer setup and approval.
*   **Commission:** Automated broker commission calculation (1% upon approval).

#### C. Collection & Debt Management
*   **Installment Engine:** Automated calculation of Principal + Interest.
*   **Penalty Logic:** Automated Late Fee application.
*   **Compound Interest:** Support for compound interest accrual where applicable.
*   **Payment Processing:** Verification workflows for Bank Transfer slips and Cash receipts.

#### D. Loan Termination (Closing)
*   **Declining Balance Contracts:** Payoff = Outstanding Principal + Accrued Interest + 3% Penalty.
*   **Installment Contracts:** Payoff = Current Installment + Remaining Principal + 1,000 THB Fee.

### 4.2. Field Operations Module
*   **Mobile Tool:** Responsive web/mobile interface for Asset Inspectors and Debt Collectors.
*   **Features:** Geo-tagging/Check-in, Photo upload (proof of visit/asset), Timestamp recording, Visit status reporting.
*   **Debt Collection Fees:** Auto-apply fees based on method (50 THB for Call, 250 THB for Field Visit).

### 4.3. Reporting & Dashboards
The system must provide granular views (Overall, Per Branch, Per Agent) for:
*   **Financials:** Outstanding Principal/Interest, Yearly Disbursed, NIM, RoI, Cash Flow.
*   **Operations:** Conversion Funnel (App -> Approved -> Disbursed), Rejection Rates, Processing Times (SLA).
*   **Portfolio Health:** Aging Analysis (1-30, 30-90, >90 NPL), Customer Impact, Risk Value.
*   **Customer Insights:** Active Debtors, New vs. Recurring Repayment behaviors.

### 4.4. Compliance & Integrations
*   **Regulatory:** Integration/Check capability with DOPA, AMLO, BOT, NCB.
*   **Audit:** Comprehensive logging for Internal/External Auditors.
*   **Tax:** Reporting formats compliant with Revenue Department standards.
*   **Legal:** Data integration with **P-Law Form**.

## 5. Technical Architecture & Non-Functional Requirements
*   **Platform:** Web/Mobile Hybrid (Responsive Web Application).
*   **Infrastructure:** Cloud-native architecture.
*   **Concurrency:**
    *   Internal Staff: 20+ users.
    *   Customers: 200+ users.
    *   Agents: 5+ users.
*   **Scalability:** Architecture designed for horizontal scaling to support future branch expansion.

## 6. Process Workflows (Visual Definitions)

### 6.1. End-to-End Application Flow
```mermaid
graph TD
    Start[Customer Fills Application] --> Docs[Attach Documents]
    Docs -->|ID, House Reg, Bank Book, Appraisal, Map| Submit[Staff Submits via Line]
    Submit --> Assess{Initial Assessment}
    
    Assess -->|Loan < 100k| SmallLoan[Use Treasury Appraisal]
    SmallLoan --> LoanRatio[Loan 50-70% of Value]
    
    Assess -->|Loan >= 100k| SiteVisit[Staff Site Inspection]
    SiteVisit --> Verify[Verify Physical vs Deed]
    Verify --> Soil[Check Excavation/Ponds]
    Soil -->|Pond > 1 Ngan| Devalue[Appraise only 3 Ngan]
    Soil -->|Normal| Evidence[Collect Photos & Aerial Map]
    Evidence --> LoanRatio
    Devalue --> LoanRatio

    LoanRatio --> FinalApp{Final Approval}
    FinalApp -->|Review| Checks[Credit Score & Collateral Rating]
    Checks --> Area[Check Service Area]
    
    Area -->|Approved| Accounting[Forward to Accounting < 1:00 PM]
    Accounting --> Express[Record in Express System]
    Express --> KTBSetup[Setup KTB Transfer]
    KTBSetup --> KTBApprove[Final Transfer Approval]
    KTBApprove --> Transfer[Funds Transferred]
    
    Transfer --> Broker{Broker Involved?}
    Broker -->|Yes| Commission[Pay 1% Commission]
    Broker -->|No| End[Process Complete]
    Commission --> End
```

### 6.2. Collection Process
```mermaid
graph TD
    Start[Collection Cycle] --> Calc[Calc Installment]
    Calc --> PrincipalInterest[Principal + Interest]
    PrincipalInterest --> Late{Late Payment?}
    Late -->|Yes| Fee[Add Late Fees]
    Late -->|No| Type{Contract Type}
    Fee --> Type

    Type -->|Compound| Compound[Add Accrued Interest to Principal]
    Type -->|Normal| Notify[Notify Debtor]
    Compound --> Notify

    Notify --> Pay{Payment Channel}
    Pay -->|Cash| Rec[Receive Payment]
    Pay -->|Bank Transfer| Verify[Verify Slip]
    Rec --> End[Update Ledger]
    Verify --> End
```

### 6.3. Debt Follow-up Workflow
```mermaid
graph TD
    Start[Review Debtor List] --> Check[Identify Due Follow-ups]
    Check --> Call[Contact Customer]
    Call --> Log[Log Activity]
    
    Log --> Method{Method}
    Method -->|Phone Call| Fee1[Add 50 THB Fee]
    Method -->|Field Visit| Fee2[Add 250 THB Fee]
    
    Fee1 --> Update[Update Balance]
    Fee2 --> Update
```

### 6.4. Closing Account Workflow
```mermaid
graph TD
    Request[Request Closing] --> Type{Contract Type}
    
    Type -->|Declining Balance| Calc1[Calc Payoff]
    Calc1 --> P1[Principal + Accrued Interest]
    P1 --> Pen1[+ 3% Penalty]
    Pen1 --> Total1[Total Amount]
    
    Type -->|Installment Plan| Calc2[Calc Payoff]
    Calc2 --> P2[Current Installment + Remaining Principal]
    P2 --> Fee[+ 1,000 THB Fee]
    Fee --> Total2[Total Amount]
    
    Total1 --> Pay[Payment]
    Total2 --> Pay
    Pay --> Close[Close Account]
```

## 7. Constraints
*   **Legacy Replacement:** Must fully replace functionality of current **ShiftSoft SSC** system.
