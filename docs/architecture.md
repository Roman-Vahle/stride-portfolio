
# System Architecture

Stride is a full-stack project management application built using React, Spring Boot, and PostgreSQL.

This document describes the application's high-level architecture and the structure of the Effort Tracking and Requirements Management modules.

## 1. High-Level Architecture

```mermaid
flowchart TD
    A[User]
    B[React Frontend]
    C[Spring Boot REST API]
    D[Service Layer]
    E[Spring Data JPA]
    F[(PostgreSQL)]

    A <--> B
    B <-->|HTTP / JSON| C
    C <--> D
    D <--> E
    E <--> F
```

### Architecture Responsibilities

| Layer | Responsibility |
| --- | --- |
| Frontend | User interfaces, forms, filtering, visualization, and user interaction |
| Controllers | HTTP request handling and API responses |
| Services | Business logic, validation, and application integration |
| Repositories | Database queries and persistence operations |
| Entities | Relational data representation |
| DTOs | Structured data exchange |
| Database | Persistent application storage |

---

## 2. Application Modules

```mermaid
flowchart TD
    A[Stride]
    A --> B[Project Management]
    A --> C[Requirements Management]
    A --> D[Effort Tracking]
    A --> E[Risk Management]
    A --> F[Dashboard and Reporting]

    classDef contribution fill:#174f36,stroke:#38a169,color:#fff
    class C,D contribution
```

The highlighted modules represent my individual areas of full-stack contribution within the larger team application.

---

## 3. Effort Tracking Architecture

### Backend Structure

```mermaid
flowchart TD
    A[EffortController]
    B[ProjectEffortController]
    C[EffortService]
    D[EffortRepository]
    E[EffortEntry]
    F[(PostgreSQL)]

    A --> C
    B --> C
    C --> D
    D --> E
    E --> F
```

### Backend Components

| Component | Responsibility |
| --- | --- |
| EffortController | Effort management REST endpoints |
| ProjectEffortController | Project-level effort endpoints |
| EffortService | Effort management and calculation logic |
| EffortRepository | Effort record persistence and retrieval |
| EffortEntry | Effort data model |
| EffortPhase | Representation of effort phases |
| EffortRequest | Incoming effort data |
| EffortResponse | Effort record response |
| EffortSummaryResponse | Aggregated effort response |
| EffortServiceTest | Automated service testing |

### Frontend Structure

```mermaid
flowchart TD
    A[Effort Tracking Interface]
    A --> B[Effort Summary]
    A --> C[EffortCharts]
    A --> D[Effort Records]
    A --> E[Search and Filters]
    A --> F[LogHoursForm]
    A <-->|REST API| G[Effort Backend]
```

---

## 4. Requirements Management Architecture

### Backend Structure

```mermaid
flowchart TD
    A[RequirementController]
    B[RequirementService]
    C[RequirementRepository]
    D[Requirement]
    E[(PostgreSQL)]

    A --> B
    B --> C
    C --> D
    D --> E
```

### Backend Components

| Component | Responsibility |
| --- | --- |
| RequirementController | Requirements REST endpoints |
| RequirementService | Requirements management business logic |
| RequirementRepository | Requirements persistence and retrieval |
| Requirement | Requirements data model |
| RequirementRequest | Incoming requirement data |
| RequirementResponse | Requirement response data |
| RequirementServiceTest | Automated service testing |

### Frontend Structure

```mermaid
flowchart TD
    A[Requirements]
    A --> B[RequirementSummary]
    A --> C[RequirementFilters]
    A --> D[RequirementTable]
    A --> E[RequirementPagination]
    A --> F[RequirementForm]
    A <-->|REST API| G[Requirements Backend]
```

The component structure separates responsibilities to support maintainability and organization.

---

## 5. Conceptual Data Relationships

The project entity provides a central point of association for the application's project management functionality.

```mermaid
erDiagram
    PROJECT ||--o{ EFFORT_ENTRY : tracks
    PROJECT ||--o{ REQUIREMENT : contains
    PROJECT ||--o{ RISK : contains
```

This is a simplified conceptual diagram, not a complete database schema.

Additional application functionality supports team management, requirement assignments, effort-related associations, and reporting.

---

## 6. Development Environment

Stride uses the following development environment:

| Service | Technology | Local Port |
| --- | --- | --- |
| Frontend | React and Vite | 5173 |
| Backend | Spring Boot | 8080 |
| Database | PostgreSQL 16 | 5434 |

Docker Compose provides a containerized PostgreSQL database with persistent storage.

The application also includes separate configuration profiles for demonstration and production environments.

---

## 7. Architectural Principles

The implementation applies several software engineering principles:

- Separation of concerns.
- Layered application architecture.
- Component-based frontend development.
- Structured API contracts.
- Relational data modeling.
- Input validation.
- Automated testing.
- Maintainability through modular organization.

---

[Return to Project Overview](../README.md)
