# whatsapp-booking-bot

A WhatsApp-native appointment booking system built for a real medical clinic. Patients book, pick a doctor, and confirm their appointment entirely through a WhatsApp conversation — no app download, no web form, no phone call.

---

## What it does

A patient messages the clinic's WhatsApp number. From there, the bot handles the entire booking flow conversationally:

1. Greets the patient and asks what they need
2. Presents available doctors using WhatsApp's native list UI
3. Collects appointment details (name, preferred time)
4. Confirms the booking and stores it to the database

Everything runs through Meta's WhatsApp Business API and is driven by a state machine — no LLM at runtime, which keeps it fast, predictable, and cheap to operate.

---

## Architecture

The core idea is a **state machine** rather than a free-form chatbot. Each user session lives in one of four states:

```
idle → waiting → choosing_doctor → awaiting_details → (back to idle)
```

Each incoming message hits the webhook, the state for that user is looked up, and the right handler runs. This makes the flow deterministic — patients can't get stuck in weird LLM hallucination loops because there are no LLMs in the loop.

```
whatsapp-booking-bot/
├── webhook.py               # Flask app, receives all incoming messages
├── webhooks/
│   ├── webhookpost.py       # Validates and routes incoming payloads
│   └── input_handler.py     # State machine logic
├── sending/
│   └── sending_messages.py  # Sends interactive list/button, and plain messages
└── databases/
    └── DBs_logic.py         # SQLite read/write for sessions and bookings
```

---

## Tech stack

- **Python / Flask** — webhook server
- **Meta WhatsApp Business API** — messaging layer
- **SQLite** — session state + appointment storage
- **pyngrok** — tunnel for local development

---

## Status

| Feature | Status |
|---|---|
| Booking flow (full state machine) | Done |
| Doctor lookup from database | Done |
| Interactive list / button messages | Done |
| Session persistence across messages | Done |
| Cancellation / rescheduling | In progress |
| Deployment config (production) | Planned |

---

## Background

This started as a LangChain agent with tools for booking, cancellation, and doctor lookup. After building and demoing that version, I rebuilt it as a pure state machine — the agent approach was flexible but overkill for a structured flow where every path is already known. The state machine is simpler, faster, and easier for a clinic to trust.

The demo was well received. A second client (a separate business) commissioned a custom variant after seeing it.
