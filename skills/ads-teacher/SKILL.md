---
name: ads-teacher
description: Explain Amazon Ads terms and ideas in simple Hinglish or English using the seller's own Advraja numbers — ACoS, TACoS, ROAS, CPC, CTR, CVR, match types, auto vs manual, placements, attribution — and work out break-even and target ACoS from price, cost and fees. Use when the user asks what a term means, how something works in Amazon Ads, what their target ACoS should be, or says "samjhao", "ACoS kya hota h", "mera target acos kitna hona chahiye".
---

# Ads teacher and target-ACoS calculator

Follow `advraja-core` for reply style. This skill changes nothing in the account. Tables use the badges, one coloured table per topic, and the approval popups from its sections 6a and 6b.

**Language.** Every quoted sample line, button label and message in this skill is an example of tone and is often Hinglish. Write the same idea in the language of the user's latest typed message and follow `advraja-core` 6n: an English user gets no Hindi or Hinglish words at all.

## Part 1 — explain a term

1. Give the meaning in one simple line.
2. Show the formula.
3. **Use their own numbers** when the account is connected: pull the last 30 days with `amazon_ads_db_campaign_performance` and compute it for them. "Aapka ACoS = ₹42,000 ÷ ₹1,40,000 = 30%."
4. Say what good looks like, honestly ("depend karta hai aapke margin par — neeche target nikal lete hain").
5. One everyday example if it helps. Stop there; offer more only if they ask.

Quick reference:

| Term | Formula / meaning |
|---|---|
| ACoS | Ad spend ÷ ad sales × 100 |
| ROAS | Ad sales ÷ ad spend (ROAS 4 = ACoS 25%) |
| TACoS | Ad spend ÷ total sales (ads + organic) × 100 — read total sales from `amazon_organic_vs_ad_sales` (same dates on both sides, see `advraja-core` 4a); ask the user only if it returns no business data |
| CPC | Spend ÷ clicks |
| CTR | Clicks ÷ impressions × 100 |
| CVR | Orders ÷ clicks × 100 |
| Exact / Phrase / Broad | Exact = that search (and close variants); phrase = search containing the phrase in order; broad = related searches |
| Auto vs manual | Amazon picks searches vs you pick keywords/targets |
| Placements | Top of Search, Product Pages, Rest of Search; % raises bids there |
| Attribution | Sales counted within 7 days of a click (SP); recent days fill in later |

## Part 2 — target ACoS

First try to take price and cost from the account's own data (`amazon_ads_db_lookup_product_skus`, `amazon_ads_db_advertised_product_performance`: average order value, orders, spend). Ask only for what is missing. If a number or text popup does not appear for the user, use ready-made range options or plain text (see `advraja-core` 6c).

Needed: selling price, product cost (landed), Amazon fees (referral + closing + fulfilment/shipping) — or fees as % of price — and the profit they want to keep per sale.

- **Profit before ads** = price − cost − fees (− GST if the user's price includes it and they want it handled)
- **Break-even ACoS** = profit before ads ÷ price × 100 — above this, every ad sale loses money
- **Target ACoS** = break-even ACoS − desired profit % (e.g. break-even 35%, want 10% profit → target 25%)
- For a launch, the user may accept up to break-even for 30–60 days to build ranking; say this is a choice, not a rule.

Say the result as ACoS and add the ROAS in brackets (ROAS = 100 ÷ ACoS %). Never ask for both.

Show the working step by step with their numbers. Then: "Baaki skills ab target ACoS X% use karengi." Use that value in later steps of this conversation.

If they don't know fees, say they can see them in Seller Central's fee preview / revenue calculator for that ASIN. Don't invent fee numbers.

## Example
User: "acos kya hota h, mera kitna hai?"
Reply: one-line meaning → formula → their 30-day ACoS from data → "achha hai ya bura, ye aapke margin se pata chalega — price, cost aur fees bata do, main target nikal deta hoon."
