---
name: asin-campaign-map
description: Show which product (ASIN) runs in which campaigns and ad groups through Advraja, with spend, sales and ACoS per placement of the product, flags for duplicates, products with no ads and products running only in paused campaigns, and buttons to act right there (pause the product's ad in one campaign, add it to another, build a new campaign, open its full profile). Use when the user asks which ASIN is in which campaign, where a product is advertised, "kaunsa asin kis campaign mein hai", "ye product kahan kahan chal raha hai", or wants to clean up product placement across campaigns.
---

# ASIN to campaign map

Follow `advraja-core` for setup, defaults, safety limits, approval and reply style. Tables, buttons, confidence badges and the cross-check come from its sections 6a to 6f. This skill only reads data until the user presses an action button.

**Language.** Every quoted sample line, button label and message in this skill is an example of tone and is often Hinglish. Write the same idea in the language of the user's latest typed message and follow `advraja-core` 6n: an English user gets no Hindi or Hinglish words at all.

## Steps
1. Window: the standard window (30 days ending 3 days ago).
2. Read where each product runs: `amazon_ads_db_advertised_product_performance` for the window, `limit=500`. Each row has `asin`, `campaignId`, `adId`, spend, sales, orders, clicks.
3. Read the structure: `amazon_ads_db_list_campaigns` (`state` empty for all) to turn campaign IDs into names, states and budgets. For ad group names use `amazon_ads_list_ad_group_contents` only for the products the user opens.
4. If the user wants every product including those with no ads, add `amazon_ads_db_lookup_product_skus` and compare: products in the catalogue with no row in step 2 are "No ads".
5. Group by ASIN. For each ASIN compute: number of campaigns, total spend, sales, orders, ACoS, and per campaign the same numbers plus whether the campaign is enabled or paused.
6. Badge each ASIN (use the `product-level-view` groups for the performance part) and add a structure flag:

| Flag | Rule | Meaning |
|---|---|---|
| 🔁 Many places | ASIN runs in 4 or more enabled campaigns | Budget is split; check overlap |
| 🟥 Only losing | Every enabled campaign it runs in has ACoS above 1.5 × target | Nothing is working for it |
| 🟨 Only paused | It appears only in paused or ended campaigns | Not being advertised now |
| ⬜ No ads | In the catalogue, no ads in the window | Candidate for a launch |
| 🛡️ Protected | In the user's protected list | Never propose a pause |

Apply the 6d cross-check: the product's total from this report is the number to trust; never judge a product from one campaign's report alone.

## Output
Headline: "N products, M enabled campaigns. X products run in 4+ campaigns, Y have no ads."

One coloured table (teal, products), max 8 rows, biggest spend first, then a collapsed last row:

| # | Product (short name …ASIN) | Campaigns | Spend | Orders | ACoS | Flag | Where (top 3) |

"Where" shows the 3 biggest campaign names (cut to about 25 characters) each with its ACoS badge. A detail panel or an extra reply shows every campaign for a product when the user opens it.

Then show a buttons popup (`AskUserQuestion`), question "What do you want to do with these products?":
- ⭐ the single most useful action for the biggest problem, marked Recommended with its reason
- 🔎 Open the full map of one product. Name the product in the button text, chosen by you: the one with the biggest problem or money at stake (for example "Full map of [product name]"). When the user presses it, show that map at once; do not ask which product. Under the map offer "🔄 Another product" (top 3 other products as options) and the action buttons.
- ➕ Add a product to another campaign
- 🆕 Build a campaign for a product with no ads (`launch-campaign`)

## Rule: choose, then show
When the user presses a button that opens something (a full map, a detail, a campaign), show it straight away. Never answer a button press with another popup asking which one. If the button needs a target, the button text already names it, because you chose it when you made the buttons. The user can always type a different product in the chat.

## Acting from the map
Every action shows its exact change and the money effect first, then the approval buttons from 6b. Apply only what was approved.
- **Pause a product in one campaign:** `amazon_ads_apply_product_ad_state` with the `adId` from step 2, state PAUSED. Before it, say where else the product still runs (cross-check, 6d). If this is its only enabled place, say the product will stop being advertised and ask again with buttons "⏸️ Pause anyway · 👀 Watch · ⏭️ Skip". Protected products are never paused.
- **Add a product to another campaign:** pick the ad group with the same product family (names, keywords), then `amazon_ads_apply_create_product_ad` with `asins` only (never ask for SKUs). Warn if the product already runs there, then follow "Check every product first, and keep asking until each one is settled" in `launch-campaign` (pause it there, keep it running there too, change its bid or budget, or something else, one product at a time).
- **Re-enable a paused ad:** `amazon_ads_apply_product_ad_state` with state ENABLED.
- **Start a campaign for a product:** hand over to `launch-campaign`.
- **Full product profile:** hand over to `product-level-view`.

After applying, follow 6e (log, undo, follow-up date).

## Never
- Judge a product by one campaign's numbers when its other campaigns are in the report.
- Pause the last enabled ad of a product without a separate yes.
- Touch protected items.
