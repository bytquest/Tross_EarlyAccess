# Tross Toolkit

A small collection of Python scripts for sending marketing emails, managing authentication tokens via FastAPI/SQLAlchemy, and processing inbound confirmation emails via IMAP to generate and store access tokens in PostgreSQL.

---

## Project Overview

| File | Purpose |
|------|---------|
| **send_mails.py** | SMTP email script that sends HTML marketing emails about **Tross** early access to startup recipients using Gmail's SMTP server (`smtp.gmail.com:587`). |
| **token_db.py** | FastAPI application with SQLAlchemy ORM providing token-based authentication. Defines a `Token` model and exposes a `POST /authenticate` endpoint. Imports `app` from a `server` module. |
| **token_db2.py** | IMAP email reader (`imap.gmail.com`) that monitors an inbox for "confirm" emails from allowed senders, generates tokens, and stores them in PostgreSQL using `psycopg2` connection pooling. Creates an `email_tokens` table. |

---

## Prerequisites

- Python 3.x
- pip packages:
  - `fastapi`
  - `sqlalchemy`
  - `psycopg2-binary`
  - `python-dotenv`
  - `uvicorn`
  - (standard library only: `smtplib`, `imaplib`, `email`, `uuid`, `random`, `string`, `time`)

Install dependencies:

```bash
pip install fastapi sqlalchemy psycopg2-binary python-dotenv uvicorn
```

---

## Installation / Setup

1. Clone or download this repository.
2. Install the required Python packages (see Prerequisites).
3. Configure each script (see Configuration section below).
4. Run the desired script (see How to Run section below).

---

## Configuration

### `send_mails.py`
Fill in the placeholders at the top of the file:

```python
SMTP_SERVER = "smtp.gmail.com"
SMTP_PORT = 587
EMAIL_ADDRESS = ""        # your Gmail address
EMAIL_PASSWORD = ""       # your Gmail app password (not your normal account password)

recipients = [""]         # list of recipient email addresses
```

> **Note:** For Gmail, you must use an **App Password** if you have 2FA enabled, or enable "Less secure app access" (not recommended).

### `token_db.py`
This file imports `app` from a `server` module (`from server import app`). Ensure a `server.py` (or `server` package) exists in your project root that exposes a FastAPI `app` instance. The SQLAlchemy setup and `get_db` dependency are referenced but not fully defined in the current file—complete the database configuration as needed.

### `token_db2.py`
Fill in the placeholders at the top of the file:

```python
IMAP_SERVER = "imap.gmail.com"
EMAIL_ADDRESS = ""        # your Gmail address (bytQuest's credentials)
EMAIL_PASSWORD = ""       # your Gmail app password
ALLOWED_SENDERS = {""}    # set of allowed email addresses (strings)

connection_string = ""    # PostgreSQL connection string, e.g.:
                          # "postgresql://user:password@host:5432/dbname"
```

---

## How to Run Each Script

### `send_mails.py` — Send marketing emails
```bash
python send_mails.py
```
Sends an HTML email to each address in the `recipients` list.

### `token_db.py` — Run the FastAPI auth API
```bash
uvicorn token_db:app --reload
```
Or if `app` is imported from `server`, run the `server` module instead:
```bash
uvicorn server:app --reload
```
Then POST a token to `http://localhost:8000/authenticate` with a JSON body:
```json
{ "token": "your-token-here" }
```

### `token_db2.py` — Monitor inbox and assign tokens
```bash
python token_db2.py
```
This will:
1. Create the `email_tokens` table in PostgreSQL if it doesn't exist.
2. Continuously poll the inbox every 5 seconds for unseen emails.
3. For emails with "confirm" in the subject from an allowed sender, generate a token and store it in the database.
4. Press `Ctrl+C` to stop.

---

## Notes

- **Placeholders:** All `""` empty-string values in the scripts are placeholders that **must** be filled in before running.
- **Secrets:** Do not commit real passwords or connection strings to version control. Consider using a `.env` file and `python-dotenv` to load secrets.
- **Gmail security:** Use an App Password for Gmail SMTP/IMAP access when 2FA is enabled.
- **PostgreSQL:** `token_db2.py` requires a running PostgreSQL instance and a valid connection string.
