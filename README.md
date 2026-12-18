# SOC Analyst AWS Demo

A local Security Operations Center (SOC) dashboard for triaging cyber threat intelligence (CTI) reports. Paste an incident excerpt, upload a text or PDF report, or run the built-in sample to extract indicators, map relevant MITRE ATT&CK techniques, and save a case for later review.

![SOC dashboard showing investigation metrics and quick actions](docs/screenshots/dashboard.jpg)

## Run locally

With Docker and Docker Compose available, run this from the repository root.

```bash
docker compose up --build -d
```

Open [the dashboard](http://localhost/) or [the health endpoint](http://localhost/api/v1/health). The supplied Compose file maps host port 80 to container port 8000.

To run directly with Python 3.12 from the repository root:

```bash
python -m pip install -r backend/requirements.txt
python -m uvicorn backend.app.main:app --host 127.0.0.1 --port 8000
```

Open [the dashboard on port 8000](http://127.0.0.1:8000/) or [the OpenAPI interface](http://127.0.0.1:8000/docs).

## Walk through an investigation

1. Click **Run demo case**. The sample describes suspicious PowerShell activity and produces a saved investigation.
2. In **Analyze CTI**, review the extracted indicators, ATT&CK mappings, severity, evidence excerpts, and suggested analyst actions. Use **Analyze evidence** to try your own text or upload a report.
3. Open **Investigations** to revisit the saved case.
4. Open **MITRE ATT&CK**, search for `PowerShell`, and review technique `T1059.001`.

### CTI analysis

![Demo report showing risk, extracted indicators, ATT&CK mappings, and evidence](docs/screenshots/cti-investigation.jpg)

### Investigation history

![Investigation history showing the saved demo case](docs/screenshots/investigation-history.jpg)

### ATT&CK technique lookup

![MITRE ATT&CK search result for PowerShell technique T1059.001](docs/screenshots/mitre-search.jpg)

## How it works

| Component | Role |
| --- | --- |
| Browser dashboard | Serves the analyst workflow and renders results returned by the API. |
| FastAPI and pypdf | Accept pasted text and uploaded reports. PDF extraction uses the document's text layer. |
| Analysis engine | Extracts IPv4 addresses, URLs, domains, emails, and MD5, SHA-1, and SHA-256 hashes. Uses keywords to map a small ATT&CK catalog and rank excerpts from the input report. |
| SQLite | Stores investigation summaries, indicators, technique mappings, and selected evidence. |
| Optional Ollama | Generates an assessment using `phi3` when Ollama is reachable from the backend at `127.0.0.1:11434`. The standard analysis works without a model. |

Risk scores and ATT&CK matches are heuristic. Review the source evidence before acting on recommendations. The supplied app has no authentication and is designed for a local demo. Compose stores the SQLite file inside the container, so recreating that container can remove its case history. The packaged GitHub Actions workflow builds the image and exercises the health, dashboard, demo case, and ATT&CK search endpoints.

## Credits

This repository contains the CAI SOC Analyst local demo from the supplied project archive. The archive's original README referenced the upstream [SOC-Analyst-AWS-Demo project](https://github.com/AbbhhiramJ/SOC-Analyst-AWS-Demo).
