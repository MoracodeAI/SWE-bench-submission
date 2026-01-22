# Moracode SWE-bench Verified bundle — Claude Opus 4.5 (AWS Bedrock)

This folder is a **self-contained bundle** of Moracode’s artifacts for a SWE-bench Verified run, plus the official SWE-bench evaluation summary that was produced from the exported predictions.

- **Model label:** `Claude Opus 4.5` 
- **Dataset:** `princeton-nlp/SWE-bench_Verified` (`test` split; 500 instances)

## Folder layout (what’s in here)

```
.
├── README.md
├── bundle_manifest.json
├── predictions.jsonl
├── evaluation/
│   └── moracode-bedrock-claude-opus-4-5-2.moracode-run-007.json
└── repos/
    ├── django__django/
    │   └── django__django-*/   (one folder per SWE-bench instance_id)
    │       ├── agent_stream.jsonl
    │       ├── approvals.jsonl
    │       ├── instance.json
    │       ├── patch.diff
    │       └── prompt.txt
    └── … (other repos)
```

This bundle includes **498 instance directories** under `repos/…` (two SWE-bench instances are missing; see “Missing instances”).

## Results (counts + percentages)

Source of truth: `evaluation/moracode-bedrock-claude-opus-4-5-2.moracode-run-007.json`.

| Metric | Count | % of 500 | Meaning |
| --- | ---: | ---: | --- |
| Total instances (dataset) | 500 | 100.0% | SWE-bench Verified test split |
| Submitted predictions | 498 | 99.6% | Lines in `predictions.jsonl` exported for evaluation |
| Resolved | 379 | 75.8% | Patch fixed the issue in harness evaluation |
| Unresolved | 119 | 23.8% | Patch applied but did not fix all required tests |
| Error | 0 | 0.0% | Harness could not evaluate (e.g., patch apply/runtime error) |
| Empty patch | 0 | 0.0% | Prediction had no diff (skipped unless include_empty) |
| Incomplete / missing | 2 | 0.4% | No prediction submitted for this instance_id |
| Completed evaluations | 498 | 99.6% | resolved+unresolved+empty_patch (errors excluded) |

| Outcome (among submitted) | Count | % of submitted |
| --- | ---: | ---: |
| Resolved | 379 | 76.1% |
| Unresolved | 119 | 23.9% |
| Error | 0 | 0.0% |
| Empty patch | 0 | 0.0% |

### Results by repository

Repo key format in this bundle uses `owner__repo` (slashes replaced with `__`).

| Repo | Total | Resolved | Unresolved | Error | Incomplete | Resolved % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| django__django | 231 | 182 | 48 | 0 | 1 | 78.8% |
| sympy__sympy | 75 | 51 | 23 | 0 | 1 | 68.0% |
| sphinx-doc__sphinx | 44 | 26 | 18 | 0 | 0 | 59.1% |
| matplotlib__matplotlib | 34 | 27 | 7 | 0 | 0 | 79.4% |
| scikit-learn__scikit-learn | 32 | 30 | 2 | 0 | 0 | 93.8% |
| astropy__astropy | 22 | 13 | 9 | 0 | 0 | 59.1% |
| pydata__xarray | 22 | 19 | 3 | 0 | 0 | 86.4% |
| pytest-dev__pytest | 19 | 17 | 2 | 0 | 0 | 89.5% |
| pylint-dev__pylint | 10 | 5 | 5 | 0 | 0 | 50.0% |
| psf__requests | 8 | 7 | 1 | 0 | 0 | 87.5% |
| mwaskom__seaborn | 2 | 1 | 1 | 0 | 0 | 50.0% |
| pallets__flask | 1 | 1 | 0 | 0 | 0 | 100.0% |

### Missing instances

No predictions were submitted for:

- `django__django-14011`
- `sympy__sympy-23413`

## How the SWE-bench test was performed (workflow)

This run was executed by the Moracode agent via Moracode’s gRPC API. The produced patches were exported to `predictions.jsonl` and evaluated by the external SWE-bench harness; the resulting summary is included under `evaluation/` (the harness/evaluation scripts are not part of this repository).

## What each top-level file means

### `predictions.jsonl`

This is the **submission file** that the SWE-bench harness evaluates. Format: JSON Lines, one object per instance:

```json
{"instance_id":"…","model_name_or_path":"moracode-bedrock-claude-opus-4-5-2","model_patch":"diff --git …"}
```

Notes:

- `model_patch` is a unified diff (git-style) intended to apply cleanly to the instance’s `base_commit`.
- `model_name_or_path` is a label used for reporting; it does not affect scoring.

### `evaluation/moracode-bedrock-claude-opus-4-5-2.moracode-run-007.json`

The SWE-bench evaluation summary (schema version 2). Key fields:

- `total_instances`: dataset size (500)
- `submitted_instances`: number of predictions provided (lines in `predictions.jsonl`)
- `resolved_instances`, `unresolved_instances`, `error_instances`, `empty_patch_instances`
- `*_ids`: lists of `instance_id` values per category
- `incomplete_ids`: instances with **no submission**

Important nuance:

- `completed_instances` counts only `resolved + unresolved + empty_patch`. Instances in `error` are *submitted* but not *completed*.

## What each per-instance file means (`repos/<repo>/<instance_id>/…`)

Every instance directory in this bundle contains the same 5 artifacts:

| File | Produced by | Purpose |
| --- | --- | --- |
| `prompt.txt` | runner | The final prompt sent to Moracode for this instance (template filled with the issue text and optional hint/tests sections). |
| `instance.json` | runner | The SWE-bench instance payload (repo, base_commit, problem statement, hints, FAIL_TO_PASS/PASS_TO_PASS lists, plus the gold `patch` and `test_patch`). |
| `agent_stream.jsonl` | Moracode | Chronological stream of the agent’s messages and tool activity during the solve. |
| `approvals.jsonl` | Moracode | Audit log of auto-approved tool actions (commands + file edits). |
| `patch.diff` | runner | The final git diff from the working tree after the solve; this is what gets exported into `predictions.jsonl`. |

### `instance.json` (what’s inside)

This is the most important “ground truth” metadata for reproducing evaluation. Typical keys include:

- `instance_id`: e.g. `django__django-11049`
- `repo`: e.g. `django/django`
- `base_commit`: git SHA pinned by the benchmark
- `problem_statement`: issue description (used to build the prompt)
- `hints_text`: additional hint text (may be empty / may be excluded from prompts depending on config)
- `test_patch`: patch that adds or changes tests for the benchmark (the harness applies this before the model patch)
- `FAIL_TO_PASS` / `PASS_TO_PASS`: test selectors used by SWE-bench Verified

### `agent_stream.jsonl` (how to read it)

Format: JSON Lines. Each line is a small record like:

```json
{"ts":"…","kind":"message","text":"__tool_used__ [command] Command completed (exit_code=0): …"}
```

Common `text` prefixes:

- `__progress__ …` — high-level status updates (including “Thinking (turn N/200)”).
- `__tool_used__ […] …` — tool usage and tool output summaries.
- `__Error__ …` — errors returned by the model provider or tool layer.

Common tool tags inside `__tool_used__`:

- `[read-only]` — listing files, reading files, searching code, etc.
- `[write]` — file modifications / file creation.
- `[command]` — shell commands executed in the solve container (often includes `exit_code` and a working directory).
- `[planning]` — “todo list” updates in Moracode’s UI model.

### `approvals.jsonl` (audit trail for actions)

Moracode ran with auto-approval enabled (`moracode.auto_approve: true`), but it still records approvals for auditability.

Each line contains:

- `ts`, `approval_id`
- `type` and a human-readable `title`
- `description` (often includes a risk label)

Observed `type` mapping in this bundle:

- `0`: create a new file
- `1`: modify an existing file
- `2`: execute a shell command

## Quick “how do I inspect one instance?”

1. Pick an instance id from `evaluation/*.json` (e.g. from `unresolved_ids`).
2. Open its folder under `repos/<repo_slug>/<instance_id>/`.
3. Read in this order:
   1) `prompt.txt` (what was asked)
   2) `patch.diff` (what was changed)
   3) `agent_stream.jsonl` (why the agent did it + what commands ran)
   4) `approvals.jsonl` (audit list of actions)
   5) `instance.json` (benchmark metadata: base_commit, tests, gold patch)
