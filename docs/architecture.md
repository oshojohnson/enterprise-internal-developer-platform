# Architecture and engineering decisions

**Status:** Proposed; subject to validation during implementation.

![Architecture](architecture.svg)

## Component interactions

A developer authenticates to Backstage, chooses an approved template and supplies service metadata. The scaffolder creates a repository using scoped GitHub App credentials. CI builds and tests the service; a reviewed GitOps change causes ApplicationSet reconciliation into an isolated namespace. The catalog displays service ownership, docs and endpoints.

## Components

- **Developer
SSO / GitHub OAuth**
- **Backstage
Catalog + scaffolder + permissions**
- **Golden-path template**
- **GitHub service repo
Code + CI + docs**
- **CI pipeline
Tests + signed build**
- **Platform GitOps repo
Reviewed change**
- **Argo CD
ApplicationSet**
- **Kyverno / RBAC
Quota + network policy**
- **Service namespace
App + Helm**
- **External Secrets
Cloud secret store**
- **Grafana / TechDocs
Service ownership**

## Trust boundaries and controls

| Boundary | Intended control |
|---|---|
| Portal | Authenticate developers and enforce authorization server-side through the permissions framework. |
| GitHub | Use least-privilege GitHub App credentials; protect branches and require reviews for production changes. |
| Tenancy | Provision namespaces with ResourceQuota, LimitRange, RBAC and default-deny network policy. |
| Secrets | External Secrets Operator with scoped identity; no template-generated plaintext credentials. |
| Infrastructure | Provision optional database via reviewed Terraform workflow and approved modules; avoid unrestricted shell actions. |

## Design decisions and constraints

GitHub App installation and repository creation permissions require setup. Start with one golden path before adding languages or managed database provisioning. Separate scaffolding from privileged infrastructure execution.

Use immutable artifact references, environment-scoped credentials and declarative infrastructure. Prefer managed services where practical. Document any lab-only substitutions and their impact on production readiness.

## Verification plan

| Scenario | Expected outcome |
|---|---|
| Developer creates service | Repo, catalog entry, CI, namespace and application endpoint appear. |
| Unauthorised template action | Permission denied. |
| Unsafe service manifest | Admission rejected. |
| Namespace quota exceeded | Resource creation rejected. |
| Template update | New services inherit updated secure defaults. |

Aim for <10 minutes to provision a basic service after prerequisites; record actual elapsed time and manual approvals separately.

## Evidence to collect

Record commit SHA, environment, deployment timestamp, relevant pipeline runs, sanitised screenshots, failure timeline and measured outcomes. Do not commit secrets, private keys, customer data, Terraform state or unredacted logs.

## Diagram maintenance

With Graphviz installed, run from the repository root:

```bash
dot -Tsvg docs/architecture.dot -o docs/architecture.svg
```
