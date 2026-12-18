---
name: advraja-budget-optimizer
description: Find Amazon Ads campaigns that run out of budget while performing well, estimate the sales lost, and queue safe budget raises through Advraja — or, when total spend must stay the same, move budget from loss-making campaigns to winners. Use when the user asks which campaigns are budget-capped or run out of budget, whether to raise budgets, how to split a fixed budget, or says "budget khatam ho jata h", "budget kahan lagau".
---

# Budget optimizer

Follow `advraja-core` for setup, defaults, safety limits, approval and reply style. Tables use the badges, one coloured table per topic, and the approval popups from its sections 6a and 6b.

**Language.** Every quoted sample line, button label and message in this skill is an example of tone and is often Hinglish. Write the same idea in the language of the user's latest typed message and follow `advraja-core` 6n: an English user gets no Hindi or Hinglish words at all.

## Two modes
- **Raise mode (default):** user is open to spending more on winners.
- **Reallocate mode:** user says total budget must stay the same ("budget nahi badha sakta", "isi paise mein"). Ask once if unclear.

## Rules (defaults — change here)

| Rule | Default |
|---|---|
| Budget-capped | Average daily spend ≥ 90% of daily budget over the window |
| Winner | Campaign ACoS ≤ target ACoS with ≥ 5 orders in the window |
| Loser | ACoS > 1.5 × target, or ≥ ₹1,500 spend and 0 orders |
| Raise per round | +30% max (or up to the lost-sales estimate, whichever is lower) |
| Cut per round | −50% max; never below the marketplace minimum |

## Steps

**Step 0. Scope: which campaign (always first).** Run the scope picker of `advraja-core` 6p before any big data pull and before the target ACoS question: Popup A "Poora account ([N] campaigns) ya ek campaign?" (⭐ Poora account · 🎯 Ek campaign chunta hoon · ⬅️ Back · 🚪 Exit); for one campaign, the numbered campaign list as its own message, then Popup B with campaign buttons + ➡️ Next + ⬅️ Back. Never pick the campaign yourself. Skip it only when the user already named a campaign, product, ad group or "poora account". With one campaign chosen, pass its `campaign_id` (and `ad_group_id` if chosen) to every data call below, and say the scope in the headline.

**Scaling ladder (`advraja-core` 6q).** This skill is step 1 of the ladder: when a capped campaign holds a winner, its budget comes before any bid raise. A campaign that spends far below its budget is not capped; say so and point to bids or keywords instead.

1. `amazon_ads_db_campaign_performance`, default window, `order_by=spend`, `limit=100`.
2. `amazon_ads_db_list_campaigns` to get each campaign's current daily budget, state, bidding strategy and portfolio.
3. Average daily spend = spend ÷ number of days in the window. Compare with the daily budget.
4. **Raise mode:** for each capped winner:
   - Missed sales estimate (rough) = (budget-capped share of the day lost) × average daily sales. If you cannot tell when in the day the budget runs out, say "andaza" and use: extra budget × campaign ROAS.
   - Propose the new budget.
   - Check portfolio caps (`amazon_ads_db_list_portfolios`): if the portfolio has a budget cap that will block the raise, say so and offer `amazon_ads_apply_update_portfolio`.
4b. **Stock check before any raise:** list the products each capped winner advertises (`amazon_ads_db_advertised_product_performance` for that campaign) and read their FBA stock and days of cover with `amazon_fba_db_asin_fc_quantity` (one call; rules in `advraja-core` 4a, FBA stock). If the campaign's main product (the one with most of its ad sales) has 🔴 cover (under 7 days) or 0 sellable units, do not raise that budget: show it in one line "Stock kam hai, budget nahi badhaya" with the stock date, and point to `stock-listing-guard`. Budget cuts are not blocked. If the ledger is not synced, or the product may sell FBM, do not block: say so in one line under the table.
5. **Reallocate mode:** list losers and winners. Move money from losers (cut) to capped winners (raise) so the total daily budget stays the same. Show the before/after total.
6. A capped campaign with ACoS above target is **not** a budget problem.
7. **Budget isn't the limit:** if a campaign spends less than 50% of its daily budget on average, raising its budget does nothing. Say so, and point to the real cause (bids too low, keywords paused, bidding strategy changed) — `advraja-fix-bids` or `advraja-sales-drop`.
8. Budgets changed in the last 7 days are locked by Advraja's cooldown; show them as 🔒 with the date. Point to `advraja-fix-bids` or `advraja-cut-waste` instead.

## Output

Headline: "N achhe campaigns ka budget roz khatam ho raha hai. Budget badhane se lagbhag ₹X/din extra sale ka mauka hai."

| # | Campaign | Budget/din | Kharcha/din | ACoS | Naya budget | Extra kharcha/din | Extra sale/din |

Products in each campaign go in one short line under the table.

Reallocate mode: two tables (kam karo / badhao) and one line "Kul budget pehle ₹A/din, baad mein ₹A/din".

End with the approval popup (`advraja-core` 6b). Question: "N budgets badalne layak hain (extra kharcha ₹X/din). Kya karein?" Options: ✅ Sab apply karo · 🎯 Sirf sabse bade 3 · ✏️ Main campaigns chunta hoon · ⏸️ Abhi nahi. Write the question and the buttons in the user's language (English labels are in `advraja-core` 6b); keep the same order and meaning. After the user answers, run the loop in `advraja-core` 6h: do exactly what the button means, show the result card, then keep going in the same topic.

## Applying
- `amazon_ads_apply_campaign_budget` with `change_type=set_to` and the new absolute budget.
- Portfolio cap: `amazon_ads_apply_update_portfolio`, only if the user approved it separately.
- Mention that the total daily spend can rise by ₹X and the user can roll back anytime.
