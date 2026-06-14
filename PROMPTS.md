# 🗣️ The Prompts — What to Say to Devin (in order)

This is your script. Copy each prompt into Devin **one at a time**, and wait for
Devin to finish (and for you to check its work) before moving to the next one.

> **Tip:** Devin works best with clear, specific instructions and a way to verify
> success. That's exactly what `SPEC.md` and `.devin/rules/AGENTS.md` give it.
> Always point Devin at those two files.

---

## Prompt 0 — Orient Devin

```
This repository contains a SPEC.md and a .devin/rules/AGENTS.md file, plus empty
backend/ and frontend/ folders.

Please read SPEC.md and .devin/rules/AGENTS.md carefully. Then summarize back to
me, in a few bullet points:
- what app we're building,
- the exact API contract for POST /api/upload,
- and your plan to build the backend and then the frontend.

Do not write any code yet — just confirm you understand.
```

**Why:** This makes Devin prove it understood before it writes anything. If its
summary is wrong, fix it now (it's cheap) instead of after it builds the wrong app.

---

## Prompt 1 — Build the backend

```
Build the FastAPI backend in the backend/ folder exactly as described in
.devin/rules/AGENTS.md and SPEC.md.

Requirements:
- backend/main.py with a FastAPI app.
- POST /api/upload that accepts an Excel file (field name "file"), parses it with
  pandas + openpyxl in memory (do not save to disk), validates the Date/Category/
  Amount columns case-insensitively, cleans invalid rows, and returns the JSON
  shape from the AGENTS.md API contract (summary, category_breakdown,
  daily_spending, insights).
- GET / and GET /health health-check endpoints.
- CORS allowing http://localhost:5173 and http://127.0.0.1:5173.
- Return HTTP 400 with a clear "detail" message for bad files or missing columns,
  and 500 for unexpected errors.
- backend/requirements.txt pinning fastapi, uvicorn[standard], python-multipart,
  pandas, and openpyxl.

When done, start the server with `uvicorn main:app --reload`, then test
POST /api/upload with a small sample Excel file and show me the JSON it returns.
```

**Why:** Build and verify the backend in isolation first. A working API is the
foundation; if it returns the right JSON, the frontend has something real to draw.

---

## Prompt 2 — Build the frontend

```
Now build the React + Vite frontend in the frontend/ folder, following
.devin/rules/AGENTS.md and SPEC.md.

Requirements:
- Vite + React 18, with Recharts for charts.
- frontend/src/App.jsx as the main component, frontend/src/main.jsx as the entry
  point, and frontend/src/index.css for styling.
- A file picker and an "Analyze My Budget" button that POSTs the chosen Excel
  file to http://localhost:8000/api/upload using fetch + FormData.
- Show a loading state while waiting, and a friendly error message if the backend
  returns an error.
- When results come back, display:
  - summary cards (total spent, top category, average per day, date range /
    transaction count),
  - a pie chart of spending by category,
  - a line chart of daily spending,
  - a plain-English insights list,
  - and a category breakdown table (amount + percentage, biggest first).
- Make it look clean and modern. The frontend runs on port 5173.

When done, run `npm install` and `npm run dev`, then walk me through how to open
it in the browser and upload a file.
```

**Why:** With the backend proven, the frontend is just "draw what the API
returns." Asking Devin to run it and tell you how to open it gives you a clear
checkpoint.

---

## Prompt 3 — Verify end to end

```
Let's verify the whole app works together.

With both servers running, I will upload a sample Excel file with 30 rows from
Jan–Mar 2024 (columns: Date, Category, Description, Amount). I expect roughly:
- Total Spent ~ $2,343.80
- Top Category: Food (~44%)
- 30 transactions, date range Jan 5 – Mar 15, 2024
- Daily average ~ $33.48

Please confirm the numbers and charts match these expectations. If anything is
off, find and fix the cause.
```

**Why:** This is the "answer key" check. The SPEC gives concrete expected numbers
so you (and Devin) can tell objectively whether it's correct.

---

## Prompt 4 — Fix-it template (use as needed)

When something's wrong, be specific. Use this shape:

```
When I do X, I expected Y, but instead Z happened.
[Paste the exact error message or describe what you saw on screen.]
Please find the root cause and fix it, then tell me how to confirm it's fixed.
```

**Why:** "It's broken" makes Devin guess. "I clicked Analyze and got a red
'Failed to fetch' message" tells Devin exactly where to look (usually CORS or the
backend not running).

---

## Optional Prompt 5 — Add a feature

Once it works, try extending it — this is where AI assistants shine:

```
Add a dark mode toggle button in the top-right corner of the frontend. It should
switch the whole UI between light and dark themes and remember my choice. Don't
change any backend code.
```

Other ideas: filter by date range, export results as PDF, compare two months.

---

## Golden Rules for Prompting Devin

1. **One task at a time.** Don't ask for the backend and frontend in one prompt.
2. **Point at the spec.** Reference `SPEC.md` and `.devin/rules/AGENTS.md`.
3. **Always ask it to verify.** "Run it and show me the result" beats "trust me."
4. **Be specific when reporting bugs.** Expected vs. actual vs. exact error.
5. **Review before moving on.** Don't stack prompt 3 on a broken prompt 2.
