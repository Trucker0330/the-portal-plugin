# The Portal for Claude

[The Portal](https://theportalconnect.com) is a social media scheduler for small businesses: write a post once and it goes out to Facebook, Instagram, X, Threads, Bluesky, Telegram, Discord, Mastodon and more, from one calendar. This plugin connects Claude to your Portal account and teaches it how to do the everyday social media jobs a busy owner doesn't have time for.

**Posts Claude creates are saved as drafts, and drafts are not published until you tap Approve in The Portal.** Two settings in The Portal, both off unless you switch them on, change that:

- **Auto-approve Claude's posts and videos** (Studio → Settings, per business, needs the marketing add-on): posts and videos Claude creates for that business are scheduled to go out without waiting for your approval. Posts Claude edits still go back to draft.
- **Automatic replies** (Replies, per business): suggested replies to comments that aren't flagged for you are sent a few minutes later without you pressing Send.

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
- **Connector:** one remote MCP connector, `https://theportalconnect.com/mcp`, run by EchoLink Solutions LLC. It works only after you sign in to your Portal account and allow access, and you can disconnect it at any time.
- Nothing else in the plugin itself: no hooks, no scripts, no other servers.

The Portal publishes to the social accounts you connect (Facebook, Instagram, X and others), so posts that go out, and replies that are sent, are public on those platforms. The Portal also counts clicks on links in your posts and, if you add its site code to your website, visits to your website; Claude can read those totals.

### What Claude can do in your Portal account through the connector

**Read:** your businesses (brands) and brand profiles, the names of your connected social accounts and their posting rules, your posts and calendar, your photo and video library, growth numbers (followers, link clicks, website visits), your Auto-Queue and Post Bank, comments waiting for a reply on your Facebook and Instagram posts (including the commenter's display name), and, if you have the Ads add-on, ad and post results.

**Write:**

- create posts (drafts, unless you turned on auto-approve for that business);
- edit a draft or upcoming post (any edit sends it back to draft for your approval);
- delete a draft or cancel an upcoming post;
- save or update a brand profile;
- add photos or videos to your library from a web link;
- add posts to the Post Bank (they wait for your approval);
- save suggested replies to comments (they wait for you to press Send, unless you turned on automatic replies);
- make short photo videos with background music from The Portal's own music library (drafts, unless you turned on auto-approve for that business);
- if you have the Ads add-on: suggest an ad plan (it waits for your approval) and pause a running ad.

**Never:** read or receive your social media passwords, publish a draft you haven't approved (apart from the two settings above), launch ads or change ad budgets, or move money.

Data handling is described in The Portal's [privacy policy](https://theportalconnect.com/privacy.html) and [terms](https://theportalconnect.com/terms.html).

## Plans

The Portal is free (full Pro) until Jan 1, 2027. Then Basic $9.99/month or Pro $29.99/month; sign-ups after Jan 1, 2027 get a 7-day free trial. Some skills use Pro or add-on features (the Studio for reels, Post Bank repeats); Claude tells you when something isn't on your plan.

## Support

Help: [theportalconnect.com/help.html](https://theportalconnect.com/help.html) · Email: EchoLinkSolutionsllc@outlook.com

Made by EchoLink Solutions LLC.
