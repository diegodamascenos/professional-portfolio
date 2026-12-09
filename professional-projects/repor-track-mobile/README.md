
<h1 align="center">Repor Track Mobile</h1>

<h3 align="center">
  Enterprise Mobile Application for Delivery Operations
</h3>

<p align="center">
  Mobile Development • Offline Synchronization • Logistics • REST APIs
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white"/>
  <img src="https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white"/>
  <img src="https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white"/>
  <img src="https://img.shields.io/badge/REST_APIs-475569?style=flat-square"/>
  <img src="https://img.shields.io/badge/Offline_Sync-0369A1?style=flat-square"/>
  <img src="https://img.shields.io/badge/Geolocation-0D9488?style=flat-square"/>
  <img src="https://img.shields.io/badge/Production-15803D?style=flat-square"/>
</p>

---

## Project Information

| Information | Details |
| :--- | :--- |
| Company | AMEV - Repor Atacadista |
| Industry | Wholesale and Distribution |
| Application | Repor Track Mobile |
| Platform | Android |
| Framework | Flutter |
| Language | Dart |
| My Role | Mobile Application Developer |
| Development | Individual application development within a collaborative corporate ecosystem |
| Documented Version | 1.0.1 |
| Status | Deployed to production |
| Repository | Proprietary source code |

## Project Overview

Repor Track Mobile is an enterprise Android application developed to support delivery drivers throughout their daily logistics operations.

The application is part of the Repor Track ecosystem, connecting drivers, delivery records, operational teams and corporate systems through integrated backend services.

I was responsible for the complete development of the mobile application, from its user interfaces and operational workflows to backend integration, offline synchronization and geolocation features.

The application was designed around the practical requirements of delivery operations, including environments with limited internet connectivity.

## Business Context

Delivery operations require reliable access to information and accurate registration of events throughout the delivery process.

Traditional manual processes can make it difficult to maintain consistent delivery records, collect supporting evidence and provide operational visibility.

Repor Track Mobile addresses these requirements by providing a centralized mobile interface for drivers.

Its main objectives include:

- Digitizing delivery registration.
- Providing access to assigned loads and delivery stops.
- Collecting proof of delivery.
- Supporting operations without continuous internet connectivity.
- Registering delivery occurrences.
- Improving delivery traceability.
- Integrating field operations with enterprise systems.

---

## Application Architecture

The following diagram presents a conceptual view of the mobile application and its integration with the Repor Track ecosystem.

```mermaid
flowchart TD
    DRIVER["Delivery Driver"]
    UI["Flutter Application"]
    LOGIC["Application Logic"]
    LOCAL[("Local Data Storage")]
    SYNC["Synchronization Mechanism"]
    API["Repor Track REST APIs"]
    DB[("PostgreSQL")]
    ERP["Consinco ERP Integration"]

    DRIVER <--> UI
    UI <--> LOGIC
    LOGIC <--> LOCAL
    LOGIC <--> SYNC
    SYNC <--> LOCAL
    SYNC <--> API
    API <--> DB
    ERP <--> DB
```

### Architecture Components

| Component | Responsibility |
| :--- | :--- |
| Flutter Interface | Driver interaction and operational screens |
| Application Logic | Delivery workflows and business rules |
| Local Storage | Offline operational data persistence |
| Synchronization Mechanism | Data exchange when connectivity is available |
| REST APIs | Communication with backend services |
| PostgreSQL | Centralized application data |
| ERP Integration | Corporate commercial and logistics information |

The diagram represents logical responsibilities rather than proprietary implementation details.

---

## My Contributions

I was responsible for the complete mobile application development, including:

### Application Development

- Development of the Android application using Flutter and Dart.
- Implementation of user interfaces and navigation.
- Development of authentication and driver workflows.
- Implementation of load and delivery management features.
- Integration with enterprise REST APIs.

### Offline Operations

- Implementation of local data persistence.
- Support for delivery registration without continuous connectivity.
- Development of data synchronization workflows.
- Integration of locally registered operational records with backend services.

### Delivery Traceability

- Implementation of delivery confirmation by invoice.
- Recipient identification.
- Photographic proof of delivery.
- Geolocation registration.
- Delivery occurrence reporting.
- Route tracking.

### Software Delivery

- Android application builds.
- Application version management.
- Participation in automated build and deployment workflows.
- Delivery of the application to the production environment.

---

## Key Features

### Authentication and Driver Access

The application provides authenticated access to delivery operations associated with the driver.

### Load Management

- Access to assigned loads.
- Visualization of delivery stops.
- Load start registration.
- Load completion registration.
- Monitoring of delivery progress.

### Proof of Delivery

Delivery confirmation is associated with the corresponding invoice.

Supporting information includes:

- Recipient identification.
- Photographic evidence.
- Geolocation.
- Delivery confirmation records.

### Occurrence Management

Drivers can register operational occurrences during the delivery process, supporting communication and subsequent analysis by internal teams.

### Offline Support

The application supports delivery operations in environments with limited or unavailable internet connectivity.

Operational records can be persisted locally and synchronized with backend services when connectivity becomes available.

### Route Tracking

The application includes geolocation-based route tracking, supporting operational traceability throughout delivery activities.

Location collection is associated with delivery operations and includes a user consent mechanism.

---

## Delivery Workflow

```mermaid
flowchart TD
    A["Driver Authentication"] --> B["Assigned Loads"]
    B --> C["Start Load"]
    C --> D["Select Delivery Stop"]
    D --> E["Delivery Registration"]
    E --> F{"Delivery Outcome"}
    F -->|Completed| G["Proof of Delivery"]
    F -->|Occurrence| H["Register Occurrence"]
    G --> I["Persist Operational Record"]
    H --> I
    I --> J["Synchronization"]
    J --> K{"More Deliveries?"}
    K -->|Yes| D
    K -->|No| L["Complete Load"]
```

This workflow represents the main operational stages supported by the application.

---

## Offline Synchronization

One of the main technical requirements was maintaining operational continuity when network connectivity was unavailable.

The application supports local persistence and subsequent synchronization with enterprise backend services.

```mermaid
flowchart TD
    A["Register Delivery Event"] --> B["Local Data Persistence"]
    B --> C{"Connectivity Available?"}
    C -->|Yes| D["Synchronize with REST API"]
    C -->|No| E["Retain Local Record"]
    E --> F["Connectivity Restored"]
    F --> D
    D --> G{"Synchronization Successful?"}
    G -->|Yes| H["Record Synchronized"]
    G -->|No| E
```

### Design Objectives

- Maintain operational continuity.
- Reduce dependency on permanent connectivity.
- Preserve locally registered delivery information.
- Support subsequent synchronization.
- Maintain consistency between mobile and centralized records.

---

## Geolocation and Route Tracking

Geolocation is used to support delivery traceability and operational route monitoring.

The documented implementation includes:

| Feature | Description |
| :--- | :--- |
| Delivery geolocation | Location associated with delivery records |
| Route tracking | Location registration during delivery operations |
| Tracking interval | Approximately every 300 meters |
| Route data retention | 90 days |
| User consent | Consent mechanism for location collection |

These features support operational monitoring while addressing the need for controlled location data collection and retention.

---

## Technical Challenges

### Unstable Network Connectivity

Delivery drivers may operate in areas without reliable internet access.

Local data persistence and synchronization workflows were implemented to support continued operations under these conditions.

### Integration with Enterprise Systems

The mobile application must communicate with backend services while respecting existing logistics and commercial business rules.

REST API integration connects mobile operations to the broader Repor Track ecosystem.

### Delivery Evidence Management

Delivery confirmation requires structured information associated with the corresponding invoice.

The application combines recipient identification, photographic evidence and geolocation to support digital proof of delivery.

### Mobile Usability

The application was developed for operational use by delivery drivers.

Navigation and delivery workflows were designed around the practical sequence of daily logistics activities.

### Data Consistency

Locally registered information must remain consistent with centralized operational records.

Synchronization mechanisms support the exchange of delivery information between mobile and backend environments.

---

## Technology Stack

| Category | Technologies |
| :--- | :--- |
| Mobile Framework | Flutter |
| Programming Language | Dart |
| Platform | Android |
| Communication | REST APIs |
| Data Persistence | Local application storage |
| Integration | Repor Track Backend |
| Location Services | Geolocation |
| Media | Photo capture |
| Version Control | Git |
| Software Delivery | GitHub Actions, CI/CD |

---

## Results & Business Value

The application delivers capabilities that support:

- Digital delivery registration.
- Centralized operational information.
- Proof of delivery management.
- Delivery occurrence registration.
- Offline operational continuity.
- Route traceability.
- Integration between drivers and enterprise systems.

### Project Milestones

| Milestone | Status |
| :--- | :--- |
| Android application development | Completed |
| Backend API integration | Implemented |
| Load and delivery workflows | Implemented |
| Digital proof of delivery | Implemented |
| Offline data persistence | Implemented |
| Data synchronization | Implemented |
| Geolocation and route tracking | Implemented |
| Production deployment | Completed |

---

## Related Projects

Repor Track Mobile is part of the Repor Track enterprise ecosystem.

- [Repor Track](../repor-track/README.md)
- Corporate Data Integration
- DevOps & CI/CD

---

## Confidentiality

Repor Track Mobile is a proprietary corporate application developed at AMEV - Repor Atacadista.

This case study documents my individual technical contributions, development experience and the conceptual architecture of the application.

Proprietary source code, customer information, internal API endpoints, authentication credentials and confidential operational data are not publicly available.

The diagrams presented here are simplified representations intended for professional documentation.

---

## Author

**Diego Damasceno**

Backend Developer | Data Engineering | Mobile Development

[LinkedIn](https://www.linkedin.com/in/diego-damascenos/) |
[GitHub](https://github.com/diegodamascenos)

[Return to Professional Portfolio](../../README.md)
