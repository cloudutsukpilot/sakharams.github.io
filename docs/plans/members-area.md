# Plan: move cloudutsuk.com to Cloudflare Pages, with a members area

**Status:** Planned. Approach, audience and repo layout decided by the owner (2026-12-12); nothing built yet.

## Goal

1. Host the whole blog on **Cloudflare Pages** instead of GitHub Pages, with the same URLs and no visible change
   for readers, at **no extra cost**.
2. On top of that, a members area: pages under `/members/` that only signed-in members see. Everyone else keeps
   seeing the public blog.

## Decisions (owner, 2026-12-12)

| Question | Answer |
|---|---|
| How | Move the whole blog to Cloudflare Pages. Cloudflare Access protects `cloudutsuk.com/members` |
| Who | Members of a Keycloak group (new `blog-viewer`; `platform-admins` and `blog-admin` also get in), as in ADR 0078 |
| Where members pages live | This repo, made private, in a `_members/` folder. GitHub Pages was the only reason it was public; Giscus comments use a separate public repo, so they keep working |
| Which pages are protected | Everything under `/members/`: one Access rule, so a new members page is protected when it's published. Who may sign in is managed only in Keycloak |

Why it can't stay on GitHub Pages: GitHub Pages can't check a sign-in and its servers can be reached directly,
and Cloudflare Access only protects what Cloudflare serves. Hiding links with JavaScript is not access control.

## Cost: can it run for free?

Yes, if Cloudflare builds the site (proposed below). Checked 2026-12-12:

| Item | Free allowance | This site | Cost |
|---|---|---|---|
| Cloudflare Pages hosting | Unlimited requests and bandwidth for static files; 20,000 files a deployment; 25 MiB a file | about 3,200 files, 181 MB, largest file well under 25 MiB | $0 |
| Cloudflare Pages builds (Git integration) | 500 builds a month, one at a time, 20 min each | about 50 pushes to `main` and 20 pull requests a month; a build and test takes about 4 min | $0 |
| Custom domain, DNS, TLS | Included (100 custom domains a project) | `cloudutsuk.com`, `www` | $0 |
| Cloudflare Access (Zero Trust Free) | 50 seats; a seat is anyone who has signed in to any Access app, freed by removing the user or by seat expiry | the owner, family and a few members, shared with the other homelab Access apps | $0 while under 50 (check the seat count before adding members; seat 51 needs Pay-as-you-go, about $7 a user a month) |
| GitHub Actions | Public repos: free. Private repos: the org's monthly included usage ($12 of compute, about 2,000 Linux minutes) | This repo's workflow used about 1,450 minutes in November; the org's private repos already used about their whole allowance | **Would cost about $8–9 a month** if this repo went private and kept building on GitHub-hosted runners. Avoided by letting Cloudflare build |
| SonarCloud | Free for public projects only | | Dropped when the repo goes private (a static blog gains little from it) |

So the plan has Cloudflare Pages build, test and deploy from Git, and this repo's GitHub Actions workflow is
retired (or kept as a manual-only fallback). Fallback if Cloudflare's build doesn't work out: build on the
self-hosted `homelab` runner, which is free today (GitHub postponed its planned $0.002 a minute charge for
self-hosted runners; if it comes, about $3 a month at this usage).

## Design

### Part A: hosting move (public content only)

| Part | How |
|---|---|
| Pages project | New Cloudflare Pages project connected to this repo through Cloudflare's GitHub app (owner installs it on this repo only). Production branch `main`; every other branch and pull request gets a preview |
| Build | Build command runs `bundle exec jekyll b` with `JEKYLL_ENV=production`, then the custom tests and `tools/htmlproofer-parallel.rb`. A failed test fails the build, so nothing broken is deployed, as today. `RUBY_VERSION=3.3` in the project settings |
| Headers and redirects | `_headers` for cache and security headers; `_redirects` for anything GitHub Pages did on its own (`/index.html`, trailing slashes) |
| Previews | `<project>.pages.dev` and `*.<project>.pages.dev` behind an Access app (admins only), so previews aren't indexed or shared |
| Domain | `cloudutsuk.com` attached to the project (`infra-local/host/cloudflare/pages-domains.yaml`), apex CNAME (proxied) to `<project>.pages.dev`; `www` redirects to the apex |
| Switch-off | After the cut-over: GitHub Pages switched off, `CNAME` file and the Pages deploy jobs removed |

What stays the same: posts, URLs, Giscus comments, analytics, AdSense, the htmlproofer checks, the PWA.

### Part B: members area

| Part | How |
|---|---|
| Content | Jekyll collection `members` in `_members/` (output under `/members/…`). Not posts, so the home list, `search.json`, feed, sitemap, tags, categories, archives and related posts don't include them |
| Sign-in | Access app `Blog members` on `cloudutsuk.com/members` (path app), `allow: groups` with `[platform-admins, blog-admin, blog-viewer]`, in `infra-local/host/cloudflare/access.yaml`. The rest of `cloudutsuk.com` has no app and stays public |
| Menu | The members tab and links show only after sign-in: a script requests `/members/whoami.json`; 200 shows them, a redirect to the login hides them. A "Sign in" link goes to `/members/` |
| PWA cache | `pwa.cache.deny_paths: ["/members"]`, so the service worker never caches members pages or the login redirect |
| Search engines | `robots.txt` disallows `/members/`; members pages get `noindex` |
| Members | `blog` added to the apps in `host/keycloak/configure-realm.sh`; add a person with `configure-realm.sh --grant blog-viewer <email>` after their first sign-in |
| Guard | A test fails the build if a post has `members` in its front matter, or if a public page links into `/members/` content by mistake |

Local-only notes in the git-ignored `_posts/private/` stay as they are; one can be moved into `_members/` when it
should become a members page.

## Risks

- **The cut-over moves the live site.** Everything is checked on `<project>.pages.dev` first; the DNS change is
  the last step and is undone by pointing the apex record back to GitHub Pages (kept on until the new site has
  run for a week).
- **Repo goes private before any members page is committed**, never after: a page committed while it is public
  stays in its public history.
- Cloudflare's build image may need a Ruby or gem tweak to build Chirpy; found in step 2, before anything changes
  for readers.
- Access seats are shared with every other homelab Access app; check the count before inviting members.

## Progress

| # | Step | Status | PRs | Left |
|---|---|---|---|---|
| 1 | Plan, decisions and cost check (this document) | In progress | | Merge |
| 2 | Cloudflare Pages project with Git builds; build and tests pass on `pages.dev`; Access on `pages.dev` | Planned | | Owner installs Cloudflare's GitHub app on this repo |
| 3 | `_headers`, `_redirects`; compare every URL of the old and new site (sitemap crawl) | Planned | | |
| 4 | Cut-over: attach `cloudutsuk.com`, apex and `www` DNS, check | Planned | | Owner go-ahead |
| 5 | After a week: switch off GitHub Pages, retire the Actions deploy and SonarCloud; update AGENTS.md, README, the workspace inventory | Planned | | |
| 6 | Make this repo private | Planned | | Before step 7 |
| 7 | Members collection, menu script, PWA deny path, robots, guard test | Planned | | |
| 8 | Keycloak `blog-*` groups; Access app on `cloudutsuk.com/members`; seat count check | Planned | | |
| 9 | Check: public pages, members pages, sign-in and sign-out, menu, search and feed have no members pages | Planned | | |

### Waiting on the owner

- Go-ahead to build steps 2–3 and merge their PRs when green.
- Install Cloudflare's GitHub app on this repo only (step 2; the browser step is prepared, the owner clicks).
- Go-ahead for step 4 (the live DNS cut-over), and later step 6 (repo private).
- Who to add to `blog-viewer`, once they have signed in once.
