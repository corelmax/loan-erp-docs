# System Analysis

## Overall Architecture Diagram

### Purpose

Show the overall target architecture of the platform, including user channels, core application containers, data stores, and external integrations.

### Objectives

- Provide one architecture view for business and technical stakeholders.
- Show the main containers of the target platform.
- Clarify the relationship between users, application containers, data stores, and external systems.
- Support planning for implementation and integration.

### Architecture Overview

The target solution should be a centralized loan operations platform with:

- multiple user channels
- `Next.js` frontend applications
- `Go` services implemented with `Encore.go`
- `PostgreSQL` as primary database
- `Redis` as cache layer
- shared operational and reporting data stores
- deployment on `GCP`
- `Cloudflare` at the edge for delivery and protection
- controlled integration with banking, payment, messaging, accounting, legal, and future compliance services

### Architecture Layers

#### 1. User Channels

- Customer self-service portal
- Agent dashboard and working area
- Internal staff portal
- Management and executive dashboard

#### 2. Core Application Containers

- Loan operations application
- Reporting and dashboard application
- Notification service

#### 3. Data Stores

- Operational database
- Document and evidence store
- Reporting database

#### 4. External Integrations

- `KTB Internet Banking`
- `QR Payment Gateway`
- `Line Messaging`
- `SMS Provider`
- `Express Accounting`
- `P-Law`
- Future `KYC / Authority Services`

### Overall Architecture Diagram

```mermaid
C4Container
    title Loan Operations Platform - Overall Architecture

    Person(customer, "Customer", "Uses self service functions")
    Person(agent, "Agent", "Creates and tracks applications")
    Person(staff, "Internal Staff", "Handles operations and processing")
    Person(manager, "Management", "Views dashboards and reports")

        System_Ext(cloudflare, "Cloudflare", "Edge delivery, DNS, CDN, and protection")

    System_Boundary(platform, "Central Loan Operations Platform") {
        Container(selfservice, "Self Service Portal", "Next.js Web App", "Customer self service for application, balance, payment, and status")
        Container(agentportal, "Agent Dashboard", "Next.js Web App", "Agent working area for applications and performance")
        Container(staffportal, "Staff Portal", "Next.js Web App", "Operational portal for onboarding, approval, collection, visit, and disbursement")
        Container(reportportal, "Management Dashboard", "Next.js Web App", "Executive and management reporting")

        Container(coreapp, "Loan Operations Application", "Encore.go Services", "Core business logic for onboarding, approval, loan account, collection, visit, disbursement, and commission")
        Container(notification, "Notification Service", "Encore.go Service", "Sends Line and SMS notifications")
        ContainerDb(operationaldb, "Operational Database", "PostgreSQL on GCP", "Stores transaction and operational data")
        ContainerDb(documentstore, "Document Store", "GCP Object Storage", "Stores uploaded documents and evidence")
        ContainerDb(reportingdb, "Reporting Database", "PostgreSQL on GCP", "Stores KPI and reporting data")
        Container(cache, "Cache Layer", "Redis on GCP", "Supports session, queue, and high-frequency read caching")
    }



    System_Boundary(external_system, "External Support Services") {

        System_Ext(ktb, "KTB Internet Banking", "Banking system for transfer approval and release")
        System_Ext(qr, "QR Payment Gateway", "Payment gateway for QR repayment")
        System_Ext(line, "Line Messaging", "Notification channel")
        System_Ext(sms, "SMS Provider", "Notification channel")
        System_Ext(express, "Express Accounting", "Accounting export target")
        System_Ext(plaw, "PLaw", "Legal system")
        System_Ext(kyc, "KYC Services", "Future compliance and identity verification")
    }


    Rel(customer, cloudflare, "Accesses through")
    Rel(agent, cloudflare, "Accesses through")
    Rel(staff, cloudflare, "Accesses through")
    Rel(manager, cloudflare, "Accesses through")
    Rel(cloudflare, selfservice, "Routes traffic to")
    Rel(cloudflare, agentportal, "Routes traffic to")
    Rel(cloudflare, staffportal, "Routes traffic to")
    Rel(cloudflare, reportportal, "Routes traffic to")

    Rel(selfservice, coreapp, "Calls")
    Rel(agentportal, coreapp, "Calls")
    Rel(staffportal, coreapp, "Calls")
    Rel(reportportal, reportingdb, "Reads KPI and reports from")

    Rel(coreapp, operationaldb, "Reads and writes")
    Rel(coreapp, documentstore, "Stores and reads documents")
    Rel(coreapp, reportingdb, "Sends reporting data to")
    Rel(coreapp, cache, "Uses")
    Rel(coreapp, notification, "Uses")

    Rel(notification, line, "Sends messages via")
    Rel(notification, sms, "Sends messages via")
    Rel(coreapp, ktb, "Generates transfer file and supports transfer workflow with")
    Rel(coreapp, qr, "Processes QR payment flow with")
    Rel(coreapp, express, "Exports accounting data to")
    Rel(coreapp, plaw, "Shares legal case data with")
    Rel(coreapp, kyc, "Uses for future verification")

```

### Architecture Interpretation

#### User Channels

- Customers, agents, staff, and management use separate portals based on their role.
- Each portal serves a focused purpose while relying on shared core services.

#### Core Application Layer

- One central `Encore.go` service layer contains the core business logic.
- Notification is separated as a reusable supporting service.
- Reporting is separated through a reporting database and `Next.js` dashboard layer.
- `Cloudflare` sits at the edge in front of web channels.

#### Data Layer

- Operational data is stored in `PostgreSQL` separately from reporting data.
- Documents and evidence are stored in a dedicated `GCP` object store.
- `Redis` is used for cache and high-frequency access patterns.

#### Integration Layer

- Banking, payment, messaging, accounting, legal, and compliance systems remain external.
- The core application controls all exchanges with these systems.

### Key Design Principles

- **Centralized platform**: One core application supports all business functions.
- **Separated channels**: Different user groups use dedicated portals.
- **Separated reporting storage**: Reporting should not overload live transaction processing.
- **Controlled integration**: External services connect through the core application.
- **Standard technology stack**: Use `Next.js`, `Encore.go`, and `GCP` consistently across the platform.
- **Clear container boundaries**: Each major container has a specific responsibility.

### Target Outcome

The architecture should support an integrated, scalable, and controlled loan-operation platform that connects users, application containers, data stores, and external integrations in a clear container-level design.
