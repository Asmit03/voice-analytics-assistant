Voice Analytics Assistant

A full-stack AI-powered analytics application that lets users upload CSV datasets and explore them through natural-language requests. The application combines a React/Vite frontend, a FastAPI backend, Google Gemini for intent parsing, and a dedicated ML engine for missing-value imputation and time-series forecasting.

Overview

Voice Analytics Assistant is designed to make exploratory analytics accessible without requiring users to write SQL, Python, or statistical code.

The workflow is:

Upload a CSV dataset.

The backend profiles and preprocesses the dataset.

Ask an analytics question in natural language.

Gemini converts the request into a structured analytics intent.

If the LLM is unavailable, a regex-based fallback parser handles supported forecasting requests.

The ML engine imputes missing target values and selects a forecasting model.

The frontend renders the result as an interactive visualization.

Current analytics workflow: The implemented backend intent contract is focused on forecasting. The frontend is already structured to render additional result types such as insights and single-value KPIs as the API evolves.

Key Features

CSV upload with validation and a 10 MB size limit

Automatic dataset profiling

Numeric-column detection

Linear interpolation preprocessing for uploaded datasets

Natural-language analytics requests

Gemini-based structured intent extraction

Regex fallback when Gemini is unavailable

Forecast horizon validation from 1 to 24 steps

Automatic missing-value imputation

Imputation method selection using a validation-style tournament

Forecast-model selection between Auto-ARIMA and Exponential Smoothing

Forecast confidence bounds where supported/approximated

Interactive Recharts visualizations

User-selectable chart types

Dataset metadata and model/imputation information in the UI

FastAPI request validation and error handling

API integration testing with FastAPI TestClient and mocked intent parsing

Architecture

┌───────────────────────────────┐
│        React Frontend         │
│       Vite + Tailwind         │
│                               │
│  CSV Upload → Query → Charts  │
└───────────────┬───────────────┘
                │ HTTP / JSON
                ▼
┌───────────────────────────────┐
│        FastAPI Backend        │
│                               │
│ /api/upload                   │
│ /api/dataset/{file_id}        │
│ /api/chat                     │
│ /api/health                   │
└───────────────┬───────────────┘
                │
       ┌────────┴─────────┐
       ▼                  ▼
┌───────────────┐  ┌───────────────────┐
│ Intent Layer  │  │    ML Engine      │
│               │  │                   │
│ Gemini LLM    │  │ Auto Imputation   │
│ Fallback      │  │ Auto Forecast     │
└───────────────┘  └───────────────────┘

Components

Frontend

Located in frontend/.

React 19

Vite

Tailwind CSS

Recharts

Lucide React

The main application handles:

dataset upload

natural-language query input

loading and error states

intent/result metadata

chart rendering

switching between line, bar, area, pie, and scatter-style views where applicable

Backend

Located in backend/.

FastAPI provides the HTTP API and coordinates:

CSV validation

dataset preprocessing

in-memory dataset storage

intent parsing

ML execution

response serialization

Intent Layer

The intent layer is in backend/services/.

It first tries Gemini through llm_service.py. The LLM receives the available dataset column names and the user's natural-language request, then returns a validated JSON intent.

The current intent schema is:

{
  "operation": "forecast",
  "target_column": "Sales",
  "horizon": 6,
  "visualization": "line"
}

If Gemini fails, fallback_parser.py attempts to determine:

the target column from the user's text

the forecast horizon

a default numeric target column when no explicit match exists

ML Engine

Located in ml_engine/.

The ML engine exposes two primary functions:

auto_impute(df, target_col=None)

auto_forecast(df, target_col, steps=6)

Imputation candidates include:

Linear Interpolation

Forward Fill

KNN Imputation

Forecasting candidates include:

Auto-ARIMA

Exponential Smoothing

For datasets with enough observations, candidate forecasting models are compared using a validation split and RMSE before selecting the model used for the final forecast.

Data Flow

1. Upload

The frontend sends a multipart request:

POST /api/upload
Content-Type: multipart/form-data

The backend:

checks the filename

accepts CSV files only

rejects files larger than 10 MB

loads the file with pandas

rejects empty datasets

profiles the dataset

preprocesses numeric missing values

generates a UUID-based file_id

stores the raw and processed DataFrames in memory

Example response:

{
  "file_id": "generated-uuid",
  "filename": "sales.csv",
  "metadata": {
    "rows": 100,
    "columns": 3,
    "column_names": ["Date", "Sales", "Region"],
    "numeric_columns": ["Sales"],
    "missing_values": 4,
    "imputed_values": 4,
    "status": "ready"
  }
}

2. Query

The frontend sends:

POST /api/chat
Content-Type: application/json

Request:

{
  "message": "Forecast Sales for the next 6 months",
  "file_id": "generated-uuid"
}

3. Intent Parsing

The backend passes the user's request and dataset columns to the intent service.

Gemini is attempted first. If that fails, the fallback parser is used.

The result is validated using Pydantic, including:

valid operation

existing target-column name

horizon between 1 and 24

4. ML Processing

For forecasting:

The raw dataset is loaded.

Missing values in the selected target are handled by auto_impute.

Candidate imputation methods are compared when evaluation data is available.

The best imputation strategy is applied while preserving observed values.

Candidate forecasting models are evaluated.

The selected model is fitted on the available data.

Future values and bounds are returned.

5. Visualization

The frontend consumes the returned chart_payload and transforms historical, imputed, forecast, and bound series into a unified timeline for Recharts.

API Reference

Health Check

GET /api/health

Response:

{
  "status": "ok"
}

Upload CSV

POST /api/upload

Constraints:

CSV files only

maximum size: 10 MB

dataset must contain at least one row

Get Dataset Metadata

GET /api/dataset/{file_id}

Returns raw/processed dimensions and dataset metadata.

Chat / Analytics Query

POST /api/chat

Request:

{
  "message": "Forecast Sales for the next 6 months",
  "file_id": "uuid"
}

Response shape:

{
  "text": "I understood your analytics request.",
  "intent": {
    "operation": "forecast",
    "target_column": "Sales",
    "horizon": 6,
    "visualization": "line"
  },
  "chart_payload": {
    "target_column": "Sales",
    "historical": [],
    "imputed": [],
    "forecast": [],
    "forecast_lower": [],
    "forecast_upper": [],
    "model": "Auto-ARIMA",
    "imputation_method": "Linear Interpolation"
  },
  "audio_base64": null
}

Installation

Prerequisites

Python 3.10+

Node.js 18+

npm

A Google Gemini API key for LLM-based intent parsing

1. Clone

git clone https://github.com/Asmit03/voice-analytics-assistant.git
cd voice-analytics-assistant

2. Backend setup

Create and activate a virtual environment:

python -m venv .venv

Windows:

.venv\Scripts\activate

macOS/Linux:

source .venv/bin/activate

Install backend dependencies:

pip install -r backend/requirements.txt

Install ML dependencies:

pip install -r ml_engine/requirements.txt

3. Configure Gemini

Create an environment file for the backend:

GEMINI_API_KEY=your_gemini_api_key

The application reads this value through the environment.

4. Start the backend

Because the FastAPI entry point is in backend/main.py, run the server from the backend directory:

cd backend
uvicorn main:app --reload

The API will normally be available at:

http://127.0.0.1:8000

FastAPI documentation:

http://127.0.0.1:8000/docs

5. Frontend setup

Open another terminal:

cd frontend
npm install
npm run dev

Vite will print the local development URL.

By default, the frontend API client uses:

http://127.0.0.1:8000

To point the frontend to a different backend, create a frontend environment variable:

VITE_API_URL=http://localhost:8000

Testing

The repository contains unit-style tests for backend services and an end-to-end API integration test.

Run the integration test

From the repository root:

python test_api_integration.py

The integration test covers:

CSV upload

generated file ID

mocked intent parsing

forecast response generation

forecast record count

historical vs imputed records

invalid file IDs

invalid target columns

empty datasets

Backend tests

The backend also contains focused tests for:

fallback parsing

Gemini integration

intent service behavior

Run them with pytest:

pytest backend

ML Engine Details

Automatic Imputation

auto_impute detects missing values in the selected numeric target.

When enough known values exist, the implementation temporarily masks a subset of known values to compare candidate imputation methods using RMSE.

The selected method is then applied to the actual missing observations.

The engine records metadata such as:

{
  "missing_values_found": 2,
  "values_imputed": 2,
  "method": "Linear Interpolation",
  "tournament_score": 3.21,
  "target_col": "Sales"
}

Automatic Forecasting

auto_forecast validates the target column and forecast horizon, determines timestamp information when available, then evaluates forecasting candidates.

For sufficiently large datasets:

Historical Data
      │
      ▼
Validation Split
      │
 ┌────┴───────────┐
 ▼                ▼
Auto-ARIMA   Exponential Smoothing
 │                │
 └──────┬─────────┘
        ▼
      RMSE
        │
        ▼
   Best Model
        │
        ▼
 Forecast Future Steps

The result contains separate arrays for:

historical observations

imputed observations

forecast values

lower forecast bounds

upper forecast bounds

Project Structure

voice-analytics-assistant/
│
├── backend/
│   ├── main.py
│   ├── requirements.txt
│   ├── models/
│   │   ├── intent.py
│   │   └── schemas.py
│   ├── routes/
│   │   ├── chat.py
│   │   └── upload.py
│   ├── services/
│   │   ├── fallback_parser.py
│   │   ├── intent_service.py
│   │   ├── llm_service.py
│   │   ├── orchestration.py
│   │   └── tts_service.py
│   └── utils/
│       ├── parser.py
│       ├── preprocessing.py
│       └── storage.py
│
├── frontend/
│   ├── package.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   └── src/
│       ├── App.jsx
│       ├── components/
│       │   ├── Chart.jsx
│       │   └── FileUpload.jsx
│       ├── services/
│       │   └── api.js
│       └── assets/
│
├── ml_engine/
│   ├── engine.py
│   ├── eval_test.py
│   ├── requirements.txt
│   └── README.md
│
└── test_api_integration.py

Technology Stack

Layer

Technologies

Frontend

React, Vite, Tailwind CSS

Visualization

Recharts

UI Icons

Lucide React

Backend

FastAPI, Pydantic, Uvicorn

Data Processing

Pandas, NumPy

LLM

Google Gemini

ML

scikit-learn, pmdarima, statsmodels

Testing

FastAPI TestClient, pytest-style tests

API Format

REST + JSON

Design Decisions

Natural language instead of a fixed form

Users can express analytics requests conversationally, reducing the need for separate controls for every possible forecasting option.

Structured intent before ML execution

The LLM does not directly manipulate the dataset. It translates the request into a constrained intent object that the backend validates before executing the ML pipeline.

LLM fallback

The fallback parser avoids making the entire application dependent on an external LLM service for basic supported forecasting commands.

Separate ML engine

Forecasting and imputation logic lives outside the FastAPI route layer, keeping the API layer focused on request validation and orchestration.

Raw vs processed dataset

The application keeps both raw and processed DataFrames. This allows the forecasting pipeline to perform its own target-aware imputation while the upload pipeline can still expose preprocessing metadata.

Current Limitations

Dataset storage is in-memory, so uploaded data is lost when the backend restarts.

The current API intent schema is primarily forecasting-focused.

Uploaded datasets are constrained to CSV.

No authentication or user/session management is currently implemented.

No persistent database is used.

Gemini-based intent parsing requires a valid API key; the fallback parser supports a smaller command vocabulary.

Time-series forecasting quality depends on the data characteristics and available history.

The ML engine contains compatibility-sensitive scientific Python dependencies, so matching the pinned package versions is recommended.

Future Enhancements

Possible extensions include:

persistent dataset storage

authentication and user workspaces

support for Excel and other tabular formats

richer descriptive analytics

automatic anomaly detection

correlation and trend analysis

multiple time-series targets

downloadable reports

conversational follow-up questions with context

text-to-speech responses

background job execution for large datasets

model performance dashboards

Docker-based deployment

production database/object storage integration

Security Notes

Do not commit secrets such as:

GEMINI_API_KEY

production credentials

deployment tokens

Use environment variables or a secrets manager for deployment environments.

Contributing

Fork the repository.

Create a feature branch.

Make your changes.

Add or update tests.

Verify the backend and frontend locally.

Submit a pull request with a clear description of the change.

License

No license file is currently included in the repository. Unless a license is added, the default copyright restrictions apply to the repository contents.

Author

Asmit Chaudhary

GitHub: https://github.com/Asmit03

Built with React, FastAPI, Gemini, Pandas, and time-series ML.
