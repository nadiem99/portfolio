# GiftScout — Demo Cut

**Goal:** a demo you can build in a weekend, screen-record in 60 seconds, and
post as "Instagram should ship this feature." Not production. The full
requirements/architecture live in [DESIGN.md](./DESIGN.md); this doc is the
radically simplified version optimized for (1) build simplicity, (2) zero user
friction, (3) LinkedIn-video shareability.

---

## 1. The whole product is three steps

```
[1] Drop screenshots        [2] Watch it "get" them       [3] Get gifts
    of their following          interest profile              cards with price,
    list (from your own         appears as animated           reason, and a
    Instagram app)              chips with evidence           real buy link
```

No login. No OAuth. No account. One page. The user does the one thing Instagram
already lets every user do — open someone's following list — and screenshots it.
The agent does everything else.

**Inputs, total:** screenshots (1–5), a budget slider, and an optional occasion
chip (birthday / holiday / just because). Nothing else. Every additional field
is friction; cut it.

## 2. Why this cut wins on all three criteria

1. **Simple to build:** one page, one API route, ~2 model calls. No platform
   APIs, no scraping, no data pipeline, no database (nothing needs to persist —
   a demo run is ephemeral by design, which also neatly handles the privacy
   story).
2. **Frictionless:** screenshots are the lowest-friction data transfer that
   exists on mobile — everyone knows how. Compare: "connect your Instagram"
   (scary, and technically impossible anyway per DESIGN.md §2).
3. **Shareable:** the video has a natural three-act arc with a visible "wow"
   moment (interest chips materializing from raw screenshots), and the framing
   — *"Instagram has this data and should build this feature"* — gives the post
   a thesis, not just a demo. The API limitations from DESIGN.md become the
   *content of the post*: "I had to use screenshots because Instagram's API
   won't even tell you who *you* follow. Meta, this is a gifting product
   begging to exist."

## 3. Build spec

**Stack:** Next.js (one route in this portfolio or a tiny standalone app),
single API route, Claude API.

**Pipeline (one API route, streamed to the client):**

1. **Extract + infer (1 multimodal call):** send screenshots to Claude with
   vision → return JSON: extracted handles, each classified (brand / creator /
   niche), clustered into 3–5 interest themes with confidence + which handles
   are the evidence. One call does OCR, enrichment, and inference — at demo
   scale there's no need for the separate stages in DESIGN.md §4.
2. **Ideate + link (1 call with web search enabled):** interests + budget →
   6–8 gift ideas, each with a one-line rationale citing the evidence
   ("because she follows @eastfork and two other ceramics accounts") and a
   real product link found via web search, price-checked against the budget.
3. **Stream** both stages to the UI so the demo shows live progress instead of
   a spinner — critical for the video.

**UI beats (this is what the video actually films):**

- Drop zone → screenshot thumbnails land with a satisfying stack animation.
- Extracted handles tick in as small avatars/pills (progress you can *see*).
- Interest chips animate in, sized by confidence, each expandable to show
  "evidence: @handle, @handle, @handle."
- Gift cards flip in: image, price, merchant, the rationale line, "Find it →".
- A shareable summary card at the end ("For Sarah · $50–100 · 8 ideas").

**Corners deliberately cut (fine for a demo):**

- No link validation — spot-check the links before recording instead.
- No product images beyond what search returns / a favicon-and-text card.
- No feedback loop, no regeneration, no persistence, no auth, no rate limiting.
- Handle-extraction errors don't matter; the model skips what it can't read.

## 4. The 60-second video storyboard

| t | Shot | Line |
|---|---|---|
| 0–8s | Phone: scrolling someone's following list in Instagram | "Instagram knows exactly what your sister wants for her birthday. They just haven't built the feature." |
| 8–15s | Screenshot the list, AirDrop to laptop, drag into GiftScout, set budget | "So I built it. You screenshot who they follow…" |
| 15–30s | Handles tick in, interest chips bloom | "…and an agent works out who they are. Ceramics. Pilates. Scandi interiors. It cites its sources." |
| 30–45s | Gift cards appear; click one through to a real product page | "Then it finds real gifts in your budget — with the reason attached to each one." |
| 45–60s | Cut back to face / summary card | "Instagram's API won't even give *you* your own following list — this took screenshots and two model calls. Meta: this is a feature, ship it." |

## 5. Sequencing

1. API route with the two model calls, tested on real screenshots (hardest
   part is prompt-tuning the extraction call — budget most time here).
2. The one-page UI with streaming states.
3. Polish only the beats the camera sees (animations for steps in §3-UI).
4. Record with a real recipient (with their blessing) — authentic beats staged.
