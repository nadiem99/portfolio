# Gift Research Agent — Requirements & Architecture

**Status:** Draft v2 · July 2026 — current target is the simplified demo cut in [DEMO.md](./DEMO.md); this doc remains the full-product reference.
**One-liner:** An agent that researches a gift recipient's social-media presence (who they follow, what they engage with) to infer their tastes, then recommends purchasable gifts within a price range, with live product links.

---

## 1. The idea

The motivating scenario: you need a gift for someone you don't know well anymore
(a sibling you haven't lived with in years, a friend's partner, a coworker). You
can't ask them directly. But their Instagram/TikTok following list is a strong
taste signal — the influencers, fashion brands, hobby pages, and creators someone
follows describe their interests better than they could themselves.

**Core flow:**

1. User connects their own Instagram/TikTok account (or otherwise provides data).
2. User picks the gift recipient from among the accounts *they* follow.
   (Key assumption: you generally follow the person you're buying a gift for.)
3. The agent inspects who the *recipient* follows — brands, influencers, niches.
4. The agent infers an interest profile ("into pilates, ceramics, Scandi
   interior design, follows 3 matcha brands…").
5. The agent generates gift ideas filtered by a user-set price range, and
   fetches real purchase links for each.

Steps 4–5 are straightforward LLM + product-search work. **Steps 1–3 are where
the whole design lives or dies**, because they depend on what the platforms
actually let you see. That's the first question this doc answers.

---

## 2. Platform reality check: what Instagram & TikTok actually allow

This is the load-bearing research. Summary up front:

> **Neither Instagram nor TikTok exposes "who does account X follow" through any
> official API — not for other users, and (on Instagram) not even for the
> authenticated user themselves.** Every scalable path to a following list is
> either a user-mediated export, or scraping that carries real ToS/legal/ban
> risk. The architecture must treat the following list as an *optional,
> best-effort signal* behind an adapter interface, not as the foundation.

### 2.1 Instagram (Meta)

| Capability | Official API status |
|---|---|
| Authenticated user's own profile, media, captions | ✅ Instagram API with Instagram Login (Business/Creator accounts only) |
| Authenticated user's follower/following **count** | ✅ `followers_count` / `follows_count` fields |
| Authenticated user's follower/following **list** | ❌ Not available. Removed in 2018 for privacy; never restored |
| Another user's following list | ❌ Not available, full stop |
| Another user's public posts/bio by handle | ❌ No official lookup API (oEmbed exists only for single post/reel URLs) |

Additional constraints:

- The **Basic Display API** (the old consumer-account API) was **shut down
  December 4, 2024**. The only official API today requires the user to have a
  **Business or Creator** account — most ordinary gift-recipients and many
  gift-givers won't have one.
- App Review is required for every scope; Meta rejects apps whose use case is
  profiling users who haven't consented.

**The in-app behavior the idea relies on** ("if you follow someone you can see
who they follow") is real, but it exists only in the logged-in app/web UI. There
is no API equivalent. Reaching it programmatically means logged-in scraping —
see §2.3.

**The one sanctioned way to get a following list:** Instagram's **"Download Your
Information"** export (Accounts Center → Your info & permissions). The ZIP
contains `connections/followers_and_following/following.json` — a clean,
machine-readable list of everyone *the requesting user* follows. Turnaround is
minutes to ~48 hours. Crucially, this gives the **user's own** following list —
useful for step 2 (picking the recipient), and useful for step 3 **only when the
gift recipient themselves can be asked to run the export** (e.g., a "help people
buy you the right gifts" wishlist-style flow — a different product shape worth
keeping in mind).

### 2.2 TikTok

| Capability | Official API status |
|---|---|
| Authenticated user's basic profile (`user.info.basic`) | ✅ Display API |
| Authenticated user's own videos (`video.list`) | ✅ Display API |
| Follower/following **counts** | ⚠️ Only via extended scopes (`user.info.stats`), app review required |
| Any user's following **list** | ❌ Not in Display API at all |
| Following lists via **Research API** | ⚠️ Exists — but restricted to vetted academic/nonprofit researchers; **commercial use is prohibited by its terms** |

TikTok is the same story with a twist: the data we want technically has an API
(Research API), but it is contractually unusable for a commercial product.
Additionally, TikTok following lists are **private by default** unless the user
has opted to make them public — so even scraping often yields nothing.

### 2.3 The unofficial route: scraping and third-party data providers

There is a large gray-market ecosystem (Apify actors, Bright Data, HikerAPI and
similar) that sells exactly this data: "give me a handle, get back their
following list." How this looks legally as of 2026:

- **Meta v. Bright Data (N.D. Cal., Jan 2024):** the court held Meta's terms do
  **not** prohibit **logged-out scraping of public data**, and Meta dropped the
  case. This is the leading US authority making logged-out public scraping
  defensible on contract grounds.
- **The catch:** Instagram **following lists are not visible logged-out**.
  Viewing them requires an authenticated session, which means logged-in
  scraping — squarely inside the ToS you agreed to, a potential CFAA red flag
  (circumventing technical barriers), and the thing that gets accounts and IPs
  banned. The Bright Data ruling explicitly does *not* protect this.
- **Practical risks regardless of legality:** provider APIs break whenever the
  platforms change markup; accounts used for logged-in scraping get flagged;
  Meta actively litigates and sends cease-and-desists; GDPR/CCPA treat
  scraped-then-profiled personal data harshly (you're building an interest
  profile of a person who never consented — that's the textbook case).

**Verdict:** third-party providers make the original flow *technically* buildable
today, but not on a foundation you'd bet a durable product on. Fine for a
personal prototype; wrong as the sole data path for anything public.

### 2.4 What this means for the design

The design principle that falls out: **treat "recipient's following list" as one
of several pluggable evidence sources, ranked by reliability and risk, and make
the interest-inference layer source-agnostic.** The agent should produce great
gift ideas from whatever evidence tier is available:

| Tier | Evidence source | Access method | Risk | Signal quality |
|---|---|---|---|---|
| 0 | Gift-giver's own knowledge (guided questionnaire: "what brands does she wear? what's her apartment like?") | First-party input | None | Medium-high |
| 1 | Recipient's **public** profile: bio, link-in-bio, public post captions/hashtags | Logged-out fetch of public pages (Bright Data-style, defensible) | Low | Medium |
| 2 | Gift-giver's own following list + saved/liked content | Instagram DYI export upload (`following.json`), TikTok Display API | None (user's own data, user-mediated) | Medium (proxy: shared circles) |
| 3 | **Recipient's following list** | Third-party scraping provider (logged-in gray zone) | High | High |
| 4 | Recipient's own DYI export | Recipient participates (wishlist mode) | None | Highest |
| 5 | Assisted manual capture: user opens recipient's following list in their own app and screenshots/screen-shares it; agent OCRs the handles | User's own eyeballs + their own session | Low (user is doing what the app already allows) | High |

Tier 5 deserves emphasis — it's the underrated MVP move. The user is *allowed*
to look at the recipient's following list in their own app. Having them
screenshot it (or paste handles) and letting the agent do everything downstream
captures ~90% of the product value with ~0% of the platform risk, and requires
no OAuth approval from anyone.

---

## 3. Requirements

### 3.1 Functional

- **F1 — Recipient setup:** user names a recipient and sets occasion, budget
  range (min/max), and optionally region/currency and "avoid" categories.
- **F2 — Evidence intake:** support multiple evidence sources per recipient:
  - guided questionnaire (always available)
  - pasted handles / screenshots of a following list (OCR → handle extraction)
  - public-profile fetch for provided handles (bio, captions, hashtags)
  - Instagram DYI export upload (parse `following.json`)
  - optional connector slot for a third-party following-list provider (feature-flagged, off by default)
- **F3 — Interest inference:** agent clusters the evidence into a ranked
  interest profile with confidence scores and cited evidence ("follows
  @seedhealth, @yogawithadriene → wellness/yoga, high confidence").
- **F4 — Gift generation:** N gift ideas per interest cluster, each with
  rationale tied to evidence, filtered by budget.
- **F5 — Product resolution:** each idea resolved to ≥1 live purchase link with
  current price, in-stock check, and merchant name; links must be validated
  (HTTP 200, price within range) before display.
- **F6 — Iteration:** user can thumbs-down ideas/clusters ("she already has an
  air fryer", "less fashion, more outdoors") and regenerate.
- **F7 — Shareable output:** final gift list exportable/shareable.

### 3.2 Non-functional

- **N1 — Compliance posture:** no logged-in scraping in the default product;
  Tier-3 connectors isolated behind a flag and a separate legal review. Only
  user-mediated or logged-out-public data by default.
- **N2 — Privacy:** the recipient never consented to being profiled. Mitigate:
  interest profiles are ephemeral (auto-delete after N days), never used for
  anything but this user's gift search, never aggregated across users, and the
  product never contacts or notifies the recipient. GDPR/CCPA delete-on-request.
- **N3 — Latency:** questionnaire→ideas under ~60s; deep-research mode may run
  minutes async with progress updates.
- **N4 — Cost ceiling:** per-search budget for LLM + search-API calls (product
  resolution fan-out is the cost driver).
- **N5 — Resilience:** every evidence adapter can fail independently; the
  pipeline degrades to lower tiers rather than erroring.

---

## 4. Architecture

```
┌────────────────────────────────────────────────────────────┐
│                        Client (web)                        │
│  intake wizard · screenshot upload · results & feedback UI │
└─────────────┬──────────────────────────────────────────────┘
              │ HTTPS / SSE for progress
┌─────────────▼──────────────────────────────────────────────┐
│                     API / Orchestrator                     │
│        (job queue; each gift search = one agent run)       │
└──┬───────────────┬───────────────┬────────────────┬────────┘
   │               │               │                │
┌──▼─────────┐ ┌───▼──────────┐ ┌──▼───────────┐ ┌──▼──────────┐
│ Evidence   │ │ Interest     │ │ Gift         │ │ Product     │
│ Adapters   │ │ Inference    │ │ Ideation     │ │ Resolution  │
│ (pluggable)│ │ (LLM)        │ │ (LLM)        │ │ (search+val)│
└──┬─────────┘ └──────────────┘ └──────────────┘ └──┬──────────┘
   │                                                │
   │  questionnaire · OCR(screenshots) ·            │  shopping/search APIs
   │  public-profile fetcher · DYI-export parser ·  │  (Amazon PA-API, Google
   │  [flagged] 3rd-party provider                  │  Shopping via SerpAPI,
   │                                                │  ShopStyle, merchant APIs)
┌──▼────────────────────────────────────────────────▼─────────┐
│   Storage: recipients, evidence blobs (TTL), profiles (TTL),│
│   gift lists, feedback events · audit log of data sources   │
└─────────────────────────────────────────────────────────────┘
```

### 4.1 Evidence Adapter layer (the key abstraction)

Each source implements one interface:

```ts
interface EvidenceAdapter {
  id: string;                          // "questionnaire" | "screenshot-ocr" | ...
  tier: 0 | 1 | 2 | 3 | 4 | 5;
  collect(input: AdapterInput): Promise<EvidenceBundle>;
}

interface EvidenceBundle {
  handles?: FollowedAccount[];         // normalized {handle, platform, displayName?, category?}
  freeText?: string[];                 // bios, captions, questionnaire answers
  provenance: SourceCitation[];        // required — powers F3 explanations & audit
}
```

Everything downstream consumes `EvidenceBundle`s and doesn't know or care
whether the handles came from OCR, an export file, or an API. This is what makes
the platform-risk problem survivable: adapters can be added, killed, or
feature-flagged without touching inference.

**Adapter notes:**

- **Screenshot OCR:** multimodal LLM pass over uploaded following-list
  screenshots → handle list. Cheap, robust, no platform dependency. MVP hero.
- **Public-profile fetcher:** logged-out fetch of `instagram.com/<handle>` /
  TikTok profile pages for bio + recent public captions. Use a rotating-proxy
  fetch service; cache aggressively; expect partial failure (N5).
- **Handle enrichment:** for each followed account, we need to know *what it is*
  ("@glossier → beauty brand"). Pipeline: local cache → logged-out bio fetch →
  LLM classification → web search fallback for ambiguous handles. This
  enrichment table is shared across all users (it's public-figure/brand data,
  not personal data) and compounds in value.
- **Third-party provider adapter (Tier 3):** implemented as a connector spec
  only; not enabled by default (N1).

### 4.2 Interest Inference

Single LLM stage (with a self-critique pass): evidence bundles in → ranked
interest clusters out, each with confidence + cited evidence. Deliberately
separated from ideation so it can be shown to the user for correction *before*
spending money on product search ("Did we get her right?" screen — also a great
trust/UX moment).

### 4.3 Gift Ideation & Product Resolution

- Ideation: LLM generates ideas per cluster with budget + avoid-list as hard
  constraints; diversity forced across clusters (not 8 yoga mats).
- Resolution: fan out to shopping APIs (Amazon PA-API where affiliate-approved;
  Google Shopping via SerpAPI as generalist; merchant affiliate feeds later),
  then a validation pass: link alive, price parsed, within budget, ships to
  region. Ideas that fail resolution get retried with a reformulated query, then
  dropped. Affiliate links are the natural monetization hook.

### 4.4 Orchestration

Each search is an async agent run (queue + worker): `collect → enrich → infer →
[user checkpoint] → ideate → resolve → present`, with SSE progress to the
client. Feedback (F6) re-enters at `infer` or `ideate` depending on the signal.

---

## 5. MVP cut

1. **In:** questionnaire + screenshot-OCR + pasted-handles adapters; handle
   enrichment via logged-out bio fetch + LLM; inference checkpoint UI; ideation;
   resolution via one search API (SerpAPI/Google Shopping); budget filter;
   feedback loop.
2. **Out (v2+):** Instagram DYI-export upload, TikTok Display API login,
   recipient-participates wishlist mode, affiliate monetization.
3. **Never (in this form):** logged-in scraping as a default path; any TikTok
   Research API use in a commercial product.

The MVP requires **zero platform API approvals** — that's the point. The moat is
not data access (everyone is equally locked out); it's the enrichment corpus,
the inference quality, and the resolution reliability.

---

## 6. Open questions

- **Recipient-consent product shape:** the Tier-4 "wishlist mode" (recipient
  runs their own export) is fully sanctioned and highest-signal — is it a
  feature, or actually the better product?
- **Enrichment DB cold start:** seed with a public list of top ~100k
  influencer/brand handles per category, or build purely on demand?
- **How much does the following list actually beat a good questionnaire?** Worth
  an early A/B before investing in the riskier adapters at all.
- **TikTok public "repost"/liked tabs:** some public engagement signals may be
  logged-out visible for opted-in users; worth a scoped feasibility spike.
