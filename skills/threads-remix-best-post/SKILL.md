---
name: threads-remix-best-post
description: Reuse what already worked on Threads with ThreadGuru when the user asks to repost, recycle or remix their best post, write more posts like a top post, or double down on a winner. Explains why the post worked and writes new drafts on the same idea, with Claude or with ThreadGuru's AI, an OpenAI model run through OpenRouter. Schedules or publishes only after approval.
---

# Remix the best post

1. Call `list_published_posts` with `days: 30` (or 90 for small accounts), `sort: "views"`, `limit: 5`. Pick the post with the most views; if replies tell a different story, mention it.
2. Explain in two sentences why it worked: the first line, the emotion, the format, the timing.
3. Write 2 new posts on the same idea with a different first line and a different format (story, list, question, hot take). Don't copy its phrases. Save them with `create_post` (`as_draft: true`) or call `generate_drafts` with the idea as `topic`.
4. Show the drafts with ids and suggest a time 4 to 14 days after the original, at the account's best hour from `get_analytics`.
5. Schedule (`update_post` with `scheduled_at`) or publish (`publish_post`) only after the user confirms.
