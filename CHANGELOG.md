# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Release names follow the **historic football clubs** naming convention (A–Z):

| Tag | Club | Country | Founded |
| --- | ---- | ------- | ------- |
| `arsenal` | Arsenal | England | 1886 |
| `barcelona` | Barcelona | Spain | 1899 |
| `chelsea` | Chelsea | England | 1905 |
| `dortmund` | Borussia Dortmund | Germany | 1909 |
| `everton` | Everton | England | 1878 |
| `flamengo` | Flamengo | Brazil | 1895 |
| `galatasaray` | Galatasaray | Turkey | 1905 |
| `hamburg` | Hamburg SV | Germany | 1887 |
| `inter` | Internazionale | Italy | 1908 |
| `juventus` | Juventus | Italy | 1897 |
| `kaiserslautern` | Kaiserslautern | Germany | 1900 |
| `liverpool` | Liverpool | England | 1892 |
| `manchesterutd` | Manchester United | England | 1878 |
| `napoli` | Napoli | Italy | 1926 |
| `olympique` | Olympique Marseille | France | 1899 |
| `psg` | Paris Saint-Germain | France | 1970 |
| `qpr` | Queens Park Rangers | England | 1882 |
| `realmadrid` | Real Madrid | Spain | 1902 |
| `sevilla` | Sevilla | Spain | 1890 |
| `tottenham` | Tottenham Hotspur | England | 1882 |
| `union` | Union Berlin | Germany | 1966 |
| `valencia` | Valencia | Spain | 1919 |
| `werder` | Werder Bremen | Germany | 1899 |
| `xerez` | Xerez CD | Spain | 1947 |
| `youngboys` | Young Boys | Switzerland | 1898 |
| `zenit` | Zenit | Russia | 1925 |

---

## [Unreleased]

### Added

- `.github/workflows/dependabot-auto-merge.yml`: enables GitHub auto-merge
  (squash) on Dependabot pull requests that are not semver-major updates; the
  required `test` check still gates every merge (#409)
- Architecture Decision Records (ADRs) documenting 12 architectural decisions in `docs/adr/` (#299)
- ADR-0013: Adopt AI-Assisted Development Workflow (#342)
- ADR-0014: Adopt Spec-Driven Development (SDD) (#342)

### Changed

- `.github/dependabot.yml`: weekly schedule; one `maven-minor-patch` group and
  one `github-actions` group, replacing daily per-package pull requests
  (#409)
- Update `CLAUDE.md`: add Flyway to Tech Stack, add `db/migration/` to structure
  diagram, fix "Modify schema" workflow to use versioned Flyway migrations instead
  of manually editing the SQLite file — produced with the
  [CLAUDE.md Management plugin](https://claude.com/plugins/claude-md-management)
- Consolidate project documentation into `CLAUDE.md` as the single source of
  truth; add Invariants and Architecture Decision Records sections; extend
  Pre-commit Checks with ADR update requirement (#335)
- Remove `.github/copilot-instructions.md` (content merged into `CLAUDE.md`) (#335)
- Update `.coderabbit.yaml`: document intentional no-expiry cache behaviour in
  services path instruction; point `knowledge_base.code_guidelines` and
  `finishing_touches` sync-documentation check to `CLAUDE.md` (#335)

- Refactor `/pre-release` Phase 2: inline build and test steps directly
  (`./mvnw clean install`, `docker compose build`) instead of delegating to
  `/pre-commit`; move CodeRabbit review to run against the uncommitted CHANGELOG
  diff; separate commit-message approval from the actual commit so checks run
  in between
- Trim `CLAUDE.md`: replace the "Pre-commit Checks" list with a pointer to the
  existing `/pre-commit` skill, and move "Creating Issues" and "Key workflows"
  into two new on-demand skills (`create-issue`, `key-workflows`) so their
  content only loads when needed instead of every session — found and applied
  by the new `/doctor` command, per
  [the new rules of context engineering for Claude 5 generation models](https://claude.com/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models)

- Standardize Claude Code agent skills: split `key-workflows` into
  `change-endpoint` and `change-data`, add `upgrade-runtime` (LTS releases
  only) and `create-adr`, and point `create-issue` to
  `.github/ISSUE_TEMPLATE/` instead of copying the templates (#390)
- Restructure `CLAUDE.md`: Tech Stack as a table, skill pointers under Agent
  Mode, "After completing work" without a hardcoded model name, and merge
  "Additional Resources" into "Architecture Decision Records" (#390)

### Fixed

- Update the CodeRabbit step in `/pre-commit` and `/pre-release` to
  `coderabbit review --uncommitted --agent`; the previous flags are no longer
  accepted by the CLI (#390)
- `README.md`: validation failures return `422 Unprocessable Entity`, not
  `400 Bad Request`; the ADR index has 14 records, not 12 (#390)
- Remove the reference to other projects from the `CLAUDE.md` overview (#390)
- Add top-level Markdown heading to `create-issue` and `key-workflows` skill
  files to resolve MD041 (first-line-heading) — flagged by CodeRabbit on #355

### Removed

---

## [2.0.2 - Borussia Dortmund] - 2026-04-27

### Changed

- Return `422 Unprocessable Entity` for field validation failures (`@Valid`
  constraint violations and squad number mismatch) instead of `400 Bad Request`;
  reserve `400` for genuinely malformed requests (unparseable JSON, wrong
  `Content-Type`); introduce `GlobalExceptionHandler` (`@ControllerAdvice`) to
  intercept `MethodArgumentNotValidException`; update OpenAPI `@ApiResponse`
  annotations and test assertions accordingly (#319)

---

## [2.0.1 - Chelsea] - 2026-04-11

### Added

- Integrate Flyway for database schema versioning and automated migrations;
  add `spring-boot-starter-flyway` (Spring Boot 4.0 requires this dedicated
  starter for autoconfiguration — `flyway-core` alone is insufficient) and
  `flyway-database-postgresql` to `pom.xml`; create
  migration directory `src/main/resources/db/migration/` with three versioned
  scripts: `V1__Create_players_table.sql` (schema), `V2__Seed_starting11.sql`
  (11 Starting XI players), `V3__Seed_substitutes.sql` (15 substitute players);
  configure `spring.flyway.enabled=true` and `spring.flyway.locations` only —
  no baseline settings, Flyway runs V1→V2→V3 from scratch on every empty
  database; disable Flyway in test environment which continues to use SQLite
  in-memory with `ddl.sql`/`dml.sql`; switch `spring.jpa.hibernate.ddl-auto`
  from `none` to `validate` so Hibernate verifies entity mappings against the
  Flyway-managed schema (#130)
- Add runtime verification step to the CD workflow that checks whether the tag
  commit is reachable from `origin/master` before proceeding with build and
  publish steps, preventing accidental releases from unmerged branches (#292)

### Changed

- Switch runtime base image from `eclipse-temurin:25-jdk-alpine` to
  `eclipse-temurin:25-jre-alpine` to reduce image size by dropping compiler
  toolchain (`javac`, `jshell`, debug utilities) while retaining the full JVM
  (#307)

---

## [2.0.0 - Barcelona] - 2026-04-06

### Changed

- Normalize data-state vocabulary in BDD-style test names: rename 12 `given*`
  methods across `PlayersServiceTests`, `PlayersControllerTests`, and
  `PlayersRepositoryTests` to use canonical terms (`existing`, `nonexistent`,
  `unknown`); add class-level Javadoc to `PlayerFakes` documenting the
  three-term convention (#303)
- Normalize player dataset: seed Leandro Paredes (squad 5) permanently; correct
  Enzo Fernández (squad 24) to SL Benfica / Liga Portugal, Alexis Mac Allister
  (squad 20) to Brighton & Hove Albion, and Lionel Messi (squad 10) to Paris
  Saint-Germain / Ligue 1 — all reflecting November 2022 World Cup squads (#288)
- Align CRUD test fixtures: Giovani Lo Celso (squad 27) for Create and Delete,
  Lionel Messi (squad 10) for Retrieve, Damián Martínez (squad 23) for Update;
  canonical UUID v5 strings applied across `dml.sql`, `PlayerFakes`,
  `PlayerDTOFakes`, and `storage/players-sqlite3.db` (#288)
- `Player` entity: `id` (UUID) is the database primary key — `@Id` with
  `GenerationType.UUID`; `squadNumber` (Integer) carries `@Column(unique=true)`
  and serves as the natural-key route identifier for `PUT` and `DELETE` (#268)
- `PlayerDTO`: `id` type changed from `Long` to `UUID` (#268)
- `PlayersRepository`: keyed on `UUID`; `findBySquadNumber(Integer)` derived
  query resolves the UUID PK before update/delete operations (#268)
- `PlayersService`: `retrieveById` accepts `UUID`; `update` and
  `deleteBySquadNumber` use `findBySquadNumber` to look up the UUID PK (#268)
- `PUT /players/{squadNumber}` and `DELETE /players/{squadNumber}`: path
  variable changed from `Long id` to `Integer squadNumber` (#268)
- `GET /players/{id}`: path variable changed from `Long` to `UUID` (#268)

  **BREAKING CHANGE**: `PUT /players/{id}` and `DELETE /players/{id}` routes
  replaced by `PUT /players/{squadNumber}` and `DELETE /players/{squadNumber}`;
  `GET /players/{id}` path variable type changed from `Long` to `UUID` (#268)
- `storage/players-sqlite3.db`: schema migrated to `id VARCHAR(36) PRIMARY KEY`,
  `squadNumber INTEGER NOT NULL UNIQUE`; 25 players preserved (#268)
- `ddl.sql` and `dml.sql`: test schema and seed data updated for new structure (#268)

### Added

- Repository delete test: `givenPlayerExists_whenDelete_thenPlayerIsRemoved`
  covers Lo Celso inline save + delete pattern (#288)
- JaCoCo `check` goal added to Maven build enforcing 80% instruction and branch
  coverage — replaces manual HTML report step in `/pre-commit` (#268)
- `.sonarcloud.properties`: SonarCloud Automatic Analysis configuration —
  sources, tests, coverage exclusions aligned with `codecov.yml` (#293)
- `.dockerignore`: added `.claude/`, `CLAUDE.md`, `.coderabbit.yaml`,
  `.sonarcloud.properties`, `CHANGELOG.md`, `README.md` (#293)

---

## [1.0.0 - Arsenal] - 2026-03-29

Initial release. See [README.md](README.md) for complete feature list and documentation.

<!-- Template for new releases:

## [X.Y.Z - CLUB_NAME] - YYYY-MM-DD

### Added
- New features

### Changed
- Changes in existing functionality

### Deprecated
- Soon-to-be removed features

### Removed
- Removed features

### Fixed
- Bug fixes

### Security
- Security vulnerability fixes

-->

[Unreleased]: https://github.com/nanotaboada/java.samples.spring.boot/compare/v2.0.2-dortmund...HEAD
[2.0.2 - Borussia Dortmund]: https://github.com/nanotaboada/java.samples.spring.boot/compare/v2.0.1-chelsea...v2.0.2-dortmund
[2.0.1 - Chelsea]: https://github.com/nanotaboada/java.samples.spring.boot/compare/v2.0.0-barcelona...v2.0.1-chelsea
[2.0.0 - Barcelona]: https://github.com/nanotaboada/java.samples.spring.boot/compare/v1.0.0-arsenal...v2.0.0-barcelona
[1.0.0 - Arsenal]: https://github.com/nanotaboada/java.samples.spring.boot/releases/tag/v1.0.0-arsenal
