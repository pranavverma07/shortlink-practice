# Shortlink: a hands-on cloud engineering practice project

You will build, containerize, test, ship and operate a small URL-shortener service,
first on your laptop and then on AWS. The application is deliberately simple so that
your effort goes into the engineering around it: scripting, packaging, CI/CD,
Kubernetes, IAM, infrastructure as code with Terraform and observability.

This repository contains **requirements and pointers to official documentation only**.
There is no solution code. You write every line yourself.

## What you will have at the end

```
 Developer laptop                         GitHub                         AWS
 ───────────────                          ──────                         ───
 Bash tooling (scripts/)                  Actions: lint, test,           ECR (images)
 FastAPI app + pytest                     build, scan                    DynamoDB (links table)
 Docker / Compose + DynamoDB Local   ──►  OIDC role assumption     ──►   EKS (Deployment, HPA,
 kind cluster (Kustomize overlays)        Push to ECR, deploy            Pod Identity, NLB)
 Prometheus (local)                       Terraform fmt/validate/lint    CloudWatch logs/alarms
                                                                         Terraform (S3 remote state)
```

## Lab map

| #  | Lab | Main skills | Cost |
|----|-----|-------------|------|
| 00 | [Setup and workflow](labs/00-setup/README.md) | WSL2, Git, AWS account hygiene, budgets | Free |
| 01 | [Bash tooling](labs/01-bash/README.md) | Bash, getopts, awk, exit codes, ShellCheck | Free |
| 02 | [Python API](labs/02-python-api/README.md) | FastAPI, Pydantic, dependencies, middleware, logging, Uvicorn | Free |
| 03 | [Testing and code quality](labs/03-testing-quality/README.md) | pytest, fixtures, coverage, Ruff, Make | Free |
| 04 | [Docker](labs/04-docker/README.md) | Dockerfile, multi-stage, layer cache, non-root, scanning | Free |
| 05 | [Compose and DynamoDB Local](labs/05-compose-dynamodb/README.md) | Compose, healthchecks, boto3, DynamoDB expressions | Free |
| 06 | [GitHub Actions CI](labs/06-github-actions-ci/README.md) | Workflows, matrix, caching, permissions | Free |
| 07 | [Kubernetes fundamentals](labs/07-kubernetes-basics/README.md) | kind, Pods, Deployments, Services, debugging | Free |
| 08 | [Kubernetes production patterns](labs/08-kubernetes-production/README.md) | ConfigMap/Secret, probes, resources, HPA, security, Kustomize | Free |
| 09 | [AWS foundations with Terraform](labs/09-aws-foundations/README.md) | Terraform state, modules, IAM, ECR, DynamoDB | Low |
| 10 | [Continuous delivery with OIDC](labs/10-github-actions-cd/README.md) | OIDC federation in Terraform, ECR push from CI, environments | Low |
| 11 | [Amazon EKS](labs/11-eks/README.md) | VPC and EKS with Terraform, Pod Identity, access entries, deploy from CI | **Paid** |
| 12 | [Observability and operations](labs/12-observability/README.md) | Prometheus, CloudWatch, Logs Insights, alarms, runbooks | Low/Paid |
| 13 | [Capstone and break-fix](labs/13-capstone/README.md) | Documentation, ADRs, troubleshooting under pressure | Optional |

Do the labs in order. Each one builds on the files you created in the previous one.

## Before you start, read these

1. [docs/HOW-TO-LEARN.md](docs/HOW-TO-LEARN.md): the study method and the rules for using AI.
2. [docs/SPEC.md](docs/SPEC.md): the application specification. Every lab refers to it.
3. [docs/JOURNAL-TEMPLATE.md](docs/JOURNAL-TEMPLATE.md): copy it for each lab and fill it in.

## Repository layout you will build

```
app/                  FastAPI application            (lab 02)
tests/                pytest suite                   (lab 03)
scripts/              Bash tooling                   (lab 01, grows every lab)
Dockerfile            Container image                (lab 04)
compose.yaml          Local stack                    (lab 05)
.github/workflows/    CI and CD                      (labs 06, 10, 11)
k8s/base/             Kubernetes manifests           (labs 07, 08)
k8s/overlays/kind/    Local cluster overlay          (lab 08)
k8s/overlays/eks/     EKS overlay                    (lab 11)
infra/                Terraform configurations       (labs 09 to 12)
journal/              Your notes per lab             (every lab)
docs/                 Spec, architecture, runbook    (provided + lab 13)
labs/                 These instructions
```

When you publish the project as a portfolio piece, you can delete `labs/` or keep it
to show how you learned.

## Progress tracker

Tick a box only when every acceptance check in the lab passes. Then tag the commit,
for example `git tag lab-01-done`.

- [ ] 00 Setup
- [ ] 01 Bash
- [ ] 02 Python API
- [ ] 03 Testing and quality
- [ ] 04 Docker
- [ ] 05 Compose and DynamoDB Local
- [ ] 06 GitHub Actions CI
- [ ] 07 Kubernetes fundamentals
- [ ] 08 Kubernetes production patterns
- [ ] 09 AWS foundations
- [ ] 10 Continuous delivery with OIDC
- [ ] 11 Amazon EKS
- [ ] 12 Observability
- [ ] 13 Capstone
