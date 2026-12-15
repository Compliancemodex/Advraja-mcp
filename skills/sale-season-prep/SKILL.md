---
name: sale-season-prep
description: Prepare Amazon Ads for big sale events through Advraja — Great Indian Festival, Prime Day, Diwali, Republic Day and other sales — with a before / during / after plan for budgets, bids and placements on the right products, each step queued for approval and rolled back after the event. Use when the user mentions an upcoming sale, festival season, Prime Day, "sale aa rahi h", "Diwali ke liye ads ready karo", or asks how to handle ads during a sale.
---

# Sale-season prep

Follow `advraja-core` for setup, defaults, safety limits, approval and reply style. Tables use the badges, one coloured table per topic, and the approval popups from its sections 6a and 6b.

**Language.** Every quoted sample line, button label and message in this skill is an example of tone and is often Hinglish. Write the same idea in the language of the user's latest typed message and follow `advraja-core` 6n: an English user gets no Hindi or Hinglish words at all.

## Ask first (only what is missing)
1. Which event and its dates (start, end). Do not guess dates — ask, or check if the user knows.
2. Which products will have a deal or discount, and whether stock is enough.
3. Extra money they are willing to spend during the event (₹/day or % over normal).

## Plan (defaults — change here)

| Phase | When | What |
|---|---|---|
| Lead-in | 7–10 days before | Run `advraja-cut-waste` so extra budget doesn't go to waste. Harvest winners (`advraja-grow-sales`). Raise bids +10% on top converting exact keywords for deal products. |
| Day before | 1 day before | Raise daily budgets of deal-product campaigns by 50–100% (within the user's extra budget). Top of Search +25 points on campaigns with good TOS ACoS. |
| During | Event days | Daily check (`advraja-account-review` daily mode) — budget running out by afternoon → raise again; ACoS > 2× target on a campaign → pull back. Expect higher CPC; judge on sales, not CPC. |
| Roll-back | Day after the event | Return budgets, bids and placements to the saved "before" values. Keep changes that clearly worked. **Cooldown warning:** a budget or bid raised the day before the event is still locked (7 days; bids also need 25 new clicks) on the day after it. Tell the user this when you make the plan, and at roll-back time show the 🔒 rows and use the "Phir bhi abhi karo" popup choice. Do not retry silently. |
| Review | 7 days after | Compare event vs normal: spend, sales, ACoS, new-to-brand if available. |

**Cooldowns:** Advraja locks budgets and bids for 7 days and placements for 14 days after a change. Check `next_change_allowed_at` for every campaign in the plan and schedule each change on a date when it is unlocked. If the event is too close for a lock to clear, say so and plan around it (for example, raise budget on a campaign that is not locked).

The event-time increases above are an exception to the normal per-round limits in `advraja-core`; say so clearly and keep within the user's stated extra budget.

## Steps
1. Find deal products' campaigns: `amazon_ads_db_advertised_product_performance` with each `asin`, then `amazon_ads_db_list_campaigns` for current budgets, bids context, placements.
2. **Save the "before" state** in your reply as a table (campaign, budget, TOS %, key bids). This is the roll-back list; ask the user to keep it, and offer to save it as a doc.
3. Build the phase plan with exact numbers per campaign.
4. Offer scheduled tasks in Claude: one for the day-before raise, daily checks during the event, and the roll-back. Each scheduled run must still show changes and ask before applying.

## Output

Headline: "[Event] plan: N campaigns, extra ₹X/din kul. Roll-back [date] ko."

1. Before-state table (roll-back list).
2. Phase-wise table: date | campaign | change | from → to.
3. Risks in 2–3 lines (stock-out during sale, CPC spikes).

End with the approval popup (`advraja-core` 6b). Question: "Lead-in wale changes abhi apply karoon?" Options: ✅ Haan, lead-in apply karo · 📅 Poora plan scheduled tasks mein daalo · ✏️ Plan badalna hai · ⏸️ Abhi nahi. Write the question and the buttons in the user's language (English labels are in `advraja-core` 6b); keep the same order and meaning. After the user answers, run the loop in `advraja-core` 6h: do exactly what the button means, show the result card, then keep going in the same topic.

## Applying
- Budgets: `amazon_ads_apply_campaign_budget`.
- Bids: `amazon_ads_apply_bulk_keyword_bids`.
- Placements: `amazon_ads_apply_campaign_placements` / `amazon_ads_apply_campaign_top_of_search`.
- Roll-back uses the same tools with the saved values. Cooldowns may block quick reversals; if so, explain and ask before retrying.
