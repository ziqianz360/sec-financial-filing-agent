# SEC financial filing agent

**When is there enough evidence in a filing to calculate a financial metric?** Our team built a Streamlit application that checks the company, period and accounting concept behind each figure. If the evidence is insufficient, the agent can decline to answer.

[Workflow implementation](src/financial_filing_agent/graph/workflow.py) · [Evaluation cases](evaluation/cases) · [Matched results](reports/presentation-2026-12-08/MAIN_VS_FINAL_CASES.csv)

## What changed in review

| Outcome | Baseline | Final workflow |
| --- | ---: | ---: |
| Correct answer | 50 | 78 |
| Correct abstention | 35 | 42 |
| Unexpected abstention | 11 | 0 |
| Operational error | 24 | 0 |
| **Total requests** | **120** | **120** |

The same 120 requests were evaluated for each version. The set includes repeated requests to check consistency. These counts describe this benchmark only.

## How a question moves through the system

```mermaid
flowchart LR
    A[Question] --> B[Plan metric]
    B --> C[Find filing evidence]
    C --> D{Evidence sufficient?}
    D -->|Yes| E[Calculate in Python]
    D -->|Retry| F[Correct search]
    F --> C
    D -->|No recovery left| G[Abstain]
```

LangGraph coordinates the planner, verifier and corrector using one local Qwen model. Retrieval combines text matching, financial tags and FinBERT embeddings. Python handles the [registered formulas](src/financial_filing_agent/config/formulas.py).

Team project on agentic AI risk management. Original source revision `abd87de` on `codex/mandatory-agent-review`.

## Setup

From the repository root, create a virtual environment with Python 3.11 or 3.12.

    python -m venv .venv

Activate it with `.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` on macOS/Linux. Then run:

    python -m pip install -e ".[dev]"
    python -m evaluation.runner
    python -m pytest -q -m "not live" --basetemp artifacts/pytest-temp

Use a dedicated temporary directory as shown. Pytest clears that directory on subsequent runs.

Installation requires internet access and includes PyTorch. The scripted demo needs no model downloads or SEC connection after installation. Expect SUCCESS, SUCCESS after recovery, and INSUFFICIENT_EVIDENCE. It tests routing only. Run commands from this directory so evaluation and fixtures are available.

## Live analysis

Install Ollama and start its service (use `ollama serve` separately if needed). Run:

    ollama pull qwen2.5:latest
    python -m streamlit run app.py

In Analysis, use the included evaluation/fixtures/apple_2025_10k.html and ask: How did total net sales change from FY2024 to FY2025? Alternatively run `python -m evaluation.live_demo --scenario success`. FinBERT downloads from Hugging Face on first use. Disabling Qwen still requires FinBERT. The evaluated Qwen model was 7.6B, Q4_K_M. The latest tag can change. For ticker lookup, copy .env.example to .env and set FFA_SEC_USER_AGENT to a real project name and contact email. Outputs go under artifacts/.

## Evaluation

Open Evaluation, inspect Rules and metrics, then Prepare and run. Prepare the registered benchmark with SEC contact details and internet access. Select companies, metrics, modes and groups. Use Check inputs only before running. Keep filing bytes unchanged. Inspect case traces under Saved results. Expected answers stay outside inference.

The included MAIN_VS_FINAL_CASES.csv summarizes 120 matched requests per version. Repeats test consistency. Model weights, full filing corpus, historical runs, separate comparison checkouts and caches are excluded. Historical report builders and comparison scripts require their original external inputs. This submission uses English Unicode test strings and a path-neutral notebook snapshot. Production logic is unchanged.

<details>
<summary>File guide</summary>


pyproject.toml defines dependencies and the CLI. requirements-lock.txt records environment versions. config/research.json and comparison-settings.example.json describe research and comparison settings. evaluation/cases contains case definitions and references; evaluation/fixtures contains sample filings and notebook checks. Each __init__.py marks a package. The other Python files are listed below.

- `app.py` — Launch Streamlit.
- `evaluation/acquire_corpus.py` — Fetch benchmark filings.
- `evaluation/batch_runner.py` — Execute evaluation batches.
- `evaluation/cases.py` — Define benchmark requests.
- `evaluation/common_scoring.py` — Align source facts across versions for grading.
- `evaluation/comparison.py` — Coordinate paired runs.
- `evaluation/comparison_worker.py` — Execute requests in an isolated version.
- `evaluation/doubles.py` — Simulate model and retrieval responses.
- `evaluation/fixtures.py` — Locate test inputs.
- `evaluation/integrity.py` — Check source hashes.
- `evaluation/live_demo.py` — Exercise real local models.
- `evaluation/metrics.py` — Grade and aggregate outcomes.
- `evaluation/review_double.py` — Simulate review decisions.
- `evaluation/review_fact_identities.py` — Inspect reference fact identities.
- `evaluation/run_mandatory_review.py` — Run mandatory review benchmark.
- `evaluation/runner.py` — Demonstrate three scripted outcomes.
- `evaluation/workbench.py` — Manage evaluation selections and saved batches.
- `reports/build_project_encyclopedia.py` — Generate project documentation.
- `reports/midterm/build_evidence_index.py` — Index midterm run evidence.
- `reports/presentation-2026-12-08/build_supporting_material.py` — Build presentation comparisons.
- `scripts/freeze_development.py` — Capture development configuration.
- `src/financial_filing_agent/agents/corrector.py` — Propose bounded recovery actions.
- `src/financial_filing_agent/agents/planner.py` — Map questions to registered tasks.
- `src/financial_filing_agent/agents/verification_contract.py` — Define review checks and allowed citations.
- `src/financial_filing_agent/agents/verifier.py` — Review proposed evidence.
- `src/financial_filing_agent/cli.py` — Run analysis from a terminal.
- `src/financial_filing_agent/config/financial_concepts.py` — Define component vocabulary.
- `src/financial_filing_agent/config/formulas.py` — Register formulas and inputs.
- `src/financial_filing_agent/config/prompts.py` — Supply role instructions.
- `src/financial_filing_agent/config/settings.py` — Load runtime options.
- `src/financial_filing_agent/graph/routing.py` — Choose graph transitions.
- `src/financial_filing_agent/graph/workflow.py` — Assemble LangGraph nodes.
- `src/financial_filing_agent/models/finbert.py` — Encode financial text.
- `src/financial_filing_agent/models/local_decoder.py` — Call Ollama and validate responses.
- `src/financial_filing_agent/retrieval/finbert_retriever.py` — Score semantic similarity.
- `src/financial_filing_agent/retrieval/hybrid_retriever.py` — Combine semantic, lexical and tag scores.
- `src/financial_filing_agent/retrieval/lexical_retriever.py` — Match wording.
- `src/financial_filing_agent/retrieval/sufficiency.py` — Assess search coverage.
- `src/financial_filing_agent/schemas/evidence.py` — Define evidence records.
- `src/financial_filing_agent/schemas/results.py` — Define output records.
- `src/financial_filing_agent/schemas/state.py` — Define shared graph state.
- `src/financial_filing_agent/schemas/task.py` — Define planned requests.
- `src/financial_filing_agent/services/audit.py` — Save decision traces.
- `src/financial_filing_agent/services/cache.py` — Manage cached records and atomic writes.
- `src/financial_filing_agent/services/pipeline.py` — Implement workflow steps and run analysis.
- `src/financial_filing_agent/services/progress.py` — Report execution events.
- `src/financial_filing_agent/tools/calculator.py` — Compute metrics in Python.
- `src/financial_filing_agent/tools/concept_validation.py` — Check accounting meaning.
- `src/financial_filing_agent/tools/evidence_builder.py` — Construct candidate rows.
- `src/financial_filing_agent/tools/filing_loader.py` — Resolve filing sources.
- `src/financial_filing_agent/tools/filing_parser.py` — Parse statement tables.
- `src/financial_filing_agent/tools/html.py` — Process HTML elements.
- `src/financial_filing_agent/tools/input_inventory.py` — Check component and period coverage.
- `src/financial_filing_agent/tools/numeric_parser.py` — Parse financial amounts.
- `src/financial_filing_agent/tools/scope_validation.py` — Check reporting scope.
- `src/financial_filing_agent/tools/sec_client.py` — Retrieve SEC data.
- `src/financial_filing_agent/tools/supporting_filing.py` — Locate supporting filings.
- `src/financial_filing_agent/tools/validation.py` — Enforce acceptance conditions.
- `src/financial_filing_agent/tools/xbrl.py` — Read tagged facts and contexts.
- `src/financial_filing_agent/ui/components.py` — Render analysis details.
- `src/financial_filing_agent/ui/evaluation_page.py` — Configure runs and inspect grades.
- `src/financial_filing_agent/ui/streamlit_app.py` — Manage application navigation and input.
- `tests/test_acceptance_guard.py` — Test acceptance guard behavior.
- `tests/test_application.py` — Test application behavior.
- `tests/test_converted_filing.py` — Test converted filing behavior.
- `tests/test_corpus_acquisition.py` — Test corpus acquisition behavior.
- `tests/test_corrector_recovery.py` — Test corrector recovery behavior.
- `tests/test_early_eligibility.py` — Test early eligibility behavior.
- `tests/test_evaluation_workbench.py` — Test evaluation workbench behavior.
- `tests/test_fact_equivalence.py` — Test fact equivalence behavior.
- `tests/test_finbert.py` — Test FinBERT behavior.
- `tests/test_mandatory_agent_review.py` — Test mandatory agent review behavior.
- `tests/test_metric_workflow.py` — Test metric workflow behavior.
- `tests/test_parser_formats.py` — Test parser formats behavior.
- `tests/test_pilot_evaluation.py` — Test pilot evaluation behavior.
- `tests/test_qwen_modes.py` — Test Qwen modes behavior.
- `tests/test_revenue_basis.py` — Test revenue basis behavior.
- `tests/test_runtime_reliability.py` — Test runtime reliability behavior.
- `tests/test_scope_validation.py` — Test scope validation behavior.
- `tests/test_sources.py` — Test sources behavior.
- `tests/test_ui.py` — Test UI behavior.
- `tests/test_verifier_contract.py` — Test verifier contract behavior.

</details>
