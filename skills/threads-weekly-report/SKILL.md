---
name: threads-weekly-report
description: Write a Threads performance report with ThreadGuru when the user asks for a weekly or monthly report, a summary for a client, boss or team, or "how did my Threads do this week". Read-only.
---

# Threads performance report

1. Call `list_accounts`. For agencies with several accounts, make one section per account (or ask which ones).
2. Call `get_analytics` for the period (`days: 7` for weekly, `30` for monthly) and again with twice as many days. Every period ends today, so subtract the first totals from the second to get the period before it. Subtract counts only (posts, views, likes, replies) and leave out the change in engagement rate. If the result has a `note` that the plan shows fewer days, leave out the comparison and say why.
3. Call `list_published_posts` (`sort: "views"`, `limit: 3`) for the top posts and `list_comments` (`status: "all"`, `limit: 50`) for what people wrote. Comments with status `new` or `skipped` are not answered: name the ones that ask a real question.
4. Read the numbers correctly: totals cover posts published in the period, and views keep growing after it, so call them "views of this week's posts". The `replies` total counts other people at every depth, while `list_comments` shows only direct comments under a post. So when the period's `replies` are higher than its comments, say that some people may have answered inside the threads, name those posts with their links, and don't claim that everything is answered.
5. Write the report in the user's language, ready to paste into a message or email:
   - headline: followers and their change, views of the period's posts with up or down versus the previous period, engagement rate;
   - top 3 posts with their numbers and one line on why they worked;
   - what to do next week (2 or 3 points);
   - comments still waiting for an answer.
6. Don't change or publish anything. Offer `threads-content-calendar` to act on the next steps.
