# Fiteo backend documentation

Fiteo is a Kotlin Multiplatform backend built on Ktor. It uses Exposed for
persistence and Flyway for database migrations. The repository hosts the Fiteo,
Todo, and CheatDay APIs.

## Canonical documentation

- [Root README](../README.md) — local configuration, migration, run, build and test commands.
- [API documentation index](api/README.md) — API reference entry point.
- [Generated OpenAPI page](index.html) — generated Swagger/OpenAPI documentation; update its source/generator, not the output by hand.
- [MCP guide](mcp.md) — remote MCP setup, authentication, exposed tools and security boundary.

## Areas to keep synchronized

- API request/response contracts and routes: update the API reference when the
  contract changes.
- Persistence models and migrations: document meaningful schema or migration
  behavior alongside the migration.
- MCP tools, authentication, and authorization: update `mcp.md` whenever the
  exposed surface or security boundary changes.
- Local database configuration and Gradle workflows: update the root README.

## Source of truth

Implementation and migrations are authoritative for actual behavior.
Generated API output is a derived artifact; do not make manual-only changes
that will disappear on regeneration.
