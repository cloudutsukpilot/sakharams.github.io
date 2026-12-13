# Plan: a members site for cloudutsuk.com, hosted on the homelab

**Status:** Done, live since 2026-12-13. Approved by the owner 2026-12-12 with the recommended answers to D1–D4. The
site is served at `members.cloudutsuk.com` behind Keycloak, the public blog links to it, and every check in step 7
passed (2026-12-13). Ongoing: adding members to `blog-viewer`.

## Goal

Pages that only signed-in members can read, next to the public blog, at no cost and with no limit on the number of
members. The public blog stays exactly as it is.

**Done when:** `https://members.cloudutsuk.com` shows the members site to anyone in the Keycloak group `blog-viewer`
(and `platform-admins`, `blog-admin`), sends a signed-out visitor to the Keycloak sign-in, refuses anyone outside those
groups, and the public blog links to it. Adding a member is one command and touches no Cloudflare setting.

## Decisions so far (owner, 2026-12-12)

| Question | Answer |
|---|---|
| Public blog | Stays on GitHub Pages, built from this public repo. Nothing about it moves |
| Members pages | A separate site at `members.cloudutsuk.com`, from a new private repo `blog-members`, with the same Chirpy theme |
| Hosting | The homelab `platform` cluster, reached through the Cloudflare tunnel |
| Sign-in | **Keycloak through oauth2-proxy**, not Cloudflare Access, so members don't use Cloudflare's 50 free seats. Cloudflare only carries the traffic (`allow: bypass`), as for `auth.cloudutsuk.com` |
| Who | Keycloak groups `blog-viewer` (members), `blog-admin`, and `platform-admins` (ADR 0078) |

Alternatives considered and set aside: the whole blog on Cloudflare Pages with `/members` behind Access (a live hosting
and DNS move, the repo made private, about $8–9 a month of Actions minutes unless Cloudflare builds it); the members site
on Cloudflare Pages (always up, but Access seats); Cloudflare Access in front of the homelab site (50 seats shared with
every other homelab app).

## Decisions D1–D4 (owner approved the recommendations, 2026-12-12)

| # | Question | Recommendation | Other option |
|---|---|---|---|
| D1 | Where the Argo CD app lives | **A new `apps-blog-members` repo** in the PaC layout, as ADR 0140 says for every project with workloads (personal-hub did the same) | `homelab-gitops/clusters/platform` + `apps/blog-members`, the old pattern most platform apps still use: less wiring now, a move later (task 093) |
| D2 | How the members build gets the public blog's layouts and includes | **A git submodule** of this public repo in `blog-members`, pinned to a commit, plus a small `submodules` input on `build-image.yaml` (default off) | The Dockerfile clones this repo at a pinned commit (no change to `build-image.yaml`, but a network fetch inside the image build) |
| D3 | Sign-in session length | **7 days** (`--cookie-expire=168h`), so readers aren't asked every day | 8h, as portfolio-map |
| D4 | Internal name too | **Yes**: `members.platform.home.cloudutsuk.com` on the home network and Tailscale, like the other apps | Public name only |

## Cost

| Item | Cost |
|---|---|
| Public blog: GitHub Pages, Actions on a public repo | $0, as today |
| Members build on the self-hosted ARC runner (`ci` cluster) | $0 today; GitHub postponed its planned $0.002 a minute for self-hosted runners (cents a month here) |
| Zot, Argo CD, Traefik, cert-manager, External Secrets, Kyverno, Keycloak | $0, already running |
| Cloudflare tunnel, DNS, TLS | $0 |
| Cloudflare Access | $0: the app is `bypass`, so no member takes a seat |
| Electricity, internet | Nothing noticeable: two small containers on a PC that already runs 24x7 |

Checked 2026-12-12.

## Architecture

```
reader ──HTTPS──> Cloudflare (members.cloudutsuk.com, Access: bypass, WAF rate limit)
        ──tunnel──> platform Traefik 172.30.0.2:443 (Let's Encrypt cert)
        ──> Pod blog-members (namespace blog-members)
              ├─ auth: oauth2-proxy :4180 ── OIDC ──> Keycloak (auth.cloudutsuk.com, realm homelab, client blog-members)
              └─ web:  nginx :8080 (built from Alpine), the built site, read-only
```

Two gates, both in Keycloak's groups: oauth2-proxy admits only `allowedGroups`, and Keycloak's client gate refuses
anyone outside them before a token is issued (`GATE_FLOW` in `configure-realm.sh`).

## Steps

Platform repo rules apply: the step goes on the Cloudutsuk Platform roadmap first and gets an ADR. On approval this
plan becomes a phase in `homelab-gitops/epic/` (one task per PR below) and this document points to it.

### Step 1: roadmap, ADR and epic phase

- Roadmap step in `_posts/projects/cloudutsuk-platform/2026-10-10-03-product-planning.md` (this repo; nothing private).
- ADR in `homelab-gitops/docs/adr`: "Members-only blog pages are a homelab site behind Keycloak", with the options above.
  `python3 scripts/check_adrs.py` clean.
- `homelab-gitops/epic/NN-blog-members/` phase with the tasks of steps 2–8; `epic.py render` and `epic.py check` clean.

### Step 2: repos (infra-github)

- `environments/github/apps/blog-members/resources.yaml` (private, same collaborators, topics and custom properties as
  `personal-hub`), and `apps-blog-members` if D1 is the new repo.
- Plan on the PR, apply on merge. Check: both repos exist and are private.

### Step 3: the members site (`blog-members`)

| File | What |
|---|---|
| `blog/` | Submodule of `sakharams.github.io` at a pinned commit (D2) |
| `_config.yml` | Overrides only: `title`, `url: https://members.cloudutsuk.com`, comments, analytics, AdSense and PWA off, `noindex` |
| `_posts/`, `_tabs/` | Members content. One sample post and an About tab to start |
| `build.sh` | Copies the public repo's `_layouts`, `_includes`, `_data`, `_sass`, `assets`, `Gemfile*` (not its posts or tabs), lays this repo's content over them, builds with `JEKYLL_ENV=production`, runs the custom tests and htmlproofer |
| `robots.txt` | `Disallow: /` |
| `Dockerfile` | Stage 1 `ruby:3.3` runs `build.sh`; stage 2 `nginxinc/nginx-unprivileged` (digest-pinned) with `_site`, port 8080, read-only root, `/tmp` and the nginx cache on `emptyDir` |
| `nginx.conf` | Static files, `try_files`, security headers, `/healthz` |
| `.github/workflows/build.yaml` | Calls `homelab-gitops/.github/workflows/build-image.yaml@main` with `image: blog-members`, `context: .`, `amd64` only, `gitops-repo`/`gitops-path` from D1 |
| `README.md`, `AGENTS.md` | How to write a members page, build locally, what's private |

Also in homelab-gitops (D2): `build-image.yaml` gets `submodules` (default `false`) passed to `actions/checkout`.

Gates the image build runs (ADR 0032): Gitleaks, Semgrep, Trivy, Checkov, Conftest, Hadolint; exceptions only in
`blog-members`. To verify during this step: the BuildKit build can download gems from rubygems.org (or through
Nexus, if CI downloads go through it).

Check: the PR build passes every gate; on `main` the image is in Zot as `platform/blog-members`, signed, with its SBOM.

### Step 4: Keycloak and OpenBao (infra-local)

- `host/keycloak/configure-realm.sh`: `blog` in `APPS` (creates `blog-admin`, `blog-editor`, `blog-viewer`); gate
  `[blog-members]="platform-admins blog-admin blog-viewer"`; `ensure_confidential_client blog-members "Blog members"`
  with the callbacks `https://members.cloudutsuk.com/oauth2/callback` and (D4)
  `https://members.platform.home.cloudutsuk.com/oauth2/callback`.
- New `host/blog-members/configure.sh` (pattern: `host/portfolio-map/configure.sh`): copies the client secret to
  `kv/platform/blog-members` (`client_secret`) and generates `cookie_secret` once.
- Run on the DGX Spark (or the homelab PC): `configure-realm.sh`, then `host/blog-members/configure.sh`. No sudo. Check: the client
  exists, and the gate refuses a user outside the groups.

### Step 5: the app (`apps-blog-members` or homelab-gitops, D1)

| File | What |
|---|---|
| Argo CD Application | `blog-members` on `platform`, namespace `blog-members`, prune and self-heal |
| `deployment.yaml` | One replica; containers `web` (the image by digest) and `auth` (`oauth2-proxy:v7.13.0` by digest, as portfolio-map): `--provider=keycloak-oidc`, issuer `https://auth.cloudutsuk.com/realms/homelab`, `--client-id=blog-members`, `--allowed-group` ×3, `--scope=openid email profile`, `--code-challenge-method=S256`, `--upstream=http://127.0.0.1:8080/`, `--reverse-proxy`, `--cookie-secure`, `--cookie-samesite=lax`, `--cookie-expire` (D3), `--skip-provider-button`. Restricted security context, read-only root, requests and memory limits (Kyverno) |
| `external-secret.yaml` | `blog-members-auth` from `kv/platform/blog-members` (`client_secret`, `cookie_secret`) |
| `service.yaml`, `ingress.yaml` | Service to port 4180 only (nginx is never reachable directly); Ingress for `members.cloudutsuk.com` (and D4's internal name) with cert-manager's Let's Encrypt issuer |
| `network-policy.yaml` | In: only Traefik to 4180. Out: DNS and 443 (Keycloak) |
| `zot-pull.yaml` | Pull secret, as the other apps |
| `README.md` | What it is, how to add a member, how to check it |

Policy checks: `conftest verify` and the Kyverno policies (digest-pinned, restricted, read-only root, requests and
memory limit). Check after the merge: Argo CD synced and healthy; on the internal name, a signed-out request gets a
302 to Keycloak.

### Step 6: public access (infra-local)

- `host/cloudflared/routes.yaml`: `members.cloudutsuk.com` → `https://172.30.0.2:443`,
  `originServerName: members.cloudutsuk.com`. Run `host/cloudflared/run.sh tunnel` (pushes the routes and the DNS record).
- `host/cloudflare/access.yaml`: app `Blog members`, `domains: [members.cloudutsuk.com]`, `allow: bypass`, with a
  comment that oauth2-proxy and Keycloak are the gate (no Access seats). Run `host/cloudflare/access.sh`.
- Order matters: the Access app (`bypass`) is applied only after step 5 is live and checked, so the site is never
  served without a sign-in. Until then the `*.cloudutsuk.com` catch-all keeps it admins-only.

### Step 7: checks

| Check | Expected |
|---|---|
| Signed out, `curl -sI https://members.cloudutsuk.com/` | 302 to `auth.cloudutsuk.com` |
| Signed in as a `blog-viewer` member | The site, every page and asset |
| Signed in as a user in no blog group | Refused by Keycloak's gate, and 403 from oauth2-proxy if it got that far |
| Direct to the pod's port 8080 from another namespace | Blocked by the NetworkPolicy |
| `robots.txt`, a page's `<meta name="robots">` | `Disallow: /`, `noindex` |
| Public blog | Unchanged; htmlproofer clean |
| Cloudflare Zero Trust seats | Unchanged after a member signs in |

### Step 8: the link and the docs

- This repo: a "Members" link in the sidebar (`_data/contact.yml` or the tabs) to `https://members.cloudutsuk.com`.
  Done as a lock icon among the sidebar's contact icons (`_data/contact.yml`), opening the members site in a new tab.
- Homarr tile for the members site (`infra-local/host/homarr/add-tile.py`).
- Docs: workspace `CLAUDE.md` inventory (repo → deploy target), the platform playbook and lessons, the app README,
  ADR status, epic phase closed.

## Adding a member

1. They sign in once at `https://members.cloudutsuk.com` (they're refused; it creates their Keycloak user).
2. On the Spark or the homelab PC (it only needs `~/.config/homelab/openbao-admin-token`):
   `host/keycloak/configure-realm.sh --grant blog-viewer <their email>`.
3. They sign in again. Removing: `--revoke blog-viewer <their email>`.

## Risks

- Members pages are offline when the homelab PC, its power or internet is down; the public blog is unaffected.
- oauth2-proxy and Keycloak are the only gate on the public name. The Access app is applied last, and step 7 tests
  signed out, the wrong group and the direct port.
- Signed-out traffic reaches the cluster before it's turned away; the existing Cloudflare rate-limit rule applies.
- A members page written in this public repo by mistake is public. Members content is written only in `blog-members`.
- The members site follows the public repo's layouts at a pinned commit; Renovate or a periodic bump keeps it current.
- Found 2026-12-13: Cloudflare's managed robots.txt prepends its own block (`User-agent: *`, `Allow: /`) ahead of the
  site's `Disallow: /` on `members.cloudutsuk.com`. Every page still carries `noindex`, and nothing is readable without
  signing in, so nothing can be indexed.

## Progress

| # | Step | Status | PRs | Left |
|---|---|---|---|---|
| 0 | This plan | Done | #195 | |
| 1 | Roadmap, ADR, epic phase | Done (2026-12-13) | blog #204, homelab-gitops #714, #720 | |
| 2 | Repos (infra-github) | Done (2026-12-13) | infra-github #48 | |
| 3 | Members site, image, `build-image.yaml` `submodules` input | Done (2026-12-13) | blog-members #1, homelab-gitops #712 | |
| 4 | Keycloak client and groups, OpenBao secret | Done (2026-12-13) | infra-local #299 | Both scripts run from the DGX Spark (they run from the homelab PC too) |
| 5 | Argo CD app on `platform` | Done (2026-12-13) | infra-local #300, apps-blog-members #1 | Projects stack applied from the Spark; both apps Synced and Healthy, certificates issued |
| 6 | Tunnel route, Access `bypass` app | Done (2026-12-13) | infra-local #299 | `run.sh tunnel` and `access.sh` run 2026-12-13 |
| 7 | Checks | Done (2026-12-13) | | All passed. Signed out, both names answer 302 to `auth.cloudutsuk.com` (the public name goes straight to Keycloak, client `blog-members`, no Cloudflare sign-in); ports 8080 and 4180 refused from another namespace; `robots.txt` `Disallow` and `noindex`. Owner checks: signed in as a member gets the site; a user in no blog group is refused by Keycloak; Zero Trust seats unchanged after a member signed in |
| 8 | Link, Homarr tile, docs | Done (2026-12-13) | #212, this PR | Sidebar link, lesson and Homarr tile ("platform · Apps") in #212; this PR closes the plan, marks the roadmap step done, publishes ADR 0147 on the blog and adds the members site to the sign-in post. The homelab-gitops epic phase is closed in its own PR |

### Waiting on the owner

- Who to add to `blog-viewer`, once they have signed in once.
