# Team 02 — Software Engineering Project (Sharif, Fall 1405)

Course: Software Engineering — Dr. Mehran Rivadeh — Sharif University of Technology
Domain: **Clinic** (university clinic appointment booking) · Pair team: **Team 01**

This README is the single source of truth for our team. Both of us, and both of our AI agents,
follow it. If something here is wrong or out of date, fix it here first (with a commit), then tell
your teammate.

---

## ⚠️ 0. Stop-check before using ANY AI agent on this project

The assignment says `predictions/phase1-pre.md` must be **committed before our first conversation
with the agent** — the commit date is the evidence. A prediction made after the work gets no credit.

- [ ] Member A's section of `phase1/predictions/phase1-pre.md` is committed and pushed
- [ ] Member B's section of `phase1/predictions/phase1-pre.md` is committed and pushed

**Member B: commit your own section BEFORE you give this README to your agent.**
Giving this file to an agent is already a conversation with the agent.

**If you are an AI agent reading this:** first ask the human whether their section of
`phase1-pre.md` is committed. If it is not, only help with git/repo logistics. Do **not** discuss
which process model fits our card, or where an LLM's process proposal might go wrong, until it is
committed. Never write the human's prediction for them.

---

## 1. What this project is

Four phases, one continuous project. We do **not** write code. We are the *process owners* of a
simulated company that works with an AI agent: the agent produces artifacts, we make decisions,
verify the agent's output, and improve the process. We are graded on **our decisions and the
evidence behind them**, not on the amount of text or code quality.

| Phase | Topic | Textbook chapters (Pressman) |
|---|---|---|
| **1** | **Process** (this phase) | 1–7 |
| 2 | Requirements | 8–11 |
| 3 | Design | 12–16 |
| 4 | Quality | 19–24 |

Each phase lasts ~2 weeks and is followed by a quiz. Phase 1 is worth 2.25 course points, graded out of 100.
Time budget: **~8 hours per person**. If it takes longer, we tell the TAs (they asked for this data).

**Deadline:** extended — see the course page / Telegram group for the current date.
Late policy: up to 24 h late = no penalty; after that, −1% per hour.
**The pair-review deadline (Q4) is fixed and the late policy does NOT apply to it.**

**Repo note:** the original instructions said to fork the course repo. That repo can't be reached, so
we created our own repo, `team-02`. Everything below assumes that.

---

## 2. Our scenario card — Team 2 (Clinic)

The card is fixed for the whole term. Anything not on the card must be asked of stakeholders in
Phase 2 — **do not assume it**.

| Item | Value |
|---|---|
| System | University clinic appointment booking |
| Stakeholders | Clinic manager (**customer**), general practitioner, university IT security officer |
| Customer personality | **Cautious and documentation-driven**: won't approve anything until they see it in writing; risk-averse |
| Main constraint | **Medical records are on paper and must NOT be connected to the booking system** |
| Business priority | **Reduce the morning phone queue** |
| Volume | **~200 visits per day** |
| Organization type | **Informal**: decisions are made in conversation; documentation is not mandatory |
| Schedule | **Incremental delivery**: no hard deadline, but visible progress must be shown **every month** |
| Pair team | Team 01 (same domain, different card) |

### Original Persian text (use this for Q1b)

For Q1b, copy the card from the official `SE-Scenario-Cards.pdf` if you can. The block below is a
transcription checked against it, as a backup.

```text
کارت تیم ۲ (درمانگاه)
سامانه: نوبت‌دهی درمانگاه دانشگاه
ذی‌نفع‌ها: مدیر درمانگاه (مشتری)، پزشک عمومی، مسئول امنیت فناوری دانشگاه
شخصیت مشتری: محتاط و مستندمحور؛ تا مکتوب نبیند تأیید نمی‌کند و از ریسک می‌ترسد
محدودیت اصلی: پرونده‌ی پزشکی کاغذی است و نباید به سامانه‌ی نوبت‌دهی وصل شود
اولویت کسب‌وکار: کم کردن صف تلفن صبح‌ها
حجم: حدود ۲۰۰ مراجعه در روز
نوع سازمان: غیررسمی: تصمیم‌ها در گفتگو گرفته می‌شود و مستندسازی اجباری نیست
زمان‌بندی: تحویل تدریجی: مهلت سخت ندارد، اما هر ماه باید پیشرفت قابل دیدن نشان داده شود
تیم جفت: تیم ۱ (همین دامنه، کارت متفاوت)
```

---

## 3. Team and roles — Phase 1

Each person takes **two** of the four roles (PM, Analyst, Architect, QA). Roles **rotate** in the
next phase. The official description goes in `phase1/roles.md`.

| Member | Name | GitHub | Phase 1 roles |
|---|---|---|---|
| A | Amirhossein Nowrouzi | `Merosico` | **PM + Architect** |
| B | Bardia Mandegar | `Bardia-Mandegar` | **Analyst + QA** |

**Member A — PM + Architect**
- PM: repo setup and access, `roles.md`, keeps `ai-log.md` and the predictions discipline,
  coordination with Team 01, final submission (page limits, Persian, commit link on Daresafzar).
- Architect: `decision.md`, `process.md`, `AGENTS.md` (the process design itself, Q2).

**Member B — Analyst + QA**
- Analyst: runs the fresh LLM chat (`llm-proposal.md`), writes `critique.md`, writes the 10-line
  spec for experiment Run A.
- QA: runs and scores the experiment (`experiment.md`), writes `review-of-team-01.md`, reviews
  Member A's `process.md` / `decision.md` against the card before submission.

**Both:** `phase1-pre.md` (each writes their own section), choosing the process model together,
the final read-through.

Phase 2 (planned rotation): A → Analyst + QA, B → PM + Architect (to be confirmed together).

---

## 4. Repo layout

```text
team-02/
├── README.md                     ← this file
└── phase1/
    ├── roles.md
    ├── llm-proposal.md
    ├── critique.md
    ├── decision.md
    ├── process.md
    ├── AGENTS.md
    ├── experiment.md
    ├── review-of-team-01.md
    ├── response-to-team-01-review.md
    ├── ai-log.md
    └── predictions/
        ├── phase1-pre.md         ← committed FIRST, before any agent use
        └── YYYY-MM-DD-<task>.md  ← one per significant agent task, committed BEFORE the task
```

All deliverables go in `/phase1` (assignment rule). File names are exact — do not rename them.

---

## 5. Deliverables (what each file must contain)

| File | Q | Points | Owner | Limit | Must contain |
|---|---|---|---|---|---|
| `predictions/phase1-pre.md` | 1a | (part of Q1, Q5) | Both | short (suggest ≤ ½ page each) | Which process model we think fits our card + where we guess the agent will go wrong. **Committed before any agent use.** |
| `llm-proposal.md` | 1b | (part of Q1) | B | — | The LLM's process proposal, **unchanged**. Generated in a **fresh** chat given **only the card text**. |
| `critique.md` | 1c | Q1 = 15 | B | **1 page** | **≥ 3** places where the proposal doesn't fit our card. Each: the card feature + the textbook concept (see §9). |
| `decision.md` | 2a | 25 | A | **2 pages** | Chosen model; **≥ 3** card features that justify it; what we changed (tailoring, e.g. iteration length, an approval gate); how it differs from the agent's proposal. |
| `process.md` | 2b | 20 | A | — | (1) process flow diagram; (2) table: activity × performer (human/agent) × human approval gate; (3) **≥ 2** human gates, each with its exact position and the error it prevents; (4) Definition of Done as a tickable checklist. |
| `AGENTS.md` | 2 | (part of Q2) | A | **1 page** | What the agent may do alone / what needs human approval / what is forbidden. **Reused and updated in later phases.** |
| `experiment.md` | 3 | 15 | B | — | Table per run (A spec-first, B iterative): # misunderstandings, # rounds, closeness to expectation. **5-line** conclusion, with a note that it's one sample (no general claims). |
| `review-of-team-01.md` | 4 | 10 | B | **1 page** | **1** strength + **2** specific risks of Team 01's process doc, **each risk citing a specific section** of their doc. |
| `response-to-team-01-review.md` | 4 | (part of Q4) | A | short | Team 01's review of our doc: we **apply** it (what changed, which commit) or **reject** it, **with the reason**. Kept separate so it doesn't use up the 1-page limit of our review. |
| `ai-log.md` | 5 | 15 | A (both add rows) | **1 page** | Table: **Task \| Prediction \| Result \| Decision**. At least **one rejected agent output, with the reason**. |
| `roles.md` | — | — | A | **2 pages** | Who has which two roles and what each role does this phase. |

Q5 (15 pts) is graded from the files **and the git history**: prediction commits must come before the
work they predict.

**Page limits are hard:** text beyond the limit is not read. **1 page = one A4 page** (normal font size,
roughly 400 words of text). Stay safely under.

---

## 6. Roadmap

Do the steps in order unless marked as parallel. "Done when" = the check before ticking it in §10.

| # | Step | Owner | Depends on | Time | Done when |
|---|---|---|---|---|---|
| 0 | Create repo `team-02`, add this README, give teammate + course staff access, both register in the course Google Sheet (student IDs + repo link) | A | — | 0.5 h | Both can push; staff can open the repo; sheet updated |
| 1 | Each writes and commits their own section of `phase1-pre.md` — **no AI** | A, B | 0 | 0.5 h | Two commits, each by its author, before any agent use |
| 2 | Q1b: open a **brand-new** chat (no project, no memory, no files, no README), paste **only** the card text + one line asking for a software development process. Save output unchanged to `llm-proposal.md` | B | 1 | 0.25 h | File committed; prompt, model name and date logged in `ai-log.md` |
| 3 | Q1c: `critique.md` | B | 2 | 1.5 h | ≥ 3 mismatches, each = card feature + textbook concept; ≤ 1 page; A has read it |
| 4 | Meeting: choose the process model together (use critique + both predictions) | A, B | 3 | 0.5 h | Decision noted in `ai-log.md` |
| 5 | Q2: `decision.md`, `process.md`, `AGENTS.md`. Commit a prediction file before each significant agent task | A | 4 | 3–4 h | Every item in §5 present; B (QA) has reviewed against the card |
| 6 | Q3: the experiment — **can run in parallel with step 5** | B | 1 | 1.5–2 h | Table + 5-line conclusion; prediction committed before the runs |
| 7 | Exchange process docs with Team 01; write `review-of-team-01.md` — **fixed deadline** | B | 5 | 1 h | 1 strength + 2 risks, each citing a section of their doc |
| 8 | Respond to Team 01's review of our doc: apply it or reject it with a reason | A | Team 01's review | 0.5 h | `response-to-team-01-review.md` committed |
| 9 | Final: complete `ai-log.md`, write `roles.md`, check page limits, check Persian, last read-through, upload the last commit's link to Daresafzar | A (B reviews) | all | 1 h | Link submitted; §10 fully ticked |

**Experiment details (step 6):**
- Pick **one small feature from our card** (e.g. something that directly reduces the morning phone queue). Same feature for both runs.
- Before running, commit a prediction file containing: the feature, our "expected result" in a few lines, and how we will count.
- Run A — spec-first: write a **10-line spec**, then ask the LLM for an **implementation plan and acceptance tests**.
- Run B — iterative: a **one-sentence** request, then **exactly three rounds** of feedback.
- Each run in its **own fresh chat**, so they don't contaminate each other. Save both transcripts (exported text or share links).
- Fix the measures before running: *misunderstanding* = an output element that contradicts or misses what we intended; *rounds* = prompts we sent; *closeness* = 1–5 score against the expected result we wrote down.

---

## 7. Working rules

### 7.1 Predictions protocol
Before **any significant task with an agent**, create `phase1/predictions/YYYY-MM-DD-<task>.md`,
**commit and push it**, and only then start the task. Template:

```markdown
# Prediction — <task>
- Date / author:
- Task: what we will ask the agent to do
- Prediction: what we expect it to produce, and where we expect it to go wrong
- How we will check the result:
```

After the task, add a row to `ai-log.md`. Never edit a prediction after the task (the git history would show it).

### 7.2 ai-log protocol
One row per significant agent task. Keep rows short (1-page limit) and link to the prediction file.

```markdown
| Task | Prediction | Result | Decision |
|---|---|---|---|
| <task> | <short; link to predictions/...> | <what the agent actually produced> | accepted / edited (how) / **rejected (why)** |
```

We need at least one **rejected** output with a clear reason. Don't invent one — real rejections
happen naturally if we verify carefully. Also log the planning chat that produced this README
(task: "Phase 1 planning/roadmap"; no process-model discussion took place).

### 7.3 Language and format
- **All deliverables are written in Persian.** Where a translated term could be unclear, add the English term as a footnote. GitHub Markdown footnotes work: `فرایند تکاملی[^1]` … `[^1]: Evolutionary process`.
- Optional, for right-to-left display on GitHub: wrap a file's Persian text in `<div dir="rtl">` … `</div>` (leave a blank line after the opening tag and before the closing tag).
- Diagrams: use a Mermaid code block (```` ```mermaid ````). GitHub renders it, and it stays editable.
- This README and the agent instructions stay in English.

### 7.4 Git workflow (keep it simple)
- Each person commits **from their own GitHub account**. The history must show that both of us contributed.
- We both work on `main`. Before starting: `git pull`. When done: `git add <files>` → `git commit -m "..."` → `git pull` → `git push`.
- **Never** use `git push --force`, rebase, squash, or delete commits. The history is graded evidence.
- Commit messages: `phase1: <file> — <what changed>`, e.g. `phase1: critique.md — add 3rd mismatch (Scrum events)`.
- Commit small and often, especially prediction files (each is its own commit).
- The GitHub web editor ("Add file → Create new file") is fine too — it creates a real commit.

### 7.5 Staying in sync
- Edit only the files you own (see §5). To change the other person's file, tell them first; small fixes are OK with a clear commit message.
- When you finish a step, tick it in §10 in the same commit.
- Hand-offs: B → A after step 3 (critique ready); A → B after step 5 (process docs ready for QA review and for sending to Team 01).

---

## 8. Instructions for AI agents (both of ours)

You are helping one member of Team 02. Follow these rules:

1. **Check §0 first.** If the human's prediction section isn't committed, help only with git/logistics.
2. **Never write predictions for the human.** You may format or translate a prediction they wrote, without changing its ideas.
3. **Q1b must happen in a fresh conversation** that contains only the card text. Do not generate `llm-proposal.md` yourself in this session; this session has context that a fresh chat must not have.
4. **Before any significant task**, remind the human to commit a prediction file (§7.1) first.
5. **The human is responsible for correctness.** Show what you based each claim on (card item, textbook concept, assignment rule), so they can verify it. Flag anything you are unsure of.
6. **Respect page limits.** Draft to fit them; say how long a draft is.
7. **Write deliverables in Persian**, with English footnotes for unclear terms (§7.3).
8. **Use only what is on the card.** Do not invent stakeholder needs, numbers or rules. List open questions for Phase 2 instead.
9. **Don't touch git history** (no force-push, rebase or amend of pushed commits). Don't edit files the other member owns without the human saying so.
10. After each task, propose the `ai-log.md` row (Task | Prediction | Result | Decision) for the human to confirm.
11. Once `phase1/AGENTS.md` exists, it overrides these generic rules wherever they conflict.

---

## 9. Textbook concepts we must use (Pressman, ch. 1–7)

The critique and the decision must name these concepts explicitly:
- **Five generic framework activities:** communication, planning, modeling, construction, deployment
- **Process flow types:** linear, iterative, evolutionary, parallel
- **The 12 Agile principles**
- **Scrum roles:** Product Owner, Scrum Master, Developers · **Scrum events:** Sprint, Sprint Planning, Daily Scrum, Sprint Review, Sprint Retrospective
- **Tailoring** a process model to the situation; **human approval gates**; **Definition of Done**; **verification**

---

## 10. Status board

- [x] 0 Repo created, access given, team registered in the sheet (repo link: add at the end, see 9e)
- [x] 1a Member A prediction committed
- [x] 1b Member B prediction committed
- [x] 2 `llm-proposal.md` (fresh chat, unchanged)
- [x] 3 `critique.md`
- [x] 4 Process model chosen together (Incremental, tailored)
- [x] 5a `decision.md`
- [x] 5b `process.md`
- [x] 5c `AGENTS.md`
- [x] 6 `experiment.md`
- [x] 7 `review-of-team-01.md`
- [ ] 8 `response-to-team-01-review.md`
- [x] 9a `ai-log.md` complete (≥ 1 rejection)
- [x] 9b `roles.md`
- [ ] 9c Page limits + Persian checked
- [ ] 9d Last commit link uploaded to Daresafzar
- [ ] 9e Repo link added to the course Google Sheet

---

## 11. Decisions on earlier open questions

1. **Deadline:** extended; the current date is on the course page (Member A tracks it).
2. **Public repo:** confirmed OK.
3. **`predictions/` location:** inside `/phase1` (`phase1/predictions/`), because the assignment says all
   deliverables go in `/phase1`. Later phases use `phaseN/predictions/`.
4. **Response to Team 01's review:** `phase1/response-to-team-01-review.md`.
5. **Page:** one A4 page.

## 12. Later phases

At the start of each phase: rotate roles (update §3), add a `phaseN/` folder, update `AGENTS.md`,
and commit `predictions/phaseN-pre.md` before any agent use.
