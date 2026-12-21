---
name: generate-and-publish-geo-content
description: Quote credits, generate citation-ready GEO content or page optimization drafts, and distribute drafts across connected channels with explicit user confirmation. Trigger when the user asks to "create a GEO comparison article", "generate an AI visibility post and publish it", "draft a page optimization", or "cross-post to my connected channels".
---

# Generate & Publish GEO Content (Quote-First & Draft-First Workflow)

Turn verified AI citation gaps and pending optimization recommendations into citation-ready articles, page drafts, or multi-platform posts with strict cost transparency and zero accidental live publication.

## Phase 1: Ground in Real Site Evidence (`0 Credits`)

1. Call `list_sites_and_connectors` to confirm the target `site_id`, active plan tier, and available credit balance.
2. Gather objective context using read-only tools as needed:
   - `query_ai_citations_and_gaps` for uncovered comparison topics and third-party citation gaps.
   - `list_pending_decisions` for prioritized recommendations awaiting review.
3. **Strict Null-Honesty**: Ground every product claim, price, and specification strictly in verified site evidence or user-supplied facts. Never fabricate metrics or benchmarks.

## Phase 2: Quote Credits & Confirm Before Generating (Mandatory Gate #1)

Choose the right generation path based on the user's goal:

- **Multimodal Asset Generation (`generate_content_asset`)**:
  1. ALWAYS call `estimate_content_credits` (`0 credits`) first with the exact requested `asset_type` (e.g., `article_deep`, `social_post`, `image_pack`, `directory_pitch_kit`, `podcast_standard`, `video_standard`), `duration_seconds`, and `quantity`.
  2. Present the exact `estimated_credits`, `credits_remaining`, `capability_allowed`, and guardrail limits (`max_credits_per_call`, `daily_credit_cap`) to the user.
  3. **Exact Parameter Parity**: You MUST pass the exact same `asset_type`, `duration_seconds`, and `quantity` to `generate_content_asset` that you passed to `estimate_content_credits`. If the user changes `duration_seconds`, `quantity`, or `asset_type` after the quote, re-run `estimate_content_credits` and obtain fresh user confirmation before calling `generate_content_asset`.
  4. Wait for explicit user confirmation before calling `generate_content_asset` (keep `draft_only: true` by default and supply a stable `idempotency_key`).
  5. Poll completion via `get_content_asset_status` (`0 credits`) until deliverables are ready.
- **Synchronous On-Site Page Draft (`generate_page_draft`, `10 Credits`)**:
  1. Inform the user that generating a live-grounded page optimization draft consumes **10 credits** and confirm the target `site_id` and `target_path` / `target_url`.
  2. Call `generate_page_draft` with an explicit `idempotency_key` only after user confirmation.

## Phase 3: Draft-First Multi-Platform Distribution (Mandatory Gate #2)

1. Call `list_publish_channels` (`0 credits`) to verify which workspace channels are connected, healthy, and whether each channel sets `supports_draft: true` or `supports_draft: false`.
   - If a requested platform is not connected, surface `channels_setup_url` and stop instead of guessing.
2. Distinguish channel draft support before previewing or dispatching:
   - **Draft-Capable Article Channels (`supports_draft: true`)**: Keep `draft: true` by default (Draft-First guardrail) unless the user explicitly instructs live publication.
   - **Social & Non-Draft Channels (`supports_draft: false`, including social platforms and Hashnode)**: These channels reject `draft: true` with `422 DRAFT_UNSUPPORTED_FOR_CHANNEL` before charging credits. Never submit `draft: true` to a `supports_draft: false` channel; explicitly inform the user that the channel only supports live publishing and obtain explicit confirmation to publish live with `draft: false` (or dispatch draft-capable and live-only channels in separate confirmed calls).
3. Present a concise publishing preview listing:
   - Target `channels` (and `site_id` if pinning to site-bound channels), with each channel's `supports_draft` status,
   - Title, body excerpt, tags, and `canonical_url` (if any),
   - Publication mode (`draft: true` for draft-capable channels, or explicit live `draft: false` / `scheduled_at`),
   - **Quota & Overage Notice**: `publish_content_post` consumes monthly plan publish quota (`0 credits` within monthly quota) and overage publish actions beyond monthly plan quota may consume workspace credits.
4. Wait for explicit user confirmation before calling `publish_content_post`.
   - Never embed API keys, tokens, or private credentials in any post body or title.
5. Poll each queued receipt using `get_publish_delivery_status` (`0 credits`) and report the `status`, verified `live_url`, or `human_assist_url` clearly.
