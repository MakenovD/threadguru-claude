---
name: threads-repurpose-content
description: Turn existing material into Threads posts with ThreadGuru when the user pastes or shares notes, an article, a blog post, a newsletter, a video or podcast transcript, a LinkedIn or Instagram caption, or a long text and asks to make Threads posts out of it. Saves drafts, and schedules them only after approval.
---

# Repurpose content into Threads posts

1. Read the material the user gave. Pull out 3 to 7 standalone ideas: a fact or number, a mistake, a story, a contrarian point, a short how-to.
2. Call `list_accounts` for the account's language and voice; write in that language unless the user asks otherwise.
3. Turn each idea into one post of up to 500 characters, rewritten for Threads: a first line that works without context, short lines, no "in this article", no links in the first post, no hashtags.
4. If one idea needs more room, split it into a short chain: the first post as a hook, the rest as follow-ups the user can add as replies.
5. Save each post with `create_post` (`as_draft: true`) and show them with their ids.
6. Offer to spread them over the next days with `update_post` (`scheduled_at`) at the account's slots, only after the user approves. Keep the user's facts; don't invent numbers.
