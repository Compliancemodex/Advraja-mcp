---
name: anomaly-alert
description: Watch an Amazon Ads account for sudden problems through Advraja — spend jumps, sales or orders collapsing, ACoS spikes, a campaign running out of budget early, ads stopped — and alert only when something is wrong. Can run daily as a scheduled task. Use when the user wants alerts, daily monitoring, "kuch gadbad ho to batana", "kharcha achanak badh gaya", or "roz check karo".
---

# Anomaly alert

Follow `advraja-core` for setup, defaults, safety limits, approval and reply style. This skill only reads; it never applies a change on its own.

**Language.** Every quoted sample line, button label and message in this skill is an example of tone and is often Hinglish. Write the same idea in the language of the user's latest typed message and follow `advraja-core` 6n: an English user gets no Hindi or Hinglish words at all.

## Method
1. Baseline: the 14 days **before** the latest 3 complete days (the window must not overlap the one you compare). Use per-day averages.
2. Compare the most recent complete 3 days at account level and for each of the top 10 campaigns by spend, with `amazon_ads_db_campaign_performance` (`order_by=spend`, see `advraja-core` 4a). Also check that enabled campaigns missing from the report are listed as "no data".
2b. When something looks wrong, find the start date: query one day at a time (`start_date` = `end_date`) around the change. Then read `last_changed_at` and `last_change` on that campaign. They show only the **latest** change of each kind, so a later change (for example a budget raise) hides an earlier one. Say "kharcha [date] se gira; tool mein [last change] dikhta hai" and add that the change on that day may not be visible; ask the user what they changed then. Never claim a cause. Once the start day is found, call the level **before** that day the campaign's normal, and compare the latest days with that level. A baseline that already contains the drop (the average of the 14 days is then too low) makes a collapse look milder than it was.
2c. Only the chosen account's campaigns (by `profile_id`); other sellers' rows are left out of totals and flags.
3. Flag an anomaly only if it is both large and material:
   - spend more than 1.5 × that campaign's own baseline per day, the extra is more than ₹[2 × that campaign's baseline daily spend] over the 3 days **and** at least ₹[0.5% of the account's baseline monthly spend] (account level: more than 20% of the account's daily spend). If ACoS over the 3 days is at or under target, it is good news ("kharcha badha aur ACoS theek hai"), not an alert;
   - spend **below** 50% of baseline for a campaign that normally spends (a collapse is as serious as a jump);
   - orders or sales below 50% of baseline, only for a campaign with at least 10 orders in the baseline window (fewer orders is noise; say "kam data");
   - ACoS more than 1.5 × baseline and above target, with at least 10 clicks **and at least 3 orders** in the last 3 days. With 2 orders or fewer the ACoS jumps on one sale: write "kam data" and keep watching, never raise an alert on it;
   - an enabled campaign with zero impressions for 2 days;
   - budget used up before noon on most days (a good campaign being capped; hand to `advraja-budget-optimizer`).
4. Skip anything inside a known sale period (ask once, or check `festival-calendar`) and anything where a change was applied in the last 3 days (call it "expected after our change").
5. If nothing is flagged, say one line: "Sab normal hai: kharcha, orders aur ACoS apne dayre mein." Do not send a long report.

## Output
Only when something is flagged: headline with the biggest issue, table (campaign or account | metric | normal | now | likely cause | chip), then the approval popup: ⭐ the most useful fix, another fix, 👀 Keep watching, 🚪 Exit / kuch aur. Hand fixes to the right skill. After the user answers, run the loop in `advraja-core` 6h: do exactly what the button means, show the result card, then keep going in the same topic.

## Scheduling
Offer once: "Har subah check karun, aur sirf tab batau jab kuch gadbad ho?" Create a daily read-only scheduled task if a tool is available. State the limit: the data is about 4 hours behind and the latest days are provisional, so it is an early warning, not a live alarm.

## Never
Alert on small noise, repeat the same alert every day without new information, or apply a change from a scheduled run.
