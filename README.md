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

## Deploy online with Streamlit Community Cloud

1. Sign in at [Streamlit Community Cloud](https://share.streamlit.io/) and
   create an app from this GitHub repository, using `app.py` as the entry point.
2. In the app settings, add the secrets below. Use a hosted MySQL server that
   accepts connections from the deployed app; `localhost` refers to the cloud
   app itself, not your computer. Configure the database provider's network
   access and TLS requirements before connecting.

   ```toml
   DATABASE_BACKEND = "mysql"
   MYSQL_HOST = "your-hosted-mysql-host"
   MYSQL_PORT = "3306"
   MYSQL_DATABASE = "your-database"
   MYSQL_USER = "your-app-user"
   MYSQL_PASSWORD = "your-password"
   OPENAI_API_KEY = "your-api-key"
   OPENAI_MODEL = "gpt-4o-mini"
   ```

3. Save the secrets and redeploy. The app creates its MySQL tables on startup.
   Never commit these values or put them in the GitHub repository.

Uploaded knowledge-base documents and ChromaDB files are stored on the app's
local filesystem, which is not durable hosting storage. Re-uploaded documents
may be lost when the hosted app is rebuilt.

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
