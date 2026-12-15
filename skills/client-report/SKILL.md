---
name: client-report
description: Write a clean, client-ready Amazon Ads performance report from Advraja data for agencies and consultants — results for the period, what was done, what changed because of it, and the plan ahead, in plain non-technical language. Use when the user asks for a client report, monthly report, a report to send to a brand or boss, or says "client ko bhejne layak report", "monthly report banao".
---

# Client report

Follow `advraja-core` for setup, defaults and number format. This skill only reads data; it changes nothing. Tables use the badges, one coloured table per topic, and the approval popups from its sections 6a and 6b.

**Language.** Every quoted sample line, button label and message in this skill is an example of tone and is often Hinglish. Write the same idea in the language of the user's latest typed message and follow `advraja-core` 6n: an English user gets no Hindi or Hinglish words at all.

## Ask first (only what is missing)
1. Period (default: last full calendar month vs the month before).
2. Client / brand name, and language for the report (English default for clients; Hinglish if asked).
3. Anything the agency did this period that should be credited (Advraja logs changes made through it; ask the user to confirm the list).
4. If Advraja's data starts after the period begins (`coverage_warning`, `data_min_date`), say so in the report ("Data 12 Nov se available hai") and compare only matching days.

## Data
1. Totals for both periods: `amazon_ads_db_campaign_performance` (`start_date`/`end_date`, `limit=300`).
2. Product breakdown: `amazon_ads_db_advertised_product_performance`.
3. Top keywords and search terms: `amazon_ads_db_keyword_performance`, `amazon_ads_db_search_term_performance` (`winners_only=true`).
4. Placements (optional): `amazon_ads_db_placement_performance`.

## Report structure (build as a shareable doc if available)

1. **Headline (3 lines):** sales, spend, ACoS/ROAS this month vs last, in plain words. "Ad sales ₹X (+18%) at ACoS 24% (last month 29%)."
2. **Scorecard:** metric | this period | last period | change. Spend, ad sales, orders, ACoS, ROAS, CPC, CVR.
3. **Wins:** 3–5 bullets with numbers (best products, keywords that grew, waste removed).
4. **What we did:** the actions taken, each with its result where measurable.
5. **Watch-outs:** 2–3 honest items (rising CPC, a product losing share, stock risk).
6. **Next month plan:** 3–5 concrete actions with expected impact.
7. **Appendix:** top 10 products and top 10 keywords tables.

## Tone rules
- No jargon without a short explanation the first time (ACoS = ad spend ÷ ad sales).
- Never hide bad numbers; explain them.
- Do not credit the agency for changes that happened outside its work.
- Leave out internal IDs.

Finish by offering a shorter WhatsApp/email summary (5–6 lines) the user can paste.
