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

The console, when it's built, follows the same order: a playground (question, answer, passages), then the stages
side by side, then sources and evaluation.

## User flows
{: #user-flows }

{% include flow-anim.html id="projects/rag-platform/ops-query-flow" %}

The flow above is an `ops` query with the reranker, including the cache hit as a second mode. The `personal`
flow is shorter on purpose: no cache, no rerank, no answer, a filter the server builds from the user's token and
the hub's scope.

## Wireframes and prototypes
{: #wireframes-and-prototypes }

There are none yet, and I'd rather not draw the console before the engine choice (Phase 5), because its stage view
reads the debug output, whose shape could change with Haystack. What exists is the API contract and the debug
output's shape, which is the console's real prototype: every view planned (playground, overview, sources,
evaluation, live traffic) is a rendering of a field that already exists.

> **TODO:** A first wireframe of the console's stage view (dense, sparse, fused, reranked columns) once ADR 0146
> is accepted.
{: .prompt-warning }

## Visual design and design system
{: #visual-design-and-design-system }

The console is planned as a small app of its own, linked from the portal and a Homarr tile, not as a Backstage
plugin, because it holds server-side tokens. It should borrow the portal's look rather than invent one. The
portal chat (task 102) lives inside Backstage and uses its design system.

> **TODO:** Which UI stack for the console: the wardens console's stack, or plain server-rendered pages?
{: .prompt-warning }

## Interaction patterns
{: #interaction-patterns }

- **Ask, then inspect.** A question gives an answer; a toggle shows how it was found (the debug output).
- **Citations are links.** Every `[n]` opens the post at its section.
- **Fallbacks are visible.** If the reranker was cold, the response says `hybrid` instead of `hybrid_rerank`. It
  should also name the fallback; today it says `fallback: null` while the log records it (task 094).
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
- [ ] Response names the fallback when the reranker was cold
- [ ] Console wireframe after ADR 0146
- [ ] Console UI stack chosen
- [ ] A usability check of the console with someone other than the owner

{% include project-nav.html %}
