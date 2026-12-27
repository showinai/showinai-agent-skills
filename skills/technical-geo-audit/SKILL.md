---
name: technical-geo-audit
description: Audit technical GEO and SEO readiness including robots.txt AI crawler access, /llms.txt compliance, JSON-LD structured data, direct-answer layout, and CIDR-verified AI bot crawl status codes. Trigger when the user asks for a "GEO audit", "technical SEO check", "are AI crawlers blocked", "check robots.txt for GPTBot", or "llms.txt audit".
---

# Technical GEO & AI Crawler Readiness Audit

Verify that AI search crawlers can access, parse, and cite your site without `403/5xx` blocks, malformed schema, or missing `/llms.txt` guidance.

## First Run & Data Access

1. **Connected Path (Preferred)**:
   - Call `list_sites_and_connectors` to identify `site_id` and technical readiness status.
   - If unauthenticated (`401`), guide the user to connect via ShowInAI OAuth 2.1.
2. **Offline Local Codebase Fallback**:
   - If the user declines connecting or the site is not yet live, inspect local project files directly (`public/robots.txt`, `public/llms.txt`, page head templates, and JSON-LD blocks).
   - **Strict Null-Honesty**: Clearly distinguish local static-file findings from live production crawl logs; never fabricate live HTTP status codes or AI crawler hit counts.

## Workflow

1. When connected, call `query_technical_and_bot_health` with `site_id` (optional `path_filter` to focus on a single URL path; default `limit: 40`).
2. Review `completeness`, `readiness_score` (0–100 technical GEO health score), `monitoring_coverage_score` (connected data-source coverage), `scanned_pages`, `total_findings_count`, `issues_grouped_count`, mutually-exclusive `severity_counts` (`critical`, `high`, `medium`, `low`, `total`), `last_scan_at`, `crawl_infrastructure`, `readiness_ladder` (`L1`–`L5`), `audit_profiles`, `issues` (paginated via `next_cursor`, `pagination_scope: "issues"`), and `ai_bot_crawls`:
   - Inspect `crawl_infrastructure` (`ai_bots_robots_matrix` across `OAI-SearchBot`, `GPTBot`, `ChatGPT-User`, `PerplexityBot`, `ClaudeBot`, `Claude-SearchBot`, `Google-Extended`, `robots_txt_present`, `llms_txt_ok`, and `sameas_dead_links_count`), the 5-rung `readiness_ladder`, and the executed `audit_profiles` list.
   - Group `issues` by severity (`critical`/`blocking`/`high` first), citing exact `affected_paths` and the concrete `fix` guidance for each rule.
   - Report verified AI bot crawl statuses honestly from `ai_bot_crawls` (`cloudflare` with `by_crawler`/`daily_trend`, or `wordpress_connector_verified_cidr`); if neither is connected, state that explicitly.
3. With user confirmation, apply deterministic fixes to local config and templates (such as `robots.txt`, `/llms.txt`, and structured data).
4. **Optional Re-Verification (`0 Credits` on paid plans; `10 Free Self-Hosted Credits` on Free Verified)**:
   - After changes are deployed, ask the user before calling `trigger_technical_readiness_scan` (with a unique `idempotency_key`). Report the queued `task_id` and `max_pages` immediately without blocking.
