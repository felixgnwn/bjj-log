# BJJ Training Log

![CI](https://github.com/felixgnwn/bjj-log/actions/workflows/ci.yml/badge.svg)

A TypeScript/Node project for logging BJJ training sessions and seeing which
positions actually work for me. It has an interactive CLI and an HTTP API that
share the same service layer and Postgres storage.

**Stack:** TypeScript, Node.js, Express 5, PostgreSQL 18, Zod, Pino, Vitest,
Docker, GitHub Actions.

## Quick start

```
npm install
cp .env.example .env     # on Windows: copy .env.example .env
npm run db:up            # starts Postgres in Docker
npm run db:migrate       # creates the sessions table
npm run api              # API on http://localhost:3000
```

Or run the whole stack (database, schema, API) from the production image:

```
npm run app:up
npm run app:down
```

## Commands

| Command                       | What it does                                             |
| ----------------------------- | -------------------------------------------------------- |
| `npm start`                   | Interactive CLI (log, view, summary)                     |
| `npm run api`                 | API on http://localhost:3000, restarts on save           |
| `npm run build`               | Compiles to `dist/`                                      |
| `npm run start:prod`          | Runs the compiled API (`dist/api/server.js`)             |
| `npm run check`               | Type-check without running                               |
| `npm test` / `test:watch`     | Run the tests once / in watch mode                       |
| `npm run db:up` / `db:down`   | Start / stop the local Postgres container                |
| `npm run db:migrate`          | Create the `sessions` table (safe to run more than once) |
| `npm run app:up` / `app:down` | Build and run the API in Docker next to Postgres         |

## Configuration

Set in `.env` (see `.env.example`). Invalid or missing values stop the app at
startup with a readable message.

| Variable            | Default         | Meaning                                                                  |
| ------------------- | --------------- | ------------------------------------------------------------------------ |
| `DATABASE_URL`      | none (required) | Postgres connection string                                               |
| `PORT`              | `3000`          | API port                                                                 |
| `NODE_ENV`          | `development`   | `development` gives readable logs, anything else gives JSON              |
| `LOG_LEVEL`         | `info`          | `fatal`, `error`, `warn`, `info`, `debug`, `trace`, or `silent`          |
| `TEST_DATABASE_URL` | none            | Used only by the repository tests; the database name must end in `_test` |

Every API response includes an `x-request-id` header, and the same id appears in
the logs for that request. Send your own `x-request-id` to trace a request.

## API

All bodies are JSON. On Windows PowerShell, use `curl.exe` instead of `curl`
(which is an alias for something else).

### `GET /health`

Liveness check: `{ "status": "ok" }`. It doesn't touch the database.

### `GET /sessions`

Returns every logged session, oldest first, each with an `id`.

```
curl.exe http://localhost:3000/sessions
```

### `GET /summary`

Returns, per position (lowercased and trimmed), how many sessions and how many
worked. "partly" counts as worked. The most-practised position comes first.

```
curl.exe http://localhost:3000/summary
```

```json
[{ "position": "closed guard", "total": 3, "worked": 2 }]
```

### `POST /sessions`

Adds a session. All fields are required and must be non-empty text.
`result` must be `yes`, `no`, or `partly` (case-insensitive, surrounding spaces ignored).
Fields that aren't part of a session are dropped.

```
curl.exe -i -X POST http://localhost:3000/sessions -H "Content-Type: application/json" -d "@examples/good-session.json"
```

| Status | Meaning                                                            |
| ------ | ------------------------------------------------------------------ |
| `201`  | Created. The saved session, with its `id`, is in the body.         |
| `400`  | Invalid input. The body lists every problem: `{ "errors": [...] }` |

Example of a rejected request:

```
curl.exe -i -X POST http://localhost:3000/sessions -H "Content-Type: application/json" -d "@examples/bad-session.json"
```

### `PUT /sessions/:id`

Replaces every field of one session. The body is the same as `POST`.

```
curl.exe -i -X PUT http://localhost:3000/sessions/1 -H "Content-Type: application/json" -d "@examples/update-session.json"
```

| Status | Meaning                                    |
| ------ | ------------------------------------------ |
| `200`  | Updated. The saved session is in the body. |
| `400`  | Invalid id or invalid body.                |
| `404`  | No session with that id.                   |

### `DELETE /sessions/:id`

```
curl.exe -i -X DELETE http://localhost:3000/sessions/1
```

| Status | Meaning                  |
| ------ | ------------------------ |
| `204`  | Deleted. No body.        |
| `400`  | Invalid id.              |
| `404`  | No session with that id. |

### Errors

Errors are always JSON. Malformed JSON gets `400 { "error": "Bad request" }`.
Anything unexpected gets `500 { "error": "Internal server error" }`; the details
go to the logs, not to the client.

## Project structure

```
src/
  core/      types, summary rules, SessionService, SessionStore interface, errors
  storage/   SessionRepository (the only code that writes SQL)
  db/        connection pool, schema, migration script
  api/       Express app, controller, validation, error handler, server entry point
  cli/       interactive CLI (menu, prompts, tables)
  testing/   in-memory SessionStore used by tests
  config.ts  validated environment variables
  logger.ts  Pino logger
```

Dependencies point inward: `api` and `cli` use `core`, `storage` implements an
interface defined in `core`, and `core` imports nothing from the other folders.

## Tests

```
npm run db:up
npm run db:test:create   # once: creates the bjj_log_test database
npm test
```

- **Unit tests** cover the summary rules, the service, and request validation.
- **API tests** send real HTTP requests to the Express app using an in-memory
  store, so they need no database.
- **Repository tests** run the SQL against a real Postgres. They are skipped
  without `TEST_DATABASE_URL`, and refuse to run unless the database name ends
  in `_test`, because they truncate the table.

CI runs the type check, the build, the tests (with a Postgres service
container), and a Docker image build on every push and pull request.

## Docker

The image is built in three stages (compile, production dependencies, runtime),
runs as a non-root user, has a health check at `GET /health`, and shuts down
cleanly on `SIGTERM`. `npm run app:up` starts Postgres, runs the migration once,
then starts the API. Stop `npm run api` first if it is running, because both use
port 3000.

## Design decisions

- **Three layers.** The controller handles HTTP, the service holds the rules,
  and the repository holds the SQL. The service and controllers depend on a
  `SessionStore` interface, not on Postgres, so the tests swap in an in-memory
  store and run in milliseconds.
- **Validate at the boundary.** Request bodies are untrusted, so Zod checks and
  normalises them before they become a `Session`. The database also has a
  `CHECK` constraint on `result` as a last line of defence.
- **Errors in one place.** The service throws a domain error (`NotFoundError`),
  and a single handler turns errors into status codes. That keeps HTTP out of the
  service, and keeps database details out of responses.
- **The summary is computed in SQL**, with a test that checks it agrees with the
  pure `summarize()` function on the same data.
- **"partly" counts as worked.** It's a deliberate choice, documented and tested.
- **Fail fast on config.** Environment variables are validated at startup instead
  of failing later with a confusing error.
- **Structured logs with request ids.** JSON in production, readable in
  development. Request bodies are never logged, because they contain personal
  notes.
- **Liveness only for `/health`.** If the database is down, requests return 500,
  but the container isn't restarted in a loop.

## Known limitations

- No authentication, so the API is meant for local use, not the public internet.
- Not deployed. Free hosts that fit this stack ask for a payment card.
- No pagination: `GET /sessions` returns everything.
- Duplicate sessions aren't detected.
- `date` is stored as free text, so it can't be sorted or filtered by date.
- The schema is one `CREATE TABLE IF NOT EXISTS` script, not versioned migrations.
