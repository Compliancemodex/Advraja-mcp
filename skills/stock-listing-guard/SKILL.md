---
name: stock-listing-guard
description: Find Amazon Ads money going to products that cannot sell — out of stock, suppressed, inactive, or with a sudden loss of buy box or conversion — and offer to pause or protect them, through Advraja. Use when the user asks about stock, out-of-stock ads, suppressed listings, "stock khatam product pe ad chal rahe", "warehouse qty", "kitne din ka stock", "stock zero ho to ad pause karo", or when sales drop while spend continues.
---

# Stock and listing guard

Follow `advraja-core` for setup, defaults, safety limits, approval and reply style.

**Language.** Every quoted sample line, button label and message in this skill is an example of tone and is often Hinglish. Write the same idea in the language of the user's latest typed message and follow `advraja-core` 6n: an English user gets no Hindi or Hinglish words at all.

## Where the stock data comes from (in this order)
1. **Advraja FBA stock first:** `amazon_fba_db_asin_fc_quantity` with the account's `account_id`, `group_by=asin_fc`, `disposition=SELLABLE`, `shipped_last_n_days=14`. It gives sellable units per ASIN and warehouse, inbound units and the shipping rate. Follow the FBA stock rules in `advraja-core` 4a (empty result, source labels, days of cover, data lag).
   - **Out of stock (pakka):** 0 sellable units in every warehouse, inbound 0, and ad spend in the last 3 days.
   - **About to run out:** days of cover under 7 (🔴). Propose acting now, before the money is wasted.
   - Units that only sit in a damaged disposition (`disposition=ALL`) are not sellable stock.
2. **If the Advraja ledger is empty for this account** (not synced; re-check per `advraja-core` 4a, since data can arrive during the chat) and another seller-data connector is in this session, read inventory, listing status and buy box from it, and say which source it is.
3. **Suppressed, inactive or lost Buy Box** are not in the ledger. For these, and when no stock data exists, use ad signals only, and label every finding "possible", not certain:
   - impressions or clicks fell by more than 60% for a product versus its previous 14 days **and fell much more than the whole account did** (compare to the account's own change first; if every product fell, it is an account problem, hand it to `anomaly-alert`, not a listing problem);
   - clicks continue but orders fell to zero for 7+ days where the product normally sells (often out of stock, price or buy box);
   - a product ad that has spent in the last 3 days with zero orders in the last 14 and a history of orders.
   Use `amazon_ads_db_advertised_product_performance` in two windows and cross-check per `advraja-core` 6d. If `row_count` equals your `limit`, the older window is cut: raise the limit or query per campaign before comparing (`advraja-core` 4a).

## Output
Headline: "₹X pichhle 7 din mein aise products par gaya jo shayad bik nahi sakte." Cards (`advraja-core` 6k): product | FBA stock and warehouses (with the data date) | days of cover badge | spend last 7 days | orders last 7 days vs before | signal (pakka from stock data, "shayad" from ad signals) | confidence badge | action chip. Max 8 by money.

To see total and organic sales for these products, use `amazon_organic_vs_ad_sales` (`advraja-core` 4a): a product whose sales are almost all from ads loses those sales when its ads stop, so say so before a pause on low (not zero) stock.

## Actions (only after the approval popup)
⏸️ Pause that product's ad only (`amazon_ads_apply_product_ad_state`, PAUSED; never the campaign) · 👀 Watch 3 more days · 💬 I know the reason (the user explains; save as note in the change log and do not flag it again this month). Always say how to turn it back on (Undo, or enable the ad again when stock returns) and offer a reminder.

**Stock rule (pause at zero).** When the user asks to pause an ASIN's ads as soon as its stock reaches 0 ("jaise hi qty zero ho pause kar dena"), build it with `advraja-rules`: measure = FBA sellable stock from `amazon_fba_db_asin_fc_quantity`, action = pause only that ASIN's ENABLED product ads (list their ad ids and campaigns from `amazon_ads_db_advertised_product_performance` with `asin`), checked twice a day. Pausing reduces spend, so auto-apply may be offered under `advraja-rules`; switching the ads back on when stock returns raises spend, so the run only tells the user and waits for a yes. Call the stock tool again right before building the rule (not an earlier answer). If the ledger is not synced for that account, say so and do not build it on another source without the user's yes. In the task prompt, have each run read the stock fresh, show the ledger date it used, and stop without pausing if the stock result is empty (empty means no data, not zero stock). A product the user protected from ACoS cuts can still have a stock rule: stock zero is a different reason; say this in one line. After the user answers, run the loop in `advraja-core` 6h: do exactly what the button means, show the result card, then keep going in the same topic.

## Never
State "out of stock" as a fact when the data is only ad signals. Show missing ledger data as 0 stock. Pause a campaign or ad group for one product's problem.
