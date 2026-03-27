# System Analysis

## Proposal Executive Reports and Dashboard

### Purpose

Design an executive reports and dashboard solution that gives management a fast, accurate, and actionable view of company performance across lending, collections, branch operations, and portfolio health.

### Objectives

- Give executives one clear company-wide view of performance.
- Reduce manual report preparation and spreadsheet consolidation.
- Support faster decision-making through real-time or near-real-time metrics.
- Allow management to compare branch, agent, and portfolio performance.
- Highlight risk, bottlenecks, and underperformance early.
- Provide drill-down visibility from summary level to branch and responsible user.

### Proposed Executive Dashboard Scope

The executive dashboard should focus on management decision-making, not day-to-day transaction processing. It should present high-level KPIs first, then allow drill-down into branch, agent, product, and time-period details.

### Proposed Dashboard Structure

#### 1. Executive Summary

Top-level view for management with the most important KPIs on one screen:

- Total outstanding principal.
- Total outstanding interest.
- Total disbursed this year.
- Total active debtors.
- NPL ratio.
- Collection rate.
- Average loan size.
- Applications, approvals, and disbursements this month.

#### 2. Loan Growth and Disbursement Dashboard

Show lending growth and approval performance:

- Number of applications.
- Number approved.
- Number disbursed.
- Approval rate.
- Rejection rate.
- Total disbursed amount.
- Average loan size.
- Trend by month.

#### 3. Portfolio Health Dashboard

Show the quality of the outstanding portfolio:

- Current portfolio value.
- `1-30 days overdue`.
- `30-90 days overdue`.
- `> 90 days overdue`.
- NPL ratio.
- Value at risk.
- Number of customers in each aging bucket.

#### 4. Collection Performance Dashboard

Show recovery efficiency and follow-up performance:

- Amount due this month.
- Amount collected this month.
- Collection rate.
- Overdue recovery amount.
- Promise-to-pay count.
- Broken promise-to-pay count.
- Field visit count.
- Follow-up productivity by branch and collector.

#### 5. Branch Performance Dashboard

Compare branches on key business and operational results:

- Applications by branch.
- Approval rate by branch.
- Disbursement amount by branch.
- Collection rate by branch.
- Overdue balance by branch.
- NPL ratio by branch.
- Processing turnaround time by branch.

#### 6. Agent or Staff Performance Dashboard

Compare performance of agents, branch staff, or collectors:

- Number of applications sourced.
- Approval conversion rate.
- Disbursed amount.
- Collection performance.
- Follow-up completion.
- Broken promise-to-pay rate.
- Productivity ranking.

#### 7. SLA and Process Monitoring Dashboard

Show process speed and bottlenecks:

- Average time from application to approval.
- Average time from approval to disbursement.
- Cases pending by workflow step.
- Aging of pending cases.
- SLA breach count by step and branch.

### Proposed Executive Reports

In addition to dashboards, management should be able to receive structured reports for review and audit.

#### Daily Reports

- Daily disbursement summary.
- Daily collection summary.
- Daily overdue movement.
- Daily branch exception report.

#### Weekly Reports

- Weekly application funnel.
- Weekly branch performance comparison.
- Weekly collection and visit follow-up summary.
- Weekly high-risk account report.

#### Monthly Reports

- Monthly management summary.
- Monthly portfolio health report.
- Monthly branch scorecard.
- Monthly agent or staff performance report.
- Monthly NPL and delinquency analysis.
- Monthly profitability summary.

### Proposed Filters and Drill-Down

The dashboard should support filtering by:

- Date range.
- Branch.
- Agent or collector.
- Loan product or contract type.
- Customer type.
- Aging bucket.
- Status.

Drill-down should allow:

- Company -> branch -> user.
- Summary KPI -> transaction list.
- Aging bucket -> affected customers.
- SLA breach -> pending case details.

### Proposed Alerts and Exceptions

Executives should not rely only on passive reports. The dashboard should highlight exceptions such as:

- NPL ratio above target.
- Collection rate below target.
- Branch with abnormal overdue increase.
- Large disbursement pending too long.
- High number of broken promises to pay.
- SLA breach above threshold.
- Unusual rejection or approval pattern.

### New Executive Dashboard Flowchart

```mermaid
graph TD
    Start[Collect Operational Data] --> Consolidate[Consolidate KPI Data]
    Consolidate --> Validate[Validate Metric Quality]
    Validate --> Dashboard[Show Executive Dashboard]
    Dashboard --> Summary[Executive Summary]
    Dashboard --> Lending[Lending and Disbursement]
    Dashboard --> Portfolio[Portfolio Health]
    Dashboard --> Collection[Collection Performance]
    Dashboard --> Branch[Branch Performance]
    Dashboard --> SLA[SLA Monitoring]
    Dashboard --> Alerts[Show Alerts and Exceptions]
```

### Why This Dashboard Is Cost-Efficient

- Reduces manual report preparation across branches.
- Reuses data already captured in onboarding, collection, visit, and disbursement workflows.
- Focuses executive users on summarized KPIs instead of custom ad hoc spreadsheets.
- Standardized dashboards reduce repeated report-request effort from management.

### Why This Dashboard Is Time-Efficient

- Executives can see the business situation immediately without waiting for manual reports.
- Drill-down reduces time spent asking branches for supporting detail.
- Exception alerts highlight issues early.
- Standard daily, weekly, and monthly reporting shortens management review cycles.

### Key Design Principles

- **Summary first**: Show top KPIs first, then allow drill-down.
- **Single source of truth**: Dashboard data must come from the same core operating system.
- **Actionable metrics**: Each KPI should support a management action.
- **Consistency**: KPI definitions must be standardized across all branches.
- **Exception visibility**: Risks and abnormal patterns should be highlighted clearly.
- **Role-based access**: Executives, managers, and branch users should see the right level of detail.

### Recommended Future Enhancements

- Executive mobile dashboard.
- Forecasting of disbursement, collection, and delinquency.
- Target vs actual scorecards.
- AI-assisted anomaly detection.
- Automated scheduled email or Line summary for executives.

### Target Outcome

The executive reports and dashboard solution should give management a clear and timely view of financial performance, portfolio health, collections, branch operations, and business risk, while reducing manual reporting effort and improving decision-making speed.
