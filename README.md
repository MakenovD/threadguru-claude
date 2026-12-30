# ThreadGuru

Plan, write, schedule and publish Threads posts without leaving Claude. ThreadGuru connects Claude to your own Threads accounts through the official Threads API and adds 10 skills for the work creators and small businesses do every week.

## What you can ask

- "Why isn't my Threads growing?"
- "Plan my Threads for the next two weeks, two posts a day."
- "Turn these notes into Threads posts."
- "Which comments still need an answer? Draft the replies."

## Skills

| Skill | What it does |
| - | - |
| `threads-growth-audit` | Finds what works and what doesn't, and gives 3 fixes |
| `threads-viral-drafts` | Writes post drafts in your voice |
| `threads-content-calendar` | Plans and fills a week or two of posts |
| `threads-repurpose-content` | Turns notes, articles and transcripts into posts |
| `threads-remix-best-post` | Writes new posts on the idea behind your best one |
| `threads-best-time-to-post` | Finds your best day and hour to post |
| `threads-reply-to-comments` | Drafts replies to comments under your posts, and hides spam |
| `threads-autopilot-setup` | Sets your voice, topics, posting times and approval |
| `threads-weekly-report` | Writes a report you can send to a client or team |
| `threads-launch-series` | Plans a series of posts for a launch or an event |

## Setup

1. Install the plugin and connect ThreadGuru when Claude asks. In the Claude apps, open the plugin's **Connectors** tab.
2. Sign in to ThreadGuru, or create an account with Google, email or Threads, and allow access.
3. Connect your Threads account. If you haven't yet, Claude gives you the link.

## What it runs, sends and changes

The plugin contains skill instructions and one remote MCP server, `https://mcp.threadguru.ai/mcp`. It runs no code on your computer. Claude sends that server only what a request needs, such as the text of a post, a reply or a setting. You sign in with OAuth, so the plugin never sees a password.

- **Reads:** your connected accounts, post queue, published posts, comments under your posts, and analytics.
- **Changes:** drafts, queued and scheduled posts, and autopilot settings in ThreadGuru.
- **Makes public:** posts you publish or schedule, and replies you approve. The skills tell Claude to ask you first. If you turn on autopilot or auto-replies, ThreadGuru then publishes on the schedule and settings you chose.

ThreadGuru doesn't comment under other people's posts through this plugin, follow accounts or read private messages. You can revoke access at any time in ThreadGuru under **Settings > Connected apps**.

## Links

- Documentation: https://docs.threadguru.ai/
- Privacy policy: https://app.threadguru.ai/privacy
- Terms: https://app.threadguru.ai/terms
- Support: dear@threadguru.ai

ThreadGuru is made by Flowsell, Inc. It is not affiliated with Meta or Threads.
