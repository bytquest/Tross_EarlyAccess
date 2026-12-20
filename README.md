# Tross

A Python-based email and token management system by BytQuest, powering early-access onboarding and authentication for the Tross platform.

## Overview

**Tross** is a small Python-based system developed by **BytQuest** that handles two key parts of the early-access experience:

1. **Marketing email outreach** — sending early-access invitations to prospective users via SMTP.
2. **Authentication token management** — generating, storing, and verifying access tokens for users who confirm their email, backed by a PostgreSQL database and a FastAPI authentication service.

The system consists of three standalone Python scripts with no external configuration files (no `requirements.txt`, `setup.py`, etc.).

## Project Structure

| File | Description |
|------|-------------|
| `send_mails.py` | Sends HTML marketing/early-access emails to a list of recipients via Gmail SMTP. |
| `token_db.py` | FastAPI authentication service with SQLAlchemy ORM exposing a `POST /authenticate` endpoint to verify access tokens. |
| `token_db2.py` | Email token manager that monitors a Gmail inbox via IMAP, generates tokens for confirmed senders, and stores email→token mappings in PostgreSQL. |

## Prerequisites

- **Python 3.8+**
- **pip** packages:
  - `fastapi`
  - `sqlalchemy`
  - `psycopg2-binary` (or `psycopg2`)
  - `python-dotenv`
  - `uvicorn`
  - `pydantic`

Install them with:

```bash
pip install fastapi sqlalchemy psycopg2-binary python-dotenv uvicorn pydantic
```

## Installation / Setup

1. Clone or download this repository.
2. Install the required Python packages (see Prerequisites above).
3. **Configure credentials** — see the Configuration section below.
4. Ensure you have access to a PostgreSQL database for `token_db2.py` (and `token_db.py` if using a database backend).
5. Enable "Less secure app access" or use an **App Password** for your Gmail account if using Gmail SMTP/IMAP.

## Usage

### `send_mails.py` — Send Early-Access Emails

Sends a promotional HTML email to each recipient in the `recipients` list via Gmail SMTP.

```bash
python send_mails.py
```

Before running, fill in the placeholder credentials at the top of the file:

```python
EMAIL_ADDRESS = ""       # your Gmail address
EMAIL_PASSWORD = ""      # your Gmail App Password
recipients = [""]        # list of recipient email addresses
```

### `token_db.py` — Token Authentication Service

A FastAPI application that provides a `POST /authenticate` endpoint to validate access tokens stored in a database using SQLAlchemy ORM.

```bash
python token_db.py
```

Or run with uvicorn:

```bash
uvicorn token_db:app --reload
```

**Endpoint:** `POST /authenticate`

Request body:
```json
{
  "token": "your-access-token"
}
```

> ⚠️ Note: This script references a `get_db` dependency and a `server` module that are not included in this repository. You will need to provide those before the service can run.

### `token_db2.py` — Email Token Manager

Monitors a Gmail inbox via IMAP for unseen emails with "confirm" in the subject from allowed senders, generates a unique token, and stores the email→token mapping in a PostgreSQL table named `email_tokens`.

```bash
python token_db2.py
```

Behavior:
- Connects to `imap.gmail.com` using IMAP4_SSL.
- Polls the inbox every 5 seconds for unseen messages.
- If a message from an allowed sender has "confirm" in the subject and no token exists yet, a 10-character alphanumeric token is generated and stored.
- Press `Ctrl+C` to stop monitoring.

Before running, fill in the placeholder credentials:

```python
EMAIL_ADDRESS = ""       # your Gmail address
EMAIL_PASSWORD = ""      # your Gmail App Password
ALLOWED_SENDERS = {""}   # set of allowed sender email addresses
connection_string = ""   # PostgreSQL connection string
```

## Configuration

> ⚠️ **All scripts ship with empty placeholder credentials.** You must fill in your own values before running any of them.

There are no configuration files (`.env`, `config.yaml`, `settings.ini`, etc.) in this project. All configuration is done by editing the Python scripts directly:

- **`send_mails.py`** — `SMTP_SERVER`, `SMTP_PORT`, `EMAIL_ADDRESS`, `EMAIL_PASSWORD`, `recipients`
- **`token_db2.py`** — `IMAP_SERVER`, `EMAIL_ADDRESS`, `EMAIL_PASSWORD`, `ALLOWED_SENDERS`, `connection_string`
- **`token_db.py`** — database connection details (currently references external `server` and `get_db` not included)

For production use, consider moving sensitive values into environment variables or a `.env` file loaded with `python-dotenv`.

## Security Warning

**Do not commit real credentials to version control.**

- The scripts contain empty string placeholders for email addresses, passwords, and database connection strings.
- Never push actual passwords, API keys, or database connection strings to a public or shared repository.
- Use Gmail **App Passwords** rather than your primary account password when configuring SMTP/IMAP access.
- Restrict database access to trusted networks and use strong, unique passwords.

## Contributing

Contributions are welcome! Feel free to open issues or submit pull requests to improve functionality, add configuration file support, or enhance security.

## License

This project is provided as-is by **BytQuest**. No specific license is included. Please contact BytQuest for usage terms.
