# ThreadsGuru

Plan, write, schedule and publish Threads posts without leaving Claude. ThreadsGuru is the Claude plugin of [ThreadGuru](https://threadguru.ai), the service you sign in to. It connects Claude to your own Threads accounts through the official Threads API and adds 10 skills for the work creators and small businesses do every week.

## What you can ask

- "Why isn't my Threads growing?"
- "Plan my Threads for the next two weeks, two posts a day."
- "Turn these notes into Threads posts."
- "Which comments still need an answer? Draft the replies."

## Skills

| Skill | What it does |
| - | - |
| `threads-growth-audit` | Finds what works and what doesn't, and gives 3 fixes |
| `threads-viral-drafts` | Gets post drafts in your voice from ThreadGuru's AI |
| `threads-content-calendar` | Plans and fills a week or two of posts |
| `threads-repurpose-content` | Turns notes, articles and transcripts into posts |
| `threads-remix-best-post` | Writes new posts on the idea behind your best one |
| `threads-best-time-to-post` | Finds your best day and hour to post |
| `threads-reply-to-comments` | Drafts replies to comments under your posts, sends the ones you approve, and hides spam |
| `threads-autopilot-setup` | Sets your voice, topics, posting times and approval |
| `threads-weekly-report` | Writes a report you can send to a client or team |
| `threads-launch-series` | Plans a series of posts for a launch or an event |

## Who writes the text

Two different AIs can write for you here: ThreadGuru's and Claude itself.

- **ThreadGuru's AI is another AI model, not the Claude you are talking to.** When Claude uses the `generate_drafts` tool, ThreadGuru sends the request to a **GPT model made by OpenAI**, through **OpenRouter, Inc.**, a service that passes requests to AI models. That model writes the drafts. If it doesn't answer, a model from **Anthropic** writes them instead, also through OpenRouter.
- **What they receive:** the topic, your account's language, tone and persona, some of your earlier posts and their statistics.
- **Autopilot and auto-replies,** if you turn them on, work the same way. OpenAI's model writes the posts. Anthropic's model, through OpenRouter, writes the replies and receives the comment and your post.
- **Claude writes the rest:** posts it saves with `create_post`, edits, replies you approve one by one, plans and reports. ThreadGuru doesn't send these requests to another AI model to write. It does run saved posts through AI models at OpenRouter to avoid repeats and group topics.

## What it can do in your name

The plugin contains skill instructions and one remote MCP server, `https://mcp.threadguru.ai/mcp`, run by Flowsell, Inc. It runs no code on your computer. Claude sends that server only what a request needs, such as the text of a post, a reply or a setting. You sign in with OAuth, so the plugin never sees a password.

These server tools publish, send, delete or change something:

| Tool | What it does |
| - | - |
| `publish_post` | **Publishes** a post on your Threads account right away. Anyone can see it, and the plugin can't take it back: you delete it in Threads. |
| `create_post` | Saves a post as a draft, or adds it to the queue or schedule. A queued or scheduled post is later **published on its own**, without asking again. |
| `update_post` | Changes the text or time of an unpublished post, or moves it between drafts and the queue. |
| `delete_post` | **Deletes** a draft, queued, scheduled or failed post from ThreadGuru for good. It can't delete a post that is already on Threads. |
| `reply_to_comment` | **Sends** a public reply from your account to a comment under your own post. |
| `hide_comment` | **Hides** someone's comment under your own post on Threads, or shows it again. |
| `update_account_settings` | **Changes settings** of a connected account: autopilot on, reply-only or paused, posting times and daily limit, language, tone, persona, topics, approval of AI posts, and automatic replies. With autopilot on and approval off, AI posts are **published without you seeing them first**. With auto-replies on, AI replies are **sent without you seeing them first**. |
| `generate_drafts` | Has ThreadGuru's AI (see above) write 1 to 5 posts and saves them as drafts. It publishes nothing. |

These tools only read: `list_accounts`, `list_queue`, `list_published_posts`, `get_analytics`, `list_comments`, `list_characters`.

The skills tell Claude to ask you before it publishes, schedules, replies, hides a comment or changes settings. Claude also asks for permission to use a tool, unless you chose to always allow it.

The server has no tools that pay, change your plan, give someone access, follow accounts, read private messages or comment under other people's posts. You can revoke access at any time in ThreadGuru under **Settings > Connected apps**.

## Setup

1. Install the plugin and connect ThreadGuru when Claude asks. In the Claude apps, open the plugin's **Connectors** tab.
2. Sign in to ThreadGuru, or create an account with Google, email or Threads, and allow access.
3. Connect your Threads account. If you haven't yet, Claude gives you the link.

## If something doesn't work

- **Claude says no Threads account is connected:** open the link it gives you, connect Threads, then ask again.
- **A post didn't go out:** ask "What is in my Threads queue?" Failed posts are listed there. If Threads access has expired, reconnect the account in ThreadGuru under **Accounts**.
- **Drafts stopped:** the monthly number of AI drafts depends on your ThreadGuru plan. Claude tells you when it is used up.
- **Anything else:** write to dear@threadguru.ai.

## Links

- Documentation: https://docs.threadguru.ai/
- Privacy policy: https://app.threadguru.ai/privacy
- Terms: https://app.threadguru.ai/terms
- Support: dear@threadguru.ai

ThreadsGuru and ThreadGuru are made by Flowsell, Inc. They are not affiliated with Meta or Threads.
