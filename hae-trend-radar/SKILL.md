---
name: hae-trend-radar
description: Research current and near-term women's apparel trends for HAE — the sustainable daily essentials brand benchmarked against Reformation and Everlane — covering colors, prints, silhouettes, fabrics, details, styling behaviors, and aesthetic movements, then translate them into concrete design and promotion directives. Runs in two modes; Pulse (default, bi-weekly, what shifted in the last 2 weeks and what to do now) and Deep Dive (seasonal, 3–6 month design pipeline). Maintains trend memory across runs via a standardized Trend Ledger and reports deltas against the previous run. Use this skill whenever the user asks about apparel/fashion trends, trend research, what's trending, color or silhouette direction, what HAE should design or push next, trend pulse, trend radar, or product strategy informed by the market. Trigger even for casual phrasings like "what's hot right now" or "should we make X" when the context is HAE product strategy.
---

# HAE Trend Radar

Turns live market trend signals into HAE-specific design and promotion decisions, with memory across runs.

## Required reading before generating

1. `references/hae-brand-lens.md` — HAE's trend-relevance filter, competitor set, and customer profile. Every trend gets filtered through this lens.
2. `references/research-protocol.md` — signal sources, search strategy, demand-signal hierarchy, and the scoring rubric.

## Modes

| | **Pulse** (default) | **Deep Dive** (on request: "deep dive", "seasonal", "quarterly") |
|---|---|---|
| Horizon | now → 8 weeks | 3–6 months |
| Question answered | "What shifted, and what do we adjust in the next 2 weeks?" | "What should the design pipeline and seasonal buy look like?" |
| Searches | ~5–8 targeted | ~10–15 comprehensive |
| Output | Movers + delta + 3–5 actions | Full radar across all dimensions + design briefs + promo calendar input |

If the user doesn't specify, run Pulse.

## Workflow

### Step 0 — Retrieve trend memory
Search past conversations (conversation_search) for `HAE Trend Ledger` to find the most recent run's ledger. If found, extract its scores and date — every finding in this run gets compared against it (new entrant / accelerating / steady / decelerating / dropped). If no prior ledger exists, note this is a baseline run and skip delta reporting.

### Step 1 — External signal gathering
Follow `references/research-protocol.md`. Use today's actual date in queries. Prioritize **demand signals over editorial forecasts** — the goal is what the market actually wants, not what runways propose:
1. Search interest & sell-out signals (highest weight)
2. Social velocity — TikTok/Pinterest/Instagram trend reporting (high weight)
3. Retail/competitor moves — what the comp set is dropping, restocking, discounting (high weight)
4. Trade press & forecasters (context weight — useful for runway length, not for "now")

Cover at minimum: **colors, prints/patterns, silhouettes, fabrics/textures, details/trims, styling behaviors, aesthetic movements, and category heat** (which garment categories are gaining/losing). Add any dimension the signals surface (e.g., price sentiment, occasion shifts).

### Step 2 — HAE relevance filter
Pass every trend through `references/hae-brand-lens.md`. Discard or down-rank trends that conflict with HAE's essentials positioning, even if hot (note them in one line so the user knows they were considered). A trend that's huge for fast fashion may still be a Skip for HAE.

### Step 3 — Catalog cross-reference (gap analysis)
Pull HAE catalog data, in this order of preference:
1. **Shopify connector, if it is pointed at the HAE store** (verify with a quick product search — if results show Canton Collective vendors like 1Jinn Studio, the connector is on the wrong store; don't use it for HAE and tell the user switching the connected shop would improve this step).
2. **Targeted collection page fetches** — fetch 2–3 specific collections (best-sellers: hae-us.com/collections/best-sellers, new arrivals, plus one category collection relevant to current trends). Do NOT fetch /collections/all — it returns mostly navigation clutter. Direct .json endpoints are blocked by fetch permissions; don't attempt them.
3. If both fail, fall back to known catalog context from past conversations and clearly label the gap analysis as low-visibility.

Sales data is thin — treat as directional. Always state which source level (1–3) the analysis used. Produce:
- **Already positioned**: live products that map to rising trends → promotion candidates
- **Gaps**: rising trends with no catalog coverage → design/sourcing candidates
- **Exposure**: catalog concentration in cooling trends → markdown/promo-rotation risk

### Step 4 — Score and recommend
Score each trend: **Adopt / Test / Watch / Skip**, plus momentum (↑ accelerating, → steady, ↓ decelerating), estimated runway (weeks/months), and confidence (high/med/low based on signal agreement). Then deliver:
- **Design directives** (Deep Dive especially): specific, brief-ready — silhouette + fabric + color + detail, not vibes ("boxy cropped cardigan in butter yellow, shell buttons" not "yellow is in")
- **Promotion directives** (both modes): which live products to push in ads/email/TikTok now, suggested angles, SEO/ad keywords to claim early
- **Pulse mode**: cap at the 3–5 highest-leverage actions for the next 2 weeks

### Step 5 — Emit the Trend Ledger
End every report with the standardized ledger block below — exact heading included, so future runs can find and parse it. Keep one row per tracked trend, including ones that dropped (mark them).

```
## HAE Trend Ledger — [YYYY-MM-DD] — [Pulse|Deep Dive]
| Trend | Dimension | Score | Momentum | Runway | Confidence | Δ vs last run |
|---|---|---|---|---|---|---|
| Butter yellow | Color | Adopt | ↑ | 4–6 mo | High | NEW |
...
```

## Output format

Chat text. Order: **What changed since last run** (delta summary, skip on baseline) → Trend Radar (grouped by dimension, scored) → Gap Analysis → Directives (design + promotion) → Trend Ledger. Pulse mode keeps the radar tight (movers only, not every steady trend). Lead with the single most consequential shift in one or two sentences — the "if you read nothing else" line.

## Quality rules

- Every Adopt/Test must cite at least two independent signal types (e.g., search interest + competitor drop). One viral TikTok is a Watch, not an Adopt.
- Date-stamp claims; distinguish "peaking now" from "building toward fall."
- Never recommend trends requiring unsubstantiated sustainability claims (HAE hard rule).
- If signals conflict, say so and score confidence Low — don't fake certainty.
- Strategic continuity: when a previous recommendation is reversed (e.g., last run's Adopt is now a Skip), call it out explicitly and explain what changed.
