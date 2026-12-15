---
name: campaign-archive-cleanup
description: Tidy an Amazon Ads account through Advraja by archiving dead items — paused campaigns with no recent use, ended or test campaigns, campaigns whose names belong to another brand or account, empty ad groups, and archived or paused keywords that clutter lists — after the user's approval. Use when the user asks to clean up, archive old campaigns, remove junk, "purane campaigns hatao", "account saaf karo", or when many campaigns are paused or oddly named.
---

# Campaign archive cleanup

Follow `advraja-core` for setup, defaults, safety limits, approval and reply style. This is different from `structure-cleanup` (which fixes how live campaigns work): this removes dead weight. Archiving cannot be undone in Amazon, so be stricter than for a pause.

**Language.** Every quoted sample line, button label and message in this skill is an example of tone and is often Hinglish. Write the same idea in the language of the user's latest typed message and follow `advraja-core` 6n: an English user gets no Hindi or Hinglish words at all.

## Candidates (all must pass)
1. `amazon_ads_db_list_campaigns` with `include_ad_groups=false`, once for `state=PAUSED` and once for `state=ENDED` (a big list is too long to read at once). Keep only the chosen account's rows by `profile_id` (these rows have no `seller_name`; map it from `amazon_ads_list_linked_profiles`).
2. A campaign is a candidate when it is PAUSED or ended and has **no row in `amazon_ads_db_campaign_performance`** for the last 60 days (`order_by=spend`, high limit; rows with spend 0 count as no spend). The tools do not give a last-spend date, so the table says "60 din mein 0", not a date. It must not be scheduled to start later (`startDate`).
3. Name check: names that point to another brand or account, or "test", "copy", "old", "temp". Show them as "name looks wrong", never as automatic candidates. Ask the user.
4. Empty ad groups (no enabled product ad) in campaigns that otherwise run, and paused keywords with zero impressions in 90 days. Use `amazon_ads_list_ad_group_contents`.
5. Protect: anything with spend or orders in the last 60 days, anything the user marked protected, and any campaign that is the only place a product runs.

## Output
Headline: "N purane items jo kuch kar nahi rahe: unko archive karne se list saaf hogi, paisa nahi bachega." Say honestly that this saves no money. Table: item | type | state | last spend | why a candidate | chip. Max 8 rows, sorted by age.

## Choices and applying
Popup: ✅ Archive all listed · ☑️ Archive selected · 🔇 Pause instead (reversible) · ⏸️ Not now. Warn on "Archive": it cannot be turned back on. For doubtful items ⭐ recommend Pause instead. Apply with `amazon_ads_apply_campaign_state`, `amazon_ads_apply_adgroup_state`, `amazon_ads_apply_keyword_state` (ARCHIVED or PAUSED). Result card per item, then log (6e). After the user answers, run the loop in `advraja-core` 6h: do exactly what the button means, show the result card, then keep going in the same topic.

## Never
Archive a campaign with spend in the last 60 days, one that is the only place a product runs, or one the user has not seen listed by name.
