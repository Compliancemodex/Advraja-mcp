---
name: advraja-account-review
description: Daily health check or weekly review of an Amazon Ads account through Advraja — where spend, sales and ACoS stand versus last period, what broke, and the top 5 actions ranked by money, ready to queue for approval. Use when the user asks for a daily check, weekly review, "aaj kya dekhna h", "is hafte kya karu", top priorities, or to optimize the account without a full written audit.
---

# Account review (daily or weekly)

Follow `advraja-core` for setup, defaults, safety limits, approval and reply style. Tables use the badges, one coloured table per topic, and the approval popups from its sections 6a and 6b.

**Language.** Every quoted sample line, button label and message in this skill is an example of tone and is often Hinglish. Write the same idea in the language of the user's latest typed message and follow `advraja-core` 6n: an English user gets no Hindi or Hinglish words at all.

## Pick the mode
- **Daily** ("aaj", "roz", "daily check"): last 7 days vs the 7 days before; quick, 2-minute read; only flags.
- **Weekly** (default for "review", "is hafte"): last 7 complete days vs previous 7, plus 30-day context; flags + top 5 actions.

Daily mode may include yesterday for spend. For sales and ACoS judgements end the window 3 days ago (attribution lag) and say that the newest days are provisional.

## Steps

1. **Account totals:** `amazon_ads_db_campaign_performance` for both periods (`start_date` / `end_date`), `limit=200`. Sum spend, sales, orders, clicks; compute ACoS, CPC, CVR. Show the change in %.
2. **Flags (both modes):**
   - Spend up > 25% with sales flat or down
   - A campaign whose ACoS jumped > 1.5 × its previous value with ≥ ₹1,000 spend
   - Campaigns spending ≥ 90% of budget daily (winners → `advraja-budget-optimizer`)
   - Campaigns or ad groups that went to zero impressions (paused, out of budget, or product issue)
   - Advertised products with spend and zero orders this period (`amazon_ads_db_advertised_product_performance`)
3. **Weekly only — find the top actions** by running the core checks of other skills, lightly:
   - Wasted search terms (`advraja-cut-waste` rules)
   - Harvestable winners (`advraja-grow-sales` rules)
   - Bids far from ideal on the biggest spenders (`advraja-fix-bids` rules)
   - Capped winners (`advraja-budget-optimizer` rules)
   Rank everything by monthly money impact (₹ saved or ₹ extra sales) and keep the top 5.

## Output

**Daily:**
"Pichhle 7 din: Spend ₹X (↑12%), Sales ₹Y (↓4%), ACoS 34.2% (pehle 29.8%)."
Then 1–5 bullet flags, each with the campaign/product and the number. If nothing is wrong: "Sab theek hai, koi badi problem nahi."

**Weekly:**
1. Scorecard table: metric | is hafte | pichhle hafte | change.
2. "Is hafte ke top 5 kaam":

| # | Kaam | Product / campaign | Paisa (₹/mahina) | Skill |

3. Then a popup (`advraja-core` 6b) "Inme se kaunsa pehle karoon?" with the top 3 actions as options plus "✅ Top 5 sab (pehle exact changes dikhao)". Show the exact changes before applying anything.

When the user picks items, run the matching skill for those items only, and follow its approval steps.

## Scheduling
If the user wants this every morning or every Monday, offer to set up a scheduled task in Claude that runs this skill (daily mode on weekdays, weekly mode on Monday).
