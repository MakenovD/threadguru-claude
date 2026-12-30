---
name: threads-reply-to-comments
description: Handle comments under the user's own Threads posts with ThreadGuru when they ask to answer comments, reply to their audience, catch up on replies, or hide spam and rude comments. Drafts replies, and sends replies or hides comments only after approval.
---

# Answer and moderate comments

1. Call `list_comments` with `status: "new"` (limit 20), newest first.
2. Sort the comments into: questions, praise, disagreement, spam or abuse.
3. Draft a short reply to each real comment in the user's voice and language: answer the question, thank the person by what they actually said, and when it fits end with a light question that keeps the thread going. Replies can't contain links, hashtags or more than one @mention, and are up to 480 characters.
4. Show the list: comment, proposed reply, and "hide?" for spam or abuse.
5. Only after the user says which ones to send, call `reply_to_comment` for each, and `hide_comment` for the ones they want hidden. Replies are public on Threads.
6. Only the user's own posts are in scope. Never comment under other people's posts.
7. If there are many comments every day, offer auto-replies. Say that ThreadGuru's AI then writes and sends replies without showing them first, and turn them on only after a clear yes (`update_account_settings` with `auto_reply: true` and `max_replies_per_post`).
