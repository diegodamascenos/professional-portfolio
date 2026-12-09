
<h1 align="center">DevOps & CI/CD</h1>

<h3 align="center">
  Enterprise Software Delivery & Deployment Automation
</h3>

<p align="center">
  Continuous Integration • Continuous Delivery • Containerization • Deployment Automation
</p>

<p align="center">
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white"/>
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black"/>
  <img src="https://img.shields.io/badge/YAML-CB171E?style=flat-square&logo=yaml&logoColor=white"/>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/CI%2FCD-15803D?style=flat-square"/>
  <img src="https://img.shields.io/badge/Self--Hosted_Runners-475569?style=flat-square"/>
</p>

---

## Project Information

| Information | Details |
| :--- | :--- |
| Company | AMEV - Repor Atacadista |
| Industry | Wholesale and Distribution |
| Project | DevOps & CI/CD |
| Category | Software Delivery Automation |
| Development | Collaborative corporate environment |
| My Role | Backend Developer with CI/CD Responsibilities |
| Automation Platform | GitHub Actions |
| Containerization | Docker |
| Execution Environment | GitHub-hosted and self-hosted runners |
| Deployment Environments | Staging and Production |
| Operating System | Linux |
| Repository | Proprietary source code and workflows |

## Project Overview

This case study documents my professional experience developing and maintaining automated software delivery workflows within a corporate software development environment.

The CI/CD processes support enterprise applications composed of backend services, web interfaces, mobile applications and database components.

My responsibilities include developing and maintaining GitHub Actions workflows, supporting automated application builds, maintaining Docker images and containers, and participating in database migration, backup and deployment processes.

These workflows support controlled software delivery across staging and production environments.

---

## Business Context

Enterprise software development requires coordinated processes for integrating code changes, building applications and deploying updated versions.

Manual deployment procedures can introduce operational inconsistencies, increase maintenance requirements and make software releases more difficult to reproduce.

Automated software delivery workflows were implemented to support a more structured and repeatable release process.

### Project Objectives

- Automate application build processes.
- Standardize software delivery workflows.
- Support staging and production deployments.
- Reduce repetitive manual deployment activities.
- Support database migration and backup processes.
- Maintain consistent application environments.
- Improve visibility into pipeline execution.
- Support controlled production releases.

---

## Software Delivery Architecture

The following diagram presents a conceptual view of the software delivery process.

```mermaid
flowchart TD
    DEV["Software Development"]
    GIT["Git Repository"]
    PR["Pull Request and Code Integration"]
    CI["GitHub Actions Workflows"]

    RUNNER["Pipeline Execution Environment"]
    BUILD["Application Build"]
    PACKAGE["Application Packaging"]

    STAGING["Staging Environment"]
    APPROVAL{"Internal Validation and Approval"}
    PROD["Production Environment"]

    DEV --> GIT
    GIT --> PR
    PR --> CI
    CI --> RUNNER
    RUNNER --> BUILD
    BUILD --> PACKAGE
    PACKAGE --> STAGING
    STAGING --> APPROVAL
    APPROVAL -->|Approved| PROD
    APPROVAL -->|Changes Required| DEV
```

### Architecture Components

| Component | Responsibility |
| :--- | :--- |
| Git | Source code version control |
| GitHub | Repository management and collaborative development |
| Pull Requests | Code integration and review workflows |
| GitHub Actions | Software delivery automation |
| Runners | Workflow execution |
| Build Workflows | Application compilation and packaging |
| Docker | Application containerization |
| Staging | Application validation before production |
| Production | Operational application environment |
| Approval Process | Controlled production release |

The architecture is intentionally simplified and does not disclose proprietary infrastructure or deployment configurations.

---

## My Contributions

### Continuous Integration

- Development and maintenance of GitHub Actions workflows.
- Configuration of application build steps.
- Maintenance of automated compilation processes.
- Support for application packaging workflows.
- Troubleshooting of pipeline execution failures.
- Adaptation of workflows to application requirements.

### Continuous Delivery

- Development and maintenance of deployment workflows.
- Support for automated staging deployments.
- Support for production deployment processes.
- Participation in controlled release workflows.
- Maintenance of environment-specific deployment steps.
- Support for application updates.

### Containerization

- Development and maintenance of Docker-related application configurations.
- Building and maintaining Docker images.
- Maintenance of application containers.
- Support for containerized application deployment.
- Troubleshooting of container-related application issues.

### Database Operations

- Integration of database migration steps into software delivery workflows.
- Support for PostgreSQL schema updates.
- Maintenance of database backup workflows.
- Coordination of database changes with application releases.

### Application Operations

- Monitoring of workflow execution results.
- Troubleshooting of build and deployment failures.
- Support for Linux-hosted applications.
- Application maintenance using remote access tools.
- Participation in staging and production release activities.

---

## Continuous Integration Workflows

GitHub Actions workflows support automated application build and packaging processes.

The corporate software ecosystem includes applications developed using different programming languages and frameworks.

### Supported Application Components

| Component | Technology |
| :--- | :--- |
| Backend Services | Node.js, TypeScript |
| Integration Services | C# .NET |
| Web Applications | React, Angular |
| Mobile Applications | Flutter, Dart |
| Database Components | PostgreSQL |
| Containerized Applications | Docker |

### Conceptual Build Workflow

```mermaid
flowchart TD
    A["Code Changes"]
    B["GitHub Actions Workflow"]
    C["Prepare Execution Environment"]
    D["Install Dependencies"]
    E["Build Application"]
    F{"Build Successful?"}
    G["Package Application"]
    H["Review Execution Logs"]
    I["Deployment Workflow"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F -->|Yes| G
    F -->|No| H
    G --> I
    H --> A
```

The specific build steps vary according to the application and its technology stack.

---

## Continuous Delivery & Deployment

The software delivery process supports staging and production environments.

Staging environments allow application changes to be evaluated before being released to operational users.

Production deployments follow internal validation and approval processes.

```mermaid
flowchart TD
    A["Application Build"]
    B["Deploy to Staging"]
    C["Application Validation"]
    D{"Release Approved?"}
    E["Production Deployment"]
    F["Operational Application"]
    G["Development Adjustments"]

    A --> B
    B --> C
    C --> D
    D -->|Yes| E
    D -->|No| G
    E --> F
    G --> A
```

### Deployment Objectives

- Maintain separation between staging and production.
- Support application validation before release.
- Reduce repetitive manual deployment activities.
- Improve deployment consistency.
- Support controlled production updates.
- Maintain alignment between application and database versions.

The production release process includes human approval and is not an unrestricted automatic deployment of every code change.

---

## Docker & Containerization

Docker is used within the corporate application ecosystem to support application packaging and deployment.

My responsibilities include maintaining Docker images, application containers and related deployment configurations.

### Containerization Workflow

```mermaid
flowchart LR
    A["Application Source Code"]
    B["Docker Configuration"]
    C["Docker Image Build"]
    D["Application Image"]
    E["Container Deployment"]
    F["Application Execution"]

    A --> C
    B --> C
    C --> D
    D --> E
    E --> F
```

### Containerization Objectives

- Package applications and their dependencies.
- Support consistent execution environments.
- Simplify application deployment.
- Maintain application environment configurations.
- Support repeatable software delivery.
- Facilitate application maintenance.

Internal Docker configurations, image locations and infrastructure details are intentionally omitted.

---

## GitHub Actions Runners

The corporate software delivery environment uses both GitHub-hosted and self-hosted runners.

These execution environments support different workflow requirements and application build processes.

```mermaid
flowchart TD
    A["GitHub Actions Workflows"]
    B["GitHub-Hosted Runners"]
    C["Self-Hosted Runners"]
    D["Build and Packaging Tasks"]
    E["Internal Deployment Tasks"]

    A --> B
    A --> C
    B --> D
    C --> D
    C --> E
```

### Execution Environment

| Runner Type | General Purpose |
| :--- | :--- |
| GitHub-hosted runners | Managed workflow execution |
| Self-hosted runners | Workflow execution within the corporate environment |

My responsibilities focus on developing and maintaining workflows that use the available runner infrastructure.

The installation, initial configuration and administration of the self-hosted runner infrastructure were not part of my individual responsibilities.

---

## Database Migrations & Backups

Enterprise application releases may require coordinated changes to application code and database structures.

The software delivery workflows include database migration and backup-related operations.

### Database Delivery Objectives

- Support controlled database schema updates.
- Maintain compatibility between application and database versions.
- Support database backup processes.
- Reduce manual database deployment activities.
- Coordinate database changes with application releases.

### Conceptual Database Release Workflow

```mermaid
flowchart TD
    A["Application Release"]
    B["Database Change Requirements"]
    C["Backup Preparation"]
    D["Database Migration"]
    E["Application Deployment"]
    F["Release Validation"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
```

This diagram illustrates a conceptual release sequence. The exact execution order and database procedures depend on the application and deployment requirements.

---

## Linux Application Operations

Corporate applications are hosted within Linux-based environments.

My operational responsibilities include supporting application deployments, monitoring execution behavior and troubleshooting application-related issues.

### Operational Activities

- Remote access to Linux application environments.
- Application file management.
- Application deployment support.
- Container maintenance.
- Application log analysis.
- Troubleshooting of application execution.
- Support for software updates.

### Supporting Tools

| Tool | Purpose |
| :--- | :--- |
| Linux | Application execution environment |
| PuTTY | Remote terminal access |
| WinSCP | Remote file management |
| Docker | Containerized application execution |
| GitHub Actions | Automated software delivery |

My Linux experience is focused on application operations and software delivery rather than advanced system administration.

---

## Collaborative Development

The software delivery workflows support collaborative enterprise application development.

Development activities are coordinated through version control, pull requests and automated workflows.

### Development Practices

- Git-based version control.
- Branch-based development.
- Pull request workflows.
- Collaborative code integration.
- Automated build processes.
- Staging environment validation.
- Controlled production releases.
- Application version management.

My contributions focus on application development and the software delivery workflows required to maintain and release enterprise applications.

---

## Technical Challenges

### Multi-Technology Software Delivery

The corporate software ecosystem includes applications developed using different programming languages and frameworks.

Build and deployment workflows must account for the requirements of each application component.

### Environment Consistency

Applications must operate consistently across development, staging and production environments.

Containerization and automated delivery workflows support this objective.

### Database and Application Compatibility

Application updates may require corresponding database changes.

Migration and backup workflows support coordinated software releases.

### Pipeline Reliability

Automated workflows may encounter dependency, compilation, packaging or deployment failures.

Maintaining CI/CD workflows requires execution monitoring, troubleshooting and continuous adjustments.

### Controlled Production Releases

Production applications support corporate operational processes.

The release process incorporates staging validation and internal approval before production deployment.

### Workflow Execution Environments

Different workflows may require different execution environments.

GitHub-hosted and self-hosted runners provide execution options according to corporate application requirements.

---

## Technology Stack

| Category | Technologies |
| :--- | :--- |
| Version Control | Git |
| Repository Management | GitHub |
| CI/CD Platform | GitHub Actions |
| Workflow Configuration | YAML |
| Containerization | Docker |
| Execution Environments | GitHub-hosted and self-hosted runners |
| Backend Applications | Node.js, TypeScript, C# .NET |
| Web Applications | React, Angular |
| Mobile Applications | Flutter, Dart |
| Database | PostgreSQL |
| Operating System | Linux |
| Remote Access | PuTTY, WinSCP |
| Deployment Environments | Staging and Production |

---

## Results & Business Value

The software delivery workflows support:

- Automated application compilation.
- Repeatable application packaging.
- Automated staging deployment.
- Controlled production deployment.
- Containerized application execution.
- Coordinated database migration workflows.
- Database backup processes.
- Improved visibility into build and deployment execution.
- Reduced dependency on repetitive manual release activities.

### Documented Capabilities

| Capability | Status |
| :--- | :--- |
| GitHub Actions workflows | Implemented and maintained |
| Automated application builds | Implemented |
| Application packaging | Implemented |
| Docker image maintenance | In use |
| Containerized applications | In use |
| Staging deployment workflows | Implemented |
| Production deployment workflows | Implemented |
| Internal release approval | In use |
| Database migration workflows | Implemented |
| Database backup workflows | Implemented |
| GitHub-hosted runner usage | In use |
| Self-hosted runner usage | In use |

No quantitative deployment frequency, infrastructure availability or cost reduction metrics are claimed.

---

## Engineering Skills Demonstrated

- Continuous Integration
- Continuous Delivery
- GitHub Actions
- Workflow Automation
- Docker Containerization
- Application Build Automation
- Deployment Automation
- Database Migration Workflows
- Database Backup Workflows
- Git Version Control
- Collaborative Software Development
- Linux Application Operations
- Production Application Maintenance
- Pipeline Troubleshooting
- Software Release Management

---

## Related Projects

The software delivery workflows support a broader enterprise application ecosystem.

- [Repor Track](../repor-track/README.md)
- [Repor Track Mobile](../repor-track-mobile/README.md)
- [Corporate Data Integration](../corporate-data-integration/README.md)
- [Supplier Portal](../supplier-portal/README.md)

---

## Confidentiality

The software delivery workflows documented in this case study are part of the proprietary corporate development environment at AMEV - Repor Atacadista.

This case study describes my professional contributions to CI/CD workflow development, application containerization and software delivery processes.

Internal workflow definitions, repository configurations, runner configurations, infrastructure addresses, credentials, secrets, deployment scripts and proprietary source code are not publicly available.

The diagrams presented here are simplified representations intended for professional documentation.

---

## Author

**Diego Damasceno**

Backend Developer | Data Engineering | Software Delivery Automation

[LinkedIn](https://www.linkedin.com/in/diego-damascenos/) |
[GitHub](https://github.com/diegodamascenos)

[Return to Professional Portfolio](../../README.md)
