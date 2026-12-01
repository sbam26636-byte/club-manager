# AI-usage log: Club Membership & Competition Manager

This log is a graded part of CA2. It feeds the AI Fluency declaration (Delegation, Description, Discernment, Diligence). Add an entry every time AI does something meaningful for your project, including the times it got things wrong. Paste prompts **exactly** as you typed them.

## Tools I used

| Tool | Version or plan | What I used it for |
|---|---|---|
| ChatGPT | ChatGPT | Data model interview, documentation, reviewing database rules and technical decisions. |

## Log entries

---

### Entry 1: Data Model Interview

- **Date:** 2026-11-29 to 2026-12-01

- **Tool:** ChatGPT

- **Task:** I used the prompt provided by the lecturer in the CA2 Data Layer Kit (01-interview-me.md) to help me design and review the data model for my Club Membership & Competition Manager application.

- **Prompt (verbatim):**

```text
You are helping me design the data model for my app. I am not a professional developer.
Read AGENTS.md first.

My app: [ONE OR TWO SENTENCES: WHAT IT DOES AND WHO USES IT]
My paper sketch has these things in it: [LIST THE BOXES ON YOUR SKETCH, e.g. member, equipment, loan]

Interview me about my data. Rules:
- Ask ONE question at a time and wait for my answer.
- Use plain English, no jargon. If you must use a database word, explain it in brackets.
- Ask about: what each thing is, which details are required, what must never be duplicated,
  which values are only allowed from a fixed list or within limits, how the things connect,
  and what should happen to connected records when something is deleted.
- Do NOT write any code, SQL or schema.
- Do NOT decide anything for me. If I am unsure, give me the options and what each means.
- Stop after about 10 questions.

When the interview is finished, draft docs/data-model.md using the template already in that
file. Fill in the tables, the relationships, the delete rule section (with MY reason in my
words) and a Mermaid erDiagram. Mark anything you guessed with "(GUESS: please check)".
Then list any decision you made that I did not specify.
```

I copied the original prompt provided by the lecturer. The application description and the entities from my paper sketch were added during the conversation with ChatGPT.

- **What it produced:** A data model with five entities: Clubs, Users, Events, Registrations and Results. The AI helped me define fields, relationships, required information, constraints and delete rules. It also produced a Mermaid ER diagram.

- **Decision:** Modified.

- **Why:** I reviewed the AI suggestions and made my own decisions. I chose RESTRICT to protect membership records, competition results and historical information. I decided to use a unique membership number instead of collecting PPS Numbers, following the GDPR principle of data minimisation. I also decided to keep competition results simple, using manual entry of official results by the Club Admin instead of smartwatch integration.

- **What I checked:** I compared the proposed entities with my paper sketch, reviewed the fields and relationships, and checked the technical assumptions. I approved the final decisions and recorded them in docs/data-model.md and AGENTS.md. The new database schema has not been generated or tested yet.

- **Decisions the AI made that I did not specify:** The AI suggested additional fields, data types, default statuses, a membership number format, ranking rules and a composite foreign key. I reviewed these suggestions before approving them. The interview also exceeded the suggested ten questions. Some suggestions made the project more complex than necessary for a beginner. I decided to keep the project simple and avoid further expansion.

- **Commit:** 595673f

### Follow-up review — 2026-12-01

Before generating the SQL schema, I compared the new data model with the original Club Manager database schema.

I identified that some existing member profile fields were missing from the new data model.

I decided to retain nine original fields: phone, date_of_birth, address, emergency_contact, photo_file, expiry_date, membership_type, join_date and notes.

I also decided that phone, date of birth, emergency contact, expiry date and automatic join date must be required for members. The remaining additional fields are optional.

I decided not to include personal identification documents to reduce unnecessary personal data collection.

**Decision:** Modified.

**Why:** To preserve existing application functionality, support membership management and avoid unnecessary changes to the original application.

**What I checked:** I compared the original SQL schema with the new data model, reviewed the additional fields and checked that the Mermaid diagram displayed correctly in VS Code.

**Files updated:** docs/data-model.md and AGENTS.md.

**Review commit:** 993861a

---

### Entry 2: Schema Generation and Review

**Date:** 2026-12-01

**Tool:** ChatGPT

**Task:** I used Prompt 02 from the CA2 Data Layer Kit to generate the initial SQLite schema based on my approved data model and project rules.

**Prompt (verbatim):**

```
Read docs/data-model.md and AGENTS.md.

Create ONE file, schema/001_initial.sql, that builds exactly the tables, fields and rules in
docs/data-model.md, using SQLite syntax.
- Do not change any other file.
- Do not add tables or fields I did not list.
- Use the delete rule I wrote in docs/data-model.md. If it is missing, STOP and ask me.
- Store dates as TEXT in YYYY-MM-DD form.
- Put a short comment on each line that has a rule (NOT NULL, UNIQUE, CHECK, REFERENCES).

After the file, explain each constraint in one line of plain English.
Then list any decision you made that I did not specify.
```

**What it produced:**

The AI generated the file `schema/001_initial.sql`, containing five tables and 52 fields. It included primary keys, foreign keys, required fields, unique values, CHECK constraints, default values and the RESTRICT delete rule.

The new schema was prepared separately to preserve the original application and database.

**Decision:** Modified.

**Why:**

During the SQL review, I questioned why required fields such as names and email addresses could still accept empty text.

I learned that NOT NULL prevents NULL values but does not prevent empty strings or strings containing only spaces.

I decided to add CHECK constraints using trim() to nine required text fields across the clubs, users and events tables.

This change improves data integrity and reduces the risk of incomplete records being stored in the database, even if application validation is bypassed.

**What I checked:**

- All five tables and 52 fields match the approved data model.
- Primary keys and foreign keys are correctly defined.
- All seven foreign key constraints use ON DELETE RESTRICT.
- Required fields, unique values, allowed statuses and default values were reviewed.
- Nine required text fields were updated to reject empty strings and strings containing only spaces.
- The original application schema was preserved.
- The data model documentation was updated to include the new validation rule.

**Migration and manual testing results:**

The initial database migration was successfully applied using the migration tool provided by the lecturer.

I performed manual tests using fictional data and the tools/sql.py and tools/check_db.py scripts.

All planned manual tests produced the expected results:

- Valid records were accepted.
- Duplicate email addresses were rejected.
- Invalid club statuses were rejected.
- Empty club names and names containing only spaces were rejected.
- Missing required email addresses were rejected.
- An invalid foreign key was accepted when foreign key enforcement was disabled.
- The database checker identified the orphan record, which I then removed.
- The same invalid foreign key was rejected when enforcement was enabled.
- The RESTRICT rule prevented the deletion of a club with an associated user.

The final database check confirmed that there were no orphan records and no issues to fix.

**What I learned:**

I learned that defining foreign keys in SQLite is not enough. Foreign key enforcement must be enabled on every database connection.

The manual tests also confirmed that my additional CHECK constraint successfully prevented empty club names.

Application integration and automated testing are still pending.

**Decisions the AI made that I did not specify:**

- Use AUTOINCREMENT for automatically generated primary keys.
- Use CURRENT_TIMESTAMP for automatic UTC timestamps.
- Use SQLite date functions to validate date values.
- Use typeof() to validate numeric values.
- Exclude MEM-000000 from valid membership numbers.
- Use trim() to validate required phone numbers and emergency contact details.
- Create the tables without IF NOT EXISTS.
- Suggest additional CHECK constraints using trim() after I identified the problem with empty required text fields.

The technical decisions were presented for review. The additional validation for the nine required text fields was approved and incorporated into the revised SQL file.

Email format validation and other business rules that require information from multiple tables will be handled during application development.

**AI Fluency reflection — Discernment:**

This activity helped me understand that AI-generated code should not be accepted without review. Although the original SQL included NOT NULL constraints, my review identified an additional validation requirement. By questioning the generated code and requesting a correction, I improved the database design and developed a better understanding of database constraints.

**Commit:** Pending.
---
