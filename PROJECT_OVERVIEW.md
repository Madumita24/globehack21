# Lofty AI Copilot - Project Overview

GlobalHack 2026 hackathon prototype for an AI-first real estate agent workspace.

Lofty AI Copilot helps an agent understand the day, decide what to do next, execute outreach, track replies, and keep CRM tasks/calendar data in sync.

---

## Final Product Summary

The app is a Next.js prototype that turns Lofty CRM-style data into an AI operating layer for a real estate agent.

Core capabilities:

- AI-first dashboard with prioritized leads, actions, tasks, appointments, transactions, and property opportunities.
- Context-aware assistant that can answer questions, navigate the app, highlight relevant records, and speak responses.
- Automated email sending through AWS SES.
- Gmail reply sync that reads replies from the agent inbox and updates DynamoDB-backed app data.
- DynamoDB application database for people, properties, events, and actions.
- CRM section with People, Calendar, and Tasks pages.
- Calendar with day, week, and month views, AI-added tasks, conflict detection, and free-window suggestions.
- Task management with manual task creation, completion, undo, and dashboard reflection.
- Daily briefing and "Execute My Day" flow for batch action execution.
- Light/dark mode, onboarding tour, voice playback, and polished demo UI.

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| Framework | Next.js 16 App Router |
| Language | TypeScript |
| Styling | Tailwind CSS 4 |
| UI primitives | shadcn/ui-style Button, Badge, Card, Sheet, Tooltip, Avatar |
| Icons | Lucide React |
| AI | OpenAI API |
| Voice playback | ElevenLabs TTS with browser fallback |
| Voice input | Browser SpeechRecognition / webkitSpeechRecognition |
| Database | AWS DynamoDB |
| Email sending | AWS SES |
| Reply ingestion | Gmail API polling sync |
| Deployment | Vercel |

---

## Architecture

The app has three main layers:

1. Client UI

   Pages and components render the CRM workspace, assistant panel, dashboard widgets, action cards, calendar, and task flows.

2. Server routes

   App Router API routes handle assistant decisions, text-to-speech, app data loading, Gmail sync, email sending, task creation, and action completion.

3. Data and integration libraries

   `lib/data`, `lib/ai`, `lib/email`, and `lib/gmail` isolate DynamoDB, OpenAI, SES, and Gmail behavior from the UI.

Data flow:

```text
DynamoDB tables -> /api/app-data -> AppDataProvider -> dashboard / CRM pages

Agent asks assistant -> /api/assistant -> OpenAI structured decision -> UI navigation / reply / voice

AI or agent sends email -> /api/email/send -> AWS SES -> lead receives email

Lead replies -> /api/gmail/sync -> Gmail API + OpenAI extraction -> DynamoDB updates -> UI refresh
```

---

## Main Routes

### `/dashboard`

The main AI-first overview.

Features:

- Daily briefing card with voice playback.
- Today/Weekly toggle for overview metrics.
- KPI cards for leads, high interest, transaction deadlines, and back-on-market listings.
- To-do area synced with actions/tasks.
- AI priority card showing the next best action.
- Widgets for opportunities, transactions, appointments, and other CRM data.
- Assistant can navigate here for requests like "what should I do first?"

### `/dashboard/briefing`

Expanded AI daily briefing.

Features:

- Recommended action queue ranked by priority.
- Selectable action cards.
- Mark done and remove actions.
- Executed Tasks dropdown with undo support.
- "Execute My Day" batch flow.
- Action execution dialogs for call, email, listing, transaction review, and follow-up actions.
- Converts call/SMS-style tasks into email drafts for hackathon-safe execution.

### `/people`

CRM leads and contacts page.

Features:

- All leads table backed by DynamoDB people data.
- Search bar for lead name, email, and source.
- Scores, stages, budgets, last contact, and next best moves.
- Lead-specific assistant context for questions like "tell me about Madumita."
- Detail-oriented responses include profile, latest reply, appointment context, preferences, and next action.

### `/calendar`

AI-scheduled calendar workspace.

Features:

- Day, week, and month views.
- Date navigation with previous/next arrows and Today reset.
- AI-added tasks from actions/events.
- Appointment and deadline placement.
- Conflict detection when tasks overlap or fall outside working windows.
- Suggested free windows.
- Current-date based rendering instead of hardcoded demo dates.

### `/tasks`

CRM task management page.

Features:

- My Tasks layout with All, Scheduled, Today, This Week, This Month, Overdue, and Finished filters.
- Task type, pipeline, and origin filters.
- Add New task modal.
- New manual tasks are saved into the Actions table.
- Created tasks appear across Tasks, Calendar, Dashboard, and Briefing where relevant.
- Mark done/undo state aligns with other pages.

### `/transactions`

Transaction deadline tracker.

Features:

- Active transaction list.
- Deadline and status context.
- Assistant can route to urgent transaction detail.

---

## API Routes

| Route | Method | Purpose |
| --- | --- | --- |
| `/api/app-data` | GET | Loads normalized app data from DynamoDB, with mock fallback |
| `/api/assistant` | POST | Runs OpenAI assistant orchestration and returns structured decisions |
| `/api/email/send` | POST | Sends lead email through AWS SES |
| `/api/gmail/sync` | POST | Polls Gmail replies, extracts intent/details, updates DynamoDB |
| `/api/google/auth` | GET | Starts Gmail OAuth flow |
| `/api/google/callback` | GET | Exchanges Google auth code and returns refresh token |
| `/api/tts` | POST | Generates spoken audio through ElevenLabs |
| `/api/tasks` | POST | Creates a manual CRM task/action in DynamoDB |
| `/api/actions/[actionId]/complete` | POST | Marks an action complete |
| `/api/actions/[actionId]/undo` | POST | Restores a completed action |

---

## Data Layer

### DynamoDB Tables

The production demo uses AWS DynamoDB as the application database.

| Table | Purpose |
| --- | --- |
| `People` | Leads, customers, contact info, preferences, scores, latest reply state |
| `Properties` | Listings, matches, addresses, prices, market status |
| `Events` | Appointments, deadlines, Gmail-derived calendar items |
| `Actions` | Recommended actions, tasks, completion state, AI-generated follow-ups |

Configured through:

```env
DDB_PEOPLE_TABLE=People
DDB_PROPERTIES_TABLE=Properties
DDB_EVENTS_TABLE=Events
DDB_ACTIONS_TABLE=Actions
AWS_REGION=us-east-1
```

### Fallback Data

If DynamoDB is not configured or a table is empty, the app can still render demo data from:

- `lib/data/mock-app-data.ts`
- `lib/mock-data.ts`

This keeps the prototype demo-friendly even when cloud services are unavailable.

---

## AI Assistant

Files:

- `components/assistant/AssistantWidget.tsx`
- `lib/ai/assistant.ts`
- `app/api/assistant/route.ts`
- `types/assistant.ts`

Capabilities:

- Typed chat input.
- Voice input through browser speech recognition.
- Spoken replies through ElevenLabs.
- Sidebar assistant mode replacing the left navigation, with a "Back to sidebar" path.
- Context-aware answers using current route, app data, selected lead/property/transaction, actions, appointments, and recent replies.
- Navigation to dashboard, people, calendar, tasks, transactions, and specific highlighted records.
- Lead-specific memory so follow-up questions can refer to the lead already being discussed.
- Email command handling so the assistant can send email through SES.
- SMS/call commands stay hackathon-safe by preparing or opening manual flows rather than claiming real telephony execution.

Example supported prompts:

```text
Show me my top lead
Tell me about Madumita
What should I do first?
Open urgent tasks
Take me to my hottest listing match
Send me to the transaction that needs attention
Email Madumita saying Hi Madumita, are you available today?
```

---

## Email And Reply Automation

### AWS SES Sending

Files:

- `lib/email/ses.ts`
- `lib/email/errors.ts`
- `app/api/email/send/route.ts`
- `lib/actions/action-email.ts`

The app sends real email through SES.

Required env vars:

```env
SES_FROM_EMAIL=dheerajenna@gmail.com
SES_REPLY_TO_EMAIL=dheerajenna@gmail.com
```

The sender identity must be verified in SES. If SES is still in sandbox, recipient identities must also be verified.

### Gmail Reply Sync

Files:

- `lib/gmail/client.ts`
- `lib/gmail/reply-sync.ts`
- `app/api/gmail/sync/route.ts`
- `app/api/google/auth/route.ts`
- `app/api/google/callback/route.ts`

The app polls the agent Gmail inbox using the Gmail API.

Flow:

1. Agent/AI sends an email.
2. Lead replies.
3. `/api/gmail/sync` scans recent replies.
4. OpenAI extracts useful structured meaning, such as reschedule requests, appointments, preferences, and next steps.
5. DynamoDB is updated.
6. Dashboard, briefing, calendar, tasks, and people pages show the new context.

Required env vars:

```env
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REDIRECT_URI=https://globehack21-eta.vercel.app/api/google/callback
GOOGLE_REFRESH_TOKEN=
```

---

## Voice Layer

Files:

- `hooks/useVoice.ts`
- `app/api/tts/route.ts`
- `lib/voice-scripts.ts`

Features:

- ElevenLabs audio for assistant replies and daily briefing.
- Browser speech fallback if ElevenLabs fails.
- UI states for loading, speaking, and ready.
- Mic input in assistant panel.
- Short spoken confirmations after assistant actions.

Required env vars:

```env
ELEVENLABS_API_KEY=
ELEVENLABS_VOICE_ID=
```

---

## Action Execution

Files:

- `components/dashboard/ActionCard.tsx`
- `components/dashboard/ActionExecutionDialog.tsx`
- `components/dashboard/ExecuteDayDialog.tsx`
- `app/dashboard/briefing/page.tsx`
- `app/api/actions/[actionId]/complete/route.ts`
- `app/api/actions/[actionId]/undo/route.ts`

Supported action types:

- Call lead
- Send listing
- Draft/send email
- Review transaction
- Schedule follow-up

The execution flow:

1. Agent selects or opens an action.
2. Dialog shows payload, context, recommended message/talking points, and confirmation.
3. Agent confirms.
4. Action is marked complete in local UI and DynamoDB when applicable.
5. Completed actions visually move out of the active queue.
6. Executed Tasks section can undo actions for demo reset.

Execute My Day:

- Reviews selected/pending action cards.
- Shows what the AI plans to do.
- Sends email drafts for email/listing/follow-up tasks.
- Converts call/SMS style actions into email-safe outreach for the hackathon demo.
- Marks completed actions and reflects state across related pages.

---

## CRM Calendar And Task Intelligence

Calendar:

- Builds event blocks from tasks, appointments, transactions, and Gmail-derived events.
- Detects conflicts and outside-availability blocks.
- Suggests open windows.
- Supports day, week, and month views.
- Uses current date and selected date helpers instead of static April demo dates.

Tasks:

- Manual Add New task flow.
- Task filters and counts.
- Task completion and undo state.
- Tasks show in calendar and dashboard when scheduled.
- Actions table acts as the source for task-like recommended work.

---

## UI And Product Polish

Implemented polish:

- Official Lofty wordmark in global header.
- Light/dark mode toggle.
- Onboarding tour.
- Confetti celebration for task completion.
- Sidebar CRM grouping with People, Calendar, and Tasks.
- AI Copilot sidebar group with Daily Briefing and Overview.
- Assistant panel inside the left sidebar instead of a detached chatbox.
- Search on People page.
- Today/Weekly overview toggle.
- Full dashboard widgets with "View all" pages.
- Completed/removed action states.
- Responsive, demo-friendly UI.

---

## Environment Variables

Production Vercel env vars:

```env
# OpenAI
OPENAI_API_KEY=
OPENAI_MODEL=gpt-4o-mini

# ElevenLabs
ELEVENLABS_API_KEY=
ELEVENLABS_VOICE_ID=

# AWS
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=

# DynamoDB
DDB_PEOPLE_TABLE=People
DDB_PROPERTIES_TABLE=Properties
DDB_EVENTS_TABLE=Events
DDB_ACTIONS_TABLE=Actions

# SES
SES_FROM_EMAIL=dheerajenna@gmail.com
SES_REPLY_TO_EMAIL=dheerajenna@gmail.com
SES_CONFIGURATION_SET=

# Google / Gmail
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REDIRECT_URI=https://globehack21-eta.vercel.app/api/google/callback
GOOGLE_REFRESH_TOKEN=
```

Notes:

- `SES_CONFIGURATION_SET` is optional.
- `GOOGLE_REDIRECT_URI` must match the Vercel callback URL registered in Google Cloud.
- Gmail OAuth should be granted by the agent inbox, not the customer inbox.
- SES sender/reply-to should match the inbox being tracked for replies.

---

## Demo Script

Recommended final demo path:

1. Open `/dashboard`.
2. Show AI briefing card and overview widgets.
3. Ask assistant: "Show me my top lead."
4. Ask: "Tell me about Madumita."
5. Show People page search and lead details.
6. Ask assistant to email Madumita.
7. Reply from the customer email with a reschedule/preference.
8. Trigger `/api/gmail/sync` or wait for polling.
9. Refresh dashboard and show updated task/calendar context.
10. Open Calendar and show day/week/month views plus conflict/free-window logic.
11. Open Daily Briefing and run Execute My Day.
12. Show executed task undo for repeatable demo state.

---

## Verification Commands

Local checks:

```bash
npm run lint
npx tsc --noEmit
npm run build
```

Production API checks:

```bash
curl https://globehack21-eta.vercel.app/api/app-data
curl -X POST https://globehack21-eta.vercel.app/api/gmail/sync
```

Healthy Gmail sync response example:

```json
{
  "ok": true,
  "skipped": false,
  "matched": 3,
  "duplicates": 3,
  "errors": []
}
```

---

## Current Limitations

- SMS and phone calls are intentionally manual/demo-safe. The app prepares or opens communication flows, but does not run production telephony.
- Gmail sync uses polling instead of Gmail push notifications.
- SES sandbox requires verified recipients unless production access is approved.
- The app is a hackathon prototype and does not include production auth or multi-agent tenancy.

---

## Final State

Lofty AI Copilot is now a working AI CRM prototype with:

- AI navigation and conversational context.
- Voice input/output.
- Real email sending.
- Gmail reply ingestion.
- DynamoDB-backed data.
- CRM People, Calendar, and Tasks pages.
- Action execution and task completion flows.
- A polished, deployable Vercel build.
