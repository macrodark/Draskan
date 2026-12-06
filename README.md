# Draskan

A creator app on the iPhone and on the computer: write or edit a post, attach images or video, review it, and publish it to X with your own credentials. **Nothing posts automatically.**

**Status: pre-release.** The public website is [draskan.com](https://draskan.com). Paid plans are described there and are not open for purchase yet. This repository is technical documentation. It does not contain the product source.

## Table of contents
- [Overview](#overview)
- [Problem](#problem)
- [System architecture](#system-architecture)
- [How it works](#how-it-works)
- [Stack](#stack)
- [Testing](#testing)
- [What's not in this repo](#whats-not-in-this-repo)
- [Key design decisions](#key-design-decisions)
- [Repository layout](#repository-layout)
- [License](#license)

## Overview
Draskan is a product of MACRODARK LLC. It is a bridge between the creator and X, not a hosted posting service. The creator supplies their own X developer credentials (OAuth 1.0a). Those credentials stay on the creator's devices. A person has to confirm Publish. Local tools can leave drafts in an inbox folder; they never publish.

Three properties drive the design:
1. **On-device content.** Drafts, media and X credentials live on the creator's iPhone and computer. The accounts service does not carry post text, media or X keys ([key handling](architecture/07-key-handling.md), [security](security/README.md)).
2. **One publisher when a computer is paired.** The computer is the only device that publishes to X. The iPhone publishes by itself only when it is not paired ([sync](architecture/03-sync.md)).
3. **Pacing.** After a publish, both devices wait before the next one. Default caps are 67 posts a day and 2000 a month; the creator can change those caps ([rate limits](architecture/05-rate-limits.md)).

## Problem
Creators draft on more than one device and post to X with their own developer account. The hard part is keeping the queue and the keys on their equipment, keeping the two devices in agreement, and publishing at a measured pace, without handing credentials or post content to a third-party posting server.

## System architecture
[System context](architecture/01-system-context.md) and [containers](architecture/02-containers.md) describe the parts that exist in the product.

- The **desktop app** (macOS) is a local engine and a window onto that engine. When a computer is paired, it is the only publisher to X.
- The **iPhone app** composes, reviews and, when unpaired, can publish itself. When paired, it is a mirror and a remote control for the computer.
- The two devices sync over an **encrypted direct link** on the internet. The creator's iCloud account is used only so the two devices can find each other. It does not carry posts, media or keys.
- **draskan.com** explains the product and hosts account pages. The **accounts service** behind it handles sign-in, entitlement and a publish counter. It receives a post id and a publish time, never the text, the media or the X keys.
- **X** is called only to upload media, create a post, and read the credential owner's username once.

```mermaid
flowchart LR
  Creator[Creator] --> Phone[Draskan on iPhone]
  Creator --> Desk[Draskan on computer]
  Phone -->|"encrypted direct link"| Desk
  Phone -.->|"rendezvous only"| iCloud[The creator's iCloud]
  Desk -.->|"rendezvous only"| iCloud
  Desk -->|"accounts and publish count"| Accounts[Accounts service]
  Phone -->|"accounts and publish count"| Accounts
  Desk -->|"publish with the creator's own keys"| X[X]
  Phone -->|"publish only when unpaired"| X
  Bot[Local draft tools] -->|"inbox files or local MCP"| Desk
  Bot -->|"inbox files"| Phone
  Visitor[Anyone] --> Site[draskan.com]
```

## How it works
A draft can be created in the app or dropped as a file into a local inbox folder (including a `grok-bot` channel used by Grok Bot, and an optional local MCP module). The importer validates the file, rejects it with a reason, or queues it. Links in the text are refused. Publish runs a sequence of checks, uploads media to X, then creates the post. If creating the post does not return a clear success, Draskan does not retry that create automatically, so a timeout cannot silently double-post. Detail: [data path](architecture/04-data-pass.md).

How the two devices stay in agreement, including conflict rules and what is not synced, is in [sync](architecture/03-sync.md). Media rules are in [media](architecture/06-media.md).

## Stack
Verified in the product working tree labeled GOLD 0.1.0 (96), on 2026-12-06 (America/New_York):

| Part | Stack |
|---|---|
| Computer | macOS desktop app, Electron 45.2.3, arm64 |
| iPhone | SwiftUI app, iOS 17 or later, iPhone only; no third-party Swift packages |
| Website | Static site at [draskan.com](https://draskan.com) |
| Accounts | Cloudflare Worker and D1; accounts and counters only |
| X client | OAuth 1.0a; allowlisted endpoints for tweets, chunked media upload, and one `users/me` read |
| Desktop production npm packages | 35 packages, licenses MIT (28) or ISC (7). No GPL, LGPL, AGPL or MPL in that production set |

Windows and Linux build scripts exist; they have not been proven here and are not claimed as supported.

## Testing
Evidence from runs on 2026-12-06 (America/New_York), against that same working tree. Full counts, failures and limits of the runs are in [testing](testing/README.md).

| Suite | Result | Notes |
|---|---|---|
| iPhone unit tests (simulator, ad hoc signing) | 429 executed; 428 passed; 1 failed | The failed test needs a local video harness that was not started in that run |
| Desktop `test-*.js` files | 101 files; 96 passed in the first 240 s batch; 98 passed after two isolated reruns; 3 did not pass in this environment | The two reruns were a native-helper test (the helper was missing from the test copy) and a four-video test that needed more than 240 s to finish after a successful mocked publish. The three that still did not pass here need Electron, a packaged app, or a previous-version baseline, none of which were in that environment. Detail is in the testing notes |
| Accounts Worker tests | 149 passed, 0 failed | `node --test` on the Worker test tree, no network |
| i18n contract | 7 passed, 0 failed | `i18n OK: 672 keys x 7 languages` |

A website content test was also run. It is reported in the testing notes, including one failure caused by an incomplete documentation copy of the site tree, not by a live-site fetch.

## What's not in this repo
The product source, internal build settings, credentials, provisioning profiles, backups, and git history of the private working tree are not published here. Legal terms and privacy text live on the website: [Terms](https://draskan.com/terms/), [Privacy](https://draskan.com/privacy/).

## Key design decisions
Recorded with the reason, as verified in the product: [decisions](decisions/README.md).

## Repository layout
| Path | Contents |
|---|---|
| [architecture/](architecture/README.md) | Context, containers, sync, data path, pacing, media, keys; diagrams as `.mmd`, `.svg` and `.png` |
| [decisions/](decisions/README.md) | Architecture decision records |
| [security/](security/README.md) | Credentials, transport, inbox, retries |
| [testing/](testing/README.md) | Test evidence |
| [demos/](demos/README.md) | Public homepage screenshot |
| [GLOSSARY.md](GLOSSARY.md) | Terms used in these docs |
| [LICENSE](LICENSE), [NOTICE](NOTICE) | License and notices |

## License
Copyright (c) 2026 MACRODARK LLC. All rights reserved. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
