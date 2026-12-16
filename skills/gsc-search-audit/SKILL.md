---
name: gsc-search-audit
description: Audit Google Search Console performance crossed with AI citation coverage to uncover Google Top 10 pages with zero AI citations, #4-#15 striking-distance queries, and decaying pages. Trigger when the user asks for a "GSC audit", "Search Console analysis", "why did organic traffic drop", "striking distance keywords", or "pages ranking on Google but missing in AI".
---

# Google Search Console & AI Citation Crossover Audit

Prioritize the highest-ROI pages that already earn Google search authority yet remain invisible to AI answer engines.

## First Run & Data Access

1. **Connected Path (Preferred)**:
   - Call `list_sites_and_connectors` to confirm the target `site_id` and GSC connection state.
   - If unauthenticated (`401`), guide the user through one-click OAuth sign-in in their host.
2. **Offline Fallback (Only if User Declines Connecting)**:
   - Accept user-supplied GSC Pages/Queries CSV exports for deterministic filtering.
   - **Strict Null-Honesty**: Never guess clicks, impressions, average positions, or AI citation crossover gaps without live MCP data or an uploaded export.

## Workflow

1. Call `query_gsc_and_ai_crossover` with `site_id`, `window_days` (`7`, `30`, or `90`; default `30`), and `limit` (default `30`).
2. If `data.connector_status` is `missing_credentials`, provide `data.connect_url` for one-click Google OAuth setup and stop rather than speculating.
3. Organize findings by business ROI:
   - **Search Overview**: report `total_clicks`, `total_impressions`, `avg_ctr_pct`, `avg_position`, `clicks_delta_pct`, `impressions_delta_pct`, `top10_keywords_count`, and top queries from `top_queries` (using numeric `ctr_pct`, `position`, and `pos_delta_7d`).
   - **Priority 1 — Google Top 10 with Zero AI Citations (`google_top10_but_zero_ai_citations`)**: these pages already have search authority and represent the fastest path to AI citations via structured answer capsules and schema.
   - **Priority 2 — Striking-Distance Queries (`striking_distance_queries`, `#4-#15`)**: near-page-one terms needing clearer intent alignment and entity coverage.
   - **Priority 3 — Decaying Pages & Page-Level Crossover (`decaying_pages`, `pages_performance`)**: URLs suffering steep period-over-period drops or mismatch between Google clicks and AI citations/bot visits.
4. Offer to immediately hand the top 1–3 pages to `fix-page-for-citations` so edits can be implemented directly in the local repository.
