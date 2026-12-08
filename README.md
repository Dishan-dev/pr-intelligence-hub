# CS PR Hub — PR Intelligence Hub

An internal workspace that helps a PR team find, evaluate, plan and track external representation opportunities. It was built for the Public Relations team of **AIESEC in University of Moratuwa**.

PR teams usually track conferences, youth forums, media slots, stalls and partnership openings in scattered chats and spreadsheets. CS PR Hub keeps them in one pipeline, from the first time someone spots an opportunity to the record of what happened after the team attended.

```
Discover → Save → Evaluate → Prioritize → Assign → Track → Attend → Record outcome
```

## Features

- **Dashboard**: upcoming events, high-priority and critical opportunities, approaching deadlines, and confirmed representations in one view.
- **Discoveries inbox**: every opportunity found by AI or sent in by a member arrives here as *Needs review*. A reviewer approves it, rejects it or assigns an owner. Approved items move into the main opportunity pipeline. Nothing is approved automatically.
- **AI-assisted weekly research**: a scheduled job uses the OpenAI Responses API with web search to look for public Sri Lankan opportunities such as youth forums, SDG events, media slots and stalls. It removes duplicates and files each result in the inbox along with its source evidence. The research only gathers and prepares records. It never contacts an organisation or submits an application.
- **WhatsApp intake**: members forward an opportunity to a WhatsApp Business number, as text or a flyer image. The app pulls out the event details and adds them to the inbox. Admins get a dashboard of submissions per member. (MVP, test number only. See [`docs/WHATSAPP_INTAKE_SETUP.md`](pr-intelligence-hub/docs/WHATSAPP_INTAKE_SETUP.md).)
- **Opportunity scoring**: each opportunity is scored from 0 to 100 on five dimensions. The overall score and priority are calculated automatically.

  | Dimension | Weight |
  |---|---|
  | AIESEC relevance | 30% |
  | Visibility potential | 25% |
  | Networking value | 20% |
  | Stakeholder value | 15% |
  | Feasibility | 10% |

  Priority bands: Low (0–39), Medium (40–59), High (60–79), Critical (80–100).
- **Submit opportunity**: a form for adding an opportunity by hand.
- **PR calendar**: a calendar of events and deadlines, with optional Google Chat reminders.
- **Team planner**: a task board for the Internal PR, External PR and Campaigns teams. Tasks are grouped by PR criteria (strategic alliances, press releases, external representations, university relations, PR campaigns) and move through Backlog → Assigned → In progress → Awaiting response → Completed.
- **Clubs & societies / Media opportunities**: searchable directories of outreach leads outside the university.
- **Templates library**: ready-made outreach messages that members send themselves.
- **CSV export** of discoveries.

## Tech stack

- [Next.js](https://nextjs.org) (App Router) and TypeScript
- [Supabase](https://supabase.com) for auth and Postgres, with SQL migrations in `supabase/migrations`
- Tailwind CSS and [shadcn/ui](https://ui.shadcn.com)
- OpenAI API for research, text extraction and flyer image extraction
- Meta WhatsApp Business Platform webhooks
- Vercel for hosting and cron jobs

## Project structure

The app lives in the [`pr-intelligence-hub/`](pr-intelligence-hub) folder.

```
pr-intelligence-hub/
├── app/
│   ├── (application)/    # dashboard, discoveries, team-planner, pr-calendar, templates, …
│   ├── api/              # weekly research cron, WhatsApp webhook, notifications, CSV export
│   └── auth/             # login, sign-up, password reset
├── components/           # UI components (tables, forms, calendar, sidebar)
├── lib/
│   ├── domain/           # opportunity model and scoring logic
│   ├── research/         # AI research service, duplicate detection
│   ├── whatsapp/         # webhook verification, text and image extraction
│   ├── pr-planner/       # team planner domain
│   └── supabase/         # Supabase clients
├── supabase/migrations/  # database schema
├── docs/                 # research bot spec and WhatsApp setup/operations guides
└── PROJECT.md            # product spec
```

## Getting started

### Prerequisites

- Node.js 20 or later
- A Supabase project, or the Supabase CLI for local development
- An OpenAI API key, for the research and WhatsApp features

### Setup

```bash
git clone https://github.com/Dishan-dev/pr-intelligence-hub.git
cd pr-intelligence-hub/pr-intelligence-hub
npm install
```

Create `.env.local`:

```bash
# Supabase (required)
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=
SUPABASE_SECRET_KEY=            # server-side only, never expose to the client

# App
NEXT_PUBLIC_APP_URL=http://localhost:3000

# AI research
OPENAI_API_KEY=
OPENAI_RESEARCH_MODEL=          # optional
CRON_SECRET=                    # protects the cron endpoints

# Notifications (optional)
GOOGLE_CHAT_WEBHOOK_URL=

# WhatsApp intake (optional)
WHATSAPP_VERIFY_TOKEN=
WHATSAPP_ACCESS_TOKEN=
META_APP_SECRET=
META_GRAPH_VERSION=v23.0
OPENAI_WHATSAPP_MODEL=
OPENAI_WHATSAPP_VISION_MODEL=
WHATSAPP_INTAKE_ADMIN_EMAILS=   # comma-separated list of admin login emails
```

Apply the database migrations:

```bash
npx supabase link --project-ref <your-project-ref>
npx supabase db push
```

Run the app:

```bash
npm run dev
```

Then open [http://localhost:3000](http://localhost:3000).

### Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the dev server |
| `npm run build` | Build for production |
| `npm run start` | Run the production build |
| `npm run lint` | Run ESLint |
| `npm test` | Run unit tests for scoring, forms, duplicate detection, WhatsApp verification and the planner |

## Deployment

The app is designed for Vercel. `vercel.json` schedules the AI research job (`/api/internal/research/weekly`) for **Mondays and Fridays at 06:00 UTC**. Set every environment variable above in your Vercel project, including `CRON_SECRET`.

## Safety principles

- AI-found and WhatsApp-submitted opportunities always need a human to review them.
- The app never contacts organisations, submits applications or publishes content on the team's behalf.
- Service-role keys, phone numbers and message contents stay on the server.

## Documentation

- [`PROJECT.md`](pr-intelligence-hub/PROJECT.md): product spec and data model
- [`docs/OPPORTUNITY_BOT_SPEC.md`](pr-intelligence-hub/docs/OPPORTUNITY_BOT_SPEC.md): weekly research design
- [`docs/WHATSAPP_INTAKE_SETUP.md`](pr-intelligence-hub/docs/WHATSAPP_INTAKE_SETUP.md): WhatsApp setup
- [`docs/WHATSAPP_MEMBER_OPERATIONS.md`](pr-intelligence-hub/docs/WHATSAPP_MEMBER_OPERATIONS.md): guide for members

## Author

Built by [Dishan Bashitha](https://dishan.me/), Vice President of Public Relations & Information Management at AIESEC in University of Moratuwa.
