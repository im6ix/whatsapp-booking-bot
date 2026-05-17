# clinic-agent

A multi-tenant WhatsApp appointment booking system, built originally for one clinic and now being onboarded for several. Patients book entirely through a WhatsApp conversation; clinic staff manage doctors, availability, and appointments through a web dashboard.

---

## What it does

**For patients (WhatsApp):**

1. Message the clinic's WhatsApp number
2. Tap *Book* → pick a day → pick a time → enter name → done
3. Or tap *Schedules* to see every doctor's days/times and how busy each slot is
4. Or tap *Cancel appointment* to remove an existing booking

For single-doctor clinics (the common case while testing) the bot skips specialty and doctor selection entirely. For multi-doctor clinics, the flow is *specialty → doctor → day → time → name*.

**For clinic staff (dashboard):**

A React SPA served by the same backend, with login. Each clinic only sees its own data:

- Live list of appointments
- CRUD for doctors and their availability slots
- Create/edit/cancel appointments by hand

Everything is driven by a state machine on the WhatsApp side — no LLM at runtime — which keeps the conversation fast, predictable, and cheap.

---

## Multi-tenancy

The whole stack is row-level multi-tenant: one database, one set of tables, every row tagged with `clinic_id`.

- **Webhook tenancy** — Meta delivers every clinic's messages to the same `/webhook` endpoint. The tenant is resolved from `metadata.phone_number_id` in the payload (each clinic has its own WhatsApp number, mapped to a `clinics` row).
- **Dashboard tenancy** — Login returns a JWT carrying `clinic_id`. Every API endpoint scopes its queries by the authenticated user's clinic.
- **Sending** — Replies go out from each clinic's own `phone_number_id`. One global `ACCESS_TOKEN` covers all numbers under the same WhatsApp Business Account.
- **Sessions** — The in-flight conversation state is keyed by `(clinic_id, phone)` so the same patient phone can talk to multiple clinics without collision.

---

## Architecture

```
┌──────────────────┐
│  WhatsApp        │      ┌──────────────────────────────────┐
│  (Meta webhook)  │ ───▶ │  /webhook  →  resolve clinic from│
└──────────────────┘      │  phone_number_id → state machine │
                          └────────────────┬─────────────────┘
┌──────────────────┐                       │
│  Dashboard SPA   │ ─── JWT ───▶  /appointments, /doctors …
│  (React/Vite)    │              (all scoped by clinic_id)
└──────────────────┘                       │
                                           ▼
                                   ┌───────────────┐
                                   │  SQLite       │
                                   │  clinic.db    │
                                   └───────────────┘
```

The WhatsApp side is a state machine, not a free-form chatbot. Each patient lives in one of these states; each incoming message looks up the state and runs the matching handler:

```
idle → waiting → choosing_service
                    ├── choosing_specialty → choosing_doctor ─┐
                    │                                          ▼
                    └──── (single-doctor clinic) ─────▶ choosing_day → choosing_time → awaiting_details → booked
                          choosing_service → cancellation → regret → cancelled
```

No LLM in the loop — patients can't get stuck in hallucination loops because there's nothing hallucinating.

---

## Layout

```
clinic-agent/
├── main.py                       # FastAPI app entrypoint (middleware, mounts, SPA)
├── webhook.py                    # /webhook GET (verify) + POST (state machine)
├── api.py                        # Dashboard REST endpoints (clinic-scoped)
├── login/
│   └── login_backend.py          # JWT auth, DB-backed users, /token endpoint
├── webhooks/
│   ├── load_text.py              # Parse Meta payload, extract phone_number_id
│   └── input_handler.py          # Session table CRUD (clinic_id, phone)
├── sending/
│   ├── sending_messages.py       # WhatsApp send helpers (per phone_number_id)
│   └── menus.py                  # Interactive list/button menu builders
├── databases/
│   ├── tables.py                 # Schema + idempotent migration + seed
│   └── DBs_logic.py              # Tenant-scoped data layer
├── dashboard/                    # Vite + React SPA
│   ├── src/
│   │   ├── App.jsx
│   │   ├── components/           # Dashboard, AppointmentsPage, DoctorsPage, …
│   │   └── lib/api.js            # Same-origin fetch wrapper
│   └── vite.config.js            # Dev proxy → :8000
├── rate_limit.py                 # slowapi rate limiting (used on /token)
├── Dockerfile                    # Multi-stage build (Railway deploy)
└── clinic.db                     # SQLite (gitignored in production)
```

---

## Schema

Tenancy hub:

- **`clinics`** — `id`, `name`, `phone_number_id` (unique, the webhook tenancy key), `disabled`
- **`users`** — `username`, `hashed_password`, `clinic_id`, `is_admin`, `disabled`

Per-clinic data (each row has `clinic_id`):

- **`doctors`** — `id`, `name`, `specialty`
- **`doctor_availability`** — `doctor_id`, `available_day`, `available_time` (multiple rows per `(doctor, day)` for distinct time slots)
- **`appointments`** — `doctor_id`, `phone`, `name`, `day`, `time`, `q` (queue position within that slot), `specialty`

In-flight state keyed by composite primary key `(clinic_id, phone)`:

- **`sessions`** — state machine + scratchpad (`specialty`, `doctor_id`, `day`, `time`, `booking_id`)
- **`cancellation`** — selected booking during the cancel flow

The migration in `databases/tables.py` is idempotent — it brings older single-tenant databases forward by adding `clinic_id` columns and rebuilding the session tables with their new composite primary keys. Existing rows are assigned to clinic id 1 ("Default Clinic").

---

## Tech stack

- **Python 3.14 / FastAPI** — webhook + API server (uvicorn)
- **React + Vite + Tailwind v4** — dashboard SPA, served by the same backend in production
- **Meta WhatsApp Business API** — messaging layer
- **SQLite** — single-file database; row-level multi-tenancy
- **JWT (PyJWT) + argon2** — dashboard auth
- **slowapi** — rate limiting on `/token`
- **pyngrok** — tunnel for local development
- **Docker + Railway** — production deployment

---

## Running locally

```sh
# Backend
uv sync
cp .env.example .env   # fill in SECRET_KEY, ALGORITHM, ACCESS_TOKEN, VERIFY_TOKEN, APP_SECRET, PHONE_NUMBER_ID
uv run main.py          # serves on :8000, opens an ngrok tunnel for the webhook

# Dashboard (separate terminal)
cd dashboard
npm install
npm run dev            # :5173, proxies /token + API calls to :8000
```

The first run creates `clinic.db`, seeds a "Default Clinic" with the `PHONE_NUMBER_ID` from `.env`, and migrates the hardcoded `waleed` admin user into the `users` table.

---

## Status

| Feature | Status |
|---|---|
| WhatsApp booking flow (state machine) | Done |
| Schedules view (days/times + queue length) | Done |
| Cancellation flow | Done |
| Dashboard CRUD (doctors, availability, appointments) | Done |
| Row-level multi-tenancy (`clinic_id` everywhere) | Done |
| DB-backed users + JWT with `clinic_id` | Done |
| Webhook tenancy via `phone_number_id` | Done |
| Per-clinic WhatsApp sending | Done |
| Idempotent migration from single-tenant data | Done |
| Super-admin endpoints / UI for managing clinics + users | Planned |
| Production deployment (Railway) | Live |

---

## Background

This started as a LangChain agent with tools for booking, cancellation, and doctor lookup. After building and demoing that version it was rebuilt as a pure state machine — the agent approach was flexible but overkill for a structured flow where every path is already known. The state machine is simpler, faster, and easier for a clinic to trust.

The demo was well received, a second client commissioned a custom variant, and the project is now being turned into a multi-tenant SaaS so additional clinics can be onboarded without forking the codebase. Single-doctor clinics are the primary early testers, which is why the WhatsApp flow special-cases them to skip the specialty/doctor selection steps.
