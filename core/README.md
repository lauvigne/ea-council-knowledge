# Core Knowledge

This directory is the portable, platform-agnostic source of truth for the EA Council.

## Contents

- `council/`: authority model, routing, deliberation, escalation
- `domains/`: per-domain specialist knowledge and examples
- `integrations/`: portable LeanIX and ServiceNow evidence references
- `shared/`: principles, standards, templates, glossary, and reference architectures

## Usage

- New platform adapters should read from `core/`.
- In domain folders, use `role.md` and `playbook.md` as canonical files.
- Historical root-level copies have been removed.
