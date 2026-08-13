# Event Checklist

KITE Scouting — Bay Area Corporate Venture & Innovation Monthly Networking dashboard.

**Live (public):** [jack1644.zo.space/kite-event-icvi-kickoff-2026-copy](https://jack1644.zo.space/kite-event-icvi-kickoff-2026-copy)  
**Admin (private, OTP-gated):** [zite-3099-jack1644.zo.computer/kite-event-icvi-kickoff-2026-copy-admin](https://zite-3099-jack1644.zo.computer/kite-event-icvi-kickoff-2026-copy-admin)

## Pages

| Route | File | Access |
|---|---|---|
| `/kite-event-icvi-kickoff-2026-copy` | `routes/pages/kite-event-icvi-kickoff-2026-copy.tsx` | Public |
| `/kite-event-icvi-kickoff-2026-copy-admin` | `routes/pages/kite-event-icvi-kickoff-2026-copy-admin.tsx` | Private (OTP) |

### Dashboard tabs (public page)
- **Overview** — Kickoff readiness snapshot, sector progress, standard event format, past events
- **Checklist** — Interactive prep checklist with category filters, add/delete items, due dates, and per-event sub-tabs
- **Run of Show** — Standard 4:00–6:00 PM minute-by-minute timeline with KITE action notes
- **Past Events** — Full history from September 2025 to present with attendee counts and Luma links

### Admin tabs (OTP-gated)
- **Event Tracker** — Edit the dashboard title and subtitle shown on the live page
- **Current Events** — Create, update, and move events to past
- **Community** — Searchable contact directory with CSV export
- **Checklist Due Dates** — Set and remove due dates on individual checklist items

## APIs

| Route | File | Purpose |
|---|---|---|
| `/api/kite-checklists` | `routes/api/kite-checklists.ts` | Checklist CRUD (per-event scoping via `?eventId=`) |
| `/api/kite-current-events` | `routes/api/kite-current-events.ts` | Current & past events CRUD |
| `/api/icvi-dashboard-settings` | `routes/api/icvi-dashboard-settings.ts` | Title/subtitle settings |
| `/api/icvi-copy-analytics` | `routes/api/icvi-copy-analytics.ts` | Page-view, tab-click, scroll-depth tracking |
| `/api/icvi-slack-webhook` | `routes/api/icvi-slack-webhook.ts` | Slack notifications on checklist actions |
| `/api/otp/send-icvi-copy-admin` | `routes/api/otp-send-icvi-copy-admin.ts` | OTP email send |
| `/api/otp/verify-icvi-copy-admin` | `routes/api/otp-verify-icvi-copy-admin.ts` | OTP verification |
| `/api/load-merged-contacts` | `routes/api/load-merged-contacts.ts` | Load community contact list |

## Tech Stack

Hosted on [Zo Space](https://zo.computer) — Bun + Hono (API) + React + Tailwind CSS (page).

© KITE Scouting 2026
