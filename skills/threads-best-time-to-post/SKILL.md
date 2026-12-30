---
name: threads-best-time-to-post
description: Find when to post on Threads with ThreadGuru when the user asks for their best time or day to post, when their audience is online, or how often to post, and optionally set those times as their posting schedule.
---

# Best time to post

1. Call `get_analytics` (`days: 30`; use 90 if the account has fewer than 15 posts in 30 days).
2. Report the best weekday and hour (workspace time zone) and the busiest days from daily views. Say how many posts the estimate is based on; with fewer than 10 posts, say it is a first guess.
3. Call `list_accounts` to compare with the current posting slots.
4. Suggest 1 to 3 daily slots built around the best hour (for example 08:30, 13:00, 19:00) and a daily cap that matches how much the user can write.
5. Only after the user agrees, save them with `update_account_settings` (`posting_slots`, `max_posts_per_day`).
6. Re-check in two weeks: the best hour moves as the account grows.
