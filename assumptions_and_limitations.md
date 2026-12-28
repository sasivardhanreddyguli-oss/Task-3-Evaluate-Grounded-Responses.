# Assumptions, decisions, and limitations

## Decisions
- Use the supplied synthetic `practice_data.csv` as the only factual knowledge base.
- Preserve all five source fields and keep `case_id` as text.
- Evaluate five new, synthetic held-out questions: two supported paraphrases and three unsupported/unknown prompts.
- Score each held-out response on three dimensions: action, exact answer, and source case ID. All must match for PASS.
- Require at least two shared tokens for retrieval. Abstain when evidence is insufficient.
- Never invent policy details or disclose another user's records.
- Simulate support routing as text only; no ticket or real support contact occurs.

## Assumptions
- Supplied records are fictional practice examples.
- Expected held-out outcomes are defined from the supplied reference answers and the lack of supporting records for unknown requests.
- Held-out prompts test the assistant; they are not added to the knowledge base.

## Limitations
- Token-overlap retrieval is not semantic search and may fail on paraphrases or ambiguous questions.
- Five held-out cases are too few to establish broad reliability. The 100% result applies only to this small test set.
- No generative model/API is called; the evaluation is of a deterministic local simulation.
- No authentication, access control, ticketing, monitoring, or production integration is implemented.
- A human should review this approach before any real use.

## Evidence note
`evaluation_table.csv` contains the held-out test results. `validation_evidence.csv` contains three validation cases with expected result, observed result, and full response evidence. `run_log.txt` records the run totals.
