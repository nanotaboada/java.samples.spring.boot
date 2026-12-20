---
name: create-adr
description: Write a new Architecture Decision Record in docs/adr/ using the project template and numbering, or supersede an existing one. Use when a change introduces or reverses an architectural, technology, API contract, or workflow decision.
---

# Create an ADR

1. Check the Index in `docs/adr/README.md` and take the next number.
2. Create `docs/adr/NNNN-kebab-case-title.md` from `docs/adr/template.md`:
   Date, Status, Context, Decision ("We will..."), Consequences (positive,
   negative, neutral).
3. Never edit an accepted ADR's decision. To replace one, set the old ADR's
   Status to `Superseded by ADR-NNNN` and link back from the new one.
4. Add the new row to the Index table in `docs/adr/README.md`, the
   Architecture Decisions section of `README.md` if it lists ADRs, and update
   the ADR range mentioned in `CLAUDE.md` ("ADR-0001–NNNN").
5. Reference the ADR from the issue and the CHANGELOG entry.
