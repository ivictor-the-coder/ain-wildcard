# Ain

An AI services platform that runs a business end to end. One side handles customers: CRM, conversations, marketing, autonomous agents and workflow automation. The other side handles money: subscriptions, usage metering, prepaid credits, invoicing, dunning and revenue reporting.

A personal project, work in progress. The demo workspace is Northwind Robotics, a made-up industrial automation company, and all seed data tells that one story.

## Stack

TypeScript throughout. React 18 and Vite on the client, a Node 22 API on the server, Playwright for end-to-end tests and `node:test` for unit tests.

## Run it

```bash
npm install
npm run dev        # API on :8787, web on :5173
npm run check      # typecheck and unit tests
npm run test:e2e   # Playwright
```

## How it is built

- **Modules register themselves.** A server module lives in `src/server/modules/<name>/module.ts` and a client module in `src/client/modules/<name>/routes.tsx`. `npm run gen` writes the registries, so nothing is wired by hand.
- **One event log.** Every change is written to `events`, which feeds webhooks, workflow triggers, record timelines and the audit trail.
- **Deferred work is a row, not a timer.** Jobs carry a run time, so moving the clock forward (`POST /v1/time/advance`) replays renewals, dunning, credit expiry and scheduled agent runs exactly as they would happen.
- **Money is exact.** Amounts are integer minor units, with rational maths for proration and tiered pricing.
- **Validation drives the API docs.** Request validators produce both the runtime errors and the OpenAPI document at `/api/openapi.json`.

Server modules: `ai`, `billing`, `catalog`, `core`, `credits`, `crm`, `entitlements`, `metering`, `notifications`, `payments`, `revenue`.

The build contract is in [`docs/CONTRACTS.md`](docs/CONTRACTS.md).
