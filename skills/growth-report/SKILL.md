---
name: growth-report
description: Give a plain-language report on how a business's social media is growing in The Portal (followers, link clicks, website visits, best posts) and what to do next. Use when someone asks how their posts or pages are doing, for a weekly or monthly report, or what's working.
---

# Growth report from The Portal

A short report a busy owner can read in a minute: what changed, what worked, and 2–3 things to do next.

## 1. Gather the numbers

1. Call `get_overview` to pick the brand and see its accounts.
2. Call `get_growth_stats` for the period asked (default 30 days; use 7 for "this week"). It returns followers per account with changes, clicks from links in posts (by platform and top posts), website visits if the tracking line is installed, and posts sent.
3. Call `list_posts` for the same period to see what went out and anything that failed.
4. If the brand has the Ads add-on and asks about ads, also call `get_post_performance` and `get_ad_results`.

Only report numbers the tools return. If a platform reports no follower count, say so; don't estimate. If website visits aren't installed, say that one line in The Portal → Growth turns them on.

## 2. Write the report

Use this shape:

**Headline:** one sentence with the most important number and its direction (for example "Instagram grew 18% this month; Facebook stayed flat.").

**Numbers:** a small table: account, followers now, change. Then clicks and website visits in a line each.

**What worked:** the top 1–3 posts by clicks, with their first line and why they likely worked (photo of real work, a question, a clear offer).

**What to fix:** failed posts and their reason, accounts that need reconnecting, platforms with no posts this period.

**Next steps:** 2–3 specific actions, such as "post 2 more before-and-after photos next week" or "add the website line to see visits". Offer to draft the posts with the plan-week skill.

Keep it under 250 words. No jargon.
