# 🤖 Build the Excel Budget Analyzer with Devin — A Beginner's Step-by-Step Tutorial

**Who this is for:** People who want to *build* a real web app but don't know how
to code — by directing an AI software engineer (**Devin**) to write it for them.

**What you'll end up with:** The same app as Tutorial 1 (the Excel Budget
Analyzer), except **you** will have built it from scratch by giving Devin clear
instructions — not by copying finished code.

**How long it takes:** About 30–45 minutes (Devin does the typing!).

---

## Part 0 — The big picture (read this once)

In Tutorial 1, we *gave* you a finished app. In this tutorial, you'll **build
that same app yourself** — but instead of writing code, you'll **manage an AI
software engineer** called **Devin** that writes the code for you.

You'll learn the single most valuable skill for working with AI tools:

> **How to describe what you want clearly enough that an AI can build it correctly.**

The app you'll build (just like Tutorial 1):
- **Reads your Excel budget file**
- **Analyzes your spending** by category
- **Shows beautiful charts** in your browser
- **Gives you insights** like "You spent 44% on Food"

It has two parts:
- A **backend** (the Python "brain" that reads Excel and does math)
- A **frontend** (the pretty website you see)

You won't write either one. **Devin will.** You'll give it a spec, a set of
prompts, and feedback.

> 💡 **Tutorial 1 is your answer key.** If you ever get stuck, open
> `tutorial-1-excel-budget/` to see what the finished code should look like.

---

## Part 1 — What is Devin?

**Devin** is an **autonomous AI software engineer** made by Cognition. Unlike a
chat assistant that just answers questions, Devin:

- Works in its **own cloud computer** (its own editor, terminal, and browser)
- Can **write code, run it, test it, and fix its own mistakes**
- **Reads project rules** from a `.devin/` folder (we've already set one up for you)
- Reports back to you and waits for your feedback

Think of Devin as a **junior developer you manage over chat**. You don't write the
code — you describe the goal, review the work, and ask for changes.

### How Devin is different from Windsurf / Copilot
- **Copilot / Windsurf** autocomplete code *while you type* — you're still driving.
- **Devin** takes a whole task and *does it for you*, then shows you the result.

For this tutorial, that difference is the whole point: **you manage, Devin builds.**

---

## Part 2 — Get access to Devin

1. Go to **https://app.devin.ai** and sign in (Devin is a paid product; you'll
   need an account or an invite from your team).
2. Once you're in, you'll see a chat box — this is how you talk to Devin.
3. You'll also be able to connect a **GitLab repository** so Devin has somewhere
   to write the code.

> **No Devin access?** You can still do this whole tutorial with **another AI
> coding agent** — Windsurf's Cascade, Cursor's agent, or Claude Code all read the
> same `.devin/rules/AGENTS.md` conventions. The prompts in `PROMPTS.md` work with
> any of them. Just paste them into your agent of choice.

---

## Part 3 — Get the starter files to Devin

This `tutorial-5-build-with-devin/` folder is your **starter kit**. It contains:

```
tutorial-5-build-with-devin/
├── .devin/
│   └── rules/
│       └── AGENTS.md     ← Rules Devin reads (architecture, API contract)
├── SPEC.md               ← Plain-English description of the app
├── PROMPTS.md            ← The exact prompts to give Devin, in order
├── TUTORIAL.md           ← This guide
├── SUMMARY.md            ← Technical overview
├── backend/              ← EMPTY — Devin will fill this in
└── frontend/             ← EMPTY — Devin will fill this in
```

Notice that `backend/` and `frontend/` are **empty**. That's on purpose — Devin
is going to build them.

### Get these files into a place Devin can work:

1. **Create a new GitLab repository** (e.g. `my-budget-analyzer`).
   - On gitlab.com, click **New project → Create blank project**, give it a name, click **Create project**.
2. **Upload this folder's contents** to that repo:
   - The easiest no-code way: on your repo page, click **Add file → Upload files**,
     then drag in `SPEC.md`, `PROMPTS.md`, and the `.devin` folder.
   - (You can leave `backend/` and `frontend/` empty — Devin creates the files.)
3. **In Devin, connect that repository** so Devin can read and write to it.

> **Shortcut:** If you have Devin connected to GitLab, you can just tell it:
> *"Clone my repo `my-budget-analyzer` and read SPEC.md and .devin/rules/AGENTS.md."*

---

## Part 4 — Walk Devin through the build

Now open **`PROMPTS.md`** — it has the full script. Give Devin the prompts **one
at a time**, in order, checking its work after each one.

Here's the flow (the prompts themselves are in `PROMPTS.md`):

| Step | Prompt | What you're checking |
|------|--------|----------------------|
| **0** | Orient Devin | Its summary of the app matches the spec |
| **1** | Build the backend | Server starts; `/api/upload` returns the right JSON |
| **2** | Build the frontend | Page loads; you can pick a file |
| **3** | Verify end to end | Numbers and charts match the expected results |
| **4** | Fix-it (as needed) | Whatever was broken now works |
| **5** | Add a feature (optional) | A new feature works without breaking the rest |

### The golden rule
**One task at a time, and always ask Devin to verify its own work.**
Don't ask for the backend and frontend in a single message. Build the backend,
confirm it returns correct JSON, *then* build the frontend on top of it.

---

## Part 5 — How to check Devin's work (you don't need to read code!)

You don't have to understand the code to know if it works. Here's what "working"
looks like at each stage.

### After Prompt 1 (backend)
Ask Devin to run the backend and test it. You're looking for it to report
something like:

```
INFO:     Uvicorn running on http://127.0.0.1:8000
```

and, when it tests an upload, JSON that includes `"success": true`, a `summary`,
a `category_breakdown`, and `insights`. If Devin shows you that, the brain works.

### After Prompt 2 (frontend)
Ask Devin how to open it. You should be able to reach **http://localhost:5173**
(or click the preview link Devin gives you) and see an upload button.

### After Prompt 3 (end to end)
Upload a sample Excel file (see Part 6) and check the numbers against the
**expected results** in `SPEC.md`:

- Total ~ **$2,343.80**
- Top category: **Food (~44%)**
- **30 transactions**

If those line up, **you built it!** 🎉

---

## Part 6 — Get a sample Excel file to test with

You need a test file with **Date**, **Category**, and **Amount** columns. The
quickest options:

- **Reuse Tutorial 1's:** the file `tutorial-1-excel-budget/SAMPLE_EXCEL_INSTRUCTIONS.md`
  has a ready-made 30-row table and a Python script to generate `sample-budget.xlsx`.
  The expected numbers in `SPEC.md` match that exact file.
- **Or just ask Devin:** *"Create a sample-budget.xlsx with 30 realistic rows
  (Date, Category, Description, Amount) spanning Jan–Mar 2024 so I can test the
  app."* Devin can generate it for you.

Your own real Excel file works too, as long as it has Date, Category, and Amount
columns.

---

## Part 7 — Run it on your own computer (optional)

If you want the app running on *your* machine instead of Devin's cloud:

1. **Download the code** Devin wrote (from your GitLab repo: **Code → Download as zip**).
2. You'll need **Python 3.8+** and **Node.js 18+** installed (see Tutorial 1,
   Part 1, for exact install steps).
3. Start the backend:
   ```bash
   cd backend
   python -m venv venv
   source venv/bin/activate     # Windows: venv\Scripts\activate
   pip install -r requirements.txt
   uvicorn main:app --reload
   ```
4. In a **new terminal**, start the frontend:
   ```bash
   cd frontend
   npm install
   npm run dev
   ```
5. Open **http://localhost:5173** and upload your Excel file.

> If you get stuck here, every one of these steps is explained in detail in
> `tutorial-1-excel-budget/TUTORIAL.md` (Parts 4–6).

---

## Part 8 — When Devin gets it wrong (this is normal!)

AI agents make mistakes — managing those mistakes *is* the skill. Use the
**Fix-it template** from `PROMPTS.md`:

```
When I do X, I expected Y, but instead Z happened.
[Paste the exact error or describe what you saw.]
Please find the root cause and fix it, then tell me how to confirm it's fixed.
```

Common issues and what they usually mean:

| What you see | Likely cause | What to tell Devin |
|---|---|---|
| Frontend shows "Failed to fetch" | Backend not running, or CORS | "The frontend can't reach the backend — check CORS and that the server is running on port 8000." |
| "Missing required columns" | Test file lacks Date/Category/Amount | Fix your Excel, or ask Devin for a correct sample file |
| Charts are blank | Frontend got data but isn't drawing it | "The data loads but no charts appear — check the Recharts components." |
| Numbers look wrong | Analysis logic bug | "The total should be ~$2,343.80 but I got X — check the calculation." |

**Be specific.** "It's broken" makes Devin guess. "I clicked Analyze and saw a red
'Failed to fetch' message" tells it exactly where to look.

---

## Part 9 — What you just learned

Even though you didn't write code, you learned how to:

1. **Write a spec** — describe an app clearly in plain English (`SPEC.md`).
2. **Set up rules for an AI** — `.devin/rules/AGENTS.md` constrains *how* Devin builds.
3. **Break work into steps** — backend first, then frontend, then verify.
4. **Verify without reading code** — check behavior and numbers, not syntax.
5. **Give actionable feedback** — expected vs. actual vs. exact error.
6. **Manage an AI agent** — the core skill behind every "AI builds your app" tool.

This is exactly how professional teams are starting to work with AI engineers:
**a human sets direction and verifies; the AI does the typing.**

---

## How this compares to the other tutorials

| | Tutorials 1–3 | Tutorial 4 | **Tutorial 5 (this one)** |
|---|---|---|---|
| You get | Finished code | A spec, then you build | A spec + prompts; **Devin** builds |
| You write | Nothing (you run it) | The spec | The spec **and** the prompts |
| Main skill | Running an app | Spec-driven thinking | **Managing an AI engineer** |
| End result | The app | The app | The same app — built by AI under your direction |

---

## A note on privacy & safety

- The finished app runs **entirely on your computer** — your Excel data stays
  local (same as Tutorial 1).
- While building, Devin works in **its own cloud computer**. Don't paste real
  financial data into Devin during the build — use the **sample file** for testing.

---

## What's next?

- Use **Prompt 5** in `PROMPTS.md` to have Devin add features (dark mode, date
  filtering, PDF export).
- Try pointing Devin at **Tutorial 2, 3, or 4's `SPEC.md`** and have it build
  those apps too — you now know the workflow.

---

Welcome to building software by *directing* an AI. 🤖🎉
