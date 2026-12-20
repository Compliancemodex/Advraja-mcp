---
name: launch-campaign
description: Plan and build a complete Sponsored Products launch for a new or un-advertised product through Advraja — auto, exact, phrase/broad and product-targeting campaigns with ad groups, product ads, researched keywords, starting bids and budgets, shown as a plan and created only after approval. Use when the user wants to launch a product, start ads for an ASIN, create a new campaign, do keyword research for a product, or says "naya product launch karna h", "is ASIN ke ads banao".
---

# Launch a product's campaigns

Follow `advraja-core` for setup, defaults, safety limits, approval and reply style. Tables use the badges, one coloured table per topic, and the approval popups from its sections 6a and 6b.

**Language.** Every quoted sample line, button label and message in this skill is an example of tone and is often Hinglish. Write the same idea in the language of the user's latest typed message and follow `advraja-core` 6n: an English user gets no Hindi or Hinglish words at all.

## When to suggest a campaign (advise by situation)

Do not wait to be asked. After any other Advraja skill, and in the account review, check these situations. When one matches, say it in one line with the numbers and offer the campaign as a button ("🆕 Build it for me").

| Situation | What to suggest |
|---|---|
| A product in the catalogue has no ads | Full launch (standard structure below) |
| A product runs only in auto campaigns, or only in one broad ad group | Add an exact campaign for its proven search terms (`advraja-grow-sales` finds the terms) and a phrase campaign for reach |
| Winning search terms (from `advraja-grow-sales`) have no exact keyword | One exact "harvest" campaign, each term in an ad group with the product that sold |
| A product has good ACoS and is budget-capped | A separate single-product campaign with its own budget, so it stops competing with weak products |
| One campaign carries many unrelated products | Split by product family into separate ad groups or campaigns (see Structure rules) |
| A campaign's structure is the problem, not the product (see "Rebuild instead of repair") | A clean new campaign for the same product (same SKU), then ask to pause the old one |
| A sale or festival is coming | A short-run campaign for the sale products (`sale-season-prep`) |
| A rival's product page converts for the same buyer | An ASIN-targeting campaign (`competitor-targeting`) |

## When not to launch yet

If every product already runs, the campaigns that run it are under 14 days old and no product has 5 orders, say so plainly and make **⏳ Wait 7 days for more data** the ⭐ recommended first button, with the reason in numbers. The other buttons: the best candidate product and ✏️ own choice. The user can still launch now; show the thin-data note in the plan.

## Autopilot: the user says "create a campaign" and gives no details

Many users will not know how to structure it. Do not interrogate them. Decide yourself and show the plan:
1. **Which product:** if they named an ASIN or product, use it. If not, pick the best candidate from the data: first a product with good ACoS and no dedicated campaign, then a product with orders and no exact campaign, then a product with no ads. Say why you picked it. If several fit equally, ask with buttons (top 3 products, the best one marked ⭐ Recommended).
2. **Budget:** suggest one from the account's own numbers (the product's recent daily spend, or about 20–30 clicks a day at the suggested CPC). Show it as a button choice with a recommended value, and let the user type a different one.
3. **Target ACoS:** reuse the one already agreed; for a launch use target plus 10 points for 30 days and say so.
4. **Structure:** build it from the Structure rules below. Do not ask about match types, ad groups or bids.
5. **What the product is (before any keyword):** the tools give only ASIN and SKU, never the title, category or price. Read the SKU name and the user's words, say your reading in one line ("Main ise [type] maan raha hoon"), and when the type is not obvious from them, ask first with a popup of 2–3 guesses from the SKU name plus ✏️ own words. Never research or pick keywords for a product whose type you guessed silently. The plan repeats the assumed type so the user can correct it.
6. **Keywords:** from `amazon_ads_get_keyword_recommendations` and Brand Analytics, plus the account's own converting search terms for similar products; remove irrelevant terms.
7. Show the plan in the colour-coded tables and ask with the approval buttons. Create nothing before the yes.

### What the Autopilot decides on its own

Never ask the user these. Decide from the data, say each choice and its reason in one line, and show the plan:

| Decision | Rule |
|---|---|
| Which campaign types | Always an **auto** campaign to discover. Add an **exact** campaign only when the product already has converting search terms (from `advraja-grow-sales`) or when the account has a similar product with winners. Add **phrase** (reach) once there are at least 5 relevant researched keywords. Add **product targeting** only when real competitor or complementary ASINs exist in the data or the user gave them; never invent ASINs. |
| How many ad groups | One ad group per product family (1 to 5 similar products). A product with strong sales gets its own ad group. Never more than about 10 ad groups in one campaign; split into a second campaign beyond that. |
| What each ad group targets | Auto: the four auto targets with a lower bid on loose and substitute matches. Exact and phrase: the researched keywords of that family, 8 to 15 per ad group. Product targeting: the chosen ASINs, with the product's own ASINs excluded. |
| Bids and budget | Starting bid = the product's recent average CPC or the tool's suggested bid, capped at break-even CPC; budget from the account's own spend, split as in the Structure rules. |
| Negatives | The standard overlap negatives between the new campaigns, and negatives for terms the account already knows are waste. |
| Placement | Start at 0% to 10% for Top of Search on an exact campaign only if the product already converts there; otherwise leave placements at 0% for the first 14 days. |

## Rebuild instead of repair

Sometimes the product is fine and the campaign is the problem. Suggest a clean rebuild only when the numbers show it, once per campaign, never as a reflex:
- The same product has ACoS at or under target in other campaigns, but in this campaign it is above 1.5 × target with at least 50 clicks over 30 days; or
- the campaign mixes unrelated product families in one ad group, or mixes match types in an ad group, or holds more than about 20 ad groups that are hard to tell apart; or
- most of its spend sits in a few keywords or targets that are locked by cooldowns while the rest of the structure cannot be fixed by small bid changes.

Before offering a new campaign, check where else the product runs (`amazon_ads_db_advertised_product_performance` by `asin`). If another campaign already runs the same product at or under target with at least 5 orders, a new campaign would only duplicate it: advise instead to keep that one, and pause or cut the product's weak ad here (pause is never locked), then ask the usual keep-or-pause question. A rebuild is for a product that has no good home yet. Many ad groups alone do not count as a reason when each holds one clearly named product; the "hard to tell apart" trigger means mixed families or unclear names.

Then say it in plain words with the numbers ("Ye product aapke dusre campaign mein 31% ACoS par bik raha hai, is campaign mein 74%. Structure ki wajah se lag raha hai, product ki wajah se nahi."), and offer a rebuild:
1. Show the plan for the new campaign with the **same product and the same SKU** (the Autopilot decides the structure) and ask with the approval buttons.
2. After it is created, ask separately, as a popup, what to do with the old one, with the money at stake and the Undo recipe: ⏸️ Old ads pause karo (recommended, so the two campaigns do not bid against each other) · 👀 Pehle 7 din dono chalne do · 🚪 Exit / kuch aur. If the old campaign holds other products as well, pause only the ads of the moved SKUs and say so; offer to pause the whole campaign only when the user names it. A pause can be undone any time, and old history stays.
3. Ask the protected-item question in plain words only if the old campaign looks like a defence campaign for the user's own products (`advraja-core` 3).
4. Put a check-up date 7 days later in the change log and offer a read-only review for that day.

## Structure rules (best practice, used when the user gives no preference)

- **One campaign per purpose, one ad group per product family.** A family is products that share the same search terms (same type, style, material). Keep 1 to 5 similar products in one ad group; a product with strong sales gets its own ad group, or its own campaign.
- **Separate by match type:** auto (discover) → phrase/broad (reach) → exact (money). Never mix match types in one ad group.
- **Flow terms upwards:** winning search terms from auto and broad go into exact; the same terms become negative exact in the auto and broad campaigns so the exact campaign wins the click.
- **User's own name first:** if the user gives a name for a campaign (in the request, or by typing it when the plan is shown), use exactly that name, unchanged, and skip the naming rules below. Show the name in the plan, so the user can type a different one before the yes.
- **Naming** (when the user gave no name and the account has no style): `[Product family] | SP | [Auto / Exact / Phrase / ASIN] | [month-year]`. Names must show product, type and date at a glance.
- **Budgets:** start with about 30% auto, 35% exact, 20% phrase/broad, 15% product targeting for a launch; for an existing winner, put most of the budget in exact.
- **Bids:** from break-even CPC (see Steps), never above it, never below the marketplace minimum. Keep ad group default bids realistic (not 1.00 when the account's CPC is 6).
- **Placements:** leave at 0% at launch.
- **Limits per ad group:** 15–30 exact keywords, 10–20 phrase/broad keywords; more keywords go into a second ad group.
- **Protected products and brand terms:** keep the user's own brand terms in a separate small ad group (brand defence); never target them from a broad generic ad group.

## Check every product first, and keep asking until each one is settled

Before any plan, check **each** ASIN/SKU being launched: does it already run in another campaign? Use `amazon_ads_db_advertised_product_performance` (by `asin`) and take the product's totals across all campaigns. This check is never skipped, even when the user asked for a quick launch or you chose the product yourself.

If a product is found elsewhere, show it plainly: product name, each campaign it runs in, and for each one spend, orders and ACoS (30 days). Then ask what to do, **one product at a time**, with buttons (⭐ on the one the data supports):

1. **⏸️ Pause it in the old campaign** (move it). Recommend this only when, in that campaign, ACoS is above 1.5 × target with at least 14 days of data, or it spent over about 10 × the break-even CPC with no orders. Pause only that product's ad (`amazon_ads_apply_product_ad_state`, PAUSED, by `adId`), never the campaign or ad group.
2. **▶️ Keep it running there too** and remove the overlap: add the new campaign's search terms as negative exact keywords in the old campaign (`amazon_ads_apply_create_negative_keyword`). This is the default when the old campaign is under target.
3. **🔧 Change its bid or budget** in the old campaign. Ask which one, show the current value and the suggested value with the reason, and respect the cooldown rules.
4. **💬 Something else**: the user types what they want. Do it if it is possible, otherwise say what is possible.

**Many products at once (bulk).** When 4 or more products are found elsewhere, do not run one popup per product. Group them by what the data says (for example: no orders anywhere in the account / sells elsewhere but not there / under target there), show each group as a short list with its money, and ask once per group with the same four buttons. The user can still pick "per product" to go one by one. Say in one line which products fell into which group and why.

**Loop.** After each answer, do not apply yet. Note the decision, then move to the next product that is found elsewhere, and keep going until every product is settled. Then show the full plan: the new campaign plus every decision per product (what is paused, what stays, what is adjusted), and ask once with the approval buttons from `advraja-core` 6b. After the user answers, do exactly what the button means. If the user changes their mind about a product, re-ask for that product only.

Hard rules:
- Never pause the product's last enabled ad anywhere. Say so and offer option 2.
- Never pause a 🛡️ protected product.
- Judge the old campaign by the product's total across all campaigns and the 6d cross-check, never by one ad group report.
- Show the money effect and what could be lost before asking. After applying, show the result card and log it with an Undo button (6e).
- If a product runs nowhere else, say so in one line and go on.

## Ask first (only what is missing)
1. ASIN(s) to advertise.
2. Daily budget for the whole launch (₹/day). If unknown, suggest one: about 20–30 clicks/day × suggested CPC.
3. Target ACoS for launch (launches usually run higher; default target + 10 points for the first 30 days).
4. Brand name (to keep branded keywords separate) and 3–5 main competitor ASINs, if the user knows them.

## Standard structure (default)

| Campaign | Targeting | Share of budget | Purpose |
|---|---|---|---|
| `[SKU] - SP - Auto` | AUTO | 30% | Discover search terms |
| `[SKU] - SP - Exact` | MANUAL, EXACT keywords | 35% | Main money keywords |
| `[SKU] - SP - Phrase/Broad` | MANUAL, PHRASE + BROAD | 20% | Reach and discovery |
| `[SKU] - SP - ASIN` | MANUAL, product targets | 15% | Competitor pages (see `competitor-targeting`) |

Naming: a name the user gives is used exactly as typed; otherwise keep the user's existing naming style if their account has one (check `amazon_ads_db_list_campaigns`). Bidding strategy: dynamic down only (`LEGACY_FOR_SALES`). Placements: leave at 0% at launch unless the user asks.

## Steps
1. Check the product isn't already advertised: `amazon_ads_db_advertised_product_performance` with `asin`. Follow "Check every product first, and keep asking until each one is settled" above before building the plan.
2. Keyword research: first `amazon_brand_analytics_sqp` for the product's ASIN and the chosen account (high-volume queries where the product is weak; skip it in one line if it returns no rows), then `amazon_ads_get_keyword_recommendations` with `asins` only, given as ONE text value (several ASINs separated by commas); a list value is rejected by Amazon as "invalid ASIN" (do not pass campaign or ad group IDs), `max_recommendations=100`. If Brand Analytics data exists, add high-volume relevant queries from `amazon_brand_analytics_sqp` / `amazon_brand_analytics_search_terms`.
3. Pick 15–30 exact keywords (most relevant, highest volume) and 10–20 phrase/broad keywords. Remove irrelevant ones and competitor brand names unless the user wants them. Keep the user's own brand terms in a separate small ad group if they want brand defence.
4. Bids (say in the plan when they are estimates): once price is known, break-even CPC = AOV × CVR × launch target ACoS. Take CVR from the account's own data (`amazon_ads_db_campaign_performance`, orders ÷ clicks, over 30+ days); only if there is none, assume a cautious 3–5%, never 8–10%.
   **Thin data.** When the account has fewer than 5 orders in 30 days, or the product has fewer than 5 orders, CVR and order value come from one or two orders or from a cautious 3% guess. Then write in the plan: "Bid andaaze par hai ([how it was worked out]), 20 din ke asli data se theek karenge", never start above Amazon's `rangeStart`, and set the first check-up at 20 days, not 7.
   **Bid rule:** start at the lower of Amazon's `rangeStart` and break-even CPC, never below `marketplace_min_bid_floor`. If break-even CPC is far below Amazon's whole range (for example break-even ₹4 vs range ₹9–16), flag that keyword: "is keyword pe profit mushkil hai — chhote bid se shuru karke dekhenge ya chhod dein?" Don't silently use a bid that will get no impressions. After the ad groups exist, refine with `amazon_ads_get_bid_recommendations`.
5. Show the full plan (below) and get approval **before creating anything**.

## Output (plan)

Headline: "Launch plan: 4 campaigns, ₹X/din kul budget, N keywords." Add the spending ceiling ("Zyada se zyada kharcha ₹X/din, 14 din mein ₹Y") and one line with the account effect: "Account ka kul daily budget ₹A → ₹B/din" (sum of enabled campaigns' budgets before and after, from `amazon_ads_db_list_campaigns`).

1. Campaign table: name | type | budget/din | default bid.
2. Keyword table: keyword | match | suggested bid | kyun chuna.
3. Product targets (if any).
4. "Pehle 14 din kya dekhna hai": impressions aa rahe hain ya nahi, auto se naye search terms → `advraja-grow-sales`, bina sale ke spend → `advraja-cut-waste`.

End with the approval popup (`advraja-core` 6b). Question: "Launch plan ready hai (N campaigns, ₹X/din). Kya karein?" Options: ✅ Abhi bana do (exactly this plan) · ✏️ Budget ya keywords badalna hai · 🐢 Sirf auto campaign se shuru karo · ⏸️ Abhi nahi. **Show first, then ask, then act.** The full plan (campaigns, ad groups, products, every keyword with its bid, budget, what stays running elsewhere) is sent as its own message before the popup, and nothing is created until a button says to create. The create button never says "plan" (the user must not think it only builds a plan); it says "create now". Write the question and the buttons in the user's language (English labels are in `advraja-core` 6b); keep the same order and meaning. After the user answers, run the loop in `advraja-core` 6h: do exactly what the button means, show the result card, then keep going in the same topic.

## Creating (only after the user pressed the create button on the plan just shown) — in this exact order, per campaign
1. `amazon_ads_apply_create_campaign` (name, `daily_budget`, `targeting_type`, `bidding_strategy=LEGACY_FOR_SALES`, `start_date` today unless the user says otherwise).
2. `amazon_ads_apply_create_ad_group` (campaign_id, name, `default_bid`).
3. `amazon_ads_apply_create_product_ad` with `asins` only — never ask the user for SKUs; the tool finds them.
4. Manual campaigns: `amazon_ads_apply_create_keyword` per keyword, or `amazon_ads_apply_create_target` for ASINs.
5. After each campaign, confirm it is complete (campaign + ad group + product ad + keywords/targets). A campaign without a product ad cannot run; fix it before moving on.

Report with the summary card from `advraja-core` 6h step 4 ("Kya kiya gaya"): every campaign, ad group, product ad and keyword with its ID, bid and budget, what failed and what was retried. Then write the change log yourself (6e), with no question about it. Report: what was created, IDs, and anything that failed. New campaigns show no performance data until Amazon's reports sync; tell the user to check back in 2–3 days.

## After the launch
Offer a check-up in 7 days and say what comes next: `exact-graduation` moves the keywords that worked into exact match, and `advraja-overlap-checker` checks that the new campaign and the old ones are not bidding against each other.
