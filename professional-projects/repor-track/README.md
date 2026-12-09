
<h1 align="center">Repor Track</h1>

<h3 align="center">
  Enterprise Logistics & Delivery Tracking Platform
</h3>

<p align="center">
  Backend Development • Data Engineering • Enterprise Integration
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/>
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB"/>
  <img src="https://img.shields.io/badge/C%23-68217A?style=flat-square&logo=csharp&logoColor=white"/>
  <img src="https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white"/>
  <img src="https://img.shields.io/badge/Oracle-C74634?style=flat-square&logo=oracle&logoColor=white"/>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white"/>
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"/>
</p>

---

## Project Information

| Information | Details |
| :--- | :--- |
| Company | AMEV - Repor Atacadista |
| Industry | Wholesale and Distribution |
| Project | Enterprise Logistics Platform |
| Period | August 2026 - Present |
| Development | Collaborative corporate project |
| My Role | Backend Development, Data Engineering, Mobile Development and CI/CD |
| Repository | Proprietary source code |

## Project Overview

Repor Track is an enterprise logistics platform designed to improve delivery visibility, customer communication and operational management within a wholesale and distribution environment.

The platform integrates with the Consinco ERP, connecting commercial and logistics information to web applications, administrative interfaces and a mobile application for delivery drivers.

The project brings together backend services, automated data integration, database development and mobile technology to support the delivery lifecycle.

## Business Context

The project addresses the need for better visibility into order fulfillment and delivery operations.

Its main objectives include:

- Providing customers with access to order and delivery information.
- Centralizing logistics and delivery records.
- Improving communication between customers, drivers and internal teams.
- Reducing dependency on manual information requests.
- Integrating operational applications with the corporate ERP.
- Supporting delivery traceability and proof of delivery.
- Automating data synchronization across enterprise systems.

---

## System Architecture

The following diagram presents a simplified conceptual view of the platform.

```mermaid
flowchart TD
    ERP["Consinco ERP / Oracle"]
    INT["C# .NET Integration Services"]
    DB[("PostgreSQL")]
    API["Node.js / TypeScript Backend"]
    WEB["Customer Web Portal"]
    ADMIN["Administrative Interface"]
    MOBILE["Flutter Driver Application"]

    ERP --> INT
    INT --> DB
    API <--> DB
    WEB <--> API
    ADMIN <--> API
    MOBILE <--> API
```

### Architecture Components

| Component | Responsibility |
| :--- | :--- |
| Consinco ERP | Corporate commercial and logistics data |
| Oracle | Source database for ERP information |
| C# .NET Integration Services | Data extraction, transformation and synchronization |
| PostgreSQL | Integrated application data |
| Backend Services | REST APIs, authentication and business rules |
| Customer Portal | Order tracking and customer interaction |
| Administrative Interface | Operational management and delivery monitoring |
| Flutter Application | Driver operations and delivery registration |

The architecture is intentionally simplified to protect internal infrastructure and proprietary implementation details.

---

## My Contributions

My responsibilities within the project include:

### Backend Development

- Development and maintenance of REST API services.
- Implementation of business rules and system integrations.
- Database-driven application development.
- Support for authentication and access control.
- Integration between web applications, mobile services and corporate data.

### Data Engineering

- Development of integration services using C# and .NET.
- Integration between Oracle and PostgreSQL databases.
- Implementation of automated ETL/ELT processes.
- Data transformation, validation and synchronization.
- Duplicate prevention and safe data reprocessing.
- Development of shared data services for enterprise applications.

### Mobile Development

- Development of the Android driver application using Flutter and Dart.
- Integration with backend REST APIs.
- Implementation of delivery registration workflows.
- Offline data persistence and synchronization.
- Photo capture and geolocation integration.

### DevOps & Software Delivery

- Development and maintenance of GitHub Actions workflows.
- Participation in automated build and deployment processes.
- Database migration and backup workflows.
- Support for staging and production environments.

---

## Key Features

### Customer Portal

- Secure access to order information.
- Order and delivery tracking.
- Customer identification through registered information.
- Purchase confirmation and rejection workflows.
- Password recovery.
- Integration with corporate commercial processes.

### Administrative Interface

- Operational indicators and delivery monitoring.
- Delivery history and proof of delivery management.
- User permissions and access management.
- Driver and delivery information.
- Administrative support for logistics operations.

### Driver Application

- Assigned loads and delivery stops.
- Load start and completion workflows.
- Delivery confirmation by invoice.
- Recipient identification.
- Photo and geolocation registration.
- Delivery occurrence reporting.
- Offline operation and data synchronization.
- Route tracking.

### Enterprise Integration

- Automated synchronization of ERP information.
- Order and customer data processing.
- Scheduled data updates.
- Data consistency validation.
- Duplicate prevention.
- Safe reprocessing of integration records.

---

## Data Integration Workflow

```mermaid
flowchart LR
    A["Oracle / ERP"] --> B["Data Extraction"]
    B --> C["Transformation"]
    C --> D["Validation"]
    D --> E["PostgreSQL"]
    E --> F["Enterprise Applications"]
```

The integration services support automated data exchange between the corporate ERP and the application database.

Order and customer information is synchronized through scheduled integration processes, with updates running at 15-minute intervals.

The integrated data also supports other corporate applications, including the Supplier Portal.

### Data Engineering Principles

- Automated and repeatable processing.
- Data consistency across systems.
- Duplicate prevention.
- Controlled reprocessing.
- Separation of integration and application responsibilities.
- Reusable data services.

---

## Technical Challenges

### Enterprise Data Integration

Integrating applications with an existing ERP requires understanding business rules, database relationships and the consistency requirements of operational data.

The integration services were developed to provide reliable data access without requiring every application to query the ERP directly.

### Offline Mobile Operations

Delivery operations may occur in locations with limited or unavailable internet connectivity.

The mobile application supports local data persistence and subsequent synchronization with backend services when connectivity becomes available.

### Delivery Traceability

Delivery records must associate operational events with the corresponding invoices, recipients and supporting evidence.

The application supports this requirement through structured delivery records, photos, geolocation and occurrence registration.

### Software Delivery

Maintaining multiple application components requires coordinated build, deployment and database update processes.

GitHub Actions workflows support the software delivery lifecycle across staging and production environments.

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| Backend | Node.js, TypeScript, C# .NET |
| Frontend | React |
| Mobile | Flutter, Dart |
| Databases | Oracle, PostgreSQL |
| Database Development | SQL, PL/SQL |
| Integration | REST APIs, ETL/ELT |
| Software Delivery | Git, GitHub Actions, CI/CD |
| ERP | Consinco |

---

## Results & Business Value

The project delivers capabilities that support:

- Centralized access to order and delivery information.
- Improved operational visibility.
- Automated ERP data synchronization.
- Digital proof of delivery.
- Mobile delivery operations with offline support.
- Shared integrated data across corporate applications.
- Automated software delivery workflows.

### Project Milestones

| Milestone | Status |
| :--- | :--- |
| Enterprise integration services | Implemented |
| Scheduled data synchronization | Implemented |
| Customer tracking portal | Implemented |
| Administrative interface | Implemented |
| Android driver application | Deployed to production |
| WhatsApp integration | Developed, pending activation |

---

## Related Projects

Repor Track is part of a broader enterprise software ecosystem that includes:

- Repor Track Mobile
- Corporate Data Integration
- Supplier Portal
- DevOps & CI/CD

Each component is documented separately within this professional portfolio.

---

## Confidentiality

Repor Track is a proprietary corporate project developed at AMEV - Repor Atacadista.

This case study documents my professional contributions, technical experience and the conceptual architecture of the solution.

Internal source code, database credentials, infrastructure configurations, customer information and confidential business data are not publicly available.

The diagrams presented here are simplified representations intended for professional documentation.

---

## Author

**Diego Damasceno**

Backend Developer | Data Engineering

[LinkedIn](https://www.linkedin.com/in/diego-damascenos/) |
[GitHub](https://github.com/diegodamascenos)

[Return to Professional Portfolio](../../README.md)
