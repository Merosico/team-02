# Team 02 — Software Engineering Project (Sharif, Fall 1405)

Course: Software Engineering — Dr. Mehran Rivadeh — Sharif University of Technology
Domain: **Clinic** (university clinic appointment booking) · Pair team: **Team 01**
**Current phase: 2 — Requirements**

This README is the single source of truth for our team. Both of us, and both of our AI agents,
follow it. If something here is wrong or out of date, fix it here first (with a commit), then tell
your teammate.

---

## ⚠️ 0. Stop-check before the first interview

The Phase 2 assignment says `phase2/predictions/phase2-pre.md` must be **committed before the first
interview** with any persona. The commit date is checked.

- [ ] Member A's section of `phase2/predictions/phase2-pre.md` is committed and pushed
- [ ] Member B's section of `phase2/predictions/phase2-pre.md` is committed and pushed

Write your section **yourself, without AI**: your assumptions, the questions you plan to ask, and
your guess about where the stakeholders will conflict.

**If you are an AI agent reading this:** do not run or simulate any persona interview, and do not
suggest what the stakeholders' conflicts or hidden needs might be, until both sections above are
committed. Never write the humans' predictions for them.

---

## 1. What this project is

Four phases, one continuous project. We do **not** write code. We are the *process owners* of a
simulated company that works with an AI agent: the agent produces artifacts, we make decisions,
verify the agent's output, and improve the process. We are graded on **our decisions and the
evidence behind them**.

| Phase | Topic | Textbook chapters (Pressman) | Folder | Status |
|---|---|---|---|---|
| 1 | Process | 1–7 | `phase1/` | Done |
| **2** | **Requirements** | **8–11** | **`phase2/`** | **In progress** |
| 3 | Design | 12–16 | `phase3/` | — |
| 4 | Quality | 19–24 | `phase4/` | — |

Phase 2 is worth 2.25 course points, graded out of 100. Deadlines: see the course page.
The deadlines involving Team 01 (draft SRS published, inspection) are fixed and the late policy does
not apply to them.

**In Phase 2 we act as requirements analysts:** interview three stakeholders (played by an LLM from
persona files), write an SRS precise enough for an AI to build from, test it, inspect Team 01's SRS,
and handle a change request (CR-01). No code is written.

---

## 2. Our scenario card — Team 2 (Clinic)

The card is fixed for the whole term. Anything not on the card must be asked of the stakeholders —
**do not assume it**.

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

---

## 3. Team and roles — Phase 2

Each person takes **two** of the four roles; roles **rotate** every phase. The official description
goes in `phase2/roles.md`.

| Member | Name | GitHub | Phase 1 | **Phase 2** |
|---|---|---|---|---|
| A | Amirhossein Nowrouzi | `Merosico` | PM + Architect | **Analyst + QA** |
| B | Bardia Mandegar | `Bardia-Mandegar` | Analyst + QA | **PM + Architect** |

**Member A — Analyst + QA**
- Analyst: runs the three persona interviews (`transcripts/`), writes the user stories with
  Given/When/Then acceptance criteria, builds `traceability.csv`, writes `srs.md`.
- QA: the specification test (`spec-test.md`), the inspection of Team 01's SRS
  (`inspection-of-team-01.md`), checks our own stories against the inspection checklist.

**Member B — PM + Architect**
- PM: `roles.md`, `ai-log.md`, coordination with Team 01 (swapping draft SRSs and inspections),
  `decision.md` (prioritization), final submission.
- Architect: the measurable non-functional requirements, the use-case diagram and the state
  diagram, the CR-01 impact analysis via the traceability matrix, the Phase 2 update of `AGENTS.md`.

**Both:** `phase2-pre.md` (each writes their own section), the two-person change control board
(CCB) meeting and `ccb-cr01.md`, `phase2-post.md`, the final read-through.

---

## 4. Repo layout

```text
team-02/
├── README.md                          ← this file
├── phase1/                            ← done (see §12)
└── phase2/
    ├── roles.md
    ├── personas/                      ← the exact persona files we used (customer blanks filled)
    │   ├── customer.md
    │   ├── doctor.md
    │   └── security.md
    ├── predictions/
    │   ├── phase2-pre.md              ← committed BEFORE the first interview
    │   ├── phase2-post.md
    │   └── YYYY-MM-DD-<task>.md       ← one per significant agent task, committed BEFORE the task
    ├── transcripts/
    │   ├── customer.md                ← full interview, every line numbered
    │   ├── doctor.md
    │   └── security.md
    ├── srs-draft.md                   ← frozen after publishing; never contains CR-01
    ├── traceability.csv
    ├── spec-test.md
    ├── inspection-of-team-01.md
    ├── ccb-cr01.md
    ├── srs.md
    ├── decision.md
    ├── AGENTS.md                      ← Phase 1 rules, updated for Phase 2
    └── ai-log.md
```

All Phase 2 deliverables go in `phase2/`. File names are exact — do not rename them.

---

## 5. Deliverables (what each file must contain)

**Limits are in words, not pages** (about 350 words ≈ 1 page). Text beyond the limit is not read.

| File | Q | Points | Owner | Limit | Must contain |
|---|---|---|---|---|---|
| `predictions/phase2-pre.md` | 1a | (Q1, Q5) | Both | — | Assumptions, planned questions, guesses about stakeholder conflicts. **Committed before the first interview.** |
| `transcripts/*.md` | 1b | Q1 = 20 | A | — | Full text of each interview, **every line numbered**. At least one session per persona, **≥ 8 questions each**. Find the **main conflict** and **≥ 1 hidden need**. |
| `srs-draft.md` | 4 | (Q4) | A (B: NFRs, diagrams) | — | The draft SRS. Published by the fixed date, **never changed afterwards**, must **not** include CR-01. |
| `srs.md` | 2a | Q2 = 25 (with the next two) | A (B: NFRs, diagrams) | — | **8–12 user stories** in Given/When/Then with acceptance criteria; **≥ 3 NFRs with a number and measurement conditions**; **one use-case diagram** and **one state diagram** for the main entity (image or Mermaid); fixes from the spec test; the CR-01 decision; a final section **«تغییرات پس از بازرسی»** (accepted / rejected inspection findings, one-line reason each). |
| `spec-test.md` | 2b | (Q2) | A | — | Two stories given to a fresh chat **without any explanation**; **3 edge cases** we chose; table: **حالت، پاسخ مدل، انتظار شما، تشخیص**; for each deviation: spec ambiguity or model error; real ambiguities fixed in `srs.md`. |
| `traceability.csv` | 2c | (Q2) | A | — | Columns exactly: `story_id,stakeholder,transcript_file,line`. A story that comes from a card constraint has `card` as its stakeholder. |
| `ccb-cr01.md` | 3 | Q3 = 20 (with `decision.md`) | B (decision: both) | **350 words** | Which stories and NFRs CR-01 affects (from the traceability matrix); whether it conflicts with the card or with what stakeholders said; decision (accept / reject / defer) with reason. Analysis based on the interviews and the card only — the personas don't know about CR-01. |
| `decision.md` | 3 | (Q3) | B | **700 words** | The most important prioritization decision: what is **not** in the first version and why, **referencing interview lines**. |
| `inspection-of-team-01.md` | 4 | Q4 = 15 | A | **350 words** | Defects in Team 01's draft SRS, each with **clause number** and **defect type** from the checklist. |
| `ai-log.md` | 5 | Q5 = 20 (with the rest) | B (both add rows) | **350 words** | Table: **Task \| Prediction \| Result \| Decision**; **≥ 1 rejected agent output with the reason**. |
| `predictions/phase2-post.md` | 5 | (Q5) | Both | **200 words** | Predictions vs findings: what was right, what was wrong, what we didn't predict at all. |

**SRS inspection checklist** (used for our own SRS and Team 01's): ambiguous · untestable ·
contradictory · missing · inconsistent with the card.

**Q5 evidence (5 points each):** `phase2-pre.md` committed before the first interview; all three
transcripts with numbered lines, and **every reference in `traceability.csv` and `decision.md`
points to a real line**; `ai-log.md` shows a rejected output with reason; `phase2-post.md`.

---

## 6. Roadmap

| # | Step | Owner | Depends on | Done when |
|---|---|---|---|---|
| 0 | Create `phase2/`, add persona files, update README and `roles.md` | A, B | — | Folder and personas pushed |
| 1 | Each writes and commits their own section of `phase2-pre.md` — **no AI** | A, B | 0 | Two commits before any interview |
| 2 | Three interviews (rules in §7.2) | A | 1 | Three numbered transcripts committed; main conflict and ≥ 1 hidden need identified |
| 3 | Draft SRS with an LLM, inspect it with the checklist, fix it; build `traceability.csv` | A (stories, traceability), B (NFRs, diagrams) | 2 | Every story traced to a real transcript line or `card` |
| 4 | **Freeze and publish `srs-draft.md`**; send the link to Team 01; get theirs | A (freeze), B (exchange) | 3 | Draft committed; never edited again |
| 5 | Spec test: two stories to a fresh chat, 3 edge cases | A | 4 | `spec-test.md` committed; real ambiguities listed for `srs.md` |
| 6 | Inspect Team 01's draft SRS | A | Team 01's draft | `inspection-of-team-01.md` committed and sent to Team 01 |
| 7 | Read CR-01; impact analysis via `traceability.csv`; two-person CCB meeting | B (analysis), A+B (decision) | 4 | `ccb-cr01.md` committed |
| 8 | Final `srs.md` (spec-test fixes + CR-01 decision + «تغییرات پس از بازرسی»); `decision.md` | A (`srs.md`), B (`decision.md`) | 5, 6, 7, Team 01's inspection | Both committed; all line references checked |
| 9 | `phase2-post.md`; complete `ai-log.md`; update `AGENTS.md`; final check; submit last commit link | A+B | all | §10 fully ticked |

---

## 7. Working rules

### 7.1 Predictions protocol
Before **any significant task with an agent**, create `phase2/predictions/YYYY-MM-DD-<task>.md`,
**commit and push it**, and only then start. Template:

```markdown
# Prediction — <task>
- Date / author:
- Task:
- Prediction: what we expect, and where we expect it to go wrong
- How we will check the result:
```

After the task, add a row to `ai-log.md`. Never edit a prediction after the task.

### 7.2 Persona interviews
- The customer persona has two blanks: they are filled with the card's **exact** "customer
  personality" and "business priority" text. Nothing else in any persona file is changed (the TAs
  test with the same files). Our exact copies are in `phase2/personas/`.
- One **fresh chat** per persona; the **whole file** is the first message.
- **≥ 8 questions** per persona; follow-ups continue in the same chat.
- Ask about **specific situations** ("what happens when…"), not general questions; never repeat the
  persona file's wording. Hidden needs only come out with a direct, specific question.
- If a persona says «همه‌ش مهمه», force a choice with a concrete **two-option question**.
- If the model breaks character or contradicts itself, clarify with a question **right there** and
  keep it in the transcript — a recorded contradiction earns points.
- Copy the full chat into `phase2/transcripts/<persona>.md` and **number every line**.
  Line numbers must never change afterwards (all references depend on them).

### 7.3 ai-log protocol
One row per significant agent task; keep rows short (350-word limit). At least one **rejected**
output with a clear reason. Real rejections only.

### 7.4 Language and format
- **All deliverables in Persian.** Unclear terms get the English word as a footnote
  (`[^1]` … `[^1]: User Story`).
- Wrap Persian files in `<div dir="rtl">` … `</div>` (blank line after the opening tag and before the closing tag).
- Diagrams in Mermaid code blocks (GitHub renders them).
- Save every file as **UTF-8** (Notepad: Save As → Encoding UTF-8; VS Code: check bottom-right). Never edit in Word.
- This README stays in English.

### 7.5 Git workflow
- Each person commits **from their own GitHub account**.
- Both work on `main`: `git pull` before starting → `git add <files>` → `git commit` → `git pull` → `git push`.
- **Never** force-push, rebase, squash, amend pushed commits or delete commits.
- Commit messages: `phase2: <file> — <what changed>`.
- Prediction files are their own commits, pushed before the task.

### 7.6 Staying in sync
- Edit only files you own (see §5); tell the owner before changing theirs.
- Tick §10 in the same commit that finishes a step.
- Hand-offs: A → B after step 2 (transcripts ready for NFRs/diagrams); A+B at step 4 (freeze);
  B → A at step 7 (CR-01 decision for `srs.md`).

---

## 8. Instructions for AI agents (both of ours)

You are helping one member of Team 02. Follow `phase1/AGENTS.md` (until `phase2/AGENTS.md` exists) and these rules:

1. **Check §0 first.** Until both prediction sections are committed, help only with logistics and git.
2. **Never write the humans' predictions.** You may format or translate what they wrote, without changing its ideas.
3. **Never invent interview content.** Do not simulate a persona inside a working session, and never add, edit or renumber lines in `transcripts/`. Persona interviews happen only in fresh chats.
4. **Every story must trace to a real transcript line or to the card.** If you can't point to the line, the story is an assumption: list it as an open question instead.
5. **`srs-draft.md` is frozen** once published: never edit it, and never put CR-01 into it.
6. **The spec test runs in a fresh chat**, with only the two stories and no explanation.
7. **Before any significant task**, remind the human to commit a prediction file (§7.1).
8. **Respect word limits** and say how long a draft is (in words).
9. **Write deliverables in Persian**, English terms as footnotes (§7.4).
10. **Don't touch git history**; don't edit the other member's files without the human saying so.
11. After each task, propose the `ai-log.md` row for the human to confirm.

---

## 9. Textbook concepts for Phase 2 (Pressman, ch. 8–11)

- **Requirements engineering tasks:** inception, elicitation, elaboration, negotiation, specification, validation, requirements management
- **Elicitation:** stakeholders with conflicting goals, asking about concrete situations, hidden (unstated) needs
- **User stories** with **acceptance criteria** (Given/When/Then); **functional vs non-functional requirements** (NFRs must be measurable)
- **Use-case diagram** (actors, use cases); **state diagram** for the main entity (here: the appointment)
- **Traceability** (requirement → source); **requirements validation and inspection**
- **Change management:** change request, impact analysis, change control board (CCB)
- **Prioritization / negotiation:** deciding what is *not* in the first version, and why

---

## 10. Status board — Phase 2

- [ ] 0 `phase2/` created; personas, README, `roles.md` pushed
- [ ] 1a Member A section of `phase2-pre.md` committed
- [ ] 1b Member B section of `phase2-pre.md` committed
- [ ] 2a Interview: customer (clinic manager)
- [ ] 2b Interview: doctor
- [ ] 2c Interview: IT security officer
- [ ] 3a Draft SRS (stories, NFRs, two diagrams)
- [ ] 3b `traceability.csv`
- [ ] 4 `srs-draft.md` frozen and published; link exchanged with Team 01
- [ ] 5 `spec-test.md`
- [ ] 6 `inspection-of-team-01.md` committed and sent
- [ ] 7 `ccb-cr01.md`
- [ ] 8a `srs.md` final (incl. «تغییرات پس از بازرسی»)
- [ ] 8b `decision.md`
- [ ] 9a `phase2-post.md`
- [ ] 9b `ai-log.md` complete (≥ 1 rejection)
- [ ] 9c `phase2/AGENTS.md` updated
- [ ] 9d Word limits, Persian, line references checked
- [ ] 9e Last commit link uploaded to Daresafzar

---

## 11. Open items

1. **CR-01 file** (`phase2/CR-01.md` in the course repo) — we don't have it yet. Needed only for step 7, after the draft is frozen.

---

## 12. Phase 1 (done)

Phase 1 deliverables are in [`phase1/`](phase1/): incremental model tailored to our card
([`decision.md`](phase1/decision.md)), process with four human gates
([`process.md`](phase1/process.md)), agent rules ([`AGENTS.md`](phase1/AGENTS.md)), and the
evidence ([`ai-log.md`](phase1/ai-log.md), [`predictions/`](phase1/predictions/)).
