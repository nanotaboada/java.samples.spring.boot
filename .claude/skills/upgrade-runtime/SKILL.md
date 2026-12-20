---
name: upgrade-runtime
description: Upgrade the JDK, Spring Boot, or any major dependency version, updating every place the version is pinned (.java-version, pom.xml, Maven wrapper, Dockerfile, CI/CD, docs). Use for Java LTS upgrades, Spring Boot major upgrades, or major dependency bumps.
---

# Upgrade the runtime

Dependencies, CI/CD, and Docker are on the "ask before changing" list, and
`.java-version` may change only as part of an approved upgrade: confirm the
target version with the user and make sure an issue exists first.

Target LTS releases only (for example JDK 21, 25). Never upgrade to a non-LTS
JDK. Patch and minor bumps belong to Dependabot.

## Where the version lives

| File | What to change |
| ---- | -------------- |
| `.java-version` | JDK major version |
| `pom.xml` | `spring-boot-starter-parent` `<version>`, `<java.version>`, and every explicit dependency and plugin `<version>` (check each one for a release that supports the new JDK or Spring Boot) |
| `.mvn/wrapper/maven-wrapper.properties` | `distributionUrl` Maven version, if the new JDK requires it |
| `Dockerfile` | `maven:<ver>-eclipse-temurin-<jdk>-alpine` builder and `eclipse-temurin:<jdk>-jre-alpine` runtime images |
| `.github/workflows/maven-ci.yml`, `maven-cd.yml` | `JAVA_VERSION` env |
| `README.md`, `CLAUDE.md` | version mentions in the overview, badges, Tech Stack, and Prerequisites |

## Steps

1. Update every file in the table; search for the old version string
   (e.g. `25`, `4.0.0`) to catch anything missed.
2. Read the official migration guide for the new Spring Boot or JDK version and
   fix compile errors, deprecations, and warnings (the build must compile
   without warnings).
3. Run `./mvnw clean install` from the repository root; it runs the tests and
   the JaCoCo 80% coverage check.
4. Run `docker compose build` and `docker compose up` to confirm the image
   starts and `GET /actuator/health` returns `200`.
5. If the upgrade changes an architectural decision, add an ADR (see the
   `create-adr` skill).
6. Run `/pre-commit`.
