# Lab 13: Capstone, documentation and break-fix

## Goal

Turn the repository into a portfolio project you can walk an interviewer through, and
prove to yourself that you can diagnose failures without help.

## Read first

| Topic | Documentation | Focus on |
|-------|---------------|----------|
| ADRs | [Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) (Michael Nygard) and [adr.github.io](https://adr.github.io/) | The short ADR format: context, decision, consequences |
| Diagrams | [Creating diagrams on GitHub](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams) and [Mermaid](https://mermaid.js.org/intro/) | Flowcharts and sequence diagrams in Markdown |
| READMEs | [About READMEs](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes) | What GitHub shows and where |
| Review lens | [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/framework.html) | The six pillars, used as a checklist |
| Postmortems | [Postmortem Culture](https://sre.google/sre-book/postmortem-culture/) (Google SRE book) | Blameless format |
| Secret scanning | [gitleaks](https://github.com/gitleaks/gitleaks) | Scanning the full Git history |

## Tasks

### 1. Architecture decision records

Write at least six ADRs in `docs/adr/NNNN-title.md`. Each is under one page. Topics you
have already decided, for example:

- FastAPI and Uvicorn, sync vs async route functions, and the worker count per container
- DynamoDB with on-demand capacity instead of RDS
- Terraform for all AWS infrastructure, split into layers with separate state; Kustomize
  and kubectl (not Terraform) for objects inside the cluster
- Community registry modules for VPC and EKS instead of writing every resource
- OIDC instead of stored access keys; Pod Identity instead of IRSA
- Deploying by digest; build once, promote
- How `BASE_URL` is set on EKS
- No CPU limit (or a CPU limit), with the measurements behind it

### 2. `docs/ARCHITECTURE.md`

- A Mermaid diagram of the runtime architecture on AWS.
- A Mermaid sequence diagram of one redirect request, from the client to DynamoDB.
- A Mermaid diagram of the CI/CD flow, showing where each credential comes from.
- A trust boundaries section: what can call what, with which identity.

### 3. Rewrite the root `README.md`

Replace this lab index with a project README for a reader who has never seen it:

- What it is, in two sentences, and the architecture diagram
- Run locally in three commands (Compose), and on kind in one
- How CI/CD works
- Security decisions, with links to ADRs
- Cost of running it on AWS per hour, and how to tear it down
- What you would do next

Move this lab index to `labs/README.md` if you want to keep it.

### 4. Final hygiene

- Run gitleaks over the full Git history. It must report nothing.
- `make check` passes, CI is green on `main`, and every lab is tagged.
- Run `scripts/eks-down.sh`, destroy the `foundation` layer, and confirm in the Billing
  console that nothing is still running. Only the state bucket and the `ci` layer
  should remain.
- Check that no Terraform state or plan files are committed.

### 5. Break-fix drills

Write `scripts/chaos.sh` for your **kind** cluster. It picks one fault at random from a
list, applies it, and writes the fault's ID to a file you do not open until you
have finished. It also has a `restore` subcommand.

Faults to implement (add your own):

1. ConfigMap points to a table name that does not exist
2. Readiness probe path changed to one that returns 404
3. Service selector changed so it matches no Pods
4. Memory limit set so low the app is OOM-killed under load
5. Image changed to a tag that does not exist
6. A NetworkPolicy that blocks traffic from the app to DynamoDB Local (if your CNI
   enforces policies)
7. DynamoDB Local scaled to zero
8. HPA target changed so it never scales
9. A CPU limit so low that latency becomes very high, but nothing fails

For each drill:

- Start a timer. Diagnose using only `kubectl`, `curl`, your scripts, your runbook and
  the official docs. No AI.
- Write a short blameless postmortem in `journal/drills.md`: symptom, detection, time to
  diagnose, root cause, fix, and what would have detected it sooner.
- Repeat until you can diagnose each fault in under 10 minutes.

### 6. Explain it out loud

Record yourself (or practice with a friend) explaining, in under two minutes each:

1. What happens from `git push` to new Pods serving traffic
2. How a Pod gets AWS credentials, step by step
3. What happens when a node is drained
4. How you would find the cause of a sudden increase in 5xx errors

If you hesitate on any part, go back to the relevant lab's docs.

## Where to go next

Ideas for extending the project once everything above is solid. Each one is a project
of its own; read the official getting-started guide first.

- Run `terraform plan` on pull requests and `apply` after approval from GitHub Actions,
  using separate read-only and write roles. Start with
  [Automate Terraform with GitHub Actions](https://developer.hashicorp.com/terraform/tutorials/automation/github-actions).
- Add automated tests for your Terraform modules with
  [terraform test](https://developer.hashicorp.com/terraform/language/tests).
- Package the manifests as a [Helm](https://helm.sh/docs/) chart.
- Deploy with GitOps using [Argo CD](https://argo-cd.readthedocs.io/en/stable/) or [Flux](https://fluxcd.io/flux/).
- Add a `prod` environment with a manual approval and a separate AWS account.
- Run the same image on [Amazon ECS on AWS Fargate](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html) and compare effort and cost with EKS.
- Add node autoscaling with [Karpenter](https://karpenter.sh/docs/).
