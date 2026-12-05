---
layout: post
title: "Cluster Upgrade Readiness: Authentication and access"
date: 2026-12-05 02:27:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Cluster Upgrade Readiness, Identity, Kubernetes]
description: "A 15-minute projected service account token, a get/list ClusterRole with no Secrets, a public HTTPS read, no MCP grants yet, and no stored credential in the pod."
project: platform-wardens
project_agent: cluster-upgrade-readiness
agent_page: 3
agent_page_title: "Authentication and access"
image:
  path: /assets/img/projects/platform-wardens/agents/cluster-upgrade-readiness/cluster-upgrade-readiness-authentication-and-access.webp
  alt: "Cluster Upgrade Readiness: Authentication and access - Projects hero image"
---

Cluster Upgrade Readiness needs to read clusters and nothing else, so its access story is short. In the cluster it
uses its own service account's 15-minute token and a read-only ClusterRole. It holds no stored credential, no model
key and no MCP key. That last part is about to change, because it's one of the agents still calling an external
system directly.

<!-- more -->

{% include project-agent-nav.html %}

## Its workload identity

The worker runs in namespace `cluster-upgrade-readiness` on the `wardens` cluster, as the service account of the same
name. The chart mounts a projected token that expires after 15 minutes, with the API server as its audience
(`kube.inCluster: {context: k3d-wardens}` in the gitops values). The registry flagged that as `credential_widened` when
0.3.0 moved from "short-lived tokens per cluster, not built" to this token, and I approved it on 20 November.

The token is bound to one ClusterRole from the gitops app:

```yaml
rules:
  - apiGroups: [""]
    resources: [nodes, pods]
    verbs: [get, list]
  - apiGroups: [apps]
    resources: [deployments, statefulsets]
    verbs: [get, list]
  - apiGroups: [policy]
    resources: [poddisruptionbudgets]
    verbs: [get, list]
  - apiGroups: [admissionregistration.k8s.io]
    resources: [validatingwebhookconfigurations, mutatingwebhookconfigurations]
    verbs: [get, list]
  - apiGroups: [discovery.k8s.io]
    resources: [endpointslices]
    verbs: [get, list]
  - apiGroups: [velero.io]
    resources: [backups]
    verbs: [get, list]
  - nonResourceURLs: [/version, /metrics]
    verbs: [get]
```

No Secrets, no ConfigMaps, no logs, no writes. That's the ClusterRole [ADR-0017](/posts/projects/platform-wardens/architecture-decision-records/#adr-0017)
§3 describes, and RBAC is the real control: the code's path checks are a second layer.

## What the pod holds

| Item | Source | Purpose |
|---|---|---|
| The projected service account token | Kubernetes, rotated every 15 minutes | Reading the `wardens` cluster |
| A Slack webhook | OpenBao `kv/wardens/notify` | One digest per run to the devops audience |
| A database role | The chart's `state` setting | Run records in `wardens-state-db` |

No LiteLLM key: there's no model (`models: []`). No MCP key: the manifest has no `mcp:` section yet, and the generated
LiteLLM grants list it with no servers.

## The other clusters

`core`, `platform`, `mon`, `ai` and `gpu` aren't read in the cluster today. Their API servers don't trust the
`wardens` service account issuer, and none of their credentials is in the pod. Two routes exist:

- **0.3.1 (a draft since 20 November):** [homelab ADR 0117](/posts/projects/cloudutsuk-platform/architecture-decision-records/#adr-0117)
  option A. The five clusters trust the `wardens` issuer for a second short-lived token (audience
  `homelab-cluster-read`), each gets a read-only binding, and the schedule names all six contexts. The bindings are
  synced on platform, mon, ai and gpu; core's apply failed at artifact upload and waits for a rerun; the trust has to
  be installed on each cluster with a restart, which needs sudo on the hosts.
- **0.4.0 (an open PR):** no Kubernetes identity in the agent at all. It reads through the shared Kubernetes MCP
  server, which already reads all six clusters with its own read-only access and refuses Secrets.

I'd expect 0.4.0 to make the 0.3.1 route unnecessary, but the draft stays open until 0.4.0 has run.

## Remaining direct clients

Both of its tools are direct clients today, through the library rather than raw code:

| Tool | Client | Credential |
|---|---|---|
| `kubectl_get_raw` | `wardens.clients.kube` (`kubectl get --raw`) | The projected token in the cluster; locally, the operator's kubeconfig |
| `get_k3s_channels` | `wardens.clients.http` | None: a public HTTPS GET |

Neither is declared as `directAccess` in the manifest, which the MCP-only rule would now flag. Since my rule of
3 December, every external call goes through `wardens.mcp`
([ADR-0051](/posts/projects/platform-wardens/architecture-decision-records/#adr-0051) and its amendment), so both have
to move. [How a warden authenticates to MCP](/posts/projects/platform-wardens/how-a-warden-authenticates-to-mcp/#does-any-agent-still-call-an-external-system-directly)
lists this agent with the others still in transition.

## The MCP grants 0.4.0 asks for

From the open PR, two grants, both reads:

- **`kubernetes` `resources_list`**, bounded to the six homelab contexts and to the API versions and kinds the checks
  read, paged 100 at a time with at most 5,000 per kind.
- **`web_search` `web_url_read`**, bounded to the one k3s release channels URL.

After merge, the rollout needs my approval of the entry in the console, `host/wardens/mcp-keys.sh
cluster-upgrade-readiness` with my OpenBao sign-in, and a gitops change giving the pod `WARDENS_MCP_URL` and its MCP
key from `kv/wardens/cluster-upgrade-readiness`. Until that last step, its runs end without reads, an acceptable gap for a weekly
read-only report. Then the ClusterRole and `kube.inCluster` can go.

## Running it locally

On the homelab PC the CLI uses whatever the operator's kubeconfig context grants, which is usually much more than the
ClusterRole above. There, the library's refusal of Secrets paths and the fixed list of paths in `collect.py` are what
keep it to its reads. That's acceptable for a tool I run by hand, and it's another reason to prefer the in-cluster run.

## GitHub, cloud roles and person-delegated tokens

None. It doesn't touch GitHub, has no cloud role, and never acts as a person.

## Who can start it

| Entry point | Can start a run? |
|---|---|
| The weekly schedule | Yes |
| A signed-in person in the console, through the router | Yes: it's routable in `shadow` |
| The local CLI | Yes, with the operator's own access |
| Slack, webhooks, other agents | No: it accepts no handoffs |

The kill switch belongs to the manifest's `killSwitch.operators`, which is me.

{% include project-agent-nav.html %}
