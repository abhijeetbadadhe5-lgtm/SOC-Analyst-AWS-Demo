<div align="center">

# 🛡️ SOC Analyst AWS Demo

### A local workspace for cyber threat intelligence triage and investigation

**Extract indicators · Map MITRE ATT&CK techniques · Review evidence · Track investigations**

![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-API-009688?logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Project status](https://img.shields.io/badge/Status-Local%20Demo-orange)

**[Overview](#overview) · [Features](#key-features) · [Screenshots](#screenshots) · [Architecture](#architecture) · [Setup](#getting-started) · [API](#api-reference)**

</div>

## Overview

**SOC Analyst AWS Demo** is a browser-based Security Operations Center (SOC) workspace for analyzing cyber threat intelligence (CTI). Paste an incident excerpt, upload a text or PDF report, or run the built-in demo case. The dashboard shows extracted indicators of compromise (IoCs), suggested MITRE ATT&CK mappings, a risk score, and evidence for analyst review.

## Key features

| Capability | What the demo provides |
| --- | --- |
| 📄 CTI ingestion | Accepts pasted text and text or PDF uploads. PDF extraction uses the document's text layer. |
| 🔎 Indicator extraction | Finds IPv4 addresses, URLs, domains, emails, and MD5, SHA-1, and SHA-256 hashes. |
| 🎯 ATT&CK mapping | Suggests technique matches from report keywords and provides a searchable technique catalog. |
| 📊 Triage and response | Calculates a heuristic risk score, ranks evidence excerpts, and suggests response actions. |
| 🗂️ Case history | Saves investigations in SQLite and exposes case details and JSON export through the API. |
| 🤖 Optional local assessment | Uses Ollama with `phi3` when reachable from the backend at `127.0.0.1:11434`. The standard analysis works independently of the model. |

## Screenshots

### SOC dashboard

![SOC dashboard showing investigation metrics and quick actions](docs/screenshots/dashboard.jpg)

### CTI investigation

![Demo case showing the risk score, extracted indicators, ATT&CK mappings, and ranked evidence](docs/screenshots/cti-investigation.jpg)

| Investigation history | MITRE ATT&CK search |
| :---: | :---: |
| ![Saved demo case with severity and risk score](docs/screenshots/investigation-history.jpg) | ![PowerShell search result for technique T1059.001](docs/screenshots/mitre-search.jpg) |

## Architecture

```mermaid
flowchart TD
    UI["Analyst dashboard"] --> API["FastAPI routes"]
    API --> Input["Report text extraction"]
    Input --> Engine["IoC extraction, ATT&CK mapping, and scoring"]
    Engine --> DB[("SQLite case history")]
    Engine -.-> Ollama["Optional Ollama assessment"]
    DB --> API
```

## Technology stack

| Layer | Technology |
| --- | --- |
| Frontend | HTML, CSS, vanilla JavaScript |
| Backend | Python 3.12 in Docker, FastAPI, Uvicorn |
| Report parsing | Python regular expressions and pypdf |
| Persistence | SQLite |
| Packaging and CI | Docker, Docker Compose, GitHub Actions |

## Repository structure

| Path | Purpose |
| --- | --- |
| [`backend/app/main.py`](backend/app/main.py) | API routes, analysis functions, and SQLite persistence |
| [`backend/requirements.txt`](backend/requirements.txt) | Pinned backend dependencies |
| [`frontend/index.html`](frontend/index.html) | Dashboard and investigation views |
| [`docs/screenshots/`](docs/screenshots/) | Captures from the demo workflow |
| [`docker-compose.yml`](docker-compose.yml) | Local container configuration |
| [`.github/workflows/demo-ci.yml`](.github/workflows/demo-ci.yml) | Docker build and API smoke tests |

## Getting started

Clone the repository using a GitHub account with access.

```bash
git clone https://github.com/abhijeetbadadhe5-lgtm/SOC-Analyst-AWS-Demo.git
cd SOC-Analyst-AWS-Demo
```

### Run with Docker Compose

```bash
docker compose up --build -d
```

Open the [dashboard](http://localhost/) or the [health endpoint](http://localhost/api/v1/health). Compose maps host port 80 to container port 8000.

### Run with Python

With Python 3.12 available, run these commands from the repository root.

```bash
python -m pip install -r backend/requirements.txt
python -m uvicorn backend.app.main:app --host 127.0.0.1 --port 8000
```

Open the [dashboard](http://127.0.0.1:8000/) or the [interactive API docs](http://127.0.0.1:8000/docs).

## Demo walkthrough

1. Click **Run demo case** on the dashboard to analyze the built-in PowerShell incident report.
2. Review the indicators, ATT&CK matches, risk score, and evidence in **Analyze CTI**.
3. Open **Investigations** to revisit the saved case.
4. Search for `PowerShell` in **MITRE ATT&CK** to find technique `T1059.001`.
5. Return to **Analyze CTI** to try your own text or upload a report.

## API reference

| Method | Route | Purpose |
| --- | --- | --- |
| GET | `/api/v1/health` | Check service health |
| GET | `/api/v1/dashboard` | View dashboard metrics |
| GET | `/api/v1/demo/report` | Run and save the built-in case |
| POST | `/api/v1/cti/analyze-text` | Analyze a JSON text submission |
| POST | `/api/v1/cti/analyze` | Analyze a multipart report upload |
| GET | `/api/v1/investigations` | List saved investigations |
| GET | `/api/v1/investigations/{id}` | View a saved case |
| GET | `/api/v1/mitre/search?q=PowerShell` | Search the local ATT&CK catalog |
| GET | `/api/v1/export/{id}` | Retrieve saved case details as JSON |

## Project scope

The application is intended for local demonstrations and has no built-in authentication. Risk scores and technique matches are heuristics for analyst review. Docker Compose stores the SQLite database inside the container, so recreating the container can remove investigation history.

## Credits

This repository contains the CAI SOC Analyst local demo from the supplied archive. The archive credits the upstream [SOC-Analyst-AWS-Demo project](https://github.com/AbbhhiramJ/SOC-Analyst-AWS-Demo).
