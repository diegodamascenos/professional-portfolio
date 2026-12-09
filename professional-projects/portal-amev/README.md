
<h1 align="center">Portal AMEV</h1>

<h3 align="center">
  Enterprise Management & Business Process Automation Platform
</h3>

<p align="center">
  Backend Engineering • Full-Stack Development • ERP Integration • Business Automation
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white"/>
  <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black"/>
  <img src="https://img.shields.io/badge/Oracle-C74634?style=flat-square&logo=oracle&logoColor=white"/>
  <img src="https://img.shields.io/badge/PL%2FSQL-C74634?style=flat-square"/>
  <img src="https://img.shields.io/badge/Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black"/>
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black"/>
  <img src="https://img.shields.io/badge/PM2-2B037A?style=flat-square&logo=pm2&logoColor=white"/>
</p>

---

## Project Information

| Information | Details |
| :--- | :--- |
| Company | AMEV - Repor Atacadista |
| Industry | Wholesale and Distribution |
| Project | Portal AMEV |
| Category | Enterprise Management Platform |
| Period | July 2025 - Present |
| My Role | Full-Stack Developer & Backend Engineer |
| Backend | Node.js, Express |
| Frontend | HTML, CSS, JavaScript |
| Database | Oracle |
| ERP | Consinco |
| Environment | Linux |
| Repository | Proprietary source code |

## Project Overview

Portal AMEV is an enterprise web platform developed to centralize internal business processes, operational management and corporate information within a wholesale and distribution environment.

The platform extends the capabilities of the Consinco ERP through customized web applications, REST APIs, database integrations and automated business workflows.

It supports multiple departments, including commercial management, logistics, transportation and warehouse operations.

My responsibilities include backend development, frontend implementation, Oracle database development, business rule implementation, ERP integration, security and application maintenance.

## Project Highlights

| Metric | Result |
| :--- | :--- |
| REST API endpoints | 130+ |
| Application screens | Approximately 30 |
| Corporate modules | 6 |
| Database integration | Oracle / Consinco ERP |
| API documentation | Swagger / OpenAPI |
| Deployment environment | Linux / PM2 |

These figures reflect the documented scope of the platform.

---

## Business Context

Enterprise ERP systems provide essential business functionality but may require additional tools to address organization-specific operational requirements.

Portal AMEV was developed to extend existing ERP capabilities and provide customized interfaces for internal business processes.

Its main objectives include:

- Centralizing internal operational workflows.
- Automating repetitive business processes.
- Extending existing ERP functionality.
- Supporting commercial target management.
- Improving logistics and transportation visibility.
- Supporting warehouse inventory operations.
- Providing controlled access to corporate information.
- Reducing dependency on manual processes.

---

## System Architecture

The following diagram presents a conceptual view of the platform.

```mermaid
flowchart TD
    USERS["Corporate Users"]
    WEB["Enterprise Web Portal"]

    subgraph Backend["Node.js / Express Backend"]
        AUTH["Authentication and Authorization"]
        API["REST API Services"]
        RULES["Business Rules"]
        AUDIT["Logging and Auditing"]
    end

    DB[("Oracle Database")]
    ERP["Consinco ERP"]

    USERS <--> WEB
    WEB <--> AUTH
    AUTH --> API
    API <--> RULES
    API --> AUDIT
    RULES <--> DB
    DB <--> ERP
```

### Architecture Components

| Component | Responsibility |
| :--- | :--- |
| Web Interface | Internal business and operational workflows |
| Node.js / Express | Backend services and REST API implementation |
| Authentication | User identity validation |
| Authorization | System, module and application access control |
| Business Rules | Corporate process validation and execution |
| Oracle | Database operations and enterprise information |
| Consinco ERP | Corporate business and operational processes |
| Logging and Auditing | Application activity and operational traceability |
| Linux / PM2 | Application hosting and process management |

The architecture is intentionally simplified to protect proprietary implementation details.

---

## Corporate Modules

Portal AMEV supports multiple business areas through specialized application modules.

```mermaid
flowchart TD
    PORTAL["Portal AMEV"]

    PORTAL --> COMMERCIAL["Commercial Management"]
    PORTAL --> CASHBACK["Cashback Management"]
    PORTAL --> LOGISTICS["Logistics Operations"]
    PORTAL --> TRANSPORT["Transportation Management"]
    PORTAL --> INVENTORY["Warehouse Inventory"]
    PORTAL --> ACCESS["Access Administration"]
```

### 1. Commercial Management

The commercial module supports sales target management across multiple organizational levels.

Implemented capabilities include:

- Company-level sales targets.
- Monthly and daily sales targets.
- National management targets.
- Commercial segment targets.
- Sales team targets.
- Sales representative targets.
- City-level targets.
- Quarterly target management.
- Automatic target distribution.
- Commercial team management.
- Sales performance dashboards.
- Target locking and unlocking workflows.
- Integration with ERP and business intelligence processes.

The module supports hierarchical business rules and controlled access to commercial information.

### 2. Cashback Management

The cashback module supports corporate cashback-related business processes.

Implemented capabilities include:

- Partner management.
- Point-of-sale information.
- Cashback credit registration.
- Cashback redemption management.
- Payment-related workflows.
- Duplicate record validation.
- Business rule validation.
- Integration with corporate data.

### 3. Logistics Operations

The logistics module provides operational information and management tools.

Implemented capabilities include:

- Load scheduling.
- Operational production monitoring.
- Warehouse activity indicators.
- Logistics performance dashboards.
- Operational information displayed on monitoring screens.
- Integration with ERP logistics information.

### 4. Transportation Management

The transportation module supports internal transportation and delivery operations.

Implemented capabilities include:

- Load management.
- Delivery information.
- Operational monitoring.
- Transportation-related indicators.
- Integration with corporate logistics data.

### 5. Warehouse Inventory

The inventory module supports physical inventory counting using data collection devices.

Implemented capabilities include:

- Inventory batch selection.
- Counting session identification.
- Warehouse location registration.
- Product identification.
- Quantity registration.
- Inventory data persistence.
- Operational auditing.

### 6. Access Administration

The access administration module supports centralized application permissions.

Implemented capabilities include:

- User management.
- User group management.
- System-level permissions.
- Module-level permissions.
- Application-level permissions.
- Integration with existing Consinco user information.
- Role-based access control.

---

## My Contributions

### Backend Engineering

- Development and maintenance of more than 130 REST API endpoints.
- Development of backend services using Node.js and Express.
- Implementation of corporate business rules.
- Development of database-driven application functionality.
- Integration between internal applications and the Consinco ERP.
- Implementation of input validation and error handling.
- API documentation using Swagger and OpenAPI.

### Frontend Development

- Development of approximately 30 application screens.
- Implementation of interactive business interfaces.
- Development of editable data grids.
- Implementation of dynamic filters and validations.
- Development of operational dashboards.
- Integration between frontend interfaces and REST APIs.

### Database Development

- Development of Oracle SQL and PL/SQL solutions.
- Development of database views.
- Development and maintenance of stored procedures.
- Development of database functions.
- Implementation of database-level business rules.
- Data validation and aggregation.
- Integration with existing ERP database structures.
- Use of Oracle Flashback Query where applicable.

### Business Process Automation

- Automation of commercial target distribution.
- Development of operational management workflows.
- Implementation of data validation processes.
- Automation of business calculations.
- Development of customized ERP-related functionality.

### Security and Access Control

- Implementation of authentication workflows.
- Development of role-based access control.
- Implementation of system, module and application permissions.
- Integration with existing corporate user records.
- Implementation of password protection mechanisms.
- Login rate limiting.
- Session management.
- Input validation.

### Application Operations

- Deployment and maintenance of the application on Linux.
- Application process management using PM2.
- Implementation of application logging.
- Operational monitoring and troubleshooting.
- Maintenance of application functionality.

---

## REST API Architecture

The platform contains more than 130 REST API endpoints supporting multiple corporate business processes.

```mermaid
flowchart TD
    CLIENT["Web Application"]
    REQUEST["HTTP Request"]
    AUTH["Authentication"]
    PERMISSION["Permission Validation"]
    VALIDATION["Input Validation"]
    BUSINESS["Business Logic"]
    ORACLE[("Oracle Database")]
    RESPONSE["API Response"]

    CLIENT --> REQUEST
    REQUEST --> AUTH
    AUTH --> PERMISSION
    PERMISSION --> VALIDATION
    VALIDATION --> BUSINESS
    BUSINESS <--> ORACLE
    BUSINESS --> RESPONSE
    RESPONSE --> CLIENT
```

### API Development Principles

- Separation of application responsibilities.
- Controlled access to protected resources.
- Input validation.
- Consistent business rule implementation.
- Database integration.
- Error handling.
- API documentation.
- Application logging.

Swagger and OpenAPI documentation support the understanding and maintenance of the platform's REST API services.

---

## Commercial Target Management

Commercial target management is one of the main business capabilities of Portal AMEV.

The platform supports target definition and distribution across multiple organizational dimensions.

```mermaid
flowchart TD
    COMPANY["Company Targets"]
    MANAGEMENT["National Management"]
    SEGMENT["Commercial Segments"]
    TEAM["Sales Teams"]
    REP["Sales Representatives"]
    CITY["City-Level Targets"]

    COMPANY --> MANAGEMENT
    MANAGEMENT --> SEGMENT
    SEGMENT --> TEAM
    TEAM --> REP
    REP --> CITY
```

The diagram illustrates a conceptual view of commercial target relationships rather than the exact internal distribution rules.

### Technical Requirements

- Validation of commercial periods.
- Company-specific business rules.
- Segment and team relationships.
- Sales representative relationships.
- Hierarchical target management.
- Automatic distribution workflows.
- Data aggregation.
- Permission-based access.
- Target consistency validation.

The implementation combines frontend interfaces, backend services and Oracle database operations.

---

## Warehouse Inventory Workflow

The inventory module supports physical product counting through data collection devices.

```mermaid
flowchart TD
    A["Select Inventory Batch"]
    B["Identify Counting Session"]
    C["Register Warehouse Location"]
    D["Identify Product"]
    E["Register Quantity"]
    F["Validate Information"]
    G[("Persist Inventory Record")]
    H["Operational Audit"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
```

The workflow provides a structured approach to inventory registration and supports operational traceability.

---

## ERP Integration & Database Engineering

Portal AMEV integrates directly with the Oracle-based Consinco ERP environment.

The platform extends corporate functionality through customized database operations and application services.

### Database Development Components

| Component | Application |
| :--- | :--- |
| SQL | Data extraction, aggregation and validation |
| PL/SQL | Database-level business logic |
| Views | Reusable data access and business information |
| Stored Procedures | Business process execution |
| Functions | Reusable calculations and validation |
| Flashback Query | Historical data access where applicable |
| Oracle Integration | Access to existing ERP information |

### Conceptual Integration Workflow

```mermaid
flowchart LR
    WEB["Portal AMEV"]
    API["REST API"]
    SQL["SQL / PL/SQL"]
    DB[("Oracle Database")]
    ERP["Consinco ERP"]

    WEB <--> API
    API <--> SQL
    SQL <--> DB
    DB <--> ERP
```

Database operations are designed according to the requirements of existing corporate business processes.

---

## Authentication & Authorization

The platform implements controlled access to corporate information and application functionality.

### Security Components

| Component | Purpose |
| :--- | :--- |
| JWT | Token-based authentication mechanisms |
| Express Session | Session management |
| bcrypt | Password hashing |
| Rate Limiting | Protection against excessive login requests |
| Input Validation | Validation of application requests |
| Role-Based Access Control | Permission-based resource access |
| Corporate User Integration | Integration with existing ERP user information |

### Conceptual Access Control Model

```mermaid
flowchart TD
    USER["Corporate User"]
    AUTH["Authentication"]
    GROUP["User Groups and Permissions"]
    SYSTEM["System Access"]
    MODULE["Module Access"]
    APP["Application Access"]
    RESOURCE["Authorized Resource"]

    USER --> AUTH
    AUTH --> GROUP
    GROUP --> SYSTEM
    SYSTEM --> MODULE
    MODULE --> APP
    APP --> RESOURCE
```

The access control model supports different levels of application permissions according to corporate requirements.

Internal authentication configurations and security implementation details are intentionally omitted.

---

## Logging & Auditing

The platform includes application logging and auditing mechanisms to support maintenance, troubleshooting and operational traceability.

### Logging Technologies

- Winston.
- Morgan.
- Structured JSONL audit records.

### Operational Objectives

- Record relevant application events.
- Support troubleshooting.
- Maintain operational traceability.
- Assist in identifying application errors.
- Support application maintenance.

---

## Deployment & Application Operations

Portal AMEV is hosted in a Linux environment.

```mermaid
flowchart LR
    USERS["Corporate Users"]
    SERVER["Linux Server"]
    PM2["PM2 Process Manager"]
    APP["Node.js Application"]
    DB[("Oracle Database")]

    USERS --> SERVER
    SERVER --> PM2
    PM2 --> APP
    APP <--> DB
```

### Operational Responsibilities

- Application deployment.
- Process management.
- Application maintenance.
- Log monitoring.
- Troubleshooting.
- Integration with the corporate database environment.

The diagram represents a simplified deployment model and does not disclose internal infrastructure.

---

## Technical Challenges

### Complex Business Rules

The platform supports multiple departments with different operational requirements.

Development requires understanding commercial, logistics, transportation and inventory business processes and translating them into reliable application functionality.

### ERP Integration

Extending an existing enterprise ERP requires understanding its database structures, business relationships and operational constraints.

The platform integrates customized application functionality with existing corporate information.

### Hierarchical Data Management

Commercial target management involves multiple organizational levels and business dimensions.

The implementation requires consistent relationships, validation rules and controlled data aggregation.

### Granular Access Control

Different corporate users require different levels of access to information and application functionality.

The platform supports permissions at system, module and application levels.

### Application Maintainability

Maintaining more than 130 API endpoints and approximately 30 application screens requires consistent documentation, validation and application maintenance practices.

### Operational Reliability

The application supports internal business processes and therefore requires logging, troubleshooting and ongoing maintenance.

---

## Technology Stack

| Category | Technologies |
| :--- | :--- |
| Backend | Node.js, Express |
| Frontend | HTML, CSS, JavaScript |
| Database | Oracle |
| Database Development | SQL, PL/SQL |
| API Architecture | REST APIs |
| API Documentation | Swagger, OpenAPI |
| Authentication | JWT, Express Session |
| Password Security | bcrypt |
| Application Security | Rate Limiting, Input Validation, RBAC |
| Logging | Winston, Morgan |
| Audit Records | JSONL |
| Operating System | Linux |
| Process Management | PM2 |
| Enterprise System | Consinco ERP |
| Version Control | Git |

---

## Results & Business Value

Portal AMEV delivers capabilities that support:

- Centralized corporate business processes.
- Customized ERP functionality.
- Automated commercial target management.
- Operational logistics visibility.
- Transportation management.
- Digital inventory counting.
- Cashback process management.
- Controlled access to corporate information.
- Application activity traceability.
- Reduced dependency on manual business workflows.

### Documented Deliverables

| Deliverable | Result |
| :--- | :--- |
| REST API development | 130+ endpoints |
| Web application development | Approximately 30 screens |
| Corporate functionality | 6 modules |
| Oracle database integration | Implemented |
| Commercial target automation | Implemented |
| Logistics management | Implemented |
| Transportation management | Implemented |
| Inventory counting workflows | Implemented |
| Cashback management | Implemented |
| Role-based access control | Implemented |
| API documentation | Implemented |
| Application logging | Implemented |
| Linux deployment | Implemented |

---

## Related Projects

Portal AMEV is part of my professional experience developing enterprise applications and integrating corporate systems.

- [Repor Track](../repor-track/README.md)
- [Corporate Data Integration](../corporate-data-integration/README.md)
- [Supplier Portal](../supplier-portal/README.md)
- Logistics Analytics
- Bank Reconciliation Automation

---

## Confidentiality

Portal AMEV is a proprietary corporate platform developed at AMEV - Repor Atacadista.

This case study documents my professional contributions, technical experience, implemented capabilities and the conceptual architecture of the platform.

Internal source code, database schemas, SQL scripts, business formulas, API endpoints, credentials, infrastructure configurations and confidential corporate information are not publicly available.

The diagrams presented here are simplified representations intended for professional documentation.

---

## Author

**Diego Damasceno**

Backend Developer | Data Engineering | Enterprise Integration

[LinkedIn](https://www.linkedin.com/in/diego-damascenos/) |
[GitHub](https://github.com/diegodamascenos)

[Return to Professional Portfolio](../../README.md)
