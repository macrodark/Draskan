# 04 — Data path

How a draft becomes a post on X.

```mermaid
flowchart LR
  A[Draft file written atomically into a local inbox folder] --> B[Import: validate schema, source, text and media]
  B -->|invalid| R[Rejected, with a reason file]
  B -->|valid and not a duplicate| C[Queue: text normalized, links refused]
  C --> D[Creator taps Publish]
  D --> E[Checks: session, keys, spacing, daily and monthly caps, entitlement]
  E --> F[Upload media to X]
  F --> G[Create the post on X]
  G -->|success| H[Marked published and counted]
  G -->|no clear success| U[Left uncertain: not retried automatically]
```

**1. Arrival.** A local tool writes media first, then writes the JSON as a temporary file and renames it into place, so the importer never reads a half-written draft. Channels include `grok`, `grok-bot` and `grok-build`, plus a legacy inbox root. The `grok-bot` folder is the supported way for Grok Bot to leave a draft. An optional local MCP module can create and edit drafts on the computer; it has no publish tool.

**2. Import.** The engine scans the inbox on launch, every few seconds, and when it is brought to the front. It ignores a file that was written less than a second ago. The schema name is `draskan.draft/1`. The source field, if present, must match the channel. Text is a string. Media names are plain file names in the same folder (images and video with the types listed in [media](06-media.md)). A missing media file is waited on for a short time, then rejected.

**3. Outcome.** A valid, new draft is moved to an imported folder and queued. A bad draft is moved to a rejected folder with a short reason file. The same draft id is not imported twice; if no id is given, a hash of the file and its media is used.

**4. Queue.** Text is normalized. Links are not allowed. Empty posts are refused. Length is capped at 25,000 characters. Media is stored under a generated name derived from a new post id, not under the inbound file name.

**5. Publish.** The creator confirms. The engine checks, in order: a valid account session when accounts are in use; X keys present; no other publish in flight; the shared post-to-post lock; a hold if a previous create may already have succeeded (ten minutes on the computer; at least the two-minute shared lock on an unpaired iPhone); the two-minute minimum gap; monthly and daily caps; and entitlement (the first 500 published posts are free, then an active subscription is required). When a computer is paired, the iPhone asks the computer to run this path.

**6. X.** Media is uploaded, then the tweet is created. If creating the post fails with a server error or a timeout, the client does not retry that create automatically. The post is marked uncertain so it is not published a second time by accident. Rate-limit and most other retries on media upload are described in [security](../security/README.md).

**7. Done.** On success the post is marked published, its X id is stored, the shared lock is refreshed, and the accounts service is told the post id and the publish time so the account counter can move.
