# Shortlink service specification

This is the contract for the application. Labs refer to sections of this file by name.
Treat it like a ticket from a product team: if something is unclear, make a decision,
write it down in `docs/adr/` (lab 13 explains ADRs), and stay consistent.

## HTTP API

All request and response bodies are JSON unless stated otherwise.

| Method | Path | Success | Errors | Notes |
|--------|------|---------|--------|-------|
| GET | `/healthz` | 200 `{"status": "ok"}` | none | Liveness. Must not touch storage. |
| GET | `/readyz` | 200 `{"status": "ready"}` | 503 `{"status": "unavailable"}` | Readiness. Must check that storage is reachable. |
| GET | `/version` | 200 `{"version": "...", "commit": "..."}` | none | Values come from config. |
| POST | `/api/links` | 201 link object | 400, 409, 415 | Body: `{"url": "...", "code": "optional"}` |
| GET | `/api/links/<code>` | 200 link object | 404 | |
| DELETE | `/api/links/<code>` | 204, empty body | 404 | |
| GET | `/<code>` | 302 with `Location` header | 404 | Increments the link's `hits` counter. |
| GET | `/metrics` | 200, Prometheus text format | none | Added in lab 12. |
| GET | `/docs`, `/openapi.json` | 200 | none | FastAPI's generated API docs. Enabled in `dev` only; 404 in `prod`. |

### Link object

```json
{
  "code": "aZ3kP9q",
  "url": "https://docs.aws.amazon.com/",
  "short_url": "http://localhost:8000/aZ3kP9q",
  "created_at": "2025-01-31T09:15:02Z",
  "hits": 0
}
```

### Error object

Every 4xx and 5xx response, including 404 for unknown routes and 405 for wrong methods, uses this shape:

```json
{"error": {"code": "invalid_url", "message": "url must use http or https"}}
```

Error codes: `invalid_json`, `unsupported_media_type`, `invalid_url`, `invalid_code`,
`code_taken`, `not_found`, `method_not_allowed`, `internal_error`.

The API never returns 422. FastAPI returns 422 for validation errors by default; map those
to 400 with the matching error code above.

### Validation rules

- `url` is required, at most 2048 characters, and must have scheme `http` or `https`
  and a non-empty host. Validate it in a Pydantic model.
- The `url` is stored and redirected to **exactly as the client sent it**, with no
  normalization (for example, no trailing slash added).
- `code`, if given, must match `^[A-Za-z0-9_-]{4,32}$`. Codes are case-sensitive.
- If `code` is not given, generate a random 7-character code from `[A-Za-z0-9]` using
  the `secrets` module. Retry on collision, up to 5 times, then return 500.
- The reserved words `api`, `healthz`, `readyz`, `version`, `metrics`, `docs`, `redoc` cannot be codes
  (400 `invalid_code`).
- A POST whose `Content-Type` is not `application/json` returns 415.

## Configuration

All configuration comes from environment variables. The application must fail fast at
startup, with a clear message, if a required variable is missing or invalid.

| Variable | Default | Description |
|----------|---------|-------------|
| `APP_ENV` | `dev` | One of `dev`, `test`, `prod`. |
| `PORT` | `8000` | Listen port. |
| `LOG_LEVEL` | `INFO` | Standard Python logging level name. |
| `BASE_URL` | `http://localhost:8000` | Used to build `short_url`. No trailing slash. |
| `STORAGE_BACKEND` | `memory` | `memory` or `dynamodb`. |
| `DYNAMODB_TABLE` | none | Required when backend is `dynamodb`. |
| `AWS_REGION` | none | Required when backend is `dynamodb`. |
| `DYNAMODB_ENDPOINT_URL` | none | Optional. Points to DynamoDB Local in development. |
| `APP_VERSION` | `0.0.0-dev` | Set at image build time. |
| `GIT_SHA` | `unknown` | Set at image build time. |

## Logging

- One JSON object per line, written to stdout. Nothing is written to files.
- Every request produces exactly one access log line with these keys:
  `timestamp` (ISO 8601 UTC), `level`, `message`, `request_id`, `method`, `path`,
  `status`, `duration_ms`.
- If the request has an `X-Request-ID` header, reuse it; otherwise generate a UUID4.
  Return it in the `X-Request-ID` response header.
- Never log full request bodies.

## Storage

The application talks to storage only through an interface (an abstract base class or
a `typing.Protocol`) with these operations: create, get, delete, increment hits, and
a health check. Two implementations exist:

- **Memory**: a dictionary protected by a lock. Used in dev and tests.
- **DynamoDB** (from lab 05):
  - Table name from config. Partition key `code` (String). On-demand capacity.
  - Attributes: `code`, `url`, `created_at`, `hits` (Number).
  - Create must be atomic: use a condition expression so that two concurrent creates
    with the same code cannot both succeed.
  - Increment must be atomic: use an update expression, not read-modify-write.

## Non-functional requirements

- Stateless: any number of replicas can run behind a load balancer.
- Graceful shutdown: on `SIGTERM`, stop accepting new requests and finish in-flight
  requests within 20 seconds.
- Runs as a non-root user in the container. Final image under 200 MB.
- No credentials in code, images, manifests or Git history. Ever.
