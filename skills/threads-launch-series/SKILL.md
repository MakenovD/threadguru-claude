---
name: threads-launch-series
description: Plan a series of Threads posts with ThreadGuru when the user wants to announce or promote a launch, product, event, sale, course, webinar or opening. Builds a short countdown series as drafts and schedules it after approval.
---

# Launch series on Threads

1. Ask for the essentials if missing: what is launching, the date, who it is for, the one action people should take.
2. Call `list_accounts` for language and voice, and `get_analytics` (`days: 30`) for the best hour.
3. Draft 5 to 7 posts that build up to the date, each up to 500 characters, each with a different angle:
   - the problem or the story behind it;
   - a behind-the-scenes moment;
   - a question to the audience about the problem;
   - proof: a real result, number or reaction the user gave you, never an invented one;
   - the announcement;
   - a reminder or last call;
   - a thank-you and first results after the launch.
   Keep the call to action in at most two of them; the rest should be worth reading on their own.
4. Save them with `create_post` (`as_draft: true`) and show the plan: date, time, first line, id.
5. After the user approves, schedule each one with `update_post` (`scheduled_at`). Nothing goes public without their yes.
