---
status: active
environment: non-production
kind: project
---

# Pull Request Guardrails for Terraform and Kubernetes Changes with GitHub Actions

## Problem
- Review Does Not Scale with AI Agents: When agents open infrastructure pull requests, reading every plan and manifest by hand becomes the bottleneck, and the one destructive line hides among routine changes.

- Valid Is Not Safe: A plan that deletes a database or grants `roles/owner` passes formatting, linting and schema validation.

- Silent Deletion in GitOps: With pruning, removing a file from Git deletes the objects from the cluster, data included, and Kubernetes has no equivalent of `terraform plan` to show it.

## Solution
- Guardrails in Reusable Workflows: Built two composite actions, a plan gate and a manifest gate, called by the centralized Terraform, OpenTofu and Kubernetes workflows, so consumer repositories get them without copying pipeline code.

- Plan Gate: Reads the JSON of the plan with a short `jq` policy and flags destroys or replacements of stateful resources, privileged role grants and public access. Other IAM changes are only reported.

- Manifest Gate: Renders the Flux manifests of the pull request and of its base with flate, including Helm charts, and evaluates the difference with Kyverno CLI policies: stateful or cascading deletions, removed deletion protection, privileged roles and public access. It needs no cluster and no cloud access.

- Narrow Deny List: Only what is hard to undo is a finding that can block. A gate that complains about everything trains people to waive it.

- Explicit Waivers: A pull request label (`allow-destroy`, `allow-iam`) accepts a finding, leaving the decision visible. It is a deliberate step, not an access control.

- Findings on the Pull Request: One comment per gate, updated on each run, plus annotations and the run summary.

- Tested Policies: Each rule is exercised against fixtures in CI.

- Current State: Both gates default to `warn`, and no consumer repository has moved to `block` yet.

- Known Limit: Objects that fail to render offline are not checked. They are listed in the run summary.

## Skills
- DevOps

- Platform Engineering

- Security

- CI/CD

## Tools
- GitHub Actions

- Terraform

- OpenTofu

- Kubernetes

- Flux

- Kyverno

- flate

- jq

## Related
- [Kubernetes Manifest and CRD Validation in CI with flux-schema](flux-schema.md)
- [Reusable GitHub Actions Workflow Templates for Multi-Repository CI/CD Projects](actions-centralization/README.md)
