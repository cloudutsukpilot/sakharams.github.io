---
layout: post
title: "Building a Web UI That Feels Fast: Navigation, Tabs, Lazy Loading and Parallel Requests"
date: 2026-11-26 12:00:00 +0530
categories: [Programming]
tags: [BestPractices, WebUI, Performance, UX, Accessibility, Frontend]
image: /assets/img/programming/web-ui-best-practices-navigation-and-performance.webp
description: Practical UI best practices for navigation, tabs, lists, lazy loading, pagination and parallel requests, with the performance lessons that make a page feel fast.
mermaid: true
---

You open a page that should show ten rows of data, and you wait. The sidebar is there, the tabs are there, the
header has your avatar, and the list area is an empty box for what feels like forever. Nothing is broken. Every
request returns 200. The page is just slow in a way no single line of code explains. This post covers the
practices I use to design a web UI that's easy to find your way around and that *feels* fast: how to structure
navigation, when tabs help, how to load long lists, and how to stop requests from queueing behind each other.
It's general on purpose. The examples are vanilla JavaScript and HTTP, so they carry over to React, Vue,
Svelte or whatever your team uses.

<!-- more -->

## Start with a time budget, not a framework

Before you argue about component libraries, decide how fast the page has to be. Two sets of numbers are
worth knowing by heart.

The first is Jakob Nielsen's three response-time limits, which go back to research from the 1960s and still
hold up:

| Delay | What the user experiences |
|---|---|
| 0.1 s | The interface reacts "instantly"; it feels like direct manipulation |
| 1 s | They notice the wait but keep their train of thought |
| 10 s | Attention is gone; they switch to something else |

The second is Google's Core Web Vitals, measured at the 75th percentile of real page loads:

| Metric | Measures | Good | Poor |
|---|---|---|---|
| LCP (Largest Contentful Paint) | When the main content shows | ≤ 2.5 s | > 4 s |
| INP (Interaction to Next Paint) | How quickly the page reacts to clicks and taps | ≤ 200 ms | > 500 ms |
| CLS (Cumulative Layout Shift) | How much things jump around while loading | ≤ 0.1 | > 0.25 |

For an internal tool or a dashboard, my rule of thumb is simple: the thing the user came for should be on
screen within a second on a normal connection, and every click should give *some* visible response within
100 ms, even if it's only a pressed state or a "Loading…" label. Write that down, because every later decision
(page size, what loads first, what can wait) falls out of it.

> A budget turns "it feels slow" into a bug report: "the list's first row paints at 4.1 s against a 1 s budget".
{: .prompt-tip }

## Navigation: a sidebar for places, tabs for views of one place

Most apps that grow past five screens end up with two levels of navigation. Get the split right and people
stop getting lost.

### The sidebar holds the top-level places

Nielsen Norman Group's guidance on vertical navigation is that a left-side menu scales well (you can add items
without redesigning the header), it's easy to scan, and users know the pattern. Its cost is screen space: a
sidebar lowers the content-to-chrome ratio. So:

- **Keep it to the top-level places** (Today, Applications, Profile, Settings), each a noun the user would use.
  Five to eight items is comfortable; past ten, group them.
- **Let it collapse to icons** on medium screens and remember the user's choice. An icon-only rail still
  needs text labels for screen readers and a tooltip on hover.
- **On a phone, swap it for a bottom bar** with the four or five most used places and a "More" entry. A
  hamburger menu hides navigation behind a tap; a bottom bar keeps it under the thumb.
- **Show where the user is.** Highlight the current item and set `aria-current="page"` on it.

### Tabs split one place into views

Inside a place, tabs separate views of the same thing: Profile → About, Resumes, Facts; Applications →
Review, Applied, Closed. Tabs work when the views are siblings, the user switches between them often, and
each has the same weight. They work badly as a substitute for a wizard (steps have an order; tabs don't) or
for content the user needs to compare side by side.

```mermaid
%%{init: {"themeVariables": {"fontSize": "14px"}, "flowchart": {"useMaxWidth": false, "nodeSpacing": 30, "rankSpacing": 40, "padding": 8, "wrappingWidth": 150}}}%%
flowchart TB
  subgraph S["Sidebar: places"]
    direction LR
    A[Today] --- B[Applications] --- C[Profile] --- D[Settings]
  end
  subgraph T["Tabs: views of Profile"]
    direction LR
    E["#/profile/about"] --- F["#/profile/resumes"] --- G["#/profile/facts"]
  end
  S --> T
```

Three rules I don't bend on:

1. **Every tab has its own URL.** `#/profile/resumes` or `/profile/resumes`, not a tab index in component
   state. Users bookmark, share and press Back; a tab that disappears on refresh feels broken.
2. **Two levels, at most.** Sidebar, then tabs. If a tab needs its own tabs, the information architecture
   is wrong; split the place instead.
3. **Use the ARIA tabs pattern.** `role="tablist"`, `role="tab"` with `aria-selected`, and `role="tabpanel"`.
   The W3C Authoring Practices pattern puts one tab in the Tab order and moves between tabs with the arrow
   keys (a "roving tabindex"), with Home and End for the first and last. Chrome's guidance is to let selection
   follow focus by default, so arrowing to a tab opens it.

```html
<div role="tablist" aria-label="Profile">
  <a role="tab" href="#/profile/about" aria-selected="true" tabindex="0">About</a>
  <a role="tab" href="#/profile/resumes" aria-selected="false" tabindex="-1">Resumes</a>
  <a role="tab" href="#/profile/facts" aria-selected="false" tabindex="-1">Facts</a>
</div>
```

On a narrow phone a row of tabs overflows. Let the tab list scroll sideways with the selected tab scrolled
into view, rather than wrapping onto three lines or hiding tabs in a "More" menu nobody opens.

## A small design system beats a large component library

You don't need a big framework to look consistent. You need a handful of decisions written down once:

- **Tokens** for colour, spacing, radius and type sizes as CSS custom properties, with a dark and a light
  value for each colour.
- **One icon set**, used everywhere, with the same stroke and size.
- **A few shared components**: button, badge, card, list row, empty state, toast. Each has one way to look
  busy, disabled and failed.

Then test it where it breaks. I check every screen at three widths (a 360 px phone, a 390 px phone and a
desktop), in both colour schemes, and run an automated accessibility check (axe) in the same script. Most
layout bugs I've seen show up only at 360 px, where a long word or a row of tabs pushes the page sideways.

## Show the state, not only the action

A subtle source of confusion: a card that always offers the fix, whether or not anything is broken. Picture a
"Reconnect" button permanently sitting beside an integration that works fine. Users read the button as a
warning and keep pressing it.

Show the state first ("✓ Connected", "Last sync 10:42"), and offer the action only when it applies:

```js
const status = integration.problem
  ? el("span", { class: "badge warn" }, "Connection problem")
  : el("span", { class: "badge ok" }, "Connected");
const fix = integration.problem && el("a", { href: "/connect", class: "button" }, "Reconnect");
```

That needs the backend to *know* the state. "Connected" often only means "we have a token". The real signal is
whether the last background job using it succeeded, so record failures somewhere the UI can read.

## Long lists: pagination, infinite scroll or "load more"

This is where most of the speed goes. Fetching a few hundred rows to show the first ten costs you on the
server, over the wire and in the browser.

| Pattern | Good for | Watch out for |
|---|---|---|
| Numbered pages | Search results, tables, anything people compare or come back to | An extra click per page; a total count can be expensive |
| Infinite scroll | Feeds people browse without a goal | Unreachable footer, lost position on Back, hard to find an item again |
| Load more button | Most work lists | One click per batch |
| **Lazy load plus a button** | Work queues, inboxes, dashboards | Needs care with refreshes and duplicates |

NN/g's position is that infinite scrolling lowers interaction cost but suits only some sites, and that a
Load More button or pagination is often the better fit. Baymard's e-commerce testing found "load more" combined
with lazy loading worked better than either pure pattern. My default for work lists is the hybrid: load a
small page (10 to 25 rows), then load the next page **automatically when the end of the list scrolls into
view**, with a visible "Show 10 more" button that does the same thing. The button keeps it usable by keyboard,
with assistive tech, and when the observer doesn't fire.

```js
const PAGE = 10;
let rows = [], total = 0, generation = 0;

async function load() {                     // first page, or a refresh
  const mine = ++generation;                // a newer load makes older replies stale
  const res = await fetch(`/items?limit=${Math.max(PAGE, rows.length)}&offset=0`);
  if (mine !== generation) return;
  rows = await res.json();
  total = Number(res.headers.get("X-Total-Count"));
  draw();
}

async function loadMore() {
  const mine = generation;
  const res = await fetch(`/items?limit=${PAGE}&offset=${rows.length}`);
  if (mine !== generation) return;
  const seen = new Set(rows.map((r) => r.id));
  rows = [...rows, ...(await res.json()).filter((r) => !seen.has(r.id))];  // no row twice
  draw();
}

function draw() {
  list.replaceChildren(...rows.map(renderRow));
  if (rows.length >= total) return;
  const more = document.createElement("button");
  more.textContent = `Show ${Math.min(PAGE, total - rows.length)} more`;
  more.onclick = () => { more.disabled = true; loadMore(); };
  list.append(more);
  new IntersectionObserver((e) => e[0].isIntersecting && !more.disabled && more.click(),
                           { rootMargin: "200px" }).observe(more);
}
```

Three details in there are the ones people miss:

- **A refresh keeps the user's place.** After an action (approve, delete) the list reloads as many rows as
  were showing, not just the first page, so the user isn't thrown back to the top.
- **Rows can move between requests.** With offset paging, an item approved on page one shifts everything up by
  one, and the next page can repeat a row. Deduplicate by ID.
- **Stale responses lose.** If the user switches tabs while a slow request is in flight, the old reply must
  not overwrite the new view. A generation counter (or an `AbortController`) handles it.

### Make the API page too

Paging in the browser while the server still reads everything only moves the problem. The API should take
`limit` and `offset` (or a cursor), return only that page, and put the total in a header such as
`X-Total-Count`.

Offset paging is easy and supports "page 7 of 20", but the database still walks past every skipped row, and
inserts between requests cause skips and repeats. Cursor (keyset) paging (`WHERE created_at < :last_seen
ORDER BY created_at DESC LIMIT 10`) stays fast on deep pages and is stable under writes, at the cost of
random access. For a work queue of a few hundred rows, offset is fine. For anything that grows without bound,
use a cursor. I covered API conventions in more depth in [REST API design](/posts/communication/api/rest-api/).

The bigger win is usually **doing expensive work only for the rows you return**. If the list is sorted by a
column on the main table, you don't need to join scores, related records or computed badges for every row
just to sort it. Sort and count on the cheap columns, slice the page, then enrich only those ten. Fetch only
the columns the list shows too: a `description` column holding a full document can dominate the payload.

## Stop the waterfall: load in parallel

A request waterfall is when request B waits for request A even though it doesn't need A's answer. It's the
most common reason a page is slow when every endpoint is "fast enough" on its own.

```mermaid
%%{init: {"themeVariables": {"fontSize": "14px"}, "flowchart": {"useMaxWidth": false, "nodeSpacing": 30, "rankSpacing": 40, "padding": 8, "wrappingWidth": 150}}}%%
flowchart TB
  subgraph W["Waterfall: the list waits for the counts"]
    direction LR
    W1["GET /stats"] --> W2["GET /items"] --> W3[List painted]
  end
  subgraph P["Parallel: the list paints first"]
    direction LR
    P1["GET /stats"] --> P3[Counts filled in]
    P2["GET /items"] --> P4[List painted]
  end
  W ~~~ P
```

A typical waterfall looks innocent in code:

```js
// Waterfall: the list waits for the counts it doesn't need
const stats = await api("/stats");
renderTabs(stats);
const items = await api("/items?limit=10");
renderList(items);
```

Start both, then render each part when its data arrives:

```js
// Parallel: the list paints as soon as it's ready; the counts fill in after
const stats = api("/stats").then(renderTabs);
renderList(await api("/items?limit=10"));
await stats;
```

Use `Promise.all` when you genuinely need everything before drawing, and the pattern above when parts of the
page are independent. The same applies on the server: if a handler makes four independent database calls,
run them concurrently (`asyncio.gather`, `Promise.all`, goroutines) instead of one after another. When each
round trip to a remote database costs a few hundred milliseconds, four sequential calls are a second gone.

> Parallel requests help only when they're independent. If B needs A's result, the fix is to change the API so
> one request returns both, not to fire B early with a guess.
{: .prompt-warning }

## Lazy load everything below the fold, but not the hero

Lazy loading isn't only for lists. Images, iframes, charts and heavy panels below the visible area can wait.
`loading="lazy"` on `<img>` and `<iframe>` is a web standard supported by all major browsers. The web.dev
guidance has one important exception: **don't lazy load the image that's likely your LCP element** (the hero
or the first card's image). Lazy images wait for layout before they're fetched, so lazy loading the hero makes
LCP worse.

For non-image content (a chart library, a rich editor, a rarely used settings panel), load the code when the
user opens it with a dynamic `import()`. And reserve space for anything that arrives late (set `width` and
`height` on images, a minimum height on panels) so it doesn't push content down and hurt CLS.

## Make waiting feel shorter

Some waits you can't remove. You can make them less painful:

- **Skeleton screens** for waits of roughly 1 to 10 seconds. NN/g recommends skeletons that show the
  page's real structure (rows, cards) rather than a frame that's really just a spinner, and says that under
  a second you don't need any loading indicator.
- **Render what you have.** Show the shell, the navigation and cached data immediately and fill in the rest.
- **Optimistic updates** for actions that almost always succeed: move the card when the user drags it, then
  roll back with a message if the server says no.
- **Disable and relabel the button you pressed** ("Saving…") so a double click doesn't send two requests.

## One source of truth for what the user sees

Here's a lesson that isn't about speed. If a screen shows a *preview* of something that's also exported (a
document, a report, an email, a PDF), build both from the same structure. When the on-screen preview and the
exported file are rendered by two different code paths, they drift: a heading style changes in one, a
table renders in the other, and the user stops trusting the preview.

Parse the data once into a neutral model (blocks, rows, sections), then have one renderer per target that
draws the same model. A test that renders a sample through both and compares the visible text keeps them
honest.

## Measure before you optimise

Guessing which request is slow wastes days. The browser already records every request's timing. Run this in
the DevTools console on the slow page:

```js
performance.getEntriesByType("resource")
  .filter((r) => r.initiatorType === "fetch")
  .map((r) => ({
    url: r.name.split("?")[0],
    startedAt: Math.round(r.startTime),          // when it began, after page start
    total: Math.round(r.duration),
    serverWait: Math.round(r.responseStart - r.requestStart),  // time to first byte
    kb: Math.round(r.decodedBodySize / 1024),
  }));
```

It tells you three different things:

- If one request's `startedAt` is roughly another's `startedAt + total`, you have a **waterfall**.
- If `serverWait` is most of `total`, the **server** is slow. Profile the handler: count the database round
  trips and time each one.
- If `kb` is large, you're sending **too much**. Page it, or drop columns the view doesn't use.

Then fix the biggest one, measure again, and stop when you're inside the budget.

## Common pitfalls

- **Paging in the browser only.** The UI shows ten rows; the API still returns five hundred.
- **A counts endpoint that blocks the page.** Badge counts are nice to have. Never make the main content
  wait for them.
- **Lazy loading the LCP image.** It feels like an optimisation and makes the main metric worse.
- **Tabs without URLs.** Refresh resets the view, Back leaves the page, and nobody can share a link.
- **Infinite scroll on a page with a footer or a "go back to where I was" need.** Use a button or pages.
- **Actions shown regardless of state.** A permanent "Reconnect" or "Retry" reads as a permanent error.
- **Testing only on your own laptop.** Check a 360 px phone, a slow network profile and dark mode before you
  call a screen done.

## A checklist to keep

| Area | Check |
|---|---|
| Budget | Main content in ≤ 1 s; every click visibly responds in ≤ 100 ms; LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1 |
| Navigation | Sidebar for places, tabs for views, two levels at most, a URL per tab, `aria-current` on the current item |
| Tabs | ARIA tabs pattern, arrow keys, horizontal scroll on phones |
| Lists | Small pages from the API, lazy load with a visible button, dedupe, keep position on refresh |
| API | `limit`/`offset` or a cursor, total in a header, list columns only, enrich only the page |
| Requests | Independent requests in parallel, server-side calls concurrent, stale responses dropped |
| Loading | Lazy below the fold, never the LCP image, space reserved, skeletons for 1 to 10 s waits |
| State | Show status first; offer fixes only when something's wrong |
| Quality | Three widths, two colour schemes, axe in CI |

## Conclusion

A fast-feeling UI is mostly a set of small, boring decisions: fewer rows per request, no request waiting on
one it doesn't need, clear places and views, and honest status. None of it needs a new framework. Pick your
slowest screen, run the timing snippet above, and fix the biggest bar first. If you're setting up a new
project, the [project setup best practices](/posts/programming/project-setup-best-practices-python-go-java/)
post covers the decisions to make before the first screen exists.

## References

- [Core Web Vitals thresholds (web.dev)](https://web.dev/articles/defining-core-web-vitals-thresholds)
- [The 3 response time limits (Nielsen Norman Group)](https://www.nngroup.com/videos/3-response-time-limits-interaction-design/)
- [Website response times (Nielsen Norman Group)](https://www.nngroup.com/articles/website-response-times/)
- [Left-side vertical navigation on desktop (Nielsen Norman Group)](https://www.nngroup.com/articles/vertical-nav/)
- [Infinite scrolling tips (Nielsen Norman Group)](https://www.nngroup.com/articles/infinite-scrolling-tips/)
- [Infinite scrolling: when to use it (Nielsen Norman Group)](https://www.nngroup.com/videos/infinite-scrolling-when/)
- [Skeleton screens (Nielsen Norman Group)](https://www.nngroup.com/articles/skeleton-screens/)
- [Load more vs pagination vs infinite scrolling (Baymard Institute)](https://baymard.com/blog/external-load-more-vs-pagination-vs-infinite-scrolling)
- [Tabs pattern (W3C WAI-ARIA Authoring Practices)](https://www.w3.org/WAI/ARIA/apg/patterns/tabs/)
- [Tabbed interfaces (Chrome for Developers)](https://developer.chrome.com/docs/modern-web-guidance/guides/ui-components/tabs)
- [Lazy load images and iframes (web.dev)](https://web.dev/learn/performance/lazy-load-images-and-iframe-elements)
- [The performance effects of too much lazy loading (web.dev)](https://web.dev/articles/lcp-lazy-loading)
- [Avoid chaining critical requests (DebugBear)](https://www.debugbear.com/blog/avoid-chaining-critical-requests)
- [Cursor vs offset pagination (Sentry)](https://blog.sentry.io/paginating-large-datasets-in-production-why-offset-fails-and-cursors-win)
