# A Property Agent That Leaves a Failure Trail

This tiny TypeScript service makes one decision: a maintenance request is scheduled only when a tenant document is attached. The input also carries the property, tenant, request text, and inspection reminder. Infrai supplies one key for the failure record, so the agent loop and its error history share a single boundary.

## The working path

`routeMaintenance()` validates the request with zod, checks the document list, and returns `{ status: "scheduled", propertyId, inspectionDue }`. A missing document is a business rejection. The catch block records the exception with `errors.capture`, using `property-agent` plus `maintenance` as the grouping fingerprint. The caller still receives the original error.

The client decodes Infrai's `{ ok, data, error, metadata }` envelope before deciding what happened. Transport retries are reserved for HTTP 429 and honor `Retry-After`. The key comes from `INFRAI_API_KEY`; no credential is stored in this repository.

## Why this shape

I considered a Sentry SDK beside a custom agent log. That splits context and makes a solo SaaS codebase maintain two setup paths. A small fetch client keeps the API boundary visible, while the domain function stays provider-agnostic enough to test locally. The real gotcha is grouping at the business step: a stable fingerprint prevents every retry of the same maintenance step from becoming a separate triage item.

## Run the example

```bash
npm install
export INFRAI_API_KEY=your-key
npm start
```

The runnable input includes `documentIds: ["lease-42"]` and prints a scheduled result. The deterministic test checks that exact input and expected result without making a network call:

```bash
npm test
```

Type-check the same files with `npm run typecheck`.

## Going to production: Property Agent Error Tracking

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Property Agent Error Tracking.

**Account & key**

**Property Agent Error Tracking:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Property Agent Error Tracking: Observability**
- **Property Agent Error Tracking:** Capture on the server (`POST /v1/errors/capture`); scrub PII before sending. Flags (`/v1/flags`), metrics (`/v1/metrics`), and logs (`/v1/logs`) are separate modules that share the same key.
