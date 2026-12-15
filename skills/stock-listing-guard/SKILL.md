---
name: stock-listing-guard
description: Find Amazon Ads money going to products that cannot sell — out of stock, suppressed, inactive, or with a sudden loss of buy box or conversion — and offer to pause or protect them, through Advraja. Use when the user asks about stock, out-of-stock ads, suppressed listings, "stock khatam product pe ad chal rahe", or when sales drop while spend continues.
---

# Stock and listing guard

Follow `advraja-core` for setup, defaults, safety limits, approval and reply style.

**Language.** Every quoted sample line, button label and message in this skill is an example of tone and is often Hinglish. Write the same idea in the language of the user's latest typed message and follow `advraja-core` 6n: an English user gets no Hindi or Hinglish words at all.

## What Advraja can and cannot see
Advraja has ad reports, not inventory. Say this once. Use the best source available:
1. **If a seller-data connector is available** (for example an Amazon seller-data tool in this session), read inventory, listing status and buy box from it. Use it for stock, suppressed and inactive status.
2. **Otherwise use ad signals only**, and label every finding "possible", not certain:
   - impressions or clicks fell by more than 60% for a product versus its previous 14 days **and fell much more than the whole account did** (compare to the account's own change first; if every product fell, it is an account problem, hand it to `anomaly-alert`, not a listing problem);
   - clicks continue but orders fell to zero for 7+ days where the product normally sells (often out of stock, price or buy box);
   - a product ad that has spent in the last 3 days with zero orders in the last 14 and a history of orders.
   Use `amazon_ads_db_advertised_product_performance` in two windows and cross-check per `advraja-core` 6d. If `row_count` equals your `limit`, the older window is cut: raise the limit or query per campaign before comparing (`advraja-core` 4a).

## Output
Headline: "₹X pichhle 7 din mein aise products par gaya jo shayad bik nahi sakte." Table: product | spend last 7 days | orders last 7 days vs before | signal | confidence badge | action chip. Max 8 rows by money.

## Actions (only after the approval popup)
⏸️ Pause that product's ad only (`amazon_ads_apply_product_ad_state`, PAUSED; never the campaign) · 👀 Watch 3 more days · 💬 I know the reason (the user explains; save as note in the change log and do not flag it again this month). Always say how to turn it back on (Undo, or enable the ad again when stock returns) and offer a reminder. After the user answers, run the loop in `advraja-core` 6h: do exactly what the button means, show the result card, then keep going in the same topic.

## Never
State "out of stock" as a fact when the data is only ad signals. Pause a campaign or ad group for one product's problem.
