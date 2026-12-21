# Lab 04: Docker

## Goal

A small, secure, production-style container image for the application: multi-stage,
non-root, cache-friendly, labeled with its version, handling signals correctly, and
scanned for vulnerabilities.

## Read first

| Topic | Documentation | Focus on |
|-------|---------------|----------|
| Dockerfile | [Dockerfile reference](https://docs.docker.com/reference/dockerfile/) | `FROM`, `COPY`, `RUN`, `USER`, `ENV`, `ARG`, `LABEL`, `HEALTHCHECK`, `ENTRYPOINT` vs `CMD`, shell vs exec form |
| Best practices | [Building best practices](https://docs.docker.com/build/building/best-practices/) | All of it |
| Multi-stage | [Multi-stage builds](https://docs.docker.com/build/building/multi-stage/) | Copying artifacts between stages |
| Cache | [Docker build cache](https://docs.docker.com/build/cache/) | How instruction order affects cache hits |
| Build context | [Build context and .dockerignore](https://docs.docker.com/build/concepts/context/) | What gets sent to the builder |
| Build variables | [Build variables](https://docs.docker.com/build/building/variables/) | `ARG` scope across stages, `ARG` vs `ENV` |
| Running | [docker container run](https://docs.docker.com/reference/cli/docker/container/run/) | `-p`, `-e`, `--env-file`, `--read-only`, `--tmpfs`, `--init`, `--user` |
| Security | [Docker Engine security](https://docs.docker.com/engine/security/) | Why root in a container is a risk |
| Image labels | [OCI image annotations](https://github.com/opencontainers/image-spec/blob/main/annotations.md) | `org.opencontainers.image.*` keys |
| Base image | [Official Python image](https://hub.docker.com/_/python) | Differences between `slim`, `alpine` and full variants |
| FastAPI in containers | [FastAPI in Containers - Docker](https://fastapi.tiangolo.com/deployment/docker/) | Exec form, one process per container, `--proxy-headers`. Read it, close it, then write your own Dockerfile |
| Linting | [hadolint](https://github.com/hadolint/hadolint) | Running it with Docker |
| Scanning | [Trivy documentation](https://trivy.dev/docs/latest/guide/) or [Docker Scout](https://docs.docker.com/scout/) | Scanning a local image, severity filters |

## Tasks

### 1. `.dockerignore`

Exclude everything the image does not need: Git data, virtual environments, caches,
tests, journal, labs, Kubernetes and infrastructure files. Check the size of the build
context before and after.

### 2. `Dockerfile`

Requirements:

- **Multi-stage.** A build stage installs dependencies; the final stage contains only
  the runtime, the installed packages and the application code. No compilers, no pip
  cache.
- **Pinned base image** by an exact version tag (for example a specific Python patch
  version on Debian slim). Stretch: pin by digest and explain the trade-off.
- **Cache-friendly order.** Changing a `.py` file must not reinstall dependencies.
- **Non-root.** Create a user with a fixed numeric UID and GID (for example 10001).
  Kubernetes in lab 08 checks the UID numerically.
- **Exec form** for the start command, so Uvicorn is PID 1 and receives `SIGTERM`.
- **One Uvicorn process** per container by default, with the worker count
  configurable through an environment variable. Read the FastAPI deployment docs to
  see why Kubernetes changes the usual advice about workers.
- **Build arguments** `APP_VERSION` and `GIT_SHA`, exposed to the app as environment
  variables and as OCI labels (`org.opencontainers.image.version`,
  `org.opencontainers.image.revision`, `org.opencontainers.image.source`).
- **HEALTHCHECK** against `/healthz`. The slim image has no `curl`; find another way
  that does not add packages.
- Python environment variables that make sense in containers. Find out what
  `PYTHONDONTWRITEBYTECODE` and `PYTHONUNBUFFERED` do and decide whether you need them.
- Must work with a **read-only root file system** (plus a `tmpfs` for `/tmp`).

### 3. Build and run tooling

Add Makefile targets:

- `image`: builds `shortlink:<git short sha>` and `shortlink:dev`, passing the build
  arguments from Git (`git describe`, `git rev-parse`).
- `run-container`: runs the image read-only, with a tmpfs, mapped to port 8000.
- `scan`: lints the Dockerfile with hadolint and scans the image, failing on
  `CRITICAL` vulnerabilities.

### 4. Vulnerability triage

Scan the image. For every HIGH or CRITICAL finding, decide whether to fix it (newer
base image, newer package) or accept it, and write the decision in your journal with
the CVE ID.

## Acceptance checks

```bash
make image
docker image ls shortlink                                  # under 200 MB
docker run --rm --entrypoint id shortlink:dev              # uid=10001, not 0
docker image inspect shortlink:dev --format '{{json .Config.Labels}}' | jq .

docker run -d --name sl -p 8000:8000 --read-only --tmpfs /tmp shortlink:dev
scripts/smoke-test.sh                                      # all PASS
curl -s localhost:8000/version | jq .                      # real version and SHA
sleep 35; docker inspect sl --format '{{.State.Health.Status}}'   # healthy
time docker stop sl                                        # well under the 10 s default
docker logs sl | tail -5                                   # shows a graceful shutdown
docker rm sl

touch app/__init__.py && make image                        # dependency layer is CACHED
make scan                                                  # no CRITICAL findings
docker history --no-trunc shortlink:dev | grep -i -E 'secret|password|key' # nothing
```

## Break it

1. Switch the start command to shell form. Run `docker stop` and time it. Run
   `docker exec <container> ps -ef` (or read `/proc/1/cmdline`) to see what PID 1 is.
2. Move `COPY . .` above the dependency install step. Change one `.py` file and
   rebuild. Compare build times.
3. Remove the `USER` instruction and run `docker run --rm --entrypoint id`. Then run
   it again with `--user 10001`.
4. Run with `--read-only` and no `tmpfs`. Does the app start? Find out which parts of
   Python or your app try to write to disk, and what happens when they cannot.
5. Pass a fake secret with `ARG` and then look at `docker history`. Read
   [Build secrets](https://docs.docker.com/build/building/secrets/) to see the correct
   approach.

## Self-check questions

1. What is the difference between `ENTRYPOINT` and `CMD`, and what happens when both
   are set?
2. Why does shell form break signal handling?
3. What is the difference between `ARG` and `ENV`, and which one is visible at run time?
4. Why use a fixed numeric UID instead of only a username?
5. What does `docker stop` do, step by step, and how long does it wait?
6. Why is `alpine` not always a good choice for Python images?
