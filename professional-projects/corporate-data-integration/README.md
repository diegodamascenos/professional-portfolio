
<h1 align="center">Corporate Data Integration</h1>

<h3 align="center">
  Enterprise Data Integration & Automated Data Pipelines
</h3>

<p align="center">
  Data Engineering • Backend Development • ETL/ELT • Enterprise Integration
</p>

<p align="center">
  <img src="https://img.shields.io/badge/C%23-68217A?style=flat-square&logo=csharp&logoColor=white"/>
  <img src="https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white"/>
  <img src="https://img.shields.io/badge/Oracle-C74634?style=flat-square&logo=oracle&logoColor=white"/>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/SQL-336791?style=flat-square"/>
  <img src="https://img.shields.io/badge/PL%2FSQL-C74634?style=flat-square"/>
  <img src="https://img.shields.io/badge/ETL%2FELT-0369A1?style=flat-square"/>
  <img src="https://img.shields.io/badge/REST_APIs-475569?style=flat-square"/>
</p>

---

## Project Information

| Information | Details |
| :--- | :--- |
| Company | AMEV - Repor Atacadista |
| Industry | Wholesale and Distribution |
| Project | Corporate Data Integration |
| Category | Data Engineering & Backend Development |
| Development | Individual development of integration services |
| My Role | Backend Developer & Data Engineer |
| Main Technology | C# .NET |
| Source Database | Oracle |
| Target Database | PostgreSQL |
| ERP | Consinco |
| Repository | Proprietary source code |

## Project Overview

Corporate Data Integration is an enterprise solution developed to connect the Consinco ERP with corporate applications through automated data integration services.

I was responsible for developing the integration API and data synchronization services using C# and .NET.

The solution extracts, processes, validates and synchronizes information between Oracle and PostgreSQL databases, providing integrated operational data for multiple enterprise applications.

The integration layer supports projects such as Repor Track and the Supplier Portal, reducing the need for each application to access the ERP directly.

## Business Context

Enterprise applications frequently depend on information maintained by existing ERP systems.

Developing independent applications without a dedicated integration layer can introduce duplicated business rules, inconsistent data and unnecessary dependencies on the source database.

This project was developed to address these challenges through reusable integration services and automated data pipelines.

Its main objectives include:

- Integrating corporate applications with the Consinco ERP.
- Automating data extraction and synchronization.
- Providing consistent data across enterprise applications.
- Reducing duplicated integration logic.
- Supporting controlled data reprocessing.
- Preventing duplicate records.
- Centralizing integrated operational information.
- Supporting the development of new corporate applications.

---

## System Architecture

The following diagram presents a simplified conceptual view of the integration architecture.

```mermaid
flowchart LR
    ERP["Consinco ERP"]
    ORACLE[("Oracle Database")]

    subgraph Integration["C# .NET Integration Layer"]
        EXTRACT["Data Extraction"]
        PROCESS["Transformation and Validation"]
        SYNC["Synchronization Service"]
        API["Integration API"]
    end

    PG[("PostgreSQL")]
    TRACK["Repor Track"]
    SUPPLIER["Supplier Portal"]

    ERP --- ORACLE
    ORACLE --> EXTRACT
    EXTRACT --> PROCESS
    PROCESS --> SYNC
    SYNC --> PG
    API <--> PG
    PG --> TRACK
    PG --> SUPPLIER
```

### Architecture Components

| Component | Responsibility |
| :--- | :--- |
| Consinco ERP | Source of corporate business information |
| Oracle | Source database and ERP data access |
| C# .NET Integration Layer | Data extraction, processing and synchronization |
| Integration API | Integration operations and data exchange |
| PostgreSQL | Centralized integrated application data |
| Repor Track | Logistics and delivery operations |
| Supplier Portal | Supplier information and business indicators |

The architecture is intentionally simplified to protect proprietary implementation details.

---

## My Contributions

I was responsible for developing the integration API and synchronization services, including:

### Backend Development

- Development of integration services using C# and .NET.
- Development of REST API endpoints.
- Implementation of GET and POST operations.
- Integration between corporate applications and ERP data.
- Implementation of data processing and business rules.
- Development of reusable integration components.

### Data Engineering

- Development of automated ETL/ELT processes.
- Integration between Oracle and PostgreSQL databases.
- Extraction and processing of enterprise data.
- Data transformation and validation.
- Implementation of scheduled synchronization workflows.
- Development of reusable data services.
- Support for data consistency across applications.

### Database Development

- Development of SQL and PL/SQL queries.
- Extraction of information from ERP database structures.
- Implementation of business rules within data processing workflows.
- Development of PostgreSQL data persistence operations.
- Support for data validation and consistency.

### Data Reliability

- Implementation of duplicate prevention mechanisms.
- Support for safe data reprocessing.
- Monitoring of integration processes.
- Validation of records during synchronization.
- Support for identifying and resolving integration failures.

---

## Data Pipeline

The integration services implement automated workflows responsible for transferring and processing information between enterprise databases.

```mermaid
flowchart LR
    A["Oracle / Consinco"]
    B["Extract"]
    C["Transform"]
    D["Validate"]
    E["Persist"]
    F[("PostgreSQL")]
    G["Enterprise Applications"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
```

### Pipeline Responsibilities

| Stage | Responsibility |
| :--- | :--- |
| Extraction | Retrieve information from the ERP database |
| Transformation | Adapt source information to application requirements |
| Validation | Apply consistency checks and business rules |
| Persistence | Store integrated information in PostgreSQL |
| Synchronization | Maintain updated application data |
| Consumption | Provide information to enterprise applications |

The integration layer combines database operations and application-level processing according to the requirements of each data workflow.

---

## Automated Data Synchronization

The solution supports scheduled integration processes responsible for keeping corporate application data updated.

Order and customer information used by Repor Track is synchronized at 15-minute intervals.

### Synchronization Objectives

- Maintain updated operational information.
- Reduce dependency on manual data transfers.
- Prevent duplicate records.
- Support repeated execution of integration processes.
- Allow controlled reprocessing.
- Maintain consistency between source and destination systems.

### Conceptual Synchronization Workflow

```mermaid
flowchart TD
    A["Scheduled Execution"] --> B["Extract Source Records"]
    B --> C["Process and Validate"]
    C --> D{"Record Already Exists?"}
    D -->|Yes| E["Apply Update Rules"]
    D -->|No| F["Insert Record"]
    E --> G["Persist Integrated Data"]
    F --> G
    G --> H["Integration Monitoring"]
```

This diagram illustrates the general synchronization principles rather than the exact internal implementation.

---

## Data Quality & Reliability

Data consistency is an important requirement when multiple applications consume information originating from the same ERP.

The integration services address this requirement through:

- Business rule validation.
- Duplicate prevention.
- Controlled data reprocessing.
- Consistent source-to-destination data mapping.
- Integration monitoring.
- Reusable data processing logic.

These mechanisms support reliable and repeatable integration processes.

---

## Shared Data Ecosystem

One of the main characteristics of the solution is its ability to support multiple enterprise applications through shared integrated data.

```mermaid
flowchart TD
    ERP["Consinco ERP / Oracle"]
    INTEGRATION["C# .NET Integration Services"]
    DATA[("Integrated PostgreSQL Data")]

    ERP --> INTEGRATION
    INTEGRATION --> DATA

    DATA --> TRACK["Repor Track"]
    DATA --> SUPPLIER["Supplier Portal"]

    TRACK --> LOGISTICS["Logistics and Delivery Operations"]
    SUPPLIER --> INDICATORS["Supplier Indicators and Analytics"]
```

### Repor Track

Integrated information supports:

- Order tracking.
- Customer information.
- Logistics operations.
- Delivery management.
- Customer-facing applications.

### Supplier Portal

Integrated information supports:

- Supplier-related data.
- Purchase order information.
- Business performance indicators.
- OTIF analysis.
- ABC analysis.

The shared data layer reduces the need to implement independent ERP synchronization processes for each application.

---

## Technical Challenges

### Enterprise ERP Integration

Integrating an existing ERP with independent applications requires understanding database relationships, business rules and operational requirements.

The integration layer provides a controlled approach to accessing and processing ERP information.

### Heterogeneous Databases

Oracle and PostgreSQL have different database characteristics, data types and SQL implementations.

The integration services handle data processing between these environments according to application requirements.

### Data Consistency

Multiple enterprise applications depend on consistent and updated information.

Validation and synchronization mechanisms support the reliability of integrated records.

### Duplicate Prevention and Reprocessing

Repeated execution of integration workflows must not introduce unintended duplicate records.

The solution supports duplicate prevention and controlled reprocessing of integration data.

### Reusable Integration Services

Developing independent integration logic for every application increases maintenance requirements.

The shared integration layer allows multiple corporate applications to consume integrated information.

---

## Technology Stack

| Category | Technologies |
| :--- | :--- |
| Programming Language | C# |
| Development Platform | .NET |
| Backend Integration | REST APIs |
| Source Database | Oracle |
| Target Database | PostgreSQL |
| Database Development | SQL, PL/SQL |
| Data Processing | ETL/ELT |
| Data Integration | Scheduled synchronization |
| Version Control | Git |
| ERP | Consinco |

---

## Results & Business Value

The project delivers capabilities that support:

- Automated integration between enterprise databases.
- Scheduled synchronization of operational information.
- Centralized integrated application data.
- Reduced duplication of integration logic.
- Shared data consumption across corporate applications.
- Controlled data reprocessing.
- Improved consistency of integrated information.
- Reduced dependency on direct ERP database access by individual applications.

### Implemented Capabilities

| Capability | Status |
| :--- | :--- |
| C# .NET integration services | Implemented |
| REST API integration | Implemented |
| Oracle data extraction | Implemented |
| PostgreSQL data persistence | Implemented |
| Automated ETL/ELT workflows | Implemented |
| Scheduled synchronization | Implemented |
| Duplicate prevention | Implemented |
| Controlled data reprocessing | Implemented |
| Repor Track integration | Implemented |
| Supplier Portal data integration | Implemented |

---

## Related Projects

This integration solution supports a broader enterprise software ecosystem.

- [Repor Track](../repor-track/README.md)
- [Repor Track Mobile](../repor-track-mobile/README.md)
- Supplier Portal
- DevOps & CI/CD

---

## Confidentiality

Corporate Data Integration is a proprietary enterprise solution developed at AMEV - Repor Atacadista.

This case study documents my individual technical contributions, data engineering experience and the conceptual architecture of the solution.

Internal source code, database schemas, SQL scripts, API endpoints, credentials, infrastructure configurations and confidential business information are not publicly available.

The diagrams presented here are simplified representations intended for professional documentation.

---

## Author

**Diego Damasceno**

Backend Developer | Data Engineering

[LinkedIn](https://www.linkedin.com/in/diego-damascenos/) |
[GitHub](https://github.com/diegodamascenos)

[Return to Professional Portfolio](../../README.md)
