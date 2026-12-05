---
layout: post
title: "Cluster Upgrade Readiness: Security and guardrails"
date: 2026-12-05 02:28:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Cluster Upgrade Readiness, Security, Guardrails]
description: "An L0 read-only agent with no model: RBAC without Secrets, a fixed path allow list, a refusal of Secrets paths in the library, and the risks that are left."
project: platform-wardens
project_agent: cluster-upgrade-readiness
agent_page: 4
agent_page_title: "Security and guardrails"
image:
  path: /assets/img/projects/platform-wardens/agents/cluster-upgrade-readiness/cluster-upgrade-readiness-security-and-guardrails.webp
  alt: "Cluster Upgrade Readiness: Security and guardrails - Projects hero image"
---

Cluster Upgrade Readiness is the easiest agent on the platform to secure, and I'll say that up front rather than make
this page look longer than it is. It has no model, so there's no prompt to inject. It has no actions, so there's
nothing to approve or undo. What's left is making sure a read stays a read, and that a wrong "ready" can't hide.

<!-- more -->

{% include project-agent-nav.html %}

## The autonomy ceiling

L0: findings and a report. The action catalog is empty, so there's no level to lower and nothing a guardrail has to
screen at the action point. The manifest's `neverDoes`:

- never upgrades, recreates, drains or cordons a cluster or node, or starts a backup or restore;
- never writes to any cluster, repository or cloud resource;
- never reads Secrets, ConfigMap data or pod logs;
- never skips a minor version in a plan for an in-place upgrade.

The first three are enforced by access. The last one is in the plan code, and the unit tests check the order.

## Guardrails, layer by layer

1. **RBAC.** A get/list ClusterRole on nodes, pods, deployments, statefulsets, PDBs, admission webhooks,
   EndpointSlices and Velero backups, plus get on `/version` and `/metrics`. No Secrets, no writes. This is the control
   that holds even if the code is wrong.
2. **The library's client.** Since 18 November `wardens.clients.kube` refuses every path that reads Secrets
   (`/api/v1/secrets`, namespaced forms, `watch/` forms, any API group, percent-encoded and `..` variants) before
   `kubectl` runs. That decision was made for every agent, and it matters most for local runs.
3. **The tool's own checks.** `kubectl_get_raw` only runs `kubectl get --raw`, only on paths under `/api/`, `/apis/`,
   `/version` and `/metrics`, refuses spaces, newlines, `;`, `|` and `&`, and runs without a shell.
4. **A fixed list of paths.** `collect.py` decides what's read; no input names a path.
5. **Kill switch**, checked first in every run.

## Kill switch

`killSwitch.engaged: true` in the gitops values (or `replicas: 0`) stops it within 60 seconds. The safe state is "no
workflow in flight; read-only, so nothing to undo." Locally, Ctrl-C. The runbook's "Last tested" line says "not
recorded".

## Data it touches

The highest class is Internal ([ADR-0052](/posts/projects/platform-wardens/architecture-decision-records/#adr-0052)),
and `reachesModel: false`, because there is no model. It keeps versions, object names, namespaces, counts, statuses and
owner references. The k3s channels are public.

One subtlety worth writing down: the Deployment, StatefulSet and Pod list responses are whole objects. Their pod
templates, including any environment value someone wrote inline in a spec, pass through the process's memory.
`collect.py` keeps only the fields above and drops the rest; nothing else is printed or stored. There's no redaction
code because nothing beyond those fields is kept. The run record, spans and the Slack digest carry the artifacts'
contents, all Internal.

## Threats specific to this agent

| Threat | Mitigation |
|---|---|
| The agent changes a cluster | Only `kubectl get --raw` on allow-listed prefixes; RBAC is get/list only |
| Secrets leak into a report | Never read: RBAC, the library's refusal, and the fixed paths. Reports carry versions, names and statuses |
| A wrong "ready" | A read that fails is listed as "not checked", never treated as a pass. A cluster whose `/version` fails is "Not read". `blockerRecall` is the main eval measure, with a floor of 1.0 |
| Tampered version data | The channels come over HTTPS from the k3s project. A bad answer could only change the versions a plan names; a person runs the upgrade |
| Cluster-controlled text in the output | Object, webhook and backup names and metric labels are repeated as plain text in the digest. No model reads them, so there's nothing to steer |
| Over-broad local credentials | On the PC it uses the operator's context, which has more rights than the role. The library's refusal and the fixed paths keep it to its reads |
| Planted memory or a forged handoff | No memory (`persistent: false`) and no handoffs either way, which the library enforces |

## Supply chain

The image `platform/warden-cluster-upgrade-readiness` is built only by `agent-ci` from the verified `wardens` wheel,
signed and attested, and admitted on `wardens` by Kyverno's `verify-agent-ci-attestation` with a digest, not a tag. Its
base moved on 4 December to the openssl 3.5.10 fixes the Trivy gate asked for. The image carries a `kubectl` client
from the Debian packages, which the 0.4.0 PR removes along with the kubeconfig.

## Open risks

- **Direct clients.** `kubectl` and the HTTP client sit outside the MCP gateway, its per-call allow list and its
  logging, against the MCP-only rule. The 0.4.0 PR fixes that.
- **0.4.0 loses a check for a while.** The Kubernetes MCP server has no `/metrics` tool, so the deprecated-API check
  will say "not checked" until a Grafana MCP server serves the metric from Mimir. Removed APIs are the blocker this agent was
  built to catch first, so I'd want that gap short.
- **No `bounds` on its tools** in the manifest yet.
- **One cluster of six.** The fleet it's meant to protect is mostly unread in the cluster.
- **The threat model is stale.** It still says the agent is at stage `build`, and no security reviewer or date is
  recorded.
- **The backup rule is homelab-specific.** 26 hours fits a nightly Velero schedule; a cluster with a different
  schedule would get false blockers.

{% include project-agent-nav.html %}
