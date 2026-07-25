# GiftScout — Demo Cut

**Goal:** a demo you can build in a weekend, screen-record in 60 seconds, and
post as "Instagram should ship this feature." Not production. The full
requirements/architecture live in [DESIGN.md](./DESIGN.md); this doc is the
radically simplified version optimized for (1) build simplicity, (2) zero user
friction, (3) LinkedIn-video shareability.

---

## 1. The whole product is three steps

```
[1] Type their handle       [2] Watch it "get" them       [3] Get gifts
    + set a budget.             agent browses their          cards with price,
    That's the entire           following list; interest     reason, and a
    user input.                 chips appear with evidence    real buy link
```

No screenshots. No manual work. The user types `@handle`, and the agent drives
the user's own logged-in browser session — invisibly — to read the recipient's
following list, exactly as the user could do by hand. Everything downstream
(interest inference, gift ideation, product links) is automatic.

**Inputs, total:** a handle, a budget slider, and an optional occasion chip
(birthday / holiday / just because). Nothing else. Every additional field is
friction; cut it.

**Fallback flow:** screenshot upload (drop screenshots of the following list,
multimodal model extracts handles). Keep it in the UI — it covers the cases
where automation breaks (session expired, Instagram challenge, markup change)
and it's the path that works for anyone without the local app.

## 2. Primary flow: automated browser capture

### 2.1 How it works

- The app runs **Playwright with a persistent browser profile** in which the
  user has logged into Instagram once (a one-time setup step: "log in in this
  window, then never again"). The session cookie persists in the profile
  directory, so subsequent runs need no login.
- On each run: navigate to `instagram.com/<handle>` → open the **Following**
  modal → scroll it.
- **Don't OCR screenshots or scrape the DOM — intercept the network responses.**
  The Following modal is fed by paginated JSON responses (username, full name,
  profile-pic URL, verified flag). Listening to those via Playwright's response
  hooks yields clean structured data with no OCR and no CSS-selector brittleness
  for the list items. The only selector you need is the one that opens the modal
  and triggers scroll.
- **Cap at ~100–150 followed accounts.** That's plenty of signal for gift
  inference; scrolling an entire multi-thousand list multiplies risk and time
  for zero product gain.
- Runs **headed but hidden** (window positioned offscreen / minimized), *not*
  headless — headless fingerprints are far easier for Instagram to detect. The
  user never sees the browser working; the app UI shows friendly progress
  instead ("reading the list… found 84 accounts…").
- **Human-ish pacing:** randomized scroll intervals (e.g. 400–1200ms), a
  natural number of scroll steps, no burst requests. Slower than a scraper on
  purpose.

### 2.2 The tradeoffs (and why they're acceptable for a demo)

- **This is logged-in automation — the ToS gray zone.** The 2024 Bright Data
  ruling protected *logged-out* public scraping; this is the user's real account
  driving a browser, which Instagram's terms do restrict and their systems try
  to detect. Worst case is a temporary action-block or checkpoint on the user's
  account, not legal exposure. For a personal, low-volume demo the risk is
  modest — and mitigated by the cap, the human pacing, and headed-not-headless.
- **While iterating, don't hammer a live account.** Do one real capture, save
  the intercepted JSON as a fixture, and develop the whole inference/gift
  pipeline against that fixture. Only re-run the live browser when filming.
- **It only works as a local/desktop app**, because a hosted server can't reach
  into the user's browser session. That's fine here — the demo runs on your
  laptop. (The "real product" version of this is a **Chrome extension**: it runs
  inside the user's actual browser with a natural fingerprint and can open the
  Following modal in a background tab. Worth naming in the post as the productized
  form.)
- **It's more brittle than the screenshot path** — Instagram markup and the
  private JSON shapes change, sessions expire. That's exactly why screenshot
  upload stays in the UI as the fallback.

## 3. Why this cut wins on all three criteria

1. **Simple to build:** one local app, one capture module (Playwright), and
   ~2 model calls. No platform APIs, no database (a demo run is ephemeral —
   which also cleanly handles the privacy story). The only fiddly part is the
   modal-open + scroll + response-intercept in Playwright; everything after it is
   plain LLM work.
2. **Frictionless:** typing a handle is the friction floor — lower than
   screenshots, and *far* lower than "connect your Instagram" (which is scary
   and, per DESIGN.md §2, technically impossible anyway).
3. **Shareable:** the video's whole middle act — an agent silently puppeting a
   browser to gather data Instagram already shows the user on every profile —
   *is* the thesis: "I had to automate my own browser because Instagram's API
   won't even tell you who *you* follow. Meta, this is a gifting feature begging
   to exist — ship it."

## 4. Build spec

**Stack:** a small local app (Next.js or even a single Node script + minimal
web UI), Playwright for capture, Claude API for inference and ideation.

**Pipeline:**

1. **Capture (Playwright):** handle in → navigate, open Following modal, scroll
   with human pacing, intercept paginated JSON → normalized list of followed
   accounts `[{username, fullName, verified}]`, capped at ~150. Emit progress
   events to the UI as accounts arrive.
2. **Enrich + infer (1 multimodal-optional Claude call):** the followed-account
   list → classify each handle (brand / creator / niche), cluster into 3–5
   interest themes with confidence + which handles are the evidence. At demo
   scale one call covers enrichment and inference. (For obscure handles the model
   can lean on the full name and verified flag; a web-search tool call is an
   optional accuracy booster.)
3. **Ideate + link (1 Claude call with web search enabled):** interests +
   budget + occasion → 6–8 gift ideas, each with a one-line rationale citing the
   evidence ("because she follows @eastfork and two other ceramics accounts") and
   a real product link found via web search, price-checked against the budget.
4. **Stream** capture progress and both model stages to the UI so the demo shows
   live motion instead of a spinner — critical for the video.

**UI beats (what the camera films):**

- A single input: `@handle`, budget slider, occasion chip → one "Find gifts"
  button.
- Progress line while the hidden browser works ("reading their following list…
  84 accounts").
- Followed accounts tick in as small avatar pills (visible progress).
- Interest chips animate in, sized by confidence, each expandable to show
  "evidence: @handle, @handle, @handle."
- Gift cards flip in: image/favicon, price, merchant, the rationale line,
  "Find it →".
- A shareable summary card at the end ("For Sarah · $50–100 · 8 ideas").

**Corners deliberately cut (fine for a demo):**

- No link validation — spot-check links before recording instead.
- No product images beyond what search returns / a favicon-and-text card.
- No feedback loop, regeneration, persistence, auth, or rate limiting.
- Capture errors degrade to the screenshot-upload fallback rather than failing.

## 5. The 60-second video storyboard

| t | Shot | Line |
|---|---|---|
| 0–8s | Phone: scrolling someone's following list in Instagram | "Instagram knows exactly what your sister wants for her birthday. They just haven't built the feature." |
| 8–16s | Laptop: the GiftScout app — type `@sarah`, drag the budget slider, hit Find | "So I built it. You type who it's for and your budget…" |
| 16–32s | App progress line, then followed-account pills and interest chips bloom in (browser stays hidden) | "…and an agent quietly reads who they follow — the same list you can see by hand — and works out who they are. Ceramics. Pilates. Scandi interiors. It cites its sources." |
| 32–48s | Gift cards appear; click one through to a real product page in budget | "Then it finds real gifts in your range, each with the reason attached." |
| 48–60s | Cut to face / summary card | "I had to automate my own browser to get this — because Instagram's API won't even give you your own following list. Meta: this is a feature. Ship it." |

## 6. Sequencing

1. **Capture module first, in isolation:** get Playwright reliably opening the
   Following modal and intercepting the JSON on one real account. Save the output
   as a fixture. (Hardest, most brittle part — de-risk it first.)
2. **Inference + gift pipeline against the fixture** — no live browser needed
   here, so iterate freely on prompts.
3. **One-page UI with streaming states**; wire capture → pipeline.
4. **Polish only the beats the camera sees** (the pill/chip/card animations).
5. **Record** with a real recipient (with their blessing) — authentic beats
   staged, and it keeps the ToS risk to a single genuine run.
