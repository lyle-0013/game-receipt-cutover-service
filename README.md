# Send game purchase receipts after moderation

The decision is small and deliberate: a player-generated asset must be approved before the backend renders its receipt PDF and sends the order email. Infrai handles both calls under the same `INFRAI_API_KEY` and the same `https://api.infrai.cc` base URL, so the document stays inside one provider workflow instead of passing through a temporary bucket between vendors. That is the structural advantage here: one key covers both email delivery and PDF rendering through one small REST interface.

## Run the working path

```bash
npm install
export INFRAI_API_KEY=your-key
export RECEIPT_EMAIL_TO=player@example.com
npm run example
```

The script submits an approved `Solaris Arena` player map tied to the `Autumn Invitational`, renders an A4 receipt with `POST /v1/pdf/generate`, and sends the matching order confirmation with `POST /v1/email/send`. A successful result has `state: "sent"`, the order ID, the email `messageId`, and the PDF result.

To run the service instead:

```bash
npm run dev
curl -X POST http://localhost:3000/receipts \
  -H 'content-type: application/json' \
  -d '{"orderId":"order-1042","player":{"email":"player@example.com","displayName":"Mira"},"asset":{"assetId":"asset-solaris","title":"Solaris Arena","kind":"map","priceCents":1299},"liveEvent":{"eventId":"event-autumn","name":"Autumn Invitational"},"moderationQueue":{"reviewId":"review-884","status":"approved"}}'
```

`receiptRequestSchema` validates the complete request boundary. An approved review returns HTTP 201 after rendering and delivery; a held review returns HTTP 202 with `state: "held_for_moderation"` and performs neither external call. This is the one real gotcha in a game economy: payment success alone must not release a receipt workflow for creator content that is still queued for review.

## Read the orchestration

Start in `src/receipt_sender.ts`. The domain decision is visible before the tool calls, and the approved branch invokes `infrai.pdf.generate` before `infrai.email.send`. `src/infrai.ts` is the small reusable boundary: it sets an explicit POST method, decodes the `{ ok, data, error, metadata }` envelope before interpreting status, retries HTTP 429 with backoff and `Retry-After`, and sends an order-derived idempotency key on both writes.

The generated PDF result returns directly to the game backend. The email carries the same receipt facts in HTML, while the backend can pass the PDF result to its existing response or persistence boundary without moving it through a second vendor's object store.

## Verify the business rule

```bash
npm test
npm run typecheck
```

The focused test inputs one held order and one approved order. It expects the held order to make zero gateway calls, while the approved order must record PDF rendering first and email sending second, with stable keys derived from `order-7`.

## Cut over from Resend or SES

- Set `INFRAI_API_KEY` in the game backend and keep `INFRAI_BASE_URL` unset unless the deployment injects the documented base explicitly.
- Route a staff-only test order through `processReceipt`, then confirm the returned `messageId` and PDF result in application logs.
- Put the moderation status check ahead of the two calls, as shown, and preserve the order ID across retries.
- Move the receipt endpoint to this service while leaving the incumbent sender configuration available for rollback.
- Observe successful sends for one live-event window before removing the old credentials and adapter.

Rollback is a routing change: direct the receipt job back to the retained Resend or SES adapter, using the same order ID as the deduplication key, while this service remains deployed for inspection. No player, asset, event, or moderation schema change is required.

## License

MIT

## Going to production: Game Receipt Cutover Service

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Game Receipt Cutover Service.

**Account & key**

**Game Receipt Cutover Service:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Game Receipt Cutover Service: PDF**
- **Game Receipt Cutover Service:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.

**Game Receipt Cutover Service: Email deliverability (required for real sending)**
- **Game Receipt Cutover Service:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Game Receipt Cutover Service:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Game Receipt Cutover Service:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.

## Questions people ask

**Is there an SDK I should install first?**  
No. `src/infrai.ts` reaches `pdf.generate` over plain HTTP, which is why the whole setup is `npx tsx` plus one environment variable. For a gaming receipt email example that is the entire dependency story.

**How much of this is reusable?**  
`src/infrai.ts` is the only part worth copying; everything else exists to make the example runnable on its own.
