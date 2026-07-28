# Heart AI Project

This repository is organized into separate areas for machine learning, IoT hardware, backend APIs, and dashboard development.

## Project structure

- `data/` stores raw and processed datasets.
- `notebooks/` contains analysis and training notebooks.
- `models/` stores trained model artifacts.
- `dashboard/` hosts the Streamlit user interface.
- `hardware/` is reserved for ESP32 and Arduino integration.
- `backend/` contains the FastAPI or Flask service.
- `report/` stores diagrams and references.

## Python virtual environment setup guide

Use the following commands to create and activate a local virtual environment on Windows:

```powershell
cd heart-ai-project
python -m venv .venv
.venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

To deactivate the environment later:

```powershell
deactivate
```

## Notes

- Keep model training artifacts in `models/`.
- Keep notebook experiments in `notebooks/`.
- Keep hardware-specific code separate in `hardware/`.
- Keep API logic and business services isolated in `backend/`.
