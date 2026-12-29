---
status: active
environment: production
kind: project
---

# Centralized and Standardized Agent Skills with a Claude Code Plugin Marketplace

## Problem
- Inconsistent AI Assistance: Each developer and repository keeps its own instructions for coding agents, so the same request gets different results in different places.

- Knowledge Trapped on One Machine: Local skills and agent memory have no history or review, and are lost with the machine.

- Copy-Paste Drift: Rules copied between repositories diverge as soon as one copy changes.

- Unreviewed Third-Party Instructions: Skills copied from public sources change what an agent does, with no record of their origin or version.

- Silent Failures: A skill with a poor description never fires, and nobody notices.

## Solution
- Central Plugin Marketplace: A single Git repository publishes the shared skills, installed once per machine and available in every repository.

- Clear Scoping: Organization-wide skills live in the central plugin; repository-specific ones are committed in `.agents/skills/` of that repository.

- Standardized Engineering Workflows: Encoded pull request delivery, documentation layout, declarative infrastructure, tool comparison and private data checks as skills.

- Commit-Based Versioning: The commit SHA is the version, so there is no number to bump.

- Pinned Third-Party Skills: External skills are referenced by commit SHA instead of copied, and Renovate opens update pull requests that are never merged automatically.

- Validation in CI: Every pull request checks the skill structure and installs all plugins into a clean configuration.

- Trigger Evals: Evals check that a skill fires for the right request and that none fires for an unrelated one. They cover part of the skills and do not yet measure whether results improve.

## Skills
- AI Engineering

- Platform Engineering

- Developer Experience

## Tools
- Claude Code

- GitHub Actions

- Renovate

## Related
- [AI-Native Development with OpenCode as an AI IDE](opencode-ai-ide.md)
