---
name: change-endpoint
description: Add a new endpoint or change an existing one (route, HTTP status codes, request/response shape, validation rules) end to end across controller, service, repository, DTO, tests, and docs. Use for any API behavior change in this project.
---

# Change an endpoint

The API contract (endpoints, status codes, response shapes) is an invariant:
confirm the change with the user and make sure an issue exists before editing.

Source paths below are relative to
`src/main/java/ar/com/nanotaboada/java/samples/spring/boot/`. Test paths are
relative to `src/test/java/ar/com/nanotaboada/java/samples/spring/boot/test/`.
Repository-root files (`README.md`, `CLAUDE.md`, `docs/`) use repository-root
paths.

1. **DTO** — add or update fields and Bean Validation constraints
   (`@NotBlank`, `@NotNull`, `@Positive`, `@Past`, ...) in
   `models/PlayerDTO.java`. Never expose the `Player` entity from a
   controller; if the entity changes too, also follow the `change-data` skill.
2. **Repository** — add a derived query to `repositories/PlayersRepository.java`
   only if `JpaRepository` and the existing methods do not cover it.
3. **Service** — add or update the method in `services/PlayersService.java`:
   - `@Transactional(readOnly = true)` on reads, `@Transactional` on writes
   - `@Cacheable(value = "players", ...)` on reads with a distinct `key`;
     `@CacheEvict(value = "players", allEntries = true)` on every mutation
   - map between entity and DTO with the `ModelMapper` bean
4. **Controller** — add or update the handler in
   `controllers/PlayersController.java`:
   - `@Operation` plus one `@ApiResponse` per possible status code (they feed
     Swagger)
   - `@RequestBody @Valid` for request bodies; return `ResponseEntity` with
     an explicit `HttpStatus`
   - validation failures return `422` through
     `controllers/GlobalExceptionHandler.java`
5. **Tests** — BDD naming `givenX_whenY_thenZ`, AssertJ BDD assertions:
   - `controllers/PlayersControllerTests.java` (`@WebMvcTest`, MockMvc) for
     status codes and payloads
   - `services/PlayersServiceTests.java` (Mockito) for business logic
   - `repositories/PlayersRepositoryTests.java` for new queries
   - build test data with `PlayerFakes` / `PlayerDTOFakes`
6. **Docs** — update the API Reference table and error codes in `README.md`;
   add an ADR (see the `create-adr` skill) if the change alters an accepted
   decision such as status codes, PUT semantics, or the natural key.
7. Run `./mvnw clean test jacoco:report` (the build enforces 80% coverage),
   then `/pre-commit`.
