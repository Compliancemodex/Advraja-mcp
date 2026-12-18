---
name: exact-graduation
description: Move proven keywords from phrase, broad or auto campaigns into exact match through Advraja, usually 7 days or more after a campaign launch — find search terms with enough clicks and orders, add them as exact keywords at a safe bid, and block the overlap. Use when the user asks which keywords to make exact, how a new campaign is doing, "phrase wale keywords exact mein daalo", or at the check-up date after a launch.
---

# Exact graduation

Follow `advraja-core` for setup, defaults, safety limits, approval and reply style. This is the follow-up to `launch-campaign`: phrase and broad keywords find searches, exact keywords scale the ones that work. It shares its rules with `advraja-grow-sales`.

**Language.** Every quoted sample line, button label and message in this skill is an example of tone and is often Hinglish. Write the same idea in the language of the user's latest typed message and follow `advraja-core` 6n: an English user gets no Hindi or Hinglish words at all.

## Rules
| Rule | Default |
|---|---|
| Campaign age | 7 days or more of data (or the user's chosen campaign) |
| Graduate a term | at least 10 clicks and at least 1 order in the window, ACoS at or under target, `harvest_ok=true`, not already targeted as exact |
| Strong winner | 2 or more orders and ACoS at or under 0.7 × target: start the bid a little higher, but never above break-even CPC |
| Cut a term | at least 10 clicks, no order: do not graduate; propose pausing that phrase or broad keyword only if the total evidence passes `advraja-cut-waste` rules |

## Steps
1. **Scope:** use the launch's campaign when this follows a launch; otherwise run the scope picker of `advraja-core` 6p (the numbered campaign list as its own message, then campaign buttons + ➡️ Next + ⬅️ Back; never pick it yourself; "poora account" runs every enabled manual or auto campaign that is at least 7 days old). Then `amazon_ads_db_search_term_performance` with that campaign (`campaign_id`), `target_acos_pct` as set, `winners_only=false` so both winners and spenders show.
1b. **No rows?** A campaign under about 3 to 7 days old has no search-term data yet (reports are about 4 hours behind and fill slowly). Say "abhi search-term data nahi aaya", show the campaign's spend and clicks if any, and offer a check-up date (7 days after launch) in a scheduled task. Do not guess terms.
2. Cross-check each candidate per `advraja-core` 6d before adding or cutting.
3. Place each exact keyword on the product that sold, in the campaign's exact ad group (or create an exact ad group, using `launch-campaign` rules). Bid: lower of the tool's `suggested_bid` and break-even CPC, never below the marketplace minimum. For a term with fewer than 30 clicks the tool's `break_even_cpc` is noisy (one query showed a 25% conversion rate from 8 clicks); use the account-level break-even (`advraja-core` 2) and say which one you used.
4. Overlap: offer negative exact in the phrase or broad ad group for the graduated term, so they do not bid against each other. Mark it optional and explain it in one line. Use ad group level negatives when the group holds one product, and say so.
5. Cooldowns: the old keyword's bid is locked for 7 days after a change; adding a new keyword is not.

## Output
Headline: "N keywords ne apni jagah bana li hai; inko exact mein daalne se ₹X ki sale par control milega." Table: search term | clicks | orders | ACoS | add as | where | bid | chip. A second small table for the terms with 10+ clicks and no order. If the tool says the term is already an exact keyword (`already_exact_keyword`) and it keeps losing, show it here as "pause that exact keyword" or "bid too high", not as a graduation. Approval popup with the four standard buttons (`advraja-core` 6b). After the user answers, run the loop in `advraja-core` 6h: do exactly what the button means, show the result card, then keep going in the same topic.

## Never
Graduate a term with fewer than 10 clicks or without an order, set a bid above break-even CPC, or place a keyword on a product that did not sell.
