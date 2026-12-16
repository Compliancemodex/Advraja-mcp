---
name: search-opportunity
description: Find search-demand opportunities with Amazon Brand Analytics data in Advraja — high-volume queries where the user's ASINs have low impression, click or purchase share, queries they don't advertise on at all, and queries where they convert better than the market — then suggest keywords, bids and campaigns to capture them. Use when the user asks about search volume, market share, Brand Analytics, SQP, "kaunse keyword pe search zyada h", "market mein mera share kitna h", or untapped keywords.
---

# Search opportunity (Brand Analytics)

Follow `advraja-core` for setup, defaults, safety limits, approval and reply style. Tables use the badges, one coloured table per topic, and the approval popups from its sections 6a and 6b.

**Language.** Every quoted sample line, button label and message in this skill is an example of tone and is often Hinglish. Write the same idea in the language of the user's latest typed message and follow `advraja-core` 6n: an English user gets no Hindi or Hinglish words at all.

## Data notes
- Brand Analytics needs Brand Registry. If the tools return no data, say: "Brand Analytics data nahi mila — ye sirf Brand Registry wale accounts mein aata hai, ya abhi sync nahi hua." Then say which of the two is missing (SQP switched on for the ASINs in ASIN Management, or the sync has not run yet and the Advraja team can run it) and offer `advraja-grow-sales` instead (works from ads data).
- Data is weekly (Sunday–Saturday). Default = last complete week; for stability also check the 3 weeks before.
- To switch SQP on for ASINs that have no rows, follow the "Switching SQP on" popup in `advraja-core` 4a: only advertised products or ASINs the user gives, never the whole catalog (`amazon_asin_sqp_list` and `amazon_asin_sqp_set` when the connector offers them, otherwise ASIN Management).
- `amazon_brand_analytics_sqp` is per profile and per ASIN. `amazon_brand_analytics_search_terms` is market-wide across the user's accounts.

## Steps
1. **SQP for the user's ASINs (shares are percent numbers; group rows by query, one line per query):** `amazon_brand_analytics_sqp`, `order_by=search_query_volume`, `limit=200`, optionally `asin`.
2. For each query compute or read: search volume, the ASIN's impression share, click share, purchase share, and its click → purchase rate vs the market's.
3. **Ads coverage:** check whether each query is already targeted — `amazon_ads_db_search_term_performance` with `query_contains` (does it get ad traffic?) and `amazon_ads_db_keyword_performance` with `keyword_text_contains` (is it a keyword?).
4. Classify (defaults — change here):

| Type | Rule | Action |
|---|---|---|
| Untapped | Volume in top 30% of the list, relevant, no keyword and little ad traffic | Add exact keyword (via `advraja-grow-sales` placement rules) |
| Under-shared | Impression share < 5% but purchase rate ≥ market | Raise bid / Top of Search on the existing keyword |
| Leaky | Click share OK but purchase share far below | Not an ads problem — listing, price or reviews for that query |
| Strong | Purchase share > click share | Protect: keep bids, consider brand defence |

5. Optional market view: `amazon_brand_analytics_search_terms` with `search_term_contains` for the main product word — who the top clicked ASINs are (competitor ideas for `competitor-targeting`).

## Share-gap view (search share versus ad coverage)
Run this when the user asks "market mein mera share kitna hai" or wants the biggest missed searches.
1. Take the SQP rows above. For each high-volume query compute the share gap: the query's volume × the market's purchase rate × (1 − the user's purchase share), as a rough count of orders the market gives to others. Say it is an estimate.
2. Check ad coverage: does the user already advertise on that query (`amazon_ads_db_search_term_performance` with `query_contains`, and keywords in `amazon_ads_db_keyword_performance`)? Mark ➕ not advertised, 🔺 advertised but low impression share (raise bid or Top of Search within the cooldown rules), 👀 leaky (not an ads problem).
3. Rank by the share gap and show the top 8. Each row names the product that should get the ad. Then hand ➕ rows to `launch-campaign` or `advraja-grow-sales` (new exact keyword at a bid at or below break-even CPC) and 🔺 rows to `advraja-fix-bids`.
4. If Brand Analytics data is not synced yet, say so plainly and stop; never invent shares.

## Output

Headline: "N high-volume searches mil gaye jahan aap ya toh ad nahi chala rahe ya share bahut kam hai."

| # | Search query | Volume | Product | Impr. share | Purchase share | Ad pe hai? | Action |

Type goes into the Action badge: ➕ Untapped, 🔺 Under-shared, 👀 Leaky (listing issue), 🛡️ Strong.

Then 3–5 concrete next steps (which keywords to add, which bids to raise). Hand the chosen items to `advraja-grow-sales`, `advraja-fix-bids` or `placement-optimizer` for exact changes and approval. This skill itself changes nothing.
