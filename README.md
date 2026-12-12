# Smart Employee Onboarding Assistant

A role-aware employee onboarding demo built with Python and Streamlit. It
combines an onboarding dashboard, role-specific checklists, document-grounded
AI assistance, a searchable knowledge base, and simulated IT access requests.

The current AI provider is **Google Gemini**. The project does not use the
OpenAI SDK or API.

## Features

- Dashboard with employee progress, task status, department totals, a learning
  roadmap, and recent demo requests.
- Role-aware profiles and onboarding checklists for synthetic employee
  personas.
- AI answers grounded in retrieved policy excerpts, with source names.
- Knowledge-base uploads for TXT, Markdown, and text-based PDF documents.
- Demo IT/access request form with local database records.
- Responsive Streamlit interface with a CSS 3D orbital animation, touch-aware
  interactions, keyboard focus styling, and reduced-motion support.

## Architecture

The Streamlit UI and Python application logic are in `app.py`; there is no
separate frontend bundle or REST API service.

| Component | Implementation |
|---|---|
| UI and application logic | Python, Streamlit, custom CSS |
| Relational database | SQLite by default; optional MySQL through PyMySQL |
| Relational tables | `employees`, `onboarding_tasks`, `access_requests` |
| Document storage | ChromaDB collection `onboarding_documents` under `data/chroma` |
| AI answer generation | Google Gemini through `google-genai` |
| PDF text extraction | `pypdf` |

### Assistant and document search

Document text is split into chunks of about 900 characters with 120 characters
of overlap. The app ranks stored chunks by keyword matches and department
relevance, then supplies up to four excerpts to Gemini. Search is lightweight
keyword scoring; it is **not semantic vector similarity search**, and scanned
PDFs are not OCR-processed.

Set `GEMINI_API_KEY` to enable generated responses. The code defaults to
`GEMINI_MODEL=gemini-4-hydrogen`. Without a key, the assistant displays matching
excerpts instead. The Gemini request includes the question and retrieved
excerpts; the app asks the model to answer only from those references and uses
`store=False`.

### Database and document persistence

SQLite is the default and is stored at `data/onboarding.sqlite3`. Set
`DATABASE_BACKEND=mysql` and configure the `MYSQL_*` settings to use an existing
MySQL database; the app creates its tables at startup but does not provision the
database server.

On Streamlit Community Cloud, local SQLite and ChromaDB files are not durable
hosting storage and may be lost during rebuilds. For persistent online data,
configure a hosted MySQL server and durable document storage. A cloud app cannot
reach your computer through `localhost`.

## Run locally on Windows

From the project directory:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env
streamlit run app.py
```

Open the local URL printed by Streamlit. If a virtual environment already
exists, activate it and install dependencies only when needed.

## Configuration

Edit the local `.env` file or configure Streamlit Community Cloud secrets.
`.env` and Streamlit secret files are excluded from Git. Environment variables
take precedence over Streamlit secrets; application defaults are used when
settings are absent.

Optional local settings:

```dotenv
GEMINI_API_KEY=your-google-ai-studio-key
GEMINI_MODEL=gemini-4-hydrogen
DATABASE_BACKEND=sqlite
```

To use MySQL, also set:

```dotenv
MYSQL_HOST=your-hosted-mysql-host
MYSQL_PORT=3306
MYSQL_DATABASE=your-database
MYSQL_USER=your-app-user
MYSQL_PASSWORD=your-database-password
```

The MySQL database must already exist. Configure the provider's network access
and TLS requirements before connecting.

## Deploy with Streamlit Community Cloud

The public demo is [smart-employee-assistant.streamlit.app](https://smart-employee-assistant.streamlit.app/).
To deploy or update it:

1. Connect the GitHub repository to
   [Streamlit Community Cloud](https://share.streamlit.io/), set `app.py` as the
   entry point, and select the deployment branch.
2. Add secrets through the app's **Settings → Secrets** page. For Gemini-only
   answers, the required value is `GEMINI_API_KEY`; `GEMINI_MODEL` is optional.
3. If using MySQL, set `DATABASE_BACKEND = "mysql"` and add the `MYSQL_*`
   settings there. Use a hosted database reachable from the app—not
   `localhost`.
4. Push updates to the configured GitHub branch. Streamlit Cloud will rebuild
   the app; monitor its deployment status and logs if the rebuild fails.

Never put real API keys, database passwords, or other credentials in this
README, source code, spreadsheets, or GitHub. Add them only in local ignored
`.env` or the hosting provider's secret settings.

## Demo boundaries

- Employee profiles, onboarding tasks, and seeded requests are synthetic.
- There is no real login, identity provider, or role-based authorization.
- IT/access submissions are local demo records; they do not create Jira tickets
  or provision access.
- Uploaded documents and ChromaDB indexes are local filesystem data. Do not
  upload confidential company documents to an unapproved demo.
- Cloud-local SQLite/ChromaDB storage is not durable.

## Project files

- `app.py` — Streamlit UI, database setup, retrieval, and Gemini integration.
- `requirements.txt` — Python dependencies.
- `.env.example` — safe configuration template with blank credential values.
- `specsheet.md` — detailed feature, architecture, and UI specification.
- `project_docs/` — project overview, specification workbook, and Word guide.
