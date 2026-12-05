---
name: promo-burst
description: Plan a short run of posts in The Portal around one date or offer, such as a holiday, a sale, an event, a launch or an opening, building up to it and following up after. Use when someone has something coming up they want to promote.
---

# Promote a date or offer with The Portal

A promotion works best as a short sequence, not one post: tease it, give the details, remind, then thank people.

## 1. Get the facts right

Ask for (or confirm) the exact details before writing anything: what it is, the date and time, the offer and its terms, where, and how people take part. Use only what the person or the brand profile states. Never invent a discount, price, deadline or prize.

Call `get_overview` for the brand voice, avoid list and accounts, and `list_posts` for the days around the date so the sequence doesn't clash with posts already scheduled.

## 2. Plan the sequence

Default plan (adjust to how far away the date is):

| When | Post |
| --- | --- |
| 7–10 days before | Teaser: something is coming, save the date |
| 3–5 days before | The full details: what, when, where, the offer |
| 1 day before | Reminder with the call to action |
| Day of | "Today's the day" with one strong photo |
| 1–2 days after | Thank you, a photo from the day, what's next |

For a holiday with no offer, use just the day-before and day-of posts.

## 3. Write and save

- One clear message per post, in the brand's voice; every post repeats the date.
- Give each post a photo from `list_media` (check it with `view_media`); Instagram needs one.
- Add an X version under 280 characters when the brand posts to X.
- Save the whole sequence with `create_draft_posts` at sensible local times.

Then show the sequence as a short table and tell the person to approve the drafts in The Portal → Posts or Calendar (if any came back "scheduled" because auto-approve is on, say they will go out on their own). Offer a reel for the day-of post with the make-reel skill.
