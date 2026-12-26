# FutureProofAI — CS Fresher Developer OS (2027 / 2028)

A zero-backend, local-first personal learning and placement dashboard designed to take a CS student from fundamentals to a strong fresher software developer ready for **2027 and 2028 hiring**.

Built around structured fundamentals, spaced revision, honest skill calibration, and AI-literate software engineering — all packed into a single self-contained [`index.html`](index.html) that runs anywhere (no build step, no server, no account required).

---

## Why This Exists

Most freshers either drown in random playlists or rely on copy-pasted AI code that fails the moment an interviewer asks *"why?"*, *"what's the Big-O?"*, or *"what breaks on empty input?"*.

**FutureProofAI** turns your daily prep into an adaptive operating system grounded in durable CS fundamentals and India's 2027/2028 hiring reality (tiered pay bands, GCC expectations, DSA + Core CS depth, and verifying AI-generated code). See [`docs/fresher_developer_mentor_prompt.md`](docs/fresher_developer_mentor_prompt.md) for the full mentor framework and market context that drives the curriculum.

---

## What It Does

### 1. Today & Auto-Adapting Strategy Engine
- **Time-Budget Slider (`0.5h` – `8.0h`)**: Dynamically restructures today's study blocks based on how much time you actually have:
  - **`≤ 1.0h` Micro-Consistency Mode** — protects your streak with due revisions or 1 focused drill.
  - **`1.5h – 4.5h` 40/30/20/10 Rhythm** — 40% DSA, 30% Building, 20% Core CS & SQL, 10% Revision & Comms.
  - **`≥ 5.0h` Deep Sprint Mode** — adds timed problems, mocks, and portfolio polish.
- **Auto Review Day**: Converts your selected day of the week (default Sunday) into a re-solve & weak-spot audit day.
- **Weak-Area Injection**: Automatically weaves flagged topics from your test scores and struggled problems into your daily plan.
- **Built-in Deep Work Timer** (`20m / 25m / 45m / 60m` presets), **14-day consistency heatmap**, **readiness score**, and **Learning Mode vs. Project Mode** toggle.

### 2. Roadmap & Tech Stack Tracker
- **Phase 0 → Phase 4** checklist with concrete exit tests:
  - **Phase 0:** Python, logic, dry runs, Git & Linux basics.
  - **Phase 1:** Java (21/25 LTS), OOP, core DSA patterns & SQL.
  - **Phase 2:** Trees, heaps, backtracking, graphs, DBMS & Spring Boot REST API.
  - **Phase 3:** Greedy/DP, tries, union-find, OS, Computer Networks, Docker/Cloud & AI-powered project.
  - **Phase 4:** LLD (SOLID/patterns), HLD basics, aptitude, mocks, STAR stories & 1-page resume.
- **Dual Track Switch**: Toggle between **2028 (18-Month Deep Track)** and **2027 (6-Month Compressed Track)**, which automatically highlights what to keep vs. trim.
- **Tech Priority Matrix**: Clear **Must Have / Should Have / Skip Until Later** guardrails.
- **Portfolio Project Tracker** (3 flagship projects) + **Auto-Generated 2-Week Action Plan** scaled to your daily hours.

### 3. DSA & Spaced Revision Log
- Pre-seeded starter problems across core patterns with a **Hint Ladder** (unlock Hint 1 → Hint 2 → Hint 3 only after trying your own approach).
- Tracks **Time/Space Big-O**, **edge cases checked**, language (`Java` / `Python` / `SQL`), and mastery status toward the 250–300 problem goal.
- **Automated `1 → 3 → 7 → 21 day` Spaced Revision Scheduler**:
  - `Pass →` advances the problem to the next interval (and eventually `Mastered`).
  - `Struggled` resets it to tomorrow and flags the pattern on your **Weak Areas Radar**.
- Add and edit your own problems anytime.

### 4. Smart Test Scorer & Diagnostics
- Built-in interactive quizzes covering:
  - **Starter Diagnostic (5 Qs)** — logic, dry runs, complexity intuition & edge cases
  - **DSA Complexity & Patterns**
  - **SQL & DBMS Mastery**
  - **Java, OOP, OS & Networks**
  - **System Design & AI Literacy** (including reviewing AI-generated code!)
- **Confidence Calibration**: Mark each answer as `Guess`, `Sure`, or `Rock Solid`. The scorer weights accuracy + confidence + speed, penalizing overconfident misses and flagging blind spots automatically.
- **External Test Logger**: Track LeetCode contests, HackerRank, TCS/Infosys mocks, and college tests alongside a live mastery trend chart.

### 5. Verified Knowledge Bank & Offline Cheat Sheets
- **22 curated, free/freemium learning resources** verified active as of December 2026 (CS50P, CS50x, University of Helsinki Java MOOC, NeetCode 150, Striver's A2Z, SQLBolt, LeetCode SQL 50, OSTEP, Kurose & Ross, Spring Boot Guides, System Design Primer, MIT Missing Semester, Learn Git Branching, OWASP, roadmap.sh, etc.).
- **5 built-in offline cheat sheets**:
  - DSA Pattern Trigger Matrix
  - Python ↔ Java Rosetta Stone
  - SQL Logical Execution Order & Window Functions
  - *"What Happens When You Open a URL?"*
  - AI Code Verification Checklist (2027/2028 Hiring)

### 6. Mentor Sync & Data Portability
- **One-Click AI Mentor Progress Log**: Generates a clean Markdown snapshot of your profile, readiness score, completed topics, DSA count, weak areas, and next step to paste straight into any AI chat session.
- **Feynman Explain-Back Scratchpad** for writing concepts in plain English.
- **JSON Backup Export / Import** + safe inline reset confirmation.

---

## How to Use It

### Option 1: Open Locally (Fastest)
1. Clone or download this repository:
   ```bash
   git clone https://github.com/DhanviND360/FutureProofAI.git
   ```
2. Double-click **`index.html`** to open it in any modern browser (Chrome, Edge, Firefox, Safari).

> *Tip:* You can also run a quick local static server if you prefer (`python3 -m http.server 8000` and visit `http://localhost:8000`).

### Option 2: Host Free on GitHub Pages
1. Go to **Settings → Pages** in this repository.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Choose branch `main` and folder `/ (root)`, then click **Save**.
4. Your personal dashboard will be live at:
   `https://dhanvind360.github.io/FutureProofAI/`

### Recommended First-Day Setup
1. Click **Edit Profile** on the Today tab and fill in your name, graduation year (`2027` or `2028`), target role tier, daily study hours, and review day.
2. Toggle Light/Dark mode anytime from the sidebar (desktop) or header (`◐`, mobile).
3. Head to **Smart Test Scorer → Starter Diagnostic (5 Qs)** to establish your baseline and populate your Weak Areas Radar.
4. Set today's available hours and knock out your first block.

---

## Privacy & Storage

- All progress, quiz history, notes, and streaks are stored **100% locally in your browser** via `localStorage`.
- Nothing is sent to any server or third-party analytics tool.
- Use **Mentor Sync & Log → Export JSON Backup** regularly if you switch browsers or devices.
- Styling loads the Tailwind runtime script from `gstatic.com` (works automatically online; core layout remains readable offline).

---

## Repository Structure

```text
FutureProofAI/
├── index.html                               # Standalone dashboard app (HTML + CSS + JS)
├── README.md                                # Overview, features & usage guide
└── docs/
    └── fresher_developer_mentor_prompt.md   # Standing mentor context & 2027/2028 roadmap source
```

---

## License

Built for personal learning and placement preparation. Feel free to fork, customize the curriculum or starter problem bank, and make it your own.
