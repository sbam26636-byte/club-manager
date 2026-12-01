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

**Review commit:** Pending.

---
