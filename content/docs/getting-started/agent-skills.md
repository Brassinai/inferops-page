---
title: Get started with agent skills
description: Install InferOps agent skills and use an agent to set up InferOps and run a model.
order: 2
---

# Get started with agent skills

InferOps skills are portable instructions and helpers that let a coding agent
operate InferOps using its CLI. Start with `inferops-setup` for the complete
path from a machine or existing cluster to a working local model endpoint.
The agent can inspect your environment, install missing supported prerequisites,
install or upgrade InferOps, choose and deploy a suitable model, and verify
inference. You can also use narrower skills for individual tasks.

## 1. Install the skills

With Node.js and npm available, run this command to install the collection for
Codex and Claude Code:

```bash
npx skills add https://github.com/Brassinai/inferops/tree/cloud \
  --skill '*' -g -a claude-code codex
```

To install only the complete setup workflow, replace `'*'` with
`inferops-setup`. The installer adds skills to your agent; it does not install
InferOps or start a cluster by itself. An InferOps source checkout is not required.

## 2. Ask your agent to set up InferOps

Open your agent and give it a request like this:

<p class="agent-prompt">Use $inferops-setup to install InferOps and any missing prerequisites, choose and deploy a suitable chat model for this machine, and show me how to call it locally.</p>

The agent inspects the target environment and handles supported setup steps,
including Kubernetes, Helm, the InferOps CLI and SDK, platform components, and
model cache preparation as needed. It then deploys and activates a model,
checks inference, and returns the actual local gateway URL and a model request.
Existing healthy components can be reused. Hardware, operating system, access,
or network limitations may need your input; GPU support depends on the actual
environment. The setup skill's unauthenticated gateway path is for local use;
it will not disable authentication on a cloud-connected or exposed gateway.

## 3. Continue with focused skills

Ask your agent for a specific operation when the platform is already running:

| Skill | Example request |
| --- | --- |
| `inferops-status` | “Use $inferops-status to check my cluster, models, and cache for blockers.” |
| `inferops-deploy` | “Use $inferops-deploy to find and deploy a chat model suited to my available hardware.” |
| `inferops-gateway` | “Use $inferops-gateway to forward the gateway and show me how to call my model.” |
| `inferops-status-fix` | “Use $inferops-status-fix to diagnose and repair my InferOps deployment.” |
| `inferops-deactivate` | “Use $inferops-deactivate to stop my model and keep its cache.” |

See the [full skill collection](https://github.com/Brassinai/inferops/tree/cloud/skills)
for installation options and other workflows. For a manual setup, start with
[prerequisites](/docs/install/prerequisites/), then [install InferOps](/docs/install/install-inferops/).
