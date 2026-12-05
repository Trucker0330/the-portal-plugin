# The Portal for Claude

[The Portal](https://theportalconnect.com) is a social media scheduler for small businesses: write a post once and it goes out to Facebook, Instagram, X, Threads, Bluesky, Telegram, Discord, Mastodon and more, from one calendar. This plugin connects Claude to your Portal account and teaches it how to do the everyday social media jobs a busy owner doesn't have time for.

**Every post Claude writes is saved as a draft. Nothing is published until you tap Approve in The Portal.**

## What you can ask

| Skill | Ask something like |
| --- | --- |
| `plan-week` | "Plan next week's posts for my bakery." |
| `fill-post-bank` | "Fill my Post Bank so Auto-Queue keeps posting." |
| `growth-report` | "How did my pages do this month?" |
| `answer-comments` | "Catch me up on my comments." |
| `make-reel` | "Make a reel from my latest job photos." |
| `promo-burst` | "Promote our grand opening on Saturday the 12th." |

You can also type `/` in Claude and pick a skill by name.

## Setup

1. Create a Portal account at [theportalconnect.com](https://theportalconnect.com) and connect your social accounts there.
2. Add this plugin in Claude (Customize → Plugins).
3. When Claude first uses The Portal, it asks you to sign in to your Portal account and allow access. You can disconnect at any time from Claude's connector settings or in The Portal → Settings → Connect your AI.

Fill in your brand profile in The Portal (what you do, who your customers are, your voice, your call to action, and anything to avoid). Claude follows it on every post.

## What this plugin contains and sends

- **Skills:** six instruction files (the `skills` folder). They contain no code and run nothing on your computer.
- **Connector:** one remote MCP connector, `https://theportalconnect.com/mcp`, run by EchoLink Solutions LLC. Through it, and only after you sign in and allow access, Claude can read your Portal account (brands, brand profiles, connected accounts, posts, library, growth numbers, comments) and save drafts, Post Bank posts, suggested replies and Studio videos to it. The connector never receives your social media passwords.
- Nothing else: no hooks, no scripts, no other servers or tracking.

Data handling is described in The Portal's [privacy policy](https://theportalconnect.com/privacy.html) and [terms](https://theportalconnect.com/terms.html).

## Plans

The Portal is free (full Pro) until Jan 1, 2027. Then Basic $9.99/month or Pro $29.99/month; sign-ups after Jan 1, 2027 get a 7-day free trial. Some skills use Pro or add-on features (the Studio for reels, Post Bank repeats); Claude tells you when something isn't on your plan.

## Support

Help: [theportalconnect.com/help.html](https://theportalconnect.com/help.html) · Email: EchoLinkSolutionsllc@outlook.com

Made by EchoLink Solutions LLC.
