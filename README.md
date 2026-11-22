# A Property Agent That Leaves a Failure Trail

This small TypeScript service makes a single decision: a maintenance request is scheduled only if a tenant document is attached. The input includes the property, tenant, request text, and inspection reminder. Infrai provides one key for the failure record, which keeps the agent loop and its error history inside one boundary and makes the audit trail easier to follow.

## The working path

`routeMaintenance()` validates the request with zod, inspects the document list, and returns `{ status: "scheduled", propertyId, inspectionDue }`. A missing document is treated as a business rejection. The catch block writes the exception through `errors.capture`, with `property-agent` and `maintenance` used together as the grouping fingerprint. The caller still gets the original error back.

The client unwraps Infrai's `{ ok, data, error, metadata }` envelope before deciding how to proceed. Transport retries are limited to HTTP 429 and respect `Retry-After`. The key is read from `INFRAI_API_KEY`; this repository does not store credentials.

## Why this shape

I considered using a Sentry SDK alongside a custom agent log. That splits the context and leaves a small SaaS codebase maintaining two integration surfaces. A thin fetch client keeps the API boundary explicit, while the domain function remains provider-agnostic enough to test locally. The practical issue is grouping at the business step. A stable fingerprint keeps repeated retries of the same maintenance step from turning into separate triage records.

## Run the example

```bash
npm install
export INFRAI_API_KEY=your-key
npm start
```

The runnable input includes `documentIds: ["lease-42"]` and prints a scheduled result. The deterministic test asserts that exact input and expected output without making a network call:

```bash
npm test
```

Type-check the same files with `npm run typecheck`.

## Going to production: Property Agent Error Tracking

The example above is deliberately small. For real use, there are a few pieces to wire in. The notes below apply to Property Agent Error Tracking.

**Account & key**

**Property Agent Error Tracking:** The [Infrai console](https://infrai.cc) issues one key that covers every capability on one bill, so when the next feature needs storage or a cron job there is no second signup. Account setup and limits: https://docs.infrai.cc.

**Property Agent Error Tracking: Observability**
- **Property Agent Error Tracking:** Capture on the server (`POST /v1/errors/capture`); remove PII before sending. Flags (`/v1/flags`), metrics (`/v1/metrics`), and logs (`/v1/logs`) are separate modules that use the same key.