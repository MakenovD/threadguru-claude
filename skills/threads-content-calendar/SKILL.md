---
name: threads-content-calendar
description: Plan and fill a Threads content calendar with ThreadGuru when the user asks to plan their week or the next two weeks, make a posting schedule, batch-write posts, or "post twice a day for 14 days". Fills empty slots with drafts and schedules them only after approval. ThreadGuru's AI, an OpenAI model run through OpenRouter, writes the drafts.
---

# Threads content calendar

1. Call `list_accounts` for posting slots, daily cap and language. Call `list_queue` (status `all`) to see what is already planned.
2. Call `get_analytics` (`days: 30`) for the best weekday and hour.
3. Agree on the plan: how many days (default 7) and posts per day (default 1, the user may want 2 or 3). Use the account's slots; if there are none, propose the best hours from analytics.
4. Count the empty slots. Call `generate_drafts` in batches of up to 5 until they are covered, mixing topics: use the user's themes if given, otherwise the account's rubrics.
5. Show the whole calendar as a list: day, time, first line of each post, post id. Point out repeats and replace weak ones.
6. Only after the user approves, give each draft its time with `update_post` (`scheduled_at` in the workspace time zone). Never publish now unless asked.
7. Offer to save the slots for the future with `update_account_settings` (`posting_slots`, `max_posts_per_day`) so the autopilot keeps going after the plan ends.
