# Flows, runs and ids

## Flows

A flow is a ready-made creator workflow. List them with `GET /workflows`; `GET /workflows/{id}` shows the input fields.

| Id | What it does |
| --- | --- |
| `creator-post` | Hook, caption, hashtags and short-video script per channel, plus image brief and images |
| `weekly-plan` | 5-7 posts, one per day |
| `carousel-post` | 5-8 slides with text and images |
| `channel-profile` | Profile picture, banner, bio, name ideas and link text for the channels of a brand, in each platform's format and limits |
| `blog-article` | SEO blog article: keyword research, outline (approval), article (approval), export as Markdown or HTML (`/runs/{id}/export?format=markdown`, `html`, `json` or `text`, `&jsonld=1`) |
| `repurpose-content` | Turns an article, link or transcript into several posts (alias: `content-recycling`) |
| `product-package` | Product texts and images for a shop |

`product-copy` and `product-photos` are parts of `product-package` and cannot be started on their own.
Your own flows (chains) appear with the id `chain-<name>`; starting them through the API is not available yet.

## Carousel formats

`carousel-post` accepts an optional `input.format` (REST `POST /runs` and MCP `start_run`). The default is `auto`: the structure step picks the format from the topic (unknown picks fall back to `tips`). Any other value fixes the slide order; an unknown value is rejected with `400 invalid_format`. The result (`format`) shows the format that was used.

| Format id | Slide order |
|---|---|
| `how-to` | title, material, steps (in order), result, call to action |
| `recipe` | title, ingredients with quantities, preparation steps, serving, call to action |
| `tips` | title, strongest tip, further tips, saveable checklist, call to action |
| `before-after` | problem, before, what changed, after, call to action |
| `myth-fact` | title, myth/fact pairs, conclusion, call to action |
| `problem-solution` | pain point, cause, solution, proof, call to action |
| `comparison` | title, A vs. B per criterion, recommendation, call to action |
| `story` | hook, starting point, turning point, lesson, call to action |

Repeating parts (steps, tips, pairs, criteria) fill the chosen number of slides.

## Ids are stable

Flow ids, brand ids, channel ids and run ids never change. Store them in your automation.
Channel ids come from `GET /brands/{id}/channels` and go into `input.channels`.

## Run lifecycle

```
queued → running → awaiting_approval → completed
                 ↘ failed              ↘ rejected
```

`POST /runs` answers `202` immediately. Poll `GET /runs/{id}`; the result is readable (`GET /runs/{id}/result`)
once the run is `awaiting_approval` or `completed`. Nothing is published without approval, see [Approval](approval.md).
