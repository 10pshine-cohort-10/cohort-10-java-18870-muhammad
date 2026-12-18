# cohort-10-java-18870-muhammad
Cohort 10 — JAVA Fullstack (JAVA+ReactJS) assignment for Muhammad Reza

## Project: Contact Management System

A web-based contact management system built during the 10Pearls Shine Internship Program (Cohort 10). Users will be able to register, log in, and manage their personal contacts (create, view, update, delete, search, and paginate).

**Current status:** Project initialization. The backend and frontend skeletons are in place, and features are being added module by module through feature branches and pull requests.

## Technology Stack

| Layer | Technologies |
|---|---|
| Backend | Java 17, Spring Boot, Maven (Maven Wrapper) |
| Frontend | React.js, Vite, JavaScript, Oxlint |
| Database | Microsoft SQL Server (to be configured in a later module) |
| Testing | JUnit, Mockito (backend) |
| Code quality | CodeRabbit, SonarQube (to be configured in a later module) |

The exact Spring Boot version is defined in `backend/pom.xml`.

## Project Structure

```text
.
├── backend/    Spring Boot REST API (Maven project)
├── frontend/   React + Vite single-page application
├── .coderabbit.yaml
└── README.md
```

Additional folders (for example `database/` and `docs/`) will be added when they are needed.

## Prerequisites

- JDK 17
- Node.js 20.19+ or 22.12+, and npm
- Git

Maven does not need to be installed separately, because the backend includes the Maven Wrapper (`mvnw`).

## Running the Backend

```cmd
cd backend
.\mvnw.cmd spring-boot:run
```

On macOS or Linux, use `./mvnw spring-boot:run`.

The API starts on http://localhost:8080. To check that it is running, open http://localhost:8080/actuator/health. It should return `{"status":"UP"}`.

Run the backend tests:

```cmd
cd backend
.\mvnw.cmd clean test
```

## Running the Frontend

```cmd
cd frontend
npm install
npm run dev
```

The development server prints a local address, usually http://localhost:5173.

Other useful commands:

```cmd
npm run lint
npm run build
```

## Git Workflow

This project uses a fork-based feature branching workflow:

1. Create a `feature/<name>` branch from an up-to-date `main`.
2. Commit changes on the feature branch and push it to the personal fork.
3. Open a pull request into `main` of the company repository.
4. Address CodeRabbit and reviewer feedback on the same branch.
5. After the pull request is merged, synchronize `main` and start the next feature.

Development is never done directly on `main`.

## Security Note

Database credentials and other secrets are never committed to this repository. Local secrets are kept in untracked local configuration files or environment variables.