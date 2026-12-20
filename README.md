# Tross by BytQuest

Tross is a developer productivity platform that helps teams execute tasks in cloud-based IDEs, improve code across multiple files, and resolve bugs remotely — all through a multi-agent architecture.

This repository contains supporting scripts for the Tross early-access flow: marketing email outreach (SMTP), token-based authentication (FastAPI + SQLAlchemy), and an IMAP-driven token generation service backed by PostgreSQL.

## Overview / What is Tross

Tross enables developers to:

- Execute tasks in cloud-based IDEs from simple context descriptions
- Improve code across multiple files
- Try and resolve bugs remotely without opening local IDEs

The multi-agent architecture makes the entire process feasible — exactly what growing startups need.

## Project structure

| File | Purpose |
|------|---------|
| `send_mails.py` | SMTP email sending script that sends "Early Access to Tross" marketing emails via Gmail SMTP. Defines `SMTP_SERVER`, `SMTP_PORT`, `EMAIL_ADDRESS`, `EMAIL_PASSWORD`, a `recipients` list, and a `send_email()` function. |
| `token_db.py` | FastAPI + SQLAlchemy authentication service with a `Token` ORM model and a `POST /authenticate` endpoint. |
| `token_db2.py` | IMAP email reader + psycopg2 PostgreSQL token manager. Reads unread emails from Gmail IMAP, generates tokens, and stores them in an `email_tokens` table. Functions: `generate_token()`, `create_table_if_not_exists()`, `token_exists()`, `store_token()`, `check_emails()`. |

## Prerequisites

- Python 3.x
- pip packages:
  - `fastapi`
  - `sqlalchemy`
  - `psycopg2-binary`
  - `python-dotenv`
  - `uvicorn`

## Installation

No `requirements.txt` exists in this repository. Install the required packages manually:

```bash
pip install fastapi sqlalchemy psycopg2-binary python-dotenv uvicorn
```

## Configuration

Create a `.env` file (or set environment variables) with the following values:

| Variable | Description |
|----------|-------------|
| `EMAIL_ADDRESS` | Gmail address used to send and/or read emails |
| `EMAIL_PASSWORD` | Gmail app password for the account above |
| `IMAP_SERVER` | IMAP server host (e.g. `imap.gmail.com`) |
| `SMTP_SERVER` | SMTP server host (e.g. `smtp.gmail.com`) |
| `connection_string` | PostgreSQL connection string for the token database |
| `ALLOWED_SENDERS` | Comma-separated list of allowed sender email addresses for token generation |

> **Note:** For Gmail, use an [App Password](https://support.google.com/accounts/answer/185833) rather than your regular account password, and ensure IMAP/SMTP access is enabled in your Google Account settings.

## Usage

### `send_mails.py` — Send marketing emails

Configure `EMAIL_ADDRESS`, `EMAIL_PASSWORD`, and `recipients` at the top of the file, then run:

```bash
python send_mails.py
```

This sends an HTML "Early Access to Tross" email to every address in the `recipients` list via Gmail SMTP (port 587, STARTTLS).

### `token_db.py` — Authentication service

Run the FastAPI application:

```bash
uvicorn token_db:app --reload
```

Then send a `POST` request to `/authenticate` with a JSON body:

```json
{
  "token": "your-token-here"
}
```

### `token_db2.py` — IMAP token manager

Run the script directly:

```bash
python token_db2.py
```

It connects to Gmail IMAP, reads unread emails from allowed senders, generates tokens, creates the `email_tokens` table if needed, and stores each email/token pair in PostgreSQL.

## Notes / Known issues

- **No `requirements.txt`**: Dependencies must be installed manually (see Installation above).
- **`token_db.py` imports `from server import app`**: This references an external `server` module that is not present in the repository. You will need to provide that module or adjust the import before running.
- **`token_db.py` uses undefined `get_db` dependency**: The `POST /authenticate` endpoint depends on `get_db`, which is not defined in this file. You must implement and import a valid SQLAlchemy session dependency.
- **Mixed sync/async in `token_db.py`**: The file imports both synchronous (`Session`) and asynchronous (`AsyncSession`, `create_async_engine`) SQLAlchemy components but uses them inconsistently. Review and standardize before production use.

## License

MIT License — placeholder. Add your license text here.
