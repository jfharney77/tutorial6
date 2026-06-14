# 📋 Excel Budget Analyzer — App Specification

**Written by:** A Non-Technical User
**Date:** June 14, 2026
**Purpose:** Have Devin (an AI software engineer) build me an app that turns my
Excel budget into beautiful charts and insights.

---

## What I Want

I keep my expenses in an Excel file, but staring at rows of numbers tells me
nothing. I want a little web app that I run on my own computer where I can:

1. Upload my Excel budget file
2. See where my money actually goes (by category)
3. See how my spending changes over time
4. Get plain-English insights ("You spent 44% on Food")

I am **not** a programmer. I want **Devin** to write all the code. My job is to
describe what I want clearly and check that it works.

---

## My Excel File

It looks like this:

| Date       | Category      | Description        | Amount |
|------------|---------------|--------------------|--------|
| 2024-01-05 | Food          | Grocery shopping   | 85.50  |
| 2024-01-07 | Transport     | Gas                | 45.00  |
| 2024-01-10 | Entertainment | Movie tickets      | 30.00  |

- The columns I always have are **Date**, **Category**, and **Amount**.
- Sometimes there are extra columns like Description — those can be ignored.
- I don't want to change my Excel file to use the app.

---

## How It Should Work

### Uploading
1. I open the app in my browser.
2. I click a button to choose my Excel file.
3. I click "Analyze My Budget".
4. A moment later, my results appear.

### What I Want to See
- **Summary cards** at the top: total spent, top category, average per day, and
  the date range / number of transactions.
- **A pie chart** showing spending by category, each category a different color.
- **A line chart** showing spending over time (day by day).
- **A list of insights** in plain English.
- **A table** listing each category with its amount and percentage, biggest first.

### If Something Goes Wrong
- If I upload the wrong kind of file, or my Excel is missing the Date/Category/
  Amount columns, the app should tell me clearly what's wrong — not crash or show
  a scary error.

---

## What I DON'T Want

- I don't want to create an account or log in.
- I don't want my financial data sent to the cloud — it must stay on my computer.
- I don't want it to be cluttered with features I won't use.

---

## Expected Results (my test file)

When I upload my sample file (30 rows, Jan–Mar 2024), I expect roughly:

- **Total Spent:** ~$2,343.80
- **Top Category:** Food (~$1,041.30, ~44%)
- **Categories:** Food, Transport, Shopping, Entertainment, Utilities
- **Date Range:** Jan 5 – Mar 15, 2024 (70 days)
- **Daily Average:** ~$33.48
- **30 transactions**

If the numbers come out close to this, I'll know it works.

---

## Technical Requirements (what I know)

- It should run on my computer (Windows or Mac).
- Backend in **Python (FastAPI)**, frontend in **React (with Vite)** — this
  matches the rules in `.devin/rules/AGENTS.md`.
- It should be fast and look nice.

---

## Nice-to-Have (Future)

If it's easy to add later:
- A dark mode toggle
- Filter by date range
- Export the results as a PDF
- Compare two months side by side

---

## Summary

**In one sentence:** I want a local web app where I upload my Excel budget and
instantly see charts, totals, and plain-English insights about my spending —
built for me by Devin.
