---
name: fill-post-bank
description: Write evergreen posts into a business's Post Bank in The Portal so its Auto-Queue keeps posting on its own. Use when someone wants their Auto-Queue or Post Bank filled, or wants posts that can repeat.
---

# Fill the Post Bank for Auto-Queue

The Post Bank holds evergreen posts. Auto-Queue drops them into the brand's posting times, in turn, after the owner approves each one. Good bank posts stay true for months.

## 1. Check the brand and the queue

1. Call `get_overview` for the brand profile (voice, call to action, hashtags, avoid list), the connected accounts and their limits.
2. Call `get_queue`. Note whether the queue is on, its posting times, how many bank posts it holds, how many are still waiting for approval, and when it runs out.
3. Read the bank's existing posts so you don't repeat them.

## 2. Write posts that last

Default to 10 posts unless asked. Mix the kinds and set `kind` on each:

- `tip`: practical advice from their trade (3–4 posts)
- `question`: an easy question for followers (2)
- `behind`: behind the scenes, the people, how the work gets done (1–2)
- `promo`: their standing offer or call to action, from the brand profile only (1–2)
- `review`: only if the person gives you a real customer quote; never invent one

Rules:
- No dates, seasons, holidays, limited-time deals or prices unless the brand profile states them as permanent.
- Write in the brand's voice and follow the avoid list exactly.
- When the brand posts to X, give `x_text` under 280 characters.
- Set `reuse: true` for posts that can safely repeat, with `reuse_every_days` of 45–90. (Reuse and extra wordings are Pro features; if the tool says the plan doesn't allow them, save without them.)
- Optionally give up to 2 `other_wordings` so repeats don't read the same.
- Attach photos only when you've checked them with `view_media` and they match the post.

## 3. Save and explain

Save with `add_to_post_bank` (up to 10 per call). Then tell the person:
- each post waits for them to tap **Approve** in The Portal → Auto-Queue;
- if the queue is off or has no posting times, they need to add times and switch it on there (suggest 2–3 times a week that don't clash with posts they already schedule by hand).
