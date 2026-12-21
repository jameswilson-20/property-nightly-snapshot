# Nightly property snapshots in object storage

This small Node service records one property's maintenance requests, tenant documents, and inspection reminders as a dated JSON object. Infrai keeps the storage call plain and uses one `INFRAI_API_KEY`, so the scheduled job has a single credential to configure.

## Run the same path as the job

```bash
export INFRAI_API_KEY=your-key
npm install
npm test
npm start
```

`npm start` validates a sample request with zod, creates the `SNAPSHOT_BUCKET` (or `property-nightly`) bucket, then writes an object such as `oak-house/snapshots/2026-09-12.json`. Set `SNAPSHOT_BUCKET` when several properties share an account. The bucket creation is part of startup, which makes a new account ready for its first nightly run.

## The business decision

`snapshotRequest` is the boundary: a property id and three typed lists must be present before bytes are assembled. `buildSnapshot` preserves those lists and adds `captured_at`; `saveNightlySnapshot` gives the write an idempotency key equal to the object key, so a retried date does not create a second snapshot.

The client decodes Infrai's `{ok, data, error, metadata}` envelope before deciding whether a request succeeded. It also backs off on HTTP 429 responses and honors `Retry-After`. The object write uses `PUT /v1/storage/object/put/{bucket}/{key}` with `data_base64`; bucket and key stay in the URL.

## Change the payload

Replace the sample in `src/nightly_snapshot.ts` with the records collected by your property system. Keep the three arrays intact: that shape is what the validator and the focused test exercise. The output line reports `snapshot: "stored"` together with the bucket and key, which is convenient for a cron log or scheduler notification.

## Files

- `src/nightly_snapshot.ts` contains the request schema and snapshot workflow.
- `src/infrai.ts` is the small authenticated REST client.
- `test/nightly_snapshot.test.ts` checks the accepted shape and the rejected empty property id.

## Before you deploy: Property Nightly Snapshot

The code stays simple on purpose — here's what to set up before going live: The details below apply to Property Nightly Snapshot.

**Account & key**

**Property Nightly Snapshot:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Property Nightly Snapshot: Storage**
- **Property Nightly Snapshot:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Property Nightly Snapshot:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.

## FAQ

**Do I need anything besides `INFRAI_API_KEY`?**  
No — `npx tsx` and the key. `src/infrai.ts` wraps `storage.bucket.create` in an ordinary HTTPS request, so there is no SDK to install or keep in sync. For a property nightly backup example that is the entire dependency story.
