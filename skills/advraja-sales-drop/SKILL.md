---
name: advraja-sales-drop
description: Explain why Amazon ad sales or orders dropped, using Advraja data — compares two periods and ranks causes such as bid or budget cuts, paused campaigns or keywords, budgets running out, placement or bidding-strategy changes, lost search-term traffic, falling conversion, or lower search demand, by money lost. Use when the user says sales are down, orders fell, ACoS suddenly rose, or asks "sales kyun giri", "kya badla", "orders kam ho gaye".
---

# Why did sales drop?

Follow `advraja-core` for setup, defaults, safety limits, approval and reply style. Tables use the badges, one coloured table per topic, and the approval popups from its sections 6a and 6b.

**Language.** Every quoted sample line, button label and message in this skill is an example of tone and is often Hinglish. Write the same idea in the language of the user's latest typed message and follow `advraja-core` 6n: an English user gets no Hindi or Hinglish words at all.

## Periods
- If the user names dates, use them.
- Otherwise: "drop period" = last 7 complete days (ending 3 days ago, the standard window in `advraja-core`; say that the newest days are still filling in); "before" = the 7 days before that. If the drop started earlier ("pichhle mahine se"), compare 30 vs 30.

## Diagnose in this order (stop digging where the money is explained)

1. **Account level:** `amazon_ads_db_campaign_performance` for both periods. Split the sales change into: fewer impressions → fewer clicks (traffic problem) vs same clicks but fewer orders (conversion problem) vs lower order value.
2. **Which campaigns lost the most sales:** same data, per campaign, sorted by sales lost.
3. **For the top 3 losing campaigns, check what changed:**

   - **Change history:** read `amazon_ads_db_change_history` for that campaign first (every change made through Advraja, with date, old and new value). Then performance rows carry `last_change`, `strategy_last_change` and `placement_last_change` with dates. A change that lines up with the start of the drop is strong evidence — mark it "pakka" and quote it ("6 Dec: bidding strategy 'up and down' se 'down only' kiya gaya").
   - Campaign state, budget, bidding strategy, placement %: `amazon_ads_db_list_campaigns` (current values). Ask the user if they or someone changed settings, since Advraja keeps a log of changes made through it ("Past executions").
   - Budget running out: spend ≈ budget every day now but not before.
   - Keywords/targets: `amazon_ads_db_keyword_performance` and `amazon_ads_db_target_performance` per campaign for both periods — which ones lost clicks (bid cut? paused? outbid?) or lost orders.
   - Placement mix: `amazon_ads_db_placement_performance` — did Top of Search share fall?
4. **Search terms:** `amazon_ads_db_search_term_performance` (`winners_only=false`) for both periods — top converting terms that lost clicks or orders.
5. **Products:** `amazon_ads_db_advertised_product_performance` — an ASIN that suddenly stopped getting impressions or orders often means stock-out, suppressed listing, lost Buy Box or price change. Check stock with `amazon_fba_db_asin_fc_quantity` (0 sellable units or 🔴 cover = "pakka" stock cause). Listing, Buy Box and price are not in Advraja; for those say "ye ads ke bahar ki problem lag rahi hai — Seller Central mein listing / price check karo".
5b. **Total vs ad sales:** `amazon_organic_vs_ad_sales` with `group_by=summary` and `day` for both periods (same-dates rule in `advraja-core` 4a). It shows whether the drop is in ad sales, organic sales or both: organic falling while ads hold points to ranking, stock or listing; ads falling while organic holds points to the ads levers above.
6. **Demand:** if Brand Analytics data exists, `amazon_brand_analytics_sqp` for the main ASIN — did search volume for its top queries fall (seasonality)?

## Output

Headline: "Ad sales ₹X se ₹Y (−Z%). Sabse bada kaaran: [one line]."

| # | Kaaran | Kahan (campaign / keyword / product) | Kitni sale gayi (₹/hafta) | Saboot (numbers) | Kya karein |

Rank by sales lost. Label each cause "pakka" (data clearly shows it) or "shayad" (likely, needs a check). Keep causes outside ads (stock, listing, price, seasonality) in the table too, clearly marked.

End with the fixes that Advraja can do now (restore a bid, raise a capped budget, re-enable a keyword) and ask with a popup (`advraja-core` 6b): "Inme se kaunse theek kar doon?", one option per fix plus "⏸️ Abhi nahi". Then follow the approval steps of the matching skill.

## Never
- Blame one cause without numbers.
- Change anything before the user picks a fix.
