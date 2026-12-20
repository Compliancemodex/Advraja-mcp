---
name: full-audit
description: Full written audit of an Amazon Ads account through Advraja — account health, wasted spend, under-funded winners, bids, placements, budgets, structure, product-level results and search opportunities, as a report an owner can read in one sitting, with every recommendation tied to a named product, keyword or campaign and its rupee impact; the user then picks which changes to apply. Use when the user asks for an audit, a complete account review or report, "poora account check karo", or wants every lever reviewed.
---

# Full account audit

Follow `advraja-core` for setup, defaults, safety limits, approval and reply style. Tables use the badges, one coloured table per topic, and the approval popups from its sections 6a and 6b.

**Language.** Every quoted sample line, button label and message in this skill is an example of tone and is often Hinglish. Write the same idea in the language of the user's latest typed message and follow `advraja-core` 6n: an English user gets no Hindi or Hinglish words at all.

This skill is the written, complete version. For a quick weekly list use `advraja-account-review`.

## Step 0. Scope (always first)
If the user did not name a campaign or product, ask which one to audit before pulling anything big. **Claude never chooses the campaign itself.** Never pick one or two campaigns "on its own" (for example the two that spend most), never start auditing a campaign the user did not choose, and never treat silence, a closed popup or "Audit" as a choice. Wait for the user's answer at each step below.
1. Read the account's enabled campaigns once with `amazon_ads_db_campaign_performance` (`order_by=spend`, `limit` of at least 200, last 30 days ending 3 days ago) and add enabled campaigns that have no row from `amazon_ads_db_list_campaigns` as "new, no data yet". Keep only the chosen account. Count them.
2. **Popup 1, scope** (the scope picker of `advraja-core` 6p, Popup A): "What should I audit?" with: ⭐ Whole account ([N] active campaigns) · 🎯 One campaign (I'll pick it) · ⬅️ Back · 🚪 Exit. N comes from step 1. Wait for the answer.
3. **If One campaign:** follow `advraja-core` 6p steps 3–5 exactly. First send the whole numbered campaign list **as its own message** (`SendUserMessage`; biggest spend first, one line each with spend, orders and ACoS badge; enabled campaigns with no report row at the end as "new, no data yet"), so the popup cannot hide it. Then **Popup 2, which campaign**, in the picker shape: "Which campaign should I audit? (type a number or name from the list)" with the 2 biggest spenders as buttons (short name cut to about 30 characters, spend and ACoS in the description) · ➡️ Next campaigns · ⬅️ Back. No ⭐ Recommended mark: the choice is the user's. A clicked campaign, a typed number or a typed name picks exactly that one campaign; numbers stay the same for the rest of the chat. If the typed text matches more than one campaign, show the matches as buttons and ask again; never guess. The user can also type several numbers ("2, 5") to audit those campaigns; audit only those.
4. **If Whole account:** run the full audit for every campaign of the account, nothing left out.
5. **Ad groups.** After a campaign is chosen, show its ad groups as numbered cards, 5 per page, biggest spend first (`amazon_ads_db_adgroup_performance` with a `limit` of at least 100, and `amazon_ads_list_ad_group_contents` for the product and keyword counts). Cards only for ad groups that spent at least 2% of the campaign's spend; fold the rest into one closing line ("aur [n] chhote ad groups, ₹[x] kul") and the paused ones into another. A campaign with 80 ad groups should still be only a few pages (the card count follows the 2% rule), never 18. Send these cards as their own message, then ask with a picker popup: ⭐ Whole campaign · the biggest ad group as its own button (short name, spend in the description) · ➡️ Next ad groups · ⬅️ Back, with "or type any ad group number or name" in the question. Skip this step when the campaign has 3 or fewer such ad groups: audit the whole campaign and list its ad groups in the report. As for campaigns, never pick an ad group yourself. A typed number or name audits that ad group only (`advraja-core` 4a, ad-group commands). If the ad groups' spend does not add up to the campaign's spend, say what share is not in any ad group.
6. A single-campaign audit runs the sections below for that campaign only (pass its `campaign_id`) and says so at the top.

## Objective (no extra question)
Read the objective from the user's own words; never add a popup or a question for it. Say it in the one-line defaults at the top, so the user can change it by typing.
- **Defend efficiency** ("acos kam karo", "profit bachao", "kharcha kam"): weight wasted spend and bid cuts; scale only the cleanest winners; growth section short.
- **Scale revenue** ("sales badhao", "scale karna h", "grow"): weight harvest, capped winners and bid raises; negate only the clearest mismatches, so auto and broad keep finding new searches.
- **Recover from a drop** ("sales gir gayi", "orders kam"): run `advraja-sales-drop` rules first; the usual cause is a recent change, a stock-out or late data, so propose few new changes until the cause is clear.
- **Full audit** (default, or "audit", "sab check karo"): run every section with equal weight.
The objective changes only which items rank higher in the Top 10. It never removes a section and never adds a step to the scope popups in Step 0.

## Window
Default last 30 days ending 3 days ago for the picture of now. If the campaign or account had many changes in the last 14 days (`advraja-core` 4a, recent-change rule), judge it on the days after the last big change, show the 30 days only as history, and never propose undoing a recent change without the reason from data that came after it. Add the previous 30 days only as a trend, and only after the check in `advraja-core` 4a (same campaigns in both windows; paused-now campaigns shown as their own line, "ab band"). Never present a trend made by subtracting a short window from a long one. Say the window at the top.

## Sections (run each, using the rules of the named skill, but do not apply anything)

1. **Account snapshot** — spend, sales, orders, ACoS, ROAS, CPC, CVR for the running campaigns, with the paused-now campaigns' spend on a separate line, and a trend only if it passes the check above (`amazon_ads_db_campaign_performance`).
2. **Product-level view and Product Map** — which ASINs make money from ads, which only spend (`product-level-view` rules). Then build the **Product Map**: one row per product that carries meaningful spend or sales (fold the rest into one line), with what it is (a few words from the title or campaign name; "naam nahi mila" if missing, never a guess), ad sales, ACoS, TACoS (`amazon_organic_vs_ad_sales`), days of stock cover (`amazon_fba_db_asin_fc_quantity`) and one posture:
   - `scale`: ACoS at or under target, healthy stock (🟢), room to grow.
   - `defend`: a main seller near target; protect its rank, change gently.
   - `hold`: 🔴 stock cover or 0 sellable units; no more traffic until stock comes.
   - `fix-listing`: clicks come but conversion is far below the account's; the fix is the listing, price or reviews, outside ads.
   - `wind-down`: spends with few or no sales over 60 days and no reason to keep it.
   - `seed`: new product (younger than 14 days of ads, or too little data); small bids, judge later.
   If stock or organic data is not synced, write "—" in that column and decide the posture from ads data alone; say so in one line.
   **Every later section must agree with the posture.** Never propose a budget raise, bid raise or new keyword for a `hold`, `fix-listing` or `wind-down` product; when big waste sits on such a product, say that stock or the listing is the real fix. A `seed` product gets no negatives or pauses on thin data. Never propose a pause for a product the user marked protected (🛡️), whatever its posture.
3. **Wasted spend** — zero-sale terms, loss-making keywords/targets, dead products (`advraja-cut-waste`).
4. **Growth** — in the order of the scaling ladder (`advraja-core` 6q): capped winners first (`advraja-budget-optimizer`), then under-bid winners (`advraja-fix-bids`), then placement, then harvestable search terms (`advraja-grow-sales`) and search-volume gaps (`search-opportunity`, if Brand Analytics data exists). Say which step each winner is on.
5. **Bids** — keywords far from ideal bid (`advraja-fix-bids`).
6. **Placements and bidding strategy** (`placement-optimizer`).
7. **Structure** — duplicates, keywords competing across campaigns, missing negatives, portfolio setup (`structure-cleanup`). If a campaign's structure looks like the problem rather than its product, give the rebuild advice from `launch-campaign` ("Rebuild instead of repair"): a new campaign for the same SKU, then a question about pausing the old one.
8. **Competitor targeting** (`competitor-targeting`).

## Report format

Build the report as a document the owner can keep and share (a doc artifact if available; otherwise in the reply). Lists of keywords, search terms, campaigns and products are cards (`advraja-core` 6k).

1. **Summary (top, ½ page):** 3–5 lines in plain language. "Aapka account mahine ka ₹X kharch karke ₹Y sale laata hai (ACoS Z%). ₹A/mahina bina sale ke ja raha hai. ₹B ki extra sale ka mauka hai."
2. **Product Map:** the table from section 2, as cards if it has more than 5 products (`advraja-core` 6k), with the posture of each product.
2b. **Score per section:** Achha / Theek / Dhyan do, with one reason each.
3. **Top 10 actions** ranked by monthly money impact:

| # | Action | Product | Keyword / campaign | ₹ impact/mahina | Effort | Skill |

4. **Section details** — short, each with its own table, the maths, and what was left alone and why.
5. **Stock and organic** — total vs ad vs organic sales and TACoS (`amazon_organic_vs_ad_sales`) and FBA stock with days of cover (`amazon_fba_db_asin_fc_quantity`), per `advraja-core` 4a; if either is not synced, say so in one line. **What Advraja cannot see** — listing quality, price, reviews, Buy Box. Mention if the data hints at them.
6. **Next steps — the user chooses, never Claude.** The Top 10 table above is numbered, and every action in it is a candidate. Never pick two or three actions or campaigns on the user's behalf and offer only those. Ask with a popup (`advraja-core` 6b): ✅ All 10 actions (say the total money effect) · ☑️ Let me pick (then a multi-select popup that lists the actions by number, short name and money effect, in groups of 4 with a Next page button; a typed list such as "1, 3, 5" also works) · 📄 Report only, as a PDF (no changes; builds the PDF below) · ⬅️ Back. Exit stays available by typing "exit". If the user already typed numbers or a campaign name, skip the popup and use them. If the Top 10 table has fewer than 4 rows, list them all in the popup instead.

Every recommendation must name a product and a keyword or campaign. No generic tips ("optimize your listings") without data.

## PDF report (when the user wants one)

Make the PDF when the user picks 📄 in the Next steps popup, or types "pdf", "download", "report bhejo", "client ko bhejna", "print" or similar at any point after the report. Never make it unasked, and never ask about it before the report is done. Make it from the audit already in this chat: never pull the data again, and every number in the PDF must match the report the user saw.

**How to build it.** Load the `pdf` skill and build a real text PDF in code (reportlab), A4 portrait. Never a screenshot or an image of a page: the text must be selectable and searchable. Send it with `SendUserFile` and say in one line what it holds. If this app cannot run code or send files, put the report in a doc artifact instead and tell the user to download it as PDF from there.

**Order of pages.**
1. **Cover summary (page 1):** account name, audit scope (whole account or the campaigns or ad groups chosen), window, generation date; the health score out of 10 with one line on how it was worked out; a strip of 6 KPI tiles (spend, sales, ACoS, ROAS, CVR, orders) with badge colours; the 3–5 line summary.
2. **Product Map** with each product's posture.
3. **Score per section** (Achha / Theek / Dhyan do, one reason each).
4. **Top 10 actions** with ₹ impact/mahina, total at the bottom.
5. **Section details.** Each section opens with three boxes side by side: 🔴 Critical risks · ⚠️ Efficiency warnings · 🟢 Scale opportunities (one to three lines each, with ₹ numbers; "Kuch nahi mila" when empty). Then its table, the maths, and what was left alone and why.
6. **Stock and organic**, and **What Advraja cannot see**.
7. **Appendix:** the full lists behind the tables (all products, keywords, search terms), sorted by spend.

**Layout rules.**
- Nothing from a screen: no buttons, tabs, popups, "Download CSV", "Next page", "1 of 34" or page pickers. A list too long for its section shows its top rows there and the full list goes to the appendix, with a line saying so ("poori list: Appendix A").
- No box, card or short table is split across two pages (keep it together, or start it on the next page). A long table that must break repeats its header row on the new page. No half-empty page except the last.
- The ₹ sign needs a font that has it: register DejaVu Sans or Noto Sans (regular and bold) and use it for all text. The built-in PDF fonts (Helvetica, Times) print ₹ as a black box.
- Indian number format (₹1,46,847), the same badge colours as the chat tables, ACoS and ROAS to one decimal or two, money rounded to the rupee in tables.
- Footer on every page: "Advraja · [account] · Page X of Y". Text in the language of the user's latest typed message (`advraja-core` 6n).
- For an agency or client copy (the user says "client"), keep the wording plain and non-technical as in `client-report`, but leave every number unchanged.
- File name: `Advraja Audit - [account] - [YYYY-MM-DD].pdf`, using only letters, digits, spaces, `-` and `_`.

**Missing or late data.** The PDF says plainly what it does not hold, so a reader never takes a gap for a mistake.
- Page 1 carries a small box "Data not in this report" (Hinglish: "Is report mein ye data nahi hai") listing each source that was not synced or returned no rows in this audit (FBA stock, organic sales / TACoS, SQP or Brand Analytics), each with one line on why, and the date each source runs to where it is behind (for example "stock 16 Dec tak ka, live nahi"). When everything was there, leave the box out.
- A column with no data shows "—" with a footnote under its table; never 0 and never a guess.
- A section that had no data at all keeps its heading and gets one line with the reason instead of an empty table or empty boxes.
- If the ads data itself was missing for the chosen scope and window, there is no audit and no PDF: say so in chat as `advraja-core` says, and never send an empty or half-filled PDF.

**Check before sending.** Render every page to an image and look at it: no cut boxes, no black boxes in place of ₹, no text running out of its box or off the page, totals that match the report. Fix and render again before sending.

## After the report
When the user picks actions (by button or by typing numbers), run the matching skill for exactly those items and no others, show the exact changes, and follow its approval steps.
