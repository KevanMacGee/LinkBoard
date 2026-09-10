# LinkBoard remote Supabase schema

This folder contains the current hosted database schema captured from the
LinkBoard Supabase project.

- Project: `Linkboard`
- Project reference: `pcwighpffrqvvqlxcpru`
- Captured: 2026-09-09T22:34:11-04:00
- CLI: Supabase CLI `2.117.0`
- Scope: `public` schema only
- Data included: none

The authoritative artifact is [remote_schema.sql](remote_schema.sql). It was
generated with:

```powershell
npx supabase db dump --linked --schema public --file supabase/remote_schema.sql
```

The SQL dump contains the hosted table definitions, defaults, nullability,
primary and unique constraints, indexes, foreign keys, grants, and default
privileges. It contains no `INSERT` or `COPY` data statements.

## Public tables

### `public.boards`

- `id uuid` — primary key, default `gen_random_uuid()`
- `owner_id uuid` — required
- `name text` — required, default `My LinkBoard`
- `created_at timestamptz` — required, default `now()`
- `updated_at timestamptz` — required, default `now()`
- Unique key: `(id, owner_id)`

### `public.columns`

- `id uuid` — primary key, default `gen_random_uuid()`
- `board_id uuid` — required
- `owner_id uuid` — required
- `title text` — required
- `position integer` — required
- `created_at timestamptz` — required, default `now()`
- `updated_at timestamptz` — required, default `now()`
- `client_id text` — nullable
- Unique key: `(id, board_id, owner_id)`

### `public.cards`

- `id uuid` — primary key, default `gen_random_uuid()`
- `board_id uuid` — required
- `column_id uuid` — required
- `owner_id uuid` — required
- `title text` — nullable
- `url text` — required
- `note text` — nullable
- `position integer` — required
- `created_at timestamptz` — required, default `now()`
- `updated_at timestamptz` — required, default `now()`
- `client_id text` — nullable

### `public.profiles`

- `id uuid` — primary key
- `plan text` — required, default `free`
- `created_at timestamptz` — required, default `now()`
- `updated_at timestamptz` — required, default `now()`
- Check constraint: `plan` is one of `free`, `pro`, `admin`, or `dev`

## Relationships

- `columns(board_id, owner_id)` references `boards(id, owner_id)` with
  `ON DELETE CASCADE`.
- `cards(column_id, board_id, owner_id)` references
  `columns(id, board_id, owner_id)` with `ON DELETE CASCADE`.

The composite keys deliberately keep board, column, and owner identity
consistent across the hierarchy.

## RLS and grants

The public-schema export contains no `ENABLE ROW LEVEL SECURITY` statements
and no `CREATE POLICY` statements for these tables. The current dump grants:

- `anon`: `ALL` on `boards`, `columns`, `cards`, and `profiles`.
- `authenticated`: `REFERENCES`, `TRIGGER`, `TRUNCATE`, and `MAINTAIN` on those
  tables; no table DML privileges are shown.
- `service_role`: `REFERENCES`, `TRIGGER`, `TRUNCATE`, and `MAINTAIN` on those
  tables; no table DML privileges are shown.

The `SET row_security = off` line in the dump is a pg_dump session setting; it
is not a remote schema change.

## Hosted Auth settings

These settings were read separately from the hosted Auth settings endpoint at
the capture time above. They are not part of a `public`-schema SQL dump.

- Email sign-up: enabled
- Email confirmation on sign-up: disabled
- Phone sign-up: disabled
- Anonymous users: disabled
- Email provider: enabled
- Phone provider: disabled
- Social/OIDC providers: none enabled
- SMS provider setting: `twilio`
- SAML: disabled; a next SAML private-key configuration is present
- Passkeys: disabled

Refresh this section when Auth settings change. Do not commit access tokens,
database passwords, service-role keys, or provider secrets.

## Scope limits

This capture intentionally excludes hosted data and managed `auth`/`storage`
schemas. It is the public application-schema baseline; the SQL dump remains
the source of truth if this summary and the SQL ever differ.
