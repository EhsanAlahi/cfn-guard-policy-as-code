# Preventive cloud controls with AWS CloudFormation Guard Hooks

Policy-as-code that **blocks non-compliant CloudFormation deployments before any resource is provisioned**.

This is a public, sanitized rebuild of a production system I designed and shipped (Dec 2025 – Apr 2026). In production it automated **250+ InfoSec audit controls** after a review of **322 requirements** with InfoSec. They became **282 Guard rules in 25 rule packs** covering **92 AWS resource types** across DEV, QA and PROD, mapped to **NIST CSF** and the **CSA Cloud Controls Matrix**. This repo keeps the same architecture and pipeline with a representative subset of rules. It contains no organization names, account IDs or internal rules.

![Solution design brief](docs/images/design-brief.png)

## Requirements analysis

![Requirements by framework, triage outcome and rule-pack coverage](docs/images/requirements-analysis.png)

The 322 requirements were triaged with InfoSec into three groups. Controls that can be enforced at deploy time became Guard rules. Organization-level controls became SCPs and account baselines. Operational controls were assigned to their owning teams.

## Architecture

![Logical architecture and end-to-end control flow](docs/images/solution-architecture.png)

The system has three planes:

- **Delivery plane:** InfoSec requirement → Guard rule in Git (pull request review) → Jenkins validates, packages and publishes the rule bundle.
- **Control plane (per account):** a versioned rule bundle in S3 (SSE-KMS), the hook stack `cfn-guard-hook-<env>`, a least-privilege execution role, and an evaluation log bucket.
- **Enforcement plane:** any stack or change-set operation from a pipeline, the CLI or the console calls the matching hooks at `PRE_PROVISION`. Compliant stacks proceed. Non-compliant ones are rejected, so the calling pipeline fails.

### Hook tiers

| Tier | Mode | Focus |
| --- | --- | --- |
| Security | FAIL | Identity and audit: IAM, KMS, CloudTrail, Config, GuardDuty, WAF |
| Platform | FAIL | Network and compute: VPC, endpoints, ELB, EKS, ECR, ECS, EC2 |
| Service | FAIL | Data and services: S3, RDS/Aurora, DynamoDB, Lambda, API Gateway |
| Advisory | WARN | Operational guidance: SSM, patching, EventBridge |

## CI/CD and blocking flow

![Control-plane pipeline and blocking flow](docs/images/ci-cd-flow.png)

| Branch | Environment | Hook stack |
| --- | --- | --- |
| `DEV` | dev | `cfn-guard-hook-dev` |
| `QA` | qa | `cfn-guard-hook-qa` |
| `master` | prod | `cfn-guard-hook-prd` |

## Repository layout

```
rules/                 # one folder per rule pack (network-vpc, iam, bucket, rds-aurora, ...)
                       # each rule header quotes the requirement it implements
tests/                 # cfn-guard unit tests: one passing and one failing case per rule
hooks/
  guard-hooks.yaml     # 4 tiered AWS::CloudFormation::GuardHook resources + execution role
pipeline/
  Jenkinsfile          # checkout, validate, test, package, publish, deploy, verify and clean up
examples/              # compliant / non-compliant templates for a demo
docs/
  control-mapping.md   # rule -> NIST CSF / CSA CCM control
  images/
```

## Quick start

```bash
# Run the rule unit tests
cfn-guard test --dir rules/ --rules-file-dir tests/

# Check a template against the rules
cfn-guard validate --rules rules/ --data examples/noncompliant-bucket.yaml

# Deploy the hook stack to a sandbox account
aws cloudformation deploy --template-file hooks/guard-hooks.yaml \
  --stack-name cfn-guard-hook-dev --parameter-overrides Env=dev RuleBucket=<your-bucket> \
  --capabilities CAPABILITY_NAMED_IAM
```

Now deploy `examples/noncompliant-bucket.yaml`. CloudFormation rejects it before the bucket exists, and the stack events name the failing rule and the fix.

## Key design decisions

| Decision | Choice | Rationale |
| --- | --- | --- |
| Enforcement engine | Managed `AWS::CloudFormation::GuardHook` | Native and serverless: no Lambda hook handlers to build or patch |
| Topology | 4 tiered hooks, 1 shared rule bundle | Scope and failure mode can be tuned per control category |
| Distribution | Zipped bundle, versioned S3, SSE-KMS | Atomic promotion. Roll back by re-publishing the previous bundle |
| Invocation | `PRE_PROVISION` on STACK, RESOURCE, CHANGE_SET | Violations are caught before provisioning, including change sets |
| Self-protection | `StackFilters` exclude the hook stack | A faulty rule can never block its own fix |
| Exceptions | `guard.SuppressedRules` in template metadata | Suppressions are visible and reviewable in code |

## Security of the control plane

- **Rule changes:** pull request only, into a versioned, KMS-encrypted rule store that hooks can only read.
- **Hook role:** trusted only by the hooks service, with no wildcards in its permissions.
- **Coverage:** account-level hooks also block console and CLI deployments, so skipping the pipeline doesn't bypass the rules.
- **Audit:** every evaluation is saved to a dedicated log bucket.

## Out of scope

Terraform-native policy engines, runtime detection, SIEM and CSPM (cloud security posture management). These complement preventive controls rather than replace them.

## Author

Ehsan Alahi · [linkedin.com/in/ehsan-alahi-bb398b181](https://www.linkedin.com/in/ehsan-alahi-bb398b181/)
