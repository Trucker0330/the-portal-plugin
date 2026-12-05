---
name: plan-week
description: Plan and draft a week (or any stretch) of social media posts for a business in The Portal, in the brand's own voice, spread across its connected accounts. Use when someone asks to plan their posts, fill their calendar, or write next week's content.
---

# Plan a week of posts in The Portal

The goal is a balanced, on-brand week of posts saved as drafts the owner can approve in one sitting. Drafts don't publish until the owner approves them. If the brand has auto-approve turned on (Studio → Settings), posts you create are scheduled straight away: the result shows status "scheduled". Check before saving, and tell the owner which posts will go out on their own.

## 1. Learn the business first

1. Call `get_overview`. Note for the brand you're working on:
   - its **brand profile**: what they do, who they talk to, voice, call to action, hashtags and the **avoid** list;
   - its **connected accounts** and each account's rules (character limit, whether it needs a photo or video, how many photos);
   - the customer's **time zone**.
2. If the person runs more than one brand and didn't say which, ask which business. Never mix brands in one post.
3. If the brand profile is empty, ask 3 quick questions before writing: what they sell or do, who their customers are, and how they like to sound. Offer to save the answers with `save_brand_profile`.

## 2. See what's already planned

Call `list_posts` for the brand and look at the next 14 days and the last 14 days:
- don't double-book a day that already has a post at a similar time;
- don't repeat a topic or offer that went out recently;
- if `get_queue` shows Auto-Queue is on, leave its posting times free.

## 3. Plan the mix

Unless the person asks otherwise, plan 5 posts for 7 days, one per day at most, and mix these kinds:

| Kind | Share | Example |
| --- | --- | --- |
| Show the work | 2 | a finished job, a product, before and after |
| Helpful tip | 1 | something only someone in their trade would know |
| Question or poll | 1 | "Which would you pick?" |
| Offer or call to action | 1 | their call to action from the brand profile |

Check `get_growth_stats` if it's available: if one kind of post or one platform clearly does better, lean that way and say why.

Pick times that suit the audience (for most local businesses: weekday mornings 8–10 and evenings 6–8 in the customer's time zone). Give times as plain local times like `2026-12-08T09:00`.

## 4. Write each post

- Write in the brand's voice. Short sentences, specific details, no corporate filler.
- Follow the **avoid** list exactly. Never invent prices, specs, results, reviews or offers the brand profile doesn't state.
- End with the brand's call to action when it fits.
- Use 3–6 of the brand's own hashtags on Instagram; fewer or none elsewhere.
- Stay under each account's character limit. When the brand posts to X, add an X version under 280 characters in `text_by_platform`.
- Instagram (and Pinterest) need a photo or video. Call `list_media`, look at likely photos with `view_media`, and attach ones that match the post. If nothing fits, leave Instagram out of that post and say so rather than attaching an unrelated photo.

## 5. Save as drafts

Create the posts with `create_draft_posts` (one call for the whole set), each with its accounts, time and photos.

## 6. Hand it back

Show a short table: day and time, accounts, first line of each post. Then tell the person to open The Portal → Posts or Calendar and tap **Approve** on the ones they like; a draft they don't approve never goes out. If any came back "scheduled" (auto-approve is on), say so: those go out at their time unless the owner edits or cancels them. Offer to change any post.
