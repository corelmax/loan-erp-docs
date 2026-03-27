# System Analysis

## Proposal Self-Service Technology

### Purpose

Define a practical technology proposal for the customer self-service area that supports cost-efficient service delivery, time-efficient customer interaction, secure access, and future integration with onboarding, collection, and account services.

### Proposed Technology

The self-service solution should use low-maintenance, mobile-friendly technology that allows customers to access common services, view account information, upload documents, receive notifications, and make QR payments without creating high operational overhead.

### Proposed Technology Baseline

- **Frontend**: `Next.js`
- **Backend and API Services**: `Go` with `Encore.go`
- **Deployment Platform**: `GCP`
- **Primary Database**: `PostgreSQL`
- **Cache**: `Redis`
- **Edge and Delivery**: `Cloudflare`

### Technology Objectives

- Keep implementation and maintenance cost low.
- Support mobile-first access for customers.
- Provide secure customer authentication and data protection.
- Enable fast delivery of self-service functions.
- Integrate with onboarding, collection, and notification workflows.
- Allow phased expansion into e-KYC, digital contract services, and customer support features.

### Recommended Technology Stack

#### Frontend

- **Customer Web Portal**: Responsive `Next.js` web application for self-service access from mobile and desktop browsers.
- **Mobile-Friendly UI**: Simplified customer interface for loan application, status tracking, balance inquiry, and QR payment access.
- **Line Entry Point**: Optional entry point from `Line` rich menu, message link, or notification link into the self-service portal.

#### Backend

- **Application Server**: `Encore.go` services for customer login, application submission, document handling, balance inquiry, QR payment access, and request routing.
- **Workflow Engine**: Status-driven orchestration for application updates, document re-submission, support requests, and customer-triggered service actions.
- **Rules Engine**: Configurable rules for which self-service functions are available by customer type, account status, or business policy.

#### Database

- **Relational Database**: `PostgreSQL` for customer accounts, self-service sessions, requests, notifications, application status, payment status, and audit history.
- **Audit Logging**: Separate logging for login activity, self-service actions, document uploads, payment requests, and profile update requests.

#### Cache

- **Redis Cache**: Use `Redis` for session storage, OTP flow support, rate limiting, and high-frequency customer reads.

#### Authentication and Security

- **Secure Login**: OTP-based login or other secure identity verification suitable for customer access.
- **Session Management**: Controlled session timeout and device/session tracking.
- **Access Control**: Customers can access only their own account and transaction information.
- **Sensitive Action Verification**: Additional verification for profile updates or sensitive requests.

#### Document and Media Storage

- **File Storage**: Central storage for uploaded customer documents and replacement files.
- **Metadata Indexing**: Store document type, upload timestamp, status, and linked application or customer number.

#### Payment Integration

- **QR Payment Gateway Integration**: Support for payment QR generation, transaction callback, transaction status check, and payment confirmation display.
- **Fee Handling Logic**: Support display and recording of any transaction fee if applicable by business rule.
- **Payment History View**: Show recent payment attempts, success status, and payment reference.

#### Notifications

- **Line Integration**: For application updates, near-due reminders, overdue reminders, and service confirmations.
- **SMS Fallback**: For OTP login, urgent alerts, or customers not reachable through Line.
- **Notification History Store**: Keep record of messages and delivery-related events for customer reference and audit.

#### Reporting and Monitoring Layer

- **Customer Usage Dashboard**: Track adoption of self-service functions, document upload completion, payment activity, and help requests.
- **Service Monitoring**: Monitor failed logins, incomplete applications, failed QR payments, and pending customer requests.

#### Integration Layer

- **Onboarding Integration**: Sync customer-submitted applications and document uploads into onboarding workflows.
- **Collection Integration**: Sync balance inquiry, payment status, and promise-to-pay related actions into collection workflows.
- **Branch Task Integration**: Route customer help requests or update requests to responsible staff.
- **API-Ready Service Layer**: Support future integration with e-KYC, CRM, digital contract, and chatbot services.

### Cost-Efficient Technology Approach

- Use a single responsive web portal instead of separate desktop and native mobile applications.
- Reuse the same `Encore.go` backend services and customer data across onboarding, collection, and self-service functions.
- Use managed notification providers for `Line` and `SMS` instead of building custom messaging infrastructure.
- Start with core self-service features and expand gradually based on customer usage.
- Use centralized authentication and audit logging to simplify support and compliance.

### Time-Efficient Delivery Approach

- Deliver in phases, starting with login, application status tracking, document upload, balance inquiry, and QR payment access.
- Reuse existing workflow statuses from onboarding and collection systems.
- Keep customer screens simple so the portal can be adopted quickly with minimal training.
- Prioritize features that reduce immediate branch workload, such as status tracking and payment access.

### Suggested Phase 1 Technology Scope

- Responsive customer web portal.
- OTP-based secure login.
- Central relational database.
- Application status view.
- Document upload and replacement.
- Balance and due amount inquiry.
- QR payment gateway integration.
- `Line` and `SMS` notifications.
- Help request routing to branch staff.

### Suggested Phase 2 Technology Scope

- Customer e-KYC support.
- Digital contract acknowledgment.
- Self-service account closing request.
- Chat support through `Line`.
- Personalized offers and renewal suggestions.
- Advanced customer activity analytics.

### Technology Recommendation Summary

The most suitable approach is a centralized `Next.js` self-service frontend with `Encore.go` backend services deployed on `GCP`, using `PostgreSQL` for primary data, `Redis` for cache, and `Cloudflare` for edge delivery and protection. This approach provides the best balance of cost efficiency, implementation speed, operational control, and future scalability for customer self-service.
