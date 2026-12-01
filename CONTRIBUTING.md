# Contributing

D-Fence is a team course project. The repository has no licence file, so ask the team before you
reuse or redistribute the work.

## Set up

1. Install Node.js 20 or later. CI uses Node.js 24.
2. Run `npm ci`.
3. If you need external services, copy `src/.env.example` to `src/.env`. See the
   [configuration table](README.md#configuration).

## Make a change

1. Create a branch. Do not commit to `main`.
2. Keep each commit to one logical change.
3. Follow the Boundary-Control-Entity layout:
   - HTTP routes and external service gateways go in `src/boundary`.
   - Use-case rules go in `src/control`.
   - Domain types go in `src/entity`.
   - Interfaces for storage and services go in `src/ports`. Prefer a port to a direct gateway
     import in new control code.
4. If you add a method to a store, update the PostgreSQL and the in-memory implementations.
5. Name the requirement numbers that a change implements, as the existing source comments do.
6. Add or update tests in `tests/`.

## Database migrations

Released files in `src/persistence/migrations` are append-only. Do not edit, rename or delete one,
including its comments. Add a new numbered file. Put a destructive step in a `*.contract.sql` file.
CI enforces the first rule with `tools/check-migrations.mjs`.

## Checks

Run these before you open a pull request:

```bash
npm run typecheck
npm run build
npm test
```

Run the database tests only against a disposable PostGIS database. See
[Testing](README.md#testing).

## Secrets and personal data

- Never commit `.env` files, keys, tokens, passwords or account export files. This includes files
  inside zip archives.
- Do not put real resident, crew or teammate personal data in code, tests, screenshots or documents.
- If you commit a secret, revoke or rotate it. Deleting the file does not remove it from Git
  history.
