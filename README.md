<div align="center">

<img src="docs/images/caresync.png" alt="CareSync AI monogram" width="68" height="68">

# CareSync AI

**Turn discharge instructions into a timeline that a caregiver can check against the original document.**

`Python` · `FastAPI` · `SQLite` · `PyMuPDF` · `Tesseract OCR` · `JavaScript`

[Run locally](#run-locally) · [Sample PDF](demo_data/sample_discharge_summary.pdf) · [Demo walkthrough](docs/walkthrough.md) · [Code guide](#code-guide) · [Tests](#tests)

</div>

A discharge summary might say “repeat in two weeks” without giving a calendar date. CareSync AI keeps the source line beside the draft task. A reviewer can check what the interval refers to, confirm the date and export the follow-up to a calendar.

<img src="docs/images/follow-up.png" width="100%" alt="Worked example from the synthetic PDF. A reviewer confirms 25 October 2026 as the start date. The two-week follow-up falls on 8 November 2026.">

> [!IMPORTANT]
> **Academic prototype · Synthetic data only.** Use the included sample on a local machine. The application stores uploads and rendered pages under its static directory. Keep real patient records out of this demo.

## What to try

The [sample discharge summary](demo_data/sample_discharge_summary.pdf) contains three cases worth inspecting side by side.

| In the document | What the reviewer sees | What to do in the demo |
| :--- | :--- | :--- |
| A medication with no dose or frequency | A **Needs clarification** flag and two empty fields | Inspect the original line and leave it unapproved. |
| A lab follow-up “in 2 weeks” | An interval with no confirmed due date | Choose **Set Anchor Date**, check the interval and confirm the result. |
| Two appointments at 10 AM on 10 November | A scheduling conflict on the timeline | Compare the two source lines before deciding which task to keep. |

The dashboard also tracks completed tasks and shows a summary of uploaded records. The assistant uses keywords to look up information in the selected profile. The calendar export includes **approved tasks with a date** as all-day events.

## Run locally

Use Python 3.11 or 3.12. The sample PDF already contains selectable text. For images and scanned pages, install the Tesseract executable separately and make sure `tesseract --version` works.

```bash
git clone https://github.com/vanshsinghsolanki/CareSyncAI.git
cd CareSyncAI
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

<details>
<summary>Windows PowerShell</summary>

After cloning and opening the repository, run the following commands.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

</details>

Open [CareSync AI](http://127.0.0.1:8000) in your browser. On a fresh database, choose **Register** and create a **Family Caregiver** account with fictional details. The prefilled sign-in fields alone do not create an account.

Choose **+ Upload Document**, select `demo_data/sample_discharge_summary.pdf` and open the review screen. Follow the [guided demo](docs/walkthrough.md) to inspect a source line, resolve a date and check the exported file.

## Code guide

| Stage | Implementation |
| :--- | :--- |
| Upload and read | [Document routes](app/routers/documents.py) validate uploads. The [parser](app/services/document_parser.py) extracts PDF text blocks, renders pages and uses OCR for images or pages without text. |
| Identify draft tasks | The [extractor](app/services/entity_extractor.py) matches phrases, dates and time intervals using Python rules. The [timeline service](app/services/timeline_service.py) stores the original text, page number and coordinates. |
| Check and review | The [conflict detector](app/services/conflict_detector.py) compares dates and times. The [review interface](app/static/js/app.js) lets a user inspect the source, set a date, approve or reject a draft and edit approved tasks. |
| Save and export | [Task routes](app/routers/tasks.py) record review decisions and completion. The timeline service builds the iCalendar file. |
| Ask a question | The [assistant](app/routers/assistant.py) selects a response from stored records using keyword rules. No external language model or API key is required. |

**Where the rules fall short.** The extractor skips section headings in the sample, but unfamiliar wording can still lead to misclassified tasks. OCR may also lose layout information. Compare each draft with the document before approving it.

## Tests

The [pytest suite](tests/) covers registration, access checks, file handling, extraction and task review. Run it from the project root with the virtual environment active.

```bash
python -m pip install httpx
python -m pytest -q
```

> [!WARNING]
> The separate [demo test runner](run_tests.py) drops and recreates tables in the configured database. To use it on macOS or Linux, give it a disposable database for that command only.

```bash
DATABASE_URL="sqlite:///./caresync-smoke.db" python run_tests.py
```

## Project credits

**Team Rocket** · AI Fundamentals & Python Programming · MCA, Section E · KIET Deemed to be University · 2026–2028

This is [Vansh Singh Solanki’s](https://github.com/vanshsinghsolanki) individual academic copy of the [team project](https://github.com/vrindajindal21/CareSyncAi). The application, tests and sample data come from [team revision `2091ff5`](https://github.com/vrindajindal21/CareSyncAi/tree/2091ff52634fca9117bca87cd055552550325d8a). This copy adds a project overview, a worked example and a guided demo.
