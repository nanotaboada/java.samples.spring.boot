---
name: change-data
description: Change the Player entity schema or the seed dataset with a new Flyway migration, and keep the test schema, test data, and fakes in sync. Use when changing entity fields, seed players, or migrations.
---

# Change data

Schema changes are on the "ask before changing" list: confirm with the user and
make sure an issue exists first. Never edit a migration that is already merged,
and never edit the SQLite file in `storage/` by hand; Flyway owns it.

Source paths below are relative to
`src/main/java/ar/com/nanotaboada/java/samples/spring/boot/`. Test paths are
relative to `src/test/java/ar/com/nanotaboada/java/samples/spring/boot/test/`.
Resource and repository-root files (`src/main/resources/`,
`src/test/resources/`, `README.md`, `CLAUDE.md`, `docs/`) use repository-root
paths.

## Schema change

1. Add the next migration in `src/main/resources/db/migration/`, named
   `V{N}__Description.sql`. Keep the SQL compatible with both SQLite and
   PostgreSQL.
2. Update the `@Entity` in `models/Player.java`, then `models/PlayerDTO.java`
   if the API changes (also follow the `change-endpoint` skill).
3. Mirror the final schema in `src/test/resources/ddl.sql`; tests disable
   Flyway and load `ddl.sql` and `dml.sql` through Spring SQL init.
4. Update `PlayerFakes.java`, `PlayerDTOFakes.java`, and any service,
   repository, or test code that touches the changed fields.

## Seed data change

1. Add a new migration (as above) that inserts, updates, or deletes the rows;
   `V2__Seed_starting11.sql` and `V3__Seed_substitutes.sql` stay unchanged.
2. Apply the same change to `src/test/resources/dml.sql`.
3. Check `PlayerFakes.java`, `PlayerDTOFakes.java`, and any test that asserts
   on specific players (squad numbers, counts).

## Finish

Run `./mvnw clean test` from the repository root. To verify the migration
against a fresh database without touching `storage/players-sqlite3.db`, run
`STORAGE_PATH=$(mktemp -d)/players-sqlite3.db ./mvnw spring-boot:run`. Update the Database Migrations section of
`README.md` (migration table), then run `/pre-commit`.
