---
name: ga4-ai-traffic
description: Measure and diagnose AI assistant referral traffic and conversions in Google Analytics 4 (ChatGPT, Perplexity, Gemini, Claude, Copilot). Trigger when the user asks about "AI traffic", "traffic from ChatGPT or Perplexity", "do AI referrals convert", or "GA4 AI analytics".
---

# GA4 AI Referral Traffic Analysis

Analyze de-polluted referral traffic, engagement rates, top landing pages, and conversions arriving from AI assistants via the ShowInAI Hosted MCP server.

## First Run & Data Access

1. **Connected Path (Preferred)**:
   - Call `list_sites_and_connectors` to locate the matching `site_id` and confirm GA4 connector status.
   - If the tool returns an authentication error (`401`), guide the user to complete one-click OAuth sign-in in their host (`Connect` in ChatGPT or Claude, or `/mcp` in Claude Code). Free email-verified workspaces include 150 credits and 0-credit read-only GA4/GSC/technical connectors for 1 site.
2. **Offline Fallback (Only if User Declines Connecting)**:
   - Ask the user for a GA4 traffic acquisition CSV export.
   - **Strict Null-Honesty**: Never guess, fabricate, or estimate traffic counts, engagement rates, or conversion totals when neither ShowInAI MCP data nor a user-provided export is present.

## Workflow

1. Call `query_ga4_ai_traffic` with `site_id` and `window_days` (`7`, `30`, or `90`; default `30`).
2. Check `completeness` and `data.connector_status`:
   - If `missing_credentials`, present `data.connect_url` so the user can bind GA4 via one-click Google OAuth without configuring a GCP service account.
   - If `stale` or `partial`, explicitly state `generated_at` and `stale_at` before summarizing numbers.
3. Present a concise, evidence-backed breakdown:
   - **Verified AI Sessions, Traffic Share & Conversions**: report `verified_ai_sessions`, `total_site_sessions`, `ai_traffic_share_pct`, `ai_goal_conversions`, `ai_conversion_rate_pct`, and `ai_revenue` (display `N/A` if `null`; if `completeness` is `upstream_lag`, state that GA4 is connected and awaiting its first sync).
   - **Engagement Comparison**: compare `ai_engagement_rate_pct` vs `organic_engagement_rate_pct` (0–100 scale, plus `engagement_rate_delta_pp` and `organic_conversion_rate_pct`).
   - **Engine Breakdown**: summarize `by_ai_engine` (ChatGPT, Perplexity, Gemini, Claude, Copilot — including numeric `engagement_rate_pct`).
   - **Top AI Landing Pages**: list highest-performing pages from `top_ai_landing_pages` (`total_landing_pages_count`); if `truncated` is `true`, offer to paginate `top_ai_landing_pages` (`pagination_scope`) with `next_cursor`.
4. Recommend the highest-leverage next step: cross-check winning or underperforming pages with `gsc-search-audit` or `ai-citations-and-gaps`.
