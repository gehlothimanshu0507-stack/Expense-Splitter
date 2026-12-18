# Expense Splitter 

A full-stack web app for splitting shared expenses in IIT-R hostel life—a clean, practical Splitwise made for your room, mess table, trip, or club event. Users can create groups, log expenses with equal, exact amount, or percentage splits, track live balances of who owes whom, and get a Settle-Up plan that minimizes the total number of payments needed.


## Tech Stack
- **Frontend:** React (JavaScript)
- **Backend:** Node.js, Express
- **Database:** MySQL
- Or any other techstack that you may be comfortable with

## 4-Week Roadmap (Learn + Build)
- **Week 1 — Web & Database Basics:** Learn the stack, design the 4 core tables (`users`, `groups`, `expenses`, `splits`), and build basic login/signup + creating a group saved to the database.
- **Week 2 — Expense Tracking (Core MVP):** Build the "Add Expense" form supporting Equal, Exact, and Percentage splits (storing amounts in integer paise to avoid rounding errors), plus group expense history and edit/delete.
- **Week 3 — Settle-Up Plan & UI:** Implement the Settle-Up logic that reduces group debts into the fewest possible transfers, add a "Record Settlement" button, and build a clean, mobile-friendly UI.
- **Week 4 — Testing, Stretch & Demo:** Test with 3–4 friends on real hostel/trip bills, fix edge cases, deploy live, and record a 2-minute demo video. *(Optional stretch: UPI payment links or CSV export.)*

## How to Get Started & Contribute
1. **Fork** this repository to your own GitHub account.
2. Open an **initial Pull Request (PR) against `main`** containing just a `README.md` (with your brief plan/proposed approach—it doesn't need to be final yet).
3. Once your initial PR is submitted, a separate branch named after your **GitHub username** will be created in this repository, and your PR will be redirected to that branch.
4. For all subsequent work, submit PRs targeting **your own branch** (not `main`) with small, clear commits.

## Deliverables
- Deployed web app with user accounts, groups, and equal/exact/percentage splits
- Working Settle-Up flow that minimizes payments and records settlements
- Clean GitHub repository with `README.md`, short project notes (tools used, what broke, what you learned), and a 2-minute demo video
  
**Week-by-Week Implementation**
Week 1: Basics and Auth
[1] Learn Express, React basics, and core SQL
[2] Set up monorepo, ESLint, .env.example
[3] Write schema.sql and connect MySQL with a connection pool
[4] Signup, login, GET /auth/me, auth middleware
[5] Create group, list my groups, add member by email
[6] React pages: Login, Signup, Groups list, Create Group

**Done when: I can sign up, log in, create a group, and see it saved in MySQL.**

Week 2: Expense Tracking (Core MVP)
[1] splitEqual, splitExact, splitPercent pure functions with unit tests
[2] Validation: exact shares sum to total, percentages sum to 100
[3] POST /groups/:id/expenses (transactional insert into expenses + splits)
[4] Expense history endpoint and page
[5] Edit and delete expense
[6] React "Add Expense" form with split-type toggle and live preview of shares

**Done when: I can add, edit, and delete expenses of all three types, and shares always sum to the total paise.**

Week 3: Settle-Up and UI
[1] Balances endpoint (paid − owed ± settlements)
[2] settleUp(net) with unit tests (empty group, already settled, 3-way cycle, uneven amounts)
[3] POST /groups/:id/settlements and a "Record Settlement" button
[4] Balances and Settle-Up pages
[5] Mobile-friendly UI pass, loading and error states

**Done when: The plan shows the fewest transfers, and recording a settlement updates balances correctly.
**
Week 4: Testing, Deploy, Demo
[1] Try it with 3–4 friends on real hostel or trip bills
[2] Fix edge cases found (see section 7)
[3] Deploy client, server, and database; set production env vars and CORS
[4] Record a 2-minute demo video
[5] Finish project notes below
[6] Stretch: UPI deep links (upi://pay?pa=...&am=...), CSV export

 **Edge Cases to Handle**
Exact amounts that don't sum to the total (reject)
Percentages that don't sum to 100 (reject)
Uneven division (largest-remainder rounding)
Payer not part of the split
Zero or negative amounts
Editing or deleting an expense after settlements exist
Removing a member who still has a non-zero balance
Duplicate submissions (disable button while saving)
Non-member trying to access a group (403)

** Testing Strategy**
Unit tests (Jest): split functions and settle-up. Include a property check that shares always sum to the total and that net balances sum to zero.
API tests (Supertest): auth flow, group access control, add expense, settle-plan.
Manual testing: real bills with friends in Week 4.
