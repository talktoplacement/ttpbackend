# 0001. `schema.sql` instead of EF Core migrations

Status: Accepted

## Context

The production database is Supabase PostgreSQL. It carries row-level security policies, and operators apply changes through the Supabase SQL editor or `psql`. EF Core migrations had been used to gate DDL by a migration-history id. That gate silently skipped statements added to an already-recorded migration.

## Decision

`backend/schema.sql` is the single, hand-maintained source of truth for the schema. Every statement is idempotent, and the whole file runs in one transaction. The application never runs migrations at startup.

## Consequences

- A schema change is two edits: the EF entity configuration and `schema.sql`. Reviewers check that they match.
- Re-applying the file is always safe, so environments converge by re-running it.
- Destructive changes (drop or rename) are never automatic. They are written as explicit, commented statements and run by an operator.
