# System Analysis

## Proposal Onboarding Technology

### Purpose

Define a practical technology proposal for the onboarding system that supports cost-efficient operations, time-efficient processing, mobile usage, and future integration.

### Proposed Technology

The onboarding solution should use practical, low-maintenance technology that supports branch operations, mobile field work, and future integration without requiring high infrastructure cost.

### Proposed Technology Baseline

- **Frontend**: `Next.js`
- **Backend and API Services**: `Go` with `Encore.go`
- **Deployment Platform**: `GCP`
- **Primary Database**: `PostgreSQL`
- **Cache**: `Redis`
- **Edge and Delivery**: `Cloudflare`

### Technology Objectives

- Keep implementation and maintenance cost low.
- Support mobile usage for branch staff and inspectors.
- Enable fast delivery of onboarding and approval features.
- Provide structured data for reporting and integration.
- Allow phased expansion into KYC, scoring, payments, and collections.

### Recommended Technology Stack

#### Frontend

- **Web Application**: Responsive `Next.js` web app for branch staff, approvers, accounting, and management.
- **Mobile-Friendly UI**: Mobile-first screens for field inspection and branch operations.
- **Customer Application Channel**: Public onboarding form accessible by link, QR code, or Line.

#### Backend

- **Application Server**: `Encore.go` services implementing onboarding, validation, routing, approval, and audit trail.
- **Workflow Engine**: Status-based process orchestration for fast lane, inspection lane, approval, and accounting handover.
- **Rules Engine**: Configurable policy checks for loan amount thresholds, service area, document completeness, and credit recommendation rules.

#### Database

- **Relational Database**: `PostgreSQL` for customer, application, collateral, document, inspection, approval, and disbursement data.
- **Audit Logging**: Separate logging structure for user actions, status changes, and approval history.

#### Cache

- **Redis Cache**: Use `Redis` for session caching, short-lived workflow state, rate limiting support, and frequently accessed lookup data.

#### Document and Media Storage

- **File Storage**: Central storage for uploaded documents, site photos, and supporting evidence.
- **Metadata Indexing**: Store file references, upload timestamps, document type, and related application number.

#### Notifications

- **Line Integration**: For customer status updates and possibly staff task alerts.
- **SMS Fallback**: For customers who do not use Line.

#### Integration Layer

- **Excel Export Module**: For compatibility with `Express` accounting in the first phase.
- **API-Ready Service Layer**: To support later integration with KYC providers, payment gateways, and legal systems such as `P-Law`.

### Cost-Efficient Technology Approach

- Use a single web platform instead of separate desktop and mobile systems.
- Start with responsive web screens instead of building native mobile apps.
- Use export-based integration with `Express` before investing in direct real-time integration.
- Implement rules-based automation first, and add advanced scoring later.
- Use managed `GCP` infrastructure to reduce internal IT support overhead.

### Time-Efficient Delivery Approach

- Deliver in phases, starting with digital application, document upload, approval routing, and accounting handover.
- Reuse a shared data model across onboarding, reporting, and future collections modules.
- Build role-based task queues early to reduce coordination delays.
- Keep workflow statuses simple and explicit so branch users can adopt the system quickly.

### Suggested Phase 1 Technology Scope

- `Next.js` responsive web application.
- Central relational database.
- Document upload and storage.
- Pre-screening and fast-lane routing.
- Inspection task management.
- Approval dashboard.
- Accounting handover and `Express` export.
- Line or SMS status notification.

### Suggested Phase 2 Technology Scope

- Credit scoring engine.
- KYC integration.
- Agent portal and referral tracking.
- SLA dashboard.
- Branch and management KPI dashboards.
- Payment channel integration.

### Technology Recommendation Summary

The most suitable approach is a centralized `Next.js` onboarding frontend with `Encore.go` backend services deployed on `GCP`, using `PostgreSQL` for primary data, `Redis` for cache, and `Cloudflare` for edge delivery and protection. This approach provides the best balance of cost efficiency, implementation speed, operational control, and future scalability.
