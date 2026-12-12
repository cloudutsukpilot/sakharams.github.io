---
layout: post
title: "RAG Platform: User Experience and Design"
date: 2026-12-11 00:04:00 +0530
categories: [projects, rag-platform]
tags: [Projects, RAG Platform, UX, Design]
description: "The RAG engine's user experience is an API response and, later, an operator console: citations, debug output and what a reader should see first."
project: rag-platform
project_step: 4
image:
  path: /assets/img/projects/rag-platform/04-user-experience-and-design.webp
  alt: "RAG Platform: User Experience and Design - Projects hero image"
---

The engine has no screen of its own yet, so its user experience is a JSON response: passages with titles, links,
headings and scores, and an answer whose `[1]` points at the first of them. Getting that shape right matters more
than any colour, because the portal chat, an agent's MCP tool and the future console all render it.

<!-- more -->

{% include project-nav.html %}

## Information architecture
{: #information-architecture }

A response is organised the way a reader checks an answer: the answer first (when asked), then the evidence.

| Field | What the reader gets |
|---|---|
| `answer.text` | The chat model's answer, citing passages as `[n]` |
| `passages[]` | Title, URL, heading path (`Post > Section`), score, the passage text |
| `retrieval` | What actually ran: `hybrid_rerank`, or `hybrid` when it fell back |
| `cache` | Whether the response came from the cache |
| `embedding_model` | The model and version that indexed and searched |
| `debug` | (`ops`, on request) each stage's candidates, ranks, scores and timings |

The console follows the same order: a playground (question, answer, passages), then the stages side by side, then
sources and runs.

## User flows
{: #user-flows }

{% include flow-anim.html id="projects/rag-platform/ops-query-flow" %}

The flow above is an `ops` query with the reranker, including the cache hit as a second mode. The `personal`
flow is shorter on purpose: no cache, no rerank, no answer, a filter the server builds from the user's token and
the hub's scope.

## Wireframes and prototypes
{: #wireframes-and-prototypes }

I skipped the wireframe and built the console's first version straight on the debug output, on 2026-12-12, before
the engine choice: the owner chose to build it now, and the stage view only reads field names that any engine kept
behind the same API would have to produce. It has four views:

- **Playground**: one `ops` question with the retrieval mode, top k, answer and cache switches. Below it the four
  stages side by side (dense, sparse, fused, reranked), each candidate with its rank and score, and a reranked one
  with its fused rank. Clicking a candidate highlights it in every column, which is the whole point: you see a
  passage climb from sparse #2 to reranked #1. Then the stage timings, the passages and, when asked, the answer.
- **Overview**: rag-api and rag-ingest ready or not, the `ops` point count, the latest run, and the `personal` space
  as a light and a count.
- **Sources**: each source's indexed commit, when it finished, documents and chunks; its documents page by page and
  one document's chunks with the vectors each has; "Re-index now" for those allowed to.
- **Runs**: the runs the console has seen.

Evaluation (the nightly scores) and live traffic come with their own steps.

## Visual design and design system
{: #visual-design-and-design-system }

The console is a small app of its own, linked from the portal and a Homarr tile, not a Backstage plugin, because it
holds server-side tokens. It is plain HTML, CSS and JavaScript served by its own backend: no build step, nothing
loaded from another origin, a strict Content-Security-Policy, and every value from the engine written as text, never
as HTML, because passages are untrusted. Neutral greys and one accent colour, close to the portal's. The
portal chat (task 102) lives inside Backstage and uses its design system.


## Interaction patterns
{: #interaction-patterns }

- **Ask, then inspect.** A question gives an answer; a toggle shows how it was found (the debug output).
- **Citations are links.** Every `[n]` opens the post at its section.
- **Fallbacks are visible.** If the reranker was cold, the response says `hybrid` instead of `hybrid_rerank`. It
  also names the fallback, `fallback: fused` (task 094; checked live on 2026-12-12).
- **Re-index is an explicit action** with its own role, never a side effect of a query.

## Responsive behavior
{: #responsive-behavior }

The API doesn't care about screens. The consumers do: Hermes answers on WhatsApp, so an answer must read well as a
short message with numbered links; the portal chat is a desktop panel; the console is a desktop tool for an
operator. I'd keep passage text short in the API (chunks are at most 1,500 characters) and let each client trim.

## Accessibility design
{: #accessibility-design }

For the console and the chat: answers and citations as text, not images; keyboard reachable controls; scores
shown as numbers, not only as bar lengths; colour never the only signal for a fallback or a cache hit. The debug
view's tables need proper headers so a screen reader can follow ranks across columns.

## Usability testing
{: #usability-testing }

The golden set is, in a sense, the usability test of retrieval: 52 questions written the way a reader would ask
them, half in the reader's own words. For the console, a simple test: can I find out why a specific question
returned the wrong post in under two minutes, using only the console?

> **TODO:** Who besides the owner will try the console and the portal chat before they're called done?
{: .prompt-warning }

## Content and messaging
{: #content-and-messaging }

Error messages say where and why, never the value: an invalid body is answered with the field and the rule, not
the text that was sent, so no question leaks into a log. Codes are stable and specific (`rerank_not_configured`,
`debug_not_available`, `personal_space_disabled`, `store_unavailable`), so a client can show a useful sentence.
The answer prompt asks the model to cite only the passages given and to say when they don't answer the question.

## Checklist
{: #checklist }

- [x] Response shape puts the answer first and the evidence next
- [x] Error codes are specific and leak no input
- [x] The query flow is drawn, cache hit included
- [x] Response names the fallback when the reranker was cold
- [ ] Console wireframe after ADR 0146
- [ ] Console UI stack chosen
- [ ] A usability check of the console with someone other than the owner

{% include project-nav.html %}
