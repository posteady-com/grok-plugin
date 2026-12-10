---
name: posteady-publish
description: >-
  Draft, adapt, schedule, or publish social media posts through Posteady.
  Use when the user asks to write, schedule, batch-schedule, save as draft, or
  publish posts to Threads, Instagram, X, LinkedIn, TikTok, YouTube, or Facebook.
---

## Workflow

1. **Pick the target workspace first**
   - If the user did not name a Posteady workspace, call `list_workspaces`. When there is more than one, confirm the target workspace before anything else.
   - Call `list_accounts` with that `workspaceId` (and `list_account_groups` if the user mentions a group or brand) to confirm exact `accountId` values and connected platforms.
   - If the user wants to post to a platform that isn't connected in that workspace, ask whether they want to connect it. Only when they do, call `create_account_connect_link` with the same `workspaceId` and share the link so they can connect the account in their browser. Writing copy alone doesn't need a connected account.

2. **Prepare platform-appropriate content**
   - Pass the `workspaceId` from step 1 to `list_personas`, `create_channel_texts`, `check_spelling`, and `save_draft`. Without it, they run in the connection's default workspace, which can belong to another organization with its own brand rules and credits. `save_draft` without `accountIds` saves the draft and counts the usage there.
   - When the user wants persona-matched copy across multiple channels from one source, check `list_personas` and use `create_channel_texts` (note: uses credits).
   - If the user asks to check spelling or grammar before posting, call `check_spelling` (note: uses credits).
   - If the user wants music on a TikTok video, call `list_tiktok_commercial_music` with the TikTok `accountId` and let the user pick a track (each has a `previewUrl`). Pass its `songClipId`, `title`, `artist`, and `durationSec` as `video.commercialMusic`. It isn't available with `mode: "inbox"`.
   - If the user only wants copy ideas, return the text in the chat. Call `save_draft` only when the user asks to save it in Posteady: it writes to the workspace's Drafts list and counts toward monthly API/MCP usage.

3. **Choose the time (scheduling only)**
   - Skip this step when the user wants to publish now or only save a draft.
   - If the user wants to schedule a post but gave no time, call `get_posting_schedules`. When the account has an active posting schedule, offer its next free slot. Otherwise ask the user for a time.
   - When the user approves a specific date and time, send that exact time as `scheduledAt`. Send `scheduledAt: "next_free_slot"` only when the user agrees to take the slot that is free at the moment of scheduling: Posteady picks the slot again when the post is scheduled, so it can differ from the slot you showed.
   - `get_best_posting_times` needs analytics access (Creator plan or above). Call it only to suggest a time. If it returns `PLAN_REQUIRED`, skip it and ask the user for a time.

4. **Confirm before writing externally**
   - Before calling `publish_post`, `schedule_post`, `schedule_posts`, `create_recurring_series`, or `create_event_reminders`, present a concise summary showing:
     - Target workspace, account(s), and platform(s)
     - Exact post text (and attached media IDs, if any)
     - Publish mode (immediate, or the scheduled date and time with timezone)
   - Ask for confirmation unless the user already approved the exact final copy, target accounts, and schedule.

5. **Execute and report clearly**
   - Use `schedule_posts` (rather than repeated single calls) when scheduling multiple distinct posts in one batch.
   - After calling `publish_post`, check `get_publish_status` if publishing runs asynchronously (such as threads or media jobs) and report the final status or published links.
