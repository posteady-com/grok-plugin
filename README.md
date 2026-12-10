# Posteady

Connect Grok Build and Grok Bot to **Posteady** to draft, schedule, publish, and analyze social media posts across Threads, Instagram, X (Twitter), LinkedIn, TikTok, YouTube, and Facebook without leaving your agent.

The plugin bundles Posteady's hosted MCP server with two skills that tell Grok how to use it: one for writing and scheduling posts, and one for reading post performance.

## Prerequisites

- A [Posteady](https://www.posteady.com) account on the **Scheduler plan or above**.
  - Analytics, comments, direct messages, mentions, and saved replies require **Creator or above** (X DMs require **Pro or above**).
- Connected social media accounts in your Posteady workspace (or generate an account connection link directly from chat).

## Install

- **Grok Build (Agents Window)**: open **Customize**, search the marketplace for **Posteady**, and install it.
- **Grok Build (Terminal UI)**: open `/plugins`, find **posteady** in the **Marketplace** tab, and install it.
- **Grok Bot**: add **Posteady** from the [Grok Marketplace](https://grok.com/marketplace/plugins).

To try the plugin from this repository instead, clone it into `~/.cursor/plugins/local/posteady` and reload Grok Build, or start the Terminal UI with `grok --plugin-dir <path-to-this-repository>`.

## Connect Posteady

No API keys are needed. Posteady's MCP server (`https://www.posteady.com/api/mcp`) supports **OAuth 2.1 with PKCE and Dynamic Client Registration (RFC 7591)**.

1. When Grok first connects to the `posteady` MCP server, it opens Posteady in your browser.
2. Sign in to Posteady, review the workspace on the approval screen, and click **Allow**.

You can revoke access anytime from Posteady **Settings → AI agent connections**.

## What's included

### Remote MCP server (`posteady`)

- **Publishing and scheduling**: publish immediately, schedule single or batch posts, use posting-schedule slots (`next_free_slot`), create recurring series, save drafts, and manage auto-reposts.
- **Multi-channel content**: adapt one source into persona-matched posts for each channel, create carousels from templates and stock photos, check spelling, and upload media.
- **Analytics**: read post metrics, account follower growth, and best posting times by hour.
- **Engagement and approvals**: read and reply to comments, mentions, and DMs; manage saved replies; review and approve scheduled posts; and create client review or account-connect links.

### Skills

- **`posteady-publish`**: checks the target workspace and connected accounts, tailors copy for each platform, and shows the final post, accounts, and time for your confirmation before it schedules or publishes.
- **`posteady-analytics`**: reads every post in a date window, follower changes, and posting-time history, then summarizes what performed and when to post next.

## Example prompts

- *"List my connected Posteady accounts and upcoming scheduled posts."*
- *"Write a launch update from our recent release commits and schedule it on Threads, X, and LinkedIn for tomorrow at 9 AM."*
- *"Summarize my post performance over the past 7 days, then suggest the best times to post."*
- *"Show pending posts waiting for my approval."*

## Data

The plugin contains only Markdown and JSON. It runs no code on your computer, has no hooks, and stores nothing itself.

Network endpoints:

- **Tool calls** go to `https://www.posteady.com/api/mcp` with the OAuth token you approve. Grok sends your requests (post text, target accounts, schedule times, and media IDs) to your Posteady account, and Posteady publishes to the social accounts you connected.
- **New file uploads** don't go through the MCP endpoint. `create_media_upload` returns a short-lived signed upload URL on Posteady's file storage. Grok sends the file to that URL with an HTTP `PUT`, then calls `confirm_media_upload`. If your network allows only the MCP endpoint, text posts and files already in your Posteady library work, but new uploads fail. Your social account tokens stay on Posteady's servers. How Posteady handles your data is described in the [Privacy Policy](https://www.posteady.com/privacy-policy).

## AI models

Some tools pass your request to another AI model, and that model writes the result that comes back to Grok:

- **Writing and checking text**: `create_channel_texts` (a post for each channel), `create_persona` and `analyze_persona` (writing personas), `create_carousel` (slide text and layout), and `check_spelling` (spelling fixes) use Google's Gemini models and Anthropic's Claude models. Posteady sends these requests through OpenRouter and Vercel AI Gateway: one is the main route and the other is the backup.
- **Speech to text**: when `create_carousel` uses a video from your library (`videoMediaId`) or makes video clip cards (`videoClips`), Groq (Whisper) transcribes what is said, with AssemblyAI as a backup. For a YouTube link given as `url` without `videoClips`, Posteady reads the video's existing captions instead.
- **Client report summaries**: when a report from `create_client_report` includes the `aiSummary` section, the report's metrics and post excerpts go to Anthropic's Claude model through the same routes, and the model writes the summary. A call without `sections` uses the sections last chosen in Posteady for the workspace, and those include `aiSummary` until someone turns it off. A report without `aiSummary` uses no AI model.
- **Background removal**: `remove_image_background` cuts the subject out of a photo in your Posteady library with BiRefNet, run by fal.ai. It doesn't generate new image content.

The other tools read or change your Posteady data without an AI model. Posteady doesn't use your content to train its own AI models.

## Documentation and support

- [Grok Build connection guide](https://www.posteady.com/docs/en/mcp/grok-build)
- [Available MCP tools](https://www.posteady.com/docs/en/mcp/capabilities)
- [Troubleshooting and FAQ](https://www.posteady.com/docs/en/mcp/faq)
- [Terms of Service](https://www.posteady.com/terms-of-service) and [Privacy Policy](https://www.posteady.com/privacy-policy)
- Support: [posteady.com/support](https://www.posteady.com/support) or support@posteady.com
