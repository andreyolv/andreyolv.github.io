---
status: poc
environment: non-production
kind: project
---

# Sandboxed Agent Runtime on Kubernetes with Agent Substrate

## Problem
- Untrusted Code: Agents execute code that should not share a kernel with other workloads without isolation.

- Paying for Idle Agents: Agents wait most of the time, and one pod per agent keeps that capacity reserved.

- Credentials Inside the Sandbox: Static keys handed to an agent can be read by the code it runs.

## Solution
- Agent Runtime: Adopted [Agent Substrate](https://github.com/agent-substrate/substrate), which suspends idle actors and resumes them on a small pool of warm gVisor workers.

- GitOps Delivery: Deployed CRDs, certificate controller and control plane with Flux, in dependency order, from the charts of the `kagent-dev/substrate` fork.

- Declarative State and Storage: Actor state lives in PostgreSQL managed by CloudNativePG, and snapshots go to a Cloud Storage bucket created by Crossplane.

- No Static Cloud Keys: Access to the bucket uses Workload Identity.

- Two Agent Platforms: kagent and Google AX are declared on the same runtime, to compare them.

- Accepted Trade-offs: The database is a single instance without backup, and there are no alerts or dashboards yet. NVIDIA OpenShell, which adds per-agent policy, is being followed and not adopted.

## Skills
- AI Engineering

- Platform Engineering

- Kubernetes

- Security

## Tools
- Agent Substrate

- gVisor

- kagent

- Flux

- CloudNativePG

- Crossplane

- External Secrets Operator

## Related
- [LLM and MCP Gateway on Envoy Gateway with Agent Router](agent-router.md)
