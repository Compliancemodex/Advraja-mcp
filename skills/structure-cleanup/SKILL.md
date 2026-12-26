---
name: structure-cleanup
description: Clean up an Amazon Ads account's structure through Advraja — duplicate keywords, the same keyword competing in several campaigns, missing negatives between auto and manual campaigns, old negatives that now block converting searches, empty or broken campaigns and ad groups, and portfolio setup — with fixes queued for approval. Use when the user asks to organise the account, find duplicates, fix campaign structure, check negatives, or says "account bikhra hua h", "duplicate keyword", "campaigns aapas mein lad rahe".
---

# Structure cleanup

Follow `advraja-core` for setup, defaults, safety limits, approval and reply style. Tables use the badges, one coloured table per topic, and the approval popups from its sections 6a and 6b.

**Language.** Every quoted sample line, button label and message in this skill is an example of tone and is often Hinglish. Write the same idea in the language of the user's latest typed message and follow `advraja-core` 6n: an English user gets no Hindi or Hinglish words at all.

## Checks

**Step 0. Scope: which campaign (always first).** Run the scope picker of `advraja-core` 6p before any big data pull: Popup A "Poora account ([N] campaigns) ya ek campaign?" (⭐ Poora account · 🎯 Ek campaign chunta hoon · ⬅️ Back · 🚪 Exit); for one campaign, the numbered campaign list as its own message, then Popup B with campaign buttons + ➡️ Next + ⬅️ Back. Never pick the campaign yourself. Skip it only when the user already named a campaign or "poora account". Checks that compare campaigns (the same keyword in several campaigns, auto vs manual negatives) still look at the other campaigns of the account, but report only what touches the chosen one.

**Data limits:** `amazon_ads_db_list_negative_keywords` returns at most about 200 rows. Call it per campaign (`campaign_id`) for the active campaigns instead of once for the whole account. Negatives that belong to archived or deleted campaigns are harmless — ignore them.


1. **Inventory:** `amazon_ads_db_list_campaigns` with `include_ad_groups=true`, `include_keywords=true`, `limit=500`. Portfolios: `amazon_ads_db_list_portfolios`.
2. **Broken or empty:**
   - Enabled campaign with no enabled ad group, ad group with no product ad, or manual ad group with no keywords/targets (`amazon_ads_list_ad_group_contents` to confirm). These cannot spend.
   - Enabled campaigns with zero impressions in 14 days (`amazon_ads_db_campaign_performance`).
3. **Duplicates:** the same keyword text + match type for the same product in more than one enabled ad group. Use `amazon_ads_db_keyword_performance` for each copy: keep the one with the better ACoS/orders; propose pausing the others.
4. **Cannibalisation:** a converting exact keyword in a manual campaign that is still spending as a search term in auto/broad (`amazon_ads_db_search_term_performance` with `query_contains`). Propose `NEGATIVE_EXACT` in the auto/broad ad group.
5. **Negatives that hurt:** `amazon_ads_db_list_negative_keywords`. Flag any negative whose text matches a query that converts elsewhere in the account. Propose removing it (`amazon_ads_apply_remove_negative_keyword` / `amazon_ads_apply_remove_campaign_negative_keyword`). Same for negative targets (`amazon_ads_list_negative_targets`, `amazon_ads_apply_remove_negative_target` for an ad group; for a campaign-level negative target use amazon_ads_apply_remove_campaign_negative_target).
6. **Portfolios:** campaigns not in any portfolio, or portfolios with a budget cap that keeps blocking winners. Suggest a simple grouping (by product or brand). Changes via `amazon_ads_apply_create_portfolio` / `amazon_ads_apply_update_portfolio` / `amazon_ads_apply_update_campaign_meta`, only if the user wants it. A portfolio made through these tools stays enabled and cannot be paused or archived from here, so say that before creating one.
7. **Clutter:** campaigns with a very large number of ad groups (more than about 30), or ad groups where most keywords are paused, are hard to manage. Flag them with counts and suggest consolidating; never pause or archive anything as part of this check.
8. **Naming:** if names are inconsistent, suggest one pattern (`[SKU] - SP - [Auto/Exact/Phrase/ASIN]`). Rename only if the user asks.

## Output

Headline: "N structure issues mile; sabse zaroori: [one line]."

Grouped tables in this order: Toote / khaali campaigns → Duplicates → Aapas mein ladte keywords → Nuksaan karne wale negatives → Portfolios → Clutter → Naming.

| # | Issue | Kahan | Asar (₹ ya traffic) | Fix |

End with the approval popup (`advraja-core` 6b). Question: "Kaunse fixes apply karoon?" Options: ✅ Sab fixes · 🧹 Sirf duplicates aur negatives · ✏️ Main groups chunta hoon (multi-select) · ⏸️ Abhi nahi. Write the question and the buttons in the user's language (English labels are in `advraja-core` 6b); keep the same order and meaning. After the user answers, run the loop in `advraja-core` 6h: do exactly what the button means, show the result card, then keep going in the same topic.

## Applying
Use the tools named above, plus `amazon_ads_apply_bulk_keyword_states` for pausing duplicates and `amazon_ads_apply_create_negative_keyword` for cannibalisation negatives. Never delete; pause or archive only when the user approves.
