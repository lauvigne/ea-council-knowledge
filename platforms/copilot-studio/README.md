# Copilot Studio Adapter

This folder contains the Microsoft Copilot Studio adapter for the portable EA Council knowledge base.

## Adapter Intent

Copilot Studio should consume:
- council orchestration from `../../core/council/`
- shared principles and templates from `../../core/shared/`
- domain knowledge from `../../core/domains/`

Copilot-specific material lives here:
- paste-ready instruction blocks
- knowledge-source URL lists
- action wiring and connector setup
- deployment and operations guidance for Copilot Studio

## Contents

- implementation guide files: `00-implementation-guide.md` to `11-performance-optimization.md`
- consolidated instructions: `copilot-instructions-all-agents.md`

## Remaining Cleanup

1. Replace old path references in these documents with `core/` and `platforms/copilot-studio/`.
2. Split `copilot-instructions-all-agents.md` into smaller adapter-oriented files.
3. Remove residual duplication of business knowledge from Copilot-specific material.
