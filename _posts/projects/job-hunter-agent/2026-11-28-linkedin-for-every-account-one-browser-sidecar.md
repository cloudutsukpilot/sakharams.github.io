---
layout: post
title: "One Browser Sidecar, Many LinkedIn Accounts: Per-User Sessions in Job Hunter"
date: 2026-11-28 09:00:00 +0530
categories: [projects, job-hunter-agent]
tags: [Projects, Job Hunter Agent, Kubernetes, Security, Architecture]
description: "How Job Hunter lets every account connect its own LinkedIn from one sidecar: a private home, display and port per account, and a sign-in that works from a phone."
mermaid: true
image:
  path: /assets/img/projects/job-hunter-agent/linkedin-for-every-account-one-browser-sidecar.webp
  alt: "One Browser Sidecar, Many LinkedIn Accounts - Projects hero image"
---

Grafana said Job Hunter's LinkedIn source was failing. Every search for two days had come back with
"Failed to start browser". The obvious reading was that LinkedIn had ended the session again, which it does to
automated browsers every day or two, and that I'd need to sign in. I opened the diagnostics expecting a login
wall. Instead Chromium was complaining that its profile was "in use by another Chromium process on another
computer". The session was fine. The browser just wouldn't open it.

That small outage turned into a bigger change. Fixing it meant asking how I renew the session at all (a
`kubectl port-forward` from a machine with cluster access, so never from my phone), and that led to the real
request: let every Job Hunter account connect its own LinkedIn, with its own credentials. This post covers the
lock bug, the design for per-account sessions, and why it isn't a pod per user.

<!-- more -->

## The lock that outlived its pod

Job Hunter runs as one pod: the FastAPI app, and a sidecar running a LinkedIn MCP server that drives a real,
signed-in Chromium. The browser profile lives on a persistent volume, so the session survives restarts. That's
the whole point of it.

Chromium protects a profile with three small files in the profile folder: `SingletonLock`, `SingletonCookie`
and `SingletonSocket`. The lock is a symlink whose target is the **hostname and process ID** of the browser that
holds it. When a second Chromium starts on the same profile, it reads the link. Same host and a dead process?
Stale lock, take it over. A different host? It can't check whether that process is alive, so it refuses, and
since a container has no dialog tool to ask you, it just exits.

Here's what happened, step by step:

1. A deploy replaced the pod while the sidecar's browser was open.
2. Kubernetes stopped the old container, and the browser never got to remove its lock.
3. The new pod mounted the same volume. Its hostname is the new pod's name, the lock pointed at the old one.
4. Every search started Chromium, Chromium saw "another computer", and gave up.

In a pod, "another computer" is every previous pod. The hostname changes on every rollout, so the lock never
looks stale to Chromium.

The fix is three lines in the init container that already prepares the sidecar's home folder:

```yaml
- name: home-dir
  command: [sh, -c, "mkdir -p /data/home && chmod 700 /data/home && rm -f /data/home/.linkedin-mcp/profile/Singleton*"]
```

Deleting a lock is only safe when you know nobody holds it. Two things make that true here. The deployment uses
the `Recreate` strategy, so the old pod is gone before the new one's init containers run. And the volume is
mounted by this one pod only. With a `RollingUpdate`, the old browser could still be running while the new pod
starts, and this would be exactly the wrong thing to do.

> If a browser profile, a SQLite file or anything else with a hostname-based lock lives on a volume, ask what
> happens when the pod is killed mid-write. The answer is usually "the next pod refuses to start it".
{: .prompt-warning }

The other lesson is about the alert. It said the source was failing, which was true, but my reflex was "signed
out". The README now says to check the diagnostics for the profile-in-use message before signing in again.

## The request: LinkedIn for every account

Job Hunter has accounts for other people (each with its own search profiles, resume and review queue). Until
now they've searched only LinkedIn's public guest pages, because the only signed-in session was mine, and their
searches running on my account would have been my activity. Guest pages return fewer results and no company or
people pages.

So the requirements were:

- Anyone can connect **their own** LinkedIn, with their own password and 2FA, from any device, a phone included.
- Job Hunter never sees the password.
- Nobody can see or use anyone else's browser.
- Disconnecting deletes the session.
- My setup keeps working exactly as it does today.

The first question I got back was the right one: does that mean every user gets their own sidecar pod?

## Why not a pod per user

A pod per account is the obvious answer, and it gives the strongest isolation. Here's how it compares with
what I picked:

| | Pod per account | One sidecar, a private profile per account |
|---|---|---|
| Isolation | Separate container, volume and memory limit | Separate folder, display and process; shared container |
| Cost | A pod, a volume and a 3 GiB limit per person, mostly idle | Memory only while a browser is open |
| Creating one | The app needs Kubernetes rights to create pods, or a git change per person | The app asks a supervisor over loopback |
| Attack surface | A web app holding RBAC to create workloads | A token-protected loopback API |

The deciding facts were about how the browser uses memory. During a search Chromium holds 1.5 to 2.4 GiB; idle
with the browser closed, the server sits at 100 to 400 MiB, and it closes the browser two minutes after the last
call. Job Hunter's scheduled runs already take one lock, one account at a time. So at most one browser is open
in normal use, and one container with a 3 GiB limit covers everyone. A pod per person would reserve memory for
browsers that are closed almost all day, and give a web app the right to create pods. That's a bad trade
for isolation the run lock and private folders already provide.

## The design: one sidecar, a private everything per account

```mermaid
%%{init: {"themeVariables": {"fontSize": "14px"}, "flowchart": {"useMaxWidth": false, "nodeSpacing": 30, "rankSpacing": 40, "padding": 8, "wrappingWidth": 150}}}%%
flowchart TB
  subgraph A["App container"]
    direction LR
    UI[Connect page] --- P[Viewer proxy] --- C[Control client]
  end
  subgraph S["Sidecar: supervisor on loopback"]
    direction LR
    O["Owner<br/>8080, :99"] --- U1["Account A<br/>8100, :100"] --- U2["Account B<br/>8101, :101"]
  end
  subgraph V["One volume"]
    direction LR
    H0["owner home"] --- H1["users/A (0700)"] --- H2["users/B (0700)"]
  end
  A --> S --> V
```

The sidecar's main process is now a small supervisor. It starts my server exactly as before, then serves a
control API on `127.0.0.1` for the app in the same pod. Everything an account gets is private to it:

- **A home folder.** The LinkedIn MCP server keeps everything under `$HOME`: the browser profile, the cookies
  file beside it, its session state and its trace logs. Giving each account its own `HOME` on the volume
  (mode 0700) separates all of it without touching the server's code.
- **A virtual display.** Each account's browser runs on its own `Xvfb` display. I'll explain why in a moment;
  it's the part I nearly got wrong.
- **A loopback port and process.** The app asks the supervisor to start an account's server before a run and
  stop it after. A sweep stops anything that ran for hours or died.

Account IDs become folder names, so the supervisor accepts only a full UUID match (or the literal `owner`).
A regex `match` with `$` would have let a trailing newline through; `fullmatch` doesn't.

My server stays special in two ways: it keeps the Easy Apply tool (automated applying stays mine; it's the
riskiest thing you could do with someone's account), and it can't be disconnected through the API. Other
accounts run the plain server, with no apply tool at all.

### Why a display per account

The sign-in uses the MCP server's own login mode. It opens LinkedIn's sign-in page in a headed browser and
exposes it through noVNC: x11vnc shares the X display, websockify turns it into a WebSocket, and a small HTML
client draws it. You type into LinkedIn's real page, so your password goes to LinkedIn, not to Job Hunter.

The catch: x11vnc shares the **whole display**, not one window. In the original setup, every browser in the
sidecar ran on display `:99`. If two accounts' browsers shared a display, one person's sign-in viewer would show
the other's browser window, signed in. So every account gets its own display, and the sign-in for account A
runs on A's display only. My smoke test in the real sidecar checked exactly this: the throwaway account's
viewer streamed display `:100`, never `:99`.

The viewer has one fixed port, so only one sign-in runs at a time. That's fine: a sign-in takes a minute, a
second person gets "someone else is signing in, try again shortly", and an abandoned sign-in ends itself after
30 minutes.

### Signing in from a phone

Today, renewing the session means a port-forward to the viewer from a machine with cluster access. The new flow
puts the viewer inside the app:

1. Profile → LinkedIn explains what connecting means, then **Connect LinkedIn** asks the supervisor to start a
   sign-in for the signed-in account.
2. The app proxies the noVNC page and its WebSocket from the sidecar's loopback. The viewer's token stays on the
   server side: the browser talks to the app, the app adds the token.
3. The proxy only serves a viewer started for the same account, and only while that sign-in runs.
4. When LinkedIn's page completes, the server saves the profile and the sign-in ends.

The app is already behind Cloudflare Access and its own session, so the viewer gets both for free. No
port-forward, no VPN, and it works in a phone browser, because noVNC handles touch.

### Who can call the supervisor

Loopback isn't a security boundary inside a pod. Every container shares it, and one of Job Hunter's containers
runs a browser on company career sites. So every call but a health check needs a bearer token. The supervisor
generates a fresh random one on every start and writes it to a small in-memory volume mounted by the sidecar and,
read-only, by the app. The site-apply container doesn't mount it. The token never leaves the pod, so there's no
secret to store or rotate.

```python
def control_token() -> str:
    token = secrets.token_urlsafe(32)
    fd = os.open(f"{path}.tmp", os.O_WRONLY | os.O_CREAT | os.O_EXCL, 0o640)
    with os.fdopen(fd, "w") as stream:
        stream.write(token)
    os.replace(f"{path}.tmp", path)   # the app never reads half a token
    return token
```

## Consent and the honest risk

Automated use of LinkedIn isn't risk-free. LinkedIn ends these sessions after a day or two and restricts accounts
it decides are automated. With my own account that's my call. For someone else's account, it has to be theirs.
So the Connect page says so before anything starts, nobody can connect someone else, and **Disconnect** stops the
account's browser and deletes its whole folder, session included.

One trade-off I'm accepting: the volume is in the cluster's backup, so a disconnected session can sit in a backup
until it ages out. LinkedIn will have ended that session long before.

## Status and what's next

| Phase | State |
|---|---|
| Stale lock cleared on every start | Live |
| Design and decision record | Accepted |
| Sidecar supervisor | Live (2026-11-28) |
| Connect LinkedIn page and viewer proxy | Live (2026-11-28) |
| Searches on each account's own session, per-account status | Live (2026-11-28) |
| First real connections from a phone | In progress: the phone sign-in types through a normal field since 2026-11-28 and waits on my own sign-in; then a second account connects |

## Common pitfalls

- **Assuming "failing" means "signed out".** Read the browser's own error first.
- **Locks with hostnames on persistent volumes.** Every pod is "another computer".
- **Clearing a lock under a rolling update.** Only safe when the old holder is guaranteed gone.
- **Sharing one X display between users.** A VNC viewer shows all of it.
- **Treating loopback as private in a multi-container pod.** It isn't; authenticate.
- **Building account paths from IDs with a loose regex.** Use a full match.

## Conclusion

The two-day outage was a lock problem, not a session problem, and a one-line init step fixed it. The bigger
change grew out of it: per-user LinkedIn sessions turned out to need a private home, a private display and a
private port per account, not a pod per user. If you run a browser automation sidecar, check two things today:
what your browser leaves behind when the pod dies, and what your VNC viewer can actually see.

For the rest of the system, see the playbook's
[technical architecture](/posts/projects/job-hunter-agent/05-technical-architecture/) and
[security and privacy](/posts/projects/job-hunter-agent/06-security-and-privacy/) posts.

## References

- [Chromium: process singleton and profile locks (source)](https://source.chromium.org/chromium/chromium/src/+/main:chrome/browser/process_singleton_posix.cc)
- [Kubernetes: Deployment strategies (Recreate)](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#recreate-deployment)
- [noVNC](https://novnc.com/) and [websockify](https://github.com/novnc/websockify)
- [x11vnc manual](https://github.com/LibVNC/x11vnc)
