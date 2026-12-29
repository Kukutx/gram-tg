# grammY Telegram Support Bot

**English** · [简体中文](README.zh-CN.md)

TypeScript / Node.js 24 / grammY / Fastify / PostgreSQL / Prisma. Users submit questions in a private chat (text or attachments), support agents reply from their private chat or a support group, and both sides can exchange any number of messages. Every outgoing message goes through a PostgreSQL outbox, so it can be retried and traced.

Running it takes only **PostgreSQL + the Bot process + the Worker process**. Redis is optional and only used to share rate limits between multiple instances.

## Features

- Users: submit with `/feedback` (or just send a message with `INTAKE_MODE=direct`), with images, files, voice messages, video and more; a message sent without a command gets a "Send to support" button that submits it in one tap; while a ticket is being handled, send a message or reply to the agent's message to add to it; check progress with `/my_feedbacks` and `/ticket <number>`; Chinese and English; data export and deletion with a one-time confirmation.
- Support agents: several admins (`ADMIN_IDS`) or one support group (`ADMIN_CHAT_ID`), where the group can use one topic per ticket (`ADMIN_USE_TOPICS`). Replying to a notification, or typing in the ticket's topic, replies to the user; the buttons on a notification follow the ticket status (take / resolved / close / reopen).
- Admin commands: `/tickets` (paged, with filters), `/ticket`, `/search`, `/reply`, `/assign`, `/resolve`, `/close`, `/reopen`, `/set_status`, `/ban`, `/unban`, `/deliveries`, `/delivery`, `/stats`, `/status`. Tickets have short numbers such as `#12`, which can be omitted inside a topic or when replying to a notification.
- Reliability: command receipts and per-user serialization prevent replays; the outbox keeps order within a chat and sends to different chats in parallel, is woken at once by `LISTEN/NOTIFY`, retries with exponential backoff, and parks permanent failures for manual handling.
- Observability: logs and Sentry contain no message bodies or credentials; `/live`, `/ready`, the protected `/ops/health` and Prometheus `/metrics`. Admins are alerted directly in Telegram when sending is stuck, a backlog builds up, a delivery fails or the Worker stops.
- Maintenance-free deployment: servers set up with the one-command scripts update themselves daily (with automatic rollback and a notification on failure), back up and upload automatically, and install security updates automatically.

An outgoing message can still be sent twice if the process crashes after Telegram has accepted it but before the database has recorded it. This is a limit of the Telegram API.

## Running locally

Install Node.js 24, pnpm 10.21.0 and Docker, and create a test bot with BotFather.

```bash
cp .env.example .env
# Fill in BOT_TOKEN and DATABASE_URL; put your own Telegram ID in ADMIN_IDS (send /id to the bot to get it)
docker compose up -d postgres
pnpm install --frozen-lockfile
pnpm db:generate
pnpm db:deploy
pnpm dev
# Second terminal: the Worker does all message sending, retention cleanup and heartbeats
pnpm dev:worker
pnpm doctor   # Self-check: database, migrations, Telegram, support group permissions
```

Send `/help` to see the commands. Production and test must use different bot tokens; local polling deletes the webhook of the current token.

### Using a support group

1. Create a supergroup, add the bot and make it an admin (topic mode also needs "Topics" enabled in the group and the "Manage topics" permission for the bot).
2. Send `/id` in the group to get the group ID (a negative number) and put it in `ADMIN_CHAT_ID`; set `ADMIN_USE_TOPICS=true` if you want topics.
3. Every member of the group can handle tickets, so only add agents you trust. Run `pnpm commands:sync` to show the admin command menu in the group.

## Verification

```bash
pnpm release:verify
pnpm audit --audit-level moderate
docker build -t grammy-bot:staging .
```

Integration tests must point to an isolated, migrated test database; `pnpm test:integration` fails immediately if the configuration is missing.

```bash
DATABASE_URL=postgresql://.../grammy_test pnpm db:deploy
TEST_DATABASE_URL=postgresql://.../grammy_test pnpm test:integration
```

## Deployment

Production runs two processes, Bot and Worker, and migrations run separately. The Worker sends every message and must be running all the time.

- **Completely free cloud server**: run `bash <(curl -fsSL https://raw.githubusercontent.com/Kukutx/gram-tg/develop/deploy/oracle-free.sh)` in Oracle Cloud Shell. See [One-command deployment on an Oracle Always Free server](docs/DEPLOY.md#oracle-永久免费服务器一键部署) (Chinese).
- **Google Cloud free server** (about 3.6 USD per month for the public IP): open [Cloud Shell](https://shell.cloud.google.com), run `bash <(curl -fsSL https://raw.githubusercontent.com/Kukutx/gram-tg/develop/deploy/gcp-free.sh)` and paste the token when asked. See [One-command deployment on a free GCP server](docs/DEPLOY.md#gcp-免费服务器一键部署).
- **Any server**: fill in `.env`, then run `bash deploy/up.sh`. This builds, migrates, starts and self-checks; it uses polling mode by default, so no domain is needed. See the [deployment guide](docs/DEPLOY.md), which also covers webhook + automatic HTTPS, backup and restore, upgrading from v1.5 and a go-live checklist.
- **Google Cloud**: Cloud Run + Cloud SQL, with approval-gated releases from GitHub Actions. See [GCP_DEPLOY.md](docs/GCP_DEPLOY.md) (Chinese).
- **Other platforms**: use the same Dockerfile. See the [deployment guide](docs/DEPLOY.md#选哪种方式).

## Documentation

- [Architecture](docs/ARCHITECTURE.md) (Chinese): data model, update processing order, outbox and concurrency, directory layout, how to extend.
- [Operations manual](docs/OPERATIONS.md) (Chinese): health checks, daily support work, handling failed sends, privacy requests, FAQ.
- [Security](docs/SECURITY.md) (Chinese; the vulnerability reporting section is also in English), [personal data export](docs/PRIVACY_EXPORT.md) (Chinese), [releases and dependency locking](docs/RELEASE_POLICY.md) (Chinese).
- v1.x historical documents are in [docs/history](docs/history/README.md) (Chinese).

Never put real tokens in source code, command-line arguments, URLs or logs. All configuration is injected through environment variables or Secret Manager.
