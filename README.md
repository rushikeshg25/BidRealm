<a name="bidrealm"></a>

<h1 align="center">
  <img src="docs/bidrealm.svg" width="100%" alt="BidRealm · A real-time auction house for the web">
</h1>

<p align="center">
  <a href="https://github.com/rushikeshg25/BidRealm/actions/workflows/ci.yml"><img src="https://github.com/rushikeshg25/BidRealm/actions/workflows/ci.yml/badge.svg?branch=master" alt="CI on master"></a>
  <a href="package.json"><img src="https://img.shields.io/badge/Node.js-24.11%2B-367755" alt="Node.js 24.11 or newer"></a>
  <a href="apps/client/package.json"><img src="https://img.shields.io/badge/Next.js-16-24211E" alt="Next.js 16"></a>
  <a href="compose.yaml"><img src="https://img.shields.io/badge/PostgreSQL-16-39678F" alt="PostgreSQL 16"></a>
</p>

<p align="center">
  <a href="#quickstart"><strong>Quickstart</strong></a> ·
  <a href="#place-a-bid">Place a bid</a> ·
  <a href="#how-bidding-works">How bidding works</a> ·
  <a href="#configuration">Configuration</a> ·
  <a href="#development">Development</a> ·
  <a href="https://github.com/user-attachments/assets/7d8cb7e4-a924-4222-9042-cbdb16295aae">Watch demo</a>
</p>

**BidRealm** lets sellers schedule auctions and bidders compete in real time.
Open a lot to follow the countdown, current price and bid ledger as offers arrive.
Anyone can watch. Sign in to bid or list an item.

| For | What you can do |
| --- | --- |
| Spectators | Search by title, filter by category, price or status, and follow a live auction. |
| Bidders | See the next valid amount, submit a bid in whole rupees and track your offers in **My bids**. |
| Sellers | Add a photo, set the opening price and sale window, then export a CSV from **My lots**. |

## Quickstart

Use [Node.js 24.11 or newer](package.json), Corepack and Docker Compose v2.
The repo pins Yarn 1.22.22 and uses Turborepo to run the workspaces.
Compose runs PostgreSQL while the apps run on your machine. You can bid on
sample lots without an upload account, Redis or SMTP.

```sh
git clone https://github.com/rushikeshg25/BidRealm.git
cd BidRealm
corepack yarn install --frozen-lockfile
corepack yarn setup:env
docker compose up -d --wait postgres
corepack yarn --cwd packages/db db:generate
corepack yarn --cwd packages/db prisma migrate deploy
```

For the walkthrough, seed a **fresh local database once**. The seed creates
[sample lots](packages/db/prisma/seedData.ts) with dates relative to setup and
uses fixed user IDs. Skip this step if you already have data.

```sh
corepack yarn --cwd packages/db db:seed
```

Start the web app and bidding server from the repository root.

```sh
corepack yarn dev:core
```

Open [localhost:3000](http://localhost:3000). The [health endpoint](http://localhost:8080/health)
returns `{"status":"ok"}` when the bidding server responds. It checks only the
HTTP process. To pause development, press Ctrl+C and run `docker compose stop`.
The `postgres_data` volume keeps your lots and bids.

## Place a bid

1. [Create an account](http://localhost:3000/sign-up). The seed accounts have placeholder passwords.
2. Search for **Chevrolet Lowrider** and open the lot. Copy its URL into a private window to watch as a spectator.
3. In the signed-in window, select **Place bid**. On a fresh seed, the car opens at **₹5,00,000** and the form suggests **₹5,02,500**.
4. Confirm the bid. Both windows should show the new price and a matching entry in the **Bid ledger**. Open [My bids](http://localhost:3000/my-bids) to find your offer.

The car closes five days after seeding. If the lot has just been created, give
the scheduler up to 15 seconds and refresh. If it has ended, choose another live
lot and use the minimum shown in the form.

## How bidding works

The [shared bid rules](packages/db/src/auction-rules.ts) take the higher of the
starting price and current price, then add the increment for that band. Each bid
must meet or exceed that minimum in whole rupees.

| Price | Minimum increase |
| --- | ---: |
| Below ₹1,000 | ₹10 |
| ₹1,000 to ₹9,999 | ₹100 |
| ₹10,000 to ₹99,999 | ₹500 |
| ₹1,00,000 to ₹9,99,999 | ₹2,500 |
| ₹10,00,000 and above | ₹10,000 |

### From the browser to the ledger

1. **Join a lot.** The [Next.js app](apps/client) uses a Better Auth session to issue a [signed ticket](apps/client/app/api/ws-ticket/route.ts) for one auction. The [WebSocket server](apps/server/src/index.ts) checks the ticket at connection time. Tickets expire after 60 seconds. Guests join as spectators.
2. **Validate and record.** The [bid handler](apps/server/src/Auction.ts) checks the bidder’s identity, then verifies the auction window, ownership and price in a PostgreSQL transaction. It updates the price only if the stored price is still lower, then records the bid. Owners cannot bid on their own lots.
3. **Update the room.** The server broadcasts accepted bids to connected viewers. The [auction manager](apps/server/src/AuctionManager.ts) ticks watched lots every second and checks the database every 15 seconds to open or settle lots even when nobody is watching.

PostgreSQL stores the [auction and bid records](packages/db/prisma/schema.prisma).
The server tracks connected viewers in memory. With multiple server instances,
you would need a way to relay events between them. The optional Redis queue
carries email jobs only.

## Configuration

[`setup:env`](scripts/setup-env.mjs) creates missing `.env` files in
`apps/client`, `apps/server` and `packages/db`. It preserves existing files and
rejects conflicting WebSocket secrets. Keep credentials out of Git.

| Setting | Where to set it | What to check |
| --- | --- | --- |
| `DATABASE_URL` | Client, server, database package | Point all three to the same database. [Compose](compose.yaml) binds PostgreSQL to `127.0.0.1:54329`. |
| `AUTH_SECRET` | Client and server | Share one signing key of at least 16 characters for [WebSocket tickets](packages/ws-auth). |
| `BETTER_AUTH_SECRET` | Client | Use a separate session secret of at least 32 characters. Setup generates both secrets. |
| `BETTER_AUTH_URL` | Client | Match the browser origin exactly, including the port. The default is `http://localhost:3000`. |
| `NEXT_PUBLIC_WS_URL`, `PORT` | Client, server respectively | The browser connects to `ws://localhost:8080` by default. Rebuild the client after changing the public URL. |

Use HTTPS and `wss://` in production. For an existing Lucia installation, read
the [authentication migration and rollback guide](docs/auth-migration.md).
Accounts and Argon2 passwords carry over. Users must sign in again.

### List an item

Set `UPLOADTHING_TOKEN` in `apps/client/.env` to a valid UploadThing v7 token
and restart the app. The token can stay blank for browsing and bidding.
Open [the listing form](http://localhost:3000/new), add [one photo up to 4 MB](apps/client/app/api/uploadthing/core.ts)
and schedule the auction. You can [withdraw a lot](apps/client/actions/DeleteAuction.ts)
only when it has no bids and is outside the live window.

### Send email notifications

The [email worker](apps/email-notification-server) sends outbid, winner and
seller notifications. To try it locally, use an SMTP test mailbox.

1. Run `docker compose --profile email up -d redis`.
2. Copy the [worker template](apps/email-notification-server/.env.example) to `apps/email-notification-server/.env` if the file is missing.
3. Set `REDIS_HOST=127.0.0.1` and `REDIS_PORT=63799` in the worker and server files. Local Compose needs no `REDIS_PASSWORD`.
4. Set `SMTP_HOST`, `SMTP_PORT`, `EMAIL_FROM` and `EMAIL_PASSWORD` in the worker file. The sender address doubles as the SMTP username.
5. Stop `dev:core` and run `corepack yarn dev` to start all three apps.

Leave `REDIS_HOST` unset on the server to skip email. If the [queue](apps/server/src/queue.ts)
fails, bidding continues. Failed notifications can be lost.

## Development

Run the following checks from the root after setup. Unit tests cover tickets,
bid rules, simulated competing offers, pagination and CSV output. They run
without a database.

```sh
corepack yarn lint
corepack yarn typecheck
corepack yarn test
corepack yarn build
corepack yarn audit
```

[CI](.github/workflows/ci.yml) also applies migrations to an empty PostgreSQL
database, checks schema drift, seeds sample records and runs authentication
integration tests.

<details>
<summary>Run authentication tests against local PostgreSQL</summary>

The [test runner](scripts/test-auth.mjs) applies migrations to a dedicated
loopback database whose name ends in `_auth_test`. With the default Compose
service running, create the test database once.

```sh
docker compose exec -T postgres createdb -U bidrealm bidrealm_auth_test
```

Use the local Compose connection settings to run the suite against the test
database. The tests exercise registration, legacy passwords, session revocation
and origin checks.

```sh
AUTH_TEST_DATABASE_URL="$(node --env-file=packages/db/.env -e '
  const url = new URL(process.env.DATABASE_URL)
  url.pathname = "/bidrealm_auth_test"
  process.stdout.write(url.href)
')" corepack yarn test:auth
```

</details>

For schema changes, edit the [Prisma schema](packages/db/prisma/schema.prisma)
and run `corepack yarn --cwd packages/db prisma migrate dev --name <change>`
against a local development database. Include the generated migration and any
configuration changes in your pull request.

[Original README](README-v1.md) · [Docker setup guide](.agents/skills/bidrealm-docker-setup/SKILL.md) · [Back to top](#bidrealm)
