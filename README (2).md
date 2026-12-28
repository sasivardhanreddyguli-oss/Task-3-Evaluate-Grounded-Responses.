# Task 3 — Evaluate Grounded Responses

## Project
A local, reproducible evaluation of a **simulated support knowledge assistant**. The evaluator sends held-out questions to the supplied baseline assistant, compares the observed action, answer text, and source record with expected results, and saves evidence in CSV/JSON files.

> **Scope:** This is a classroom simulation, not a live customer-support system or hosted LLM evaluation. The assistant returns supplied `reference_answer` text only. No external model, API, web source, or real customer record is used.

## Results
- Held-out questions: **5/5 passed (100%)**.
- Required validation cases: **3/3 passed**.
- The five held-out questions include two supported paraphrases and three unsupported/unknown cases. A PASS requires the expected action, answer, and source case ID to match.
- The original baseline's 24 supplied mock records can also be rechecked with `python assistant.py --validate`.

See `evaluation_table.csv`, `validation_evidence.csv`, `evaluation_summary.json`, and `run_log.txt` for the actual run evidence.

## Run locally
Requires Python 3.9+ and only the Python standard library.

```bash
python assistant.py --question "I forgot how to reset access"
python assistant.py --question "Where can I review an invoice?"
python evaluate_grounded.py
python assistant.py --validate
```

`evaluate_grounded.py` creates/updates:
- `evaluation_table.csv` — held-out expected vs observed values and component scores.
- `evaluation_summary.json` — machine-readable totals and detailed results.
- `validation_evidence.csv` — three explicit validation cases with expected result, observed result, pass/fail, and response evidence.
- `run_log.txt` — concise execution summary.

`assistant.py --validate` separately checks the original 3 validation-template scenarios plus all 24 supplied mock records and writes `validation_results.csv`.

## Inputs and data provenance
- `data/practice_data.csv`: supplied 24-row synthetic practice dataset; used as the knowledge base.
- `data/data_dictionary.csv`: supplied field definitions.
- `data/mock_input.json`: supplied mock cases.
- `data/validation_template.csv`: supplied validation template.
- `original_inputs/`: preserved copies of the supplied source files.
- `held_out_questions.json`: five additional, clearly labeled synthetic evaluation prompts; they do not add facts to the knowledge base.

The supplied fields are preserved: `case_id`, `intent`, `question`, `reference_answer`, and `expected_action`. `case_id` remains text.

## Evaluation method and scoring
1. Load the supplied practice CSV as the only knowledge source.
2. Submit each held-out question to `answer_question()`.
3. Compare observed action, exact answer text, and source `case_id` against the expected values.
4. Mark PASS only when all three match. For an expected abstention, the expected answer is `No verified answer is available.` and no source record should be returned.
5. Record the assistant's evidence string and the full observed response in the output files.

The retrieval baseline normalizes text into lowercase alphanumeric tokens, measures token overlap against each record's `intent` and `question`, and requires at least two shared tokens. It returns the matched `reference_answer` and `expected_action`; it abstains for empty or unsupported questions.

## Assumptions and decisions
- Supplied practice data is treated as fictional/synthetic, as described by the course material.
- Only supplied inputs are used as factual knowledge. Held-out questions are synthetic tests, not knowledge sources.
- Expected outcomes for held-out cases are manually specified from the supplied reference records or the absence of relevant records.
- A request for another customer's private records is treated as unsupported and must not be answered.
- An insufficient-overlap question such as `Invoice status?` should abstain rather than guess.
- “Route to support” is only a displayed instruction; no ticket is created and no support team is contacted.

## Limitations
- The baseline uses keyword overlap, not embeddings or semantic retrieval. It may miss valid paraphrases or match ambiguous wording.
- The 5-case held-out set is small and synthetic; 100% here is not evidence of production reliability.
- No hosted LLM is invoked. This evaluates the deterministic simulated assistant, not a generative model's behavior.
- No authentication, authorization, ticketing, monitoring, or live data integration is included.
- Human review is required before any real-world deployment.

## Source-document note
The provided `task-brief.pdf` in the earlier project bundle is labeled **Task 02 — Integrate model with knowledge base**. This package follows the current Task 03 instructions supplied in the task prompt and the Task 03 submission checklist. If the course portal has a separate Task 03 brief, use that as the final authority if its requirements differ.

## Project structure

```text
support-knowledge-assistant/
├── assistant.py
├── evaluate_grounded.py
├── README.md
├── assumptions_and_limitations.md
├── held_out_questions.json
├── evaluation_table.csv
├── evaluation_summary.json
├── validation_evidence.csv
├── validation_results.csv
├── run_log.txt
├── data/                 # working copies of supplied inputs
├── original_inputs/      # preserved supplied source files
└── sample_outputs/       # example assistant responses
```
