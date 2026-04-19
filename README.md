# Lofty AI Copilot

GlobalHack 2026 hackathon prototype for an AI-first real estate agent workspace.

Lofty AI Copilot turns CRM data, email replies, appointments, actions, and transactions into a guided operating system for real estate agents. Instead of manually checking leads, calendars, tasks, and inboxes, the agent can ask the copilot what matters, act from the dashboard, and let the system update CRM context from real replies.

## Repository

GitHub repository:

```text
https://github.com/Madumita24/globehack21
```

Deployed demo:

```text
https://globehack21-eta.vercel.app/dashboard
```

## The Problem

Real estate agents lose time and deals because customer intent is scattered across too many places:

- CRM lead records
- Property/listing activity
- Transaction deadlines
- Appointment calendars
- Email replies
- Manual follow-up tasks
- Call, SMS, and email workflows

The bottleneck is not a lack of data. It is that agents have to manually inspect that data, decide what matters, write outreach, update tasks, and remember new customer preferences. Urgent opportunities can be missed when a lead replies, reschedules, revisits a listing, or reaches a transaction deadline.

## The Solution

Lofty AI Copilot is an AI assistant layer on top of a CRM-style real estate workspace.

It:

- Prioritizes the agent's day from leads, actions, events, and transactions.
- Lets the agent ask natural language questions like "show me my top lead" or "tell me about Madumita."
- Navigates to the correct page and highlights relevant context.
- Sends real email through AWS SES.
- Polls Gmail replies, extracts intent and details with AI, and updates DynamoDB.
- Places tasks and appointments on a calendar with conflict/free-window awareness.
- Keeps dashboard, people, tasks, calendar, and briefing views synchronized.

The result is a CRM that does not just store information. It guides the agent toward the next best action and learns from customer replies.

## Technical Architecture

```text
Next.js App Router UI
  |
  |-- /api/app-data -----------------> AWS DynamoDB
  |                                    People / Properties / Events / Actions
  |
  |-- /api/assistant ----------------> OpenAI
  |                                    intent routing, contextual responses,
  |                                    email commands, lead summaries
  |
  |-- /api/email/send ---------------> AWS SES
  |                                    real outbound lead email
  |
  |-- /api/gmail/sync ---------------> Gmail API + OpenAI + DynamoDB
  |                                    reply polling, extraction, CRM updates
  |
  |-- /api/tts ----------------------> ElevenLabs
                                       spoken briefings and assistant replies
```

## Tech Stack

| Area | Technology |
| --- | --- |
| Frontend | Next.js 16 App Router, React 19, TypeScript |
| Styling | Tailwind CSS 4, shadcn/ui-style primitives |
| Icons | Lucide React |
| AI | OpenAI API |
| Voice | ElevenLabs TTS, browser SpeechRecognition fallback |
| Database | AWS DynamoDB |
| Email | AWS SES |
| Reply ingestion | Gmail API polling sync |
| Hosting | Vercel |

## Key Features

### AI-First Dashboard

- Daily briefing card with spoken summary.
- Today/Weekly overview toggle.
- KPI cards for leads, high-interest contacts, transaction deadlines, and back-on-market listings.
- To-do area synced with recommended actions and tasks.
- Widgets for opportunities, transactions, appointments, and CRM data.

### Context-Aware Assistant

- Chat and voice input.
- Assistant panel inside the left sidebar.
- Navigates to dashboard, people, calendar, tasks, transactions, and briefing pages.
- Answers lead-specific questions using current CRM data, latest replies, appointments, preferences, and next actions.
- Sends email commands through SES.

Example prompts:

```text
Show me my top lead
Tell me about Madumita
What should I do first?
Open urgent tasks
Take me to my hottest listing match
Email Madumita saying Hi Madumita, are you available today?
```

### CRM People Page

- DynamoDB-backed lead list.
- Search by lead name, email, and source.
- Lead score, stage, budget, last contact, and next best move.
- Assistant can answer profile and appointment questions about a specific lead.

### Calendar Intelligence

- Day, week, and month calendar views.
- Current-date based navigation.
- AI-added tasks and appointments.
- Conflict detection.
- Suggested free windows.
- Gmail-derived appointments and reschedules.

### Tasks

- CRM task page with All, Scheduled, Today, This Week, This Month, Overdue, and Finished filters.
- Manual Add New task flow.
- Tasks are written to the Actions table and reflected across dashboard/calendar where relevant.
- Mark done and undo support.

### Daily Briefing And Action Execution

- AI-ranked recommended actions.
- Selectable action cards.
- Mark done, remove, and restore/undo flows.
- Action execution dialogs for call, email, listing, transaction review, and follow-up actions.
- "Execute My Day" batch flow that prepares/sends email-safe outreach for selected work.

### Email Reply Automation

End-to-end loop:

1. Agent or assistant sends an email through AWS SES.
2. Lead replies to the agent Gmail inbox.
3. Gmail sync polls recent replies.
4. OpenAI extracts useful details such as reschedules, appointments, preferences, and next steps.
5. DynamoDB is updated.
6. Dashboard, calendar, tasks, briefing, and people pages show the new context.

## AWS Architecture Evidence

### DynamoDB Tables

| Table | Purpose |
| --- | --- |
| `People` | Leads, contact info, lead scores, preferences, latest reply context |
| `Properties` | Listings, property matches, prices, market status |
| `Events` | Appointments, deadlines, Gmail-derived calendar events |
| `Actions` | Recommended actions, manual tasks, completion state, follow-ups |

### AWS SES

Used for real outbound lead emails.

Relevant files:

- `lib/email/ses.ts`
- `app/api/email/send/route.ts`
- `lib/actions/action-email.ts`

### DynamoDB Integration

Relevant files:

- `lib/data/dynamodb.ts`
- `lib/data/app-data.ts`
- `app/api/app-data/route.ts`
- `app/api/tasks/route.ts`
- `app/api/actions/[actionId]/complete/route.ts`
- `app/api/actions/[actionId]/undo/route.ts`

## AI Logic Evidence

Relevant files:

- `lib/ai/assistant.ts`
- `app/api/assistant/route.ts`
- `lib/gmail/reply-sync.ts`
- `types/assistant.ts`

AI is used for:

- Intent classification and routing.
- Context-aware assistant responses.
- Lead-specific summarization.
- Action explanation.
- Email command handling.
- Gmail reply extraction into structured CRM updates.

## API Routes

| Route | Method | Purpose |
| --- | --- | --- |
| `/api/app-data` | GET | Load normalized app data from DynamoDB |
| `/api/assistant` | POST | Generate assistant decision/response through OpenAI |
| `/api/email/send` | POST | Send lead email through AWS SES |
| `/api/gmail/sync` | POST | Poll Gmail replies and update CRM data |
| `/api/google/auth` | GET | Start Gmail OAuth |
| `/api/google/callback` | GET | Exchange Google code and display refresh token |
| `/api/tts` | POST | Generate ElevenLabs speech audio |
| `/api/tasks` | POST | Create manual CRM task/action |
| `/api/actions/[actionId]/complete` | POST | Mark action complete |
| `/api/actions/[actionId]/undo` | POST | Restore completed action |

## Project Structure

```text
app/
  api/                     API routes for AI, Gmail, SES, DynamoDB, TTS
  dashboard/               Overview and daily briefing pages
  people/                  CRM people/leads page
  calendar/                Day/week/month calendar page
  tasks/                   CRM tasks page
  transactions/            Transaction tracker

components/
  assistant/               Sidebar assistant UI
  dashboard/               Briefing/action execution/dashboard components
  data/                    AppDataProvider
  layout/                  Global nav, sidebar, shell, header
  onboarding/              Onboarding tour
  ui/                      UI primitives

lib/
  ai/                      OpenAI assistant orchestration
  data/                    DynamoDB + mock fallback data layer
  email/                   AWS SES email sending
  gmail/                   Gmail OAuth, polling, reply sync
  actions/                 Action email helpers
  scoring.ts               Lead/action scoring logic
```

## Environment Variables

Create `.env.local` for local development and add the same values in Vercel Project Settings.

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
SES_FROM_EMAIL=
SES_REPLY_TO_EMAIL=
SES_CONFIGURATION_SET=

# Google / Gmail
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REDIRECT_URI=
GOOGLE_REFRESH_TOKEN=
```

Important:

- Do not commit `.env.local`.
- `GOOGLE_REDIRECT_URI` must match the deployed callback URL registered in Google Cloud.
- Gmail OAuth should be authorized by the agent inbox that receives replies.
- SES sender identity must be verified in AWS SES.
- SES sandbox requires verified recipient emails unless production access is approved.

## Local Development

Install dependencies:

```bash
npm install
```

Run the app:

```bash
npm run dev
```

Open:

```text
http://localhost:3000
```

Run checks:

```bash
npm run lint
npx tsc --noEmit
npm run build
```

## Production Checks

Check app data:

```bash
curl https://globehack21-eta.vercel.app/api/app-data
```

Trigger Gmail sync:

```bash
curl -X POST https://globehack21-eta.vercel.app/api/gmail/sync
```

Healthy sync response example:

```json
{
  "ok": true,
  "skipped": false,
  "matched": 3,
  "duplicates": 3,
  "errors": []
}
```

## Demo Flow

1. Open `/dashboard`.
2. Show the AI briefing and overview widgets.
3. Ask the assistant: "Show me my top lead."
4. Ask: "Tell me about Madumita."
5. Use People search to find a lead.
6. Ask assistant to email the lead.
7. Reply from the customer Gmail with a reschedule or preference.
8. Trigger Gmail sync.
9. Refresh dashboard/calendar/tasks to show updated context.
10. Open Daily Briefing and run Execute My Day.
11. Use executed task undo for repeatable demos.

## Current Limitations

- SMS and calls are intentionally manual/demo-safe.
- Gmail sync uses polling instead of Gmail push notifications.
- The prototype does not include production auth or multi-agent tenancy.
- SES sandbox restrictions apply until production SES access is approved.

## Additional Documentation

See:

```text
PROJECT_OVERVIEW.md
```

for a deeper feature-by-feature summary of the final prototype.
