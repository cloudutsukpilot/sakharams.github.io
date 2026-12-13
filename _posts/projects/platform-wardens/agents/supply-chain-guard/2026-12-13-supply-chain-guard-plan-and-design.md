---
layout: post
title: "Supply Chain Guard: Plan and design"
date: 2026-12-13 10:02:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Supply Chain Guard]
description: "The security agent that checks every running image is from our registry, pinned, signed and attested, and reviews workflow and Dockerfile pull requests for a safe build chain: its skills, design and where it is today."
project: platform-wardens
project_agent: supply-chain-guard
agent_page: 1
agent_page_title: "Plan and design"
image:
  path: /assets/img/projects/platform-wardens/agents/supply-chain-guard/supply-chain-guard-plan-and-design.webp
  alt: "Supply Chain Guard: Plan and design - Projects hero image"
---

CI builds, signs, attests and scans every image. That says what CI produced; it doesn't say that what *runs* on the
clusters is what CI produced, or that a change to a workflow keeps the build chain safe. Supply Chain Guard checks
both: every running container each morning, and every pull request that touches a workflow or a Dockerfile. It is
built on recorded answers and hasn't read a live system yet.

<!-- more -->

{% include project-agent-nav.html %}

## What it will do

The daily audit lists every container running on the clusters in its policy and checks each image:

- it comes from our own registry, and is pinned by digest rather than a tag;
- it is signed by CI's identity, with a provenance attestation and an SBOM;
- its base image is less than 90 days old.

It also reads the workflows of the repositories in its policy. The pull request review checks the changed workflows
and Dockerfiles: third-party Actions pinned by commit SHA, the least `permissions:` a job needs, no
`pull_request_target` on untrusted code, no self-hosted runner for a public repository's pull requests, secrets scoped
to the steps that use them, and base images from our registry, pinned.

Every finding comes with its fix. An unsigned or wrongly signed image in a production namespace pages SRE on call;
everything else goes to the security channel. New CVEs and where they hit are CVE Watch's job, not this one's.

It's one of five read-only security agents in a new security cell ([ADR-0063](/posts/projects/platform-wardens/architecture-decision-records/#adr-0063)). Each starts at L0: it reads metadata and
reports, never changes a role, a credential, an image, a workflow or a cloud setting, and never reads a secret's value.

## The skills it starts with

Three playbooks from the shared SRE skills library, drawn from Google's SRE books ([ADR-0057](/posts/projects/platform-wardens/architecture-decision-records/#adr-0057)):

- **release-engineering**: repeatable, hermetic builds, and why what runs must be traceable to one build.
- **security-reliability-design**: the build chain as part of the attack surface, and least privilege for CI jobs.
- **configuration-design**: workflow files as configuration with safe defaults, reviewed before they change.

They're reference only until a stage cites one, and that citation is a reviewed change.

## Intended design

The design below is built and passes its evals on recorded answers; it hasn't run against a live system.

- **Input:** a daily schedule, a pull request that changes a workflow or a Dockerfile (a webhook rule still to add) or a person in the console.
- **Output:** one finding per issue, with its check and fix. A status no source answered is `unknown`, never a finding, and the run record says what wasn't checked and why.
- **MCP tools:** the shared Kubernetes server (Pods and Namespaces, image fields only), mcp-security-findings (admission policy reports and which images have an SBOM) and the GitHub server (workflow files and the pull request's changed files). The registry's referrers read (signer, provenance, base image) and an SBOM status read are built; granting them is a manifest change with no code change, and until then those checks are reported as not checked. Every call goes through the model gateway's MCP endpoint and the guard in front of each
  server, which checks the agent, the tool and its arguments. The agent holds no credential of its own.
- **What "signed" means here:** from the registry, an image is signed when a signature's certificate names CI's expected identity. Cryptographic verification stays where it already is, in the cluster's admission policy.
- **Autonomy:** L0. Every check, severity and page is a fixed rule. The homelab model writes only the rationale and fix text for the most severe workflow and Dockerfile findings, checked against the evidence (a SHA or line it invents is refused), with the rule's own text as the fallback.
- **Handoffs:** none requested or accepted; the schedule, the webhook and people start it.

After promotion it will comment on workflow and Dockerfile pull requests with the finding and the fix (L1). Until
then a review lives in the run record only.

## Where it is today

0.2.1, built on 2026-12-13 on recorded MCP answers, with 13 synthetic eval cases. It is at the `build` stage: it has
no registry entry, deployment or webhook rule yet, so nothing starts it.

Roadmap: [Phase 4, step 6c](/posts/projects/platform-wardens/03-product-planning/#phase-4-steps).

## What has to happen before it's built

It's built on recordings; these are the steps before it runs on live reads:

1. The registry referrers and SBOM status reads granted, after their review.
2. The webhook rule for workflow and Dockerfile pull requests, and the accepted-risk list in the deploy config.
3. A registry approval and a shadow deployment with a daily run whose findings I check.

{% include project-agent-nav.html %}
