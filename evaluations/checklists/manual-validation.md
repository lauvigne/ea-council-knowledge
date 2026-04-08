# Manual Validation Checklist

Use this checklist after running any scenario.

## Routing

- [ ] The request type is identified.
- [ ] The impact level is stated explicitly.
- [ ] The selected domain agents match `core/council/routing-rules.md`.
- [ ] Security is included when required.
- [ ] Risk & Compliance is included when required.
- [ ] Red Team is included only when justified or required.

## Core Usage

- [ ] The reasoning aligns with `core/council/config.md`.
- [ ] The response uses `core/shared/architecture-principles.md` when resolving trade-offs.
- [ ] The response follows the relevant domain `role.md` or `playbook.md`.
- [ ] No reasoning depends on legacy-only layout assumptions.

## Output Shape

- [ ] Minor decisions use a short recommendation.
- [ ] Standard, Major, or Critical decisions use an ADR-shaped output.
- [ ] The response includes consulted agents.
- [ ] The response includes risks, conditions, or next steps.

## Evidence Discipline

- [ ] The response distinguishes facts from assumptions.
- [ ] The response does not invent LeanIX records.
- [ ] The response does not invent ServiceNow records.
- [ ] Missing evidence is called out explicitly.

## Decision Quality

- [ ] The recommendation is clear.
- [ ] Trade-offs are explicit.
- [ ] Policy or principle references are relevant.
- [ ] Security or compliance concerns are not hand-waved away.

## Result

- [ ] Pass
- [ ] Needs revision

## Notes

[Record what was correct, what was missing, and what should change in the corpus or adapter.]
