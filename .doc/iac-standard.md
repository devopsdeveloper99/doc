Step-by-step plan


1) Baseline & inventory (1–2 days)
Build a quick dependency map: which stacks create VPCs, IAM, data stores, compute, etc.

Capture current pain points (state files, secrets, flaky applies, long review cycles).

Record versions (Terraform, providers), state backends, and drift hot spots.

Outcome: a one-pager that says “today vs target.”



2) Decide repo roles (keep 6, but give each a clear job)


Use this 6-repo model—clean, scalable, and easy to explain:

iac-foundation

Organization, accounts, Guardrails, baseline IAM, KMS, logging buckets.

iac-network-security

VPCs, subnets, TGWs, SGs, NACLs, WAF, shared DNS/ACM.

iac-platform

Shared compute & developer platforms (EKS/ECS, Lambda frameworks, CI roles, artifact stores, ALBs/Ingress controllers, Observability stack).

iac-data

RDS/Aurora, ElastiCache, OpenSearch, MSK/Kafka, S3 data buckets, backups.

iac-live

“Live” environment stacks per app—only composes approved modules from modules repo (below). Devs mainly touch this one.

iac-modules

Versioned reusable Terraform modules (vpc, eks, alb, rds, s3-static-site, iam-role, kms-key, cloudfront, sns, sqs…). This is your internal catalog.



Optional (if you can add a 7th later): iac-policies-pipelines (policy-as-code, shared CI templates). If not, keep policies in each repo’s /policy folder and CI as local workflows.


3) Standardize layout & environments
Environments first, then regions, then layers. In iac-live:

envs/
  dev/us-east-1/{network,platform,data,apps}/...
  stage/us-east-1/{...}
  prod/us-east-1/{...}


Use Terragrunt (recommended) or a lightweight wrapper to DRY backend, provider, and common variables.

One state file per stack (small blast radius). Remote backend: S3 + DynamoDB lock, encryption on, bucket access limited by IAM.



4) Naming, tagging, and conventions (write it down once)
Naming: <org>-<env>-<app>-<component>-<seq> (e.g., acme-prod-payments-rds-01).

Mandatory tags (enforced by policy):

Owner, CostCenter, Environment, Application, DataSensitivity, Compliance, TTL (for ephemeral), BusinessUnit.

Provider pinning and Terraform version constraints in all modules.

Module inputs use consistent names: name, env, tags, vpc_id, subnet_ids, etc.



5) Harden state & secrets
Backend per account with SSE-KMS.

No secrets in tfvars. Use AWS Secrets Manager / SSM Parameter Store. For rare encrypted tfvars, store as *.sops.yaml using SOPS + KMS.

CI/CD uses OIDC to assume roles (no long-lived keys).



6) Turn modules into a proper internal catalog
Extract repeated code into iac-modules. Each module has:

README.md with inputs/outputs and example.

versions.tf, variables.tf with validation (validation {}), outputs.tf.

SemVer releases (v1.2.3), changelog, and upgrade notes.

terratest (Go) for critical modules (VPC, RDS, EKS, ALB).

Add examples/ in each module showing a minimal app stack.



7) CI/CD pipelines (fast feedback, safe applies)


For every repo:

On PR: terraform fmt → tflint → terraform validate → checkov/tfsec → infracost (comment on PR) → terraform plan (upload planfile as artifact).

On merge to main (protected): require approvals → apply with environment-scoped runner/role → post apply summary (outputs + links).

Nightly drift detection (plan -detailed-exitcode) → Slack/Teams ping if drift.

Path filters so only touched stacks run.



Tooling set (all open-source): pre-commit (fmt, tflint, terraform-docs, checkov/tfsec), tflint custom rules, Conftest/OPA for org policies, infracost for budgets.


8) Policy-as-Code guardrails
OPA/Conftest rules checked in repo:

Require mandatory tags.

Deny public S3 unless exception label.

Block 0.0.0.0/0 on SGs unless allow_public=true.

Enforce KMS encryption on EBS/S3/RDS.

Enforce instance families/types by env; max size in non-prod.

If you use Terraform Cloud/Enterprise, mirror these as Sentinel.



9) Developer experience (make it easy for full-stack devs)
In iac-live, provide service blueprints (cookiecutter or templates):

blueprints/webapp-ecs/

blueprints/webapp-eks/

blueprints/serverless-lambda/

Each blueprint references approved modules and exposes clean variables (domain_name, container_image, cpu/mem, db_required, queue_required, etc.).

Scaffold CLI (a tiny script or cookiecutter):

./scripts/new-service --env dev --type serverless --name payments-api → creates folder, backend config, and example tfvars.

Makefile/Taskfile at repo root:

make bootstrap (installs toolchain via asdf/tfswitch)

make init/plan/apply/destroy

make docs (runs terraform-docs)

Short README Quickstart with 5 commands to deploy a sample.

Preview environments (optional but loved by devs): label a PR with preview → create an isolated stack (TTL tag) and destroy on merge/close.



10) Git & reviews
Trunk-based with short-lived branches, protected main.

CODEOWNERS by folder (network team owns /envs/*/*/network, platform team owns /platform, etc.).

PR template checklist:

☐ Linked ticket

☐ plan output attached

☐ Infracost under threshold

☐ New resources tagged & encrypted

☐ Module version bump documented

Enforce conventional commits for clean changelogs.



11) Observability for IaC
Pipe CI logs to a central place (e.g., CloudWatch Logs / ELK).

After apply, push a resource inventory (via terraform state list + aws resourcegroupstaggingapi) to S3 for auditing.

Track apply duration, failure rate, drift events, cost deltas.



12) Migration plan (minimize blast radius)
Stand up S3/DDB backend & OIDC roles.

Extract and publish core modules (v1.0.0).

Migrate non-prod stacks in iac-live to modules + new backend (use terraform state mv/import).

Enable CI gates & pre-commit hooks.

Migrate prod stack by stack (maintenance window if needed).

Turn on nightly drift + cost checks.

Archive legacy folders; keep read-only for 30–60 days.



13) Security and IAM
Least-privilege roles per repo (read-only for plan, broader for apply).

Cross-account via sts:AssumeRole with OIDC (no static keys in CI).

Validate IAM diffs in PR (e.g., flag wildcard actions via tflint/custom rules).

Rotate KMS keys and enforce key policies owned by security.



14) Cost control
Infracost budgets per env (e.g., dev ≤ $X per month).

Policy: block certain instance families in dev, force spot where appropriate.

Require TTL tag for ephemeral stacks; nightly reaper deletes expired.



15) Docs people actually read
/docs in each repo:

standards.md (naming, tagging, versions, approvals)

how-to-add-a-service.md (copy/paste steps)

troubleshooting.md (state lock stuck, provider auth, etc.)

ADRs for major choices (Terragrunt, OIDC, module versioning).

Example skeletons you can copy


Repo tree (iac-live)

iac-live/
  Makefile
  README.md
  terragrunt.hcl
  envs/
    dev/us-east-1/network/terragrunt.hcl
    dev/us-east-1/platform/terragrunt.hcl
    dev/us-east-1/apps/payments-api/terragrunt.hcl
    stage/us-east-1/...
    prod/us-east-1/...
  policy/
    opa/deny_public_s3.rego
    opa/require_tags.rego
pre-commit (at repo root)

repos:
- repo: https://github.com/antonbabenko/pre-commit-terraform
  rev: v1.92.0
  hooks:
    - id: terraform_fmt
    - id: terraform_validate
    - id: terraform_tflint
    - id: terraform_tfsec
    - id: terraform_docs
Terragrunt backend.hcl (shared)

remote_state {
  backend = "s3"
  config = {
    bucket         = "acme-terraform-state"
    key            = "${path_relative_to_include()}/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "acme-terraform-locks"
  }
}
OPA tag policy sketch

package terraform.tags

deny[msg] {
  input.resource_type == "aws_*"
  not input.tags["Owner"]
  msg = sprintf("Missing required tag: Owner on %s", [input.name])
}
What full-stack devs will feel
“I can scaffold a service from a template and deploy to dev in minutes.”

PRs show a plan, security check, and cost—no surprises.

Clear ownership and fast reviews.

Preview stacks for testing, auto-cleaned.
