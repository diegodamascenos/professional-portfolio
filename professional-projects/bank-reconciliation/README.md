
<h1 align="center">Bank Reconciliation Automation</h1>

<h3 align="center">
  Enterprise Financial Process Automation & RPA
</h3>

<p align="center">
  Python Development • Robotic Process Automation • Financial Operations • ERP Integration
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/RPA-0369A1?style=flat-square"/>
  <img src="https://img.shields.io/badge/PyAutoGUI-475569?style=flat-square"/>
  <img src="https://img.shields.io/badge/pywinauto-475569?style=flat-square"/>
  <img src="https://img.shields.io/badge/Loguru-15803D?style=flat-square"/>
  <img src="https://img.shields.io/badge/Windows-0078D4?style=flat-square&logo=windows&logoColor=white"/>
  <img src="https://img.shields.io/badge/Production-15803D?style=flat-square"/>
</p>

---

## Project Information

| Information | Details |
| :--- | :--- |
| Company | AMEV - Repor Atacadista |
| Industry | Wholesale and Distribution |
| Project | Bank Reconciliation Automation |
| Category | Robotic Process Automation (RPA) |
| Business Area | Finance |
| Development | Individual development |
| My Role | Python Developer & Automation Engineer |
| Programming Language | Python |
| Enterprise System | Consinco ERP |
| Supported Banks | Bradesco and Santander |
| Input Formats | TXT and CSV |
| Status | In production |
| Repository | Proprietary source code |

## Project Overview

Bank Reconciliation Automation is an enterprise automation solution developed to streamline financial reconciliation processes within the Consinco ERP.

The solution automates repetitive activities previously performed manually by the finance department, including bank file processing, ERP navigation and financial transaction registration.

I was responsible for developing the automation using Python and Robotic Process Automation techniques.

The solution integrates bank statement processing with desktop application automation, business rule validation, structured logging and error handling.

The automation reduced the execution time of the documented financial workflow from more than two hours to approximately 30 minutes.

---

## Project Highlights

| Metric | Result |
| :--- | :--- |
| Previous manual execution time | More than 120 minutes |
| Automated execution time | Approximately 30 minutes |
| Estimated execution time reduction | At least 75% |
| Estimated time saved per execution | At least 90 minutes |
| Supported banking institutions | 2 |
| Execution frequency | Daily |
| Operational status | In production |

The results are based on the documented operational execution times.

---

## Business Context

Bank reconciliation is an essential financial process used to verify and align banking transactions with internal financial records.

Before the automation, the process required manual interaction with bank files and repetitive operations within the ERP.

This workflow involved navigating application screens, selecting financial parameters, processing transaction information and registering financial records.

The automation was developed to address the following challenges:

- Time-consuming manual execution.
- Repetitive ERP interactions.
- Processing of bank-specific file formats.
- Operational dependency on manual data entry.
- Limited traceability of execution events.
- Potential inconsistencies caused by repetitive manual activities.

### Project Objectives

- Automate repetitive financial operations.
- Reduce reconciliation execution time.
- Process bank-specific input files.
- Standardize ERP interaction workflows.
- Improve execution traceability.
- Support error identification and operational recovery.
- Reduce manual operational effort.

---

## System Architecture

The following diagram presents a conceptual view of the automation architecture.

```mermaid
flowchart TD
    BRADESCO["Bradesco Bank Files"]
    SANTANDER["Santander Bank Files"]

    subgraph Automation["Python RPA Automation"]
        INPUT["File Processing"]
        VALIDATION["Data Validation"]
        RULES["Business Rules"]
        RPA["Desktop Automation"]
        LOGS["Logging and Error Handling"]
    end

    ERP["Consinco ERP"]
    FINANCE["Financial Reconciliation"]

    BRADESCO --> INPUT
    SANTANDER --> INPUT
    INPUT --> VALIDATION
    VALIDATION --> RULES
    RULES --> RPA
    RPA --> ERP
    ERP --> FINANCE
    INPUT --> LOGS
    VALIDATION --> LOGS
    RPA --> LOGS
```

### Architecture Components

| Component | Responsibility |
| :--- | :--- |
| Bank Files | Source of banking transaction information |
| File Processing | Reading and interpreting input files |
| Data Validation | Checking information required for processing |
| Business Rules | Applying financial workflow requirements |
| Desktop Automation | Automating interactions with the ERP |
| Consinco ERP | Financial transaction registration |
| Logging | Execution traceability and error identification |

The architecture is intentionally simplified to protect proprietary financial workflows and implementation details.

---

## My Contributions

I was responsible for developing the automation solution, including:

### Python Development

- Development of the automation using Python.
- Implementation of bank file processing routines.
- Development of reusable automation functions.
- Implementation of conditional processing workflows.
- Integration of financial business rules.
- Development of error handling mechanisms.

### Robotic Process Automation

- Automation of desktop application interactions.
- Automation of ERP screen navigation.
- Automation of financial operation selection.
- Automation of account and reconciliation period selection.
- Automation of financial transaction registration.
- Implementation of keyboard and mouse interactions.
- Integration with Windows application controls.

### Financial Data Processing

- Processing of TXT and CSV files.
- Support for Bradesco and Santander banking information.
- Extraction of transaction-related data.
- Adaptation of bank-specific input structures.
- Validation of information before ERP registration.
- Integration of processed data with financial workflows.

### Reliability and Maintenance

- Implementation of structured application logging.
- Development of exception handling.
- Support for operational error identification.
- Support for execution recovery.
- Maintenance of the automation in production.
- Troubleshooting of ERP interaction issues.

---

## Automated Reconciliation Workflow

The automation follows a structured process for reading banking information and registering financial transactions within the ERP.

```mermaid
flowchart TD
    A["Start Automation"]
    B["Identify Bank and Input File"]
    C["Read Bank File"]
    D["Process and Validate Data"]
    E["Navigate to ERP Financial Module"]
    F["Select Reconciliation Parameters"]
    G["Process Financial Transactions"]
    H["Register Transactions in ERP"]
    I["Record Execution Events"]
    J["Complete Automation"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
```

### Workflow Responsibilities

| Stage | Responsibility |
| :--- | :--- |
| Input identification | Identify the banking institution and input file |
| File processing | Read and interpret transaction information |
| Data validation | Check information required by the workflow |
| ERP navigation | Access the appropriate financial functionality |
| Parameter selection | Configure the reconciliation operation |
| Transaction processing | Prepare financial information for registration |
| ERP registration | Execute the required financial operations |
| Logging | Record relevant execution events |

---

## Multi-Bank File Processing

The automation supports financial workflows involving two banking institutions.

- Bradesco
- Santander

Different banking institutions may provide transaction information using different file structures and formats.

The solution processes bank-specific input files and prepares the information required by the ERP reconciliation workflow.

```mermaid
flowchart TD
    INPUT["Bank Input Files"]
    BANK{"Bank Identification"}
    BRADESCO["Bradesco Processing"]
    SANTANDER["Santander Processing"]
    DATA["Processed Transaction Data"]
    VALIDATION["Business Rule Validation"]
    ERP["ERP Automation"]

    INPUT --> BANK
    BANK -->|Bradesco| BRADESCO
    BANK -->|Santander| SANTANDER
    BRADESCO --> DATA
    SANTANDER --> DATA
    DATA --> VALIDATION
    VALIDATION --> ERP
```

### Processing Objectives

- Support different banking file structures.
- Standardize transaction processing.
- Apply bank-specific processing requirements.
- Validate information before ERP interaction.
- Reduce duplicated manual activities.

---

## Desktop Automation & ERP Integration

The automation interacts with the Consinco ERP through desktop automation techniques.

Rather than relying exclusively on direct database operations, the solution automates existing application workflows through the graphical user interface.

This approach allows the automation to operate within the existing ERP financial process.

### Automation Technologies

| Technology | Responsibility |
| :--- | :--- |
| PyAutoGUI | Keyboard, mouse and graphical interface automation |
| pywinauto | Windows application interaction |
| keyboard | Keyboard interaction |
| Pillow | Image processing support |
| pywin32 | Windows system integration |
| Loguru | Application logging |

### ERP Automation Capabilities

- Navigation through financial application screens.
- Selection of financial operations.
- Selection of reconciliation parameters.
- Bank account and period selection.
- Processing of financial transaction information.
- Registration of financial records.

Internal ERP operation identifiers and proprietary financial procedures are intentionally omitted.

---

## Error Handling & Execution Reliability

Financial automation requires careful handling of operational errors and unexpected application behavior.

The solution includes logging and exception handling mechanisms to support execution monitoring and troubleshooting.

```mermaid
flowchart TD
    A["Execute Automation Step"]
    B{"Execution Successful?"}
    C["Continue Workflow"]
    D["Capture Error Information"]
    E["Record Error Log"]
    F["Operational Recovery or Review"]

    A --> B
    B -->|Yes| C
    B -->|No| D
    D --> E
    E --> F
```

### Reliability Objectives

- Identify unexpected execution behavior.
- Record relevant error information.
- Support troubleshooting.
- Improve operational traceability.
- Support controlled execution recovery.
- Facilitate maintenance of the automation.

The diagram illustrates the conceptual error handling workflow rather than the exact internal recovery implementation.

---

## Logging & Operational Traceability

The automation uses Loguru to support structured application logging.

Logging provides visibility into execution events and assists with maintenance and troubleshooting.

### Logging Objectives

- Record automation execution events.
- Identify processing failures.
- Support operational troubleshooting.
- Assist in identifying ERP interaction issues.
- Maintain execution traceability.
- Support ongoing production maintenance.

Confidential financial information and internal log contents are not publicly disclosed.

---

## Technical Challenges

### Legacy Application Integration

The financial workflow operates within an existing enterprise desktop application.

Automating this environment requires reliable interaction with application screens, Windows controls and graphical interface elements.

### Bank-Specific File Processing

Bradesco and Santander provide financial information through bank-specific file structures.

The automation must interpret these structures and prepare information according to the requirements of the reconciliation workflow.

### Financial Data Accuracy

Financial processes require careful validation of transaction information.

The solution incorporates data processing and validation before executing financial operations within the ERP.

### Desktop Automation Reliability

Graphical application automation may be affected by application response times, unexpected windows and interface behavior.

The implementation uses desktop automation libraries, logging and exception handling to support reliable execution.

### Production Maintenance

The automation is used in daily financial operations.

Maintaining the solution requires monitoring execution behavior, troubleshooting errors and adapting to operational requirements.

---

## Technology Stack

| Category | Technologies |
| :--- | :--- |
| Programming Language | Python |
| Automation | Robotic Process Automation (RPA) |
| Desktop Automation | PyAutoGUI, pywinauto |
| Keyboard Interaction | keyboard |
| Image Processing | Pillow |
| Windows Integration | pywin32 |
| Logging | Loguru |
| Data Processing | TXT, CSV |
| Operating System | Windows |
| Enterprise System | Consinco ERP |
| Business Domain | Financial Operations |

---

## Results & Business Value

The automation significantly reduced the execution time of the documented bank reconciliation workflow.

### Execution Time Comparison

| Process | Execution Time |
| :--- | :--- |
| Manual process | More than 120 minutes |
| Automated process | Approximately 30 minutes |
| Estimated time saved | At least 90 minutes |
| Estimated time reduction | At least 75% |

### Business Benefits

- Reduced manual execution time.
- Automation of repetitive financial activities.
- Standardized transaction processing workflows.
- Reduced manual interaction with the ERP.
- Improved execution traceability.
- Support for daily financial operations.
- Increased availability of staff time for other activities.

### Documented Deliverables

| Deliverable | Status |
| :--- | :--- |
| Python automation development | Completed |
| Bradesco file processing | Implemented |
| Santander file processing | Implemented |
| ERP desktop automation | Implemented |
| Financial transaction registration | Implemented |
| Logging and error handling | Implemented |
| Production deployment | Completed |
| Daily operational execution | In use |

The execution time reduction is based on the documented comparison between the previous manual workflow and the automated process.

---

## Engineering Skills Demonstrated

- Python Development
- Robotic Process Automation
- Business Process Automation
- Financial Data Processing
- Enterprise System Integration
- Desktop Application Automation
- Error Handling
- Application Logging
- Production Maintenance
- Business Rule Implementation
- Operational Process Optimization

---

## Related Projects

This automation is part of my professional experience developing enterprise solutions and improving operational processes.

- [Portal AMEV](../portal-amev/README.md)
- [Corporate Data Integration](../corporate-data-integration/README.md)
- [Repor Track](../repor-track/README.md)
- Logistics Analytics

---

## Confidentiality

Bank Reconciliation Automation is a proprietary corporate solution developed at AMEV - Repor Atacadista.

This case study documents my individual technical contributions, automation experience, conceptual architecture and documented operational results.

Internal source code, banking files, account information, financial transaction records, ERP credentials and proprietary business procedures are not publicly available.

The diagrams presented here are simplified representations intended for professional documentation.

---

## Author

**Diego Damasceno**

Backend Developer | Data Engineering | Process Automation

[LinkedIn](https://www.linkedin.com/in/diego-damascenos/) |
[GitHub](https://github.com/diegodamascenos)

[Return to Professional Portfolio](../../README.md)
