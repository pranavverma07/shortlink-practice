# Lab 03: Testing and code quality

## Goal

An automated test suite with at least 90% line coverage, a linter and formatter that
the codebase passes cleanly, and a `Makefile` that gives every common task one short
command. CI in lab 06 will run exactly these commands.

## Read first

| Topic | Documentation | Focus on |
|-------|---------------|----------|
| pytest basics | [Get started](https://docs.pytest.org/en/stable/getting-started.html) | Test discovery, assertions |
| Layout | [Good integration practices](https://docs.pytest.org/en/stable/explanation/goodpractices.html) | `tests/` layout, `pyproject.toml` config |
| Fixtures | [How to use fixtures](https://docs.pytest.org/en/stable/how-to/fixtures.html) | Scope, `yield` fixtures, `conftest.py`, parametrized fixtures |
| Parametrize | [How to parametrize](https://docs.pytest.org/en/stable/how-to/parametrize.html) | `@pytest.mark.parametrize`, `ids` |
| Monkeypatch | [How to monkeypatch](https://docs.pytest.org/en/stable/how-to/monkeypatch.html) | `setenv`, `delenv` |
| Log capture | [How to manage logging](https://docs.pytest.org/en/stable/how-to/logging.html) | `caplog` |
| Markers | [How to mark test functions](https://docs.pytest.org/en/stable/how-to/mark.html) | Custom markers, `-m`, registering markers |
| FastAPI testing | [Testing](https://fastapi.tiangolo.com/tutorial/testing/), [Testing Dependencies with Overrides](https://fastapi.tiangolo.com/advanced/testing-dependencies/) and [Testing Events: lifespan](https://fastapi.tiangolo.com/advanced/testing-events/) | `TestClient`, `app.dependency_overrides`, when the lifespan handler runs in tests |
| HTTP client | [HTTPX](https://www.python-httpx.org/) | `TestClient` is built on it; you need it in your dev dependencies |
| Coverage | [pytest-cov](https://pytest-cov.readthedocs.io/en/latest/) and [coverage.py configuration](https://coverage.readthedocs.io/en/latest/config.html) | `--cov`, `fail_under`, branch coverage |
| Ruff | [Linter](https://docs.astral.sh/ruff/linter/), [Formatter](https://docs.astral.sh/ruff/formatter/), [Configuration](https://docs.astral.sh/ruff/configuration/), [Rules](https://docs.astral.sh/ruff/rules/) | Selecting rule sets in `pyproject.toml` |
| Make | [GNU make manual](https://www.gnu.org/software/make/manual/make.html), [Phony targets](https://www.gnu.org/software/make/manual/html_node/Phony-Targets.html) | Rules, variables, `.PHONY` |
| pre-commit (optional) | [pre-commit](https://pre-commit.com/) | `.pre-commit-config.yaml` |

## Tasks

### 1. Test layout and fixtures

- Configure pytest in `pyproject.toml` (test paths, strict markers).
- In `tests/conftest.py`, write fixtures for settings, the app and a test client.
  The app fixture must use a fresh memory backend per test so tests cannot affect
  each other.
- Decide between two ways of giving tests their backend: overriding the storage
  dependency with `app.dependency_overrides`, or injecting settings into
  `create_app()`. Try both, keep one, and record why.
- Make sure the lifespan handler actually runs in your tests. Read the testing docs to
  find out when `TestClient` triggers it.

### 2. Storage contract tests

Write one set of tests that describes how **any** storage backend must behave: create,
get, duplicate create, delete, delete missing, increment, increment missing, health.

Run them through a parametrized fixture that yields a backend. Today it yields only
the memory backend. In lab 05 you will add DynamoDB by adding one parameter, and every
contract test will run against both.

Add a concurrency test: many threads increment the same code; the final count must be
exact.

### 3. API tests

- One test per row in the API table, plus every error code in the spec.
- A test that no endpoint ever returns 422.
- A test that the redirect is exactly 302 and that the client did **not** follow it.
- Table-driven validation tests (`parametrize`) for URLs and codes: valid, too long,
  wrong scheme, missing host, reserved word, bad characters, boundary lengths 3, 4, 32
  and 33.
- A test that `X-Request-ID` is echoed when sent and generated when absent.
- A test that exactly one access log line with the required keys is emitted per
  request, using `caplog`.
- A test that a 500 in `prod` does not leak exception text.

### 4. Config tests

Use `monkeypatch` to test the defaults and every invalid value from lab 02.

### 5. Coverage

Enable branch coverage and set `fail_under = 90`. Read the coverage report and add
tests for missed branches rather than excluding them. If you exclude a line, add a
comment explaining why.

### 6. Linting and formatting

- Configure Ruff in `pyproject.toml`. Start with the default rules, then add at least
  the `I` (isort), `B` (bugbear), `UP` (pyupgrade) and `S` (bandit) rule sets. Read
  what each one checks.
- Fix every finding. If you disable a rule, document why in a comment.

### 7. Makefile

Targets: `install`, `lint`, `format`, `test`, `cov`, `run`, `smoke`, `shellcheck`,
`check` (runs lint, shellcheck and test), and `help` (lists targets with a one-line
description; derive the list from comments in the Makefile instead of hard-coding it).

## Acceptance checks

```bash
make help
make check                           # exit 0
make cov                             # total >= 90%, branch coverage on
ruff format --check .                # no changes needed
pytest -q -m "not integration"       # passes; the marker is registered
pytest -q -p no:cacheprovider tests/test_api.py::<one test name>   # any single test passes on its own
```

Also: delete one line of business logic (for example the reserved-words check). At
least one test must fail. Restore it.

## Break it

1. Make the app fixture `scope="session"`. Which tests start failing, and why?
2. Create `TestClient(app)` without a `with` block. Which tests break, and why?
3. Introduce an unused import and a bare `except:`. Which Ruff rules catch them?
4. Indent a Makefile recipe with spaces instead of a tab. Read the error.
5. Write a test that passes even though the feature is broken (for example, asserting
   only the status code of a 201 but not the body). Then make it fail properly.

## Self-check questions

1. What is the difference between a fixture's scope `function`, `module` and `session`?
2. Why do contract tests reduce the risk of adding the DynamoDB backend?
3. What does branch coverage catch that line coverage does not?
4. Why mark targets as `.PHONY`?
5. What is the difference between a linter and a formatter?
