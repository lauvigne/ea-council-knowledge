# EA Architecture Council Knowledge Base

Portable knowledge base for an Enterprise Architecture Council with:
- a platform-agnostic core knowledge layer
- platform adapters for runtime-specific packaging
- domain playbooks, policies, principles, and examples

The repository started as a Microsoft Copilot Studio implementation. It is being refactored so the knowledge corpus remains reusable across Codex, Copilot Studio, and other agent frameworks.

## Current Direction

The refactoring separates three concerns:
- `core/`: canonical architecture knowledge and orchestration rules
- `platforms/`: thin adapters for specific tools
- legacy folders at the repository root: retained for backward compatibility during migration

This means the knowledge should not live in a single tool-specific prompt. Instead:
- the durable source of truth lives in Markdown under `core/`
- each platform packages or references that core in its own way

## Repository Structure

```text
├── core/                              # Portable source of truth
│   ├── council/                       # Council configuration and orchestration
│   ├── domains/                       # Domain and cross-cut architecture knowledge
│   ├── integrations/                  # LeanIX and ServiceNow evidence references
│   └── shared/                        # Principles, standards, glossary, templates
├── platforms/
│   ├── codex/                         # Codex skill packaging
│   └── copilot-studio/                # Copilot Studio adapter and implementation docs
├── examples/                          # Cross-platform examples and evaluation inputs
├── evaluations/                       # Test scenarios and validation checklists
```

## Canonical Content

Use the `core/` tree as the primary source for new work:

- [core/council/config.md](core/council/config.md)
- [core/council/chief-architect.md](core/council/chief-architect.md)
- [core/council/routing-rules.md](core/council/routing-rules.md)
- [core/integrations](core/integrations)
- [core/shared/architecture-principles.md](core/shared/architecture-principles.md)
- [core/shared/output-formats.md](core/shared/output-formats.md)
- [core/domains](core/domains)

## Platform Adapters

### Codex

The first Codex packaging layer lives in:
- [platforms/codex/ea-council/SKILL.md](platforms/codex/ea-council/SKILL.md)

This adapter is intentionally thin. It defines:
- when the skill should trigger
- how Codex should route requests through the council workflow
- which `core/` references to read on demand

### Copilot Studio

The Copilot Studio adapter and implementation assets now live in:
- [platforms/copilot-studio/README.md](platforms/copilot-studio/README.md)

## Migration Status

Completed in this first pass:
- created a portable `core/` tree
- copied council, shared, and domain knowledge into `core/`
- added a first Codex skill wrapper
- added an evaluation kit

Completed in this cleanup pass:
- removed legacy duplicated root-level knowledge folders
- standardized `core/domains` on `role.md` and `playbook.md`
- moved Copilot Studio assets under `platforms/copilot-studio/`

Not done yet:
- add evaluation scenarios under `examples/` and `evaluations/`
- rewrite Copilot docs that still describe the old root layout

## Design Rules

- Keep business and architecture knowledge tool-agnostic.
- Keep platform-specific wiring outside `core/`.
- Prefer thin adapters over duplicated prompts.
- Treat examples as tests and evaluation fixtures, not as primary instructions.

## License

Internal use only.
