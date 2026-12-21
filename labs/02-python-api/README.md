# Lab 02: Python API with FastAPI

## Goal

Implement the HTTP API from [SPEC.md](../../docs/SPEC.md) with FastAPI, using the
in-memory storage backend, Pydantic models for input and configuration, structured
JSON logs, and dependency injection for storage. Run it with Uvicorn, the way it will
run in production.

## Read first

| Topic | Documentation | Focus on |
|-------|---------------|----------|
| FastAPI tutorial | [First Steps](https://fastapi.tiangolo.com/tutorial/first-steps/), [Path Parameters](https://fastapi.tiangolo.com/tutorial/path-params/), [Request Body](https://fastapi.tiangolo.com/tutorial/body/) | Path operations, how FastAPI decides where a parameter comes from |
| Responses | [Response Model](https://fastapi.tiangolo.com/tutorial/response-model/), [Response Status Code](https://fastapi.tiangolo.com/tutorial/response-status-code/), [Custom Response](https://fastapi.tiangolo.com/advanced/custom-response/) | `response_model`, `status_code`, `RedirectResponse` and its **default** status code |
| Errors | [Handling Errors](https://fastapi.tiangolo.com/tutorial/handling-errors/) | `HTTPException`, custom exception handlers, overriding `RequestValidationError`, Starlette's `HTTPException` vs FastAPI's |
| Structure | [Bigger Applications](https://fastapi.tiangolo.com/tutorial/bigger-applications/) | `APIRouter`, `include_router` |
| Dependencies | [Dependencies](https://fastapi.tiangolo.com/tutorial/dependencies/) | `Depends`, how you will inject storage and swap it in tests |
| Middleware | [Middleware](https://fastapi.tiangolo.com/tutorial/middleware/) | Where to add the request ID and the access log |
| Lifespan | [Lifespan Events](https://fastapi.tiangolo.com/advanced/events/) | Creating and closing resources once per process |
| Sync vs async | [Concurrency and async / await](https://fastapi.tiangolo.com/async/) | When to use `def` vs `async def`, and what happens to blocking code in each |
| Settings | [Settings and Environment Variables](https://fastapi.tiangolo.com/advanced/settings/) and [Pydantic Settings](https://pydantic.dev/docs/validation/latest/concepts/pydantic_settings/) | `BaseSettings`, reading env vars, validation at startup |
| Pydantic | [Models](https://pydantic.dev/docs/validation/latest/concepts/models/), [Fields](https://pydantic.dev/docs/validation/latest/concepts/fields/), [Validators](https://pydantic.dev/docs/validation/latest/concepts/validators/), [URL types](https://pydantic.dev/docs/validation/latest/api/pydantic/networks/) | Constraints, custom validators; what URL types do to the value |
| Logging | [Python Logging HOWTO](https://docs.python.org/3/howto/logging.html) and [Logging Cookbook](https://docs.python.org/3/howto/logging-cookbook.html) | Loggers vs handlers vs formatters; a custom `Formatter` |
| Interfaces | [typing.Protocol](https://docs.python.org/3/library/typing.html#typing.Protocol) or [abc](https://docs.python.org/3/library/abc.html) | Pick one; record why in your journal |
| Standard library | [secrets](https://docs.python.org/3/library/secrets.html), [datetime](https://docs.python.org/3/library/datetime.html), [threading Lock](https://docs.python.org/3/library/threading.html#lock-objects), [uuid](https://docs.python.org/3/library/uuid.html), [contextvars](https://docs.python.org/3/library/contextvars.html) | Only the functions you need |
| Packaging | [Writing your pyproject.toml](https://packaging.python.org/en/latest/guides/writing-pyproject-toml/) | `[project]`, `dependencies`, `optional-dependencies` |
| Uvicorn | [Settings](https://uvicorn.dev/settings/) and [Deployment](https://uvicorn.dev/deployment/) | `--factory`, `--host`, `--port`, `--workers`, `--timeout-graceful-shutdown`, `--no-access-log`, `--log-config` |
| Deployment concepts | [FastAPI deployment concepts](https://fastapi.tiangolo.com/deployment/concepts/) and [Server Workers](https://fastapi.tiangolo.com/deployment/server-workers/) | Processes, replication, why one process per container is common on Kubernetes |
| HTTP | [MDN HTTP status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status) | 201, 204, 302, 307, 400, 404, 405, 409, 415, 422, 503 |

## Tasks

### 1. Packaging

Create `pyproject.toml` with the runtime dependencies (`fastapi`, `uvicorn`,
`pydantic-settings`) and a `dev` optional dependency group (you will add to it in
lab 03). Create a virtual environment in `.venv` and install the project in editable
mode. Pin minimum versions.

Install only what you need. Find out what the `fastapi[standard]` extra pulls in and
decide whether you want it.

### 2. Configuration

A Pydantic `BaseSettings` class covering the table in
[SPEC.md, Configuration](../../docs/SPEC.md#configuration).

- Use types and constraints so that an invalid `PORT`, `LOG_LEVEL`, `APP_ENV` or
  `STORAGE_BACKEND` is rejected by Pydantic, not by your own `if` statements.
- Add a model-level validator for the rule "table and region are required when the
  backend is `dynamodb`".
- The app must stop at startup with a one-line error, not a 40-line traceback.
- `create_app()` accepts an optional settings object so tests can inject one.

### 3. Storage

- Define the storage interface from [SPEC.md, Storage](../../docs/SPEC.md#storage).
- Implement the memory backend. It must be safe when several threads call it at once.
  Find out from the async docs why this matters even in a single-process FastAPI app
  whose route functions are plain `def`.
- Define your own exception types (for example "code already exists") so that routes
  never depend on a specific backend's errors. This pays off in lab 05.
- Create the backend once in the **lifespan** handler and provide it to routes
  through a **dependency**. Routes never construct a backend themselves.
- The DynamoDB backend is lab 05. For now, selecting `dynamodb` raises a clear
  "not implemented" error at startup.

### 4. Models, routes and errors

- Pydantic request and response models for links. Validate `url` and `code` with
  field constraints and validators, following the spec's rules. Read what Pydantic's
  URL types do to a value before deciding whether to use one; the spec says the URL is
  stored unchanged.
- Implement every route in the API table except `/metrics`, using an `APIRouter`.
  Choose `def` or `async def` for each route based on whether its storage calls block,
  and record the reasoning.
- The redirect must return **302**. Check what `RedirectResponse` returns by default.
- `DELETE` returns 204 with an empty body.
- Return 415 when the content type is not JSON. FastAPI does not do this for you; find
  out what it does instead, then implement the spec.
- Exception handlers so that **every** error uses the spec's error object: validation
  errors (400, never 422), invalid JSON, unknown routes (404), wrong methods (405),
  your storage exceptions, and unhandled exceptions (500).
- In `prod`, a 500 response must not contain exception text, and `/docs` and
  `/openapi.json` are disabled. The stack trace goes to the log instead.

### 5. Logging

- A custom JSON formatter on the root logger, writing to stdout.
- A request ID per request, as described in [SPEC.md, Logging](../../docs/SPEC.md#logging),
  stored in a `contextvars.ContextVar` so any log line written during the request can
  include it.
- Exactly one access log line per request, written by your middleware, including
  requests that end in an error. Disable Uvicorn's own access log so there are not two.

### 6. Run with Uvicorn

- Run the app with Uvicorn using your factory function, binding to `0.0.0.0` and the
  configured port, with a graceful shutdown timeout of 20 seconds.
- Put the command in a `make run` target (Makefile comes in lab 03; a shell script is
  fine for now).

### 7. `scripts/smoke-test.sh`

An end-to-end check that reuses `lib/common.sh` and `wait-for.sh`.

- Option `-u BASE_URL` (default `http://localhost:8000`).
- Steps: wait for `/healthz`; check `/readyz`; create a link with a random custom code;
  fetch it; request `/<code>` **without following redirects** and check the status is
  302 and the `Location` matches exactly; check that `hits` is now 1; create the same
  code again and expect 409; delete it; expect 404 afterwards; send invalid JSON and
  expect 400; send the wrong content type and expect 415; send a bad URL and expect
  400 (not 422).
- Print `PASS` or `FAIL` per step. Exit 1 if any step failed. Do not stop at the first
  failure.

## Acceptance checks

```bash
uvicorn '<module>:<factory>' --factory <your options> > /tmp/app.log 2>&1 &

curl -s localhost:8000/healthz | jq .
curl -s -X POST localhost:8000/api/links -H 'Content-Type: application/json' \
     -d '{"url":"https://kubernetes.io","code":"k8s1"}' | jq .      # 201
curl -s -o /dev/null -w '%{http_code} %{redirect_url}\n' localhost:8000/k8s1  # 302 https://kubernetes.io
curl -s localhost:8000/nope/nope | jq .                         # 404 error object
curl -s -X DELETE localhost:8000/healthz | jq .                 # 405 error object
curl -s -X POST localhost:8000/api/links -d 'x' | jq .          # 415 error object
curl -s -X POST localhost:8000/api/links -H 'Content-Type: application/json' \
     -d '{"url":"ftp://x"}' | jq .                              # 400 invalid_url
curl -s -X POST localhost:8000/api/links -H 'Content-Type: application/json' \
     -d '{"url":' | jq .                                        # 400 invalid_json
curl -s -o /dev/null -w '%{http_code}\n' localhost:8000/docs    # 200 in dev

scripts/smoke-test.sh                                           # all PASS, exit 0
for i in $(seq 20); do scripts/smoke-test.sh >/dev/null; done
grep '"request_id"' /tmp/app.log | scripts/log-report.sh        # your lab 01 tool on real logs
grep -c '"request_id"' /tmp/app.log                             # one line per request, no duplicates

kill %1

APP_ENV=prod uvicorn ... &   # /docs returns 404, a forced 500 shows no exception text
STORAGE_BACKEND=dynamodb uvicorn ...      # exits with a clear one-line error
PORT=abc uvicorn ...                      # exits with a clear one-line error
```

Graceful shutdown: temporarily add a route that sleeps 10 seconds, call it, send
`SIGTERM` to Uvicorn while it is running, and confirm the request still completes
with 200. Then try a 30-second sleep and observe what the 20-second timeout does.
Remove the route afterwards.

## Break it

1. Remove the lock from the memory backend. Write a small script that creates the same
   code from 20 threads at once against the running server. How many get 201? Put the
   lock back and repeat.
2. Run Uvicorn with `--workers 4` and the memory backend. Create a link, then fetch it
   10 times. Explain the results. (This is why lab 05 exists.)
3. Make a route `async def` and call `time.sleep(5)` inside it. Send 5 requests at
   once and time them. Then change it to `def` and repeat. Explain the difference
   using the async docs.
4. Use Pydantic's `HttpUrl` type for `url` without any other changes and create a link
   to `https://kubernetes.io`. Compare the stored URL with what you sent.
5. Remove your `RequestValidationError` handler and send a bad body. What status and
   body does FastAPI return?

## Self-check questions

1. Why does the app factory pattern make testing easier than a module-level `app`?
2. How does FastAPI decide whether a function parameter is a path parameter, a query
   parameter or the request body?
3. Where does FastAPI run a plain `def` route function, and why does that make it
   safe to call blocking libraries like boto3 from it?
4. What is the difference between a logger, a handler and a formatter?
5. Why is `secrets` used for codes instead of `random`?
6. What is the difference between `/healthz` and `/readyz`, and what would go wrong if
   liveness checked the database?
7. Why is 302 used here rather than 301 or 307? What would a 301 do to the hit counter?
