# CardioContext

**Correlate heart rate spikes with activity data — so your doctor sees the full picture.**

I have a pacemaker and use a Garmin Tactix watch with a Garmin HRM-Pro heart rate monitor. Every workout is logged in Garmin Connect. But when my cardiac monitor flags a spike and I go in for an appointment, the doctor just sees a number — 175 bpm — with no context. I have to scroll back months to show that I was doing a heavy strength training session that day.

CardioContext solves that. It links HR events to Garmin activities, classifies spikes as exercise-related vs. unexplained, and generates a clean doctor report — eliminating false positives before they ever reach a physician's desk.

---

## Live Demo

[cardiocontext on Perplexity Computer](https://www.perplexity.ai/computer/a/cardiocontext-YIpFavsEQquahi7Owo1.DQ)

---

## Project Structure

```
cardiocontext/
├── client/              # React frontend (Vite + Tailwind + shadcn/ui)
│   └── src/
│       ├── pages/       # Dashboard, HR Events, Activities, Reports
│       └── components/  # Layout, UI library components
├── server/              # Express.js backend
│   ├── routes.ts        # API routes
│   └── storage.ts       # Drizzle ORM / SQLite storage layer
├── shared/
│   └── schema.ts        # Database schema (activities, hr_events, reports)
├── agent/
│   ├── cardiocontext_agent.py   # Agentic HR spike classifier (Python)
│   └── reports/                 # Generated doctor reports saved here
├── widgets/
│   ├── widget1-spike-logger.html     # Standalone HR Spike Logger
│   ├── widget2-activity-tagger.html  # Activity Context Tagger
│   └── widget3-timeline.html         # Activity-HR Timeline Chart
├── garmin_activities.csv   # 154 real Garmin activities (Apr 2024–Mar 2026)
└── package.json
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React, Vite, TypeScript, Tailwind CSS, shadcn/ui |
| Backend | Express.js, Node.js |
| Database | SQLite via Drizzle ORM |
| Charts | Recharts |
| Agent | Python 3, standard library only |

---

## Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) version 18 or higher
- Python 3.8 or higher (for the agent script)

### 1. Install dependencies

```bash
npm install
```

### 2. Run the app (development mode)

```bash
npm run dev
```

Then open [http://localhost:5000](http://localhost:5000) in your browser.

The app seeds itself with 44 Garmin activities and 7 HR spike events on first run.

### 3. Build for production

```bash
npm run build
npm start
```

---

## The Agentic Classifier (Part 4)

The `agent/cardiocontext_agent.py` script automatically classifies all HR spike events against your Garmin activity data.

```bash
python3 agent/cardiocontext_agent.py
```

**How it works:**
- Loads `garmin_activities.csv` (154 real activities)
- For each HR spike, checks if a Garmin activity exists within ±1 day where max HR ≥ 80% of spike, OR if a known high-intensity activity type was logged that day
- Classifies each spike as `EXERCISE-RELATED` or `UNEXPLAINED`
- Saves a plain-language doctor report to `agent/reports/`

**Sample output from real data:**
```
[OK] 2025-06-17 10:23: 230 bpm -- EXERCISE-RELATED (Strength Training, max HR: 230)
[OK] 2025-08-27 09:15: 184 bpm -- EXERCISE-RELATED (Stair Stepper)
[OK] 2025-10-10 11:40: 175 bpm -- EXERCISE-RELATED (Strength Training)
[OK] 2025-09-16 08:55: 180 bpm -- EXERCISE-RELATED (Stair Stepper, max HR: 180)
[OK] 2026-02-09 14:10: 169 bpm -- EXERCISE-RELATED (Strength Training)
[OK] 2025-11-20 09:30: 173 bpm -- EXERCISE-RELATED (Strength Training)
[OK] 2025-09-24 10:05: 170 bpm -- EXERCISE-RELATED (Strength Training)
[!!] 2025-12-15 02:30: 168 bpm -- UNEXPLAINED (No matching activity -- 2am alert)

SUMMARY: 8 events | 7 exercise-related (88%) | 1 unexplained
```

---

## Standalone Widgets

The `widgets/` folder contains three self-contained HTML files — no install required, just open in a browser:

| File | Description |
|---|---|
| `widget1-spike-logger.html` | Log and color-code HR spike events |
| `widget2-activity-tagger.html` | Tag unexplained events with activity context |
| `widget3-timeline.html` | Chart.js timeline of max HR per workout session |

---

## Features

- **Dashboard** — Explanation rate tracker, stats cards, recent event feed
- **HR Events** — Color-coded severity system (Critical ≥180, High ≥160, Elevated ≥140)
- **Activities** — Full Garmin activity log with real-time filter and search
- **Reports** — Doctor-ready PDF/text summaries with explanation rate and event breakdown
- **Dark mode** — Full dark/light toggle
- **Source tagging** — Garmin-imported vs. manually added entries are labeled separately
- **Agentic workflow** — Python agent auto-classifies spikes without manual review

---

## Background

This project was built for Module 3 of an AI-Assisted Application Development course, exploring four progressive levels of AI tooling:

1. **Chat-Based Prototypes** — Three standalone HTML widgets built in a Claude chat interface
2. **AI-First App Builder** — Full-stack app scaffolded with an AI-first builder
3. **IDE Development** — Five new features added via VS Code with AI code assistants
4. **Agentic AI** — Python script that autonomously classifies HR spikes end-to-end

---

## Data Note

`garmin_activities.csv` contains 154 real activities transcribed from Garmin Connect (April 2024–March 2026). When a full Garmin export arrives (`.fit` or `.csv`), the agent script can be updated to import directly from that file.

---

## License

MIT — feel free to fork and adapt for your own cardiac monitoring needs.
