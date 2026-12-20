# Dyslexia Detection Using AI

A web-based early dyslexia screening platform that classifies a child's risk as **Low, Moderate or High** from webcam gaze tracking, reading behaviour and speech signals, with **no specialized eye-tracking hardware**.

Accepted and presented at **ICTIS 2026** (11th International Conference on Information and Communication Technology for Intelligent Systems), April 2026.

> **Disclaimer:** This is a research and preliminary screening tool. It does not provide a clinical diagnosis and does not replace assessment by a qualified professional.

<!-- TODO: add a 20-30 second demo GIF or 3-4 screenshots here (assessment screen, risk result, parent dashboard). -->

---

## Why this project

Dyslexia is often identified late, and clinical eye-tracking equipment is expensive and rarely available in schools or homes. This project tests whether a standard webcam plus reading and pronunciation behaviour can support a low-cost first-pass screening that flags children who should see a specialist.

## Key results

Three models were trained and compared on a synthetic behavioural dataset (gaze, reading speed, fixation, pronunciation):

| Model | Accuracy | F1 |
|---|---|---|
| CNN | 88% | – |
| XGBoost | 90% | – |
| **Fusion (CNN + XGBoost)** | **92%** | **92%** |

<!-- TODO: fill in the CNN and XGBoost F1 scores from your notebook, and add a confusion matrix image. -->

**Important caveat:** these numbers come from a **synthetic dataset**, not clinical data. They demonstrate that the pipeline works end to end, not that it is clinically validated. See [Limitations](#limitations).

## Features

- **Webcam gaze tracking** using WebGazer.js and MediaPipe, running in the browser
- **Interactive reading and game-based assessments** that capture reading speed, fixation and pronunciation behaviour
- **Multimodal risk classification** (Low / Moderate / High) via a CNN, XGBoost and a fusion model
- **REST API** built with FastAPI that serves model predictions to the web app
- **Authentication and roles:** JWT-based login with separate parent, teacher and admin views
- **Parental consent flow** before any child data is collected
- **Progress dashboard** for parents and teachers to track results over time
- **PostgreSQL** storage for users, sessions and assessment results

## Architecture

```mermaid
flowchart LR
    A[Child completes assessment<br/>React + TypeScript] --> B[Webcam gaze<br/>WebGazer.js / MediaPipe]
    A --> C[Reading and speech behaviour]
    B --> D[FastAPI backend]
    C --> D
    D --> E[Feature processing]
    E --> F[CNN]
    E --> G[XGBoost]
    F --> H[Fusion model]
    G --> H
    H --> I[Risk level:<br/>Low / Moderate / High]
    I --> J[(PostgreSQL)]
    J --> K[Parent and teacher dashboard]
```

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React, TypeScript |
| Gaze and vision | WebGazer.js, MediaPipe |
| Backend | Python, FastAPI, JWT authentication |
| ML | CNN, XGBoost, scikit-learn, fusion model |
| Database | PostgreSQL |

## Machine learning approach

1. **Features:** gaze coordinates and fixation behaviour, reading speed, and pronunciation accuracy.
2. **Models:** a CNN and an XGBoost classifier are trained separately on the feature sets they suit best.
3. **Fusion:** the outputs of both models are combined to produce the final Low / Moderate / High prediction.
4. **Evaluation:** accuracy and F1 are compared across all three models on a held-out split.

<!-- TODO: state the train/test split, the number of samples, and how the synthetic data was generated. Reviewers will look for this. -->

## Privacy and responsible use

Because this tool involves children, privacy was a design requirement, not an afterthought:

- Parental consent is required before any assessment starts.
- Access is controlled by role (parent, teacher, admin) using JWT authentication.
- Results are framed as a screening risk level, never as a diagnosis.

<!-- TODO: confirm and state whether webcam video is processed only in the browser or sent to the server, and whether raw video is ever stored. -->

## Getting started

### Prerequisites

- Python 3.10+
- Node.js 18+
- PostgreSQL 14+

### Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env            # set DATABASE_URL and JWT_SECRET
uvicorn main:app --reload
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

The API docs are available at `http://localhost:8000/docs` once the backend is running.

<!-- TODO: replace folder names and commands above with your actual ones. Add a .env.example file to the repo. -->

## Project structure

```text
<!-- TODO: paste your real folder tree, for example: -->
├── backend/        # FastAPI app, auth, database models
├── frontend/       # React + TypeScript app
├── ml/             # training notebooks, model code, saved models
└── README.md
```

## Limitations

- Models were trained on a **synthetic dataset**, so the reported accuracy does not reflect real-world clinical performance.
- Webcam gaze tracking is less precise than dedicated eye-trackers and is sensitive to lighting, camera quality and head position.
- Not validated on children with clinically confirmed dyslexia.

## Future work

- Validate on real, ethically collected data with clinical partners and ethics approval
- Add fairness checks across age groups and languages
- Add monitoring for model drift and prediction confidence
- Containerize and deploy with a CI/CD pipeline

## Publication

Accepted and presented at ICTIS 2026, April 2026.
<!-- TODO: add the paper title and a link or DOI if available. -->

## Authors

Team of 4. My contributions: <!-- TODO: list yours specifically, e.g. FastAPI integration, model training and comparison, React/TypeScript app, PostgreSQL schema, JWT auth, consent flow. -->

## License

<!-- TODO: add a LICENSE file (MIT is common) and name it here. -->
