---
name: fix-page-for-citations
description: Apply deterministic on-page GEO edits in the local codebase to earn AI citations: add a 40-80 word Answer Capsule, valid JSON-LD structured data, comparison tables, and /llms.txt entries grounded in real ShowInAI evidence. Trigger when the user asks to "optimize this page for ChatGPT", "add schema or Answer Capsule", "generate llms.txt", or "fix AI fact conflict".
---

# Fix Page for AI Citations (Deterministic Codebase Surgery)

Turn real ShowInAI visibility gaps, GSC crossover findings, and technical blockers into clean, verifiable edits inside the user's local repository.

## First Run & Evidence Grounding

1. **Gather Live Evidence First (When Connected)**:
   - Call `list_sites_and_connectors` to confirm `site_id`.
   - Pull relevant evidence using read-only tools: `query_gsc_and_ai_crossover`, `query_ai_citations_and_gaps`, and `query_technical_and_bot_health`.
2. **Offline Mode**:
   - If the user works offline, rely strictly on the user's local repository content and explicitly verified facts provided by the user.
   - **Strict Null-Honesty**: Never invent product specifications, pricing, benchmark numbers, customer counts, or review ratings.

## Deterministic 3-Part Page Surgery

Before modifying files, present a concise diff plan and confirm with the user:

1. **Above-the-Fold Answer Capsule (40–80 Words) + Structured Comparison Table**:
   - Place a direct, self-contained factual summary answering the primary buyer question near the top of the page.
   - Align every price, limit, integration, and entity attribute with verified facts (resolving any conflicts surfaced by `query_ai_citations_and_gaps`).
   - Add a clean HTML/Markdown comparison `<table>` where buyers compare plans, specs, or alternatives.
2. **Valid JSON-LD Structured Data**:
   - Inject clean, schema.org-valid JSON-LD (`Organization`, `SoftwareApplication`, `Product`, or `FAQPage`) matching visible on-page copy 1:1 (including official `url` and `sameAs` links).
   - Validate JSON syntax strictly so no broken scripts are committed.
3. **Sync `/llms.txt`**:
   - Create or update the site's static `/llms.txt` using clean Markdown sections linking canonical documentation, product, pricing, and FAQ URLs (excluding `noindex`, auth, and internal routes).
4. **Post-Deploy Verification (`0 Credits`)**:
   - Once deployed, offer to run `trigger_technical_readiness_scan` (`0 credits`) to verify schema, crawlability, and `/llms.txt` live.
