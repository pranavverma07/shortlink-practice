# Lab 10: Continuous delivery to ECR with OIDC

## Goal

Every merge to `main` builds the image once, pushes it to ECR and publishes its
digest, with no AWS access keys stored anywhere. GitHub Actions gets short-lived AWS
credentials through OpenID Connect, and the IAM trust policy allows only your
repository's `main` branch and `dev` environment.

## Read first

| Topic | Documentation | Focus on |
|-------|---------------|----------|
| OIDC concept | [OpenID Connect in GitHub Actions](https://docs.github.com/en/actions/concepts/security/openid-connect) | How the token exchange works |
| OIDC with AWS | [Configuring OIDC in AWS](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws) | Trust policy conditions, `id-token: write` |
| OIDC claims | [OIDC reference](https://docs.github.com/en/actions/reference/security/oidc) | The `sub` claim format for branches, environments and pull requests |
| IAM OIDC providers | [Create an OIDC identity provider in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_oidc.html) | One provider per URL per account |
| Terraform resources | [aws_iam_openid_connect_provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_openid_connect_provider) (resource and data source), [aws_iam_role](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role), [aws_iam_policy_document](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | `condition` blocks in a trust policy document |
| Reading other layers | [terraform_remote_state](https://developer.hashicorp.com/terraform/language/state/remote-state-data) | Reading outputs of the foundation layer, and the alternatives the page recommends |
| Terraform in CI | [hashicorp/setup-terraform](https://github.com/hashicorp/setup-terraform) | Installing a pinned Terraform version in a workflow |
| AWS credentials action | [aws-actions/configure-aws-credentials](https://github.com/aws-actions/configure-aws-credentials) | `role-to-assume`, `aws-region`, session duration |
| ECR login action | [aws-actions/amazon-ecr-login](https://github.com/aws-actions/amazon-ecr-login) | Outputs |
| ECR push permissions | [ECR identity-based policy examples](https://docs.aws.amazon.com/AmazonECR/latest/userguide/security_iam_id-based-policy-examples.html) | The minimum actions to push to one repository; which action needs `*` |
| Tags | [docker/metadata-action](https://github.com/docker/metadata-action) | Generating tags and OCI labels from Git |
| Reusable workflows | [Reuse workflows](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows) | `workflow_call`, inputs, outputs, passing secrets |
| Environments | [Managing environments](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments) | Environment variables, protection rules, deployment branches |
| Variables | [Store information in variables](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-variables) | `vars` context vs `secrets` context |

## Tasks

### 1. `infra/live/dev/ci/`

A separate Terraform layer with its own state (it has a different lifecycle from the
app's resources and is **not** destroyed between sessions), containing:

- The GitHub OIDC provider. If your account already has one, look it up with the data
  source instead of creating a second one. Make this switchable with a variable.
- A role `shortlink-<env>-github-publish` whose trust policy:
  - accepts only tokens with audience `sts.amazonaws.com`
  - accepts only your repository, and only the `sub` values for the `dev` environment
    (decide whether to also allow `refs/heads/main`, and record why)
  - uses `StringEquals` where possible; if you use `StringLike`, justify every wildcard
- Permissions: push to **your** repository only, plus the one ECR action that cannot
  be scoped to a repository. Nothing else.
- Output the role ARN.

Get the repository ARN from the foundation layer with `terraform_remote_state`, with a
data source that looks up the repository by name, or as an input variable. Note that
the foundation layer is destroyed between sessions; choose the option that still lets
you plan this layer when the repository does not exist, and record why.

### 2. GitHub configuration

- Create a `dev` environment that only `main` can deploy to.
- Store the role ARN, region and ECR repository name as **environment variables**, not
  secrets. Explain in the journal why they do not need to be secret.

### 3. Reuse CI

Convert `ci.yml` so it can also be called by another workflow (`workflow_call`),
without breaking its own triggers.

### 4. `.github/workflows/release.yml`

- Trigger: push to `main`, and manual runs.
- Job 1 calls the CI workflow.
- Job 2 `publish` (needs job 1, environment `dev`):
  - `id-token: write` and `contents: read` only
  - assumes the role with OIDC
  - builds the image with the Git SHA tag and OCI labels, pushes to ECR, using the
    GitHub Actions build cache
  - exposes the **image digest** as a job output
  - writes the full image reference (`<uri>@sha256:...`) to the job summary
- Job 3 `verify` (needs `publish`): assumes the role, waits for the ECR scan and fails
  on CRITICAL findings.

## Acceptance checks

1. Merge a PR to `main`. The release workflow runs CI, publishes and verifies.
2. `aws ecr describe-images --repository-name <repo>` shows a tag equal to the merge
   commit's short SHA, and its digest matches the job summary.
3. Search the repository's settings and the workflow files: no AWS access keys exist.
4. CloudTrail event history shows an `AssumeRoleWithWebIdentity` event. Its request
   details include your repository in the subject.
5. On a feature branch, add a temporary workflow that tries to assume the role without
   the `dev` environment. It must fail with an access denied error. Delete the branch.
6. Re-running the release for the same commit fails cleanly because the tag is
   immutable, or skips the push. Decide which behavior you want and implement it.
7. `actionlint` and `scripts/tf.sh infra/live/dev/ci check` are clean, and the CI
   `lint` job checks this layer too.
8. With the foundation layer destroyed, the release workflow's `publish` job fails with
   a clear message saying the repository does not exist, not a cryptic Docker error.

## Break it

1. Remove `id-token: write` from the publish job. Read the error from the credentials
   action.
2. Change the trust policy `sub` condition to `repo:<owner>/<repo>:*`. Which workflows
   could now assume the role? Include pull requests in your answer. Revert.
3. Remove `ecr:GetAuthorizationToken` from the role. Which step fails?
4. Pass the role ARN through `secrets` instead of `vars` and look at how it appears in
   the logs.

## Self-check questions

1. Walk through the OIDC exchange: who issues the token, who validates it, and what
   AWS returns.
2. Why is a `sub` condition essential, and what could happen without it?
3. Why push by digest and deploy by digest rather than by tag?
4. What is the difference between a GitHub environment variable, a repository
   variable and a secret?
5. Why build the image once and promote it, instead of rebuilding per environment?
