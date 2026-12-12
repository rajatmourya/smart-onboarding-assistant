# Smart Employee Onboarding Assistant — Spec Sheet

**Document type:** Project specification<br>
**Project status:** Local Streamlit demo / hackathon prototype<br>
**Primary entry point:** `app.py`

## 1. Project summary

Smart Employee Onboarding Assistant is a role-aware onboarding demo for new employees. It combines an onboarding checklist, a searchable knowledge base with source excerpts, simulated IT access requests, and an HR/manager progress dashboard. The app ships with synthetic employee profiles and sample policy documents. It does not provide authentication or connect to a real ticketing system.

## 2. Users and roles

- **Employee:** Selects a demo profile, views a role-specific checklist, marks tasks complete, asks policy/setup questions, and submits simulated software/access requests.
- **Manager / HR (demo view):** Uses the dashboard's full-status section to review employee task completion and overdue security training.
- **Administrator / presenter:** Runs the app, configures optional Gemini and database settings, and manages the local knowledge base by uploading documents.

Profiles are sample personas only; selecting a profile is not authentication or authorization.

## 3. Functional specification

| Area | Behavior |
|---|---|
| Dashboard | Shows selected employee's onboarding progress, completed/pending tasks, days since start, checklist, a static learning roadmap, department counts, recent IT requests, and a full onboarding status table. |
| Onboarding | Builds common tasks plus tasks for the employee's role. Completion is stored in the configured relational database. |
| AI assistant | Searches indexed document chunks, filtered/ranked with a simple term-match score and department relevance. With `GEMINI_API_KEY`, sends excerpts to the configured Gemini model for an answer that cites source names. Without a key, displays matching excerpts. |
| Knowledge base | Seeds three sample HR, IT, and Engineering text documents at startup. Supports uploads in TXT, Markdown, and PDF formats; replaces indexed chunks when a document with the same source name is uploaded. |
| IT requests | Collects software/access name and business reason. Stores a request with demo pending status and timestamp; does not create a real ticket or perform provisioning. |
| Profile | Displays the selected synthetic employee's name, role, department, and days since joining. |
| Settings / session | Provides demo-oriented informational pages. No login, identity provider, or session security is implemented. |

### Role-based checklist content

- **Backend Engineer:** Security training, development environment, database access request, Engineering Slack, HR paperwork, policies, laptop/MFA, manager meeting.
- **Sales Executive:** Common onboarding tasks plus CRM/sales playbook review and demo account setup.
- **HR Associate:** Common onboarding tasks plus HRIS workflow and onboarding checklist review.

Seeded completion values and three sample access requests make the dashboard populated on first run. Seed inserts avoid duplicate rows; they do not overwrite existing task progress.

## 3.1 Frontend specification

### App shell and navigation

- The browser UI is a single-page Streamlit application configured for a wide layout, with an expanded left sidebar on first load.
- The sidebar contains the Smart Employee Assistant brand, a demo employee selector, the selected employee's role and department, and radio-style navigation. Navigation destinations are Dashboard, My Onboarding, AI Assistant, Knowledge Base, IT Requests, Profile, Settings, and Logout / Demo session.
- Changing the employee selector updates the profile context used by the current page. This is a demo profile switcher; it does not sign in or authorize a real user.
- Page selection is tracked in `st.session_state` under `active_page`. Dashboard shortcuts set this value and trigger a Streamlit rerun. The expanded roadmap is tracked separately under `show_full_roadmap`.

### Page layouts and controls

| Screen | Frontend content and interaction |
|---|---|
| Dashboard | Welcome hero with employee name and role badge; four metric cards; two-column checklist and learning roadmap; three lower cards for assistant, department overview, and recent IT requests; expandable manager/HR status table. Checklist displays up to four tasks here. Shortcuts navigate to the full checklist and IT request page. |
| My Onboarding | Role/department introduction and bordered checklist card. A progress bar and completed count sit above per-task checkboxes, due/completion labels, and Done/Pending status pills. Checking a task persists it and reruns the page to refresh progress. |
| AI Assistant | Intro text, question input form, Ask assistant submit button, rendered answer/error, and matched source names. On the dashboard, this is a compact card with three suggested-question buttons. |
| Knowledge Base | Multi-file uploader for TXT, MD, and PDF; department selector; Index uploaded documents action; success, warning, or error feedback. The index button is disabled until files are selected. |
| IT Requests | Demo-scope information banner; request form with software selector, business reason text area, confirmation checkbox, and submit button; inline validation/confirmation feedback; recent requests table. |
| Profile | Bordered profile card with employee name, role, department, and days since start, plus a synthetic-data caption. |
| Settings | Information panel describing Gemini key configuration and where application data is stored. |
| Logout / Demo session | Informational page stating that authentication is not enabled; it does not terminate an authenticated session. |

### Visual design and responsive behavior

- The visual theme uses a pale blue/lavender gradient content background, dark navy gradient sidebar, blue active navigation state, rounded white bordered cards, soft shadows, compact status pills, and Segoe UI / Inter / Arial font fallbacks.
- Dashboard elements include a greeting panel with a decorative orbital illustration, colored metric cards, an illustrated timeline-style learning roadmap, a donut-style department chart built with CSS gradients, and request status/age labels.
- Layout uses Streamlit columns and bordered containers. CSS media and container queries adjust padding, hero placement, metric/card layout, and roadmap illustration visibility at narrower widths; the roadmap illustration is hidden on small screens.
- The orbit visual animates and responds to hover/press. Hover-only card effects are disabled on touch devices, and animations are reduced for users whose system requests reduced motion.
- Some visual elements are emitted as inline HTML/SVG with `unsafe_allow_html=True`; dynamic employee and request text used in these elements is HTML-escaped.

### Frontend state and feedback

- Streamlit reruns the script after most interactions. Widget keys are used for task checkboxes and dashboard actions; the selected navigation and expanded roadmap are held in session state.
- Checklist state, submitted IT requests, and employee details are loaded from the selected database. Assistant result text, retrieval matches, and errors are temporarily stored in session state so the result can be rendered after a rerun.
- Validation and operation feedback use Streamlit status components such as `st.error`, `st.warning`, `st.success`, and `st.info`; empty list states use captions.
- The interface relies on native Streamlit widgets and standard page flow. There is no client-side router, separate frontend bundle, or custom API layer.

### Frontend boundaries

- Responsive layout behavior was visually checked at a 390px mobile viewport and on desktop; this is a smoke check, not a full device/browser compatibility matrix.
- Dashboard roadmap content, avatar/illustrations, and some trend/deadline notes are static presentation elements rather than data-backed personalized training content.
- The department card's “View details” button currently has no navigation or detail action wired to it.
- The “Logout” navigation label opens the demo-session information view; there is no account/session to log out of.

## 4. Architecture and data flow

```text
Browser
  └── Streamlit UI (app.py)
       ├── SQLite by default OR configured MySQL
       │    ├── employees
       │    ├── onboarding_tasks
       │    └── access_requests
       ├── Persistent ChromaDB (`data/chroma`)
       │    └── onboarding_documents collection
       └── Optional Gemini API (answer generation only)
```

The application initializes the relational schema and sample records at startup. ChromaDB stores document chunks and metadata on local disk. Text is split into chunks of about 900 characters with 120 characters of overlap. Embeddings are generated locally using a deterministic 64-dimensional hashed-term vector; search then scans stored chunks and ranks keyword matches. Gemini is only used after retrieval to form a natural-language response from the retrieved excerpts.

## 5. Data model

| Table / collection | Fields and purpose |
|---|---|
| `employees` | `id` (primary key), `name`, `role`, `department`, `joined_on` (ISO date). Holds synthetic employee profiles. |
| `onboarding_tasks` | `employee_id`, `task`, `completed`; composite primary key (`employee_id`, `task`). Holds task progress. |
| `access_requests` | Auto-increment `id`, employee identity/role, `software`, `reason`, `status`, `created_at`. Holds simulated requests. |
| Chroma `onboarding_documents` | Chunk text plus `source` and `department` metadata; IDs are deterministic per source and chunk index. |

## 6. Technology and runtime

- Python and Streamlit; all application UI and server logic are in `app.py`.
- SQLite is the default relational store at `data/onboarding.sqlite3`; MySQL is optional.
- ChromaDB persistent client stores document chunks under `data/chroma`.
- Optional answer generation uses `google-genai` and the configured Gemini model.
- PDF extraction uses `pypdf`; uploaded text is decoded as UTF-8 with replacement for invalid bytes.
- Runtime dependencies are listed in `requirements.txt`.

### Local startup (Windows)

```powershell
.\.venv\Scripts\Activate.ps1
streamlit run app.py
```

## 7. Configuration

Copy `.env.example` to `.env` as needed. `.env` is ignored by Git.

| Setting | Default / requirement | Purpose |
|---|---|---|
| `DATABASE_BACKEND` | `sqlite` | Select `sqlite` or `mysql`. |
| `MYSQL_HOST`, `MYSQL_DATABASE`, `MYSQL_USER` | Required when backend is `mysql` | MySQL connection target and user. The database itself must already exist. |
| `MYSQL_PORT` | `3306` | MySQL port. |
| `MYSQL_PASSWORD` | Empty unless needed | MySQL credential. |
| `GEMINI_API_KEY` | Empty | Enables generated assistant answers when set. |
| `GEMINI_MODEL` | `gemini-4-hydrogen` | Gemini model used for answer generation. |

Settings are read from environment variables first and then Streamlit secrets. Keep credentials out of source control.

## 8. Operational and security boundaries

- Employee data and requests are synthetic demo data.
- No authentication, roles enforcement, or real user identity verification exists.
- Access requests are stored locally / in the configured database and are not sent to Jira, an ITSM tool, or an identity system.
- Uploaded files and ChromaDB are local filesystem data. Streamlit Community Cloud local storage is not durable across rebuilds.
- Only upload documents approved for use in this demo; the app is not a governed enterprise document store.
- Gemini receives the user's question and retrieved document excerpts when enabled. The app instructs the model to treat excerpts as reference data and answer only from them.
- MySQL support has no application-level migration framework or connection encryption configuration in the app; deployment must account for the database provider's network and TLS requirements.

## 9. Known implementation notes

- The Settings page documents `GEMINI_API_KEY` and the configured database; generated answers use Gemini rather than OpenAI.
- The learning roadmap and some progress notes are presentation content; they are not generated from a configurable training plan.
- The dashboard hero has a decorative CSS 3D orbit animation; container queries adapt the layout to narrow content areas, and reduced-motion preferences disable animations.
- Search is a lightweight keyword scoring mechanism, not semantic vector search, despite using ChromaDB storage and local hashed-term embeddings.
- Uploaded PDF extraction is text-based and may not return content from scanned/image-only PDFs.
- Existing project materials are also present under `project_docs/` (two spreadsheets and a Word guide); this sheet consolidates the running code and README behavior and should be reconciled with those materials if they define additional requirements.

## 10. Acceptance criteria for the current demo

1. The app starts with the documented Streamlit command and displays the dashboard.
2. A user can switch among the seeded profiles and see the corresponding role and tasks.
3. Checklist changes persist in the selected relational database.
4. Sample knowledge-base content can be searched, with source names shown; uploaded supported documents become searchable.
5. Assistant answer generation is optional and requires a configured Gemini API key.
6. An IT request is recorded and appears in recent requests with a demo status.
7. The manager/HR dashboard reports onboarding task status and security-training overdue status from database records.
