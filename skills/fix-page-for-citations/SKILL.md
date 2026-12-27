---
name: fix-page-for-citations
description: Apply two-stage deterministic on-page GEO edits in the local codebase to improve AI search retrieval and citations: preserve core query terms and crawlability first, then add an evidence-grounded Answer Capsule, valid JSON-LD structured data, comparison tables, and /llms.txt entries using live ShowInAI tools. Trigger when the user asks to "optimize this page for ChatGPT", "add schema or Answer Capsule", "generate llms.txt", or "fix AI fact conflict".
---

# Fix Page for AI Citations (Two-Stage Deterministic Codebase Surgery)

Turn real ShowInAI visibility gaps, GSC crossover findings, and technical blockers into clean, verifiable edits inside the user's local repository without hurting existing search retrieval.

## 1. Evidence Grounding & Stage Triage

1. **Gather Live Evidence First (When Connected)**:
   - Call `list_sites_and_connectors` to confirm `site_id`.
   - Pull read-only evidence before proposing edits: `query_technical_and_bot_health`, `query_gsc_and_ai_crossover`, and `query_ai_citations_and_gaps`.
   - Classify the failure stage before rewriting copy:
     - **Stage 1 (Retrieval & Indexability Blocker)**: Missing indexability, bot blocks, canonical mismatch, or core search terms absent from headings and body. Fix crawlability and lexical alignment first.
     - **Stage 2 (Citation & Extraction Gap)**: Page already ranks or gets retrieved, but AI answers cite competitors or omit key facts. Upgrade answer extractability, structured comparisons, and verifiable evidence.
   - Optionally call `generate_page_draft` (confirm credit cost with the user first) when the user wants a ShowInAI-assisted rewrite draft for a specific page.
2. **Offline Mode**:
   - If the user works offline, rely strictly on the user's local repository content and explicitly verified facts provided by the user.
   - **Strict Null-Honesty**: Never invent product specifications, pricing, benchmark numbers, customer counts, or review ratings.

## 2. Two-Stage Deterministic Page Surgery

Before modifying files, present a concise diff plan and confirm with the user:

1. **Stage 1 Guardrail — Preserve Retrieval & Existing Copy Integrity**:
   - Keep existing verified numbers, dates, citations, code blocks, and core search keywords intact; never dilute primary query terms or introduce repetitive keyword stuffing.
   - Do **not** alter existing `<title>`, `<meta name="description">`, or `<h1>` text unless the user explicitly approves field-by-field changes.
   - Never inject hidden text, prompt-injection directives, or unverified claims.
2. **Stage 2 — Above-the-Fold Answer Capsule (40–80 Words) + Structured Comparison Table**:
   - Place a direct, self-contained factual summary answering the primary buyer question near the top of the page.
   - Align every price, limit, integration, and entity attribute with verified facts (resolving any conflicts surfaced by `query_ai_citations_and_gaps`).
   - Add a clean HTML/Markdown comparison `<table>` with consistent columns where buyers compare plans, specs, or alternatives.
3. **Valid JSON-LD Structured Data**:
   - Inject clean, schema.org-valid JSON-LD (`Organization`, `SoftwareApplication`, `Product`, or `FAQPage`) matching visible on-page copy 1:1 (including official `url` and `sameAs` links).
   - Validate JSON syntax strictly so no broken scripts are committed.
4. **Sync `/llms.txt`**:
   - Create or update the site's static `/llms.txt` using clean Markdown sections linking canonical documentation, product, pricing, and FAQ URLs (excluding `noindex`, auth, and internal routes).

## 3. Post-Deploy Live Verification (`0 Credits` on Paid Plans; `10 Free Credits` on Free Verified)

- Once deployed, offer to run `trigger_technical_readiness_scan` (`0 credits` on paid plans; `10 free self-hosted credits` on Free Verified) and inspect completion via `get_audit_status` to verify crawlability, structured data, and `/llms.txt` live.
- If the user wants to track a new buyer question afterward, offer `add_tracked_prompt` (`0 credits`, queued for the next scheduled cycle).
