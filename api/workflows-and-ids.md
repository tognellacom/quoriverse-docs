# Flows, runs and ids

## Flows

A flow is a ready-made creator workflow. List them with `GET /workflows`; `GET /workflows/{id}` shows the input fields.

| Id | What it does |
| --- | --- |
| `creator-post` | Hook, caption, hashtags and short-video script per channel, plus image brief and images |
| `weekly-plan` | 5-7 posts, one per day |
| `carousel-post` | 5-8 slides with text and images |
| `repurpose-content` | Turns an article, link or transcript into several posts (alias: `content-recycling`) |
| `product-package` | Product texts and images for a shop |

`product-copy` and `product-photos` are parts of `product-package` and cannot be started on their own.
Your own flows (chains) appear with the id `chain-<name>`; starting them through the API is not available yet.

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
