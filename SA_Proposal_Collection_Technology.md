# System Analysis

## Proposal Collection Technology

### Purpose

Define a practical technology proposal for the collection system that supports cost-efficient operations, time-efficient recovery, mobile field work, QR payment handling, and future integration.

### Proposed Technology

The collection solution should use low-maintenance technology that automates due calculation, reminders, payment verification, follow-up management, and audit logging without creating high infrastructure or support cost.

### Proposed Technology Baseline

- **Frontend**: `Next.js`
- **Backend and API Services**: `Go` with `Encore.go`
- **Deployment Platform**: `GCP`
- **Primary Database**: `PostgreSQL`
- **Cache**: `Redis`
- **Edge and Delivery**: `Cloudflare`

### Technology Objectives

- Keep implementation and maintenance cost low.
- Automate repetitive collection calculations and reminders.
- Support QR payment verification and payment fee handling.
- Support mobile usage for collectors and field visits.
- Provide accurate, real-time collection data for accounting and management.
- Allow phased expansion into scoring, legal escalation, and deeper payment integration.

### Recommended Technology Stack

#### Frontend

- **Web Application**: Responsive `Next.js` web app for branch staff, collectors, supervisors, accounting, and management.
- **Mobile-Friendly Collection Screens**: Mobile-first interfaces for follow-up actions, field visits, and payment review.
- **Customer Payment Channel**: QR payment links or QR payment references delivered through `Line` or `SMS`.

#### Backend

- **Application Server**: `Encore.go` services for due calculation, payment validation, follow-up routing, promise-to-pay tracking, and ledger updates.
- **Workflow Engine**: Status-driven orchestration for due, near due, overdue, follow-up, promise-to-pay, and escalated accounts.
- **Rules Engine**: Configurable rules for late fee calculation, collection fee calculation, aging bucket escalation, and payment allocation priority.
- **Notification Service**: Automated reminder and follow-up notification service for `Line` and `SMS`.

#### Database

- **Relational Database**: `PostgreSQL` for contracts, schedules, balances, payment records, reminders, follow-up logs, promise-to-pay records, and aging status.
- **Audit Logging**: Separate logging for user actions, payment confirmations, status transitions, and fee applications.

#### Cache

- **Redis Cache**: Use `Redis` for due-list caching, notification scheduling support, and high-frequency read optimization.

#### Payment Integration

- **QR Payment Gateway Integration**: Support for QR payment creation, transaction callback, transaction status query, and reconciliation reference capture.
- **Fee Handling Logic**: Support for gross amount, gateway fee, net amount received, and rule-based fee allocation.
- **Exception Queue**: Queue for unmatched, failed, partial, duplicate, or suspicious QR payment transactions.

#### Document and Evidence Storage

- **File Storage**: Central storage for field-visit photos, collection evidence, and supporting attachments.
- **Metadata Indexing**: Store file references, timestamp, collector, visit type, and linked account number.

#### Notifications

- **Line Integration**: For near-due reminders, overdue reminders, and selected follow-up communications.
- **SMS Fallback**: For customers not reachable through Line or when required by policy.

#### Reporting and Dashboard Layer

- **Collection Dashboard**: Dashboard for due amount, overdue amount, recovery rate, broken promise-to-pay cases, and collector productivity.
- **Branch and Collector Views**: Performance breakdown by branch, collector, aging bucket, and payment channel.

#### Integration Layer

- **Accounting Export Module**: Structured export for downstream accounting processes and reconciliation.
- **API-Ready Service Layer**: Support future integration with legal workflows, payment providers, CRM, and management reporting systems.

### Cost-Efficient Technology Approach

- Use a single web platform instead of separate systems for branch, collector, and supervisor roles.
- Use responsive mobile web instead of native collector apps in the first phase.
- Integrate QR payment gateway first to reduce manual verification workload.
- Automate reminders and task routing before investing in advanced analytics.
- Use managed infrastructure and managed messaging providers to reduce operational support cost.

### Time-Efficient Delivery Approach

- Deliver in phases, starting with due calculation, notifications, QR payment verification, follow-up task management, and dashboard visibility.
- Reuse customer, contract, and payment data across collection, accounting, and reporting modules.
- Keep workflow statuses simple so users can adopt the system quickly.
- Prioritize exception-based review so staff handle only cases that need intervention.

### Suggested Phase 1 Technology Scope

- `Next.js` responsive web application.
- Central relational database.
- Daily due and overdue calculation engine.
- `Line` and `SMS` reminder service.
- QR payment gateway integration.
- Payment exception queue.
- Follow-up task management.
- Promise-to-pay tracking.
- Collection dashboard and accounting export.

### Suggested Phase 2 Technology Scope

- Predictive delinquency scoring.
- Auto-reconciliation with bank settlement files.
- Collector performance scoring.
- Advanced branch KPI dashboard.
- Legal escalation workflow integration.
- Customer self-service balance and payment inquiry.

### Technology Recommendation Summary

The most suitable approach is a centralized `Next.js` collection frontend with `Encore.go` backend services deployed on `GCP`, using `PostgreSQL` for primary data, `Redis` for cache, and `Cloudflare` for edge delivery and protection. This approach gives the best balance of cost efficiency, implementation speed, operational control, and future scalability for the collection process.
