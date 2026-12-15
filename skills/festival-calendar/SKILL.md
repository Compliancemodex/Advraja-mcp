---
name: festival-calendar
description: Plan the next 90 days of Amazon Ads around Indian festivals and shopping events through Advraja — which products to push, when to raise budgets and bids, when to bring them back — using the account's own last-year pattern where it exists, then hand the plan to sale-season-prep. Use when the user asks about festivals, Diwali, Dhanteras, Raksha Bandhan, Valentine's, wedding season, gifting season, "tyohaar ki planning", or "agle 3 mahine ka plan".
---

# Festival calendar

Follow `advraja-core` for setup, defaults, safety limits, approval and reply style.

**Language.** Every quoted sample line, button label and message in this skill is an example of tone and is often Hinglish. Write the same idea in the language of the user's latest typed message and follow `advraja-core` 6n: an English user gets no Hindi or Hinglish words at all.

## Steps
1. Look up the dates with **two separate searches**: (a) Amazon India's announced sale events, (b) Indian festival dates (Hindu, regional and gifting days) for the coming months. Festival and sale dates change every year; never write them from memory. A search can return last year's dates. If this year's event is not announced yet, say "abhi announce nahi hua, andaza [month]" and use the 🟨 chip. Tell the user where each date came from.
2. Pick only the events that fit the user's products. Judge from product names in `amazon_ads_db_advertised_product_performance` and the categories they sit in (gifting, home, jewellery, puja, fashion, and so on). Do not list all festivals.
3. Use the account's own history if the data goes back far enough: for each event window, compare daily sales and ACoS with the normal weeks around it. Say how many days of history you have; with less than a year, say "pichhle saal ka data nahi, isliye ye andaza hai".
4. For each chosen event build a short plan card: lead-in start (usually 7 to 10 days before), peak days, wind-down, products to push (best ACoS and in stock), budget and bid change (use the user's own sale-day pattern; otherwise cautious +20% to +30%), and the date to bring everything back. Respect cooldowns: a budget or bid change locks for 7 days, so plan around that and show "🔒" dates.
5. Show the 90-day plan on one line per event, then ask which event to build in detail.

## Output
Headline: "Agle 90 din mein N events aapke products ke liye kaam ke hain." Table: event | dates (and source) | products | lead-in start | suggested lift | chip (🟢 history supports it, 🟨 estimate). Popup: ⭐ the nearest event · another event · 📅 Put reminders in scheduled tasks · 🚪 Exit / kuch aur. Building the plan hands over to `sale-season-prep` (lead-in, during, roll-back). After the user answers, run the loop in `advraja-core` 6h: do exactly what the button means, show the result card, then keep going in the same topic.

## Never
State a festival or sale date without a source, promise a sales lift, or change anything from this skill; changes go through `sale-season-prep` with approval.
