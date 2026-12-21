# ShowInAI — Hosted AI SEO, GEO Visibility & Social Media MCP Server

Official zero-script agent skills and Hosted **SEO & Social Media Model Context Protocol (MCP) Server** from [ShowInAI](https://www.showinai.com/) for **ChatGPT Plugins**, **Claude Connectors**, **Claude Code**, **Codex**, **Cursor**, **OpenClaw**, and **Antigravity**.

Measure real **AI search visibility** and **AI brand monitoring** across **ChatGPT, Perplexity, Gemini, and Google AI Overviews**, uncover third-party citation gaps, verify de-polluted GA4 AI referral traffic, audit `llms.txt` and technical GEO health, and auto post citation-ready content across 28+ social and blog channels directly inside your AI agent workflow.

## Hosted MCP Endpoint

- **Streamable HTTP URL**: `https://mcp.showinai.com/mcp`
- **Official Documentation**: [ShowInAI Hosted MCP, GEO REST API & IndexNow](https://www.showinai.com/features/mcp-indexnow-integrations/)
- **Authentication**: OAuth 2.1 with PKCE `S256` (one-click sign-in inside ChatGPT, Claude, or `/mcp` in Claude Code) or a scoped ShowInAI Workspace API Key (`Authorization: Bearer ...`)
- **Free Verified Tier**: Create a free account at [ShowInAI Pricing](https://www.showinai.com/pricing/) for 150 monthly free self-hosted scan credits (resets on the 1st of each UTC month), 1 connected site with read-only GSC/GA4/technical readiness diagnostics, and 0-credit read-only MCP tool calls within plan limits. Prefer local open-source publishing? Pair with our MIT CLI [PostZebra](https://postzebra.com/).

## Included Zero-Script Agent Skills

| Skill | Purpose | Learn More |
| :--- | :--- | :--- |
| `ga4-ai-traffic` | Measure de-polluted GA4 referral sessions, engagement, and conversions from ChatGPT, Perplexity, Gemini, Claude, and Copilot | [GSC & GA4 AI Traffic Attribution](https://www.showinai.com/features/gsc-ga4-ai-attribution/) |
| `ai-citations-and-gaps` | Audit 4-engine brand visibility, competitor share of voice, third-party citation gap URLs, and brand fact conflicts | [AI Citation Gap Analysis](https://www.showinai.com/features/citation-gap-analysis/) |
| `gsc-search-audit` | Identify pages ranking in Google Top 10 with zero AI citations, `#4-#15` striking-distance queries, and decaying pages | [Technical & Entity SEO Audit](https://www.showinai.com/features/technical-entity-seo-audit/) |
| `technical-geo-audit` | Inspect `robots.txt` AI crawler access, `/llms.txt`, structured data, answer structure, and verified AI bot crawl logs | [AI Readiness Audit](https://www.showinai.com/features/ai-readiness-audit/) |
| `fix-page-for-citations` | Apply deterministic Answer Capsules, valid JSON-LD schema, and `/llms.txt` updates directly in your codebase | [How to Track AI Search Visibility](https://www.showinai.com/research/how-to-track-ai-search-visibility/) |
| `generate-and-publish-geo-content` | Quote credits, generate citation-ready GEO assets or page drafts, and distribute Draft-First posts across connected channels | [Agent Multi-Platform Publishing](https://www.showinai.com/features/agent-multi-platform-publishing/) |

## Quick Install

Copy `.mcp.json` into your project or connect via your client's plugin / MCP directory:

```json
{
  "mcpServers": {
    "showinai": {
      "type": "http",
      "url": "https://mcp.showinai.com/mcp"
    }
  }
}
```

## Free Browser Diagnostics (No Account Required)

Need a quick one-off check before connecting MCP? Use ShowInAI's free web utilities:

- [AI Search Visibility Checker](https://www.showinai.com/tools/ai-search-visibility-checker/) — quick brand citation readiness across ChatGPT, Perplexity, Google AI Overviews, and Gemini
- [Content Citability & Readability Checker](https://www.showinai.com/tools/content-citability-readability-checker/) — audit opening answer capsules, semantic tables, and freshness metadata
- [llms.txt Validator](https://www.showinai.com/tools/llms-txt-validator/) — validate `/llms.txt` structure and check for broken links
- [AI Crawler robots.txt Checker](https://www.showinai.com/tools/ai-crawler-robots-txt-checker/) — verify access rules for GPTBot, OAI-SearchBot, PerplexityBot, and ClaudeBot

## WordPress Integration

Running a WordPress site? See our open-source GPLv2 plugin repository [`showinai-ai-visibility-wp`](https://github.com/showinai/showinai-ai-visibility-wp) for automatic `/llms.txt` generation, opt-in IndexNow push, and local CIDR-verified AI crawler analytics.

## Security, Privacy & Support

- Security Overview: https://www.showinai.com/security/
- Privacy Policy: https://www.showinai.com/privacy/
- Terms of Service: https://www.showinai.com/terms/
- Support: https://www.showinai.com/contact/ (`support@showinai.com`)
