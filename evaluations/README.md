# Evaluation Kit

This folder contains a lightweight test kit for validating the EA Council refactor.

## Goals

Use these evaluations to test:
- routing correctness
- impact-level classification
- use of the portable `core/` structure
- output-shape selection
- reasoning quality and policy grounding

## Structure

- `requests/`: one request per scenario
- `expectations/`: expected routing and output characteristics per scenario
- `checklists/`: manual validation criteria
- `runs/`: optional place to store actual outputs from manual or Codex runs

## Recommended Workflow

1. Pick a scenario from `requests/`.
2. Ask Codex to evaluate it using the EA Council skill or the `core/` corpus.
3. Save the result under `runs/` if you want traceability.
4. Compare the result against the matching file in `expectations/`.
5. Use `checklists/manual-validation.md` to score the output.

## Minimum Pass Criteria

A scenario passes when:
- impact level is plausible
- expected domain agents are engaged
- expected cross-cut agents are engaged when required
- the output shape matches the scenario
- the response cites relevant principles, policies, or standards
- the response does not invent LeanIX or ServiceNow facts

## Suggested Prompt

```text
Use the EA Council knowledge in this repository to assess the following request.
Follow the council routing and output rules from `core/`.
State the impact level, the domains engaged, any cross-cut agents engaged, and then produce the appropriate output.
Do not invent LeanIX or ServiceNow facts if none are provided.

[paste scenario here]
```
