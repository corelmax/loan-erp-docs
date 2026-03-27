# System Analysis

## Proposal Executive Reports and Dashboard Technology

### Purpose

Define a practical technology proposal for executive reports and dashboard that supports fast management visibility, consistent KPI calculation, drill-down analysis, and low-maintenance reporting operations.

### Proposed Technology

The executive reporting solution should use a centralized reporting architecture that gathers data from onboarding, collection, visit follow-up, approval, and disbursement processes into a consistent management dashboard with strong KPI governance.

### Proposed Technology Baseline

- **Frontend**: `Next.js`
- **Backend and API Services**: `Go` with `Encore.go`
- **Deployment Platform**: `GCP`
- **Primary Database**: `PostgreSQL`
- **Cache**: `Redis`
- **Edge and Delivery**: `Cloudflare`

### Technology Objectives

- Provide one trusted source of KPI data for executives and managers.
- Reduce manual spreadsheet preparation and repeated report consolidation.
- Support dashboard drill-down from company level to branch and user level.
- Support daily, weekly, and monthly report generation.
- Allow alerting on risks, SLA breaches, and abnormal performance.
- Keep infrastructure and support cost practical for the organization size.

### Recommended Technology Stack

#### Data Sources

- **Core Loan System**: Source for onboarding, approval, disbursement, and portfolio data.
- **Collection Module**: Source for due amount, collected amount, overdue data, promise-to-pay, and recovery metrics.
- **Visit Module**: Source for field visit performance and collector activity.
- **Self-Service Module**: Source for customer interaction and usage metrics when needed.

#### Data Integration Layer

- **Reporting Data Pipeline**: Scheduled process to extract, clean, transform, and load operational data into reporting structures.
- **Data Validation Rules**: Controls to detect missing values, duplicated records, KPI mismatches, and status inconsistencies.
- **Refresh Scheduling**: Near-real-time or scheduled refresh depending on metric criticality.

#### Reporting Database

- **Relational Reporting Database**: `PostgreSQL` optimized for KPI queries, trend analysis, branch comparison, and drill-down reporting.
- **KPI Tables and Aggregates**: Pre-calculated summary tables for executive dashboards to improve speed and consistency.
- **Historical Snapshot Storage**: Keep daily or monthly snapshots for trend and period comparison.

#### Cache

- **Redis Cache**: Use `Redis` for dashboard query acceleration, KPI snapshot caching, and alert evaluation support.

#### KPI and Semantic Layer

- **KPI Definition Layer**: Standard business definitions for all executive metrics such as NPL ratio, collection rate, approval rate, and turnaround time.
- **Semantic Reporting Layer**: Common metric model so dashboards and reports use the same calculations.
- **Access Rules**: Restrict visibility by role, branch scope, or management level.

#### Dashboard and Reporting Layer

- **Executive Dashboard**: Web-based dashboard for summary KPIs, trends, branch comparisons, and drill-down.
- **Management Reporting Screens**: Additional filtered views for branch managers and department heads.
- **Scheduled Report Generator**: Produce daily, weekly, and monthly reports automatically.

#### Alerts and Notifications

- **Threshold Alert Engine**: Trigger alerts when KPI thresholds are breached.
- **Executive Notification Service**: Send summary alerts by email, `Line`, or other approved channels.
- **Exception Queue**: Log unusual KPI movements and data-quality warnings for review.

#### Audit and Governance

- **Audit Logging**: Track report generation, data refresh time, KPI definition updates, and dashboard access.
- **Data Governance Controls**: Version control for KPI logic, report templates, and threshold settings.

### Cost-Efficient Technology Approach

- Reuse data from core operational systems instead of building duplicate reporting processes.
- Use scheduled reporting pipelines before investing in complex real-time analytics.
- Pre-calculate summary metrics to reduce heavy dashboard query cost.
- Use a centralized reporting database instead of separate branch spreadsheets.
- Keep KPI definitions standardized to reduce repeated report reconciliation work.

### Time-Efficient Delivery Approach

- Deliver top executive KPIs first, then add deeper drill-down and branch comparisons.
- Build the reporting data model around the most important business questions from management.
- Start with daily refresh for most metrics and add more frequent refresh only where needed.
- Reuse the same KPI model for dashboard, scheduled reports, and management reviews.

### Suggested Phase 1 Technology Scope

- Reporting data pipeline.
- Central reporting database.
- Executive KPI dashboard.
- Branch comparison dashboard.
- Daily, weekly, and monthly scheduled reports.
- KPI definition layer.
- Basic threshold alerts.

### Suggested Phase 2 Technology Scope

- Near-real-time data refresh for critical KPIs.
- Forecasting and trend prediction.
- AI-assisted anomaly detection.
- Advanced self-service analytics for executives.
- Mobile executive dashboard.

### Technology Recommendation Summary

The most suitable approach is a centralized reporting platform with a `Next.js` dashboard frontend, `Encore.go` backend services on `GCP`, `PostgreSQL` for reporting data, `Redis` for dashboard caching, and `Cloudflare` for secure delivery. This approach provides the best balance of cost efficiency, implementation speed, KPI consistency, and future scalability for executive reporting.
