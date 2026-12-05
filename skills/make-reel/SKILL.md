---
name: make-reel
description: Make a short vertical video (Reel/TikTok style) for a business in The Portal Studio from the business's own library photos, with on-screen text and background music, scheduled as a draft post. Use when someone asks for a reel, a short video or a TikTok from their photos.
---

# Make a reel with The Portal Studio

The Studio turns the business's own photos into a short vertical slideshow video with big on-screen text and background music, then saves it as a draft post. Studio comes with The Portal's marketing add-on; if the video tools aren't available, say so and offer to plan photo posts instead.

## 1. Pick the story

1. Call `get_overview` for the brand profile (voice, call to action, avoid list) and the accounts that take video.
2. Call `list_videos` to see recent videos so you don't repeat a topic, and to check nothing is stuck.
3. Agree on one idea per reel: one tip, one finished job, one product, or one offer from the brand profile.

## 2. Choose photos

Call `list_media`, then look at the best candidates with `view_media`. Pick up to 4 photos that clearly show the idea, bright and in focus, in this order: hook, tip, punch line, closing. Never use photos of a different business. (If you pass none, the Studio picks from the brand's photos.)

## 3. Write the words

Use `kind: "tip"`, a ~20-second animated video:
- `hook`: the scroll-stopping first line (3–7 words)
- `label`: a short tag such as "Shop tip" or "Before & after"
- `heading`: the idea in one line
- `points`: up to 3 short points (under 60 characters each)
- `punch`: a two-part punch line
- `app_line` and `highlights` (optional): one line about the business and up to 2 short highlights
- `cta`: the button text on the last screen, from the brand's call to action
- `caption`: the post text that goes with the video, with 3–6 of the brand's hashtags

Follow the avoid list. No invented prices, specs or results.

## 4. Make it

Call `make_video` with `kind: "tip"`, the words above, `media_ids`, and `scheduled_at` (a plain local time like `2026-12-09T19:30`). Every reel gets background music automatically. Videos take about 1–5 minutes; check progress with `list_videos`.

If a video fails, read its error in `list_videos`. When a finished video needs remaking and its post hasn't gone out, use `remake_video`; a failed one is retried with **Try again** in The Portal → Studio.

## 5. Hand it back

`list_videos` shows whether video posts auto-approve. If not, tell the person the reel is a draft: they can watch it and tap **Approve** in The Portal → Posts or Calendar. If auto-approve is on, tell them it is scheduled and will go out on its own unless they edit or cancel it. Mention the posting time and accounts.
