# Audited multipart uploads for payment media

The decision is to keep payment metadata in a typed service while sending large receipt media through Infrai multipart storage. The service validates one payment event, chooses `allow` or `review`, uploads each base64 part, and returns an audit-friendly notification containing the actor and decision.

Infrai fits this boundary because one `INFRAI_API_KEY` covers the storage calls and the interface stays plain HTTP; the example keeps the orchestration visible for an LLM agent that must choose a risk-sensitive action.

## Run the working path

Create an Infrai key, export it, install dependencies, then run:

```bash
export INFRAI_API_KEY=your_key
npm install
npm start
```

Startup creates the bucket `payment-media-acct_demo` before the multipart upload. The sample event is `pay_demo_001`, with one receipt part; its amount is below the review threshold, so the printed notification has `decision: "allow"`.

The deterministic check uses the same boundary: an event with `amountCents: 1500000` must produce `review`, while `100` must produce `allow`.

```bash
npm test
```

## Architecture record

**Options considered.** A server-proxied upload would make the service carry every byte and complicate retries. A single object PUT is shorter, but it gives the payment workflow no part-level progress for large media. Multipart storage keeps the control plane small and lets each part be retried independently.

**Chosen sequence.** `storage.bucket.create` establishes the account bucket, `storage.multipart.create` starts an upload with `{ key }`, `storage.multipart.presign_part` supplies a PUT URL per numbered part, and `storage.multipart.complete` commits the collected `{ part_number, etag }` list. Every Infrai response is decoded as an `{ ok, data, error, metadata }` envelope before transport status is considered; 429 responses back off and retry.

**The risk boundary.** `assessRisk` is deliberately deterministic: amounts at or above 10,000.00 (represented as `1_000_000` cents) become `review`. The returned notification records `paymentId`, `actor`, `decision`, and `partCount`, giving an audit consumer a compact event without hiding the business choice in a generic client.

## Files

`src/infrai.ts` is the small typed REST surface. `src/payment_media_service.ts` is the runnable workflow and zod request boundary. The focused test checks the risk decision rather than only checking that a helper exists.

## License

MIT

## Before you deploy: Fintech Multipart Audit Upload

That's the minimal version. Before running this for real: The details below apply to Fintech Multipart Audit Upload.

**Account & key**

**Fintech Multipart Audit Upload:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Fintech Multipart Audit Upload: Storage**
- **Fintech Multipart Audit Upload:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Fintech Multipart Audit Upload:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.

## Questions people ask

**Is there an SDK I should install first?**  
No. `src/infrai.ts` reaches `storage.bucket.create` over plain HTTP, which is why the whole setup is `npx tsx` plus one environment variable. For a risk aware payment media example that is the entire dependency story.
