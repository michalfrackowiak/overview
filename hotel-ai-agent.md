# Hotel AI Agent

A bilingual hotel reception agent for browser chat and voice reservations. Django manages rooms, prices, availability, clients, and bookings. A new database starts with a 2-person room at 120 PLN per night and a 6-person room at 200 PLN per night.

## Run the Docker stack

Start Docker Desktop or Docker Engine with Compose. On a fresh checkout, copy `.env.example` to `.env` and set the following values in the private copy.

- Generate distinct random values for `DJANGO_SECRET_KEY` and `BOOKING_API_TOKEN`. Compose gives the same booking token to Django and the agent.
- Set `DJANGO_SUPERUSER_USERNAME` and `DJANGO_SUPERUSER_PASSWORD` together to create an administrator on first startup. Restarting the stack preserves the existing account and password.

```sh
docker compose up --build --detach --wait
```

- Open the Django [administration panel](http://127.0.0.1:8000/admin/) to add or edit rooms, capacity, prices, and calendar IDs. The **Voice agent configuration** controls the hotel name, default language, English and Polish greetings, voice availability, and model selection. Reload the guest page to pick up configuration changes.
- Open the [guest booking page](http://127.0.0.1:3000), choose **English** or **Polski**, and type a message or start a voice call. Give arrival and departure dates, the guest count, and a name. Review the quote and say **Yes** or **Tak**, or use the confirmation button. A booking reference appears after Django saves the reservation.

Both services publish to loopback. `HOTEL_ADMIN_PORT` and `HOTEL_WEB_PORT` override their host ports. The `booking-data` Docker volume holds rooms, prices, clients, bookings, and admin accounts in SQLite.

Stop both services when finished:

```sh
docker compose stop
```

Start them again and wait for their health checks:

```sh
docker compose up --detach --wait
```

Stopping and starting preserves the database and confirmed bookings. Unfinished conversations are held in memory and end when the agent stops. `docker compose down` also preserves the database volume; adding `--volumes` removes it.

Inspect service status and recent logs:

```sh
docker compose ps --all
docker compose logs --tail=100 agent django
```

Use a browser with Web Speech support, such as desktop Chrome, for a call. Allow microphone access and make sure the browser has a voice for the chosen language. Browser speech may use a remote speech service. For voice on a hosted copy, use HTTPS. If voice is unavailable, continue in the same conversation by typing.

## Connect room calendars

1. Enable the Google Calendar API for a Google Cloud project and obtain service account credentials. Save its key at `secrets/google-calendar.json`. The directory is ignored by Git and mounted read-only into Django. [Google service account setup](https://developers.google.com/identity/protocols/oauth2/service-account)
2. In Google Calendar, create a dedicated calendar for each room you want to link. Share each calendar with the service account email using **Make changes to events**. Copy its **Calendar ID** from **Integrate calendar**. [Google Calendar sharing](https://developers.google.com/workspace/calendar/api/concepts/sharing)
3. Paste the ID into the corresponding room in Django admin. Use Europe/Warsaw for the calendar time zone. An empty ID keeps the room on SQLite availability alone.

Django checks Calendar busy periods and its stored reservations when offering a linked room. Checkout is the end of the stay, so another guest can arrive that day. Confirmed stays create private all-day **Hotel reservation** blocks. Guest names and booking references stay in Django. During a calendar outage, Django withholds linked rooms whose availability it cannot verify. If event publishing fails after a booking is saved, retry pending events with `docker compose exec django python manage.py sync_calendars`.

## Run the standalone demo

With Node.js 24 installed, run `npm ci` and `npm start` from the repository root with `BOOKING_API_URL` unset. This mode uses sample availability and its own `data/reservations.sqlite` database. The Docker stack starts with a separate Django database.

## Development environment

Install Node.js 24, npm, Git, and GitHub CLI. Run these commands from the repository root.

```sh
npm ci
npm run browser:install
npm test
npm run test:e2e
```

With Python 3.13 in a virtual environment, run `python -m pip install -r django_server/requirements.txt`, then run `python manage.py test` from `django_server`. CI also starts the Compose stack and checks admin sign-in and a reservation across both containers.

| Path | Purpose |
| --- | --- |
| `.agents/skills/` | Pinned review and test-driven development skills from [Agent Skills 0.6.15](https://github.com/addyosmani/agent-skills/releases/tag/0.6.15). |
| `.codex/config.toml` | Project-scoped [Playwright MCP](https://github.com/microsoft/playwright-mcp) for exploratory browser checks. Codex loads the configuration when you trust the project. |
| `.github/workflows/verify.yml` | GitHub Actions verification for pull requests and `main`. |
| `django_server/` | Django project, SQLite migrations, admin, booking API, and Google Calendar connector. |
| `compose.yaml` | Local Django and agent containers with persistent booking storage. |
| `AGENTS.md` | Milestone workflow and independent verification instructions. |
| `ROADMAP.md` | Alpha and later milestones with completion checkboxes. |
| `docs/progress.md` | Decisions, verification, and the next task for future sessions. |

Playwright MCP uses a temporary browser profile. Use `npm run browser:mcp` to start the same server from the repository root for another MCP client. The Playwright suite runs Chromium against the real booking API with in-memory SQLite and uses test doubles for browser speech. A live microphone and playback check in both languages depends on the browser and device.

On 2026-11-16, the user confirmed live English and Polish playback and visible speech transcription on the Windows demo computer. The [progress log](docs/progress.md) records the manual check and remaining Google Calendar setup.

The versioned progress log provides project memory across machines and sessions. [Claude-Mem](https://github.com/thedotmack/claude-mem/blob/main/docs/public/platform-integration.mdx) is an optional personal tool. Its automatic capture uses user-level hooks and an observer provider configured on the developer's machine.

## Booking APIs

The Django endpoints require `Authorization: Bearer <BOOKING_API_TOKEN>`. The Node server supplies this header. The browser uses the conversation API below.

| Endpoint | Purpose |
| --- | --- |
| `GET /api/v1/config/` | Read agent settings and active rooms. |
| `GET /api/v1/availability/` | Find available rooms with `arrival`, `departure`, `guests`, and optional `kind` (`double` or `family`). Dates use `YYYY-MM-DD`. |
| `POST /api/v1/bookings/` | Commit a quote with `sessionId`, `language`, `guestName`, `arrival`, `departure`, `guests`, `roomId`, and `nightlyRate`. The session ID makes confirmation retries idempotent. |
| `GET /api/v1/bookings/<sessionId>/` | Recover a committed booking and reference. |

Django rechecks availability and price at confirmation. A conflicting booking or price change requires a fresh quote and explicit confirmation.

Send `POST /api/conversation` with `{ "language": "en" }` or `{ "language": "pl" }` to start. Each subsequent turn supplies the language, the returned `sessionId`, a new UUID `turnId`, and the guest's `message`. Reuse the same `turnId` when retrying a turn.

The agent returns the next prompt and, when ready, a quote. Unfinished conversations stay in server memory. To connect a standalone Node process to Django, set `BOOKING_API_URL` and `BOOKING_API_TOKEN`. `BOOKING_DB_PATH` applies to the standalone demo database, and `HOST` and `PORT` override the Node listen address.

## Model providers

The default `guided` mode runs the English and Polish booking flow without a model or API key. Set the server credentials and endpoint in `.env`. In Docker, you can choose the provider and model in **Voice agent configuration**. The **Environment** setting uses the server defaults below. Apply environment changes with `docker compose up --detach` or restart `npm start` in standalone mode.

| `HOTEL_PROVIDER` | Configuration |
| --- | --- |
| `guided` | No other model settings required. |
| `openai-compatible` | Set `HOTEL_MODEL` and `HOTEL_MODEL_API_KEY`. Set `HOTEL_MODEL_BASE_URL` to your provider's Chat Completions base URL, such as `https://api.openai.com/v1`. The endpoint must support JSON mode. |
| `ollama` | Start [Ollama](https://docs.ollama.com/quickstart), run `ollama pull qwen3:4b`, then set `HOTEL_MODEL=qwen3:4b`. For a smaller download, use `qwen3:0.6b` in both places. Use `http://host.docker.internal:11434` for a host Ollama instance reachable from Docker or `http://127.0.0.1:11434` for standalone mode. |

Models help interpret dates, guest counts, and room requests. The app validates these fields, calculates the quote, and requires explicit confirmation. If a model request fails, the guest can continue through the guided prompts. `HOTEL_MODEL_TIMEOUT_MS` defaults to 8,000 ms for hosted providers and 25,000 ms for Ollama.

Keep hosted API keys in `.env` or the server environment. Hosted mode sends the latest scheduling message and draft scheduling fields to the chosen endpoint. The message can include details the guest volunteers. Name and confirmation turns and stored guest names and reservation references stay in the app.

## Project status

The browser alpha is implemented: English and Polish chat and voice reservations, Django room and price administration, persistent bookings, and selectable model providers. Live browser playback and transcription have been confirmed in both languages on the Windows demo computer.

The optional [Twilio phone connector](docs/telephony.md) is implemented and has passed automated signed-call simulations against Django. Live telephone access is not configured. It requires provider credentials, a dedicated number, a public HTTPS endpoint, and English and Polish inbound-call acceptance checks.

The Google Calendar connector is implemented and tested with fixtures. Live room calendar setup and verification remain deferred at the user's request; rooms without a Calendar ID use SQLite availability.

See the [roadmap](ROADMAP.md) for milestone status and the [progress log](docs/progress.md) for the current handoff.

## Technology Stack

- **Language:** JavaScript (ES modules, Node.js >= 24) + Python (Django backend in `django_server/`)
- **Agent runtime:** plain Node with `node --test`, Playwright (E2E tests + Playwright MCP for browser automation)
- **Backend:** Django app (bookings, hotel_backend) served via Docker
- **Infra:** Docker / compose.yaml, Dockerfile, custom scripts
