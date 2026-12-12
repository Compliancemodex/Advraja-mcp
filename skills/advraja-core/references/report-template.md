# Report page layout

Use this layout when you build a report page. Fill every part with real numbers. Never publish sample rows or empty placeholders.

## Page order
1. **Title:** the account name and "Amazon Ads report".
2. **Subtitle:** the period, the target ACoS, the date the data runs till, and the line "recent days are provisional".
3. **Summary strip (stays visible while scrolling):** five boxes: Spend, Ad sales, ACoS, Orders, and Money at stake per month. The ACoS box carries a status chip.
4. **Headline:** one line with the money number. Red-tinted background if the news is bad, green-tinted if good.
5. **Topic blocks:** one block per topic, only for topics that apply.
6. **Footer:** "Advraja. Numbers come from synced Amazon reports (about 4 hours behind). Nothing in this report has been changed on your account."

## Topic blocks
Each block has a coloured header bar (white bold text) with the topic name on the left and the row count with rupees per month on the right, then a table with a pale tint of the same colour on its header row.

| Topic | Header colour | Table header tint |
|---|---|---|
| Wasted spend | #C62828 | #FDECEA |
| Growth | #2E7D32 | #E8F5E9 |
| Bids | #1565C0 | #E3F2FD |
| Budget | #EF6C00 | #FFF8E1 |
| Placements | #6A1B9A | #F3E5F5 |
| Products | #00838F | #E0F7FA |
| Search opportunity | #283593 | #E8EAF6 |
| Structure | #37474F | #ECEFF1 |

## Table rules
- At most 8 columns and 15 rows per block. Add a bold total row where the numbers add up.
- Usual columns: number, product (last 4 characters of the ASIN), search term or keyword, spend, orders, ACoS, action, saving per month.
- Numbers are right-aligned. Text columns do not wrap, except the term column, which shows the maths in small grey text under the term (AOV x CVR x ACoS = break-even in rupees).
- ACoS is shown as a rounded chip: green at or under target, amber slightly over, red clearly over, grey when there is no data.
- Action is a bordered chip with an emoji (for example a stop sign for a negative). A locked item shows a small grey line with the date the lock ends.
- Under the table, one grey line saying what was left alone and why.

## Look
Light and dark friendly: white page with dark text by day, dark grey page with light text at night. Rounded corners, thin grey lines, system font, 15 px body text, content centred in a column about 1040 px wide. Tables scroll sideways on a phone.
