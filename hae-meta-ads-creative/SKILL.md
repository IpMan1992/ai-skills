---
name: hae-meta-ads-creative
description: Generate complete Meta (Facebook/Instagram) ad creative packages for HAE — the sustainable daily essentials women's apparel brand — from product images. Produces product analysis, selling points, pain points, comprehensive creative angles, 5 headlines, 5 primary texts, link descriptions, text overlays for static images, hook lines for video, and creative direction notes for the designer. Use this skill whenever the user mentions Meta ads, Facebook ads, Instagram ads, ad creative, ad copy, primary text, headlines, hooks, overlays, or angles for an HAE product — even if they just upload product photos and say "make ads for this." Also trigger when the user asks for selling points or pain points for an HAE product, since those are stage-one outputs of this workflow.
---

# HAE Meta Ads Creative Generator

Generates a complete, ready-to-launch Meta ad creative package for one HAE product per run.

## Required reading before generating

Read these reference files at the start of every run:

1. `references/meta-strategy.md` — Current Meta algorithm behavior, format performance data, and trend knowledge. **Check the "Last updated" date at the top.** If it is more than 3 months before today's date, OR if the user says "refresh trends" / "check latest," run a web search for current Meta ads creative trends for fashion/apparel before generating, and weave findings into the output (and mention to the user that the reference file should be updated).
2. `references/hae-brand-voice.md` — HAE's voice, vocabulary, and hard rules (especially sustainability claims).
3. `references/angle-vault.md` — The creative angle library, organized by category.

## Inputs

| Input | Status | Why |
|---|---|---|
| Product image(s) | **Required** | Drives visual analysis, overlay placement, creative direction |
| Product name | Recommended | Anchors copy; improves search/data lookup |
| Product link or Shopify handle | Recommended | Pull live data via Shopify MCP: price, fabric composition, variants, sizes, existing description |
| Ad format | **Required — ask if not given** | Determines the format-specific deliverables |

**If a product link or name is given and the Shopify connector is available**, fetch the product (search by title if no GID) and ground all factual claims (fabric %, price, size range) in the live data. **If only images are provided**, proceed, but: (a) state confidence is lower, (b) clearly flag every assumed fact with `[assumed — verify]`, and (c) never state a fabric composition, price, or certification you cannot see or verify.

**Ad format options** (ask the user to pick one or more if not specified): static single image, carousel, Reels/short video, Stories, collection/catalog (DPA). Headlines, primary texts and descriptions are shared across formats; overlays/hooks/direction notes are format-specific.

## Workflow

### Step 1 — Product analysis
Analyze the images (and Shopify data if available). Cover:
- **Garment facts**: category, silhouette, fit (relaxed/fitted/oversized), fabric look & feel, construction details (seams, buttons, lining), color/print
- **Visual signals**: how it photographs, what styling context the images show, which image is the strongest ad candidate and why
- **Wear context**: occasions, seasons, layering, day-to-night range
- **Price-value position** (if price known): where it sits vs. Reformation/Everlane equivalents

### Step 2 — Selling points & pain points
- **Selling points**: 5–8, ranked by ad-worthiness (specific > generic; "double-lined so it's never see-through" beats "high quality"). Each tied to evidence from the image or product data.
- **Pain points it solves**: 4–6 real frustrations the target customer has with comparable garments (see the pain-point library in `references/angle-vault.md`). Each pain point paired with how this product answers it. These become hooks.

### Step 3 — Creative angles
Go through every category in `references/angle-vault.md` and surface **all angles that genuinely fit this product** — be comprehensive, typically 8–15 angles. For each: angle name, one-line concept, the emotion or job it targets, and which format it suits best. Then mark a **top 3** with reasoning, considering current trend data from `references/meta-strategy.md`.

### Step 4 — Ad copy package
For the chosen format(s), deliver:

1. **5 Headlines** — ≤40 characters each (aim ≤27 so nothing truncates on mobile). Show character counts. Mix angles; don't write 5 variations of one idea.
2. **5 Primary texts** — front-load the hook into the first 125 characters (the visible portion before "...See more"). Vary length: at least one short (1–2 lines) and one longer storytelling version. Mark the 125-char cutoff point in each.
3. **2–3 Link descriptions** — ≤30 characters each.
4. **Format-specific copy:**
   - *Static image* → 4–6 **text overlay options**: ≤8 words each, designed to be read in under 1 second, paired with which selling point/pain point each carries.
   - *Reels/video/Stories* → 4–6 **hook lines** for the first 1–2 seconds (spoken or on-screen), plus a 15–30s beat outline (hook → demonstration → payoff → CTA) for the top hook.
   - *Carousel* → per-card logic: card 1 hook, cards 2–4 selling points/styling, final card CTA; one headline per card.
   - *Collection/DPA* → catalog-compliant primary text + headline variants that work without product-specific context.
5. **Creative direction notes** — for each of the top 3 angles: shot type (UGC mirror/selfie, lookbook, lifestyle, flat-lay), model styling, setting, lighting mood, overlay placement and contrast guidance, aspect ratio (4:5 feed, 9:16 Reels/Stories, 1:1 carousel), and what to avoid. Lean UGC-style and lookbook over studio-polished per current performance data.

### Step 5 — Compliance pass
Before delivering, verify:
- No unsubstantiated sustainability claims (see hard rules in `references/hae-brand-voice.md`)
- No body-shaming framing, no before/after body comparisons (Meta personal-attributes policy: never imply the viewer's body type, weight, or flaws)
- No "you" + negative attribute constructions ("tired of looking frumpy?" → rewrite to garment-centric framing)
- All character limits respected; counts shown
- Voice matches `references/hae-brand-voice.md`

## Output format

Deliver in chat as structured text in this order: Product Analysis → Selling Points → Pain Points → Angles (with top 3) → Headlines → Primary Texts → Descriptions → Format-specific copy (overlays/hooks) → Creative Direction Notes → Compliance notes/assumption flags. Use tables for headlines/descriptions (copy + char count + angle). Keep commentary tight — the deliverable is the copy, not an essay about the copy.
