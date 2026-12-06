# 02 — Containers

```mermaid
flowchart TB
  subgraph devices [The creator's devices]
    Desk[Desktop app: local engine plus window]
    Phone[iPhone app]
    Desk <-->|"TLS 1.3 direct link"| Phone
  end
  subgraph local [On-device only]
    Keys[X credentials]
    Posts[Drafts, queue, media]
    Inbox[Inbox folders]
  end
  Desk --> Keys
  Desk --> Posts
  Desk --> Inbox
  Phone --> Keys
  Phone --> Posts
  Phone --> Inbox
  subgraph cloud [MACRODARK-operated]
    Web[draskan.com: download and account pages]
    Acc[Accounts service: session, entitlement, counters]
    Web --- Acc
  end
  Desk -->|"no post text or media"| Acc
  Phone -->|"no post text or media"| Acc
  X[X API: tweets and media upload]
  Desk --> X
  Phone --> X
```

**Desktop app (macOS).** An Electron window talks only to a local engine on loopback. The engine holds the queue, the encrypted X credentials, the inbox importer, the publisher and the desktop side of the direct link. Production npm dependencies are `bonjour-service` and `qrcode`, plus their transitive tree (35 packages, MIT or ISC).

**iPhone app.** SwiftUI, iOS 17 or later, iPhone only. It uses system frameworks only; there are no third-party Swift packages. Credentials sit in the device Keychain and are not synced with iCloud.

**On-device stores.** Posts and media files live in the app's data directory on each device. The iPhone does not keep heavy originals once the computer has them: a video is represented there by a thumbnail, and a large still image by a lighter copy.

**Accounts service.** A Cloudflare Worker with D1. It serves account and entitlement APIs at the accounts host published by the site. Clients report a post id and a publish timestamp for the account-level counter.

**Website.** A static site at [draskan.com](https://draskan.com), with account pages that talk to the accounts service.

**X API.** The clients call only an allowlisted set of HTTPS endpoints on `api.x.com`: create a tweet, chunked media upload (initialize, append, finalize), and `GET /2/users/me` once to cache the credential owner's username.
