# CLAUDE.md

## Overview

REST API for managing football players built with Java and Spring Boot. Implements CRUD operations with a layered architecture, Spring Data JPA + SQLite, Bean Validation, Spring Cache, and Swagger documentation.

## Tech Stack

| Category | Technology |
| -------- | ---------- |
| Runtime / framework | Java 25 (LTS), Spring Boot 4 (Spring MVC) |
| Build | Maven, always through the `./mvnw` wrapper |
| Persistence | Spring Data JPA + Hibernate, SQLite (file at runtime, in-memory for tests) |
| Migrations | Flyway (`db/migration/`; disabled in tests, which use Spring SQL init) |
| Validation / mapping | Jakarta Validation (`jakarta.validation`), ModelMapper |
| Caching | Spring Cache (`@Cacheable`, in-memory, no expiry) |
| API docs | SpringDoc OpenAPI 3 (Swagger UI) |
| Logging / boilerplate | SLF4J, Lombok |
| Testing | JUnit 5, AssertJ, MockMvc, Mockito, JaCoCo |
| Containers | Docker, Docker Compose |

## Structure

```text
src/main/java/
├── controllers/        — HTTP handlers; delegate to services, no business logic        [HTTP layer]
├── services/           — Business logic + @Cacheable caching                           [business layer]
├── repositories/       — Spring Data JPA with derived queries                          [data layer]
├── models/             — Player entity + DTOs
└── converters/         — JPA AttributeConverter for ISO-8601 date handling
src/main/resources/     — application.properties, Logback config
src/main/resources/db/migration/ — Flyway versioned SQL (V1 schema, V2+V3 seed data; add V{N}__ here to change schema)
src/test/java/          — test classes mirroring main structure
src/test/resources/     — test config, schema (ddl.sql), seed data (dml.sql); Flyway disabled in tests
storage/                — SQLite database file (runtime, created and populated by Flyway on first start)
```

**Layer rule**: `Controller → Service → Repository → JPA`. Controllers must not access repositories directly. Business logic must not live in controllers.

## Coding Guidelines

- **Naming**: camelCase (methods/variables), PascalCase (classes), UPPER_SNAKE_CASE (constants)
- **Files**: class name matches file name
- **DI**: Constructor injection via Lombok `@RequiredArgsConstructor`; never field injection
- **Annotations**: `@RestController`, `@Service`, `@Repository`, `@Entity`, `@Data`/`@Builder`/`@AllArgsConstructor` (Lombok)
- **Transactions**: `@Transactional(readOnly = true)` on read service methods; `@Transactional` on writes
- **Errors**: `@ControllerAdvice` for global exception handling
- **Logging**: SLF4J only; never `System.out.println`
- **DTOs**: Never expose entities directly in controllers — always use DTOs
- **Tests**: BDD Given-When-Then naming (`givenX_whenY_thenZ`); AssertJ BDD style (`then(result).isNotNull()`); in-memory SQLite auto-clears after each test
- **Avoid**: field injection, `new` for Spring beans, missing `@Transactional`, exposing entities in controllers, hardcoded configuration

## Commands

### Quick Start

```bash
./mvnw spring-boot:run                  # port 9000
./mvnw clean test                       # run tests
./mvnw clean test jacoco:report         # tests + coverage
open target/site/jacoco/index.html      # view coverage report
docker compose up
docker compose down -v
```

### Pre-commit Checks

Run `/pre-commit` to execute the full pre-commit checklist for this project before proposing a commit.

### Commits

Format: `type(scope): description (#issue)` — max 80 chars
Types: `feat` `fix` `chore` `docs` `test` `refactor` `ci` `perf`
Example: `feat(api): add player stats endpoint (#42)`

## Agent Mode

### Proceed freely

- Route handlers and controller endpoints
- Service layer business logic
- Repository custom queries
- Unit and integration tests
- Exception handling in `@ControllerAdvice`
- Documentation updates, bug fixes, and refactoring
- Utility classes and helpers

### Ask before changing

- Database schema (entity fields, relationships)
- Dependencies (`pom.xml`)
- CI/CD configuration (`.github/workflows/`)
- Docker setup
- Application properties
- API contracts (breaking DTO changes)
- Caching strategy or TTL values
- Package structure

### Never modify

- `.java-version` (JDK 25 required), except as part of an approved LTS upgrade (`upgrade-runtime` skill)
- Maven wrapper scripts (`mvnw`, `mvnw.cmd`)
- Port configuration (9000/9001)
- Test database configuration (in-memory SQLite)
- Production configurations or deployment secrets

### Creating Issues

This project uses Spec-Driven Development (SDD): discuss in Plan mode first, create a GitHub Issue as the spec artifact, then implement. Always offer to draft an issue before writing code. See the `create-issue` skill.

### Key workflows

- **Add or change an endpoint**: `change-endpoint` skill
- **Change the schema or seed data**: `change-data` skill
- **Upgrade the JDK, Spring Boot, or a major dependency**: `upgrade-runtime` skill
- **Record an architectural decision**: `create-adr` skill

**After completing work**: Propose a branch name (e.g. `feat/123-add-player-search`) and a commit message following Conventional Commits, ending with the `Co-Authored-By` line for the model in use. Do not create a branch, commit, or push until the user explicitly approves.

## Invariants (never change without explicit discussion)

- Port: 9000
- API contract: endpoints, HTTP status codes, and response shapes are fixed; do not change them without explicit discussion
- Commit format: `type(scope): description (#issue)` — max 80 chars
- Conventional Commits types: `feat` `fix` `chore` `docs` `test` `refactor` `ci` `perf`
- `CHANGELOG.md` `[Unreleased]` section must be updated before every commit

## Architecture Decision Records

Significant architectural decisions are documented in [`docs/adr/`](docs/adr/README.md) (ADR-0001–0014).
When proposing structural changes, check both this file and the relevant ADR.

Each ADR is self-contained. When a proposal would change an accepted decision, create a new ADR rather than editing the existing one (see the `create-adr` skill), and update this file if it is affected.

## Claude Code

- Run `/pre-commit` to execute the full pre-commit checklist for this project.
