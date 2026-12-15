---
name: lock-calendar
description: Show what is locked and when it unlocks on an Amazon Ads account through Advraja — bids, budgets, placements and strategies in cooldown — as a dated calendar, with the next action ready for each unlock date. Use when the user asks what can be changed now, "kab tak lock hai", "15 tareekh ko kya khulega", "abhi kya badal sakte hain", or before planning a change.
---

# Lock calendar

Follow `advraja-core` for setup, defaults, safety limits, approval and reply style. This skill only reads.

**Language.** Every quoted sample line, button label and message in this skill is an example of tone and is often Hinglish. Write the same idea in the language of the user's latest typed message and follow `advraja-core` 6n: an English user gets no Hindi or Hinglish words at all.

## Steps
1. Get every enabled campaign of the chosen account with `amazon_ads_db_campaign_performance` (`order_by=spend`, `limit` of at least 200, the standard window). Add enabled campaigns that have no row from `amazon_ads_db_list_campaigns` (`state=ENABLED`, `include_ad_groups=false`) as "no data yet".
2. For each campaign row read `next_change_allowed_at` (this is the **budget** lock; `last_change` shows the budget move), `placement_next_change_allowed_at` and `strategy_next_change_allowed_at`. Keyword and target bids lock **per item** (7 days and 25 new clicks) and are not in the campaign row: for the campaigns the user cares about read `last_changed_at`, `next_change_allowed_at` and `cooldown_clicks_remaining` from `amazon_ads_db_keyword_performance` (and `amazon_ads_db_target_performance` for auto campaigns), with `campaign_id` and a `limit` large enough. If the result says `truncated`, raise the limit or say how many were not read. A note that data "starts later than asked" is normal for a campaign created after the window start: leave it out. A keyword can still be locked after its date if clicks remain.
3. Group by unlock date. Pauses, negatives and state changes are never locked; say so once.
4. For each unlock date add the planned action in one line and which skill does it, using only things the user has already seen or approved earlier in this chat, or the standard review ("budget review dekhna").

## Output
Headline: "Abhi N cheezein locked hain; sabse pehle [date] ko X khulengi." Table: date | what unlocks | campaigns | last change | next step | chip (🔒 locked, 🟢 open now). Today's open items first. Then the popup: ⭐ do the open items now · 📅 Put reminders in scheduled tasks for the unlock dates · 🔀 Something else · 🚪 Exit / kuch aur. After the user answers, run the loop in `advraja-core` 6h.

## Never
Promise a change on an unlock date (the data may have moved), or offer to bypass a lock unless the user insists after hearing the last change and the date.
