# NodeSEO | Agent Requirement Document (ARD)

**Status:** Code-backed requirements and architecture review, 2026-12-09. Baseline source: [`629744eb`](https://github.com/HomenShum/NodeSEO/tree/629744eb7ba7450463ebfd8817e6205f80008fa0). Existing evidence is not a fresh test, release approval, or production health assertion. Proposed controls are explicitly marked.

## 1. Problem and current workflow
A site owner needs auditable crawlability, performance and landing-journey evidence, not a marketing score. Manual baseline: inspect rendered pages and metadata, verify the sitemap/routes, check Search Console, capture the landing journey, reread receipts and decide what to fix. Measure operator minutes, missed contract violations, reproducibility and visual issues independently corroborated. This is a CLI QA toolkit, not a live service or autonomous agent.

## 2. Scope, evidence and control boundaries
Triggers are commands run against an authorized site or captured asset. Static auditing and reports are deterministic; browser journeys measure only the configured experience. Search Console is a scoped measurement source, not a scraped ranking endpoint. Source review media is optional and only the explicit judge command sends the supplied media to Gemini for a structured visual judgment. The model receives no callable tools and cannot change the site. The only assertions supported are those visible in the relevant receipts; no guarantees about indexing, search rank, ranking attribution, authorization, or user conversion.

```mermaid
flowchart LR
 O[Site owner and authorized config] --> A[Static audit]
 O --> C[Search Console read]
 O --> J[Controlled browser journey]
 J --> M[Review media]
 M --> G[Optional Gemini visual score]
 A --> R[JSON and Markdown receipts]
 C --> R
 J --> R
 G --> R
 R --> H[Human decides and validates changes]
```

```mermaid
flowchart TD
 Q[Claim under review] --> K{Evidence type}
 K -->|Page metadata| S[Static receipt with route and pathname]
 K -->|Search performance| C[Search Console report]
 K -->|Visual behavior| V[Controlled capture and human review]
 V --> E{Egress and credential approved?}
 E -->|Yes| G[Optional structured model feedback]
 E -->|No| H[Use local manual review]
 K -->|No supporting artifact| U[Label unverified]
```

## 3. Acceptance, release and sustaining
- Existing [CLI walk-through](START_HERE.md), [proof storyboard](FEATURE_PROOF_STORYBOARD.md), [model boundary](../src/judge-video-gemini.ts), and [static receipt](reports/examples/SEO_AUDIT.example.md). The committed keyless sample shows 23 passes, no warnings/failures; it verifies the sample only, not any current deployed web site. `--dry-run` does not open or send a video and is not a visual verdict.
- Proposed acceptance: rerun the sample and a deliberate broken canonical/private noindex fixture; expect exact deterministic failure and no credential requirement. Run one authorized real browser journey and compare captured viewport and timings across the release pair. Keep Search Console time range and property in its own receipt; validate visual model issues by checking timestamps in original media. Supplemental model scores must not override conflicting measurements.
- Keep launch local and keyless by default; add any credentialed read or model call only under explicit reviewer/asset scope and cost limits. If secrets, private URLs or unapproved media appear, do not share artifacts; disable only the optional integration and fall back on static/manual inspection. Owners to name: site maintainer for changes, property owner for Search Console, independent release reviewer for receipts, and privacy owner for clips. User-benefit thresholds, recurrence and retention remain to agree.

Method: [Anthropic FDE workflow](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents). Revisit this ARD when input or write authority, artifact format, evaluation gates, or rollout policy change.
