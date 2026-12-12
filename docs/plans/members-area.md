# Plan: a members area on cloudutsuk.com

**Status:** Planned. Approach and audience decided by the owner (2026-12-12); nothing built yet.

## Goal

Some pages are public, others only for signed-in members. Visitors see the public blog as today; a member who
signs in also sees the members pages and the links to them.

## Decisions (owner, 2026-12-12)

| Question | Answer |
|---|---|
| How | Move the whole blog from GitHub Pages to **Cloudflare Pages**. **Cloudflare Access** protects the members paths of `cloudutsuk.com` |
| Who | Members of a **Keycloak group** (new `blog-viewer` group; `platform-admins` and `blog-admin` also get in), as in ADR 0078 |

Why the blog can't stay as it is:

- This repo is public. A page committed here can be read on GitHub whether or not the site hides it, so
  members content lives in a **separate private repo** (working name `blog-members`) and is merged in at build
  time.
- GitHub Pages can't check a sign-in, and its servers can be reached directly. Cloudflare Access only protects
  what Cloudflare serves, so the site has to be served by Cloudflare.
- Hiding links with JavaScript is not access control: the HTML would still be sent to everyone.

## Design

| Part | How |
|---|---|
| Content | Members pages are a Jekyll collection `members` (output under `/members/…`), kept in the private repo and copied into the build. They are not posts, so Chirpy's home list, search index (`search.json`), feed, sitemap, tag, category and archive pages, and related posts don't pick them up |
| Build and deploy | The private repo owns the deploy workflow: it checks out this repo and its own content, builds with `JEKYLL_ENV=production`, runs the same tests, and deploys `_site` to a Cloudflare Pages project with wrangler. Its logs stay private (a public repo's logs would show member page titles). This repo keeps its PR build and test of the public content, and on `main` asks the private repo to deploy (`repository_dispatch` with a token that can only do that) |
| Sign-in | Access application `Blog members` on `cloudutsuk.com/members` (path app), `allow: groups` with `[platform-admins, blog-admin, blog-viewer]`, in `infra-local/host/cloudflare/access.yaml`. Everything else on `cloudutsuk.com` stays public (no app) |
| Previews | `<project>.pages.dev` and `*.<project>.pages.dev` serve the members pages too, so an Access app covers those hostnames whole (admins only) |
| Menu | The members tab and links are shown only after sign-in: a small script requests a tiny protected file (`/members/whoami.json`); 200 shows them, a redirect to the login hides them. A "Sign in" link goes to `/members/` |
| PWA cache | `pwa.cache.deny_paths: ["/members"]`, so the service worker never caches members pages or the login redirect |
| Search engines | `robots.txt` disallows `/members/`; members pages get `noindex` |
| Domain | `cloudutsuk.com` attached to the Pages project (`pages-domains.yaml`), apex CNAME (proxied) to `<project>.pages.dev`; `www` redirects to the apex. GitHub Pages is switched off after the cut-over |
| Members | Keycloak group from `host/keycloak/configure-realm.sh` (add `blog` to its apps); add a person with `configure-realm.sh --grant blog-viewer <email>` after their first sign-in |

Local-only notes in the git-ignored `_posts/private/` stay as they are (never deployed). A note there can be
moved into the private repo when it should become a members page.

What stays the same: the public posts, URLs, Giscus comments, analytics, AdSense and the htmlproofer checks.

## Risks

- **The cut-over moves the live site.** Build and check everything on `<project>.pages.dev` first; the DNS
  change is the last step and is undone by pointing the apex record back to GitHub Pages.
- A members page put in this public repo by mistake is public. A test in this repo fails the build if anything
  under `_members/` or with `members` in its front matter is committed here.
- Cloudflare Pages free plan: 500 builds a month and 20,000 files per deployment. We build with Actions and
  upload with wrangler, so only the file limit matters; check the `_site` file count before the cut-over.

## Progress

| # | Step | Status | PRs | Left |
|---|---|---|---|---|
| 1 | Plan and decisions (this document) | In progress | | Merge |
| 2 | Private repo `blog-members` (infra-github) with the sample members page | Planned | | |
| 3 | Members collection, menu script, PWA deny path, robots, guard test in this repo | Planned | | |
| 4 | Deploy workflow in the private repo to a new Cloudflare Pages project; dispatch from this repo | Planned | | |
| 5 | Keycloak `blog-*` groups; Access apps for `cloudutsuk.com/members` and the `pages.dev` names | Planned | | |
| 6 | Check on `pages.dev`: public pages, members pages, sign-in and sign-out, menu, search has no members pages | Planned | | |
| 7 | Cut-over: attach `cloudutsuk.com`, switch DNS, `www` redirect, switch off GitHub Pages; update AGENTS.md, README and the workspace inventory | Planned | | |

### Waiting on the owner

- Go-ahead to create the private repo and to merge the PRs of steps 2–6 when green.
- Go-ahead for step 7 (the live DNS cut-over).
- Who to add to `blog-viewer`, once they have signed in once.
