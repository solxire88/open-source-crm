# Open Source CRM

A self-hosted CRM for small sales teams: lead tables, a drag-and-drop pipeline, follow-up dates, per-table permissions, CSV import/export and analytics. Built with Next.js and Supabase.

![Pipeline view with leads grouped by stage](docs/images/pipeline.png)

<sub>All screenshots show made-up sample data.</sub>

**Contents:** [Features](#features) · [Screenshots](#screenshots) · [How it works](#how-it-works) · [Run it](#run-it) · [Deploy](#deploy-vercel--supabase) · [Using the CRM](#using-the-crm) · [Limitations](#current-limitations)

## Who it is for

- Small sales teams and agencies
- Founders running outbound and follow-up work
- Developers who want a CRM to customise, with Postgres Row Level Security underneath

## Features

- **Lead tables**, each with its own services list and permissions (none, read or edit per salesperson)
- **Five views per table:** Pipeline, New Leads, My Leads, Follow-ups Due, Calendar
- **Lead drawer:** stage, owner, follow-up date and window, contact, source, services, do-not-contact, lost reason and notes
- **Quick contact actions** (Instagram, WhatsApp, call or email, depending on the contact) that also record when the lead was last touched
- **CSV import** for anyone with edit access, **CSV export** for admins (full, calling, source report, services report)
- **Analytics:** follow-up health, leaderboard, source and service performance
- **Admin console:** users, tables, permissions, services, exports, branding
- Search with `Ctrl K`, favourite tables, light, dark and system themes

## Screenshots

| Follow-ups due | Lead drawer |
| --- | --- |
| ![Follow-ups Due tab with overdue and today markers](docs/images/followups.png) | ![Lead drawer with contact actions and editable fields](docs/images/lead-drawer.png) |
| **New leads** | **Calendar** |
| ![New Leads tab with claim buttons](docs/images/new-leads.png) | ![Calendar of follow-up dates](docs/images/calendar.png) |
| **Analytics** | **Permissions (admin)** |
| ![Analytics page with health cards, leaderboard and source chart](docs/images/analytics.png) | ![Permission matrix of users and tables](docs/images/permissions.png) |

## How it works

### Architecture

![Browser, Next.js route handlers and Supabase Auth, Postgres and Storage](docs/images/architecture.svg)

Data goes through the route handlers in `app/api`. They check the session, the role and the input, then query Supabase as the signed-in user, so Row Level Security applies as well. A few admin operations use the service role key, which stays on the server.

### Data model and permissions

![Tables in the database and what each role can do](docs/images/data-model.svg)

### Lead lifecycle

![Stages from New to Won or Lost](docs/images/lead-lifecycle.svg)

### Project layout

| Path | Contents |
| --- | --- |
| `app/` | Pages and API route handlers |
| `components/` | UI, including the pipeline, tabs, lead drawer and admin console |
| `lib/` | Client store, auth checks, validation, Supabase clients |
| `supabase/migrations/` | Schema, triggers, RLS policies, storage and analytics |
| `scripts/` | Seed, local reset and scrape-to-CRM scripts |
| `samples/` | Example CSV files |

## Run it

### You need

- Node.js 20.9 or newer and [pnpm](https://pnpm.io)
- The [Supabase CLI](https://supabase.com/docs/guides/cli), installed on your `PATH`
- A Supabase project, or Docker to run Supabase locally

### 1. Install

```bash
git clone https://github.com/solxire88/open-source-crm.git
cd open-source-crm
pnpm install
cp .env.example .env.local
```

### 2. Set up the database

**Hosted Supabase**

```bash
supabase login
supabase link --project-ref <your-project-ref>
pnpm db:push
```

**Local Supabase (needs Docker)**

```bash
pnpm db:reset:local   # starts the local stack, applies migrations
supabase status       # prints the local URL and keys
```

### 3. Fill in `.env.local`

| Variable | Value |
| --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | Project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | `anon` key |
| `SUPABASE_SERVICE_ROLE_KEY` | `service_role` key. Server only, never commit it |
| `SEED_ORG_NAME` | Name of your organisation |
| `SEED_ADMIN_EMAIL`, `SEED_ADMIN_PASSWORD` | Your first admin login |
| `SEED_DEFAULT_PASSWORD` | Password for the demo sales accounts |

### 4. Create the organisation and first admin

There is no sign-up screen, so this step is required on a new database.

```bash
pnpm seed
```

> [!WARNING]
> The seed also creates **six demo sales accounts** (`sales1@acme-crm.dev` to `sales6@acme-crm.dev`), three tables and sample leads. The example password `ChangeMe123!` is public, so set your own `SEED_ADMIN_PASSWORD` and `SEED_DEFAULT_PASSWORD` **before** seeding anything reachable from the internet. For real use, then remove the demo accounts' table permissions and ban them in the Supabase Auth dashboard.

### 5. Start

```bash
pnpm dev
```

Open `http://localhost:3000` and sign in with the admin email and password.

## Deploy (Vercel + Supabase)

1. Create a Supabase project, then apply the schema and seed it (steps 2 to 4 above).
2. Import the repository into Vercel. `vercel.json` already sets the install and build commands.
3. Add `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` and `SUPABASE_SERVICE_ROLE_KEY` to the Vercel project, then deploy.
4. In Supabase Auth URL settings, set the site URL to your Vercel address. Accounts are created by an admin, so you can turn public sign-ups off.

## Using the CRM

1. **Admin:** create tables, list their services, add users with a temporary password and grant them read or edit access.
2. **Get leads in:** add them one by one, import a CSV (see [`samples/`](samples/)) or use the scrape script.
3. **Claim** a lead in New Leads.
4. **Contact** it from the drawer, then update the stage and set the next follow-up. Moving to Contacted needs a contact and a date.
5. **Work** the Follow-ups Due tab each day.

Import notes: possible duplicates are reported but still imported, and rows marked Contacted without a contact and follow-up date are skipped.

### Scrape, import, track

`pnpm scrape:to-crm` reads a list of websites and prepares leads. It is a dry run unless you pass `--write`.

```bash
pnpm scrape:to-crm --input samples/scrape-urls.csv
```

See [`docs/scrape-to-crm.md`](docs/scrape-to-crm.md) for write mode and responsible scraping, and [`docs/scraper-quick-guide.pdf`](docs/scraper-quick-guide.pdf) for a short handout.

## Current limitations

- **Salespeople with edit access currently see their tables as read-only in the UI.** The permission rows are readable by admins only, so the app cannot tell them their access level.
- Disabling a user blocks them in the app. Also remove their table permissions and ban the account in Supabase Auth.
- Attachments, lead history and bulk actions have API routes or database support but no UI yet.
- There is no password-change screen.
- Website domains keep their `www.` prefix.

## Scripts

| Command | What it does |
| --- | --- |
| `pnpm dev` | Development server |
| `pnpm build`, `pnpm start` | Production build and server |
| `pnpm typecheck` | TypeScript check |
| `pnpm db:push` | Push migrations to the linked project |
| `pnpm db:reset:local` | Reset the local Supabase database |
| `pnpm seed` | Organisation, admin and demo data |
| `pnpm scrape:to-crm` | Scrape websites into leads |

## Roadmap ideas

- Better mobile pipeline drag and drop
- Saved analytics views by role
- Duplicate review during CSV import
- Activity notifications and reminders
- Audit event filtering

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md).

## License

MIT - see [`LICENSE`](LICENSE).
