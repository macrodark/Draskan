# Draskan

**Draskan is a macOS and iPhone app where Grok Bot and the bots Grok and Grok Build write and edit posts for X, a person approves each one, and Draskan publishes it through the X API v2 with the creator's own OAuth 1.0a keys.** Bots can draft, revise and, in the case of Grok Bot, run the app's settings. No bot has a publish operation: every post on X starts with a person pressing Publish.

**Status: pre-release.** Website: [draskan.com](https://draskan.com). Paid plans are described there and are not open for purchase yet. This repository is technical documentation; it does not contain the product source.

<p align="center">
  <img src="architecture/diagrams/animated/draskan-flow-animated.svg" width="880" alt="Animated flow in five stages: a bot writes a draft; Draskan validates it in an inbox folder or through the local tools module; the draft waits as pending in the queue on the creator's Mac; the creator presses Publish; Draskan uploads media and creates the post on X API v2 with the creator's keys.">
</p>
<p align="center"><sub>Animated, 10 s loop; motion stops when reduced motion is on. Static version: <a href="architecture/diagrams/04-data-pass.svg">sequence diagram</a> · <a href="architecture/04-data-pass.md">data path</a>.</sub></p>

## At a glance

| | |
|---|---|
| **What it is** | A local app on the creator's Mac and iPhone that turns drafts from people and bots into posts on X, at a measured pace |
| **Who writes** | The creator, and the bots **Grok Bot**, **Grok** and **Grok Build**, each on its own channel |
| **Who decides** | Only the creator. Publishing is a person pressing Publish in the app; no bot channel can reach it |
| **How it posts** | X API v2 from the creator's device: media upload (images in one call; video and GIF in chunks), then create post. OAuth 1.0a with the creator's own keys |
| **Where content lives** | On the creator's devices. No Macrodark server carries posts, media or X keys |
| **Tested** | iPhone unit tests 428 of 429; desktop 98 of 101 files; Grok bot and tools module 13 of 14 files; accounts Worker 149 of 149. [Detail](#tested-and-not-tested) |
| **Not tested** | A live post on a real X account (every test uses a mock), a run with the real Grok Bot service, Grok Bot saving X keys end to end, the Electron window, a packaged app |

## How the bots, the creator and X work together

| Role | Can do | Cannot do |
|---|---|---|
| **Grok Bot** (`grok-bot` channel) | Write and edit its own pending drafts, attach or remove images and video; read and change settings (queue order, daily and monthly caps, theme, notifications, pairing, cache); save or delete the X keys on the Mac, never read them back; on the iPhone, change settings through App Intents | Publish, change the publish lock, read X keys, buy, invite, sign out, turn itself on |
| **Grok**, **Grok Build** (`grok`, `grok-build`) | Write drafts as inbox files; create and edit their own pending drafts and media through the local tools module | Settings, keys, publishing |
| **Creator** | Everything in the app; the only one who presses Publish; turns each bot channel on and gives Grok Bot its one-time code | — |
| **Draskan** | Validates every draft, keeps the queue, applies spacing and caps, publishes to X when the creator approves | Retry a create on X after a timeout or server error |
| **X API v2** | Receives media and the post, signed with the creator's keys | — |

**How a bot gets in.** Bots reach Draskan in two ways, both on the creator's devices: a JSON file and its media written into the bot's inbox folder, or a local tools module (MCP) that only the owner's account can reach and that is off until the creator switches it on. Every tool call carries a token made on the Mac, stored only as a hash and bound to one channel. Grok Bot's settings access needs three more things: the creator turns Grok Bot on by hand, chooses Yes on *Set up with Grok Bot?*, and gives it a one-time code (10 minutes, single use, 5 tries). On the iPhone, Grok Bot links with its own code and works only while Draskan is open. [Bot access](architecture/08-bot-access.md).

<p align="center">
  <img src="architecture/diagrams/animated/grok-bot-settings-animated.svg" width="880" alt="Animated: Grok Bot sends local commands on the creator's Mac. Four requests appear in turn: editing its own pending draft is applied; changing the daily cap is applied and syncs to the iPhone; saving the X keys works but the values are never read back; a publish request is refused because no publish operation exists.">
</p>
<p align="center"><sub>Animated, 10 s loop. Static version: <a href="architecture/diagrams/08-bot-settings-sequence.svg">sequence diagram</a>.</sub></p>

**One thing to know.** Grok Bot runs in its own service. If the creator asks it to save the X keys, the key values pass through that service on the way to the Mac; typing the keys into Draskan avoids this. Draskan never returns them to any bot, and Grok and Grok Build have no key access. See [decision 0008](decisions/0008-grok-bot-controls-settings-and-writes-keys.md).

## Architecture

| Diagram | Notation | Question it answers |
|---|---|---|
| [System context](architecture/01-system-context.md) | C4 level 1 | Who and what does Draskan talk to? |
| [Containers](architecture/02-containers.md) | C4 level 2, one diagram per device | What runs on the Mac and the iPhone, and how do bots enter? |
| [Sync](architecture/03-sync.md) | Sequence | How do the two devices agree? |
| [Data path](architecture/04-data-pass.md) | Sequence and state machine | How does a bot draft become a post on X? |
| [Key handling](architecture/07-key-handling.md) | Data flow | Where do X keys live and who can write them? |
| [Bot access](architecture/08-bot-access.md) | Access gates and sequence | What can each bot reach, and behind which gate? |

<p align="center">
  <img src="architecture/diagrams/01-system-context.svg" width="760" alt="C4 system context. The creator approves by pressing Publish. Three bots, Grok Bot, Grok and Grok Build, each running in its own service, send drafts and edits to Draskan on the creator's devices as files or local tool calls. Draskan desktop and Draskan iPhone share posts, media and keys over an encrypted direct link. The devices publish to X API v2 over HTTPS with OAuth 1.0a and the creator's keys, send only a post id and publish time to the accounts service, and use iCloud only for an encrypted presence record.">
</p>

Three properties drive the design:
1. **A person approves every post.** Bots and tools prepare; the creator publishes ([decision 0007](decisions/0007-draft-tools-never-publish.md)).
2. **On-device content.** Drafts, media and X keys stay on the creator's iPhone and Mac. The accounts service receives a post id and a publish time, never text, media or keys ([decision 0002](decisions/0002-on-device-content-and-credentials.md)).
3. **One publisher and a measured pace.** When paired, only the Mac publishes. After each post both devices wait 2–3 minutes; default caps are 67 posts a day and 2000 a month ([rate limits](architecture/05-rate-limits.md)).

A create on X that times out or returns a server error is not retried, so a slow network cannot post twice ([decision 0005](decisions/0005-do-not-retry-an-ambiguous-create-on-x.md)).

## Tested and not tested
Runs against the product working tree labeled GOLD 0.1.0 (96), on 2026-12-06 and 2026-12-07 (America/New_York). Tests that call X use a mock; none posted to a live X account. Full notes: [testing](testing/README.md).

| Suite | Result | What it covers |
|---|---|---|
| iPhone unit tests (simulator) | 429 run, 428 passed, 1 failed | Includes the Grok Bot settings intents and session tests. The failure needs a local video harness that was not started |
| Desktop `test-*.js` | 101 files, 98 passed, 3 not passed here | The 3 need Electron, a packaged app or a previous-version baseline |
| Grok bots and tools module | 14 files, 13 passed, 1 not run | Tokens per channel, one-time code link, settings tools, refusal of publish and lock changes, isolation between channels. Not run: the test that installs the real Grok tool |
| Accounts Worker | 149 passed, 0 failed | Accounts, entitlement and counters, no network |
| i18n contract | 7 passed, 0 failed | 672 keys in 7 languages |

**Not tested:** a live post on X; Grok Bot through its real service; Grok Bot saving X keys (the operations are only checked for being present); the Electron window and a packaged, signed app; Windows and Linux builds. Known product issues are listed in the [testing notes](testing/README.md#known-issues).

## Stack
Verified in that working tree:

| Part | Stack |
|---|---|
| Mac | Electron 45.2.3 window over a Node.js engine bound to loopback, arm64; 35 production npm packages, MIT (28) or ISC (7) |
| iPhone | SwiftUI, iOS 17 or later, App Intents; no third-party Swift packages |
| Bots | File inbox (`draskan.draft/1`) per channel; optional local MCP module; iPhone App Intents for Grok Bot |
| X | X API v2, OAuth 1.0a, allowlisted endpoints only |
| Sync | TLS 1.3 direct link with authenticated encryption; iCloud only for an encrypted presence record |
| Accounts | Cloudflare Worker and D1: sign-in, entitlement, publish counter |

## What's not in this repo
Product source, build settings, credentials, provisioning profiles, backups and the private history. Legal text is on the website: [Terms](https://draskan.com/terms/), [Privacy](https://draskan.com/privacy/).

## Repository layout
| Path | Contents |
|---|---|
| [architecture/](architecture/README.md) | Context, containers, sync, data path, pacing, media, keys, bot access; diagrams as Mermaid source, SVG and PNG, plus two animated SVGs |
| [decisions/](decisions/README.md) | Architecture decision records |
| [security/](security/README.md) | Bot access, credentials, transport, inbox, retries |
| [testing/](testing/README.md) | Test evidence and known issues |
| [demos/](demos/README.md) | Public homepage screenshot |
| [GLOSSARY.md](GLOSSARY.md) | Terms used in these docs |

## License
Copyright (c) 2026 MACRODARK LLC. All rights reserved. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
