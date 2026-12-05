---
layout: post
title: "How Slack Users Authenticate to Wardens: Signed Requests, Linked Accounts and Acts as the Person"
date: 2026-12-05 00:20:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Slack, Keycloak, OAuth, Security]
description: "From a Slack message to an act as that person: signature checks, the Slack-to-Keycloak link, roles, a sealed GitHub token, mcp-guard and Slack approvals."
mermaid: true
image:
  path: /assets/img/projects/platform-wardens/how-slack-users-authenticate-to-wardens.webp
  alt: "How Slack Users Authenticate to Wardens: Signed Requests, Linked Accounts and Acts as the Person - Projects hero image"
---

Slack authenticates messages, not people. A signed request proves Slack sent it and which Slack user typed it, and
that's all. It doesn't say who that user is on the platform, which groups they're in, or whether they're allowed to
trigger a drift scan. On the Slack Free plan I can't even force SSO or 2FA. So in Platform Wardens a Slack user
becomes a person only through an explicit link to their Keycloak account, their roles are read from Keycloak every
time they're used, and when they ask an agent to act, the act runs with their own GitHub token, not the agent's.
This post walks through each layer and says which parts are live and which haven't had their live test yet.

<!-- more -->

## Four layers, each checking on its own

| Layer | Question it answers | Where |
|---|---|---|
| Slack's signature | Did Slack send this, recently, unchanged? | The Slack relay, and again at the ingress consumer |
| The account link | Which Keycloak person is this Slack user? | `chat_links`, confirmed by a console sign-in |
| Roles and groups | What may that person do in this cell, right now? | Keycloak, read at use time |
| Delegation | Whose rights does the act run with? | A sealed GitHub token, opened only by `mcp-guard` |

[ADR-0041](/posts/projects/platform-wardens/architecture-decision-records/#adr-0041) put the authorization at three
points (the ingress consumer, the router, the agent's binding), and each checks independently. Here's the full path
of the one act that runs as a person today, `/wardens run terraform-drift rescan <repo> <stack>`:

```mermaid
sequenceDiagram
    autonumber
    actor P as Person in Slack
    participant R as Slack relay
    participant C as Ingress consumer
    participant K as Console (Keycloak sign-in)
    participant GH as GitHub OAuth
    participant T as OpenBao transit
    participant A as terraform-drift
    participant G as mcp-guard (github)
    P->>R: /wardens run terraform-drift rescan repo stack
    R->>R: v0 signature on raw body, timestamp within 5 min
    R->>C: event via the ingress hub (signed body kept)
    C->>C: signature again, link lookup, link fresh, command vs registry
    C-->>P: ephemeral link to /chat/act#token (10 min)
    P->>K: open link, Keycloak sign-in
    K->>GH: OAuth web flow (the server's GitHub App)
    GH-->>K: user token, GET /user = login
    K->>T: encrypt {token, login, person, run, exp}
    T-->>K: ciphertext
    K->>A: start task, delegation.github = ciphertext only
    A->>G: actions_run_trigger via LiteLLM + x-wardens-person, x-wardens-person-token
    G->>T: decrypt (decrypt-only role)
    G->>G: person, run, expiry match?
    G->>GH: dispatch with the person's token
    G->>GH: revoke the token
```

## Layer 1: Slack's signature, checked twice

Slack reaches the platform at a public hooks hostname through the Cloudflare tunnel, with Access bypassed for that
route: the signature is the authentication. The relay handles `/slack/events`, `/slack/interactions` (button
presses) and `/slack/commands` (`/wardens`). For each request, in this order:

- at most a fixed number in flight, and a body of at most 64 KiB;
- Slack's v0 HMAC-SHA256 signature and a timestamp within 5 minutes, checked on the **raw body before it's parsed**
  (401 otherwise);
- our app and our workspace, when configured;
- then the event rules: a bot's post, our own post, an edit, a join, a direct message, a Slack Connect channel or a
  channel that isn't a cell channel is answered 200 and goes nowhere. That's what stops one agent's post from
  starting another agent.

What's left is published to the ingress hub with the request exactly as Slack signed it. The relay never resolves a
user, reads a link or starts a workflow.

The hub is a trust boundary, so the consumer believes nothing the relay wrote. It verifies Slack's signature again
from the forwarded raw body (constant-time compare, the 5-minute window, plus a 60-minute maximum age so an old event
replayed onto the hub is refused), checks the event's data against the signed body, strips control characters, and
refuses any text that looks like a secret before it's stored. With no signing secret configured, every chat event
is refused.

## Layer 2: linking a Slack user to a Keycloak person

A Slack user becomes a platform principal only through a link the person makes themselves:

1. They type `/wardens link`. The consumer issues a single-use 128-bit nonce bound to that Slack user, valid for 10
   minutes, and stores only its sha256. The link to the console's confirm page goes to that person alone, through
   the command's `response_url`.
2. They open the page, sign in with Keycloak, and see which Slack user they're about to link.
3. They confirm. The nonce is spent, the link is made, `chat.identity.linked` is audited, and Slack tells them it's
   done.

A link lasts 90 days from its last confirming sign-in. Running `/wardens link` again renews it, and anything that can
act needs a link renewed in the last **7 days**. That freshness rule is the compensation for not being able to force
SSO on the Slack side.

Matching on the Slack profile's email was turned down: anyone who can edit their Slack profile could claim to be
someone else. The link stores no roles and nothing about the person beyond their Keycloak identity. Each use asks the
directory again:

- a disabled or missing Keycloak account revokes the link on the spot (`chat.identity.revoked`) and the message
  counts as unlinked;
- a directory that can't be read revokes nothing but refuses that one use (fail closed);
- a Slack `user_change` event for a deactivated account revokes the link too;
- a daily job compares each private cell channel's members with its Keycloak groups and reports guests, other apps'
  bots, unlinked members and people in none of the cell's groups.

## Layer 3: roles, cells and levels

Each domain cell (devops, sre, dba, common) has one private Slack channel and two Keycloak groups:
`wardens-<cell>-viewers`, who may ask, and `wardens-<cell>-editors`, who may start a task, bring in an agent, or hold
and resume. The console has its own viewer, editor and admin roles from Keycloak groups for the web side.

What a request may do is the lowest of four numbers: the action's level in the agent's manifest, the channel's cap,
the person's role cap, and the framework's cap. The channel caps live in `wardens-deploy`:

```yaml
chat:
  maxAutonomyLevel: 0     # plain team chat: ask, follow up, bring in an agent
chat-act:                 # only `/wardens run`: a person's own direct act
  maxAutonomyLevel: 1     # one level 1 act; the manifest's grants still apply
  hopBudget: 0            # no handoffs: the act is the whole run
```

Plain chat stays at level 0. `/wardens run` got its own channel at level 1 (the owner's choice on 2026-12-04) because
the act runs with the person's own rights, so GitHub, not the agent, decides whether they may do it.

## `/wardens run`: the act as the person

This is the confused deputy problem, and it's the reason the [ADR-0051](/posts/projects/platform-wardens/architecture-decision-records/#adr-0051)
amendment exists. If a person in Slack could ask an agent to dispatch a workflow and the agent did it with its shared
GitHub App, anyone in the channel could borrow the App's rights. So a direct act a person asks for in Slack runs with
that person's delegated credential.

**At the consumer.** The person must be linked and the link fresh. `parse_run` finds the agent's capability whose
`chatCommand.name` matches, checks that its `acceptsChat.cells` takes this channel's cell, matches the words against
the command's arguments and validates them against the capability's input schema. terraform-drift declares:

```yaml
acceptsChat: { cells: [devops] }
chatCommand: { name: rescan, args: [repository, stack], backend: github }
```

The request is kept for 10 minutes under the sha256 of a 128-bit token, and the person alone gets a link to the
console's `/chat/act` page with the token in the URL fragment, so it never lands in a server log.

**At the console.** After the Keycloak sign-in, the page checks that the signed-in person is the one the Slack user
was linked to when they asked. Then it runs the OAuth web flow of the GitHub server's own App, exchanges the code for
the person's user-to-server token, and asks `GET /user` for their login. The token is sealed straight away with an
OpenBao transit key: the console's role may only encrypt, and only the GitHub guard's role may decrypt. The sealed
payload is `{"v": 1, "backend": "github", "token", "login", "person", "run", "exp"}`, with `exp` ten minutes out and
`run` the task id. The plaintext is dropped. The task carries only the ciphertext, so Temporal's history never holds
the token in clear, and the audit event `chat.act.started` names the person, the agent, the inputs and the GitHub
login, never the token.

**In the agent.** The binding makes the person and the ciphertext the activity's delegation, and `wardens.mcp` adds
two headers: `x-wardens-person` and `x-wardens-person-token`. It only adds the token for a server whose reviewed
entry delegates and is marked live, and LiteLLM forwards those two headers to the GitHub server only.

**In mcp-guard.** Guard 0.4.0 added the person's credential. For a call to a delegated tool that carries the sealed
token, the guard decrypts it, checks that it's a GitHub token, for the person the gateway names, for this run, and
not expired, then sends the call upstream with `Bearer <the person's token>` in place of the App's installation
token. GitHub then acts as that person and refuses what they can't do. Right after the call the guard revokes the
token; GitHub's 8-hour expiry is the backstop if the revocation fails. Reads keep the App's token, header or not.

## mcp-guard 0.5.0: a person only when the arguments say so

terraform-drift uses `actions_run_trigger` for two different things: the rescan a person asks for in Slack
(`terragrunt=plan`), and the level 2 apply it dispatches after an approval (`terragrunt=apply`), which has no person
token because it's the platform's act. Requiring a person for every call of the tool would have blocked the approved
apply; requiring none would let the agent rescan as itself. Guard 0.5.0 (task 086) made the requirement conditional:

```yaml
person_credential:
  kind: github_user
  tools: [actions_run_trigger]
  required:
    terraform-drift:
      actions_run_trigger: {when: {inputs.terragrunt: plan}}
```

The person's token is required when every listed path holds one of the values. An **absent** argument counts as a
match, so leaving `terragrunt` out can't skip the person; a non-scalar value doesn't match. A malformed condition
stops the guard at start. A call that needs a person and has no token is a 403, `person_token_required`.

## Level 2: who may press Approve

The other way people act through Slack is approving an agent's level 2 action.
[ADR-0047](/posts/projects/platform-wardens/architecture-decision-records/#adr-0047) lets terraform-drift merge its
own drift PR, or dispatch a revert's apply, after an approval, on development and qa stacks only. The card goes to
the devops channel with Approve and Deny buttons, a plan summary, and a link to the console's approvals page, which
works without Slack.

The buttons carry only an opaque id, `approve:<workflow id>`. A press, after the signature and link checks above,
goes through these steps:

1. The Slack user must have an active link. Unlinked: refused, with "run `/wardens link` first".
2. Their groups are read from Keycloak at the press. A directory that can't be read: refused.
3. The request must still be waiting, and the press must come from the card's own channel and message.
4. The decision is built from the platform's records, never from the press: the approver is the linked principal,
   the time is the consumer's clock, and the action's key, target, parameters' hash and plan summary's hash come
   from the pending request. It must be in an approver group (for terraform-drift, `wardens-devops-editors`), not
   expired, and not the requester unless the action allows self-approval. Deny needs an approver group too.
5. The workflow checks the same decision again before it counts it.

Self-approval is allowed for terraform-drift and recorded as `selfApproved`, because on this platform the owner is
also the reviewer. Before acting, the agent checks again that the PR's head (or `main` and the plan) hasn't changed
since the request; any difference and nothing is merged. Every press is audited, pressed or refused.

## What's live and what isn't

| Piece | State |
|---|---|
| Signature checks at the relay and the consumer | Live |
| `/wardens link`, freshness, revocation on a disabled account, the daily membership check | Live |
| Asking an agent in an incident thread | Live |
| Level 2 Approve and Deny in Slack | Live: a development revert was approved in Slack and applied on 2026-11-22, and a merge on 2026-11-23 |
| `/wardens run` plumbing (the console's GitHub sign-in, the transit seal, guard 0.4.0 and 0.5.0, terraform-drift's rescan) | Deployed; the console sealing and the guard opening a ciphertext were checked live |
| The rescan end to end as a person | **Not yet live-tested**: a person with write access should succeed and show as themselves via the App; a person with only read access should be refused by GitHub with a 403 |
| Level 1 confirmation from plain chat | Not built until a red-team exercise has passed |

## What isn't done yet

- **The end-to-end live test** of `/wardens run` with one allowed and one refused person (task 039's last check).
- **Other backends.** Every reviewed server declares how it would delegate (`entra-obo` for Azure and Entra,
  `federation` for AWS and GCP, `rights-check` for Cloudflare), but only GitHub is `live: true`. Until a backend is
  live, the registry refuses a Slack-conversation capability that holds one of its act tools.
- **Team chat's security tests and the end-to-end check** (the team-chat phase's last task), including the red team
  that gates level 1 from chat.
- **ADR-0041 is still Proposed** in the decision log; it's being built step by step and accepted at the end.

More on sign-in across the platform is in
[Security and Privacy](/posts/projects/platform-wardens/06-security-and-privacy/#authentication-and-authorization).
How the agent's own MCP calls are authenticated, the part that runs under every one of these flows, is in
[How a Warden Authenticates to MCP](/posts/projects/platform-wardens/how-a-warden-authenticates-to-mcp/).
