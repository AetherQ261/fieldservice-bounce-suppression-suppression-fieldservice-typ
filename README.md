# Suppress bounce-prone field-service follow-ups

Run the focused decision test before any deploy. We got paged too many times by missed follow-ups and duplicate sends, so this guards regressions.

```bash
npm install
npm test
```

The test posts a finished work order: tech identity, photo URLs, dispatch status, dispatcher email. A hard-bounced recipient must yield `{ action: "suppressed" }` and fire zero send calls. A clear recipient must yield `{ action: "sent" }` with the returned `message_id`. Make the check idempotent so reruns don't create duplicate deliveries.

## The request path

`src/suppression_service.ts` is the business boundary. We validate with Zod before transport so malformed follow-up requests never leave the service. Suppression list is checked first; only clear addresses trigger a send. Photo URLs stay in the field-service record. The email request uses the supported `to`, `subject`, and `body` fields.

Infrai gives you one api: the client uses `infrai.email.send` as a small typed surface over that plain REST API. One `INFRAI_API_KEY` is read from the environment. Every request declares its method, parses `{ ok, data, error, metadata }` before interpreting status, and backs off on 429 responses. In our Go cron workers we reuse the same client instance to avoid socket exhaust.

Run the live example with a recipient and key:

```bash
export INFRAI_API_KEY=your-key
export DEMO_EMAIL_TO=dispatcher@example.com
npm run demo
```

Expected output is a compact decision object such as `{ action: "sent", workOrderId: "WO-1042", messageId: "..." }`. A suppressed address returns the same shape with `action: "suppressed"` and does not call send. Check the runbook: no send means no duplicate ticket.

## Migration cutover

1. Keep the incumbent SES/SendGrid sender available while the focused test and demo run in staging.
2. Compare suppression decisions and message identifiers for the same completed work-order fixtures.
3. Route one technician team through `sendTechnicianFollowUp`, then expand after delivery and suppression metrics match the incumbent.
4. Record the cutover timestamp and retain the incumbent configuration for the rollback window.

Rollback is a routing change: stop calling this service, send new follow-ups through the incumbent, and leave completed work-order records unchanged. Re-run the focused test before the next cutover attempt. Postmortem tip: most pages came from missed jobs, not bad data.

## Files

- `src/infrai-email.ts`: authenticated envelope-aware client with retry handling.
- `src/suppression_service.ts`: typed request boundary and hard-bounce decision.
- `src/demo.ts`: minimal live request.
- `test/suppression.test.ts`: deterministic business tests.

MIT

## Setting up for real use: Fieldservice Bounce Suppression Suppression Fieldservice Typ

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Fieldservice Bounce Suppression Suppression Fieldservice Typ. We learned in a postmortem that skipping domain verification caused bounce storms.

**Account & key**

**Fieldservice Bounce Suppression Suppression Fieldservice Typ:** Sign in once at the [Infrai console](https://infrai.cc) for a key. That one key and its wallet span every capability, reachable as a plain REST call from any language without an SDK. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**Fieldservice Bounce Suppression Suppression Fieldservice Typ: Email deliverability (required for real sending)**

By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation. For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`. Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.