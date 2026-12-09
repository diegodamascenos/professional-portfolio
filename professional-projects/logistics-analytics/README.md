
<h1 align="center">Logistics Analytics</h1>

<h3 align="center">
  Operational Intelligence & Automated Logistics Monitoring
</h3>

<p align="center">
  Data Analytics • Business Intelligence • Python Development • Data Visualization
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white"/>
  <img src="https://img.shields.io/badge/Dash-008DE4?style=flat-square&logo=plotly&logoColor=white"/>
  <img src="https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white"/>
  <img src="https://img.shields.io/badge/Oracle-C74634?style=flat-square&logo=oracle&logoColor=white"/>
  <img src="https://img.shields.io/badge/SQL-336791?style=flat-square"/>
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black"/>
  <img src="https://img.shields.io/badge/Business_Intelligence-0369A1?style=flat-square"/>
</p>

---

## Project Information

| Information | Details |
| :--- | :--- |
| Company | AMEV - Repor Atacadista |
| Industry | Wholesale and Distribution |
| Project | Logistics Analytics |
| Category | Operational Analytics & Business Intelligence |
| Business Area | Logistics |
| Development | Individual development |
| My Role | Python Developer & Data Analytics Developer |
| Programming Language | Python |
| Visualization Framework | Dash, Plotly |
| Data Processing | Pandas |
| Source Database | Oracle |
| ERP | Consinco |
| Data Refresh Interval | 5 minutes |
| Deployment Environment | Ubuntu Linux |
| Status | Deployed; no longer actively used in operations |
| Repository | Proprietary source code |

## Project Overview

Logistics Analytics is an enterprise dashboard solution developed to provide operational visibility into warehouse and logistics activities.

The application connects to the Oracle-based Consinco ERP environment, extracts operational information, processes logistics data and presents interactive performance indicators.

I was responsible for developing the complete analytics solution, including database integration, data processing, indicator calculation, dashboard development and application deployment.

The dashboards were designed for operational monitoring through dedicated television displays, allowing logistics teams to follow the progress of warehouse activities.

The solution supports automated data refresh at five-minute intervals.

---

## Project Highlights

| Metric | Result |
| :--- | :--- |
| Data refresh interval | 5 minutes |
| Main operational stages | Picking, checking and billing |
| Data source | Oracle / Consinco ERP |
| Dashboard framework | Dash and Plotly |
| Data processing | Python and Pandas |
| Visualization environment | Operational monitoring displays |
| Deployment | Ubuntu Linux |

---

## Business Context

Wholesale and distribution operations involve multiple warehouse activities that must be coordinated throughout the order fulfillment process.

Operational teams require access to updated information about picking, checking and billing readiness to identify pending activities and organize their daily workflows.

The Logistics Analytics solution was developed to centralize this information through automated dashboards.

### Project Objectives

- Provide centralized operational visibility.
- Monitor warehouse picking progress.
- Monitor order checking progress.
- Identify loads awaiting billing.
- Present updated logistics performance indicators.
- Reduce dependency on manual information retrieval.
- Support operational coordination.
- Provide visual monitoring through dedicated displays.

---

## System Architecture

The following diagram presents a simplified conceptual view of the analytics solution.

```mermaid
flowchart TD
    ERP["Consinco ERP"]
    DB[("Oracle Database")]
    SQL["SQL Queries and Database Views"]

    subgraph Processing["Python Analytics Layer"]
        EXTRACT["Data Extraction"]
        PANDAS["Pandas Data Processing"]
        KPI["Operational KPI Calculation"]
    end

    DASH["Dash Application"]
    PLOTLY["Plotly Visualizations"]
    TV["Operational Monitoring Displays"]
    REFRESH["5-Minute Refresh Cycle"]

    ERP --- DB
    DB --> SQL
    SQL --> EXTRACT
    EXTRACT --> PANDAS
    PANDAS --> KPI
    KPI --> DASH
    DASH --> PLOTLY
    PLOTLY --> TV
    REFRESH --> EXTRACT
```

### Architecture Components

| Component | Responsibility |
| :--- | :--- |
| Consinco ERP | Source of corporate logistics information |
| Oracle Database | Operational data storage |
| SQL Queries and Views | Data extraction and aggregation |
| Python | Application logic and data processing |
| Pandas | Data transformation and preparation |
| Dash | Interactive dashboard application |
| Plotly | Operational data visualization |
| Automated Refresh | Periodic data updates |
| Monitoring Displays | Operational information presentation |

The architecture is intentionally simplified to protect internal implementation details.

---

## My Contributions

I was responsible for developing and deploying the analytics solution, including:

### Data Extraction

- Development of SQL queries for logistics information.
- Integration with the Oracle database.
- Extraction of operational information from ERP database views.
- Selection of relevant logistics records.
- Preparation of data for analytical processing.

### Data Processing

- Development of data processing routines using Python.
- Data manipulation and transformation using Pandas.
- Calculation of operational performance indicators.
- Data aggregation and categorization.
- Preparation of datasets for visualization.
- Processing of logistics status information.

### Dashboard Development

- Development of interactive dashboards using Dash.
- Creation of operational visualizations using Plotly.
- Implementation of horizontal progress charts.
- Development of dynamic filtering functionality.
- Implementation of light and dark visual themes.
- Development of automatic dashboard refresh.
- Implementation of dashboard carousel functionality.

### Application Deployment

- Deployment of the Python application on Ubuntu Linux.
- Configuration of the Python virtual environment.
- Configuration of application service execution.
- Application maintenance and troubleshooting.
- Preparation of dashboards for operational television displays.

---

## Data Processing Pipeline

The analytics solution retrieves operational information from the ERP and transforms it into visual performance indicators.

```mermaid
flowchart LR
    A["Oracle Database"]
    B["SQL Extraction"]
    C["Python / Pandas"]
    D["Data Transformation"]
    E["KPI Calculation"]
    F["Dash / Plotly"]
    G["Operational Monitoring"]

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
| Extraction | Retrieve relevant operational information |
| Processing | Prepare and manipulate extracted records |
| Transformation | Organize data according to analytical requirements |
| Aggregation | Consolidate operational information |
| KPI Calculation | Calculate progress and performance indicators |
| Visualization | Present information through interactive dashboards |
| Refresh | Periodically retrieve updated information |

The pipeline supports automated analytical processing without requiring manual preparation of dashboard datasets.

---

## Logistics Performance Indicators

The dashboards focus on monitoring the main operational stages of warehouse order fulfillment.

### Picking Progress

The picking indicator provides visibility into the progress of product separation activities.

The dashboard presents percentage-based progress information, supporting the identification of pending and completed picking activities.

### Checking Progress

The checking indicator provides visibility into the verification stage of warehouse operations.

The dashboard presents percentage-based checking progress, supporting the identification of activities that still require operational attention.

### Billing Readiness

The dashboard identifies loads awaiting billing after the relevant warehouse processing stages.

This information supports visibility into the transition between warehouse operations and subsequent financial and logistics processes.

### Conceptual Operational Workflow

```mermaid
flowchart LR
    A["Warehouse Picking"]
    B["Order Checking"]
    C["Awaiting Billing"]
    D["Billing"]

    A --> B
    B --> C
    C --> D
```

The dashboard monitors operational information associated with these stages rather than executing the underlying ERP transactions.

---

## Dashboard Features

### Operational Progress Visualization

Horizontal progress charts provide a visual representation of picking and checking activities.

The visualizations were designed to make operational progress easier to interpret on monitoring displays.

### Dynamic Filtering

The application supports filtering based on relevant operational information, including:

- Logistics status.
- Operational descriptions.
- Date-related information.

These filters allow users to focus on specific operational records.

### Automatic Data Refresh

The dashboards automatically refresh their information at five-minute intervals.

This mechanism reduces the need for manual dashboard updates and supports periodic operational monitoring.

### Dashboard Carousel

The application includes carousel functionality to support the presentation of dashboard information on dedicated monitoring displays.

### Visual Themes

Light and dark visual themes were implemented to support different visualization environments.

---

## Automated Refresh Workflow

The application periodically retrieves updated operational information from the Oracle database.

```mermaid
flowchart TD
    A["Dashboard Application"]
    B["Scheduled Refresh Event"]
    C["Execute SQL Queries"]
    D["Process Updated Data"]
    E["Calculate Operational Indicators"]
    F["Update Visualizations"]
    G["Wait for Next Refresh"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> B
```

### Refresh Characteristics

| Characteristic | Description |
| :--- | :--- |
| Refresh interval | 5 minutes |
| Data source | Oracle database |
| Processing | Python and Pandas |
| Visualization | Dash and Plotly |
| Update mechanism | Automated periodic refresh |

The solution provides periodically refreshed operational information rather than event-driven, real-time streaming.

---

## Data Visualization Design

The dashboard interface was developed for practical operational use.

### Design Objectives

- Present information clearly on large displays.
- Make operational progress easy to interpret.
- Highlight pending warehouse activities.
- Provide consistent visual representations.
- Reduce unnecessary visual complexity.
- Support continuous operational monitoring.
- Allow filtering of relevant information.

Plotly was used to create interactive visualizations, while Dash provided the application framework responsible for rendering and updating dashboard components.

---

## ERP Integration

The solution retrieves operational information directly from the Oracle-based Consinco ERP environment.

### Integration Responsibilities

- Access existing ERP logistics information.
- Retrieve picking and checking progress.
- Retrieve load-related operational records.
- Process logistics status information.
- Transform operational records into analytical datasets.
- Provide updated information for dashboard visualization.

The application uses existing corporate data as the foundation for operational analytics.

Internal database objects, SQL queries and proprietary business rules are intentionally omitted.

---

## Deployment Architecture

The analytics application was deployed on an Ubuntu Linux server.

```mermaid
flowchart TD
    DB[("Oracle Database")]

    subgraph Server["Ubuntu Linux Server"]
        SERVICE["Application Service"]
        VENV["Python Virtual Environment"]
        APP["Dash Analytics Application"]
    end

    BROWSER["Web Browser"]
    DISPLAY["Operational Monitoring Display"]

    SERVICE --> APP
    VENV --> APP
    APP <--> DB
    APP --> BROWSER
    BROWSER --> DISPLAY
```

### Deployment Components

| Component | Responsibility |
| :--- | :--- |
| Ubuntu Linux | Application hosting |
| Python Virtual Environment | Dependency isolation |
| Application Service | Application execution |
| Dash Application | Dashboard processing and visualization |
| Oracle Database | Operational data source |
| Web Browser | Dashboard presentation |
| Monitoring Display | Operational visualization |

The deployment model supports centralized application hosting and browser-based access to dashboard information.

---

## Technical Challenges

### Enterprise Data Extraction

Operational information must be retrieved from existing ERP database structures.

Developing the solution required understanding logistics data relationships and identifying the information relevant to operational monitoring.

### KPI Calculation

Operational records must be transformed into meaningful progress indicators.

The processing layer organizes and aggregates data to support percentage-based visualizations.

### Automated Data Updates

Operational information changes throughout the day.

The application implements periodic refresh mechanisms to retrieve and present updated information.

### Visualization Usability

Dashboards intended for operational television displays require clear and easily interpretable visualizations.

The interface was developed to emphasize operational progress and relevant status information.

### Application Deployment

Deploying a Python analytics application requires dependency management, application execution configuration and database connectivity.

The solution was hosted on Ubuntu Linux using an isolated Python environment and application service.

---

## Technology Stack

| Category | Technologies |
| :--- | :--- |
| Programming Language | Python |
| Data Processing | Pandas |
| Data Visualization | Plotly |
| Dashboard Framework | Dash |
| Database | Oracle |
| Database Development | SQL |
| Enterprise System | Consinco ERP |
| Analytics | Operational KPIs |
| Operating System | Ubuntu Linux |
| Dependency Management | Python Virtual Environment |
| Application Hosting | Linux Application Service |
| Visualization Environment | Web Browser, Monitoring Displays |

---

## Results & Business Value

The solution delivered capabilities that supported:

- Centralized logistics information.
- Automated operational dashboard updates.
- Improved visibility into warehouse activities.
- Monitoring of picking and checking progress.
- Identification of loads awaiting billing.
- Operational information presentation on dedicated displays.
- Reduced dependency on manual information retrieval.
- Support for warehouse organization and operational coordination.

### Documented Deliverables

| Deliverable | Status |
| :--- | :--- |
| Oracle database integration | Implemented |
| SQL data extraction | Implemented |
| Python data processing | Implemented |
| Operational KPI calculation | Implemented |
| Interactive dashboards | Implemented |
| Horizontal progress charts | Implemented |
| Dynamic filtering | Implemented |
| Light and dark themes | Implemented |
| Dashboard carousel | Implemented |
| Five-minute automatic refresh | Implemented |
| Ubuntu Linux deployment | Completed |
| Operational monitoring displays | Previously used |

The application remains deployed but is no longer actively used in current logistics operations.

No quantitative productivity or financial improvement measurements are claimed.

---

## Engineering Skills Demonstrated

- Python Development
- Data Analytics
- Business Intelligence
- SQL Development
- Oracle Database Integration
- Data Extraction and Transformation
- Data Aggregation
- KPI Development
- Interactive Data Visualization
- Dashboard Development
- Automated Data Refresh
- Linux Application Deployment
- Enterprise System Integration

---

## Related Projects

This solution is part of my professional experience developing enterprise applications, analytical tools and automated data workflows.

- [Portal AMEV](../portal-amev/README.md)
- [Corporate Data Integration](../corporate-data-integration/README.md)
- [Repor Track](../repor-track/README.md)
- [Supplier Portal](../supplier-portal/README.md)
- [Bank Reconciliation Automation](../bank-reconciliation/README.md)

---

## Confidentiality

Logistics Analytics is a proprietary corporate solution developed at AMEV - Repor Atacadista.

This case study documents my individual technical contributions, analytical experience, implemented capabilities and the conceptual architecture of the solution.

Internal source code, database schemas, SQL queries, operational records, customer information, credentials and infrastructure configurations are not publicly available.

The diagrams presented here are simplified representations intended for professional documentation.

---

## Author

**Diego Damasceno**

Backend Developer | Data Engineering | Data Analytics

[LinkedIn](https://www.linkedin.com/in/diego-damascenos/) |
[GitHub](https://github.com/diegodamascenos)

[Return to Professional Portfolio](../../README.md)
