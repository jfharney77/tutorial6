# Project Rules: Excel Budget Analyzer (built by Devin)

> **Read this first, Devin.** This file tells you how this project must be
> structured and how to run it. Follow it exactly. The goal is to build the
> **Excel Budget Analyzer** described in `SPEC.md` from scratch into the empty
> `backend/` and `frontend/` folders in this directory.

## Architecture
This project uses a **FastAPI backend** with a **React frontend**.

### Backend (FastAPI + Python)
- Location: `backend/` directory
- Main file: `backend/main.py`
- Dependencies: `backend/requirements.txt`
- Port: 8000
- Features: Excel file upload, parsing, budget analysis

### Frontend (React + Vite)
- Location: `frontend/` directory
- Main file: `frontend/src/App.jsx`
- Dependencies: `frontend/package.json`
- Port: 5173
- Build tool: Vite
- Charts: Recharts
- Features: File upload UI, charts, spending breakdown

## Development Commands

### Backend
```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload
```

### Frontend
```bash
cd frontend
npm install
npm run dev
```

## API Contract (build to this exactly)

### `POST /api/upload`
- Accepts a single Excel file (`.xlsx` or `.xls`) as multipart form-data.
- Field name for the file: `file`.
- Required Excel columns (case-insensitive): **Date**, **Category**, **Amount**.
  Extra columns (e.g. Description) are ignored.
- On success, returns JSON shaped like:

```json
{
  "success": true,
  "summary": {
    "total_spent": 2343.80,
    "total_transactions": 30,
    "date_range": { "start": "2024-01-05", "end": "2024-03-15", "days": 70 },
    "average_per_day": 33.48,
    "top_category": { "name": "Food", "amount": 1041.30, "percentage": 44.4 }
  },
  "category_breakdown": [
    { "category": "Food", "amount": 1041.30, "percentage": 44.4 }
  ],
  "daily_spending": [
    { "date": "2024-01-05", "amount": 85.50 }
  ],
  "insights": [
    "You spent $2,343.80 across 30 transactions"
  ]
}
```

- On bad input (wrong file type, missing columns, empty/invalid data), return an
  HTTP 400 with a helpful `detail` message. On unexpected errors, return 500.

### `GET /` and `GET /health`
- Simple health-check endpoints that return JSON.

## Code Conventions
- Backend: Use type hints and `async`/`await` for endpoints. Parse Excel with
  pandas + openpyxl, in memory (do **not** save uploaded files to disk).
- Frontend: Functional components with hooks. Use `fetch` to call the backend.
- CORS: Allow `http://localhost:5173` and `http://127.0.0.1:5173`.
- Error handling: Always return meaningful, user-friendly error messages.

## File Upload Flow
1. User selects an Excel file in the React frontend.
2. Frontend sends the file via `FormData` to `POST /api/upload`.
3. Backend parses the Excel with pandas, validates columns, cleans the data.
4. Backend analyzes spending by category and over time.
5. Backend returns JSON with summary, breakdown, daily trend, and insights.
6. Frontend renders a pie chart, line chart, summary cards, an insights list,
   and a category table.

## Definition of Done
- Both servers start with the commands above and no errors.
- Uploading a valid Excel file returns the JSON shape above.
- The frontend shows the pie chart, line chart, summary cards, insights, and
  category table.
- Invalid files produce a friendly error message in the UI, not a crash.
- Everything runs locally; no data leaves the machine.
