---
name: credit-risk-model-migration
description: Document, rebuild in Python and validate a legacy R or SAS credit-risk model with four agents and four human approval gates (Discover, Document, Redevelop, Validate). Use when the user wants to migrate, reverse-engineer the documentation of, or independently validate a legacy credit scoring / PD model. Research use only, never production approval.
---

# Credit-risk model migration

This skill drives the pipeline in https://github.com/Tarnished488/credit-risk-model-migration-agents.
You run the stages and show the results. The human makes every gate decision.

## Hard rules

- **Never decide a gate yourself.** Before any `review` command, show the user what the gate covers and ask for their decision (approve or reject), their reviewer name and their notes. Use their words. Do not fill in a reviewer name or notes for them.
- **Never get around the pipeline's own blocks**: gate 3 only approves a passed parity run, and gate 4 blocks red findings. If the user wants to override one, tell them it cannot be done.
- **Approval means research use only.** Never describe a result as approved for production.
- **Data leaves the machine only with `--llm`.** In that mode, source code, documents and column headers go to the endpoint in `.env`. Feature rows do not. Before the first `--llm` run, tell the user this and get their OK. Without `--llm` everything runs offline on hand-written baselines.

## Setup

1. Find the repo: a folder with `src/pipeline.py` and `config/pipeline.json`. If there is none, ask the user before cloning:
   `git clone https://github.com/Tarnished488/credit-risk-model-migration-agents`
2. Run everything from the repo root. Install once: `python -m pip install -r requirements.txt`. Python 3.10+.
3. Check it works: `python -m src.pipeline status`.
4. For `--llm` mode, the user writes `.env` themselves (`LLM_BASE_URL`, `LLM_MODEL`, `LLM_API_KEY`, any OpenAI-compatible endpoint). Never read their key back or print it.

## Adding the user's own model

1. Put its files in `legacy_models/<group>/` (`.R`, `.Rmd`, `.sas`, `.py`, `.ipynb`, `.md`, `.txt`, `.json`, `.csv`, `.docx`, `.pdf`). Use one folder per model. Add a `DATA_README.md` that describes the data.
2. Add it to `config/pipeline.json` under `models`:
   - Document only: `"<group>": {"redevelop": null}`. The pipeline stops after gate 2.
   - Full rebuild: this needs the training data and the reference outputs exported from the original R/SAS run. Copy the shape of the `gmsc_probit` entry (`data`, `reference`, `tier` = `inference` or `reestimation`). `scripts/gmsc_probit_export.R` shows the reference export format.

## The loop

```bash
python -m src.pipeline run --model <group> [--llm]   # runs until the next gate, an error, or the end
python -m src.pipeline status --model <group>
```

When `run` stops at a gate, open the files for that stage under `artifacts/<stage>/` and summarise them for the user. Then ask for a decision.

| Gate | Show the user | The user checks |
|---|---|---|
| 1 (Discover) | the model's record in `inventory.json`: each field, its cited source lines, the unknowns | each field against the source; corrections go in with `--correct FIELD=VALUE` |
| 2 (Document) | the six-chapter document and `consistency_report.json` (inconsistent or unverifiable claims first) | the claims against the source; edits and open items need `--resolution-notes` |
| 3 (Redevelop) | `ir.json`, `new_model.py`, the tests, `parity_result.json` (max difference, retries) | the IR and code against the legacy source and the approved document |
| 4 (Validate) | the ratings (red/amber/green), the metrics, the report; amber items first | the findings; amber items and limitations need `--resolution-notes` |

Record the decision:

```bash
python -m src.pipeline review --model <group> --reviewer "<their name>" \
  --decision approve|reject --notes "<their notes>" [--resolution-notes "..."] [--correct FIELD=VALUE]
```

- A rejection reruns the stage on the next `run`.
- At gate 3 or 4, if the root cause is a wrong document, add `--return-to-review1 --issue "<what looks wrong>"`.
- If a later stage shows an earlier approval was wrong: `python -m src.pipeline revoke --model <group> --reviewer "..." --reason "..."`.
- If `run` reports an error, show the user the `last error` from `status`. Do not retry in a loop.

## Wrap-up

When the pipeline is done, give the user the final status, the overall rating, and where the Word report is (under `artifacts/validate/`). Every gate decision and LLM call is in the artifacts as an audit trail. Point the user to it instead of retelling it.

A browser console does the same steps: `streamlit run src/ui/app.py`.
