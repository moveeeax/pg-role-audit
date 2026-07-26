# pg-role-audit

> Who can drop your tables, and how they got the right to.

**Status:** 🚧 In development

## Overview

Report PostgreSQL roles with superuser, broad grants or inherited privileges nobody intended, including the path by which each privilege was acquired.

## Features

- Resolves the full role membership graph and reports the inheritance chain behind every effective privilege
- Flags `SUPERUSER`, `BYPASSRLS`, `CREATEROLE` and grants to `PUBLIC`
- Catches privileges that arrive through default ACLs rather than an explicit `GRANT`
- Highlights login roles with write access to schemas their service never touches
- Baseline file so an approved exception stops showing up as a finding
- JSON output for CI and a table view for a compliance reviewer

## Stack

Python + `psycopg` for catalog queries against `pg_roles`, `pg_auth_members` and `information_schema`, `click` for the CLI, `rich` for output.

## Usage

```bash
pg-role-audit scan --dsn "$DATABASE_URL" --baseline approved-roles.yaml --format json
```

## License

MIT
