---
name: threads-growth-audit
description: Audit a Threads account with ThreadGuru when the user asks why their Threads isn't growing, how their account is doing, what works or doesn't, or for a performance review of the last weeks. Gives numbers, best and weakest posts, best posting times, 3 fixes and, if wanted, drafts that apply them. ThreadGuru's AI, an OpenAI model run through OpenRouter, writes the drafts.
---

# Threads growth audit

1. Call `list_accounts`. If there is more than one account, ask which one (or audit all).
2. Call `get_analytics` with `days: 30` (or the period the user names).
3. Call `list_published_posts` twice for the same period: `sort: "views"` (limit 5) and `sort: "engagement"` (limit 10), so you can name the 3 best and the 3 weakest posts.
4. Report in the user's language, short and plain:
   - views, replies, likes, engagement rate and follower change, plus how steadily the account posts and answers comments;
   - what the best posts have in common (first line, length, format, topic, time) and what the weak ones lack;
   - the best weekday and hour to post.
5. Give exactly 3 concrete fixes, each one sentence ("Start with a number or a confession in the first line", "Post at 19:00 instead of 09:00", "Ask one question at the end").
6. Offer to call `generate_drafts` (count 3) on the account's strongest topic so the drafts apply those fixes. Drafts are saved only as drafts. Never publish or schedule without the user's explicit yes.
7. If the account posts less than 3 times a week, suggest the `threads-content-calendar` plan or turning on autopilot slots.
