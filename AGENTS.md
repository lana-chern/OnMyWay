# Repository Guidelines

OnMyWay is a Java backend for discovering and managing places across cities. It exposes a REST API built with Spring Boot 4, Spring Data JPA, and PostgreSQL 17, with Flyway migrations and Docker Compose for local development.

## Project Structure & Module Organization

```
src/
  main/
    java/com/onmyway/   # Application source code
      api/              # REST controllers and DTOs
      auth/             # Authentication and JWT handling
      config/           # Spring configuration
      controllers/      # Additional web controllers
      data/             # JPA entities and repositories
    resources/
      db/migration/     # Flyway SQL migrations
  test/
    java/com/onmyway/   # Unit and integration tests
      migrations/       # Flyway migration tests
```

Source packages live under `src/main/java/com/onmyway/`. Tests mirror this structure under `src/test/java/com/onmyway/`. Database migrations are versioned SQL files in `src/main/resources/db/migration/`.

## Build, Test, and Development Commands

| Command | Description |
|---------|-------------|
| `./mvnw compile` | Compile the project |
| `./mvnw test` | Run unit tests |
| `./mvnw verify` | Build, run all tests, and verify Flyway migrations |
| `./mvnw spring-boot:run` | Run the application locally |
| `docker compose up -d` | Start PostgreSQL and the app via Docker Compose |

CI runs `./mvnw --batch-mode verify` on JDK 25 with a PostgreSQL 17 service container.

## Coding Style & Naming Conventions

- **Language:** Java 25
- **Indentation:** 4 spaces
- **Packages:** lowercase, `com.onmyway.<module>`
- **Classes:** `PascalCase` (e.g., `PlaceController`)
- **Methods/variables:** `camelCase` (e.g., `findPublishedPlaces`)
- **Constants:** `UPPER_SNAKE_CASE`
- **Migration files:** `V<VERSION>__<description>.sql` (e.g., `V1__init_schema.sql`)

No dedicated formatter or linter is configured; match the surrounding code style.

## Testing Guidelines

- **Framework:** JUnit 5 with Spring Boot Test; Testcontainers for PostgreSQL integration tests
- **Location:** `src/test/java/com/onmyway/` mirroring main package structure
- **Naming:** Test classes end with `Test` (e.g., `PlaceControllerTest`); test methods use descriptive names
- **Run:** `./mvnw test`

## Commit & Pull Request Guidelines

Commit messages follow Conventional Commits, optionally with a scope:

```
feat(places): introduce place revision storage
fix(auth): consolidate authentication hardening
test(auth): cover JWT role authorization
docs: update README to reflect current project state
chore(test): remove unused imports
build: add Maven Wrapper
ci: simplify workflow triggers
style: add braces to conditional statements
refactor(places): build responses from revisions
```

Observed scopes include `places`, `auth`, `migrations`, `db`, `api`, `config`, `test`, `docs`, `chore`, `build`, `ci`, `style`, and `refactor`. Some commits use a type with no scope.

Pull request requirements:

- Include a clear description of changes
- Reference the linked issue (e.g., `Closes #35`)
- Add screenshots for API or UI-affecting changes
- Ensure all tests pass locally before opening

## Architecture Overview

The application follows a layered Spring Boot architecture: REST controllers delegate to services, which use Spring Data JPA repositories backed by Hibernate. Spring Security handles JWT authentication with access-token rotation and refresh-token revocation. Flyway manages database schema evolution. Places use optimistic locking via a version field to prevent stale updates.

## Git & Pull Requests
- Never commit or push directly to `main` or `master`.
- Create a separate branch for each task (e.g., `feat/...` or `fix/...`).
- Before committing, always run the `reviewer` subagent to inspect `git diff` and run tests.
- Write commit messages following Conventional Commits (`feat: ...`, `fix: ...`).
- Open a PR using `gh pr create --fill` (or with a detailed description) and return the PR link in the chat.
