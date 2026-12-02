[README (1).md](https://github.com/user-attachments/files/35761849/README.1.md)
[README (1).md](https://github.com/user-attachments/files/35744601/README.1.md)
# Sales Data Pipeline: Google Drive → Cleaning API → PostgreSQL → Telegram AI Bot

An end-to-end automation built with **n8n**, **FastAPI**, **PostgreSQL (Supabase)** and **Google Gemini**.

Whenever the sales Excel file in Google Drive is updated, it is automatically cleaned, loaded into PostgreSQL, and a Telegram bot reports the result. You can also chat with the same bot in plain language (Arabic or English) to get sales insights straight from the database.

---

## Workflows

### 1) Drive to Postgres Sync

Runs automatically when the sales file changes in Google Drive.

![Drive to Postgres Sync workflow](drive-to-postgres-sync-workflow.png)

| Step | Node | What it does |
|------|------|--------------|
| 1 | **Google Drive Trigger** | Checks the watched folder every minute for an updated file |
| 2 | **Download file** | Downloads the updated Excel file |
| 3 | **HTTP Request** | Sends the file to the FastAPI `/clean-sales` endpoint |
| 4 | **Execute a SQL query** | Counts the rows in the `sales` table (`SELECT COUNT(*)`) |
| 5 | **Notify Telegram Bot** | Calls the second workflow and passes `total_rows` |

### 2) Integrate n8n with Telegram using DB

An AI sales analyst you can talk to on Telegram. It is also triggered by the sync workflow to confirm a successful update.

![Telegram AI bot workflow](telegram-ai-bot-workflow.png)

| Node | Role |
|------|------|
| **Telegram Trigger** | Receives user messages |
| **When Executed by Another Workflow** | Receives `total_rows` from the sync workflow |
| **AI Agent** | Decides what to query and writes the answer |
| **Google Gemini Chat Model** | The language model |
| **Simple Memory** | Remembers the last 30 messages per chat |
| **Execute a SQL query in Postgres** | Read-only SQL tool over the `sales` table |
| **Send a text message** | Sends the reply back to Telegram |

The agent only runs `SELECT` queries, never invents numbers (every figure comes from a real query), and replies in the language of the user.

### Telegram bot in action

Example conversation with the bot, answering questions straight from the database.

![Telegram bot: summary statistics](demo-summary-stats.png)

![Telegram bot: time-series insights](demo-time-series.png)

---

## Architecture

```
Google Drive ──▶ n8n ──▶ FastAPI (/clean-sales) ──▶ PostgreSQL (Supabase)
                  │                                      ▲
                  ▼                                      │ read-only SQL
           Telegram workflow ──▶ Gemini AI Agent ────────┘
                  ▲                    │
                  └──── Telegram user ◀┘
```

---

## Repository files

| File | Description |
|------|-------------|
| `Drive_to_Postgres_Sync.json` / `.yaml` | n8n workflow 1 (JSON is importable, YAML is for reading) |
| `Integrate_n8n_with_telegram_using_DB.json` / `.yaml` | n8n workflow 2 |
| `sales-drive-cleaning-ai-excel.zip` | The FastAPI project: `api.py`, `preprocess.py`, `health_check.py`, sample data and local SQLite DB |
| `*.png` | Screenshots of the two workflows |

### Cleaning steps (`preprocess.py`)

- Drops fully empty rows and columns
- Standardizes column names (spaces and symbols become `_`)
- Removes duplicate rows
- Trims whitespace and converts empty strings to `NULL`
- Saves to a local SQLite file and Excel copy, then replaces the `sales` table in PostgreSQL

### Data columns (19)

`OrderID`, `Date`, `OrderDate`, `DeliveryDate`, `Region`, `StoreLocation`, `RegionManager`, `Salesperson`, `CustomerName`, `CustomerType`, `Product`, `Quantity`, `UnitPrice`, `Discount`, `ShippingCost`, `TotalPrice`, `PaymentMethod`, `Promotion`, `Returned`

---

## Setup

### 1. Run the API

```bash
unzip sales-drive-cleaning-ai-excel.zip
cd sales-drive-cleaning-ai-excel
pip install fastapi uvicorn pandas openpyxl sqlalchemy psycopg2-binary python-multipart
```

Set your database credentials as environment variables (never commit them):

```bash
# Linux / macOS
export SUPABASE_DB_USER="postgres.your_project_ref"
export SUPABASE_DB_PASSWORD="your_password"
export SUPABASE_DB_HOST="your-host.pooler.supabase.com"

# Windows PowerShell
$env:SUPABASE_DB_USER="postgres.your_project_ref"
$env:SUPABASE_DB_PASSWORD="your_password"
$env:SUPABASE_DB_HOST="your-host.pooler.supabase.com"
```

Start the server:

```bash
uvicorn api:app --host 0.0.0.0 --port 8000
```

Check it at `http://localhost:8000/health`. To let n8n reach it from the internet, expose it (for example with ngrok).

### 2. Import the workflows into n8n

1. In n8n choose **Import from File** and import both `.json` files.
2. Connect your own credentials: Google Drive, PostgreSQL, Telegram and Google Gemini.
3. In **Drive to Postgres Sync**, set the Google Drive folder and replace `https://YOUR-API-HOST/clean-sales` with your API URL.
4. In **Integrate n8n with Telegram using DB**, replace `YOUR_TELEGRAM_CHAT_ID` with your chat ID.
5. In the **Notify Telegram Bot** node, select the imported Telegram workflow.
6. Activate both workflows.

---

## Tech stack

n8n · FastAPI · pandas · SQLAlchemy · PostgreSQL / Supabase · SQLite · Google Gemini · Telegram Bot API · Google Drive API

## Security notes

- Database passwords and API keys are **not** stored in this repository. Use environment variables and n8n credentials.
- The workflows contain placeholders for the API URL and Telegram chat ID.
- The AI agent is restricted to read-only `SELECT` queries.
