# Arogya AI

Arogya AI is a radiology workflow demo. A doctor orders a scan, a technologist uploads an image, and a radiologist reviews the prioritized worklist. Patients can check their status and download a completed report.

![Arogya AI home screen with Hospital Staff and Patient Portal options](docs/screenshots/home.png)

> **Demo use only.** Use fictional records and sample images. The staff login runs in the browser, and anyone with a patient ID can look up a case. The accuracy figure on the home screen is a placeholder. See the [scoring limitations](docs/api.md#scoring-limitations) before interpreting any output.

## Try the demo

Open [Arogya AI](http://127.0.0.1:8080/) after [starting the services](#run-locally). The first visit adds three sample cases to an empty database.

| Portal | How to enter | What to try |
| --- | --- | --- |
| [Hospital staff](http://127.0.0.1:8080/hospital) | Username `admin`, password `admin` | Choose Doctor, Technologist or Radiologist. Use **Back** to switch roles. |
| [Patient](http://127.0.0.1:8080/patient) | `PAT-001` | View a completed report and download the PDF. |
| Patient | `PAT-002` | Check a case awaiting radiologist review. |
| Patient | `PAT-003` | Check a pending scan order. |

## Screenshots

| Staff role selection | Doctor intake and lab records |
| :---: | :---: |
| [![Staff role selection](docs/screenshots/staff.png)](docs/screenshots/staff.png) | [![Scan order form and sample lab history](docs/screenshots/intake.png)](docs/screenshots/intake.png) |
| **Technologist upload station** | **Radiologist worklist** |
| [![Pending order and scan upload form](docs/screenshots/upload.png)](docs/screenshots/upload.png) | [![Prioritized case with scores, clinical context and review controls](docs/screenshots/triage.png)](docs/screenshots/triage.png) |

### Patient report

![Completed demo case showing lab results, report summary and PDF download](docs/screenshots/patient.png)

## Run locally

Use Node.js 22 or 24 with npm, Python 3.12, and either Docker Compose or a running MongoDB instance. Run all commands from the directory containing this README.

### 1. Install dependencies

One npm workspace install covers the React frontend and Express server.

**Windows PowerShell**

```powershell
npm ci
py -3.12 -m venv backend\.venv
.\backend\.venv\Scripts\Activate.ps1
python -m pip install -r backend\requirements.txt
```

**macOS or Linux**

```sh
npm ci
python3.12 -m venv backend/.venv
source backend/.venv/bin/activate
python -m pip install -r backend/requirements.txt
```

### 2. Start MongoDB

With Docker running, start the project database. Its files stay in the ignored `.local/data/` directory.

```sh
docker compose -f server/compose.yaml up -d --wait
```

Skip this command if MongoDB is already listening at `mongodb://127.0.0.1:27017/astrava`. To use a different database, set `MONGO_URI` in your terminal before starting the app.

### 3. Start the app

Keep the Python environment active and run the following command.

```sh
npm run dev
```

Open [the web app](http://127.0.0.1:8080/). The first AI startup can take several minutes while Transformers downloads several gigabytes of model weights. Wait for [the API docs](http://127.0.0.1:8001/docs) to load before submitting a scan.

| Service | Local URL | Run separately |
| --- | --- | --- |
| React, TypeScript and Vite | [Web app](http://127.0.0.1:8080/) | `npm run dev:frontend` |
| Express, Mongoose and MongoDB | [Database health](http://127.0.0.1:3001/health) | `npm run dev:server` |
| FastAPI, PyTorch and Transformers | [Upload tool](http://127.0.0.1:8001/tools/) · [Metrics dashboard](http://127.0.0.1:8001/tools/admin.html) | `npm run dev:backend` |

For a UI preview, run only `npm run dev:frontend`. The built-in records work in memory. Saving changes requires the Express service and MongoDB. Scan processing requires FastAPI.

Use `npm run build` for a production frontend build and `npm test` for the frontend test suite. Stop the app with **Ctrl+C**. If you used Docker, stop MongoDB with `docker compose -f server/compose.yaml down`.

## Project layout

```text
Arogya_AI/
├── frontend/          React portals, components and public assets
├── server/            Express API, MongoDB models and Compose file
├── backend/           FastAPI service, image models and browser tools
├── docs/
│   ├── screenshots/   Images embedded in this README
│   └── api.md         Endpoint reference and model details
├── package.json       Workspace commands
├── package-lock.json  Shared npm dependency lock
└── README.md
```

See the [API reference](docs/api.md) for request fields, model names and scoring details.
