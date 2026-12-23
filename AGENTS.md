# Agent instructions

## Project documentation
- Start with [docs/README.md](docs/README.md) before changing API behavior,
  database schema, deployment, or MCP integration.
- Keep API references, migrations, and operational instructions synchronized
  with implementation in the same change.
- Treat generated OpenAPI/Swagger output as generated: change its source and
  generation workflow rather than hand-editing generated output.
- Never commit database credentials or local `local.properties`.

## Shared documentation standard

This repository uses the shared Globalskills `documentation-standard` skill
for documentation quality and lifecycle rules. Before creating, updating,
reviewing, or reorganizing project documentation, load and follow that skill
from the local agent skill system. Its canonical source is
https://github.com/mariuszmarzec/globalskills/tree/master/skills/documentation-standard.

If the skill is unavailable, report the missing prerequisite and do not claim
to have applied the standard. If documentation changes are required for the
task, treat the missing skill as a blocker rather than guessing. Globalskills
owns the shared standard; this repository owns its documentation and source
of truth. Do not copy the full skill into this repository or impose a
one-size-fits-all documentation layout.

If `.specification/config.yaml` enables Full SDD, also load and follow the
Globalskills `specification-driven-development` skill. Full SDD approval and
traceability gates take precedence; Soft SDD must never weaken them.

## Soft documentation sync
For every change, check whether public API contracts, schemas, database
migrations, configuration, runtime behavior, or developer workflows are
affected. Update the relevant existing document when needed. Behavior-neutral
refactors do not require doc churn; state why no docs update was needed.
Prefer existing OpenAPI and MCP documentation as the source of truth.
Do not invent unverified behavior.

Before finishing, report tests/verification and documentation paths changed
(or why no update was required).
