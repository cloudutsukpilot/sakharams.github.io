# Plan: a members site for cloudutsuk.com, hosted on the homelab

**Status:** Planned. Approach, audience and hosting decided by the owner (2026-12-12); nothing built yet.

## Goal

Pages that only signed-in members can read, next to the public blog, at no extra cost. The public blog stays
exactly as it is.

## Decisions (owner, 2026-12-12)

| Question | Answer |
|---|---|
| Public blog | Stays on GitHub Pages, built from this public repo. Nothing about it moves |
| Members pages | A separate site at `members.cloudutsuk.com`, from a new private repo `blog-members`, with the same Chirpy theme |
| Hosting | The homelab `platform` cluster, reached through the Cloudflare tunnel, behind Cloudflare Access |
| Who | Members of a Keycloak group (new `blog-viewer`; `platform-admins` and `blog-admin` also get in), as in ADR 0078 |

Alternatives considered: moving the whole blog to Cloudflare Pages with `/members` behind Access ($0 with
Cloudflare builds, but a live hosting and DNS move, and this repo made private), and the members site on
Cloudflare Pages (always up, no homelab upkeep). The homelab was chosen because the public blog doesn't change
at all and it reuses the deploy path every homelab app already has.

Why not in this repo: it's public, so anything committed here can be read on GitHub, and GitHub Pages can't check a
sign-in.

## Cost

| Item | Cost |
|---|---|
| Public blog: GitHub Pages and Actions on a public repo | $0, as today |
| Members build on the self-hosted ARC runner (`ci` cluster) | $0 today; GitHub postponed its planned $0.002 a minute for self-hosted runners, which would be cents a month for a small build |
| Zot, Argo CD, Traefik, cert-manager, Kyverno | $0, already running |
| Cloudflare tunnel, DNS, TLS | $0 |
| Cloudflare Access | $0 under 50 seats (a seat is anyone who has signed in to any Access app, shared with the other homelab apps; check the count before inviting members) |
| Electricity, internet | Nothing noticeable: one small container on a PC that already runs 24x7 |

Checked 2026-12-12.

## Design

| Part | How |
|---|---|
| Repo | `cloudutsukpilot/blog-members`, private, created through infra-github. Jekyll with the `jekyll-theme-chirpy` gem and the same `_config.yml` look (title, avatar, colours); `url: https://members.cloudutsuk.com`; comments, analytics and AdSense off |
| Content | Ordinary Chirpy posts and tabs in that repo; the whole site is members-only, so there's no per-page flag |
| Image | Multi-stage Dockerfile: Ruby builds `_site` and runs htmlproofer, then an unprivileged static server (nginx-unprivileged or similar) on port 8080 with a read-only root filesystem, so it passes Kyverno (digest-pinned, restricted context, requests and memory limit) |
| CI | homelab-gitops reusable `build-image.yaml` on the ARC runner: build, push to Zot, sign with Cosign, commit the digest to `homelab-gitops/apps/blog-members`. CI never deploys |
| Deploy | `homelab-gitops/apps/blog-members` on `platform`: Deployment, Service, Ingress `members.cloudutsuk.com` with a Let's Encrypt certificate; Argo CD syncs it |
| Public access | Tunnel route `members.cloudutsuk.com` to platform's Traefik in `infra-local/host/cloudflared/routes.yaml`; Access app `Blog members` in `host/cloudflare/access.yaml`, `allow: groups` with `[platform-admins, blog-admin, blog-viewer]`. Until that app exists the `*.cloudutsuk.com` catch-all keeps it admins-only |
| Members | `blog` added to the apps in `host/keycloak/configure-realm.sh`; add a person with `configure-realm.sh --grant blog-viewer <email>` after their first sign-in |
| Link from the blog | A "Members" link in the public blog's sidebar to `https://members.cloudutsuk.com` (shown to everyone; the sign-in happens there) |
| Search engines | `robots.txt` disallowing everything and `noindex` on the members site |
| Homarr | A tile for the members site |

Local-only notes in this repo's git-ignored `_posts/private/` stay as they are; one can be moved to
`blog-members` when it should become a members page.

## Risks

- Members pages are offline when the homelab PC, its power or internet is down. The public blog is unaffected.
  If that becomes a problem, the same repo can deploy to Cloudflare Pages instead.
- A members page written in this public repo by mistake is public. Members content is written only in
  `blog-members`.
- Access seats are shared with every other homelab Access app.

## Steps

Platform repo rules apply: the step goes on the Cloudutsuk Platform roadmap first, with an ADR in homelab-gitops.

| # | Step | Status | PRs | Left |
|---|---|---|---|---|
| 1 | Plan and decisions (this document) | In progress | | Merge |
| 2 | Roadmap step and ADR (homelab-gitops) | Planned | | |
| 3 | Private repo `blog-members` (infra-github), Chirpy site with a sample page, Dockerfile, CI | Planned | | |
| 4 | `apps/blog-members` in homelab-gitops; Argo CD app on `platform` | Planned | | |
| 5 | Tunnel route, Access app, Keycloak `blog-*` groups, seat count check | Planned | | Live changes |
| 6 | Check: signed out gets the login, `blog-viewer` gets in, others are refused; Homarr tile; "Members" link on the public blog | Planned | | |
| 7 | Docs: workspace inventory, blog playbook and lessons | Planned | | |

### Waiting on the owner

- Go-ahead to build steps 2–7 and merge their PRs when green (step 5 makes live changes to the tunnel, Access and
  Keycloak).
- Who to add to `blog-viewer`, once they have signed in once.
