<div align="center">

# Hi, I'm Thomas 👋

**Operations-minded builder — I turn manual HR & payroll work into small, reliable tools.**

`Python` · `SQL` · `Excel / Google Sheets` · `AI agents` · `GitHub Actions`

</div>

---

I enjoy the part of the job where you sit with the people doing the work, find the step that eats their afternoon, and remove it — with a spreadsheet formula if that's enough, a Python script if it isn't, and a measured before/after either way.

Based in Italy, open to **operations & automation** roles where product thinking and hands-on building meet: understanding what slows a team down, building the simplest thing that fixes it, and checking that it actually helped.

## What I focus on

- **Payroll & HR ops automation** — timesheets, attendance, leave, payroll input checks, the spreadsheets everyone is afraid to touch.
- **HR inbox triage** — turning a shared mailbox into structured, prioritised, auditable queues.
- **Internal ops tooling** — small, dependency-light tools that make request flows and bottlenecks visible without a vendor.
- **Data quality** — deterministic pipelines with validation and explicit "needs a human" flags, so automation never silently guesses.

## Things I've built

| Project | The problem | What it does | Stack |
|---|---|---|---|
| **[payroll-timesheet-auditor](https://github.com/Thomas-afk01/payroll-timesheet-auditor)** | Timesheets arrive as messy CSV/XLSX files and payroll only discovers missing punches, overlapping shifts or overtime breaches after the fact | Audits attendance data against configurable rules (overtime, night hours, weekends, missing/duplicate punches), produces a multi-sheet Excel report with severity-ranked anomalies and exits non-zero when something needs a human | Python, openpyxl, pytest, GitHub Actions |
| **[hr-mail-triage-agent](https://github.com/Thomas-afk01/hr-mail-triage-agent)** | The HR/payroll inbox is a queue of Italian emails (holidays, sick leave, payslips, contracts) that all look the same until someone reads them | Turns `.eml`/`.txt` messages into structured, priority-ranked tickets with dates and a human-review flag — optional OpenAI-compatible LLM engine with strict JSON validation, deterministic rule fallback when there is no key or the model misbehaves | Python (stdlib), LLM APIs, pytest |
| **[ops-request-tracker](https://github.com/Thomas-afk01/ops-request-tracker)** | Internal requests get lost in chat and nobody can say where the bottleneck is | Zero-dependency internal web tool: submit requests, follow the status lifecycle, and read SLA / aging / throughput metrics per category from a dashboard or JSON API | Python stdlib (`http.server`, `sqlite3`), pytest |
| **[studypilot](https://github.com/Thomas-afk01/studypilot)** | Studying a long plan means juggling notes, sources and quizzes across different tools | Plan-first study companion: a Markdown plan or a goal becomes an ordered path with a source-grounded AI tutor (NotebookLM-style citations), quizzes, spaced reviews and a progress dashboard — works offline, FastAPI + SQLite + vanilla JS | Python, FastAPI, SQLite, LLM APIs, vanilla JS |

## Case study: D&D 3.5 compendium — a rules database built like an ETL pipeline

**Context.** A D&D 3.5 campaign runs on tens of thousands of rules (manoeuvres, spells, feats, domains) spread across dozens of sourcebooks and fan wikis. During a session you need one answer, fast, from one place — and the same data has to stay clean enough for an app that resolves prerequisites and tracks a character sheet.

**What I built** *(private repos — walkthrough on request)*.

1. **Deterministic ETL pipeline (Python + MongoDB).** Scrapers, normalisers and validators (200+ scripts) pull from dndtools.net and PDF text sources, strip the HTML/OCR noise, and snapshot every batch before it lands in the database `DnD3e5`:
   - **208 manoeuvres**, **3,000+ spells** (English + Italian editions), **3,608 feats**, **123 domains**;
   - a stable unique key per record (`book/slug--id`) so re-imports are idempotent and collisions are caught, not overwritten;
   - a **prerequisite graph across feats**, stored in both directions (*prerequisite feats* / *required by*), validated so no dangling link survives an import;
   - validation scripts that compare the scraped values against the source text and fail the batch when extraction disagrees.
2. **Nextcloud app `dndcompendium` (PHP REST API + Vue 3 SPA).** A real product on top of that data: a PHP backend on `ext-mongodb` exposing `/api/v1/` endpoints, a three-column Vue UI, a **tri-state AND/OR filter engine** (neutral → include → exclude) across discipline, level, action type, source and full text, plus per-user character state saved server-side.

**What it taught me.** Parsing real-world text is **20% extraction and 80% validation**: the pipeline is only trustworthy if every import can be proven against its source. It's also where "deterministic first, model second" became a design rule for me — the same principle the HR tools above follow, where the LLM is optional and the rule engine always works.

## How I work

- **Find the bottleneck first.** Automating the wrong step just makes the queue move faster somewhere else.
- **The simplest tool that works wins.** Sheet formula → no-code → script → app, in that order. Complexity has to earn its place.
- **Measure the impact.** Time saved, error rate, cycle time. If it can't be measured, it isn't finished.
- **Ship, then improve.** A rough script in production beats a perfect design document.

## Toolbox

| Area | Tools |
|---|---|
| Language & data | Python (stdlib, pandas, openpyxl), SQL, MongoDB, JSON / CSV / EML processing |
| Automation & AI | LLM APIs (OpenAI-compatible), deterministic rule engines, prompt design, pytest |
| Web & app | PHP, Vue 3 / Vite, SQLite, `http.server` REST APIs, Nextcloud app framework |
| Workflow | Git, GitHub Actions CI, ruff, Linux, Excel / Google Sheets |

## Currently exploring

The Italian payroll stack (cedolini, contributi INPS, F24, CU) and process analysis for ops teams — because the technical part is easy once you understand the domain.

## Contacts

- **GitHub** — [@Thomas-afk01](https://github.com/Thomas-afk01): the quickest way to reach me, open an issue or a discussion on any repo
- **Email / LinkedIn** — available on request
- **Based in** — Italy · open to operations, HR ops automation and internal-tools roles

---

*Thanks for stopping by — feedback on any of the tools above is very welcome.*
