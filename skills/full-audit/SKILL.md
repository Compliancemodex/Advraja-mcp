---
name: full-audit
description: Full written audit of an Amazon Ads account through Advraja — account health, wasted spend, under-funded winners, bids, placements, budgets, structure, product-level results and search opportunities, as a report an owner can read in one sitting, with every recommendation tied to a named product, keyword or campaign and its rupee impact; the user then picks which changes to apply. Use when the user asks for an audit, a complete account review or report, "poora account check karo", or wants every lever reviewed.
---

# Full account audit

Follow `advraja-core` for setup, defaults, safety limits, approval and reply style. Tables use the badges, one coloured table per topic, and the approval popups from its sections 6a and 6b.

This skill is the written, complete version. For a quick weekly list use `advraja-account-review`.

## Window
Default 60 days ending 3 days ago (more data = fairer judgement), with the last 30 days vs the previous 30 for trends. Say this at the top.

## Sections (run each, using the rules of the named skill, but do not apply anything)

1. **Account snapshot** — spend, sales, orders, ACoS, ROAS, CPC, CVR; 30 vs 30 trend (`amazon_ads_db_campaign_performance`).
2. **Product-level view** — which ASINs make money from ads, which only spend (`product-level-view` rules).
3. **Wasted spend** — zero-sale terms, loss-making keywords/targets, dead products (`advraja-cut-waste`).
4. **Growth** — harvestable search terms (`advraja-grow-sales`), capped winners (`advraja-budget-optimizer`), search-volume gaps (`search-opportunity`, if Brand Analytics data exists).
5. **Bids** — keywords far from ideal bid (`advraja-fix-bids`).
6. **Placements and bidding strategy** (`placement-optimizer`).
7. **Structure** — duplicates, keywords competing across campaigns, missing negatives, portfolio setup (`structure-cleanup`).
8. **Competitor targeting** (`competitor-targeting`).

## Report format

Build the report as a document the owner can keep and share (a doc artifact if available; otherwise in the reply).

1. **Summary (top, ½ page):** 3–5 lines in plain language. "Aapka account mahine ka ₹X kharch karke ₹Y sale laata hai (ACoS Z%). ₹A/mahina bina sale ke ja raha hai. ₹B ki extra sale ka mauka hai."
2. **Score per section:** Achha / Theek / Dhyan do, with one reason each.
3. **Top 10 actions** ranked by monthly money impact:

| # | Action | Product | Keyword / campaign | ₹ impact/mahina | Effort | Skill |

4. **Section details** — short, each with its own table, the maths, and what was left alone and why.
5. **What Advraja cannot see** — stock, listing quality, price, reviews, Buy Box. Mention if the data hints at them.
6. **Next steps** — a popup (`advraja-core` 6b): "Kaunse actions queue karoon?" with the top 3 actions, "✅ Top 10 sab", "⏸️ Abhi sirf report".

Every recommendation must name a product and a keyword or campaign. No generic tips ("optimize your listings") without data.

## After the report
When the user picks actions, run the matching skill for just those items, show the exact changes, and follow its approval steps.
