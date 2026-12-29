---
status: planned
kind: project
---

# LLM and MCP Gateway on Envoy Gateway with Agent Router

## Problem
- Credentials in Every Client: Agents and applications that call model providers directly each hold their own provider keys.

- No Central Accounting: Token usage and MCP tool calls cannot be measured or audited when every client connects on its own.

- A Second Data Plane: A standalone LLM proxy is one more entry point to expose, secure and observe next to the existing gateway.

## Solution
- Shared Gateway: Added [Agent Router](https://theagentrouter.ai/) (formerly Envoy AI Gateway) to the Envoy Gateway that already serves the cluster, instead of running a separate proxy.

- GitOps Delivery: Installed the CRDs and controller with Flux from OCI charts pinned by tag and digest, with the webhook certificate renewed by cert-manager.

- Observability Ready: Declared the `ServiceMonitor`, the `PodMonitor` and the Grafana dashboards for GenAI and MCP usage.

- Accepted Trade-off: Envoy Gateway and Agent Router upgrades are coupled.

- Current State: Only the platform is declared. It has not run on the cluster yet, and there is no model backend, AI route or MCP route.

## Skills
- AI Engineering

- Platform Engineering

- GitOps

## Tools
- Agent Router

- Envoy Gateway

- Flux

- cert-manager

- Prometheus Operator

- Grafana Operator

## Related
- [Sandboxed Agent Runtime on Kubernetes with Agent Substrate](agent-substrate.md)
