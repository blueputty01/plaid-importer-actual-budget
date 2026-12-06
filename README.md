# Plaid Importer for Actual Budget

Self-hosted web app that pulls your bank transactions from
[Plaid](https://plaid.com/) into [Actual Budget](https://actualbudget.org/).

One Plaid pull per connection fans out to every budget that maps it, through a
local encrypted journal, so adding more budgets never costs more Plaid calls.

> **You bring your own Plaid credentials.** This app needs a Plaid `client_id` /
> `secret` with **production access** (Plaid's free tier is sandbox-only).
> Getting production access is between you and Plaid.
>
> **Serve it over HTTPS.** Plaid's OAuth banks require an HTTPS callback URL;
> without HTTPS only non-OAuth institutions can be linked. See [DEPLOY.md](DEPLOY.md).

## Features

- **At-a-glance overview**: transactions imported in the last 30 days (with
  7/60/90-day totals), the next scheduled sync, how many accounts are routed to
  a budget, your sync success rate, imports per day, imports by bank, and how
  fresh each bank's last sync is.
- **Health banners**: if a budget's last sync couldn't reach Actual, hit import
  errors, or a bank needs reconnecting, every page says so and links to the fix.
  Banners clear on their own after the next good sync.
- **Bank health**: each connection shows how recently it synced, how much of the
  sync limit it has used, which budgets each account feeds, and what each
  account imported in the last 30 days.
- **Routing view**: each profile shows bank account → Actual account rows and a
  meter of how many accounts it receives; changes save in place.
- **The week ahead**: the Schedules page lays out every sync your schedules will
  run in the next seven days.
- **Pending transactions**: set notes and categories on a pending transaction;
  they persist when it officially posts.
- **Multi-user**: built for a household. Family or roommates each get their own
  account, and per-profile Actual encryption keeps others out of your budget.
- **Multi-budget**: a "profile" points at one Actual budget; one bank account
  can feed several profiles at once.
- **Scheduled or on-demand**: pick which Plaid connections a schedule pulls and
  how often, give it a name, run as many schedules as you need, or sync on demand.
- **Per-connection sync limits**: cap how often a connection can be pulled in a
  window. Plaid bills per pull, so you get a lever for family/friends. (A
  connection is one institution, e.g. Wells Fargo, which may hold several accounts.)
- **Initial history depth**: choose how far back Plaid opens up transactions when
  a bank is first linked — 90 to 730 days, defaulting to Plaid's 90-day floor.
  Plaid fixes this at link time, so it applies to newly linked accounts only and
  won't backfill banks you've already connected.
- **Connection lifecycle**: when a connection errors because you changed your
  bank credentials, re-link it without losing your setup.
- **Manage accounts**: add or drop which accounts a connection shares without
  re-linking. Dropped accounts stop syncing but keep their mappings; re-added
  ones are reconciled so you don't get duplicates.
- **Sync history**: 30-day run summary, a 90-day imports chart, and every run
  with what each account imported and any failures.
- **Registration secret**: only people with the secret can register an account.
- **Admin controls**: the first account is admin and manages the registration
  secret, sync limits, initial history depth, and every profile.
- **Encryption**: Plaid tokens and profile secrets are encrypted at rest;
  transaction data is encrypted and short-lived.
- **Bilingual**: English and Spanish, switchable from the header.
- **Light and dark**: follows your system until you pick one.
- **Version on screen**: the running version shows next to the title in the top
  bar, so you always know which build you're on.
- **Unraid**: setup instructions in [DEPLOY.md](DEPLOY.md).

## Screenshots

Demo data throughout; regenerate with `./scripts/screenshots.sh`.

<img src="docs/screenshots/overview.png" alt="Overview: transactions imported in the last 30 days, next sync, metrics, imports per day and by bank" width="720" />
<img src="docs/screenshots/connections.png" alt="Connections: each bank with its freshness, sync-limit meter, and accounts" width="720" />
<img src="docs/screenshots/profiles.png" alt="Profiles: bank accounts routed to Actual accounts, with a coverage meter" width="720" />
<img src="docs/screenshots/schedules.png" alt="Schedules: the week ahead and each schedule" width="720" />
<img src="docs/screenshots/history.png" alt="History: 30-day summary, 90-day chart, and runs" width="720" />
<img src="docs/screenshots/settings.png" alt="Settings: registration secret, sync limit, initial history" width="720" />

## Set up

You need a Docker host, an Actual Budget server, and Plaid production credentials.

1. Copy `.env.example` to `.env` and fill it in: Plaid keys, your Actual server
   URL + password, and two generated secrets (commands are in the file).
2. Run the container (see [DEPLOY.md](DEPLOY.md)) behind an HTTPS reverse proxy.
3. Open the app and **register**; the first account becomes the admin.
4. **Link a bank** (Plaid), create a **profile** for your Actual budget, **map**
   each account to an Actual account, and click **Sync**, or set a schedule.

That's it. Migrations and first-run setup happen automatically on boot.

## Develop

The app is a Fastify server in [`src/`](src/) with a React + Vite frontend in
[`web/`](web/). The login and registration pages are server-rendered; the
signed-in application uses Vite modules during development.

### Prerequisites

- Node.js 22 or newer
- npm
- A Plaid account and credentials
- Docker, if you want to test the production container locally

The repository includes a VS Code development container. Opening the repository
in that container installs dependencies and exposes ports `8080` and `5173`.
Docker-in-Docker is available inside the dev container, but container image
publishing still depends on Docker/buildx credentials on the host.

### 1. Configure the environment

From the repository root:

```bash
cp .env.example .env
```

Set at least these values in `.env`:

```dotenv
APP_USER=admin
APP_PASSWORD=changeme
SESSION_SECRET=<openssl rand -hex 32>
TOKEN_ENCRYPTION_KEY=<openssl rand -base64 32>

PLAID_CLIENT_ID=<your Plaid client ID>
PLAID_SECRET=<your Plaid secret>
PLAID_ENV=sandbox
```

For sandbox development, `PLAID_ENV=sandbox` is sufficient for the normal app
and API setup. For end-to-end development with production institutions, use
production Plaid credentials and configure HTTPS. OAuth institutions require
`PLAID_REDIRECT_URI` to match an HTTPS callback in your Plaid dashboard.

Keep these development defaults unless you intentionally need to change them:

```dotenv
APP_URL=http://localhost:8080
APP_PORT=8080
APP_BIND=0.0.0.0
DATABASE_PATH=./data/plaid-importer.db
ACTUAL_CACHE_DIR=./data/actual-cache
```

Do not commit `.env`; it is excluded by `.gitignore`.

### 2. Install dependencies

```bash
npm install
```

Use `npm ci` instead if you want to recreate dependencies exactly from
`package-lock.json`.

### 3. Start development

Run the Fastify server and Vite together:

```bash
npm run dev
```

Open [http://localhost:8080](http://localhost:8080). The combined command starts:

- Fastify with watch mode on port `8080`
- Vite on port `5173`
- database migrations and first-user setup when the server starts

Press `Ctrl+C` to stop both processes. Open the Vite URL directly only when
debugging frontend assets; use port `8080` for the complete application.

To run the processes separately:

```bash
npm run dev:web     # Vite on :5173
npm run dev:server  # Fastify watch process on :8080
```

When running them separately, set `VITE_DEV_SERVER=http://localhost:5173` for
the server process.

### VS Code workflows

In VS Code, use **Run and Debug**:

- **Debug: dev server** starts Vite, then launches Fastify under the debugger
- **Debug: current test file** runs the test file open in the editor
- **Debug: migrations** applies migrations with `.env`

Or use the **Tasks** menu:

- **dev: all** starts both development processes
- **dev: server (watch)** starts Fastify only
- **dev: app (vite)** starts Vite only
- **test: all**, **test: current file**, **typecheck**, **migrate**, and **build**
  run the corresponding project checks

### 4. Create local data

The first server start runs SQL migrations and creates the admin account from
`APP_USER` and `APP_PASSWORD` if the users table is empty.

After signing in:

1. Link a bank through Plaid.
2. Create a profile pointing to an Actual server.
3. Map the linked accounts to Actual accounts.
4. Run an on-demand sync or create a schedule.

The SQLite database and Actual cache are stored under `./data/` by default.
Application data persists between restarts.

### Run checks

Use the targeted check that covers your change while developing:

```bash
npm test                         # Server and frontend tests
npm run typecheck                # Server and web TypeScript checks
npm run build                    # Production server and web build
npm run migrate                  # Apply database migrations explicitly
```

Before submitting a change, run the complete local validation:

```bash
npm test && npm run typecheck && npm run build
```

### Test the container

Build and run the production image locally:

```bash
npm run docker:build
npm run docker:run
```

`docker:run` publishes the app on port `8080`, loads `.env`, and mounts
`./data` at `/app/data`. Open [http://localhost:8080](http://localhost:8080).
Stop and restart it to verify migrations and persistent storage behavior.

### Compose local development stack

Use Compose when you want the app plus Tailscale running together locally:

```bash
docker compose up --build
```

This repository now uses split Compose files:

- [`docker-compose.yml`](docker-compose.yml): base services (app + mandatory Tailscale).
- [`docker-compose.override.yml`](docker-compose.override.yml): development watch behavior.

`docker compose` loads both files automatically, so source changes trigger image
rebuilds during local development.

Production deployment details, HTTPS, reverse proxies, and container-host
configuration are in [DEPLOY.md](DEPLOY.md).

### Common development locations

| Area | Location |
| --- | --- |
| Fastify entry point | [`src/server.ts`](src/server.ts) |
| Server configuration | [`src/config.ts`](src/config.ts) |
| Database migrations | [`src/db/migrations/`](src/db/migrations/) |
| API routes | [`src/routes/`](src/routes/) |
| React application | [`web/src/`](web/src/) |
| Server-rendered views | [`src/views/`](src/views/) |
| Static assets | [`public/`](public/) |

Add or update tests alongside the code under `src/**/*.test.ts` or
`web/src/**/*.test.ts`. Database-specific tests should use a temporary database
and run migrations rather than using `./data/plaid-importer.db`.

### Key settings (`.env`)

| Variable                                       | What it does                                                                                                                                                         |
| ---------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `APP_URL`                                      | Public HTTPS URL of the app (also the base of the Plaid OAuth redirect).                                                                                             |
| `PLAID_CLIENT_ID`, `PLAID_SECRET`, `PLAID_ENV` | Your Plaid credentials. Set `PLAID_ENV=production`.                                                                                                                  |
| `ACTUAL_SERVER_URL`, `ACTUAL_SERVER_PASSWORD`  | Optional. Defaults the new profile form uses if you don't enter them (URL pre-filled; blank password falls back to this). Budgets are chosen per profile in the app. |
| `APP_USER`, `APP_PASSWORD`                     | Seed the first admin account.                                                                                                                                        |
| `SESSION_SECRET`                               | Signs login cookies (`openssl rand -hex 32`).                                                                                                                        |
| `TOKEN_ENCRYPTION_KEY`                         | Encrypts Plaid tokens and profile secrets at rest (`openssl rand -base64 32`). Keep it stable; rotating it makes stored secrets unreadable.                          |

`APP_USER`/`APP_PASSWORD` are **seed-only**: on first boot they create your admin
account, then they're ignored. The `ACTUAL_*` values are optional defaults for
the New-profile form. Manage logins and budgets (profiles) in the app. Full list
with defaults is in [`.env.example`](.env.example).

## Credits

Styling and inspiration: [Immich Insights](https://github.com/laurinml/Immich-Insights)
by laurinml (MIT), by way of media-insights. Icons are [Feather](https://feathericons.com/)
(MIT); fonts are OFL. Notices: [THIRD_PARTY_NOTICES.txt](public/THIRD_PARTY_NOTICES.txt).

## License

[AGPL-3.0](LICENSE). If you run a modified version as a network service, you
must offer its source to users.
