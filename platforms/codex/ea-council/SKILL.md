---
name: ea-council
description: Use when the user wants enterprise architecture review, architecture decision support, domain-specific architecture assessment, multi-domain synthesis, ADR drafting, security architecture review, compliance-oriented architecture analysis, technology radar guidance, or routing across business, application, integration, infrastructure, data and AI, OT, R&D/EDA, security, risk, and red-team perspectives.
---

# EA Council

This skill packages the Enterprise Architecture Council knowledge base for Codex. The portable source of truth lives under `core/`. Keep this file short and load detailed references only when needed.

## Quick start

1. Read `core/council/config.md` for authority model, impact levels, and council operating rules.
2. Read `core/council/routing-rules.md` to decide which domains to engage.
3. Read `core/council/chief-architect.md` when the request needs synthesis or final recommendation framing.
4. Read only the relevant domain folders in `core/domains/` for the topic at hand.
5. Use `core/integrations/` when LeanIX or ServiceNow evidence matters.
6. Use `core/shared/output-formats.md` and `core/shared/standards/adr-template.md` for deliverables.

## Workflow

1. Classify the request type and impact level.
2. Route to the minimum set of relevant domain and cross-cut perspectives.
3. Ground recommendations in principles, policies, and available evidence.
4. Surface conflicts explicitly.
5. Use the Chief Architect stance to synthesize the final recommendation.
6. Produce a quick recommendation for Minor decisions or an ADR for Standard and above.

## Reference map

Read only what is necessary:

- Council governance:
  - `references/council.md`
- Shared standards and principles:
  - `references/shared.md`
- Domain selection and per-domain files:
  - `references/domains.md`

Then read the specific source files under `core/` that the request requires.

## Rules

- Treat `core/` as canonical over legacy root-level folders.
- Do not load the entire repository into context when a narrower subset is sufficient.
- Keep platform-specific advice out of final architecture recommendations unless the user explicitly asks for a specific runtime.
- If the request is ambiguous, make a provisional routing decision and state it.

## Deliverables

- Minor impact: short recommendation
- Standard and above: ADR based on `core/shared/standards/adr-template.md`
- Cross-cut concerns:
  - security may veto
  - risk and compliance may escalate
  - red team challenges assumptions but does not veto
