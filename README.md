# Tross

Tross is a multi-agent development tool designed for startups. It helps development teams build faster and debug smarter by executing tasks in cloud-based IDEs from simple context descriptions, improving code across multiple files, and resolving bugs remotely without opening local IDEs.

This repository contains three Python scripts that support Tross early access outreach, token-based authentication, and inbox monitoring for confirmation emails.

## Repository Contents

| File | Description |
|------|-------------|
| `send_mails.py` | SMTP email sender (Gmail) that sends marketing emails promoting Tross early access to startup recipients. |
| `token_db.py` | FastAPI authentication module using SQLAlchemy ORM with a `POST /authenticate` endpoint that validates tokens against a database. |
| `token_db2.py` | IMAP email reader that polls a Gmail inbox for confirmation emails, generates random tokens, and stores email→token mappings in PostgreSQL via a psycopg2 connection pool. |

## Prerequisites

- Python 3.x
- Required packages (no `requirements.txt` is present; install manually):
  - `fastapi`
  - `uvicorn`
  - `sqlalchemy`
  - `psycopg2` / `psycopg2-binary`
  - `python-dotenv`
  - `requests`
- A Gmail account (for sending and/or reading emails via SMTP/IMAP)
- A PostgreSQL database (for token storage in `token_db.py` and `token_db2.py`)

## Installation

1. Clone the repository:

   ```bash
   git clone <repository-url>
   cd <repository-directory>
   ```

2. Install the required Python packages:

   ```bash
   pip install fastapi uvicorn sqlalchemy psycopg2-binary python-dotenv requests
   ```

## Configuration

Several credentials and connection strings are left as empty placeholders in the scripts and **must be filled in before use**:

- `send_mails.py` — `EMAIL_ADDRESS`, `EMAIL_PASSWORD`
- `token_db2.py` — `EMAIL_ADDRESS`, `EMAIL_PASSWORD`, `ALLOWED_SENDERS`, `connection_string`
- `token_db.py` — database connection configuration (via `get_db` / SQLAlchemy engine)

**Recommended approach:** Do not hardcode credentials. Use environment variables or a `.env` file (e.g., with `python-dotenv`) and load them at runtime:

```bash
# Example .env file
EMAIL_ADDRESS=your@gmail.com
EMAIL_PASSWORD=your-app-password
DATABASE_URL=postgresql://user:password@localhost:5432/tross
```

## Usage

### 1. Send marketing emails (`send_mails.py`)

```bash
python send_mails.py
```

Ensure `EMAIL_ADDRESS`, `EMAIL_PASSWORD`, and the `recipients` list are configured first. This script sends an HTML email promoting Tross early access via Gmail SMTP.

### 2. Run the authentication API (`token_db.py`)

```bash
uvicorn token_db:app --reload
```

The FastAPI server will start (typically on `http://localhost:8000`).

### 3. Monitor inbox and assign tokens (`token_db2.py`)

```bash
python token_db2.py
```

This script connects to Gmail via IMAP, polls for unseen emails with "confirm" in the subject from allowed senders, generates a random token, and stores the email→token mapping in PostgreSQL.

## API Endpoints

### `POST /authenticate`

Validates a token against the database.

**Request body:**
```json
{
  "token": "string"
}
```

**Responses:**
- `200 OK` — Token is valid.
- `401 Unauthorized` / error — Token is invalid or not found.

Implemented in `token_db.py` using FastAPI and SQLAlchemy ORM.

## Security Notice

⚠️ **Never commit real credentials to version control.** The scripts contain empty placeholder strings for email credentials and database connection strings. Before running any script:

- Fill in credentials via environment variables or a `.env` file (never hardcode secrets).
- Use Gmail App Passwords instead of your main account password.
- Restrict database access with strong passwords and least-privilege database users.
- Add `.env` and any files containing secrets to `.gitignore`.

## License

MIT License
