---
name: product-level-view
description: Show Amazon ad performance per product (ASIN/SKU) through Advraja — which products earn from ads, which only spend, which campaigns each product runs in, and what to do per product. Use when the user asks how a specific product or ASIN is doing in ads, which products to push or stop, "kaunsa product ads se kama raha h", "is ASIN ka ad performance", "organic vs ad sales", "TACoS per ASIN", or wants a product-wise breakdown.
---

# Product-level view

Follow `advraja-core` for setup, defaults, safety limits, approval and reply style. Tables use the badges, one coloured table per topic, and the approval popups from its sections 6a and 6b.

**Language.** Every quoted sample line, button label and message in this skill is an example of tone and is often Hinglish. Write the same idea in the language of the user's latest typed message and follow `advraja-core` 6n: an English user gets no Hindi or Hinglish words at all.

## Steps
1. `amazon_ads_db_advertised_product_performance`, default window, `order_by=spend`, `limit=200`. Add `asin` if the user named one.
2. Group rows by ASIN across campaigns: total spend, sales, orders, clicks, ACoS, CVR, CPC, and how many campaigns it runs in.
3. Classify each product (defaults — change here):

| Group | Rule | Meaning |
|---|---|---|
| Star | ACoS ≤ target, ≥ 10 orders | Push: more budget, harvest, placements |
| Steady | ACoS within ±20% of target | Keep; fine-tune bids |
| Watch | ACoS between 1.2× and 1.5× target | Tighten: bids down on the worst keywords/targets |
| Bleeding | ACoS > 1.5 × target, or ≥ ₹2,000 spend and 0 orders | Fix or stop |
| Starving | < 100 impressions/day and ACoS fine | Under-exposed: raise bids or budget |
| New | < 14 days of data | Wait |

4. For a single ASIN the user asked about, go deeper:
   - Per campaign: `amazon_ads_db_advertised_product_performance` with `asin` and each `campaign_id`.
   - Top keywords and search terms for its campaigns: `amazon_ads_db_keyword_performance` / `amazon_ads_db_search_term_performance` with `campaign_id`.
   - If Brand Analytics exists: `amazon_brand_analytics_sqp` with `asin` — its search share on top queries.
   - Total vs ad vs organic sales and TACoS: `amazon_organic_vs_ad_sales` with `asins` and `group_by=asin` (follow the same-dates rule in `advraja-core` 4a).
   - FBA stock and days of cover: `amazon_fba_db_asin_fc_quantity` with `asins` (rules in `advraja-core` 4a). Flag 🔴 cover before suggesting more budget.
5. For the product-wise list, add total sales, organic share and stock when the user asks for them or when a Star or Starving product would get more spend: never push spend on a product with 🔴 stock cover.

## Output

Headline: "N products mein se A ads se achha kama rahe hain, B sirf kharcha kar rahe hain (₹X/mahina)."

| # | Product | Group | Spend | Sales | Orders | ACoS | Next step |

Group badges: ⭐ Star, 🟢 Steady, 🔴 Bleeding, 🟡 Starving, ⚪ New.
Watch uses 🟠. Every product falls into exactly one group; if two fit, use the first that matches in this order: New, Bleeding, Watch, Star, Starving, Steady.

For a single ASIN: a short profile — numbers (ads, plus total, organic share, TACoS and FBA stock with days of cover), best and worst campaigns, top 5 keywords, top 5 wasted search terms, and 3 specific next steps.

Next steps point to the right skill (`advraja-cut-waste`, `advraja-grow-sales`, `advraja-fix-bids`, `advraja-budget-optimizer`). Ask which to run with a popup (`advraja-core` 6b): one option per suggested skill plus "✅ Bas itna hi". Offer `asin-campaign-map` as an option when the user wants to see where a product runs and act on it. Nothing is changed by this skill itself.

## Note
A product that bleeds in ads may have a listing, price, review or stock problem. Say so when CVR is far below the account average: "clicks aa rahe hain par log khareed nahi rahe — listing / price / reviews check karo". Check stock first with `amazon_fba_db_asin_fc_quantity`; if stock is 0 or near 0, point to `stock-listing-guard` instead.
