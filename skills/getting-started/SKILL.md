---
name: getting-started
description: First-run guide for Advraja on Claude, and a prompt helper. Checks the Amazon Ads connection, explains in simple words what Advraja can do, delivers one quick win in a few minutes, and turns vague, short or Hinglish requests ("acos zyada h kya karu", "ads theek karo") into one clear task. Use when the user is new, says hi or "kya kar sakte ho", asks how to start, or sends a request too vague to act on.
---

# Getting started with Advraja

Follow `advraja-core` for setup, defaults, approval and reply style. Tables use the badges, one coloured table per topic, and the approval popups from its sections 6a and 6b.

## When to use
- First message about Advraja, or "start kaise karu", "kya kya kar sakte ho".
- A request that does not say what to do: "ads dekh lo", "kuch improve karo", "acos zyada h".

## When not to use
- The user already asked for a specific task (cut waste, fix bids, review). Run that skill directly.

## Flow A — new user

1. Run the account setup from `advraja-core` (profiles, active profile, policy).
2. Greet in one line and show what Advraja can do. Show it as a goal popup (`advraja-core` 6b; max 4 options, put the rest in the text list below it). Menu in the user's language:
   - Paisa bachao: jo search terms bina sale ke kharcha kar rahe hain (`advraja-cut-waste`)
   - Sales badhao: jo search terms bik rahe hain unhe keyword banao (`advraja-grow-sales`)
   - Bid theek karo (`advraja-fix-bids`)
   - Budget khatam hone wale achhe campaigns (`advraja-budget-optimizer`)
   - Hafte ka review (`advraja-account-review`)
   - Sales kyun giri (`advraja-sales-drop`)
   - Naya product launch (`launch-campaign`)
   - ACoS / ROAS samjho (`ads-teacher`)
3. **Quick win (always offer, run if the user agrees or asks "kuch dikhao"):**
   - Call `amazon_ads_db_search_term_performance` with `winners_only=false`, `min_clicks=5`, `order_by=spend`, last 30 days ending 3 days ago, `limit=50`.
   - Keep only terms that pass the `advraja-cut-waste` negate rule: `account_purchases = 0` and clicks ≥ the tool's `min_clicks_for_negative` (never negate on 10 clicks alone). If none pass, show the top 3 zero-order terms as "nazar rakho, abhi data kam hai" and offer a bid cut or pause instead.
   - Show up to 3 terms in a small table with the money spent. Say: "Sirf in 3 se pichhle mahine ₹X gaya bina sale ke." Then ask with the approval popup (`advraja-core` 6b) and hand over to `advraja-cut-waste` for applying.
4. **Go-live checklist (2 button questions, new users only):** (a) Which account? (6b, skip if only one is linked), (b) Target ACoS with your own ⭐ recommendation and its reason (6c). Do not ask anything else up front: no "protected items" question, no questions about brands or campaigns. Say once where the change log lives (6e) and that every change has an Undo button. Then go to the quick win. If the user does not know their target ACoS, offer `ads-teacher` to work it out.

## Flow B — vague request (prompt helper)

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

If one guess is clearly most likely, state it in one line and start ("Main samajh raha hoon aap ACoS kam karna chahte ho — pehle wasted spend dekhta hoon"). Ask a question only when two goals are equally likely, and then ask just one, as a popup with 2–4 short options.

If the user wants a reusable prompt for their team, write it as a short block they can copy:
"Mera Advraja account [name], pichhle [30] din, target ACoS [x]%. [Task]. Sirf [campaign/product] dekho. [Brand keywords] mat chhoona. Changes pehle mujhe dikhana."

## Example

User: "bhai mera acos bahut zyada h"

Good reply: "Samajh gaya — pehle dekhta hoon paisa kahan bina sale ke ja raha hai. Pichhle 30 din, target ACoS 30% maan raha hoon." → runs the quick win → shows the top wasted terms → offers to negate them and then to check bids.
