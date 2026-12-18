---
name: getting-started
description: Start menu for Advraja on Claude, and the FIRST skill to run in any new chat about Amazon Ads or Advraja. Greets the user, says what Advraja does, picks the account when several are linked, then offers tasks as popups (audit, lower ACoS, grow sales, create a campaign, stock and organic-sales reports, competitor keywords, support, exit) and keeps the conversation going. Also turns vague, short or Hinglish requests ("acos zyada h kya karu", "ads theek karo") into one clear task. Use at the start of a chat whenever the user says hi, hello, namaste, start, menu, "getting started", "kya kar sakte ho", mentions Advraja or their Amazon ads account, or sends a short or vague ads request; also when they type "menu" later or pick "Choose something else".
---

# Advraja start menu

Follow `advraja-core` for setup, defaults, approval and reply style. Cards, popups, Exit and Support come from its sections 6a, 6b, 6j and 6k.

**Language.** The default language is English: greet, show the menu and label every button in English unless the user's typed message is in Hinglish or Hindi ("hi" or "menu" alone counts as English). Every quoted sample line, button label and message in this skill is an example of tone and is often Hinglish. Write the same idea in the language of the user's latest typed message and follow `advraja-core` 6n: an English user gets no Hindi or Hinglish words at all.

## When to use
- **The first Advraja message of every chat**, whatever it says ("hi", "hello", "namaste", "start", "getting started", "menu", "Advraja", "mera account", one word or an emoji), unless it already names one clear task. This is the default entry point: when in doubt at the start of a chat, run this skill.
- A greeting, "menu", "start kaise karu", "kya kya kar sakte ho" at any point later.
- A request that does not say what to do: "ads dekh lo", "kuch improve karo", "acos zyada h".
- The user comes back from another skill with 🔀 Choose something else.

## When not to use
- The user already asked for a specific task (cut waste, fix bids, review). Run that skill directly.

## Flow A: the start menu loop

**Step 1. Greet first, before any tool call.** Send one warm message in the language of the user's latest typed message (see 6n in `advraja-core`): a greeting, then what Advraja does for them, as four short lines from the user's point of view, for example:
- 💸 Pakadta hai jo kharcha bina sale ke ja raha hai
- 📈 Jo search terms bik rahe hain unse sales badhane ke mauke dikhata hai
- 🔒 Har badlav pehle aapko dikhta hai aur aapki haan ke baad hi hota hai; zyada-tar badlav undo ho sakte hain (bid aur budget par kuch din ka lock lag sakta hai)
- ⏱️ Poore account ka haal minutes mein, saaf bhasha mein
Those lines are examples of tone; write the same ideas in the user's language. No numbers about the user's account yet, and no promise of results. Send the greeting with `SendUserMessage` (its own message), so the popups that follow cannot hide it.

**Step 2. Connection and account.** Run the setup from `advraja-core` section 1.
- If the Advraja tools are not there at all, say in plain words that the Advraja connection is not switched on yet: open the app's list of connectors, find Advraja and connect it, then say "menu" again. Do nothing else.
- If more than one account is linked, show the account popup (one option per account by name and marketplace, then Exit). If only one is linked, say which one you are using and move on.
- After the account is settled, look for due check-ups in the change log as described in `advraja-core` ("Check-ups due"): one line only when something is due; nothing when it is not or when there is no log.
- Target ACoS is asked later, only when a task needs it (6c). Never ask about protected items or brands up front.

**Step 3. Main menu, page 1.** Popup "Aaj kya karna hai?" with exactly these options (the popup tool allows 4):
1. 🔍 Audit my campaigns: poore account ya ek campaign ka check (`full-audit`)
2. 🆕 Naya campaign banao (`launch-campaign`: it decides the target, number of ad groups and auto, manual or product targeting itself, shows the plan and only creates after the create button)
3. 📊 ACoS kam ya sales zyada (next popup splits it: 📉 ACoS kam karna hai → `advraja-cut-waste`, `advraja-fix-bids`, `placement-optimizer`; 📈 Sales badhani hai → `advraja-grow-sales`, `advraja-budget-optimizer`, `exact-graduation`)
4. ➕ More options (Hinglish: Aur options)
Above the popup, in the chat text, add the compact support line with the real WhatsApp link and email address (6j).

**Main menu, page 2** (after ➕ More options): 📦 Reports: stock aur organic sales (opens the Reports popup below) · ⚙️ Auto rules (`advraja-rules`: rules such as "if ACoS stays above a number, lower the budget or pause", built with popups; for hour-of-day schedules such as "raat ko bids kam" it hands over to `dayparting`) · 🕵️ Competitor / brand keywords (`competitor-targeting`) · ⬅️ Back (page 1). Exit works by typing "exit" here, as on page 1, because all 4 slots are used. Support is the compact line shown under every menu; typing "support" shows the full block (6j). Main menu page 1 has no Exit button because all 4 slots are used; typing "exit" works there (6j).

**Reports popup** (after 📦 Reports): "Kaunsi report dekhni hai?" with:
1. 📦 Stock warehouse-wise: ASIN-wise FBA qty per warehouse, days of cover and low-stock items that still have ad spend (`amazon_fba_db_asin_fc_quantity`, rules in `advraja-core` 4a FBA stock; data up to today − 1). Description names the snapshot date, e.g. "16 Dec tak ka stock".
2. 🌿 Organic vs ad sales: ASIN-wise total, organic and ad sales with TACoS (`amazon_organic_vs_ad_sales`, rules in `advraja-core` 4a organic; data up to today − 2). Description names the date range, e.g. "9–15 Dec".
3. ⬅️ Back (page 2) · 🚪 Exit.
After a report, the follow-up popup stays in the same thread (6h): from stock → ⭐ restock list (which ASIN, which warehouse, how many) · ads on low-stock products (`stock-listing-guard`); from organic → ⭐ products where bids can be cut safely (high organic share, high ACoS) · products that live on ads; then 🔀 Choose something else · 🚪 Exit.

**Step 4. Go into the topic, then keep the thread going.** Every popup here uses the fixed four-slot shapes of `advraja-core` 6b (a later popup = 2 real choices + ⬅️ Back + 🚪 Exit), and asks one question only. A third choice is named inside the question text, never dropped.
- 📊 ACoS kam ya sales zyada → **Popup 1 (goal):** "Kya chahiye?" 📉 ACoS kam karna hai · 📈 Sales badhani hai · ⬅️ Back · 🚪 Exit. Then the matching popup below.
- 📉 ACoS kam karna hai → **Popup 2 (how):** "ACoS kaise kam karein? (Placement / Top of Search ke liye 'placement' likhein)" ⭐ 💸 Faltu kharcha band karo · 🔧 Bids theek karo · ⬅️ Back · 🚪 Exit. → `advraja-cut-waste`, `advraja-fix-bids`, or typed "placement" → `placement-optimizer`.
- 📈 Sales badhani hai → **Popup 2 (how):** "Sales kahan se badhayein? (Achhe keywords exact mein daalne ke liye 'exact' likhein)" ⭐ 🌱 Jo bik raha hai usse naye keywords · 💰 Budget se rukne wale campaigns · ⬅️ Back · 🚪 Exit. → `advraja-grow-sales`, `advraja-budget-optimizer`, or typed "exact" → `exact-graduation`.
- 🔍 Audit → `full-audit`.
- **Then, for every one of these (audit, waste, bids, placement, grow, budget, exact): the scope picker of `advraja-core` 6p comes next, inside the chosen skill, before any big data pull:** Popup A "Poora account ([N] campaigns) ya ek campaign?", and for one campaign the numbered campaign list as its own message, then Popup B with campaign buttons + Next + Back. Claude never picks the campaign itself. Skip it only when the user already named the campaign, product or "poora account".
- Load the chosen skill with the Skill tool right after the user's click, and run its first step (usually the scope picker) in the same turn, so a popup always follows a click. Never end a turn after loading a skill without either showing a result or asking its next popup.
- 🆕 Naya campaign → `launch-campaign` asks which product.
- ⚙️ Auto rules → `advraja-rules` asks which rule to set up.
- 🕵️ Competitor / brand keywords → `competitor-targeting` asks which product or category.
- 📦 Reports → the Reports popup above; the report runs at once for the chosen account with default dates (no date question; the user can type other dates).
Each of these runs the matching skill, which follows the loop in `advraja-core` 6h (show, ask, do, prove, continue). When a topic is finished or the user picks 🔀 Choose something else, show main menu page 1 again.

**Exit.** 🚪 Exit / kuch aur (or typing "exit", "bas", "menu band") ends the popups with one friendly line and the support line, and the user then talks freely in normal chat.

## Flow B: vague request (prompt helper)

Turn the request into a clear task before doing anything. Work out:

| Field | How to fill it |
|---|---|
| Account | Active profile; ask only if several are linked |
| Goal | Cut waste / grow sales / lower ACoS / fix a drop / launch / understand |
| Scope | Whole account, a campaign, or a product (ASIN) |
| Window | Default from `advraja-core` |
| Target | Target ACoS if known |
| Changes allowed? | Analysis only, or queue changes for approval |

Common mappings:
- "acos zyada h", "ads mehenge pad rahe" → `advraja-cut-waste` first, then `advraja-fix-bids`
- "sales kam ho gayi", "orders gir gaye" → `advraja-sales-drop`
- "sales badhani h", "scale karna h" → `advraja-grow-sales`, then `advraja-budget-optimizer`
- "sab check karo", "audit" → `full-audit`
- "is hafte kya karu" → `advraja-account-review`

If one guess is clearly most likely, state it in one line and start ("Main samajh raha hoon aap ACoS kam karna chahte ho, pehle wasted spend dekhta hoon"); the chosen skill then asks its scope (`advraja-core` 6p) unless the user already named a campaign or "poora account". Ask a goal question only when two goals are equally likely, and then ask just one, as a popup in the four-slot shape (2 choices + Back + Exit, or 3 choices + Exit on the first popup of the chat).

If the user wants a reusable prompt for their team, write it as a short block they can copy:
"Mera Advraja account [name], pichhle [30] din, target ACoS [x]%. [Task]. Sirf [campaign/product] dekho. [Brand keywords] mat chhoona. Changes pehle mujhe dikhana."

## Example

User: "bhai mera acos bahut zyada h"

Good reply: "Samajh gaya, pehle dekhta hoon paisa kahan bina sale ke ja raha hai." Then the scope popup ("Poora account (26 campaigns) ya ek campaign?"). If "ek campaign": the numbered campaign list as its own message, then the campaign picker popup. Then the cut-waste cards for that scope, the approval popup, the result card, and the next related question (bids, placements) with Back and Exit.

User: "hi"

Good reply: the greeting (own message), the account popup if several accounts are linked, then main menu page 1. Never answer "hi" with plain text and no menu.
