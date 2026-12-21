# Lab 06: GitHub Actions CI

## Goal

A CI pipeline that runs on every pull request and on pushes to `main`: lint, unit
tests on more than one Python version, integration tests against DynamoDB Local, an
image build with caching, a vulnerability scan and a container smoke test. Merging to
`main` is blocked unless it passes.

## Read first

| Topic | Documentation | Focus on |
|-------|---------------|----------|
| Concepts | [Understanding GitHub Actions](https://docs.github.com/en/actions/get-started/understand-github-actions) | Workflows, events, jobs, steps, runners |
| Syntax | [Workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax) | `on`, `jobs`, `needs`, `if`, `permissions`, `concurrency`, `services`, `strategy` |
| Events | [Events that trigger workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows) | `pull_request`, `push`, `workflow_dispatch` |
| Contexts | [Contexts reference](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts) | `github`, `matrix`, `needs`, `steps` |
| Expressions | [Expressions](https://docs.github.com/en/actions/reference/workflows-and-actions/expressions) | Status functions, `success()`, `always()` |
| Matrix | [Running variations of jobs](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/run-job-variations) | `matrix`, `fail-fast` |
| Caching | [Dependency caching](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching) | Cache keys; also the `cache` input of [actions/setup-python](https://github.com/actions/setup-python) |
| Service containers | [About service containers](https://docs.github.com/en/actions/tutorials/use-containerized-services/use-docker-service-containers) | Ports and networking when the job runs on the runner |
| Artifacts | [Storing workflow data as artifacts](https://docs.github.com/en/actions/tutorials/store-and-share-data) | `actions/upload-artifact` |
| Workflow commands | [Workflow commands](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-commands) | `GITHUB_OUTPUT`, `GITHUB_STEP_SUMMARY`, annotations |
| Token permissions | [GITHUB_TOKEN](https://docs.github.com/en/actions/concepts/security/github_token) | Least-privilege `permissions` |
| Hardening | [Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use) | Pinning actions to SHAs, script injection via untrusted input |
| Docker in CI | [Docker Build GitHub Actions](https://docs.docker.com/build/ci/github-actions/) and [GitHub Actions cache backend](https://docs.docker.com/build/cache/backends/gha/) | `setup-buildx-action`, `build-push-action`, `cache-from`/`cache-to`, `load: true` |
| Rulesets | [About rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets) | Requiring status checks before merging |
| Dependabot | [Keeping your actions up to date](https://docs.github.com/en/code-security/how-tos/secure-your-supply-chain/secure-your-dependencies/auto-update-actions) | `.github/dependabot.yml` |
| Linting workflows | [actionlint](https://github.com/rhysd/actionlint) | Running it locally |

If a GitHub docs link has moved, search the [GitHub Actions docs](https://docs.github.com/en/actions)
for the page title.

## Tasks

### 1. Workflow skeleton: `.github/workflows/ci.yml`

- Triggers: pull requests targeting `main`, pushes to `main`, and manual runs.
- Top-level `permissions` set to the minimum (read repository contents only). Grant
  more per job only if a job needs it.
- A `concurrency` group so that a new push to the same branch cancels the previous
  run, but runs on `main` are never cancelled.
- Every step that does real work calls a `make` target, so CI and your laptop run the
  same commands.

### 2. Jobs

| Job | Needs | Does |
|-----|-------|------|
| `lint` | none | Ruff lint and format check, ShellCheck, hadolint, actionlint |
| `unit` | none | Matrix over two Python versions; pip cache; coverage with `fail_under`; uploads the coverage report as an artifact; writes the total coverage to the job summary |
| `integration` | none | DynamoDB Local as a **service container**; runs the integration tests |
| `image` | `lint`, `unit`, `integration` | Buildx with the GitHub Actions cache; loads the image into the runner; runs it; runs `scripts/smoke-test.sh` against it; scans it and fails on CRITICAL |

### 3. Supply chain hygiene

- Pin every third-party action to a full commit SHA, with the version in a comment.
- Add `.github/dependabot.yml` for `github-actions` and `pip` updates, weekly.

### 4. Protect `main`

Create a ruleset (or branch protection rule) on `main` that requires a pull request
and requires all four jobs to pass. Disallow force pushes.

### 5. Make failures easy to read

When the smoke test fails in CI, the job log must show the container logs. Use a step
that runs only on failure.

## Acceptance checks

1. Open a pull request. All four jobs run and pass. The checks are marked **Required**.
2. Download the coverage artifact from the run page. The job summary shows the total.
3. Re-run the workflow. Compare the duration of the pip install and image build steps
   with the first run, and record both numbers in your journal.
4. Push two commits to the PR branch within a few seconds. The first run is cancelled.
5. Push a commit that breaks one test. The PR cannot be merged. Revert it.
6. Push a commit that makes the container fail its smoke test (for example, a wrong
   port). The failure log includes the container's logs.
7. Locally: `actionlint` reports nothing.
8. Optional, with GitHub CLI: `gh run list`, `gh run view <id> --log-failed`.

## Break it

1. Remove the `ports` mapping from the DynamoDB service container. What endpoint do
   the tests need to use instead, if any? Read the service containers page again.
2. Set `fail-fast: true` on the matrix and break a test on only one Python version.
3. Remove `load: true` from the build step and try to run the image in the next step.
4. Add a step that echoes `${{ github.event.pull_request.title }}` inside `run:`. Read
   the script injection section of the hardening guide and explain the risk. Then
   fix it by passing the value through an environment variable.

## Self-check questions

1. What is the difference between `needs` and putting steps in the same job?
2. Why pin actions to a commit SHA instead of a tag like `v4`?
3. What permissions does `GITHUB_TOKEN` have if you do not set `permissions`, and
   where is that default configured?
4. How does a cache key with a hash of a lock file decide when the cache is reused?
5. Why does a pull request from a fork not get access to repository secrets?
