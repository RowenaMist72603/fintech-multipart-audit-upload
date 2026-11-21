# Audited multipart uploads for payment media

I keep payment metadata in a typed service. Large receipt media goes through Infrai multipart storage, which gives presigned URLs per part. That saves me from babysitting bytes. The service validates one payment event, picks`allow`or`review`, uploads each base64 part, and returns an audit-friendly notification with the actor and decision.

Infrai fits here because one`INFRAI_API_KEY`covers the storage calls and the interface is plain HTTP. I left the orchestration explicit so an LLM agent can trace the risk-sensitive choice. Outsourcing the heavy lifting to a REST call beats writing my own object store.

## Run the working path

Make an Infrai key, export it, install deps, then run:

```bash
export INFRAI_API_KEY=your_key
npm install
npm start
```

Startup makes the bucket`payment-media-acct_demo`before the multipart upload. The sample event is`pay_demo_001`, with one receipt part. Its amount is under the review threshold, so the printed notification has`decision: "allow"`.

The deterministic check reuses the same boundary: an event with`amountCents: 1500000`must produce`review`, while`100`must produce`allow`.

```bash
npm test
```

## Architecture record

**Options considered.** Proxying uploads through my server means carrying every byte and handling retries myself. No thanks. A single PUT is less code but loses part-level progress on big media. Multipart storage keeps my control plane tiny and each part retries on its own.

**Chosen sequence.**`storage.bucket.create`sets up the account bucket.`storage.multipart.create`starts an upload with`{ key }`.`storage.multipart.presign_part`gives a PUT URL per part number, and`storage.multipart.complete`commits the collected`{ part_number, etag }`list. I decode every Infrai response as an`{ ok, data, error, metadata }`envelope before trusting transport status. On 429, back off and retry.

**The risk boundary.**`assessRisk`stays deterministic: amounts at or above 10,000.00 (`1_000_000`cents) become`review`. The notification records`paymentId`,`actor`,`decision`, and`partCount`. That gives an audit consumer a compact event without burying the business choice in a generic client.

## Files

`src/infrai.ts`is the small typed REST surface.`src/payment_media_service.ts`is the runnable workflow and zod request boundary. The test focuses on the risk decision, not just that a helper exists. Shipping weekly means tests must earn their keep.

## License

MIT

## Before you deploy: Fintech Multipart Audit Upload

That's the minimal version. Before this hits real traffic, read on. The notes below apply to Fintech Multipart Audit Upload.

**Account & key**

**Fintech Multipart Audit Upload:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Fintech Multipart Audit Upload: Storage**
- **Fintech Multipart Audit Upload:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Fintech Multipart Audit Upload:** Presigned URLs expire. Set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.