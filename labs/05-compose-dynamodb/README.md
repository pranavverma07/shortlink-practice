# Lab 05: Docker Compose and DynamoDB Local

## Goal

Implement the DynamoDB storage backend with boto3, and run the full stack locally with
Docker Compose: DynamoDB Local, a one-shot table initializer and the application, with
health-based startup ordering. After this lab the app is stateless and can scale.

## Read first

| Topic | Documentation | Focus on |
|-------|---------------|----------|
| DynamoDB concepts | [Core components](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html) | Tables, items, attributes, partition key |
| Capacity | [On-demand capacity mode](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/on-demand-capacity-mode.html) | When to use it |
| Conditional writes | [Condition expressions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) | `attribute_not_exists`, `attribute_exists` |
| Updates | [Update expressions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.UpdateExpressions.html) | `ADD` vs `SET`, atomic counters |
| Reserved words | [Expression attribute names](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ExpressionAttributeNames.html) | When you need `#name` placeholders |
| DynamoDB Local | [DynamoDB local](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DynamoDBLocal.html) and [Deploying with Docker](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DynamoDBLocal.DownloadingAndRunning.html) | `-sharedDb`, `-inMemory`, `-dbPath`, differences from the real service |
| boto3 + DynamoDB | [boto3 DynamoDB guide](https://docs.aws.amazon.com/boto3/latest/guide/dynamodb.html) | Resource vs client, `put_item`, `get_item`, `update_item`, `delete_item` |
| boto3 errors | [Error handling](https://docs.aws.amazon.com/boto3/latest/guide/error-handling.html) | `ClientError`, reading `Error.Code` |
| boto3 credentials | [Credentials](https://docs.aws.amazon.com/boto3/latest/guide/credentials.html) | The credential provider chain order |
| Retries and timeouts | [Retries](https://docs.aws.amazon.com/boto3/latest/guide/retries.html) and [botocore Config](https://docs.aws.amazon.com/botocore/latest/reference/config.html) | `connect_timeout`, `read_timeout`, `retries` |
| AWS CLI | [aws dynamodb reference](https://docs.aws.amazon.com/cli/latest/reference/dynamodb/) | `create-table`, `describe-table`, `wait table-exists`, `scan` |
| Compose | [Compose file reference](https://docs.docker.com/reference/compose-file/) and [Services](https://docs.docker.com/reference/compose-file/services/) | `build`, `environment`, `env_file`, `healthcheck`, `depends_on` conditions, `volumes` |
| Startup order | [Control startup order](https://docs.docker.com/compose/how-tos/startup-order/) | `service_healthy`, `service_completed_successfully` |
| Variables | [Environment variables in Compose](https://docs.docker.com/compose/how-tos/environment-variables/) | Precedence, `.env` interpolation vs container env |
| Networking | [Networking in Compose](https://docs.docker.com/compose/how-tos/networking/) | Service names as DNS names |
| CLI | [docker compose up](https://docs.docker.com/reference/cli/docker/compose/up/) | `--build`, `--wait`, `-d` |

## Tasks

### 1. DynamoDB backend

Implement the interface from lab 02 using boto3, following
[SPEC.md, Storage](../../docs/SPEC.md#storage).

- **Create** must fail atomically if the code exists. Map the specific `ClientError`
  code to your own "already exists" exception.
- **Increment** must be atomic and must **not** create an item for a code that does not
  exist. Decide how to return the new value.
- **Get** must return the same data types as the memory backend. Notice what type
  boto3 returns for numbers and convert it.
- **Health** must be cheap and must fail fast when DynamoDB is unreachable. Set
  explicit connect and read timeouts and a retry mode on the client; the default
  timeouts are far too long for a readiness probe.
- Respect `DYNAMODB_ENDPOINT_URL` when set. Never pass credentials in code; boto3 must
  get them from the provider chain.
- Create the boto3 client once per process, in the lifespan handler, not per request.

### 2. Table creation script

`scripts/create-table.sh`:

- Options: `-t TABLE`, `-r REGION`, `-e ENDPOINT_URL` (optional).
- Idempotent: if the table exists, print a message and exit 0.
- Creates the table with the schema from the spec, on-demand, then waits until it is
  active.
- You will reuse this script against real AWS in lab 09, without `-e`.

### 3. `compose.yaml`

Three services:

- `dynamodb`: the official DynamoDB Local image, with a named volume so data survives
  `docker compose down` (but not `down -v`), and a healthcheck.
- `init`: a one-shot container that runs your table creation script against
  `dynamodb`. Starts only after `dynamodb` is healthy. Exits 0.
- `app`: built from your Dockerfile, `STORAGE_BACKEND=dynamodb`, read-only file system,
  healthcheck, and starts only after `init` completed successfully.

DynamoDB Local accepts placeholder credentials (check its docs for the allowed
characters in the access key). Put the placeholder values and all other local settings
in `.env.example` (committed) and copy it to `.env` (ignored by Git).

### 4. Integration tests

- Add the DynamoDB backend as a second parameter of the contract test fixture, marked
  `integration`. Each test session uses its own uniquely named table and deletes it
  at the end.
- Add `make test-integration`, which starts only the `dynamodb` service, runs the
  integration tests and stops it.

### 5. Prove it is stateless

Run Uvicorn with 4 workers inside the container (repeat break-it 2 from lab 02). The
hit count must now be correct.

Your boto3 calls block. Confirm that the routes using storage are plain `def`
functions (or that you run blocking calls in a thread pool) so they do not stall the
event loop.

## Acceptance checks

```bash
cp .env.example .env
docker compose up -d --build --wait
docker compose ps -a                         # dynamodb and app healthy, init exited (0)
scripts/smoke-test.sh                        # all PASS

curl -s -X POST localhost:8000/api/links -H 'Content-Type: application/json' \
     -d '{"url":"https://aws.amazon.com","code":"aws1"}'
seq 50 | xargs -P 10 -I{} curl -s -o /dev/null localhost:8000/aws1
curl -s localhost:8000/api/links/aws1 | jq .hits     # exactly 50

docker compose restart app && scripts/wait-for.sh -u http://localhost:8000/healthz
curl -s localhost:8000/api/links/aws1 | jq .hits     # still 50

docker compose stop dynamodb
curl -s -o /dev/null -w '%{http_code} %{time_total}\n' localhost:8000/readyz  # 503, fast (< 3 s)
curl -s -o /dev/null -w '%{http_code}\n' localhost:8000/healthz               # 200
docker compose start dynamodb                         # /readyz returns to 200

make test-integration                                 # contract tests pass for both backends
docker compose down                                   # then up again: aws1 still exists
```

## Break it

1. Remove the condition expression from create. Run 20 concurrent creates of the same
   code against DynamoDB Local. How many get 201?
2. Implement increment as get, add one, put. Rerun the 50-request test. What count do
   you get?
3. Change `depends_on` to the short form (a plain list). Run `docker compose down -v &&
   docker compose up -d`. What happens to the app on first start?
4. Remove the timeouts from the boto3 client config, stop DynamoDB, and time `/readyz`.
5. Set `DYNAMODB_ENDPOINT_URL=http://localhost:8000` (wrong host from inside the
   container). Explain why `localhost` means something different inside a container.

## Self-check questions

1. Why is a conditional write needed even though you could call `get_item` first?
2. What is the difference between `ADD` and `SET hits = hits + :one`?
3. In what order does boto3 look for credentials? Which source will the app use on
   your laptop, in Compose, and later in EKS?
4. What is the difference between variables in `.env` used for Compose interpolation
   and variables passed to the container with `environment`?
5. Name two behaviors where DynamoDB Local differs from the real service.
