# Undo recipe and partial failures (from advraja-core 6e)

**2b. Undo recipe (what "undo" means for each action).**
| Action | Undo | Limit |
|---|---|---|
| Pause (campaign, ad group, ad, keyword, target) | set back to ENABLED | none |
| Negative keyword or target added | remove that negative | none |
| Negative removed | add it again | none |
| Bid change | apply the old bid | cooldown (7 days and 25 new clicks) may block it |
| Budget change | apply the old budget | 7-day cooldown |
| Placement or strategy change | apply the old values | 14-day cooldown |
| New campaign, ad group, keyword or ad | pause it (Amazon does not delete) | none |
| Archive | cannot be undone | say so before applying |
Show the recipe for the actual batch in the result card, with the old values.


**2c. Partly done or failed writes.** After any batch, count each item as done, failed or skipped. Show ✅ / ❌ per item with the plain reason (cooldown, policy, wrong profile, Amazon error). Use 🟩 when all done, 🟨 when some are not done, 🟥 when none. For failed items offer: try again, leave it, or choose another way. Never say "done" for a batch that is 🟨, and never retry a failed bulk call blindly: retry only the failed items, once.

