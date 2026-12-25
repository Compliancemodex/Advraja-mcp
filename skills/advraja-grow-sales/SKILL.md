---
name: advraja-grow-sales
description: Grow Amazon sales from keywords that already win, through Advraja. For every keyword harvest it reads three reports together (the account's own search terms, the SQP report and the Brand Analytics search terms), adds each winner as a keyword (or ASIN target) on the product that sells, sets a safe bid, and queues the list for approval. Use when the user wants to grow sales, scale, harvest keywords or search terms, find new or winning keywords, or says "keyword harvest karo", "sales badhani h", "naye keyword do", "jo bik raha h usko aur chalao".
---

# Grow sales by harvesting search terms

Follow `advraja-core` for setup, defaults, safety limits, approval and reply style. Tables use the badges, one coloured table per topic, and the approval popups from its sections 6a and 6b.

**Language.** Every quoted sample line, button label and message in this skill is an example of tone and is often Hinglish. Write the same idea in the language of the user's latest typed message and follow `advraja-core` 6n: an English user gets no Hindi or Hinglish words at all.

## Thresholds (defaults — change here)

| Rule | Default |
|---|---|
| Harvest a search term | ≥ 2 orders in the window, ACoS ≤ target ACoS, `harvest_ok=true`, not already targeted |
| Strong winner | ≥ 5 orders and ACoS ≤ 0.7 × target → also suggest a phrase keyword |
| Starting bid | Tool's `suggested_bid`, never above break-even CPC, never below the marketplace minimum |
| Max new keywords per round | 30 |

## Three reports, every time (hard rule for any keyword harvest)

A request to harvest keywords, find winning keywords or add new keywords always reads all three reports below, in the same step and in parallel, never one after the other and never only the first. If a report has no rows for this account, say so in one line and go on with the rest.

| Source | What it shows | How a row qualifies |
|---|---|---|
| 🅢 Search terms (the account's own ad report) | What real shoppers typed before buying from your ads | The thresholds above: 2 or more orders, ACoS at or under target, harvest allowed, not yet targeted |
| 🅠 SQP (search query performance, for the products that have it switched on) | For each product, the searches where it was shown, clicked and bought, with the market's search volume | The product already gets purchases or clicks from that search, the search is specific to the product, and it is not already a keyword for that product |
| 🅑 Brand Analytics search terms (the whole marketplace) | The most searched terms and their rank | Demand signal only. A term from here is added only when it is also relevant to a product and shows up in 🅢 or 🅠, or the user asks for demand-led ideas |

How to combine them:
1. Put every candidate in one table with a Source column showing 🅢, 🅠 and 🅑. A term found in two or three reports goes first, because it has the most proof.
2. Rank by proof: own orders (🅢) first, then own purchases or clicks in 🅠, then market demand (🅑).
3. A row that has demand but no own sale yet is an "opportunity" row. It gets a low starting bid, a review date 7 days later, and is never marked ⭐.
4. Drop duplicates: terms already a keyword on that product (same text and match type), terms that belong to another product, and generic one-word terms that do not describe the product.
5. The SQP report only covers products that have it switched on, and its latest week is a few days old. Say the week and how many products are covered, in one line. The report's own "best ASIN" column is not reliable, so decide which product a term belongs to by reading the product title, not that column.
6. Bids, caps, stock check and approval follow the same rules for every source.

## Steps

**Step 0. Scope: which campaign (always first).** Run the scope picker of `advraja-core` 6p before any big data pull and before the target ACoS question: Popup A "Poora account ([N] campaigns) ya ek campaign?" (⭐ Poora account · 🎯 Ek campaign chunta hoon · ⬅️ Back · 🚪 Exit); for one campaign, the numbered campaign list as its own message, then Popup B with campaign buttons + ➡️ Next + ⬅️ Back. Never pick the campaign yourself. Skip it only when the user already named a campaign, product, ad group or "poora account". With one campaign chosen, pass its `campaign_id` (and `ad_group_id` if chosen) to every data call below, and say the scope in the headline.

**Scaling ladder (`advraja-core` 6q).** New keywords are step 4. If the product's best campaign is budget-capped or its proven keywords are under-bid, say so first and offer those steps (`advraja-budget-optimizer`, `advraja-fix-bids`), because new keywords in a capped campaign only share the same money.

0. **If no row has `harvest_ok=true`** (common in young or low-volume accounts, because the tool wants 10+ clicks): say so honestly. Then offer, as a popup, a "relaxed harvest": terms with 1+ order, ACoS ≤ target, relevant to the product, not irrelevant (`irrelevant_term=false`), at a small bid (at or below break-even CPC) and a review date 7 days later. Run it only if the user picks it, and mark every such row "relaxed".
1. Read the three reports together in one step: `amazon_ads_db_search_term_performance` with `winners_only=true`, `min_purchases=2`, `order_by=sales`, `limit=200`, the default window and the user's `target_acos_pct`; the SQP report for the latest available week for this account; and the Brand Analytics search terms for the same marketplace. Then merge them as described in "Three reports, every time".
2. Keep only rows with `harvest_ok=true` and not already targeted as exact.
   Extra guard: if the row's own triggering keyword text equals the query and its match type is EXACT, the term is already targeted — skip it even if `harvest_ok` says true. Also skip terms that exist as a paused exact keyword elsewhere; offer to re-enable that keyword instead of creating a duplicate. Trust the tool's `suggested_match_type` and `suggested_bid`; it already caps bids at break-even CPC and never suggests EXACT for zero-sale or high-ACoS terms.
3. **Where to place it:** the keyword goes on the product that actually sold. Use the tool's `sample_campaign` / ad group. Prefer an existing manual exact campaign for that product (find it with `amazon_ads_db_list_campaigns`, `include_ad_groups=true`). If none exists, propose creating one exact ad group in a manual campaign for that product, and say so clearly (creation rules in `launch-campaign`).
4. **ASIN-shaped queries (B0…)** → product target with `ASIN_SAME_AS` via `amazon_ads_apply_create_target`. Never a keyword.
5. **Avoid cannibalising:** after adding a term as exact in a manual campaign, propose adding it as `NEGATIVE_EXACT` in the auto or broad ad group where it was found, so the two do not bid against each other. Mark this as optional and explain it in one line.
5b. **Stock check before adding traffic:** for each product that would get a new keyword or target, read its FBA stock and days of cover with `amazon_fba_db_asin_fc_quantity` (one call for all these ASINs; rules in `advraja-core` 4a, FBA stock). A product with 🔴 cover (under 7 days) or 0 sellable units does not get new keywords this round: move its rows to a short "Stock aane ke baad" line with the stock date, and point to `stock-listing-guard`. 🟡 cover: keep the row but say it in its "Kyun". If the ledger is not synced for the account, or the product may sell FBM, do not block anything: say so in one line under the table.
6. Optional bid check for the top 10: `amazon_ads_get_bid_recommendations` for the target ad group; use the lower of Amazon's suggestion and break-even CPC.

## Output

Headline: "Ye N search terms pehle se bik rahe hain par aap inhe seedha target nahi kar rahe. Inse pichhle 30 din mein ₹X ki sale aayi."

| # | Product | Search term | Source (🅢 🅠 🅑) | Orders or clicks (with ACoS for 🅢 rows) | Add as | Kahan (campaign → ad group) | Bid |

That is 8 columns. For 🅠 and 🅑 rows the ACoS cell shows the clicks or the search rank instead, and the row says "opportunity" when there is no own sale yet.

Then: "Auto/broad mein negative exact (taaki aapas mein na lade)" as a short optional list.

Maths line for bid: "AOV ₹[X] × CVR [Y]% × [target]% = break-even CPC ₹[Z]; bid ₹[lower] rakha."

End with the approval popup (`advraja-core` 6b). Question: "N naye keywords ready hain. Kya karein?" Options: ✅ Keywords + negative exact dono · ➕ Sirf naye keywords · ☑️ Chune hue apply karo · ⏸️ Abhi nahi. Write the question and the buttons in the user's language (English labels are in `advraja-core` 6b); keep the same order and meaning. After the user answers, run the loop in `advraja-core` 6h: do exactly what the button means, show the result card, then keep going in the same topic.

## Applying
- `amazon_ads_apply_create_keyword` (`match_type=EXACT`, bid from the table).
- `amazon_ads_apply_create_target` for ASINs.
- Optional negatives: `amazon_ads_apply_create_negative_keyword`.
- New ad group if needed: `amazon_ads_apply_create_ad_group` then `amazon_ads_apply_create_product_ad` (pass ASINs only).
- Report done / failed per row.

## Never
- Harvest terms with `harvest_ok=false`, or with one lucky order.
- Harvest from only one report when the user asked for a keyword harvest.
- Add a term only because it is popular in the marketplace, with no tie to a product that sells.
- Put a keyword on a product other than the one that sold.
- Set a bid above break-even CPC.
- Add keywords for a product with 🔴 stock cover or 0 sellable FBA units.
