---
name: placement-optimizer
description: Tune Amazon Sponsored Products placement adjustments (Top of Search, Product Pages, Rest of Search) and bidding strategy through Advraja, based on each placement's ACoS and conversion, queued for approval. Use when the user asks about top of search, placements, where ads show, bidding strategy (down only, up and down, fixed), or says "top of search pe aana h", "placement ka % kitna rakhu".
---

# Placement and bidding-strategy optimizer

Follow `advraja-core` for setup, defaults, safety limits, approval and reply style. Tables use the badges, one coloured table per topic, and the approval popups from its sections 6a and 6b.

**Language.** Every quoted sample line, button label and message in this skill is an example of tone and is often Hinglish. Write the same idea in the language of the user's latest typed message and follow `advraja-core` 6n: an English user gets no Hindi or Hinglish words at all.

## Rules (defaults — change here)

For each campaign with ≥ 30 clicks in the window:

| Placement result | Action |
|---|---|
| Top of Search ACoS ≤ 0.8 × campaign ACoS and ≥ 3 orders | Raise TOS % by up to +50 points (max 300% total unless the user asks) |
| Top of Search ACoS > 1.3 × target ACoS | Lower TOS % by up to −50 points (not below 0) |
| Product Pages ACoS ≤ 0.8 × target with ≥ 3 orders | Raise Product Page % by up to +30 points |
| Product Pages / Rest of Search ACoS > 1.5 × target | Set that placement to 0% and, if bad overall, lower base bids via `advraja-fix-bids` |
| < 10 clicks on a placement | Leave alone |

Remember: a placement % raises the bid on **every** keyword in the campaign for that placement. A large raise on a campaign with high ACoS makes it worse.

## Bidding strategy
- **Dynamic bids – down only:** safest default for most campaigns.
- **Up and down:** Amazon can raise bids up to 100% on Top of Search. Suggest only for campaigns with ACoS well below target and stable orders. Always explain the risk in plain words and ask for a clear yes.
- **Fixed bids:** for tight control on tested exact campaigns.
- Advraja applies a 14-day cooldown on strategy changes; mention it.
- Change strategy only when the user asks, or as a clearly optional suggestion.

## Steps

**Step 0. Scope: which campaign (always first).** Run the scope picker of `advraja-core` 6p before any big data pull and before the target ACoS question: Popup A "Poora account ([N] campaigns) ya ek campaign?" (⭐ Poora account · 🎯 Ek campaign chunta hoon · ⬅️ Back · 🚪 Exit); for one campaign, the numbered campaign list as its own message, then Popup B with campaign buttons + ➡️ Next + ⬅️ Back. Never pick the campaign yourself. Skip it only when the user already named a campaign, product, ad group or "poora account". With one campaign chosen, pass its `campaign_id` (and `ad_group_id` if chosen) to every data call below, and say the scope in the headline.

**Scaling ladder (`advraja-core` 6q).** Raising a placement is step 3: propose it when one placement converts clearly better, instead of raising every bid; not while the campaign is budget-capped (budget first).

1. `amazon_ads_db_placement_performance`, default window, `limit=300`.
2. `amazon_ads_db_list_campaigns` for current placement % and bidding strategy.
3. Per campaign, compare each placement's ACoS and CVR with the campaign and the target. Apply the rules.

## Output

Headline: "N campaigns mein Top of Search sabse sasta bik raha hai, M mein Product Pages paisa kha rahe hain."

| # | Campaign | Placement | Spend | Orders | ACoS | % abhi → naya | Kyun |

Optional section: "Bidding strategy badalne ka sujhav" with the risk in one line each.

End with the approval popup (`advraja-core` 6b). Question: "N placement changes ready hain. Kya karein?" Options: ✅ Sab apply karo · 🎯 Sirf Top of Search · ☑️ Chune hue apply karo · ⏸️ Abhi nahi. Write the question and the buttons in the user's language (English labels are in `advraja-core` 6b); keep the same order and meaning. After the user answers, run the loop in `advraja-core` 6h: do exactly what the button means, show the result card, then keep going in the same topic.

## Applying
- `amazon_ads_apply_campaign_placements` — pass only the placements being changed.
- `amazon_ads_apply_campaign_top_of_search` if only TOS changes.
- `amazon_ads_apply_campaign_bidding_strategy` only after a separate, explicit yes for that campaign. If the tool asks for confirmation for "up and down", explain and ask the user; retry only after they confirm.
