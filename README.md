# B8A3-solution

# EventHiveDB — Database Schema Documentation

This document describes the PostgreSQL relational database schema for **EventHiveDB**, including all tables, columns, data types, keys, validation constraints, and entity relationships. And it has the link of ERD diagram and 4 Viva videos.

---

## Tables & Fields

### 1. `users`
Stores account details and roles for both event organizers and attendees.

| Field | Type & Constraints |
| :--- | :--- |
| `id` | `serial` — **PK**, `NOT NULL`, Auto-increment |
| `name` | `varchar(250)` — Nullable, `DEFAULT NULL` |
| `email` | `varchar(250)` — `UNIQUE`, `NOT NULL` |
| `password` | `varchar(250)` — `NOT NULL` |
| `role` | `varchar(50)` — `NOT NULL`, `DEFAULT 'attendee'`, `CHECK (role IN ('attendee', 'organizer'))` |
| `created_at` | `timestamptz` — `NOT NULL`, `DEFAULT NOW()` |
| `updated_at` | `timestamptz` — `NOT NULL`, `DEFAULT NOW()` |

---

### 2. `events`
Stores event listings, schedules, seat capacities, pricing, and organizer ownership.

| Field | Type & Constraints |
| :--- | :--- |
| `id` | `serial` — **PK**, `NOT NULL`, Auto-increment |
| `title` | `varchar(250)` — `NOT NULL` |
| `description` | `varchar(250)` — `NOT NULL` |
| `category` | `varchar(100)` — `NOT NULL` |
| `date` | `timestamp` — `NOT NULL` |
| `location` | `varchar(150)` — `NOT NULL` |
| `total_seats` | `integer` — `NOT NULL`, `CHECK (total_seats > 0)` |
| `available_seats` | `integer` — `NOT NULL`, `CHECK (available_seats >= 0 AND available_seats <= total_seats)` |
| `price` | `numeric(10,2)` — `NOT NULL`, `CHECK (price >= 0)` |
| `organizer_id` | `integer` — **FK** (`users.id`), `NOT NULL` |
| `created_at` | `timestamptz` — `NOT NULL`, `DEFAULT NOW()` |
| `updated_at` | `timestamptz` — `NOT NULL`, `DEFAULT NOW()` |

---

### 3. `bookings`
Acts as a transaction record and junction table linking attendees (`users`) to `events`.

| Field | Type & Constraints |
| :--- | :--- |
| `id` | `serial` — **PK**, `NOT NULL`, Auto-increment |
| `event_id` | `integer` — **FK** (`events.id`), `NOT NULL` |
| `attendee_id` | `integer` — **FK** (`users.id`), `NOT NULL` |
| `tickets_booked` | `integer` — `NOT NULL`, `CHECK (tickets_booked > 0)` |
| `total_price` | `numeric(10,2)` — `NOT NULL` |
| `status` | `varchar(20)` — `NOT NULL`, `DEFAULT 'confirmed'`, `CHECK (status IN ('confirmed', 'cancelled'))` |
| `created_at` | `timestamptz` — `NOT NULL`, `DEFAULT NOW()` |
| `updated_at` | `timestamptz` — `NOT NULL`, `DEFAULT NOW()` |

---

## Relationships & Cardinality

| Relationship | Details |
| :--- | :--- |
| **User organizes events** | **1:N** (`users.id` → `events.organizer_id`) / **N:1** — One organizer can create zero or more events; each event has one organizer. |
| **User makes bookings** | **1:N** (`users.id` → `bookings.attendee_id`) / **N:1** — One user can make zero or more bookings; each booking belongs to one user. |
| **Event receives bookings** | **1:N** (`events.id` → `bookings.event_id`) / **N:1** — One event can receive zero or more bookings; each booking is for one event. |
| **Event attendance** | **M:N** (`users` ↔ `bookings` ↔ `events`) — Resolved via `bookings`: a user can attend many events, and an event can have many attendees. |

---

## Entity-Relationship Diagram (DrawSQL)
View here: [ERD Link](https://drawsql.app/teams/mdarafathrahmankhan/diagrams/eventhivedb-schema-2)

---

## Viva Videos
[1. Primary Key](https://drive.google.com/file/d/1pSHqjZVnkd3rtwxibCcyxaW-q8nWxfI4/view?usp=sharing) <br>
[2. Foreign Key](https://drive.google.com/file/d/1nqV_rzX-FFKleNue2UHFPSRQ8vDiwFzY/view?usp=sharing) <br>
[3. Where vs Having](https://drive.google.com/file/d/1tFab-eZX7h4LlGJoNMD0ncoCqoVli9Lp/view?usp=sharing) <br>
[4. Inner Join vs Left Join](https://drive.google.com/file/d/1hsPEmGelLDk181m7IPWTQb73z73PyyGv/view?usp=sharing) <br>

---

