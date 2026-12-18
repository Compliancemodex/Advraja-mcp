---
name: advraja-cut-waste
description: Find Amazon Ads spend that is not selling and queue negatives, pauses and bid cuts through Advraja for approval — zero-sale search terms, loss-making keywords and product targets, and products whose ads only burn money. Use when the user wants to cut wasted spend, lower ACoS, find negative keywords, stop paying for searches that don't convert, or says "paisa barbaad ho raha", "acos kam karo", "faltu kharcha".
---

# Cut wasted ad spend

Follow `advraja-core` for setup, defaults, safety limits, approval and reply style. Tables use the badges, one coloured table per topic, and the approval popups from its sections 6a and 6b.

**Language.** Every quoted sample line, button label and message in this skill is an example of tone and is often Hinglish. Write the same idea in the language of the user's latest typed message and follow `advraja-core` 6n: an English user gets no Hindi or Hinglish words at all.

## Thresholds (defaults — change here)

| Rule | Default |
|---|---|
| Negate a search term | 0 orders for that query **across the whole account** (`account_purchases = 0`) **and** clicks ≥ the tool's `min_clicks_for_negative` (about 2 ÷ account CVR; if missing, 15). Follow the tool's `suggested_action` when it gives one. |
| Already-exact loser | If the query is the triggering keyword's own exact match, never negate it — bid down or pause that keyword instead |
| Converts elsewhere | `account_purchases > 0` or `suggested_action = monitor_converts_elsewhere` → never negate account-wide; pause or bid down only in the losing campaign |
| Fits the product, 0 orders | The search is for what this product is (same type, size, variant, price range) but has not sold yet → bid down or watchlist, **not** a negative. Negate only when the search clearly does not fit the product (see the fit check in step 2) |
| Bid down instead of negate | Has orders, but ACoS > 2 × target ACoS |
| Pause a keyword / target | ≥ 20 clicks, 0 orders over **60 days** (use a 60-day window for this rule only), already bid down once |
| Dead product ads | Advertised ASIN with ≥ ₹2,000 (or local equivalent) spend and 0 orders in 60 days |
| Negative match type | `NEGATIVE_EXACT` for one bad query; `NEGATIVE_PHRASE` only when the same irrelevant word repeats in 3+ wasted queries |

Average order value: use the account's own (sales ÷ orders over the window). If there are too few orders, ask the user for their price.

## Goal changes how hard to cut

Read the goal from the user's words or from the chat (as in `full-audit` "Objective"); never add a question for it.
- **Lower ACoS / save money** (default): run every rule below.
- **Grow sales / more orders** ("orders badhane hain", "scale", a higher target ACoS the user set for growth): cut only the clearest waste, meaning searches that clearly do not fit the product, and items far above target with enough data. Leave relevant zero-order terms and marginal keywords running in auto and broad ad groups, because they find new buyers; list them under "Watchlist" instead. Prefer a bid cut over a negative or a pause wherever the two save about the same.
Say the mode in the headline ("Goal: zyada orders, isliye sirf saaf faltu kharcha kaata").

## Steps

**Step 0. Scope: which campaign (always first).** Run the scope picker of `advraja-core` 6p before any big data pull and before the target ACoS question: Popup A "Poora account ([N] campaigns) ya ek campaign?" (⭐ Poora account · 🎯 Ek campaign chunta hoon · ⬅️ Back · 🚪 Exit); for one campaign, the numbered campaign list as its own message, then Popup B with campaign buttons + ➡️ Next + ⬅️ Back. Never pick the campaign yourself. Skip it only when the user already named a campaign, product, ad group or "poora account". With one campaign chosen, pass its `campaign_id` (and `ad_group_id` if chosen) to every data call below, and say the scope in the headline.

1. **Wasted search terms:** `amazon_ads_db_search_term_performance` with `winners_only=false`, `min_clicks=10`, `order_by=spend`, `limit=200`, the default window, and the user's `target_acos_pct`.
2. **Check before negating each term (first item, before anything is shown to the user):**
   - **Fit check: does the search fit the product?** Zero orders alone is not a reason to negate. Judge each term against what the product actually is: its type, size, variant, material and price range. Take the product from the ad group's product (`amazon_ads_list_ad_group_contents`) or the campaign name, and use the tool's `irrelevant_term` flag when the row has it.
     - Clear mismatch (shopper wants something this product is not: another product type, size, gender, material, or a far cheaper or costlier item) → negative, as below.
     - Fits the product but has not sold yet → bid down (with `advraja-fix-bids` maths) or move it to a short "Watchlist" with its spend. Never a negative.
     - Unsure → "Manually check karo" list, never a negative.
     Put a short "Kyun" reason next to each negative in the approval list ("cotton search, product silver hai"), so the user sees the fit judgement.
   - Is it already a negative? Check each candidate with `amazon_ads_db_list_negative_keywords` using `keyword_text_contains` and the campaign. Never read the whole list for this, because the tool cuts a list at its row limit (a campaign with many negatives can hold more than 300), and a term missing from a cut list may still exist. The search also returns longer terms that merely contain the text, so compare the words exactly: only a row with the same words counts, or a phrase negative whose words are all inside the term (a phrase negative covers every search that contains it). A longer different term does not block the candidate. A term that is already a negative (any match type, ad group or campaign level) is dropped from the proposal and counted as "pehle se blocked".
   - Did the same query convert in another campaign or ad group? (Search it with `query_contains`.) If yes, do not negate it account-wide; negate only where it fails, or skip it.
   - Is it the user's **own** brand term, or a close match to the product's main keyword? Skip it and mention it as "check manually". A **competitor** brand term with 0 orders and enough clicks can be negated like any other waste; ask the user if unsure whose brand it is.
   - Before acting on an ASIN-shaped query, compare it with the user's own ASINs (from `amazon_ads_db_advertised_product_performance`). If it is an **own** ASIN (self-targeting, usually brand defence), do not negate it: list it under "Check karo" with its spend and ask.
   - ASIN-shaped query (B0…) → negative product target (`amazon_ads_apply_create_negative_target`, `ASIN_SAME_AS`), never a negative keyword.
   - Negate in the campaign and ad group where the spend happened (`sample_campaign` / ad group from the tool output). For an auto campaign, negate at ad-group level; use campaign-level negatives (`amazon_ads_apply_create_campaign_negative_keyword`) only when the term is irrelevant to every product in that campaign.
3. **Loss-making keywords:** `amazon_ads_db_keyword_performance` over the window, `limit=500`. Apply the bid-down and pause rules. Bid cuts follow `advraja-fix-bids` maths and limits.
4. **Loss-making product targets:** `amazon_ads_db_target_performance`, same rules.
5. **Dead products** (skip anything the user marked protected; if a dead product looks like a defence ad for the user's own product, do not propose a pause, ask the plain-language question from `advraja-core` "Protected items" first): `amazon_ads_db_advertised_product_performance` over 60 days, `order_by=spend`. For each dead ASIN, propose pausing that product ad (`amazon_ads_apply_product_ad_state`), not the campaign. Check its stock with `amazon_fba_db_asin_fc_quantity` first: if it is 0 or near 0, say so (pakka) and hand the stock part to `stock-listing-guard`; if the ledger is not synced, ask whether the product is out of stock or discontinued, because the fix may be outside ads.
6. **Already blocked?** Done in step 2, per term, before the proposal. The number of new negatives and the saving in the headline count only terms that are not blocked yet.

## Output

Headline: "Pichhle 30 din mein ₹X aise search terms par gaya jinse ek bhi sale nahi aayi. Ye changes se lagbhag ₹Y/mahina bachega."

List (most money first; cards by default, see `advraja-core` 6k, a table only for a short summary):

| # | Search term | Kahan (keyword · campaign) | Spend | Orders | ACoS | Action | Bachat/mahina |

Search-term rows have no ASIN, so "Kahan" shows the triggering keyword and a short campaign name. Items under cooldown show 🔒 with the unlock date. Savings for a bid cut = 30% of that row's monthly spend (andaza); for a pause or negative = its full monthly spend.

Campaign → ad group, and clicks, are shown in the approval list before applying, not in this list.

Then separate short lists: "Bid kam karo" (from step 3–4, plus terms that fit the product but have not sold yet), "Product ads band karo" (step 5), "Manually check karo" (brand terms, mixed results, unsure fit), and "Watchlist" (fits the product, not enough reason to act yet; no action, shown only for information).

Savings estimate = spend in the window on that item, scaled to 30 days. Say it is an estimate.

End with the approval popup (`advraja-core` 6b). Question: "N changes ready hain (₹X/mahina ki bachat). Kya karein?" Options: ✅ Sab apply karo · 🎯 Sirf top 5 · ☑️ Chune hue apply karo · ⏸️ Abhi nahi. Write the question and the buttons in the user's language (English labels are in `advraja-core` 6b); keep the same order and meaning. After the user answers, run the loop in `advraja-core` 6h: do exactly what the button means, show the result card, then keep going in the same topic.

## Applying

- Negatives: `amazon_ads_apply_create_negative_keyword` (ad group) or `amazon_ads_apply_create_campaign_negative_keyword`; `amazon_ads_apply_create_negative_target` for ASINs.
- Pauses: `amazon_ads_apply_bulk_keyword_states`, `amazon_ads_apply_target_state`, `amazon_ads_apply_product_ad_state`.
- Bid cuts: `amazon_ads_apply_bulk_keyword_bids` / `amazon_ads_apply_bulk_target_bids`.
- Report done / failed per row.

## Never
- Pause product ads or negate ASINs the user marked protected (🛡️).
- Negate a term that brings orders somewhere in the account without saying so.
- Negate the product's own main keyword or the user's own brand name.
- Act on terms with less than 10 clicks.
- Negate a term only because it has 0 orders, when it fits the product (same type, size, variant, price range). That is a bid or watchlist decision.
