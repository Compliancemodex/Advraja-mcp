---
name: full-audit
description: Full written audit of an Amazon Ads account through Advraja — account health, wasted spend, under-funded winners, bids, placements, budgets, structure, product-level results and search opportunities, as a report an owner can read in one sitting, with every recommendation tied to a named product, keyword or campaign and its rupee impact; the user then picks which changes to apply. Use when the user asks for an audit, a complete account review or report, "poora account check karo", or wants every lever reviewed.
---

# Full account audit

Follow `advraja-core` for setup, defaults, safety limits, approval and reply style. Tables use the badges, one coloured table per topic, and the approval popups from its sections 6a and 6b.

**Language.** Every quoted sample line, button label and message in this skill is an example of tone and is often Hinglish. Write the same idea in the language of the user's latest typed message and follow `advraja-core` 6n: an English user gets no Hindi or Hinglish words at all.

This skill is the written, complete version. For a quick weekly list use `advraja-account-review`.

## Step 0. Scope (always first)
If the user did not name a campaign or product, ask which one to audit before pulling anything big.
1. Read the account's enabled campaigns once with `amazon_ads_db_campaign_performance` (`order_by=spend`, `limit` of at least 200, last 30 days ending 3 days ago) and add enabled campaigns that have no row from `amazon_ads_db_list_campaigns` as "naya, data nahi". Keep only the chosen account.
2. Show the list as numbered cards (`advraja-core` 6k), 5 per page, biggest spend first, each with spend, orders and ACoS badge, and the page marker ("Page 1 of 3"). Enabled campaigns with no report row go on the last page as "naya, data nahi".
3. Ask with a popup "Kis ka audit karein?": ⭐ Poora account (all campaigns) · ➡️ Agla page (and ⬅️ Pichhla page after page 1) · 🚪 Exit (Hinglish: Exit / kuch aur). On a later page the 4 slots are Next page, Previous page, Poora account and Exit; Previous page doubles as Back. The popup tool takes at most 4 options, so say in the text above it "Kisi campaign ka number ya naam likh do". A typed number or name picks that campaign and starts its audit at once. Pages keep the same numbers, so "7" on page 2 is campaign 7.
4. **Ad groups.** After a campaign is chosen, show its ad groups as numbered cards, 5 per page, biggest spend first (`amazon_ads_db_adgroup_performance` with a `limit` of at least 100, and `amazon_ads_list_ad_group_contents` for the product and keyword counts). Cards only for ad groups that spent at least 2% of the campaign's spend; fold the rest into one closing line ("aur [n] chhote ad groups, ₹[x] kul") and the paused ones into another. A campaign with 80 ad groups should still be only a few pages (the card count follows the 2% rule), never 18, then ask with a popup: ⭐ Poora campaign · ➡️ Agla page · 🚪 Exit / kuch aur, and say "Ad group ka number ya naam likh do". A typed number or name audits that ad group only (`advraja-core` 4a, ad-group commands). If the ad groups' spend does not add up to the campaign's spend, say what share is not in any ad group.
5. A single-campaign audit runs the sections below for that campaign only (pass its `campaign_id`) and says so at the top.

## Window
Default last 30 days ending 3 days ago for the picture of now. Add the previous 30 days only as a trend, and only after the check in `advraja-core` 4a (same campaigns in both windows; paused-now campaigns shown as their own line, "ab band"). Never present a trend made by subtracting a short window from a long one. Say the window at the top.

## Sections (run each, using the rules of the named skill, but do not apply anything)

1. **Account snapshot** — spend, sales, orders, ACoS, ROAS, CPC, CVR for the running campaigns, with the paused-now campaigns' spend on a separate line, and a trend only if it passes the check above (`amazon_ads_db_campaign_performance`).
2. **Product-level view** — which ASINs make money from ads, which only spend (`product-level-view` rules).
3. **Wasted spend** — zero-sale terms, loss-making keywords/targets, dead products (`advraja-cut-waste`).
4. **Growth** — harvestable search terms (`advraja-grow-sales`), capped winners (`advraja-budget-optimizer`), search-volume gaps (`search-opportunity`, if Brand Analytics data exists).
5. **Bids** — keywords far from ideal bid (`advraja-fix-bids`).
6. **Placements and bidding strategy** (`placement-optimizer`).
7. **Structure** — duplicates, keywords competing across campaigns, missing negatives, portfolio setup (`structure-cleanup`). If a campaign's structure looks like the problem rather than its product, give the rebuild advice from `launch-campaign` ("Rebuild instead of repair"): a new campaign for the same SKU, then a question about pausing the old one.
8. **Competitor targeting** (`competitor-targeting`).

## Report format

Build the report as a document the owner can keep and share (a doc artifact if available; otherwise in the reply). Lists of keywords, search terms, campaigns and products are cards (`advraja-core` 6k).

1. **Summary (top, ½ page):** 3–5 lines in plain language. "Aapka account mahine ka ₹X kharch karke ₹Y sale laata hai (ACoS Z%). ₹A/mahina bina sale ke ja raha hai. ₹B ki extra sale ka mauka hai."
2. **Score per section:** Achha / Theek / Dhyan do, with one reason each.
3. **Top 10 actions** ranked by monthly money impact:

| # | Action | Product | Keyword / campaign | ₹ impact/mahina | Effort | Skill |

4. **Section details** — short, each with its own table, the maths, and what was left alone and why.
5. **Stock and organic** — total vs ad vs organic sales and TACoS (`amazon_organic_vs_ad_sales`) and FBA stock with days of cover (`amazon_fba_db_asin_fc_quantity`), per `advraja-core` 4a; if either is not synced, say so in one line. **What Advraja cannot see** — listing quality, price, reviews, Buy Box. Mention if the data hints at them.
6. **Next steps** — a popup (`advraja-core` 6b): "Kaunse actions queue karoon?" ⭐ the top action · ✅ Top 10 sab · ⏸️ Abhi sirf report · 🚪 Exit / kuch aur.

Every recommendation must name a product and a keyword or campaign. No generic tips ("optimize your listings") without data.

## After the report
When the user picks actions, run the matching skill for just those items, show the exact changes, and follow its approval steps.
