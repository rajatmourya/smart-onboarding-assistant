# Smart Employee Onboarding Assistant

A local Streamlit hackathon demo with role-aware onboarding checklists, cited
document search, a simulated access-request queue, and an HR dashboard.

## Run on Windows

```powershell
.\.venv\Scripts\Activate.ps1
streamlit run app.py
```

Open the local URL printed by Streamlit. The project dependencies are listed in
`requirements.txt`.

## Optional OpenAI answers

Without an API key, the assistant returns matching document excerpts and source
names. To enable generated answers, copy `.env.example` to `.env` and set your
own `OPENAI_API_KEY`. The key stays in `.env`, which is ignored by Git.

## Use MySQL

SQLite is used by default. To use an existing MySQL server, copy `.env.example`
to `.env`, set `DATABASE_BACKEND=mysql`, and fill in the `MYSQL_*` settings.
The selected MySQL database must already exist; the app creates its tables on
startup. Keep database credentials in `.env`, never in source code.

## Demo scope

- Employee profiles and onboarding tasks are synthetic.
- Uploaded TXT, Markdown, and text-based PDF documents are indexed locally.
- Employee profiles, onboarding progress, and submitted requests use the
  selected database (SQLite by default; see MySQL setup). Dashboard metrics and
  department breakdowns read from that database.
- Document chunks are stored in `data/chroma`.
- Access requests are simulated locally; this demo does not connect to Jira or
  submit real IT tickets.
- Do not upload confidential company documents to an unapproved demo.
