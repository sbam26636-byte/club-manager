# Project rules for AI coding agents

This file tells any AI coding agent (Cursor, GitHub Copilot, Gemini CLI, Claude Code and others) how to work on this project. Read it before making changes, and follow it every time.

## About this project 

What the app does, in one or two sentences: The Club Membership & Competition Manager is a web application designed to help sports clubs manage their members, events, competition registrations and results. It supports different user roles, including superadmin, club admin and member.

The main things (entities) the app stores: Clubs, users, events, registrations and results.

How they connect: One club can have many users and events. Users can register for different events, and each event can have multiple registrations and results. A superadmin does not need to be associated with a club.

The full data model lives in: docs/data-model.md. Treat it as the source of truth. If the code and that file disagree, stop and ask me.

### Decisions I have made 

| Decision | What I chose | Why |
|---|---|---|
| Delete rule | RESTRICT for all relationships | To protect membership records, competition results and historical information. |
| Membership number | Unique, automatically generated, using MEM-000001 format | To identify members without collecting unnecessary personal data such as PPS Numbers. |
| User roles | superadmin, admin and member | To separate responsibilities and access permissions. |
| Competition results | Manual entry of official results by the Club Admin | To keep the application simple and suitable for a beginner project. |
| Performance measurement | One main measurement per competition | To support different sports without unnecessary complexity. |
| Ranking | Dense Ranking | Participants with equal results share the same position. |
| Measurement settings | Locked after the first result is recorded | To protect the accuracy of historical results. |
| Registrations and results | Composite foreign key and application validation | To ensure that results belong to participants with confirmed registrations. |
| Smartwatch integration | Future enhancement | To keep the current CA2 project manageable. |
| Member profile | Retain nine original profile fields | To preserve existing application functionality. |
| Required member details | Phone, date of birth, emergency contact, expiry date and automatic join date | To support communication, safety and membership management. |
| Personal identification documents | Do not collect or store copies | To reduce unnecessary personal data collection. |

## Technology

- Python with **Flask** for the web app, **SQLite** for the database. Use SQLite syntax, never MySQL or PostgreSQL syntax (for example `AUTOINCREMENT`, never `AUTO_INCREMENT`).
- Use only Python's built-in `sqlite3` module. Do not add an ORM (such as SQLAlchemy) unless I ask for one.
- Keep things simple enough that a beginner can read them.

## Database rules

1. **The schema lives in numbered migration files:** `schema/001_initial.sql`, `schema/002_description.sql` and so on. They are applied in order with `python tools/migrate.py app.db`.
2. **Never edit a migration that has already been applied.** To change the database, add a new numbered file. Never "fix" things by deleting the database.
3. **Every database connection must run `PRAGMA foreign_keys = ON`.** Put this in one function, `get_connection()` in `db.py`, and make every part of the app use that function. SQLite ignores foreign keys without it.
4. **Only parameterised queries.** Values always go in through `?` placeholders, for example `conn.execute("SELECT * FROM loan WHERE id = ?", (loan_id,))`. Never build SQL with f-strings, `.format()`, `%` or `+`.
5. **Constraints belong in the database:** `NOT NULL` for required fields, `UNIQUE` for things that must never repeat, `CHECK` for allowed values and limits, `FOREIGN KEY` for every relationship.
6. **Never choose an `ON DELETE` behaviour by yourself.** Whether deleting a parent row blocks (`RESTRICT`), deletes its children (`CASCADE`) or empties the link (`SET NULL`) is a business decision. Ask me, then record my answer and the reason in `docs/data-model.md`.
7. **The database is the app's memory.** Do not store app data in Python lists, dictionaries or global variables. Data must still be there after the app is stopped and started again.
8. Database files (`*.db`) are never committed to Git. Make sure `.gitignore` contains `*.db`.

## Web app rules

- If something is asked for that does not exist (for example `/loans/999`), return a **404 Not Found** page, never a crash (500).
- If the database rejects data (a constraint fails), show the user a friendly message and keep them on the form. Do not show a Python error page.
- **No secrets in code.** Passwords, API keys and secret keys come from environment variables (for example `os.environ["SECRET_KEY"]`), never typed into a `.py` file.

## Tests

- Write tests with Python's built-in `unittest` (they must also run under `pytest`).
- For every constraint, write a test that tries to put **bad data** in and checks it is **rejected**: a duplicate, a value the CHECK rule forbids, a missing required field, a row pointing at something that does not exist, and the delete rule in action.
- Write one test that proves data survives closing and reopening the database file.
- Tests must use a temporary database, never the real `app.db`.

## How to work with me

- Change only what I asked for. Do not rewrite files I did not mention.
- Explain what you did in plain English. I am not a professional developer.
- **At the end of every reply, list any decision you made that I did not specify** (names, types, limits, delete behaviour, libraries, anything). Use the heading "Decisions I made that you did not specify". If there were none, say so.
