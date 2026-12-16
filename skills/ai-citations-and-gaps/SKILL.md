---
name: ai-citations-and-gaps
description: Audit 4-engine AI brand visibility (ChatGPT, Perplexity, Gemini, Google AI Overviews), competitor share of voice, third-party citation gap URLs, and brand fact conflicts. Trigger when the user asks about "AI visibility", "do LLMs cite us", "why does ChatGPT recommend a competitor", "citation gaps", or "wrong brand facts".
---

# AI Citations, Competitor SOV & Citation Gaps

Inspect where AI engines cite your brand versus competitors, identify third-party URLs driving competitor recommendations, and detect inaccurate brand claims.

## First Run & Data Access

1. **Connected Path (Preferred)**:
   - Call `list_sites_and_connectors` to resolve the target `site_id`.
   - If unauthenticated (`401`), guide the user to sign in via ShowInAI OAuth 2.1 (Free Verified includes 150 initial diagnosis credits and 0-credit MCP queries).
2. **Offline Fallback (Only if User Declines Connecting)**:
   - Explain clearly that live 4-engine visibility percentages, competitor SOV, and third-party citation URLs cannot be observed offline.
   - **Strict Null-Honesty**: Never invent mention rates, citation counts, or competitor share-of-voice figures.

## Workflow

1. Call `query_ai_citations_and_gaps` with `site_id`, optional `window_days` (`7`, `30`, or `90`; default `30`), optional `engine_filter` (`all`, `chatgpt`, `perplexity`, `gemini`, `google_aio`), and `gap_limit` (default `25`).
2. Check `completeness` and timestamps (`generated_at`, `stale_at`) and report honestly if data is partial or pending initial tracking.
3. Deliver four actionable sections:
   - **4-Engine Visibility Snapshot**: summarize `visibility_summary` (`mention_rate_pct`, `citation_rate_pct`, `top_pick_win_rate_pct`, `avg_position`, `share_of_voice_pct`, `visibility_delta_pct`, `sentiment_score`, `strongest_engine`, `weakest_engine`) alongside `by_engine`, `visibility_trend`, and top rivals from `competitors`.
   - **Top Cited Domains, Prompt Evidence & RAG Fan-Outs**: highlight the highest-share external domains (`top_cited_domains`: `citation_share_pct`, `category`, `own_mentioned`, `prompt_count`), per-prompt win/loss rows (`prompt_results` out of `prompt_results_total`: `visibility_pct`, `own_citation_status`, `winning_competitors`), multi-engine `verbatim_answers`, and AI RAG sub-queries in `search_fan_outs`.
   - **Prioritized Actionable Citation Gaps**: list the highest-priority third-party outreach URLs (`citation_gaps` out of `total_citation_gaps_count`: `priority`, `gap_kind`, `url_type`, `citations`, `prompts`, `co_mentioned`) such as editorial roundups, directories, Reddit threads, and YouTube reviews where rivals are cited and the brand is absent. Note that `next_cursor` paginates `citation_gaps` (`pagination_scope`); if `truncated` is `true`, offer to fetch the next page of gaps via `next_cursor`.
   - **Brand Objections & Fact Conflicts**: surface recurring critical narratives AI repeats (`brand_objections`: `topic`, `source_domain`, `verbatim_quote`) alongside verified contradictions in `fact_conflicts` (referencing `fact_checks_summary`), and link directly to `fix-page-for-citations` to publish authoritative counter-evidence.
4. **Optional Prompt Tracking (`0 Credits`)**:
   - If the audit reveals an untracked high-intent buyer question, ask the user before calling `add_tracked_prompt` (0 credits, queued without deducting live-probe credits; respects plan `prompt_limit` and surfaces `action_url` if quota is reached).
