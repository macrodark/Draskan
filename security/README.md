# Security

This page summarizes controls that were checked in the product working tree labeled GOLD 0.1.0 (96) on 2026-12-06 (America/New_York). It is not a complete threat model and it does not include source, secrets or internal identifiers.

## Bots never publish
Grok Bot, Grok and Grok Build reach Draskan only through inbox folders on the creator's devices or a local tools module on the Mac (an owner-only local socket, no network port, off by default). Every tool call carries a token made on the Mac, stored as a hash and bound to one channel. No channel has a publish operation, and none can change the publish lock. Grok Bot's settings and key operations also need the creator to switch it on by hand and give it a one-time code (10 minutes, single use, 5 tries). See [bot access](../architecture/08-bot-access.md).

## X credentials stay on the device
The creator's OAuth 1.0a credentials are stored on the iPhone in the device Keychain (not iCloud) and on the computer in an encrypted file. They move between those two devices only after pairing, over the encrypted direct link, and only for the owner. The accounts service does not receive them. The one exception is chosen by the creator: when Grok Bot is asked to save the keys, the values pass through Grok Bot's own service on the way to the Mac; Draskan never returns them ([decision 0008](../decisions/0008-grok-bot-controls-settings-and-writes-keys.md)). See [key handling](../architecture/07-key-handling.md).

The X client will only call allowlisted HTTPS endpoints on `api.x.com` (create tweet, chunked media upload, and one username read). Other URLs are refused.

## Encrypted direct link
Device-to-device sync and key copy use TLS 1.3 with additional application-level encryption (AES-256-GCM). Pairing uses a short one-time code and a QR payload. iCloud sees only an encrypted rendezvous box, not posts, media, RPC bodies or keys.

The desktop engine that serves the window binds to loopback by default. Remote calls from the paired iPhone are authenticated on that encrypted link and are tied to the same Draskan account on both sides.

## No content server
MACRODARK does not operate a relay for posts or media. The accounts service is used for sign-in, entitlement and a count of publishes (a post id, a publish time and the two caps). This matches the public features page: "No server carries your posts or media."

## Inbox writes are atomic
Draft tools are told to write `name.json.tmp` and rename it to `name.json`. The importer also ignores a file whose modification time is less than a second old, and waits if the media next to it is still being written. A bad draft is moved aside with a reason file; it is not queued.

## Idempotent import
A draft id is imported only once. If the file has no id, a hash of the JSON and its media is used as the id. A later drop with the same id is treated as already imported.

## Do not retry Create post
Media upload may retry on rate limits and on 5xx responses. Creating the tweet does not retry on 5xx or timeout. An uncertain create is not sent again automatically. On the computer it cannot be sent again for ten minutes and the shared lock is kept. On an unpaired iPhone the shared lock is kept for at least the two-minute minimum. See [decision 0005](../decisions/0005-do-not-retry-an-ambiguous-create-on-x.md).

## Logging
Publish failures on the computer are written to a local log with the post id, the step, the status and a short response body. Credentials are not written there.

## What this page does not claim
This is not a guarantee that the product cannot be misused, that X will accept every post, or that a lost device can be recovered by MACRODARK. App signing, notarization and store review are outside this repository.
