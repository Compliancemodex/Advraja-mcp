---
name: advraja-rules
description: Set up simple if-then rules for an Amazon Ads account through Advraja, using popups — for example "if a campaign's ACoS stays above a number, lower its budget or pause it" — checked daily as a read-only scheduled task that proposes changes for the user's yes. An optional auto-apply setting, off by default, can carry out only spend-reducing actions within stated limits. Use when the user says "rule banao", "acos itna ho to campaign band kar do", "auto rule", or wants a standing rule for the account.
---

# Auto rules

Follow `advraja-core` for setup, defaults, safety limits, approval and reply style. Popups come from its sections 6b and 6c, the change log and undo from 6e, spending limits from 3b.

**Language.** Every quoted sample line, button label and message in this skill is an example of tone and is often Hinglish. Write the same idea in the language of the user's latest typed message and follow `advraja-core` 6n: an English user gets no Hindi or Hinglish words at all.

## What a rule is

One sentence in the shape **when [measure] [is above / below] [number] for [days], then [action]**, on named campaigns. The user builds it from buttons, the way a task is created in Claude, not by typing a formula.

## Build a rule on one screen when the app can draw one (`advraja-core` 6l); otherwise with popups (one popup at a time, each with a ⭐ Recommended option and a reason from the account's own numbers)

1. **Which measure?** ⭐ ACoS (ad cost as a share of ad sales; show ROAS in the description) · Spend with no orders · Budget used up early in the day · Orders per day.
2. **What number?** Built from the account: the target ACoS already agreed, a higher and a lower one, and ✏️ own number. Never ask ACoS and ROAS both.
3. **How long must it hold?** ⭐ 7 days · 3 days · 14 days. The last 3 days of data are provisional, so shorter than 3 days is not offered.
4. **What should happen?** ⭐ Lower the budget · Pause the campaign · Raise the budget · Switch it back on. The popup tool takes 4 options, so show the most useful for the measure and say the rest in the text.
5. **How big?** Budget moves stay inside the safety limits of `advraja-core` 3 (raise up to 30%, cut up to 50% in one round, one budget change per 7 days). Show the limit as the recommended size.
6. **Where?** ⭐ Only the campaigns I name · All campaigns that match. A campaign younger than 14 days, or one the user protected (🛡️), is never included.
7. **How should it run?**
   - ⭐ **Check and ask me** (default, every rule starts here): a read-only scheduled check runs daily, finds campaigns that match, and sends the proposed changes for the user's yes. Nothing on Amazon changes without that yes.
   - **Check and tell me only**: a message, no proposal.
   - **Auto-apply (setting, off by default)**: offered only for rules whose action **reduces spend** (lower the budget, pause, switch off). It is never offered for raising a budget or bid, switching a campaign on, or creating anything, because those spend more money: they always wait for a yes. Auto-apply is a switch the user turns on for that one rule, after the plain-language explanation and the limits below, and can turn off at any time with one button ("⏸️ Auto-apply band karo"). Never preselect it, never mark it ⭐.

### Limits stated before auto-apply can be switched on

Say them in one short block and get the user's yes to **these exact numbers**:
- **Per change:** the size of one cut (at most the cap in step 5) and "ek campaign par 7 din mein ek hi budget badlav".
- **Per run:** at most 3 campaigns changed in one run.
- **Per period:** at most [N] campaigns changed in 7 days, where N is the number the user picks (⭐ recommended 5), and a total daily-budget cut of at most the share of the account's total daily budget the user picks (⭐ recommended 20%).
- **Who is excluded:** protected items and campaigns younger than 14 days.
- **What happens at the limit:** the run stops changing and sends the rest as proposals.
If the account's policy does not allow writes from a scheduled run, say so and keep "Check and ask me".

**Time of day is not a rule here.** If the user wants changes at set hours or days ("raat ko band", "subah budget badhao"), use the `dayparting` skill: Advraja runs those schedules itself.

## Show first, then ask, then act

Send the finished rule as its own message in plain words ("Agar 7 din tak ACoS 40% se upar rahe, to campaign ka budget 20% kam hoga. Jaanch roz subah. Sirf mujhe poochkar badlega."), with the numbers it would hit **today** on the account (a read-only dry run: which campaigns match now, their ACoS, spend, current budget and what would change). Then the popup: ✅ Rule save karo · ✏️ Kuch badlo · 👀 Pehle sirf dry run dekhne do · ⏸️ Abhi nahi. Save the rule only after the first button. Saving means creating the scheduled task and writing one line to the change log; say which in the result card.

## Scheduled run

Use the session's scheduling tools (load them first if deferred), and call the result a "scheduled task" when talking to the user. The task prompt must stand alone, because every run starts fresh: account, rule, number, days, limits, protected items, the cooldown rules and "do not apply any change; list the proposals and the money effect". Only a rule with the auto-apply switch on may carry an apply step, and then only for the exact spend-reducing action and the limits the user confirmed; the prompt repeats those limits and says "stop at the limit". After every auto-applied change the run writes the log row (6e) and tells the user what it did, with the undo recipe.

At each run: read the data with the standard window, check the rule, check cooldowns (`next_change_allowed_at`), and report only campaigns that match. If nothing matches, say one line. Pauses and state changes are never locked; a budget change waits 7 days after the last one, so say "locked until [date]" instead of proposing a blocked change.

## Examples the user can pick as ready-made rules

| Rule | Default |
|---|---|
| ACoS too high, cut budget | ACoS above 1.3 × target for 7 days with at least 10 clicks → lower budget by 20% |
| ACoS far too high, switch off | ACoS above 2 × target for 14 days with at least 20 clicks and 0 orders → pause the campaign (ask each time) |
| Winner is capped, raise budget | ACoS at or under target for 7 days and budget used up before noon on most days → raise budget by 20% (always asks; never auto-applied) |
| Spend with no sales | Spend over 10 × break-even CPC and 0 orders for 7 days → pause that ad or keyword |
| Campaign was paused, check it back on | Paused by a rule 7 days ago and the account ACoS is at or under target → propose switching it on (always asks) |

## Managing rules

"Rules dikhao": list the saved rules as cards (name, condition, action, how it runs, auto-apply on or off, last run, next run) with buttons ⏸️ Rule roko · ⏸️ Auto-apply band karo · ✏️ Badlo · 🗑️ Hatao. Changing or stopping a rule is a change to a scheduled task: ask once, do it, show the result, and write the log line.

## Never

Apply a rule's change that raises spend, apply anything without the limits being confirmed, exceed the safety limits, touch protected items or campaigns younger than 14 days, promise a result, or show a list of rule types before the user asked for rules.
