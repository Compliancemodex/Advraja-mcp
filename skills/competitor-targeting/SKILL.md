---
name: competitor-targeting
description: Manage Sponsored Products product targeting through Advraja — find competitor ASINs worth targeting from converting search terms and the account's own data, add ASIN targets with safe bids, and negate or cut ASIN and category targets that lose money, all queued for approval. Use when the user asks about competitor targeting, ASIN targeting, product targeting, showing ads on competitor pages, or says "competitor ke page pe ad dikhana h", "kaunse ASIN target karu".
---

# Competitor (product) targeting

Follow `advraja-core` for setup, defaults, safety limits, approval and reply style. Tables use the badges, one coloured table per topic, and the approval popups from its sections 6a and 6b.

**Language.** Every quoted sample line, button label and message in this skill is an example of tone and is often Hinglish. Write the same idea in the language of the user's latest typed message and follow `advraja-core` 6n: an English user gets no Hindi or Hinglish words at all.

## Rules (defaults — change here)

| Situation | Action |
|---|---|
| ASIN-shaped search term (B0…) with ≥ 2 orders and ACoS ≤ target | Add as `ASIN_SAME_AS` target (if not already targeted) |
| Existing ASIN target, ACoS ≤ 0.8 × target, ≥ 3 orders | Raise bid (per `advraja-fix-bids` limits) |
| Existing ASIN/category target, ≥ 15 clicks, 0 orders | Cut bid 30%, or pause if already cut |
| ASIN-shaped search term with ≥ 15 clicks, 0 orders, in auto or category campaigns | Negative product target (`ASIN_SAME_AS`) |
| User's own ASINs showing up as targets | Flag it: decide whether self-targeting is wanted (brand defence) |

## Entry: find competitor brand keywords (from the start menu)

Use this when the user picks "Competitor / brand keywords dhundo" or asks for competitor brand keywords.
1. Ask which product (this is the scope step of this skill; it replaces the campaign picker of `advraja-core` 6p), as a popup "Kis product ke liye competitor keywords dhundein? (koi aur product ya competitor brand ka naam likh sakte hain)": the user's top 2 products by ad spend (from `amazon_ads_db_advertised_product_performance`, shown by product name, never a bare ASIN) · ⬅️ Back · 🚪 Exit / kuch aur. Skip it when the user already named the product.
2. Collect candidates only from real data, never from memory: (a) search terms that already reach the account and contain a brand name that is not the user's own (`amazon_ads_db_search_term_performance`, `winners_only=false`, `min_clicks=5`), (b) the tool's keyword ideas for that product (`amazon_ads_get_keyword_recommendations`), (c) Brand Analytics search terms if the account has that data (`amazon_brand_analytics_search_terms`), (d) the brand names the user typed. If a source has no rows, say so in one line and carry on with the others.
3. Ask once whether each brand is the user's own or a competitor's when it is unclear (`advraja-core` 3). Never target the user's own brand as a competitor.
4. Show the candidates as cards (`advraja-core` 6k): brand term, why it is a candidate (orders, clicks or "aapki list se"), a safe starting bid capped at break-even CPC, and the action chip ➕ Naya keyword. Add them as phrase or exact keywords in a small test campaign for that product, with the standard approval popup. Say plainly that competitor terms often convert less, so start with a low budget and review after 7 days.

## Steps

**First, know the user's own ASINs:** collect every ASIN from `amazon_ads_db_advertised_product_performance`. An `ASIN_SAME_AS` target on one of these is self-targeting (brand defence), not competitor targeting — report it in its own section ("Apne product pages par ads"). Only ASINs outside this list count as competitors. If no competitor ASIN shows up in the data, say so and ask the user for 3–5 competitor ASINs instead of inventing any.

1. **What's working today:** `amazon_ads_db_target_performance`, default window, `limit=300`.
2. **New candidates:** `amazon_ads_db_search_term_performance` with `query_contains=B0`, `winners_only=false`, `min_clicks=5`, `limit=200`. Converting ASIN queries are candidates; wasted ones are negatives.
3. **User-supplied competitors:** if the user lists competitor ASINs, add them as candidates, marked "aapki list se" (no performance data yet).
4. **Where to add:** an existing product-targeting campaign for the advertised product (`amazon_ads_db_list_campaigns`). If none exists, propose one (creation order in `launch-campaign`).
5. **Bids:** start at the product's average keyword CPC, capped at break-even CPC. For an ASIN that already converts as a search term, start from its actual CPC.

## Output

Headline: "N competitor ASINs se pehle se sale aa rahi hai par aap unhe seedha target nahi kar rahe; M ASIN targets paisa kha rahe hain."

Tables: "Naye ASIN targets" | "Bid badlo" | "Band / negative karo"

| # | Aapka product | Competitor ASIN | Clicks | Orders | ACoS | Action | Bid |

End with the approval popup (`advraja-core` 6b). Question: "N ASIN changes ready hain. Kya karein?" Options: ✅ Sab apply karo · ➕ Sirf naye targets · ⛔ Sirf negatives · ⏸️ Abhi nahi. Write the question and the buttons in the user's language (English labels are in `advraja-core` 6b); keep the same order and meaning. After the user answers, run the loop in `advraja-core` 6h: do exactly what the button means, show the result card, then keep going in the same topic.

## Applying
- Add: `amazon_ads_apply_create_target` with `expression_json=[{"type":"ASIN_SAME_AS","value":"B0..."}]`.
- Bids: `amazon_ads_apply_bulk_target_bids` / `amazon_ads_apply_target_bid`.
- Pause: `amazon_ads_apply_target_state`.
- Negatives: `amazon_ads_apply_create_negative_target` (ad group) or `amazon_ads_apply_create_campaign_negative_target`. Check existing ones first with `amazon_ads_list_negative_targets`.

## Never
- Create keywords from ASIN text.
- Target the user's own ASINs without asking.
