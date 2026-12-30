---
name: threads-autopilot-setup
description: Set up or change Threads autopilot in ThreadGuru when the user asks to automate their Threads, post every day without writing, set their voice or persona, topics, posting times, approval before publishing, auto-replies, or to pause posting. ThreadGuru's AI, run through OpenRouter, writes autopilot posts (OpenAI model) and auto-replies (Anthropic model).
---

# Set up Threads autopilot

1. Call `list_accounts` and show the current setup in plain words: mode, language, slots, daily cap, rubrics, persona, approval, auto-replies.
2. Ask only what is missing, one short question at a time:
   - who they are and who they write for (becomes `persona`, up to 4000 characters);
   - 3 to 7 recurring topics (`rubrics`);
   - how many posts a day (1 to 3 is a good start) and when (`posting_slots`; offer the best hours from `get_analytics`);
   - whether to see AI posts before they go out (`drafts_need_approval`, recommended for the first week);
   - tone (`list_characters`, then `post_character`).
3. Say plainly what will happen without another question: with autopilot on and approval off, AI posts are published on Threads by themselves; with auto-replies on, AI replies are sent by themselves. Show the final settings and save them with `update_account_settings` only after the user says yes. Set `mode: "autopilot"` and `ai_writes_when_queue_empty: true` so posts keep coming.
4. Offer a test: `generate_drafts` (count 2) so the user sees the voice before the first slot.
5. To stop, set `mode: "paused"`; to keep answering comments only, `mode: "reply_only"`.
