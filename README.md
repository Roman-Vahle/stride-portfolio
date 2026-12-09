
# Stride — Project Management Application

Stride is a full-stack, web-based project management application developed collaboratively for SWE 4663 at Kennesaw State University. The application provides a centralized workspace for managing projects, requirements, team effort, risks, and project reporting.

**[Explore the Live Application](https://strideteam.app/)**

| Project Information | Details |
| --- | --- |
| Project Type | Academic Team Project |
| Development Period | September – December 2026 |
| Role | Full-Stack Software Developer |
| Individual Contributions | Effort Tracking and Requirements Management |

## Application Overview

Stride provides five core project management modules:

- Project Information Management
- Requirements Management
- Effort Tracking
- Risk Management
- Dashboard and Reporting

![Stride Dashboard](docs/screenshots/dashboard.png)

## My Contributions

I contributed to the full-stack implementation of the Effort Tracking and Requirements Management modules, working across database modeling, backend business logic, REST APIs, frontend development, automated testing, and application integration.

### Effort Tracking

Developed the Effort Tracking module to help teams record, manage, and analyze time spent on project activities.

**Backend Contributions**

- Developed REST API endpoints for managing effort records.
- Implemented relational database entities and repositories using Spring Data JPA.
- Developed service-layer business logic and input validation.
- Implemented project-level effort calculations using BigDecimal.
- Created request, response, and summary DTOs.
- Developed and expanded automated service tests.

**Frontend Contributions**

- Implemented the Effort Tracking and Log Hours interfaces using React and CSS.
- Integrated frontend components with backend REST APIs.
- Developed effort summary metrics and activity breakdowns.
- Implemented team member and activity visualizations using Recharts.
- Developed search and filtering functionality.
- Implemented form validation and dynamic entry previews.
- Implemented loading, empty, and error states.

#### Effort Tracking Overview

![Effort Tracking](docs/screenshots/effort-tracking.png)

#### Log Hours

![Log Hours Form](docs/screenshots/log-hours.png)

### Requirements Management

Developed the frontend and extended and refactored the existing backend implementation to support end-to-end management of functional and nonfunctional project requirements.

**Backend Contributions**

- Extended the Requirement entity and its associated data model.
- Refactored controllers, repositories, services, and DTOs to support frontend integration.
- Implemented additional requirements management business logic.
- Updated interactions between requirements, effort tracking, and team management.
- Expanded automated service test coverage.

**Frontend Contributions**

- Developed the Requirements Management interface.
- Implemented requirement summary cards and status indicators.
- Developed searchable and filterable requirements tables.
- Implemented filtering by requirement type, status, and priority.
- Developed pagination for requirements records.
- Implemented structured requirement forms with project details, assignments, and acceptance criteria.
- Developed dynamic requirement previews.
- Integrated frontend components with backend REST APIs.

#### Requirements Management Overview

![Requirements Management](docs/screenshots/requirements-management.png)

#### Add Requirement

![Add Requirement Form](docs/screenshots/screenshots/requirement-form.png)

## Technology Stack

| Category | Technologies |
| --- | --- |
| Frontend | React, JavaScript, Vite, CSS |
| Backend | Java 21, Spring Boot |
| Database | PostgreSQL 16 |
| Data Persistence | Spring Data JPA, Hibernate |
| Data Visualization | Recharts |
| Testing | JUnit, Mockito |
| Infrastructure | Docker, Docker Compose |
| Build Tools | Maven, npm |
| Version Control | Git, GitHub |
| UI Design | Figma |

## System Architecture

Stride follows a layered full-stack architecture that separates presentation, request handling, business logic, and data persistence.

```mermaid
flowchart TD
    A[React Frontend] <-->|HTTP / JSON| B[Spring Boot REST Controllers]
    B <--> C[Service Layer]
    C <--> D[Spring Data JPA Repositories]
    D <--> E[(PostgreSQL)]
```

My contributions involved implementing and integrating components across each of these layers.

## Testing and Quality Assurance

My testing contributions included creating and expanding automated backend service tests and updating related tests to maintain compatibility between application modules.

Contributed test classes include:

- EffortServiceTest
- RequirementServiceTest
- TeamMemberServiceTest
- DashboardServiceTest

Testing and validation were incorporated throughout development to support reliable business logic and application integration.

## Team Collaboration

Stride was developed collaboratively using a structured GitHub development workflow.

- GitHub Issues for task assignment and tracking.
- Feature branches for individual development.
- Pull requests for integrating completed features.
- Shared development branch for application integration.
- Incremental implementation and testing.
- Coordination across interconnected application modules.

## Additional Documentation

- [Technical Contributions](docs/technical-contributions.md)
- [System Architecture](docs/architecture.md)

## Repository Purpose

This repository serves as a public portfolio case study documenting my individual software engineering contributions to Stride.

The original application source code is maintained in a private team repository. This portfolio does not redistribute the team's private source code.

Screenshots display the application's demonstration environment.

## Author

**Roman Vahle**

Software Engineering Student  
Kennesaw State University  
Expected Graduation: Spring 2027

[GitHub Profile](https://github.com/Roman-Vahle)

[Live Stride Application](https://strideteam.app/)
