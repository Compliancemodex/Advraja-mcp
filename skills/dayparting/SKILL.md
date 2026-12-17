---
name: dayparting
description: Set up, check, change, pause or remove Advraja Day Parting schedules for Amazon Sponsored Products — budget, bid or campaign on/off changes at chosen hours of chosen days (IST), run by Advraja's own scheduler — and show what each run changed. Use when the user asks for dayparting, hour-wise or time-wise ads, "raat ko ads band karo", "subah budget badhao", "sirf din mein ads chalao", "weekend pe bid badhao", "day parting dikhao", "day parting ka log", or wants ads to change by time of day.
---

# Day Parting

Follow `advraja-core` for setup, defaults, safety limits (3, 3b), approval (4), the change log and undo (6e) and reply style. Popups come from 6b and 6c, the conversation loop from 6h.

**Language.** Every quoted sample line, button label and message in this skill is an example of tone and is often Hinglish. Write the same idea in the language of the user's latest typed message and follow `advraja-core` 6n.

## What Day Parting is (say this once, in plain words)

A Day Parting schedule is stored in Advraja and run by Advraja's own scheduler (cron, Asia/Kolkata time), not by Claude and not by a scheduled task. At the listed day and hour it changes live Amazon campaigns: their budget, their keyword and target bids, or their state (on / paused). Advraja keeps a snapshot of the original values so they can be restored (revert). Creating or editing a schedule does not touch Amazon by itself; the scheduler does, at the listed hours.

## Tools

| Need | Tool |
|---|---|
| List schedules | `amazon_dayparting_list` (`status` all, draft, active, paused or archived; `profile_id`; `search`) |
| One schedule's rules and campaigns | `amazon_dayparting_get` (`day_parting_id`) |
| Create | `amazon_dayparting_create` (`name`, `campaign_ids` comma-separated, `rules_json`, optional `scheduler_type`, `status`, `profile_id`) |
| Change | `amazon_dayparting_update` (`rules_json` replaces all rules; `campaign_ids` alone remaps the rules onto the new campaigns) |
| Pause, activate, draft, archive | `amazon_dayparting_set_status` |
| Remove | `amazon_dayparting_delete` |
| Put Amazon back to the original values | `amazon_dayparting_force_revert` |
| What each run did | `amazon_dayparting_logs`, then `amazon_dayparting_log_details` (`execution_log_id`) for old → new per campaign and any errors |

**Rules JSON.** An array of rules, each `{"action": ..., "value": ..., "entries": [{"day": "Mon", "hour": 9}, ...]}`. Actions: `increase_budget`, `decrease_budget`, `target_budget`, `increase_bid`, `decrease_bid`, `target_bid`, `enabled`, `paused`. For increase / decrease the value is a percent; for `target_*` it is an amount in the account currency; `enabled` and `paused` take no value. Hours are 0–23 in IST (`"time": "3 PM"` also works). **One action family per schedule**: budget, bid or campaign state, never mixed (mixed rules are rejected). Set `scheduler_type` to the same family.

## Before building

1. Account and profile per `advraja-core` 1. Writes and campaign ids belong to the **active profile**: switch it first and pass `profile_id`.
2. Read the existing schedules: `amazon_dayparting_list` with `status=all` for the account. **A campaign can be in only one active schedule**; creating or activating one that overlaps fails. Show any overlap and ask whether to edit that schedule instead.
3. **Hourly data:** Advraja's reports are daily, with no hour-of-day sales or clicks (see `advraja-core` 4a, "Hourly data", for how to re-check when the user says it has been synced; a schedule's `metric` field is empty, so schedules carry no hourly numbers either). Never claim which hours sell best from Advraja data, and never invent an hourly pattern. Build the hours from what the user knows (their business hours, when orders come in, a known slow night), or offer a cautious test (for example lower bids 20% from 0:00 to 6:00) and judge it later on daily numbers, before vs after, per `advraja-core` 6e. Say this in one line.
4. Pick campaigns from `amazon_ads_db_campaign_performance` (spend, ACoS) and `amazon_ads_db_list_campaigns`: name each campaign, its budget and current state. Skip campaigns younger than 14 days and protected items unless the user names them.

## Build with popups (one step at a time, ⭐ Recommended with a reason)

1. **What should change?** ⭐ Bids lower at night (cuts waste, low risk) · Budget up in busy hours · Campaign off at night, on in the morning.
2. **Which hours and days?** Offer ready blocks (Night 0:00–6:00 · Office hours 9:00–18:00 · Evening 18:00–23:00 · Weekend all day) and ✏️ own hours. Always write the hours in IST.
3. **How much?** Bids: −10% to −30% (⭐ −20%), raises at most +20% (`advraja-core` 3). Budget: raise at most +30%, cut up to −50%. Show the limit as the recommended size.
4. **Which campaigns?** ⭐ the ones you name · the top spenders (list them by name).

## Show first, then ask, then save

Send the full plan as its own message before any popup:
- Schedule name, campaigns (name, current budget or average bid), the rule in plain words for each hour block ("Har din raat 12 se 6 baje tak in 3 campaigns ki bids 20% kam; 6 baje wapas pehle jaisi").
- **Spend ceiling (`advraja-core` 3b)** for any rule that raises spend (`increase_budget`, `target_budget` above today's budget, `increase_bid`, `target_bid` above today's bid, `enabled`): the most it can add per day (for budgets the new budget minus the old one, summed over campaigns; for bids and switching on, the campaigns' daily budgets). It counts toward the 30% per-chat ceiling. Rules that only cut or pause say "isse kharcha sirf kam hoga".
- That it runs by itself every week at those hours until paused, and how to stop it.

Then the approval popup: ✅ Schedule chalu karo · 📝 Draft mein save karo (saved, does not run) · ✏️ Kuch badlo · ⏸️ Abhi nahi. Create only after the first two, with `status=active` or `status=draft`.

## Pausing, editing and removing (the important trap)

Pausing, editing or deleting a schedule **does not put Amazon back by itself**. If the schedule is applied right now (`is_applied` true in `amazon_dayparting_get` or `list`, for example during its night block), the campaigns stay at the changed values.
- Pause or archive: `amazon_dayparting_set_status` with `force_revert=true` when `is_applied`, so the original values come back.
- Edit: `amazon_dayparting_update` with `force_revert=true` when `is_applied`.
- Delete: always `force_revert=true` when `is_applied`; otherwise the snapshots are deleted and the originals cannot be recovered.
Tell the user in plain words which campaigns go back to which values, and get a yes before deleting (a delete cannot be undone). Never mention parameter names.

## Reviewing existing schedules ("day parting dikhao", "day parting ka data")

1. `amazon_dayparting_list` with `status=all` (both accounts unless the user named one). For each schedule show: name, account, type (budget / bid / on-off), status, campaigns by name, number of rules (`logical_rule_count`), and whether it is changing Amazon right now (`is_applied`, snapshot counts).
2. `amazon_dayparting_logs` (all, or per `day_parting_id`). No rows means no schedule has ever applied or reverted anything: say that plainly ("kabhi chala hi nahi, Amazon par koi asar nahi"). `amazon_dayparting_log_details` needs an `execution_log_id` or a `day_parting_id`; never call it without one.
3. Flag **empty schedules**: a draft or active schedule with 0 rules, or with no campaigns, does nothing even if activated. Show them as "khaali" and offer, with a popup: 🗑️ Remove the empty ones (they are not applied, so nothing on Amazon changes; still a yes first, since delete cannot be undone) · ➕ Build a real schedule · 🚪 Exit.
4. An account with no schedule gets one line ("SVORRA mein koi schedule nahi").

## Checking what it did

When the user asks "kya hua" or after the first run: `amazon_dayparting_logs` for the schedule, then `amazon_dayparting_log_details` for the latest runs. Show a result card per run: time (IST), apply or revert, each campaign old → new, ✅ or ❌ with the reason. If a run failed or a campaign shows errors, say so first. To judge results, compare daily spend, sales and ACoS for the same campaigns for equal periods before and after the start, per `advraja-core` 6e.

## Rules with other skills

- Budget and bid changes made by a schedule can collide with cooldowns and with other skills' proposals. Before proposing a bid or budget change elsewhere on a campaign that is in an active schedule, say so ("is campaign par day parting chal raha hai, uske badlav bhi lagenge").
- `advraja-rules` (if-then rules on ACoS and similar) is a different thing: hour-of-day changes go here, condition-based changes go there.
- Log every create, edit, pause and delete in the change log (6e) with the schedule id and how to undo.

## Never

Mix budget, bid and state rules in one schedule. Claim best hours without hourly data. Pause, edit or delete an applied schedule without restoring the original values. Raise spend without showing the ceiling and getting a yes. Put the schedule's changes in a Claude scheduled task: Advraja runs it.
