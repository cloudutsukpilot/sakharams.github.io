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
| Where members pages live | **This repo, made private**, in a `_members/` folder (owner, 2026-12-12). GitHub Pages was the only reason it was public; Giscus comments use a separate public repo, so they keep working |

Why the blog can't stay as it is:

- This repo is public. A page committed here can be read on GitHub whether or not the site hides it, so the
  repo is made private before any members page is committed.
- GitHub Pages can't check a sign-in, and its servers can be reached directly. Cloudflare Access only protects
  what Cloudflare serves, so the site has to be served by Cloudflare.
- Hiding links with JavaScript is not access control: the HTML would still be sent to everyone.

## Design

| Part | How |
|---|---|
| Content | Members pages are a Jekyll collection `members` in `_members/` (output under `/members/…`). They are not posts, so Chirpy's home list, search index (`search.json`), feed, sitemap, tag, category and archive pages, and related posts don't pick them up |
| Build and deploy | `pages-deploy.yml` keeps its build and tests (PRs and `main`); on `main` it deploys `_site` to a Cloudflare Pages project with wrangler instead of GitHub Pages. With the repo private, its logs and the SonarQube scan are private too |
| Sign-in | Access application `Blog members` on `cloudutsuk.com/members` (path app), `allow: groups` with `[platform-admins, blog-admin, blog-viewer]`, in `infra-local/host/cloudflare/access.yaml`. Everything else on `cloudutsuk.com` stays public (no app) |
| Previews | `<project>.pages.dev` and `*.<project>.pages.dev` serve the members pages too, so an Access app covers those hostnames whole (admins only) |
| Menu | The members tab and links are shown only after sign-in: a small script requests a tiny protected file (`/members/whoami.json`); 200 shows them, a redirect to the login hides them. A "Sign in" link goes to `/members/` |
| PWA cache | `pwa.cache.deny_paths: ["/members"]`, so the service worker never caches members pages or the login redirect |
| Search engines | `robots.txt` disallows `/members/`; members pages get `noindex` |
| Domain | `cloudutsuk.com` attached to the Pages project (`pages-domains.yaml`), apex CNAME (proxied) to `<project>.pages.dev`; `www` redirects to the apex. GitHub Pages is switched off after the cut-over |
| Members | Keycloak group from `host/keycloak/configure-realm.sh` (add `blog` to its apps); add a person with `configure-realm.sh --grant blog-viewer <email>` after their first sign-in |

Local-only notes in the git-ignored `_posts/private/` stay as they are (never deployed). A note there can be
moved into `_members/` when it should become a members page.

What stays the same: the public posts, URLs, Giscus comments, analytics, AdSense and the htmlproofer checks.

## Risks

- **The cut-over moves the live site.** Build and check everything on `<project>.pages.dev` first; the DNS
  change is the last step and is undone by pointing the apex record back to GitHub Pages.
- A members page written as a post by mistake is public. A test fails the build if a post has `members` in its
  front matter, or if a `_members/` page is linked from a public page.
- Private repo costs: Actions minutes on private repos count against the free 2,000 a month (the build takes
  a few minutes; move it to the self-hosted `homelab` runner if it adds up), and SonarCloud's free plan covers
  public projects only, so the scan moves to the homelab SonarQube or is dropped.
- Cloudflare Pages free plan: 500 builds a month and 20,000 files per deployment. We build with Actions and
  upload with wrangler, so only the file limit matters; check the `_site` file count before the cut-over.

## Progress

| # | Step | Status | PRs | Left |
|---|---|---|---|---|
| 1 | Plan and decisions (this document) | In progress | | Merge |
| 2 | Deploy to a new Cloudflare Pages project with wrangler (public content only, GitHub Pages still live) | Planned | | |
| 3 | Members collection, menu script, PWA deny path, robots, guard test | Planned | | |
| 4 | Make this repo private (in infra-github if it manages it); SonarQube decision | Planned | | Before the first members page is committed |
| 5 | Keycloak `blog-*` groups; Access apps for `cloudutsuk.com/members` and the `pages.dev` names | Planned | | |
| 6 | Check on `pages.dev`: public pages, members pages, sign-in and sign-out, menu, search has no members pages | Planned | | |
| 7 | Cut-over: attach `cloudutsuk.com`, switch DNS, `www` redirect, switch off GitHub Pages; update AGENTS.md, README and the workspace inventory | Planned | | |

### Waiting on the owner

- Go-ahead to build steps 2–6 and merge their PRs when green, including making this repo private (step 4).
- Go-ahead for step 7 (the live DNS cut-over).
- Who to add to `blog-viewer`, once they have signed in once.
