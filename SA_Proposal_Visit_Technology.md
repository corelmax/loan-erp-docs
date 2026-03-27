# System Analysis

## Proposal Visit Follow-Up Technology

### Purpose

Define a practical technology proposal for the visit follow-up process that supports cost-efficient field operations, time-efficient task execution, reliable visit evidence, and future integration with collection and legal workflows.

### Proposed Technology

The visit follow-up solution should use low-maintenance, mobile-first technology that helps collectors receive assigned routes, execute visits in the field, capture reliable evidence, and synchronize results back to the central system with minimal delay and support cost.

### Proposed Technology Baseline

- **Frontend**: `Next.js`
- **Backend and API Services**: `Go` with `Encore.go`
- **Deployment Platform**: `GCP`
- **Primary Database**: `PostgreSQL`
- **Cache**: `Redis`
- **Edge and Delivery**: `Cloudflare`

### Technology Objectives

- Keep implementation and maintenance cost low.
- Support mobile-first field operations for collectors.
- Reduce travel waste through route-based task assignment.
- Capture reliable visit evidence including photo, location, timestamp, and signature.
- Provide real-time or near-real-time visit status updates for supervisors and management.
- Allow phased expansion into route optimization, legal escalation, and advanced field analytics.

### Recommended Technology Stack

#### Frontend

- **Web Application**: Responsive `Next.js` web app for supervisors, branch staff, and management to plan and monitor visit tasks.
- **Mobile-Friendly Field Interface**: Mobile-first screens for collectors to receive visit assignments, check in, capture visit results, take photos, and collect customer signatures.
- **Supervisor Dashboard**: Task allocation, route overview, exception monitoring, and visit completion tracking.

#### Backend

- **Application Server**: `Encore.go` services for visit task creation, route-based assignment, promise-to-pay recording, evidence validation, and status updates.
- **Workflow Engine**: Status-driven orchestration for assigned, in progress, completed, retry, promise-to-pay, failed contact, and escalated visits.
- **Rules Engine**: Configurable rules for visit eligibility, prioritization, retry timing, escalation, and mandatory evidence requirements.

#### Database

- **Relational Database**: `PostgreSQL` for visit tasks, routes, customer accounts, visit outcomes, promise-to-pay records, and collector assignments.
- **Audit Logging**: Separate logging for collector actions, status changes, location check-ins, evidence uploads, and supervisor review.

#### Cache

- **Redis Cache**: Use `Redis` for route-assignment cache, temporary field sync support, and high-frequency mobile session data.

#### Location and Mapping

- **Geo-Location Service**: Capture collector check-in location and compare with target visit area.
- **Map Integration**: Display customer location, route grouping, and collector navigation support.
- **Route Planning Support**: Basic grouping by branch and area in phase 1, with optional route optimization in later phases.

#### Document and Evidence Storage

- **File Storage**: Central storage for customer photos, visit photos, and supporting evidence files.
- **Signature Storage**: Secure storage for mobile-screen signature images linked to the same visit or promise-to-pay record.
- **Metadata Indexing**: Store timestamp, collector, account number, visit result, GPS location, and evidence type.

#### Mobile Capture Capabilities

- **Photo Capture**: Capture customer photo as proof of visit.
- **Mobile-Screen Signature**: Capture customer acknowledgment for promise-to-pay records.
- **Offline Support**: Allow temporary local capture when signal is weak, with sync when connection returns.
- **Timestamp and Device Tracking**: Record visit time and source device for audit.

#### Notifications

- **Task Notifications**: Notify collectors when new visit tasks are assigned or rescheduled.
- **Reminder Integration**: Trigger follow-up reminders from promise-to-pay outcomes back into the collection process.
- **Supervisor Alerts**: Notify supervisors about missing evidence, repeated failed visits, or high-risk escalations.

#### Reporting and Dashboard Layer

- **Visit Dashboard**: Dashboard for assigned visits, completed visits, failed contacts, promise-to-pay cases, and escalations.
- **Collector Productivity View**: Performance by collector, branch, route, and visit outcome.
- **Exception Monitoring**: Highlight suspicious patterns such as repeated check-ins without evidence or frequent unsigned promises.

#### Integration Layer

- **Collection System Integration**: Sync visit results, promise-to-pay records, and on-site payment updates into the collection workflow.
- **Accounting and Audit Integration**: Export evidence-backed follow-up records for audit and management reporting.
- **API-Ready Service Layer**: Support future integration with legal case management, CRM, mapping providers, and analytics systems.

### Cost-Efficient Technology Approach

- Use a single web platform with mobile-responsive field screens instead of building separate native applications in the first phase.
- Start with simple area-based route grouping before investing in advanced route-optimization tools.
- Use managed `GCP` storage for photos and signatures instead of on-premise document handling.
- Use configurable workflow and rules instead of custom branch-by-branch logic.
- Review only exception cases to reduce supervisor workload.

### Time-Efficient Delivery Approach

- Deliver core mobile visit capability first: task assignment, check-in, photo capture, signature capture, result submission, and sync to collection records.
- Reuse centralized customer and account data from the collection platform.
- Keep visit result categories standardized so staff can work quickly in the field.
- Prioritize offline-ready capture for branches with weak connectivity.

### Suggested Phase 1 Technology Scope

- `Next.js` responsive web application.
- Mobile-friendly field visit screens.
- Central relational database.
- Visit task assignment and status tracking.
- Geo-location check-in.
- Customer photo capture.
- Mobile-screen signature capture.
- Promise-to-pay record storage.
- Supervisor dashboard and exception alerts.

### Suggested Phase 2 Technology Scope

- Advanced route optimization.
- Offline-first mobile enhancement.
- Collector navigation integration.
- Repeat-visit heatmap by area.
- Fraud or anomaly detection for field evidence.
- Legal handoff integration for unresolved delinquency visits.

### Technology Recommendation Summary

The most suitable approach is a centralized `Next.js` visit frontend with `Encore.go` backend services deployed on `GCP`, using `PostgreSQL` for primary data, `Redis` for cache, and `Cloudflare` for edge delivery and protection, with geo-location support and centralized evidence storage. This approach provides the best balance of cost efficiency, implementation speed, operational control, and future scalability for field visit operations.
