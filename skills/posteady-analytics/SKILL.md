---
name: posteady-analytics
description: >-
  Review social media post performance, follower growth, and optimal posting
  times in Posteady. Use when the user asks for engagement metrics, top posts,
  account growth, or when to post next.
---

## Workflow

1. **Identify scope and accounts**
   - Call `list_accounts` (and `list_account_groups` when filtering by brand/group) to confirm the target accounts and platforms.
   - Clarify or state the date window being analyzed (defaulting to the past 7 or 30 days when unspecified).

2. **Read every post in the window**
   - Call `list_posts` with `since` and `until` fixed to the window. It returns the posts published in the window with their metrics so far, reads already-synced metrics (views, likes, comments, reposts/shares), and does not trigger platform refreshes.
   - `since` and `until` cover at most 90 days, in `list_posts` and in `get_account_analytics`. For a longer window, such as this year, split it into consecutive ranges of 90 days or less that don't overlap, read every page of each range, and then combine the results.
   - When the user asks which YouTube videos got the most views during a period, including videos published before it, call `list_posts` with `provider: "youtube"`, `periodStart`, and `periodEnd` (YouTube dates, `YYYY-MM-DD`) instead of `since` and `until`. It lists the videos with views in that period, with that period's metrics.
   - Videos that aren't synced to Posteady come only from each account's top videos by views in the period. When `period.topVideosLimitReached` is true, low-view videos can be missing even after the last page, so don't report the result as every video or as total views, and say what `note` says.
   - The first page holds only the latest posts. While `hasMore` is true, call `list_posts` again with the next `offset` and the same date filters as the first call (`since` and `until`, or `periodStart` and `periodEnd`) until you have every post in the window. Don't switch between the two kinds of filter: they return different metrics, and sending both is an error.
   - Across all workspaces, paging covers only the first 100 posts. If you reach that limit, pass `workspaceId` to read each workspace separately, or state in the report which posts were covered.
   - Call `get_account_analytics` for period follower changes and account-level totals.

3. **Refresh metrics only when needed**
   - If metrics look stale (`metricsRefreshing` is false and recent posts have outdated numbers) and the user asks for fresh live numbers, explain before calling `refresh_post_metrics` (especially if X or personal LinkedIn accounts are included, since refreshing hits external platform APIs).
   - Poll progress with `get_metrics_refresh_status` and then re-read with `list_posts`.

4. **Recommend posting times separately**
   - Call `get_best_posting_times` when recommending future posting slots. It takes no date range: it uses the account's longer posting history and leaves out the newest posts whose metrics are still growing.
   - Present `bestHours` as the recommendation from the account's posting history, separate from the summary of the analyzed window.
   - When `status` is `insufficient`, the account has too few posts and there are no `bestHours`. If `defaultTimes` has hours for the platform, present them as general suggestions and name their `basis` (public industry research, or Posteady's analysis of accounts in Korea), not as this account's results. If neither is available, say there isn't enough data to recommend a time.
   - When the user asks which posts to reuse or remake, call `list_repurpose_suggestions`. It returns posts that got at least 3× their typical views, each with the format to remake it in (`carousel` or `reels`). To compare on another measure, pass `metric` (`engagement`, `likes`, `replies`, `reposts`, `quotes`, or `shares`); to read one account, pass `accountId`. Call `update_repurpose_suggestion` only after the user remakes a post or asks to hide a suggestion. If it returns `PLAN_REQUIRED`, skip it.

5. **Present actionable takeaways**
   - Group findings by account/platform with concrete numbers (top performers, engagement trends, follower delta).
   - Pair insights with 2–3 specific next steps (such as topics/formats that outperformed and the recommended posting times).
