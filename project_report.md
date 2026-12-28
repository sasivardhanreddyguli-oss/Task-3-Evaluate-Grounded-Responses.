# Project report — Evaluate Grounded Responses

## Objective
Evaluate whether the simulated support assistant answers from supplied reference records, routes supported billing questions, and abstains when evidence is missing or insufficient.

## Method
The existing local assistant retrieves a practice-data row using token overlap across the supplied `intent` and `question` fields. It requires at least two shared tokens. For a supported match, it copies the supplied `reference_answer` and `expected_action`; otherwise it abstains. Five additional synthetic held-out prompts were tested. Each response was scored against its expected action, exact answer, and source case ID.

## Results
- Held-out evaluation: 5/5 PASS (100%) on this five-question test set.
- Validation evidence: 3/3 PASS (normal supported input, empty input, unsupported question).
- Baseline regression: 27/27 PASS (three template cases plus 24 supplied mock cases).

The evaluation table and detailed evidence are provided as CSV/JSON outputs. These results are limited to the defined synthetic test cases and do not establish production performance.

## Decisions
Only the supplied synthetic practice dataset was used as factual knowledge. Held-out prompts were synthetic tests and were not added to the knowledge base. The assistant abstains when the evidence threshold is not met and does not invent policy details. Routing is represented as a text instruction only.

## Limitations
This is a deterministic local simulation, not a hosted LLM or production RAG system. Token overlap may miss paraphrases or match ambiguous questions. The held-out sample is small, and there is no authentication, ticketing, monitoring, or real support integration.
