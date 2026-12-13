---
name: advraja-rules
description: Set up simple if-then rules for an Amazon Ads account through Advraja, using popups — for example "if a campaign's ACoS stays above a number, lower its budget or pause it; if ACoS is low and budget runs out, raise the budget; switch a campaign on or off" — and run them as read-only checks that propose changes for approval. Use when the user says "rule banao", "acos itna ho to campaign band kar do", "budget apne aap badhao", "auto rule", or wants a standing rule for the account.
---

# Auto rules

Follow `advraja-core` for setup, defaults, safety limits, approval and reply style. Popups come from its section 6b and 6c, the change log and undo from 6e.

## What a rule is

One sentence in the shape **when [measure] [is above / below] [number] for [days], then [action]**, on one campaign, a few campaigns or the whole account. The user builds it from buttons, the way a task is created in Claude, not by typing a formula.

## Build a rule with popups (one popup at a time, each with a ⭐ Recommended option and a reason from the account's own numbers)

1. **Which measure?** ⭐ ACoS (ad cost as a share of ad sales; show ROAS in the description) · Spend with no orders · Budget used up early in the day · Orders per day.
2. **What number?** Built from the account: the target ACoS already agreed, a higher and a lower one, and ✏️ own number. Never ask ACoS and ROAS both.
3. **How long must it hold?** ⭐ 7 days · 3 days · 14 days. Say that the last 3 days of data are provisional, so a shorter window than 3 days is not offered.
4. **What should happen?** ⭐ Lower the budget · Raise the budget · Pause the campaign · Switch it back on. The popup tool takes 4 options, so show the two most useful for the chosen measure and say the rest in the text.
5. **How big?** Budget moves are capped by the safety limits in `advraja-core` 3 (raise up to 30%, cut up to 50% in one round, one change per 7 days). Show the cap as the recommended size.
6. **Where?** ⭐ Only the campaigns I name · All campaigns that match. A campaign younger than 14 days, or one the user protected (🛡️), is never included.
7. **How should it run?** This is the important question, and it comes last:
   - ⭐ **Check and ask me** (recommended): a read-only scheduled check runs daily, finds campaigns that match, and sends the proposed changes for the user's approval. Nothing on Amazon changes without the user's yes.
   - **Check and tell me only**: only a message, no proposal.
   - **Apply by itself within the limits**: only if the user chooses this button themselves after hearing plainly what it means (the rule changes money settings without asking each time, within the caps above, with a log row and an undo recipe for each change). Never preselect it and never suggest it as recommended. If the account's policy does not allow writes from a scheduled run, say so and fall back to the first option.

## Show first, then ask, then act

Send the finished rule as its own message in plain words ("Agar 7 din tak ACoS 40% se upar rahe, to campaign ka budget 20% kam hoga. Jaanch roz subah. Sirf mujhe poochkar badlega."), with the numbers it would hit **today** on the account (a read-only dry run: which campaigns match right now, their ACoS, spend, current budget and what would change). Then the popup: ✅ Rule save karo · ✏️ Kuch badlo · 👀 Pehle sirf dry run dekhne do · ⏸️ Abhi nahi. Save the rule only after the first button. Saving means creating the scheduled task (see below) and writing one line to the change log; say which one in the result card.

## Scheduled run

Use the session's scheduling tools (load them first if they are deferred), and call the result a "scheduled task" when talking to the user. The prompt of the task must be complete on its own, because every run starts fresh: account, rule, number, days, cap, protected items, the cooldown rules and "do not apply any change; list the proposals and the money effect". Default rule runs are read-only. Never put an apply step in a scheduled run unless the user chose the third option in step 7, and then only for the exact change types and caps the rule names.

At each run: read the data with the standard window, check the rule, check cooldowns (`next_change_allowed_at`), and report only campaigns that match. If nothing matches, say one line. Pauses, negatives and state changes are never locked; budget changes wait 7 days after the last one, so say "locked until [date]" instead of proposing a blocked change.

## Examples the user can pick as ready-made rules

| Rule | Default |
|---|---|
| ACoS too high, cut budget | ACoS above 1.3 × target for 7 days with at least 10 clicks → lower budget by 20% |
| ACoS far too high, switch off | ACoS above 2 × target for 14 days with at least 20 clicks and 0 orders → pause the campaign (ask each time) |
| Winner is capped, raise budget | ACoS at or under target for 7 days and budget used up before noon on most days → raise budget by 20% |
| Spend with no sales | Spend over 10 × break-even CPC and 0 orders for 7 days → pause that ad or keyword |
| Campaign was paused, check it back on | Paused by a rule 7 days ago and the account ACoS is at or under target → propose switching it on |

## Managing rules

"Rules dikhao": list the saved rules as cards (name, condition, action, how it runs, last run, next run) with buttons ⏸️ Rule roko · ✏️ Badlo · 🗑️ Hatao. Changing or stopping a rule is a change to a scheduled task: ask once, do it, show the result, and write the log line.

## Never

Apply a change from a rule run that the user did not explicitly allow, exceed the safety limits, touch protected items or campaigns younger than 14 days, promise a result, or show an upfront list of rule types before the user asked for rules.
