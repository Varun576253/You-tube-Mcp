# Stage 3 testing plan and results

Tests run offline with synthetic fixtures and mocked YouTube responses. The scheduled live-read workflow has a separate quota budget and requires operator configuration.

## Test plan

| Coverage | Test cases and evidence |
| --- | --- |
| Unit | [Scoring, identifiers, durations, and playlist constraints](../tests/test_core.py) |
| Provider integration | [Responses, scopes, token refresh and revocation, provider errors, and quota limits](../tests/test_provider.py) |
| MCP system | [FR-1 video similarity, FR-2 channel similarity, FR-3 recommendations, FR-4 library analysis, and FR-5 playlist preview and gated creation](../tests/test_mcp.py) |
| Negative and security | [Malformed inputs, missing records, quota preflight, partial operations, operation replay, and approval failures](../tests/test_regressions.py) · [MCP prompt injection and approval tests](../tests/test_mcp.py) |
| Regression tracking | [Defect log](defects.md) · [Requirement-to-test mapping](traceability.md) |

## Execution results

| Run | Result |
| --- | --- |
| GitHub offline engineering workflow on baseline `fdc0d3a`, 2 December 2026 | Build, lint, tests, coverage thresholds, vault and skill validation, and secret scans passed. [GitHub Actions](https://github.com/Varun576253/YouTube-Mcp/actions/runs/46926699342) |
| Windows rerun on baseline `fdc0d3a`, Python 3.14.10 | 155 tests passed, 97.18% line coverage, and all branch thresholds passed. The run emitted SQLite resource warnings. |
| Local submission-alignment copy, Python 3.14.10 | 155 tests and all 10 skill scenarios passed, with 97.18% line coverage and all branch thresholds met. The run emitted SQLite resource warnings. |
| Scripted MCP fixture demo | Three videos totaling 19 minutes fit the two-hour total and 20-minute per-video caps. The server refused creation without approval. [Demo transcript](evidence/mcp_demo_20261121_final.json) |
| Scheduled live metadata read on `fdc0d3a`, 7 December 2026 | Skipped. [GitHub Actions](https://github.com/Varun576253/YouTube-Mcp/actions/runs/47829105133) |

## Skill evaluations

Ten scenarios passed in the Windows baseline evaluation. The [recorded fixture results](evidence/skills_20261121_final.json) include the five video-to-playlist cases covering success, rejection, missing seed, infeasible constraints, and partial insertion. The remaining cases exercise ingest, refine, query, and healthy and broken local setups. Successful fixture writes use synthetic consent.

## Reproduce locally

Run these commands from the repository root after installing the locked environment.

```powershell
.\.venv\Scripts\python.exe -m pytest -q --cov=youtube_mcp --cov-branch --cov-report=json:tmp/coverage.json
.\.venv\Scripts\python.exe scripts/check_coverage.py tmp/coverage.json
.\.venv\Scripts\python.exe scripts/evaluate_skills.py --include-local-check --output tmp/skills.json
```

See the [Stage 3 review](../brain/projects/youtube-mcp/stage-3-review.md) for engineering findings and pending human sign-off.
