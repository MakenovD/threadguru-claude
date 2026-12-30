---
name: threads-viral-drafts
description: Write Threads posts in the user's own voice with ThreadGuru when they ask for post ideas, drafts, a viral or engaging Threads post, a post about a topic, or "what should I post today". ThreadGuru's AI, an OpenAI model run through OpenRouter, writes the drafts. Edits, schedules or publishes them only after approval.
---

# Scroll-stopping Threads drafts

1. Call `list_accounts` to get the account, its content language and character. Ask which account only if there are several.
2. If the user gave a topic, use it. If not, leave `topic` empty so ThreadGuru uses the account's next rubric.
3. Call `generate_drafts` with `count: 3` (the user may ask for up to 5). If the user asks for a specific tone, call `list_characters` and pass the matching `character`.
4. Show the drafts side by side with their ids. For each one, name the hook in a few words (story, hot take, question, list, confession).
5. Offer next steps, and do them only after the user says so:
   - edit a draft (`update_post` with new `text`, up to 500 characters);
   - put it in the queue (`update_post` with `status: "queued"`) or schedule it (`update_post` with `scheduled_at`);
   - publish now (`publish_post`; it becomes public on Threads at once, so confirm first).
6. Threads posts are up to 500 characters. A strong first line works on its own without context: a number, a confession, a contrarian claim, a quote, or the reader's pain.
