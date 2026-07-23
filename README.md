# MZ Prestige Immobilier

MZ Prestige Immobilier is a full-stack property search and business management
platform designed for a real estate service based in Geneva, Switzerland.

The application will provide a public website for prospective clients and a
private workspace for managing rental searches, property listings, client
files, applications, follow-ups and business operations.

> The project is currently in its initial development phase. The environment
> and repository foundations are being prepared before the first application
> modules are implemented.

## Project goals

The platform is intended to centralise the complete rental search workflow:

- qualify prospects and convert them into clients
- manage rental search mandates
- store structured housing criteria
- aggregate property listings from authorised sources
- match listings with active client searches
- track rental applications and agency responses
- schedule visits, reminders and follow-ups
- manage confidential client documents securely
- provide clients with a dedicated private area
- support invoicing and business monitoring

## Planned architecture

The application will use a modular monolith architecture.

```text
Public website
        │
        ▼
Angular frontend
        │
        ▼
Spring Boot REST API
        │
        ├── PostgreSQL
        ├── Keycloak
        ├── MinIO
        └── Mailpit
```

The backend will be organised by business domain rather than by technical
layer alone.

Planned modules include:

```text
Identity
Prospects
Clients
Mandates
Property listings
Matching
Rental applications
Agencies
Documents
Tasks and reminders
Notifications
Billing
Audit
```

## Technology stack

### Backend

| Technology | Purpose |
| --- | --- |
| Java 25 LTS | Backend language and runtime |
| Spring Boot 4 | Application framework |
| Spring Modulith | Modular monolith boundaries |
| Maven | Dependency management and build lifecycle |
| Spring Security | Authentication and authorisation integration |
| Spring Data JPA | Persistence abstraction |
| Hibernate | Object-relational mapping |
| Flyway | Database migrations |
| PostgreSQL | Relational database |

### Frontend

| Technology | Purpose |
| --- | --- |
| Angular 22 | Public website and business application |
| TypeScript | Statically typed frontend language |
| RxJS | Reactive and asynchronous flows |
| Angular Signals | Local reactive state |
| SCSS | Application styles |
| Playwright | End-to-end testing |

### Infrastructure

| Technology | Purpose |
| --- | --- |
| Docker Compose | Local service orchestration |
| Keycloak | Identity and access management |
| MinIO | Private object storage |
| Mailpit | Local email testing |
| GitHub Actions | Continuous integration and delivery |

## Repository structure

The repository will progressively adopt the following structure:

```text
mz-prestige-immobilier/
├── backend/
├── frontend/
├── infrastructure/
├── docs/
├── .vscode/
├── .gitignore
└── README.md
```

The directories `backend`, `frontend` and `infrastructure` will be created when
their first real components are introduced.

Empty placeholder directories are not committed solely to simulate a finished
architecture.

## Documentation

Detailed technical documentation is currently written in French.

- [Development environment](docs/environnement/README.md)
- [Documentation index](docs/README.md)

The general project documentation is stored in Markdown files.

PDF files are reserved for exported design diagrams. Editable diagram sources
will remain versioned in the repository whenever possible.

## Development environment

The reference environment uses:

```text
Windows 11
WSL2
Ubuntu 24.04 LTS
Visual Studio Code connected to WSL
Docker Desktop with WSL integration
```

The validated toolchain currently includes:

| Tool | Reference version |
| --- | --- |
| Java | Eclipse Temurin 25.0.3 LTS |
| Maven | 3.9.16 |
| Node.js | 24.18.0 |
| npm | 11.16.0 |
| Angular CLI | 22.0.7 |
| Docker Engine | 29.5.3 |
| Docker Compose | 5.1.4 |

Full installation and verification instructions are available in the
[development environment documentation](docs/environnement/README.md).

## Current status

Completed foundations:

- WSL2 and Ubuntu development environment
- Java and Maven toolchain
- Node.js and Angular CLI toolchain
- Docker Desktop integration
- Visual Studio Code WSL configuration
- recommended editor extensions
- initial public technical documentation
- Git repository initialisation

Next planned milestone:

```text
Create the Spring Boot backend foundation and verify the first automated test.
```

## Language conventions

The project follows these conventions:

```text
Source code               English
Class and variable names  English
Git branches              English
Commit messages           English
Public repository README  English
Detailed learning docs    French
User-facing application   French
```

## Security

The application will handle confidential rental application documents and
personal information.

Security requirements will include:

- role-based access control
- multifactor authentication for professional accounts
- private object storage
- temporary signed download links
- audit logs
- strict document access rules
- encrypted communications
- controlled data retention
- secret management outside the Git repository

No real credential, API key, password or client document may be committed to
this repository.

## License

No open-source licence has been selected yet.

Until a licence is explicitly added, the source code remains protected by
default copyright rules and may not be reused without permission.
