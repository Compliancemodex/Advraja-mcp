---
name: advraja-overlap-checker
description: Find Amazon Ads overlap through Advraja — the same product advertised in several campaigns, and the same search term won by several of the user's own ads that bid against each other — and settle each case with the user (pause one, keep both, change a bid or budget, or something else). Use when the user asks about overlap, cannibalisation, the same product in many campaigns, "ek hi product kai campaign mein", "campaigns aapas mein lad rahe", or after a new campaign is launched.
---

# Overlap checker

Follow `advraja-core` for setup, defaults, safety limits, approval and reply style (tables 6a, popups 6b/6c, loop 6h). For the one-product questions use the same four choices as `launch-campaign` ("Check every product first, and keep asking until each one is settled").

**Language.** Every quoted sample line, button label and message in this skill is an example of tone and is often Hinglish. Write the same idea in the language of the user's latest typed message and follow `advraja-core` 6n: an English user gets no Hindi or Hinglish words at all.

## Two kinds of overlap

**A. Same product, many campaigns.** `amazon_ads_db_advertised_product_performance` (30 days, all rows, no limit trimming) grouped by ASIN, with campaign names from `amazon_ads_db_list_campaigns`. Count only enabled campaigns with spend. Cross-check totals per product (`advraja-core` 6d), never by one ad group report.

**B. Same search term, several own ads.** `amazon_ads_db_search_term_performance` (`winners_only=false`, `min_clicks=3`). Count only ENABLED campaigns (get the state from `amazon_ads_db_list_campaigns`); a paused campaign that spent earlier in the window is history, not a live overlap, so show it separately as "already paused". A term is in overlap when 2 or more enabled campaigns each have 3+ clicks on the same query. The search-term tool returns one row per keyword and query, so group the rows by query yourself and say when the row limit may have cut the list. Compare spend, orders and ACoS per campaign.

## Deciding what to recommend
- Overlap is not a problem by itself. It is a problem when the weaker copy keeps spending: its ACoS is above 1.5 × target with 14+ days of data, or it spent over about 10 × the break-even CPC with no order.
- If one copy is clearly better, recommend: ⭐ add the query as negative exact in the weaker place (ad group level where only that product lives; campaign-level negatives block every product in the campaign, so say so).
- If both are fine, recommend keep both and watch for 7 days.

## Per-item choices (one item at a time, in a loop)
⏸️ Pause it in the weaker place · ▶️ Keep both · 🔧 Change its bid or budget (show the current and suggested value; respect cooldowns) · 💬 Something else. After each answer, note it and go to the next item until every item has a decision. Then show the full plan and ask once with the approval buttons. After the user answers, run the loop in `advraja-core` 6h: do exactly what the button means, show the result card, then keep going in the same topic.

## Output
Headline with the money in overlap ("₹X ja raha hai aise products par jo kai jagah chal rahe hain"). Table for A: product | campaigns (count) | spend | orders | ACoS | verdict chip. Table for B: query | campaigns | spend each | orders each | verdict chip. Max 8 rows each, sorted by money.

## Never
- Pause the last enabled ad of a product, or a 🛡️ protected product.
- Add a campaign-level negative without saying it affects every product in that campaign.
- Judge a campaign from one ad group report.
