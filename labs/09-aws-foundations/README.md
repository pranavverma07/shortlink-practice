# Lab 09: AWS foundations with Terraform

## Goal

Create the AWS resources the application needs (DynamoDB table, ECR repository,
least-privilege IAM policy and a development role) with Terraform, using remote state
in S3. Push your image to ECR and run the container on your laptop against the real
DynamoDB table using short-lived credentials.

Expected cost: a few cents if you destroy the `foundation` layer at the end of each
session. The state bucket costs almost nothing and can stay.

## Read first

| Topic | Documentation | Focus on |
|-------|---------------|----------|
| Start here | [Get started with Terraform on AWS](https://developer.hashicorp.com/terraform/tutorials/aws-get-started) | The core workflow: `init`, `plan`, `apply`, `destroy` |
| Language | [Terraform language overview](https://developer.hashicorp.com/terraform/language) | Blocks, arguments, expressions |
| Resources | [Resources](https://developer.hashicorp.com/terraform/language/resources) and [Data sources](https://developer.hashicorp.com/terraform/language/data-sources) | Managed vs read-only objects, references between them |
| Values | [Input variables](https://developer.hashicorp.com/terraform/language/values/variables), [Outputs](https://developer.hashicorp.com/terraform/language/values/outputs), [Locals](https://developer.hashicorp.com/terraform/language/values/locals) | Types, validation blocks, `sensitive` |
| Providers | [Provider requirements](https://developer.hashicorp.com/terraform/language/providers/requirements) and [Dependency lock file](https://developer.hashicorp.com/terraform/language/files/dependency-lock) | Version constraints, why the lock file is committed |
| AWS provider | [AWS provider docs](https://registry.terraform.io/providers/hashicorp/aws/latest/docs) | Authentication, `region`, `default_tags` |
| State | [State](https://developer.hashicorp.com/terraform/language/state) and [S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3) | What state contains, locking with `use_lockfile`, bucket permissions |
| Modules | [Modules](https://developer.hashicorp.com/terraform/language/modules) and [Module development](https://developer.hashicorp.com/terraform/language/modules/develop) | Inputs, outputs, when to make a module |
| Lifecycle | [The lifecycle meta-argument](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle) | `prevent_destroy`, `create_before_destroy`, `ignore_changes` |
| Import | [Import existing resources](https://developer.hashicorp.com/terraform/language/import) | `import` blocks, generating config |
| CLI | [terraform plan](https://developer.hashicorp.com/terraform/cli/commands/plan) and [terraform apply](https://developer.hashicorp.com/terraform/cli/commands/apply) | `-out`, applying a saved plan, `-refresh-only` |
| Style | [Style guide](https://developer.hashicorp.com/terraform/language/style) | File layout, naming |
| Linting | [TFLint](https://github.com/terraform-linters/tflint) and [AWS ruleset](https://github.com/terraform-linters/tflint-ruleset-aws) | `.tflint.hcl`, enabling the AWS plugin |
| Misconfig scanning | [Trivy misconfiguration scanning](https://trivy.dev/docs/latest/guide/scanner/misconfiguration/) | `trivy config` on Terraform code |
| Resource docs | [aws_dynamodb_table](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/dynamodb_table), [aws_ecr_repository](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ecr_repository), [aws_ecr_lifecycle_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ecr_lifecycle_policy), [aws_iam_policy_document](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document), [aws_iam_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_policy), [aws_iam_role](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role), [aws_s3_bucket](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket) | Arguments and attributes you need |
| IAM policies | [Policies and permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html) | Identity-based vs resource-based, managed vs inline |
| Evaluation | [Policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html) | Explicit deny, implicit deny, allow |
| Roles | [IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html) and [Use an IAM role in the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-role.html) | Trust policy vs permissions policy, `source_profile` |
| Actions and ARNs | [Service Authorization Reference: DynamoDB](https://docs.aws.amazon.com/service-authorization/latest/reference/list_dynamodb.html) | Exact action names and resource ARN formats |
| Validation | [IAM Access Analyzer policy validation](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-policy-validation.html) | Running it from the CLI |
| ECR | [Private repositories](https://docs.aws.amazon.com/AmazonECR/latest/userguide/Repositories.html), [Registry authentication](https://docs.aws.amazon.com/AmazonECR/latest/userguide/registry_auth.html), [Tag mutability](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-tag-mutability.html), [Lifecycle policies](https://docs.aws.amazon.com/AmazonECR/latest/userguide/LifecyclePolicies.html), [Image scanning](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-scanning.html) | Logging Docker in, immutable tags, expiring old images, scan on push |
| DynamoDB backups | [Point-in-time recovery](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Point-in-time-recovery.html) | What it protects against |
| Credentials | [aws configure export-credentials](https://docs.aws.amazon.com/cli/latest/reference/configure/export-credentials.html) | Exporting short-lived credentials as env vars |
| CloudTrail | [View CloudTrail events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html) | Event history, finding `AssumeRole` |
| Tagging | [Tagging best practices](https://docs.aws.amazon.com/whitepapers/latest/tagging-best-practices/tagging-best-practices.html) | A small, consistent tag set |

## Layout

You will split infrastructure into **layers**, each with its own state, so that
destroying one (the EKS cluster, every evening) never risks another (the table).

```
infra/
  bootstrap/              S3 bucket for remote state. Local state. Applied once.
  modules/foundation/     Reusable module: table, ECR, app policy, dev role
  live/dev/foundation/    Root module: S3 backend, provider, calls modules/foundation
  live/dev/ci/            Lab 10: GitHub OIDC and CI roles
  live/dev/eks/           Lab 11: VPC, EKS, Pod Identity; lab 12 adds monitoring
```

## Tasks

### 1. `infra/bootstrap/`

- An S3 bucket for Terraform state: versioning on, default encryption, all public
  access blocked, and a bucket policy that denies non-TLS requests.
- Pin the Terraform version (state locking with `use_lockfile` needs a recent one;
  find the minimum) and the AWS provider version. Commit `.terraform.lock.hcl`.
- This layer uses local state. Decide what to do with that local state file and
  record it in your journal (this is the "chicken and egg" problem of remote state).

### 2. `infra/modules/foundation/`

Inputs: `env_name`, `dev_principal_arn`, and anything else you need, each with a type,
a description and a `validation` block where it makes sense. Resources:

- **DynamoDB table** matching the spec: partition key `code`, on-demand,
  point-in-time recovery on, server-side encryption (find out what the default is).
- **Deletion protection** for the table that you can switch off for dev teardown. Find
  out why `prevent_destroy` cannot be controlled by a variable, and what to use instead.
- **ECR repository**: immutable tags, scan on push, and a lifecycle policy that keeps
  only the 10 most recent images. `terraform destroy` must work even when the
  repository contains images.
- **IAM policy** `shortlink-<env>-app`, written with the `aws_iam_policy_document` data
  source: only the DynamoDB actions the app uses, only on this table's ARN. Work out
  the exact list from your code and the Service Authorization Reference. No `*`
  resources.
- **IAM role** `shortlink-<env>-local-dev`: assumable only by `dev_principal_arn`, with
  the policy attached and a maximum session duration of 1 hour.
- **Outputs**: table name, table ARN, repository URL, policy ARN, role ARN.

### 3. `infra/live/dev/foundation/`

- An S3 backend pointing to the bootstrap bucket, with locking enabled and a key that
  identifies the layer.
- The AWS provider with your region and `default_tags` (project, environment, owner,
  managed-by).
- A call to the foundation module, and outputs that re-export the module's outputs.

### 4. Workflow script: `scripts/tf.sh`

`scripts/tf.sh <layer path> <command>` where command is:

- `check`: `fmt -check -recursive`, `validate`, TFLint and `trivy config`
- `plan`: `init`, then `plan` saved to a file
- `apply`: applies **only** a saved plan file, and refuses if none exists
- `output`: prints outputs as `KEY=VALUE`
- `destroy`: asks for confirmation by typing the layer name

Add a `terraform` step to the CI `lint` job that runs `check` for every layer (no AWS
credentials needed; find out which `init` flag makes this possible).

### 5. Push the image

`scripts/push-image.sh`:

- Reads the repository URL from `scripts/tf.sh infra/live/dev/foundation output`.
- Logs Docker in to ECR without putting the password on the command line.
- Tags the image with the Git short SHA and pushes it.
- Waits for the scan to complete and prints the count of findings by severity.
- Pushing the same tag twice must fail because tags are immutable. Make the script
  detect this and print a clear message.

### 6. Run locally against real DynamoDB

- Add a CLI profile that assumes the `local-dev` role using your SSO profile as source.
- Export that profile's short-lived credentials into the container's environment
  (without writing them to a file), and run the container with
  `STORAGE_BACKEND=dynamodb` and the real table name. No `DYNAMODB_ENDPOINT_URL`.
- Run the smoke test against it.

### 7. Prove least privilege

With the `local-dev` profile, try each of these with the AWS CLI. All must be denied:
`dynamodb scan`, `dynamodb list-tables`, `dynamodb delete-table`, and `put-item` on a
different table you create by hand. Record each error message.

Also validate the policy JSON with IAM Access Analyzer from the CLI. Get the JSON from
Terraform rather than retyping it.

### 8. Audit

Find the `AssumeRole` event for your `local-dev` session in CloudTrail event history.
Note which identity assumed the role and from which source IP.

### 9. Drift and import

1. Change the table's tags by hand in the console. Run `plan`, then `plan
   -refresh-only`, and explain the difference in output. Fix the drift with `apply`.
2. Create an SNS topic by hand in the console. Bring it under Terraform with an
   `import` block, run `plan` until it shows no changes, then destroy it through
   Terraform.

## Acceptance checks

```bash
scripts/tf.sh infra/live/dev/foundation check         # fmt, validate, tflint clean; every trivy finding fixed or
                                                      # accepted with a reason in the journal
scripts/tf.sh infra/live/dev/foundation plan          # saved plan, nothing applied
scripts/tf.sh infra/live/dev/foundation apply
scripts/tf.sh infra/live/dev/foundation plan          # "No changes."
scripts/tf.sh infra/live/dev/foundation output        # 5 KEY=VALUE lines
aws s3 ls s3://<state bucket>/ --recursive            # state object for the layer exists

scripts/push-image.sh                                 # pushed, scan summary printed
scripts/push-image.sh                                 # second run: clear "tag exists" message
aws ecr describe-images --repository-name <repo> --query 'imageDetails[].imageTags'

# run container with the local-dev role's credentials, then:
scripts/smoke-test.sh                                 # all PASS against real DynamoDB
aws dynamodb get-item --table-name <table> --key '{"code":{"S":"<a code>"}}' --profile <your SSO profile>

aws dynamodb scan --table-name <table> --profile shortlink-local-dev   # AccessDenied
aws dynamodb describe-continuous-backups --table-name <table>          # PITR ENABLED

scripts/tf.sh infra/live/dev/foundation destroy       # with deletion protection off for dev
```

Also run two `plan` commands on the same layer at the same time from two terminals.
One must wait for or fail on the state lock. Record the message.

Leave the foundation layer destroyed between sessions. Recreating it takes about a
minute.

## Break it

1. Remove `UpdateItem` from the policy and apply. What does the app return on a
   redirect, and what does its log say?
2. Rename the table's partition key in the module and run `plan`. What does Terraform
   say it will do to the table? Do not apply it.
3. Add `"*"` as a resource in the policy document and run Access Analyzer and Trivy.
   What do they report?
4. Delete `.terraform/` and run `plan`. Then delete `.terraform.lock.hcl` and run
   `init`. What changed, and why does the lock file matter in CI?
5. Try to assume the `local-dev` role with a different principal.

## Self-check questions

1. What does Terraform state contain, why can it hold secrets, and how does that shape
   who may read the state bucket?
2. What is the difference between a role's trust policy and its permissions policy?
3. Does the app's policy need `DescribeTable`? Which of your code paths uses it?
4. What does `-/+` mean in a plan, and how would you protect production data from it?
5. Why split infrastructure into layers with separate state? What is the cost of doing
   so?
6. Where do the credentials used by the container come from, how long do they last,
   and what happens when they expire?
7. Why are immutable image tags useful for deployments?
