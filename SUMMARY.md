# SUMMARY — Build the Excel Budget Analyzer with Devin

## What this tutorial teaches

A beginner's guide to **building a real full-stack web app without writing code**,
by directing an autonomous AI software engineer (**Devin**). The app being built
is the same **Excel Budget Analyzer** as Tutorial 1 — but here the learner
*produces* it by managing an AI rather than copying finished code.

The core skill taught: **how to describe, constrain, and verify work so an AI
agent builds the right thing.**

## What's in this folder

Unlike Tutorials 1–4, this folder intentionally ships with **empty** `backend/`
and `frontend/` folders — Devin fills them in.

```
tutorial-5-build-with-devin/
├── .devin/
│   └── rules/
│       └── AGENTS.md     # Rules + API contract Devin must follow
├── SPEC.md               # Plain-English spec of the app (the "what")
├── PROMPTS.md            # Exact prompts to give Devin, in order (the "how to ask")
├── TUTORIAL.md           # 9-part beginner walkthrough
├── SUMMARY.md            # This file
├── backend/              # EMPTY — Devin builds the FastAPI backend here
│   └── README.md         # Placeholder explaining what goes here
└── frontend/             # EMPTY — Devin builds the React frontend here
    └── README.md         # Placeholder explaining what goes here
```

## The three artifacts that drive the build

1. **`SPEC.md`** — describes the app in plain English, including concrete expected
   results (e.g. total ~$2,343.80, Food ~44%) so success is objectively checkable.
2. **`.devin/rules/AGENTS.md`** — the technical guardrails: FastAPI + React, ports
   8000/5173, the exact `POST /api/upload` JSON contract, conventions, and a
   "Definition of Done."
3. **`PROMPTS.md`** — a sequenced script (orient → backend → frontend → verify →
   fix → extend) with a "why" for each step and a fix-it template.

## The intended workflow

| Step | Prompt | Checkpoint |
|------|--------|-----------|
| 0 | Orient Devin on SPEC + AGENTS | Its summary matches the spec |
| 1 | Build backend | Server runs; `/api/upload` returns correct JSON |
| 2 | Build frontend | Page loads at :5173; file picker works |
| 3 | Verify end to end | Numbers/charts match SPEC expectations |
| 4 | Fix-it (as needed) | Bug resolved |
| 5 | Add a feature (optional) | New feature works, nothing else breaks |

## Target architecture (what Devin should produce)

Identical to Tutorial 1:

**Backend (FastAPI):**
- `backend/main.py` — `POST /api/upload`, `GET /`, `GET /health`
- pandas + openpyxl, in-memory parsing, CORS for :5173
- `backend/requirements.txt` — fastapi, uvicorn[standard], python-multipart,
  pandas, openpyxl

**Frontend (React + Vite + Recharts):**
- `frontend/src/App.jsx`, `main.jsx`, `index.css`
- File upload via fetch + FormData; pie chart, line chart, summary cards,
  insights list, category table

## Key learning concepts

1. **Spec-driven prompting** — describe the "what" before the "how."
2. **Guardrails for agents** — `.devin/rules/AGENTS.md` constrains *how* it builds.
3. **Decomposition** — backend first, verify, then frontend.
4. **Black-box verification** — judge behavior and numbers, not code.
5. **Actionable feedback** — expected vs. actual vs. exact error.
6. **AI-agent management** — the human directs and verifies; the AI types.

## How it relates to the other tutorials

- **Tutorial 1** is the "answer key" — its finished code is the target output.
- **Tutorial 4** introduced spec-driven development (write the spec, then *you*
  build). Tutorial 5 keeps the spec but hands the building to an AI agent.

## Works with other agents too

Although written for **Devin** (app.devin.ai), the same `SPEC.md`, `AGENTS.md`,
and `PROMPTS.md` work with other agentic coding tools (Windsurf Cascade, Cursor
agent, Claude Code) since they follow the same `AGENTS.md` convention.

## Verification status

- ✅ Spec, rules, and prompts authored and self-consistent (matched to Tutorial 1's
  real API shape and expected sample numbers).
- ⚠️ No code ships in this tutorial by design — the learner generates it with
  Devin. Tutorial 1 serves as the reference implementation to compare against.
