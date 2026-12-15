---
name: advraja-weekly-review
description: Weekly review for an Amazon Ads account through Advraja — what changed last week, before and after results for each change batch, what is still pending, and the next top actions. Can run every Monday as a scheduled task. Use when the user asks for a weekly review, "is hafte kya hua", "changes ka result dikhao", "pichhle badlav kaam kiye ya nahi", or wants a Monday summary.
---

# Weekly review with before and after

Follow `advraja-core` for setup, defaults, safety limits, approval and reply style. This skill is read-only until the user approves.

**Language.** Every quoted sample line, button label and message in this skill is an example of tone and is often Hinglish. Write the same idea in the language of the user's latest typed message and follow `advraja-core` 6n: an English user gets no Hindi or Hinglish words at all.

## Steps
1. Build the list of changes from `amazon_ads_db_change_history` first (last 7 days, the chosen account; it shows old and new values and failures), then add changes made outside Advraja from the performance data: `last_changed_at`, `last_change`, `placement_*` and `strategy_*` fields on `amazon_ads_db_campaign_performance` (`advraja-core` 6i). Then add the "Advraja change log" document (6e) for reasons and older notes. Read only its last rows; it can be very large and out of date. Say how recent its last entry is. If there is no log, review the last 7 days from performance data only.
2. List change batches from the last 7 to 28 days whose check date has arrived (7 days; 14 for placement and strategy).
3. For each batch compare the same metrics for the same length of time before and after, from the same report type (`amazon_ads_db_advertised_product_performance` for product-level, `amazon_ads_db_campaign_performance` for campaign-level; cross-check per `advraja-core` 6d). Say what changed in one line: spend, sales, orders, ACoS.
4. Verdict per batch: 🟢 worked, 🟨 too early or unclear, 🟥 did not help. Never claim a result the data does not show; flag short windows and sale days (6f).
5. For 🟥 batches offer Undo (only if not blocked by a cooldown; say so).
6. Account this week: spend, sales, orders, ACoS vs target, the 3 biggest movers, and anything locked until a date this coming week.
7. Next top 3 actions in the order of money, each handed to the right skill.

## Output
Headline: one line of the week. Table 1: batch | what changed | before → after | verdict chip. Table 2: next 3 actions. Then the approval popup: ⭐ the top action · another action · 🔀 Something else · 🚪 Exit / kuch aur. After the user answers, run the loop in `advraja-core` 6h: do exactly what the button means, show the result card, then keep going in the same topic.

## Scheduling
Offer once: "Har Monday subah ye review chalaon?" If a scheduled-task tool is available, create a read-only weekly task that runs this skill and notifies the user. A scheduled run never applies changes; it ends with the actions and waits for the user.

## Never
Apply anything from a scheduled run, re-offer an action the user declined, or compare windows of different lengths.
