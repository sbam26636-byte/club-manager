# Data model: Club Membership & Competition Manager

## The app in one sentence

Sports club administrators use the application to manage clubs, members, events, registrations and competition results, while members can register for events and track their sporting performance.

## Entities (the things the app stores)

| Entity | One row means... |
|---|---|
| clubs | One sports club registered in the system. |
| users | One user with a specific role and access level. |
| events | One event organised by a sports club. |
| registrations | One user's registration for an event. |
| results | One participant's result for an event. |

## Fields

### clubs

| Field | Type | Required? | Rules (constraints) | Example |
|---|---|---|---|---|
| id | INTEGER | Yes | PRIMARY KEY, automatic | 1 |
| name | TEXT | Yes | NOT NULL, UNIQUE | Dublin Running Club |
| sport | TEXT | Yes | NOT NULL | Running |
| location | TEXT | Yes | NOT NULL | Dublin |
| status | TEXT | Yes | NOT NULL, CHECK: active or inactive, DEFAULT active | active |
| created_at | TEXT | Yes | NOT NULL, automatic | 2026-12-01 10:00:00 |
| email | TEXT | Yes | NOT NULL, UNIQUE | club@example.com |

### users

| Field | Type | Required? | Rules (constraints) | Example |
|---|---|---|---|---|
| id | INTEGER | Yes | PRIMARY KEY, automatic | 1 |
| club_id | INTEGER | Conditional | FOREIGN KEY to clubs(id) | 1 |
| full_name | TEXT | Yes | NOT NULL | Mary Smith |
| email | TEXT | Yes | NOT NULL, UNIQUE | mary@example.com |
| role | TEXT | Yes | NOT NULL, CHECK: superadmin, admin, member | member |
| status | TEXT | Yes | NOT NULL, CHECK: active, inactive, pending, DEFAULT pending | active |
| password_hash | TEXT | Yes | NOT NULL, no plain-text passwords | Example password hash |
| created_at | TEXT | Yes | NOT NULL, automatic | 2026-12-01 10:00:00 |
| membership_number | TEXT | Conditional | UNIQUE, automatic when assigned | MEM-000001 |
| phone | TEXT | Conditional | Required for members; optional for other roles | 0870000000 |
| date_of_birth | TEXT | Conditional | Required for members; date in YYYY-MM-DD format | 1990-05-15 |
| address | TEXT | No | Optional postal address | Dublin, Ireland |
| emergency_contact | TEXT | Conditional | Required for members; optional for other roles | Jane Smith |
| photo_file | TEXT | No | Name of the uploaded photo file | member001.jpg |
| expiry_date | TEXT | Conditional | Membership expiry date in YYYY-MM-DD format | 2027-12-01 |
| membership_type | TEXT | No | Optional membership category | Adult |
| join_date | TEXT | Conditional | Required and automatic for members; optional for other roles; YYYY-MM-DD | 2026-12-01 |
| notes | TEXT | No | Optional administrative notes | Membership renewed |

#### User rules

- The club_id is required for club administrators and members.
- The club_id is optional for superadmins.
- The membership_number is required for members.
- The membership_number is optional for club administrators and superadmins.
- Every assigned membership number must be unique across the system.
- Membership numbers are generated automatically in sequential format MEM-000001, remain unchanged when a member changes clubs and are never reused. They contain no personal information.
- The interface displays the roles as Superadmin, Club Admin and Member.
- The system must not store plain-text passwords.
- The system will not collect PPS Numbers.
- Existing member profile fields are retained to preserve the original application functionality.
- Phone, date_of_birth, emergency_contact, expiry_date and join_date are required for members and optional for other user roles.
- The join_date is generated automatically for members.
- Address, photo_file, membership_type and notes are optional for all roles.
- Membership type is optional, with no fixed list of categories.
- Personal information must only be collected when necessary and accessed by authorised users.
- The new data model does not include copies of personal identification documents.
- Only fictional personal data will be used for CA2 development and testing.

I decided to use a unique membership number instead of collecting personal identification numbers, such as the Irish PPS Number. This helps identify members while reducing the collection of unnecessary personal data and following the GDPR principle of data minimisation.

### events

| Field | Type | Required? | Rules (constraints) | Example |
|---|---|---|---|---|
| id | INTEGER | Yes | PRIMARY KEY, automatic | 1 |
| club_id | INTEGER | Yes | NOT NULL, FOREIGN KEY to clubs(id) | 1 |
| name | TEXT | Yes | NOT NULL | Dublin 10K Run |
| event_date | TEXT | Yes | NOT NULL | 2027-03-15 |
| location | TEXT | Yes | NOT NULL | Phoenix Park |
| event_type | TEXT | Yes | NOT NULL, CHECK: allowed event types | competition |
| registration_deadline | TEXT | Yes | NOT NULL, must not be after event_date | 2027-03-10 |
| max_participants | INTEGER | Yes | NOT NULL, positive integer | 100 |
| status | TEXT | Yes | NOT NULL, CHECK: allowed event statuses, DEFAULT draft | open |
| distance_km | REAL | No | Must be greater than zero when provided | 10 |
| measurement_type | TEXT | Conditional | CHECK: allowed measurement types | time |
| measurement_unit | TEXT | Conditional | Must match measurement_type | seconds |
| ranking_order | TEXT | Conditional | CHECK: ascending or descending | ascending |

#### Allowed event types

- competition
- training
- friendly
- workshop
- social
- other

#### Allowed event statuses

- draft
- open
- closed
- completed
- cancelled

#### Allowed performance measurements

| Measurement type | Compatible units |
|---|---|
| time | seconds |
| distance | metres, kilometres |
| score | points |
| count | repetitions, strokes |
| weight | kilograms |
| speed | km/h |
| other | Unit defined by the administrator |

#### Event rules

- The registration deadline must be before or equal to the event date.
- The maximum number of participants must be a positive integer.
- The system must prevent duplicate events with the same club, name and date.
- The combination of club_id, name and event_date must be UNIQUE.
- The system must prevent new registrations when the event reaches its maximum capacity.
- The system must prevent new registrations after the registration deadline.
- The measurement_type, measurement_unit and ranking_order are required for competitions and optional for other events.
- The distance_km is optional.
- The ranking_order can be ascending or descending.
- Ascending means the lowest performance value comes first.
- Descending means the highest performance value comes first.
- The club administrator is responsible for defining the performance measurements for events organised by their own club.
- Each competition has one main performance measurement and no separate ranking categories in this version.
- Once the first result is recorded, distance_km, measurement_type, measurement_unit and ranking_order cannot be changed.

### registrations

| Field | Type | Required? | Rules (constraints) | Example |
|---|---|---|---|---|
| id | INTEGER | Yes | PRIMARY KEY, automatic | 1 |
| event_id | INTEGER | Yes | NOT NULL, FOREIGN KEY to events(id) | 1 |
| user_id | INTEGER | Yes | NOT NULL, FOREIGN KEY to users(id) | 1 |
| created_at | TEXT | Yes | NOT NULL, automatic | 2027-03-01 10:00:00 |
| status | TEXT | Yes | NOT NULL, CHECK: confirmed or cancelled, DEFAULT confirmed | confirmed |

#### Registration rules

- Each user can have only one registration record per event.
- The combination of event_id and user_id must be UNIQUE.
- Only active users with a membership number can register.
- Members can register for events organised by any club.
- Only events with open status can accept new registrations.
- Registrations must respect the deadline and maximum capacity.
- Cancelled registrations do not occupy available places.
- A cancelled registration can be reactivated if the user is active and has a membership number, the event is open, the registration deadline has not passed and places are still available.
- A registration with an associated result cannot be cancelled or deleted.

### results

| Field | Type | Required? | Rules (constraints) | Example |
|---|---|---|---|---|
| id | INTEGER | Yes | PRIMARY KEY, automatic | 1 |
| event_id | INTEGER | Yes | NOT NULL, FOREIGN KEY to events(id) | 1 |
| user_id | INTEGER | Yes | NOT NULL, FOREIGN KEY to users(id) | 1 |
| data | TEXT | No | Additional information about the result | Personal best |
| status | TEXT | Yes | NOT NULL, CHECK: allowed result statuses, DEFAULT pending | final |
| created_at | TEXT | Yes | NOT NULL, automatic | 2027-03-15 12:00:00 |
| performance_value | REAL | Conditional | Required for final results of participants who completed the competition | 3150 |
| position | INTEGER | No | Positive integer when provided | 3 |
| updated_at | TEXT | Yes | NOT NULL, automatic | 2027-03-15 13:00:00 |

#### Allowed result statuses

- pending
- provisional
- final
- dns (Did Not Start)
- dnf (Did Not Finish)
- disqualified

#### Result rules

- Each participant can have only one result per event.
- The combination of event_id and user_id must be UNIQUE.
- Every result must correspond to a confirmed registration for the same user and event.
- A composite foreign key (event_id, user_id) references registrations(event_id, user_id). The application checks that the registration is confirmed before recording a result and blocks cancellation of registrations with results.
- The club administrator can record and correct results for events organised by their own club.
- Performance values must follow the measurement type and unit defined for the event.
- The position is optional while the result has not been ranked.
- When provided, the position must be a positive integer.
- Members can view their results and track their sporting performance over time.
- The Club Admin manually records and corrects official results from the competition organiser. The application does not independently verify timing.
- The optional data field stores additional text notes.
- Only final results enter the official ranking. Equal values share a position, with no gaps in the next position (Dense Ranking: 1, 2, 2, 3).
- DNS, DNF and disqualified results have no position. The application recalculates the ranking when official results are corrected.
- Smartwatch integration is a future enhancement; evidence uploads are outside the current scope.

#### Example of performance tracking

For a 10 km running competition:

- Distance: 10 kilometres.
- Measurement type: time.
- Measurement unit: seconds.
- Ranking order: ascending.
- Performance value: 3150 seconds.
- Displayed time: 00:52:30.

The application can calculate the average pace, personal best and performance improvement from stored results.

## Relationships

- One club can have many users. Each club administrator and member belongs to one club. A superadmin may have no club.
- One club can organise many events. Each event belongs to exactly one club.
- One user can have many registrations. Each registration belongs to exactly one user.
- One event can have many registrations. Each registration belongs to exactly one event.
- One user can have many results. Each result belongs to exactly one user.
- One event can have many results. Each result belongs to exactly one event.
- One confirmed registration can have zero or one result. Each result must correspond to one confirmed registration.

Users and events have a many-to-many relationship through the registrations table.

Members can participate in events organised by different clubs, subject to the registration rules.

## The delete rule (my decision, with my reason)

If someone deletes a parent record that still has related child records:

- [x] **RESTRICT**: block the delete.
- [ ] **CASCADE**: delete the related child records.
- [ ] **SET NULL**: keep the child records but remove their link.

**I chose:** RESTRICT

**Because:** I chose RESTRICT because it is important to protect membership records, competition results and historical information. Deleting a club, user or event should not cause the loss of related records. Members should be able to access their previous results and track their sporting performance over time.

| Parent | Child | Delete rule |
|---|---|---|
| clubs | users | RESTRICT |
| clubs | events | RESTRICT |
| users | registrations | RESTRICT |
| users | results | RESTRICT |
| events | registrations | RESTRICT |
| events | results | RESTRICT |
| registrations | results | RESTRICT (composite foreign key) |

A registration with an associated result must also be protected from deletion.

Instead of deleting historical records, clubs and users can be marked as inactive. Events can be marked as cancelled when appropriate, without invalidating existing results. Registrations can be cancelled only if they have no associated result.

## Diagram

```mermaid
erDiagram
    CLUBS o|--o{ USERS : "has"
    CLUBS ||--o{ EVENTS : "organises"
    USERS ||--o{ REGISTRATIONS : "makes"
    EVENTS ||--o{ REGISTRATIONS : "receives"
    USERS ||--o{ RESULTS : "achieves"
    EVENTS ||--o{ RESULTS : "produces"
    REGISTRATIONS ||..o| RESULTS : "supports"

    CLUBS {
        int id PK
        text name UK
        text sport
        text location
        text status
        text created_at
        text email UK
    }

    USERS {
        int id PK
        int club_id FK
        text full_name
        text email UK
        text role
        text status
        text password_hash
        text created_at
        text membership_number UK
        text phone
        text date_of_birth
        text address
        text emergency_contact
        text photo_file
        text expiry_date
        text membership_type
        text join_date
        text notes
    }

    EVENTS {
        int id PK
        int club_id FK
        text name
        text event_date
        text location
        text event_type
        text registration_deadline
        int max_participants
        text status
        real distance_km
        text measurement_type
        text measurement_unit
        text ranking_order
    }

    REGISTRATIONS {
        int id PK
        int event_id FK
        int user_id FK
        text created_at
        text status
    }

    RESULTS {
        int id PK
        int event_id FK
        int user_id FK
        text data
        text status
        text created_at
        real performance_value
        int position
        text updated_at
    }
```

The relationship between registrations and results represents the requirement for a matching confirmed registration. The composite foreign key guarantees the matching registration exists; the application checks its confirmed status.

## Approved technical decisions

- SQLite field types are INTEGER, TEXT and REAL, as listed above.
- Dates use YYYY-MM-DD. Timestamps use YYYY-MM-DD HH:MM:SS in UTC. The interface displays dates as DD/MM/YYYY and converts timestamps to local time.
- Default statuses: clubs active, users pending, events draft, registrations confirmed and results pending. Registration confirmation remains subject to all registration rules.
- The role values, membership number format, optional result notes, single performance measurement, dense ranking, locked measurement settings and composite foreign key follow the approved rules above.
- Required text fields must not contain empty values or only spaces. During the SQL review, I identified that NOT NULL alone does not prevent empty text. I decided to add CHECK constraints using trim() to improve database integrity. This applies to club names, sports, locations and emails, user names, emails and password hashes, and event names and locations. Email format validation will be handled by the application.

## Implementation checks still pending

- Review the existing application and database before implementing the new model.
- Test the approved conditional member profile requirements and automatic join date.
- Check compatibility of existing member profiles, membership renewals and document upload functionality with the revised model.
- Confirm the implementation of automatic membership numbers, timestamps and ranking updates.
- Test database constraints and application business rules separately.
- The composite foreign key alone does not enforce confirmed status; test the application checks for recording results and cancelling registrations.

## What I changed after testing

## What I changed after testing

| Date | What I changed | Why (what testing showed me) |
|---|---|---|
| 2026-12-01 | Added CHECK constraints using trim() to nine required text fields before migration. | The SQL review showed that NOT NULL alone does not prevent empty text. Manual tests confirmed that empty club names and names containing only spaces were rejected. |
| 2026-12-01 | Removed an intentionally created orphan record. | Testing showed that SQLite accepted an invalid foreign key when foreign key enforcement was disabled. |
| 2026-12-01 | Confirmed the requirement to enable foreign keys on every database connection. | The same invalid record was rejected when foreign key enforcement was enabled. |

### Manual test results

| Test | Expected result | Actual result |
|---|---|---|
| Valid club registration | Accepted | Passed |
| Duplicate club email | Rejected | Passed |
| Invalid club status | Rejected | Passed |
| Empty club name | Rejected | Passed |
| Club name containing only spaces | Rejected | Passed |
| Missing required email | Rejected | Passed |
| Invalid foreign key without enforcement | Accepted | Passed |
| Orphan record detection | Detected | Passed |
| Orphan record removal | Removed | Passed |
| Invalid foreign key with enforcement | Rejected | Passed |
| Valid relationship between user and club | Accepted | Passed |
| Delete club with an associated user | Rejected | Passed |
| Final database integrity check | No issues found | Passed |

All planned manual tests produced the expected results. The final database check reported no orphan records and no issues to fix.

No additional schema changes were required after the initial migration. Further automated tests and application integration are still pending.
|---|---|---|
| | | |