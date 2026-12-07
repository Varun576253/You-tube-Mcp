# YouTube Video Intelligence MCP

Team Mega Knight built a Python Model Context Protocol (MCP) server for finding related educational videos and channels, recommending videos, analyzing available library metadata, and preparing playlists that fit a time or language constraint. The server checks constraints, tracks quota, and requires approval of the exact playlist preview before account writes.

[Project repository](https://github.com/Varun576253/YouTube-Mcp) · [Team](docs/team.md) · [Requirements](docs/software_requirements.md) · [Project status](PROJECT_STATUS.md)

## Stage 2 design

- [Architecture, UML, and data model](docs/architecture.md) and [rendered diagrams](docs/diagrams/)
- [Architecture decision records](docs/adr/)
- [brain-refine](skills/brain/brain-refine/SKILL.md), [brain-query](skills/brain/brain-query/SKILL.md), and [local-check](skills/local-check/SKILL.md)
- [Second Brain index](brain/index.md), [vault log](brain/log.md), and [Stage 2 review](brain/projects/youtube-mcp/stage-2-review.md)

## Stage 3 testing

- [Automated tests](tests/) and [testing plan and results](docs/testing.md)
- [Video-to-playlist skill](skills/video-to-playlist/SKILL.md) and [skill evaluation results](docs/evidence/skills_20261121_final.json)
- [Defect log](docs/defects.md), [traceability matrix](docs/traceability.md), and [Stage 3 review](brain/projects/youtube-mcp/stage-3-review.md)

## Run the project on Windows

Install Python 3.12 or newer, then run these commands from the repository root in PowerShell.

```powershell
.\scripts\setup.ps1
.\.venv\Scripts\python.exe scripts/local_check.py --output tmp/local-check.json
.\.venv\Scripts\python.exe scripts/demonstrate_mcp.py --output tmp/mcp-demo.json
```

The setup script installs the locked dependencies and generates client configuration under `tmp/client/`. See the [setup guide](docs/run_on_this_laptop.md) and [MCP contract](docs/api.md).

All five workflows are exercised using synthetic fixtures. The official YouTube Data API adapter is tested with mocks. Live derived features and live playlist writes remain gated. The [live release checklist](docs/live_release_handoff.md) records the requirements for enabling them.

The original source materials are preserved in [inputs](inputs/). The developer handover is a historical snapshot.
