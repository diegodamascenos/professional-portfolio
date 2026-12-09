
<h1 align="center">Supplier Portal</h1>

<h3 align="center">
  Enterprise Supplier Management & Business Analytics
</h3>

<p align="center">
  Backend Development • Data Integration • Business Analytics • ERP Integration
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/>
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white"/>
  <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white"/>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/SQL-336791?style=flat-square"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white"/>
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"/>
</p>

---

## Project Information

| Information | Details |
| :--- | :--- |
| Company | AMEV - Repor Atacadista |
| Industry | Wholesale and Distribution |
| Project | Supplier Portal |
| Project Start | October 2026 |
| Documented Contribution Period | November 4-17, 2026 |
| Development | Collaborative corporate project |
| My Role | Backend Development, Data Integration and Business Rules |
| Frontend | Angular 21, TypeScript |
| Backend | Node.js, Express |
| Database | PostgreSQL |
| ERP | Consinco |
| Repository | Proprietary source code |

## Project Overview

The Supplier Portal is an enterprise web application developed to centralize supplier information, purchase orders, financial records and business performance indicators.

The application provides suppliers and authorized users with access to relevant commercial and financial information through an integrated digital environment.

My contributions focused on backend development, data integration, SQL query optimization, business rule validation and the implementation of supplier performance indicators.

The project consumes integrated corporate data maintained through the enterprise integration services developed in C# and .NET.

## Business Context

Supplier management involves information distributed across purchasing, commercial and financial processes.

Providing consistent access to this information requires integration with enterprise systems and careful implementation of business rules.

The Supplier Portal was developed to address these requirements by centralizing relevant information within a dedicated application.

Its main objectives include:

- Centralizing supplier information.
- Providing visibility into purchase orders.
- Supporting access to financial records.
- Monitoring supplier performance.
- Reducing dependency on manual information requests.
- Improving consistency between portal information and ERP records.
- Supporting commercial and purchasing operations.

---

## System Architecture

The following diagram presents a simplified conceptual view of the application and its integration with the corporate data ecosystem.

```mermaid
flowchart TD
    ERP["Consinco ERP / Oracle"]
    INT["C# .NET Integration Services"]
    DB[("Shared PostgreSQL Database")]
    API["Node.js / Express Backend"]
    WEB["Angular Supplier Portal"]
    SUPPLIER["Supplier"]
    RCA["Sales Representative"]

    ERP --> INT
    INT --> DB
    API <--> DB
    WEB <--> API
    SUPPLIER <--> WEB
    RCA <--> WEB
```

### Architecture Components

| Component | Responsibility |
| :--- | :--- |
| Consinco ERP | Corporate purchasing, commercial and financial information |
| Integration Services | Automated data integration between enterprise databases |
| PostgreSQL | Shared integrated application data |
| Node.js / Express | Backend services, business rules and REST APIs |
| Angular | Supplier-facing web application |
| Access Control | Supplier and sales representative access rules |

The application consumes data from the shared integration environment rather than maintaining a separate ERP synchronization pipeline.

The initial application architecture and foundational components were developed collaboratively, with the main architectural implementation led by another team member.

---

## My Contributions

My work focused on improving existing application functionality and implementing additional business requirements.

### Backend Development

- Development and maintenance of backend functionality.
- Implementation and adjustment of business rules.
- Integration of supplier-related information.
- Development and optimization of SQL queries.
- Validation of application responses against ERP information.
- Improvements to existing data retrieval workflows.

### Supplier Performance Indicators

- Integration of the official corporate OTIF indicator.
- Implementation of weighted supplier performance calculations.
- Validation of indicators by supplier and company.
- Alignment of portal indicators with established business rules.

### Purchase Order Management

- Correction of purchase order filtering rules.
- Validation of received, canceled and rejected order conditions.
- Improvements to open purchase order calculations.
- Application of company and store-specific filters.
- Standardization of purchase order information.
- Removal of unnecessary order number prefixes from displayed records.

### Financial Information

- Integration of payment slip information with accounts payable records.
- Association of financial records with invoice information.
- Validation of financial document status.
- Correction of displayed financial totals.
- Grouping of outstanding payable records.
- Improvements to financial data consistency.

### Access Control and User Experience

- Adjustments to supplier and sales representative access rules.
- Improvements to company selection using corporate identification.
- Navigation shortcut improvements.
- Password visibility functionality.
- Improvements to application usability and information presentation.

### Software Quality

- Improvements to existing application performance.
- Contributions to automated testing.
- Updates to application data dictionaries.
- Validation of business rules and expected application behavior.

---

## Supplier Performance — OTIF

OTIF stands for On Time In Full, a logistics and supplier performance indicator used to evaluate delivery punctuality and fulfillment completeness.

The Supplier Portal integrates the official corporate OTIF calculation, allowing performance information to be presented according to established business rules.

My contribution involved implementing and validating the weighted indicator by supplier and company.

### Conceptual Indicator Workflow

```mermaid
flowchart LR
    A["Purchase Orders"]
    B["Delivery and Receipt Records"]
    C["Business Rule Validation"]
    D["Official Weighted OTIF Calculation"]
    E["Supplier and Company Indicators"]
    F["Supplier Portal"]

    A --> C
    B --> C
    C --> D
    D --> E
    E --> F
```

### Implementation Objectives

- Maintain consistency with official corporate indicators.
- Apply the established weighted calculation rules.
- Provide supplier-specific performance information.
- Respect company-level data segmentation.
- Avoid inconsistencies between portal and internal indicators.

The proprietary calculation formula and internal weighting rules are intentionally omitted.

---

## Purchase Order Business Rules

Purchase order information must reflect the actual operational status of each order.

During development, I contributed to correcting and validating the rules used to identify open purchase orders.

The implementation considers relevant business conditions, including:

- Order approval and rejection status.
- Received quantities and receipt status.
- Canceled orders.
- Company and store relationships.
- Remaining purchase order information.

### Conceptual Validation Workflow

```mermaid
flowchart TD
    A["Purchase Order Records"] --> B["Validate Supplier and Company"]
    B --> C["Evaluate Order Status"]
    C --> D["Evaluate Receipt and Cancellation Information"]
    D --> E["Apply Open Order Business Rules"]
    E --> F["Consistent Purchase Order Results"]
    F --> G["Supplier Portal"]
```

The diagram illustrates the general validation process without exposing proprietary filtering conditions or database structures.

---

## Financial Data Integration

The portal provides access to supplier-related financial information originating from enterprise accounts payable processes.

My contributions included improving the relationship between payment records, invoices, payment slips and financial document status.

### Conceptual Financial Workflow

```mermaid
flowchart TD
    A["Integrated Accounts Payable Data"]
    B["Invoice Information"]
    C["Payment Slip Information"]
    D["Financial Data Processing"]
    E["Document Status and Validation"]
    F["Supplier Financial Interface"]

    A --> D
    B --> D
    C --> D
    D --> E
    E --> F
```

### Implementation Focus

- Consistency between financial records and invoices.
- Accurate presentation of payment slip information.
- Validation of financial document status.
- Consistent financial totals.
- Grouping of outstanding payable records.
- Supplier-specific financial information.

---

## Query Optimization & Performance

Enterprise applications frequently depend on complex queries involving multiple business entities and relationships.

Some existing application screens required improvements to their data retrieval performance.

My contributions included reviewing and optimizing SQL queries, adjusting filtering conditions and improving the processing of financial and purchase order information.

### Optimization Objectives

- Reduce unnecessary data processing.
- Improve query filtering.
- Maintain correct business results.
- Improve application responsiveness.
- Avoid inconsistencies in aggregated information.

Parameterized PostgreSQL queries were used within the backend application.

Specific execution plans, database indexes, internal queries and performance measurements are not disclosed.

---

## Shared Enterprise Data Integration

The Supplier Portal consumes information from the shared corporate integration environment.

This environment is maintained through integration services developed in C# and .NET, connecting the Oracle-based Consinco ERP to PostgreSQL.

```mermaid
flowchart TD
    ERP["Consinco ERP / Oracle"]
    INT["Corporate Data Integration"]
    DB[("Shared PostgreSQL Data")]

    ERP --> INT
    INT --> DB

    DB --> TRACK["Repor Track"]
    DB --> PORTAL["Supplier Portal"]

    PORTAL --> ORDERS["Purchase Orders"]
    PORTAL --> FINANCE["Financial Information"]
    PORTAL --> OTIF["Supplier Performance"]
    PORTAL --> ABC["ABC Analysis"]
```

The shared data environment allows multiple applications to consume integrated corporate information without implementing independent synchronization pipelines.

The integration services are documented separately in the Corporate Data Integration case study.

---

## Technical Challenges

### Business Rule Consistency

Supplier information must reflect the same business rules used by internal purchasing and financial processes.

Validating application results against official corporate information was an important part of the development process.

### Financial Data Accuracy

Financial information requires consistent relationships between invoices, payment records and document status.

The implemented adjustments focused on improving the accuracy and presentation of these records.

### Supplier Performance Indicators

Performance indicators must follow established corporate calculation rules.

The OTIF implementation was aligned with the official weighted supplier performance methodology.

### Data Retrieval Performance

Complex SQL queries can affect application responsiveness.

Query reviews and filtering improvements were implemented while preserving the expected business results.

### Collaborative Development

The project required working within an existing application architecture and coordinating changes with other developers.

My contributions focused on extending and improving the application while respecting its established technical structure.

---

## Technology Stack

| Category | Technologies |
| :--- | :--- |
| Frontend | Angular 21, TypeScript |
| Backend | Node.js, Express |
| Database | PostgreSQL |
| Database Development | SQL |
| Data Integration | C# .NET Integration Services |
| Enterprise Systems | Consinco ERP |
| Analytics | OTIF, ABC Analysis |
| Automated Testing | Vitest |
| Containerization | Docker |
| Version Control | Git |
| Software Delivery | GitHub Actions, CI/CD |

---

## Development Contributions

The documented contribution period covers November 4-17, 2026.

| Contribution Metric | Result |
| :--- | :--- |
| Total commits | 46 |
| Non-merge commits | 26 |
| Merge commits | 20 |
| Development model | Collaborative |
| Main contribution areas | Backend, SQL, business rules and analytics |

Commit counts represent documented development activity and are not intended as a standalone measure of software quality or individual productivity.

---

## Results & Business Value

My contributions supported improvements in:

- Supplier performance indicator consistency.
- Purchase order information accuracy.
- Financial record presentation.
- Payment slip information integration.
- Company-specific data filtering.
- Application query performance.
- User experience and access rules.
- Business rule alignment with enterprise systems.

### Documented Deliverables

| Deliverable | Status |
| :--- | :--- |
| Official weighted OTIF integration | Implemented |
| Purchase order filtering improvements | Implemented |
| Financial information adjustments | Implemented |
| Payment slip integration improvements | Implemented |
| Outstanding payable record grouping | Implemented |
| SQL query optimization | Implemented |
| Access rule improvements | Implemented |
| User interface adjustments | Implemented |

---

## Related Projects

The Supplier Portal is part of a broader corporate application ecosystem.

- [Corporate Data Integration](../corporate-data-integration/README.md)
- [Repor Track](../repor-track/README.md)
- DevOps & CI/CD

---

## Confidentiality

The Supplier Portal is a proprietary corporate application developed at AMEV - Repor Atacadista.

This case study documents my individual contributions within a collaborative software development project.

The application architecture and foundational development involved contributions from other team members.

Internal source code, supplier information, financial records, database schemas, business formulas, credentials and infrastructure configurations are not publicly available.

The diagrams presented here are simplified representations intended for professional documentation.

---

## Author

**Diego Damasceno**

Backend Developer | Data Engineering

[LinkedIn](https://www.linkedin.com/in/diego-damascenos/) |
[GitHub](https://github.com/diegodamascenos)

[Return to Professional Portfolio](../../README.md)
