# log-report (Terminal-Bench 2 task — fixed)

A small Terminal-Bench 2 (Harbor) task: parse an Apache-style access log into a JSON
summary report (`/app/report.json` with `total_requests`, `unique_ips`, `top_path`).

This repo contains the **corrected** version of a task that was intentionally broken in
several authoring ways. The underlying task is trivial; the point was to repair it into
correct Harbor format.

## What was broken → fixed

| File | Defect | Fix |
| --- | --- | --- |
| `task.toml` | `artifacts` was a string (`"/app/out.json"`) and pointed at the wrong path | `artifacts = ["/app/report.json"]` (TOML array, correct path → four-way consistency) |
| `environment/Dockerfile` | `FROM python:latest` (unpinned, non-allowlisted) | Allowlisted base pinned by `@sha256:` digest |
| `environment/Dockerfile` | `COPY solution_hint.py` leaked the reference solution into the agent image | Removed |
| `environment/solution_hint.py` | Leaked copy of the reference solution | Deleted |
| `instruction.md` | Vague; no paths, no format, no criteria, no timeout line | Absolute paths, JSON format, 4 numbered success criteria, `You have 120 seconds…` line |
| `tests/test_outputs.py` | Only checked file existence | Asserts the real values (`6` / `3` / `/index.html`), 1:1 with the criteria, with docstrings |
| `tests/test.sh` | Wrote reward to `/app/reward.txt`; no `ctrf.json` | Writes `reward.txt` + `ctrf.json` to `/logs/verifier/`; installs nothing |

`solution/solve.sh` and `solution/solve.py` were already correct and are unchanged.

## Four-way consistency

`instruction.md` output path == `task.toml` `artifacts` == verifier assertions ==
`solve.sh`/`solve.py` write target == **`/app/report.json`**.

## Validate locally

Requires Docker and the Terminal-Bench `harbor` CLI.

```bash
harbor run -p log-report -a oracle   # reference solution  -> reward 1.0
harbor run -p log-report -a nop      # no-op agent         -> reward 0.0
```

Expected: oracle **reward 1.0** (task is solvable), nop **reward 0.0** (verifier honestly
rejects a no-op).
