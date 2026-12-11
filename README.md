# Self-Service Internal Developer Platform

> Golden-path service provisioning with Backstage and GitOps

**Status: Design blueprint — implementation, deployment and test evidence pending.** This repository documents intended architecture and engineering acceptance criteria. No running infrastructure or validated results are claimed.

## Problem and objectives

Create a developer portal that scaffolds a secure, observable service from a template and deploys it without direct Kubernetes access.

## Architecture

![Proposed architecture](docs/architecture.svg)

A developer authenticates to Backstage, chooses an approved template and supplies service metadata. The scaffolder creates a repository using scoped GitHub App credentials. CI builds and tests the service; a reviewed GitOps change causes ApplicationSet reconciliation into an isolated namespace. The catalog displays service ownership, docs and endpoints.

See [architecture notes](docs/architecture.md) and [editable Graphviz source](docs/architecture.dot).

## Technology stack

Backstage, GitHub App/OAuth, Terraform, Kubernetes, Argo CD ApplicationSets, Helm, Kyverno, External Secrets Operator, Grafana and TechDocs.

## Security controls

| Control | Planned implementation |
|---|---|
| Portal | Authenticate developers and enforce authorization server-side through the permissions framework. |
| GitHub | Use least-privilege GitHub App credentials; protect branches and require reviews for production changes. |
| Tenancy | Provision namespaces with ResourceQuota, LimitRange, RBAC and default-deny network policy. |
| Secrets | External Secrets Operator with scoped identity; no template-generated plaintext credentials. |
| Infrastructure | Provision optional database via reviewed Terraform workflow and approved modules; avoid unrestricted shell actions. |

## Delivery roadmap

1. [ ] Deploy Backstage with production-style database and authenticated GitHub integration.
2. [ ] Create one complete FastAPI golden-path template including tests, Dockerfile, CI, Helm and catalog-info.
3. [ ] Configure platform-owned GitOps repository and ApplicationSet generator; require reviewed deployment changes.
4. [ ] Implement namespace policies, resource quotas and external secrets integration.
5. [ ] Add TechDocs, dashboards, service ownership and demonstrate onboarding from portal to reachable endpoint.

## Validation and acceptance criteria

All scenarios below are planned tests, not completed results.

| Scenario | Expected outcome |
|---|---|
| Developer creates service | Repo, catalog entry, CI, namespace and application endpoint appear. |
| Unauthorised template action | Permission denied. |
| Unsafe service manifest | Admission rejected. |
| Namespace quota exceeded | Resource creation rejected. |
| Template update | New services inherit updated secure defaults. |

### Operational targets

Aim for <10 minutes to provision a basic service after prerequisites; record actual elapsed time and manual approvals separately.

## Planned repository layout

```text
.github/workflows/      CI, security checks, releases
applications/           Application or demo service
infrastructure/         Terraform modules and environment configuration
kubernetes/              Helm charts and manifests
gitops/                  Desired-state delivery configuration
security/                Threat model and policies
observability/           Dashboards, SLOs and alerts
tests/                   Integration, security and failure tests
scripts/                 Bootstrap, validation and teardown
docs/                    Architecture, ADRs and runbooks
evidence/                Redacted deployment and test results
```

Only documentation and diagrams are included at this stage. Add implementation directories as work progresses.

## Deployment plan

Use a dedicated sandbox cloud project and billing budget; configure a remote Terraform state backend, short-lived deployment identity and separate staging/production configuration. Validate Terraform plans, apply only to approved environments, then bootstrap GitOps and verify application health. Record actual deployment commands and outputs after implementation. Run destructive tests only on isolated resources; tear down billable resources when the demo ends.

## Trade-offs and limitations

GitHub App installation and repository creation permissions require setup. Start with one golden path before adding languages or managed database provisioning. Separate scaffolding from privileged infrastructure execution.

## Definition of done

- [ ] Repeatable provisioning and working cloud endpoint
- [ ] Automated CI/CD and security controls with negative tests
- [ ] Observability, actionable alerts and operational runbooks
- [ ] Measured failure recovery and redacted evidence
- [ ] Cost estimate, teardown procedure and documented trade-offs
- [ ] Recorded demo with reproducible setup instructions

## References for implementation

- https://backstage.io/docs/features/software-templates/
- https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/
