# Advraja for Claude

Advraja gives Claude 30 ready-made skills for Amazon Sponsored Products ads: audits, wasted-spend cleanup, bid fixes, search-term harvesting, budget and placement checks, campaign launch help, standing rules, hour-of-day schedules (dayparting), anomaly alerts and weekly reviews.

## What you get

- Skills: step-by-step workflows such as full-audit, advraja-fix-bids, advraja-cut-waste, exact-graduation, lock-calendar and anomaly-alert. Begin with getting-started, which greets you, picks your account and shows a menu of common tasks. Not sure how to ask? advraja-prompt-builder turns a rough request into a clear prompt.
- Connector: the Advraja connector, which lets Claude read your campaign reports and change the Amazon Ads profile you have linked.

## How to use it

Setup has two parts: add the Advraja plugin, and connect the Advraja connector when Claude asks you to. Then link your Amazon Ads profile in Advraja when asked, then ask Claude in plain words, for example "Audit my campaigns" or "Which bids should I fix?"

## This product spends your money

Advraja can change live ads on your Amazon account. That includes creating campaigns, setting daily budgets, raising budgets, bids and placements, adding keywords and switching campaigns on. These changes can increase your ad spend.

- Every list of changes is shown first, with the most each spend increase can add (for example the daily budget of a new campaign and its total over the test period), and it is carried out only after you press the button for that list. The yes covers only that list.
- All spend added in one chat is limited to 30 percent of your account's current total daily budget. Going above it needs a separate yes with a number you choose.
- Bid, budget, placement and strategy changes have waiting periods, and a change in them may not be reversible until the period ends. Archiving cannot be undone. Pausing, switching on and negatives can be reversed at any time.
- Standing rules (the advraja-rules skill) start as "check and ask me": a daily read-only check proposes changes and waits for your yes. An optional auto-apply setting, off by default, can be switched on per rule and switched off any time. It can only reduce spend (lower a budget, pause), within limits you confirm: per change, per run and per week. It never raises spend or creates anything by itself.
- Day Parting schedules (the dayparting skill) are run by Advraja at the hours you set, every week, until you pause them. Any schedule that raises a budget or bid shows the most it can add per day before you switch it on. Pausing or deleting a schedule while it is in effect restores the original values only when the skill asks Advraja to revert them, which it does.
- The questions above are asked by the skills' instructions to Claude. The connector itself applies any change that Claude sends it, so use it only with skills you trust. What the connector enforces on its own: the waiting periods, a confirmation for "up and down" bidding, no deletes, and Amazon's own limits.

## Safety

Skills read data until you confirm a list of changes. Sponsored Brands and Sponsored Display are not supported yet. Your reports are read through the Advraja connector under its privacy policy.

**Reports:** the full-audit skill can turn a finished audit into a PDF you can download or send to a client. It uses only the audit already shown in the chat and does not pull new data or change any ads.
