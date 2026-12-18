---
name: advraja-fix-bids
description: Right-size Amazon Ads keyword and product-target bids through Advraja — cut bids where ACoS runs above target, raise them for efficient winners that get too few clicks, each with the maths shown, queued for approval. Use when the user says bids are too high or low, keywords cost too much, ACoS is high on some keywords, winners are under-bid, or "bid theek karo", "cpc zyada h".
---

# Fix bids

Follow `advraja-core` for setup, defaults, safety limits, approval and reply style. Tables use the badges, one coloured table per topic, and the approval popups from its sections 6a and 6b.

**Language.** Every quoted sample line, button label and message in this skill is an example of tone and is often Hinglish. Write the same idea in the language of the user's latest typed message and follow `advraja-core` 6n: an English user gets no Hindi or Hinglish words at all.

## Formula

For each keyword or target with enough data (≥ 10 clicks, and for raises ≥ 2 orders):

- Current CPC = spend ÷ clicks
- Conversion rate (CVR) = orders ÷ clicks. With few clicks this jumps around, so blend it with the account CVR: CVR used = (orders + 20 × account CVR) ÷ (clicks + 20). Say "andaza" when clicks < 30.
- Average order value (AOV) = sales ÷ orders (if < 2 orders, use the campaign's AOV)
- **Ideal bid = AOV × CVR × target ACoS**
- New bid = move from current bid toward ideal bid, within the limits below.

## Rules (defaults — change here)

| Situation | Action | Limit per round |
|---|---|---|
| ACoS > 1.2 × target | Cut toward ideal bid | Max −30% |
| ACoS between 0.8× and 1.2× target | Leave alone | — |
| ACoS < 0.8 × target and impressions low or clicks < 1/day | Raise toward ideal bid | Max +20% |
| Clicks ≥ 15, 0 orders | Cut 30%, or hand to `advraja-cut-waste` if already cut before | Max −30% |
| < 10 clicks | Leave alone ("data kam hai") | — |
| Changed in last 7 days | Leave alone | — |

Never raise a bid above break-even CPC. Never set a bid below the marketplace minimum (if unsure, keep at least the current bid floor shown by `amazon_ads_get_bid_recommendations`).

## Steps

**Step 0. Scope: which campaign (always first).** Run the scope picker of `advraja-core` 6p before any big data pull and before the target ACoS question: Popup A "Poora account ([N] campaigns) ya ek campaign?" (⭐ Poora account · 🎯 Ek campaign chunta hoon · ⬅️ Back · 🚪 Exit); for one campaign, the numbered campaign list as its own message, then Popup B with campaign buttons + ➡️ Next + ⬅️ Back. Never pick the campaign yourself. Skip it only when the user already named a campaign, product, ad group or "poora account". With one campaign chosen, pass its `campaign_id` (and `ad_group_id` if chosen) to every data call below, and say the scope in the headline.

**Scaling ladder (`advraja-core` 6q).** Bid raises are step 2: before raising a winner's bid, check that its campaign is not budget-capped (if it is, propose the budget raise from `advraja-budget-optimizer` first and hold the bid raise). Before reversing a recent bid cut, follow the recent-change rule in `advraja-core` 4a.

1. Keywords: `amazon_ads_db_keyword_performance`, default window, `limit=500`.
2. Product targets: `amazon_ads_db_target_performance`, same window.
3. Current bids and IDs: from the performance rows; if a bid is missing, use `amazon_ads_list_ad_group_contents` for that ad group.
4. Apply the rules. Skip branded keywords unless the user includes them.
4b. **Stock check before any raise:** for the products behind the "Bid badhao" rows, read FBA stock and days of cover with `amazon_fba_db_asin_fc_quantity` (one call; rules in `advraja-core` 4a, FBA stock). Never raise a bid for a product with 🔴 cover (under 7 days) or 0 sellable units: move the row out of "Bid badhao" into one line "Stock kam hai, bid nahi badhaya" with the stock date, and point to `stock-listing-guard`. Bid cuts are not blocked by low stock. If the ledger is not synced, or the product may sell FBM, do not block: say so in one line under the table.
5. Optional sanity check on the 10 biggest raises: `amazon_ads_get_bid_recommendations`. If Amazon's range is far below your new bid, use the lower value.
6. If many keywords in one campaign need the same direction, mention that placement settings or bidding strategy may be the real cause and offer `placement-optimizer`.

## Output

Headline: "N bids kam karne layak, M bids badhane layak. Andaza: ₹X/mahina bachat aur ₹Y extra sales ka mauka."

Two tables — "Bid kam karo" first, then "Bid badhao":

| # | Product | Keyword / target | Orders | ACoS | Bid: abhi → naya | Action | Kyun (maths) |

Maths column example: "AOV ₹[X] × CVR [Y]% × [target]% = ₹[ideal]; ₹[old] → ₹[new] (−30% limit)".

End with the approval popup (`advraja-core` 6b). Question: "N bids kam aur M bids badhane layak hain. Kya karein?" Options: ✅ Dono apply karo · 🔻 Sirf bid kam karo · ☑️ Chune hue apply karo · ⏸️ Abhi nahi. Write the question and the buttons in the user's language (English labels are in `advraja-core` 6b); keep the same order and meaning. After the user answers, run the loop in `advraja-core` 6h: do exactly what the button means, show the result card, then keep going in the same topic.

## Applying
- Keywords: `amazon_ads_apply_bulk_keyword_bids` with `change_type=set_to` (max 100 per call).
- Targets: `amazon_ads_apply_bulk_target_bids`.
- Single item: `amazon_ads_apply_keyword_bid` / `amazon_ads_apply_target_bid`.
- If a cooldown blocks a row, list it as "abhi nahi, X din baad".

## Ad group default bid
Keywords and targets with their own bid ignore the ad group's default bid, but any new keyword or target added without a bid, and auto-targeting in auto campaigns, use it. Check it once per review:
1. For each ad group that holds spend, read the default bid (`amazon_ads_db_list_campaigns` with ad groups, or `amazon_ads_list_ad_group_contents`).
2. Compare it with the break-even CPC (`advraja-core` 2) and with the average CPC the ad group actually pays. Flag a default bid that is above break-even CPC (it overpays new targets), or far below the real CPC (new targets never serve).
3. Propose a new default bid in the same table and approval as the other bids. Apply with `amazon_ads_apply_adgroup_bid`. The same cooldown and approval rules apply.
