# Lab 00: Setup and workflow

## Goal

A Linux working environment on your Windows machine, a Git repository for this
project, and an AWS account that is safe to experiment in.

## Read first

| Topic | Official documentation | Focus on |
|-------|------------------------|----------|
| WSL2 | [Install WSL](https://learn.microsoft.com/en-us/windows/wsl/install) | Installing Ubuntu, checking that you are on WSL 2 |
| WSL file systems | [Working across file systems](https://learn.microsoft.com/en-us/windows/wsl/filesystems) | Why you should keep the project inside the Linux file system |
| Docker | [Docker Desktop WSL 2 backend](https://docs.docker.com/desktop/features/wsl/) | Enabling integration with your Ubuntu distro |
| Git | [Pro Git book, chapters 1 to 3](https://git-scm.com/book/en/v2) | Staging area, branching, merging |
| Line endings | [gitattributes](https://git-scm.com/docs/gitattributes) | The `text` and `eol` attributes |
| Python venv | [venv module](https://docs.python.org/3/library/venv.html) | Creating and activating a virtual environment |
| AWS root user | [Root user best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-best-practices.html) | MFA, never using root for daily work |
| IAM Identity Center | [Configure the AWS CLI with IAM Identity Center](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html) | `aws configure sso`, profiles, `aws sso login` |
| Budgets | [Creating a budget](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-create.html) | A monthly cost budget with an email alert |

## Tasks

### 1. Linux environment

1. Install WSL 2 with Ubuntu. Do every remaining lab **inside Ubuntu**, not in
   PowerShell. Bash scripts, file permissions and Docker builds behave differently on
   the Windows file system.
2. Create the project under your Linux home directory, for example
   `~/code/shortlink`, and copy this `labs/` and `docs/` folder into it.
3. Install, using each tool's official install page:
   - Docker (Desktop with WSL integration, or Docker Engine inside Ubuntu)
   - Python 3.12 or newer, with `venv`
   - AWS CLI v2: [install guide](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
   - kubectl: [install guide](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/)
   - kind: [quick start](https://kind.sigs.k8s.io/docs/user/quick-start/#installation)
   - jq: [jq manual](https://jqlang.org/manual/)
   - ShellCheck: [project page](https://github.com/koalaman/shellcheck#installing)
   - Terraform: [install guide](https://developer.hashicorp.com/terraform/install)
   - TFLint: [project page](https://github.com/terraform-linters/tflint#installation)
   - GitHub CLI (optional): [manual](https://cli.github.com/manual/)

### 2. Git repository

1. `git init`, set your name and email, and set the default branch to `main`.
2. Write a `.gitignore` for Python, virtual environments, editor files, `.env` files,
   kubeconfig files and Terraform working files (`.terraform/`, state files, plan
   files). Find out from the Terraform docs which Terraform file you **must** commit.
   Write the `.gitignore` yourself; do not download a template.
3. Write a `.gitattributes` that forces LF line endings for `*.sh`, `*.py`, `*.yaml`,
   `*.yml`, `*.tf` and `Dockerfile`. Find out from the gitattributes docs why this matters
   for a repository that might be cloned on Windows.
4. Create an empty GitHub repository and push to it.
5. From now on, do each lab on a branch (`lab-01`, `lab-02`, ...) and merge it into
   `main` through a pull request, even though you are the only reviewer.

### 3. AWS account

1. Confirm the root user has MFA and has no access keys.
2. Set up IAM Identity Center with a user for yourself and a permission set. For
   learning, `AdministratorAccess` is acceptable on a personal account; you will
   write least-privilege policies for the application itself in lab 09.
3. Configure a named CLI profile with `aws configure sso`. Do not create long-lived
   access keys.
4. Create a monthly cost budget (for example USD 20) with an email alert at 50% and
   100% of actual spend.
5. Pick one region and use it for every lab. Write it in your journal.

## Acceptance checks

Run these inside Ubuntu. All must succeed.

```bash
uname -r                             # contains "microsoft" and you are in WSL 2
docker run --rm hello-world
python3 --version                    # 3.12 or newer
aws --version                        # aws-cli/2.x
aws sts get-caller-identity --profile <your-profile>   # shows your SSO role, not root
kubectl version --client
kind version
terraform version
tflint --version
shellcheck --version
jq --version
git log --oneline                    # at least one commit
git check-attr eol -- scripts/x.sh   # shows "eol: lf"
```

Also confirm in the AWS console that the budget exists.

## Self-check questions

1. What is the difference between WSL 1 and WSL 2, and why does it matter for Docker?
2. What does `git add -p` do, and when would you use it?
3. Why are long-lived IAM access keys a risk, and what replaces them when you use
   IAM Identity Center?
4. Where does the AWS CLI store your SSO token and profile configuration?
