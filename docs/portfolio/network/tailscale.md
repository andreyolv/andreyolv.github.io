---
status: active
environment: production
kind: project
---

# Private Access to Kubernetes Services with the Tailscale Operator

## Problem
- Private-Only Services: Internal tools are served by a gateway with a private IP and an internal DNS domain, so a laptop outside the VPC cannot reach them.

- Cost and Effort of a Cloud VPN: A managed VPN bills gateway and tunnel hours, needs a peer to terminate it and does not give per-user access by itself.

- A VM to Maintain: A subnet router on a virtual machine is one more operating system to patch, a single instance and an authentication key to rotate by hand.

- Flat Network Access: A VPN that opens the whole network gives every user far more than the internal web tools they need.

## Solution
- Subnet Router in the Cluster: Installed the Tailscale Kubernetes operator and a `Connector` with two replicas that advertises the VPC range, replacing the router VM.

- GitOps Delivery: Deployed the operator with a Flux `HelmRelease` on a pinned chart version.

- Policy as Code: Managed the tailnet policy, split DNS and the operator's OAuth client with Terraform, with automatic approval of the advertised route.

- No Credentials in Git: Stored the OAuth client in Secret Manager and delivered it to the cluster with External Secrets Operator.

- Deny by Default: Members reach only the internal gateway on port 443 and the DNS resolver on port 53, and policy tests make Tailscale reject a change that breaks these rules.

- Split DNS: Only queries for the internal domain go to Cloud DNS, through the subnet route.

- Accepted Trade-offs: The control plane is a third party, the free plan has no network flow logs, and the router shares the fate of the zonal cluster.

## Skills
- Network

- Security

- Platform Engineering

## Tools
- Tailscale

- Kubernetes

- Flux

- Terraform

- External Secrets Operator

- Cloud DNS

## Related
- [Kubernetes Network Ingress Traffic with Gateway API and Envoy Gateway](gateway-api.md)
