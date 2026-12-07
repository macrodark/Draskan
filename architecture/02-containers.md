# 02 — Containers

**Question:** what runs on the Mac and on the iPhone, and where do bots enter? Notation: C4 level 2, one diagram per device so each stays readable at the width of this page.

## Draskan desktop (macOS)

<p align="center"><img src="diagrams/02-containers-desktop.svg" width="750" alt="On the creator's Mac, the creator uses the window. Bots reach the local engine through one inbox folder per channel or an optional local tools module that is off until the creator switches it on. The engine holds the queue, keeps the X keys in an encrypted store, and publishes through X API v2 only when the creator presses Publish. It reports post ids, times and the two caps to the accounts service and syncs with the iPhone over an encrypted direct link."></p>

<sub>Files: [SVG](diagrams/02-containers-desktop.svg) · [PNG](diagrams/02-containers-desktop.png) · [Mermaid source](diagrams/src/02-containers-desktop.mmd)</sub>

<details><summary>Mermaid version (rendered by GitHub from the same source)</summary>

```mermaid
%%{init: {"theme":"base","fontFamily":"Arimo, Arial, Helvetica, sans-serif","themeVariables":{"fontFamily":"Arimo, Arial, Helvetica, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryTextColor":"#111827","primaryBorderColor":"#374151","lineColor":"#4B5563","secondaryColor":"#EDE9FE","tertiaryColor":"#FFFFFF","clusterBkg":"#F9FAFB","clusterBorder":"#6B7280","edgeLabelBackground":"#FFFFFF","titleColor":"#111827"},"flowchart":{"nodeSpacing":28,"rankSpacing":44,"wrappingWidth":170,"padding":10}}}%%
flowchart TB
  accTitle: Draskan desktop containers
  accDescr: On the creator's Mac, the creator uses the window. Bots reach the local engine through one inbox folder per channel or an optional local tools module that is off until the creator switches it on. The engine holds the queue, keeps the X keys in an encrypted store, and publishes through X API v2 only when the creator presses Publish. It reports post ids, times and the two caps to the accounts service and syncs with the iPhone over an encrypted direct link.
  subgraph T["Draskan desktop: containers (C4 level 2)"]
    direction TB
    creator["<b>Creator</b><br/>[Person]"]:::person
    subgraph BOTS["Trust boundary: bots, each in its own service"]
      direction LR
      gbd["<b>Grok Build</b><br/>[Bot]"]:::bot
      gb["<b>Grok Bot</b><br/>[Bot]"]:::bot
      gk["<b>Grok</b><br/>[Bot]"]:::bot
    end
    subgraph MAC[" "]
      direction TB
      macl["<b>Trust boundary: creator's Mac</b>"]:::cap
      ui["<b>Window</b><br/>[Electron]<br/>review, edit, Publish"]:::approve
      mcp["<b>Bot tools module</b><br/>[local MCP]<br/>off until switched on"]:::app
      inbox["<b>Inbox folders</b><br/>[files]<br/>one per bot channel"]:::store
      eng["<b>Local engine</b><br/>[Node.js, loopback only]<br/>queue, rules, pacing,<br/>X client, publisher"]:::app
      keys["<b>X key store</b><br/>[encrypted file]"]:::store
      ui -->|"Publish request"| eng
      mcp -->|"draft and settings operations"| eng
      inbox -->|"validated JSON and media"| eng
      eng -->|"opens keys to sign"| keys
    end
      direction LR
      x["<b>X API v2</b><br/>[External]"]:::ext
      acc["<b>Accounts service</b><br/>[External]"]:::ext
      ph["<b>Draskan iPhone</b><br/>[Creator's device]"]:::app
    BOTS ~~~ creator
    creator ==>|"presses Publish"| ui
    BOTS -->|"tool calls, channel token"| mcp
    BOTS -->|"JSON and media files"| inbox
    eng -->|"HTTPS, OAuth 1.0a: media, post"| x
    eng -->|"counter: post id, time, caps"| acc
    eng <-->|"TLS 1.3 direct link"| ph
    eng ~~~ macl
  end
  subgraph LEG["Legend"]
    direction LR
    l1["Person"]:::person
    l2["Bot"]:::bot
    l3["Draskan component"]:::app
    l4["Data store"]:::store
    l5["External system"]:::ext
    l6["Person approves"]:::approve
    l7["Not permitted"]:::deny
    l1 ~~~ l2 ~~~ l3 ~~~ l4
    l5 ~~~ l6 ~~~ l7
  end

  T ~~~ LEG
  classDef person fill:#DBEAFE,stroke:#1E3A8A,stroke-width:2px,color:#111827
  classDef bot fill:#EDE9FE,stroke:#5B21B6,stroke-width:2px,color:#111827
  classDef app fill:#DCFCE7,stroke:#166534,stroke-width:2px,color:#111827
  classDef store fill:#F3F4F6,stroke:#374151,stroke-width:1.5px,color:#111827
  classDef ext fill:#FFFFFF,stroke:#4B5563,stroke-width:1.5px,stroke-dasharray:5 4,color:#111827
  classDef approve fill:#FEF3C7,stroke:#92400E,stroke-width:2px,color:#111827
  classDef deny fill:#FEE2E2,stroke:#991B1B,stroke-width:2px,stroke-dasharray:5 4,color:#111827
  classDef cap fill:none,stroke:none,color:#111827
  classDef frame fill:#FFFFFF,stroke:#9CA3AF,stroke-width:1px,color:#111827
  class T frame
  linkStyle 5 stroke:#B45309,stroke-width:3px
```

</details>

**Window and engine.** An Electron window talks only to a local engine on loopback. The engine holds the queue, the encrypted X keys, the inbox importer, the publisher and the desktop side of the direct link. Production npm dependencies are `bonjour-service` and `qrcode`, plus their transitive tree (35 packages, MIT or ISC).

**Inbox folders.** One folder per bot channel (`grok`, `grok-bot`, `grok-build`). Files are validated on import and moved to an imported or rejected folder; see [data path](04-data-pass.md).

**Bot tools module.** An optional local MCP module, off until the creator switches a bot on in *Connect to Grok*. It has no network port and only the owner's account can reach it. Every call carries a channel token made on the Mac and stored as a hash. It offers six draft operations to every channel and, to Grok Bot only, the settings operations. It has no publish operation. See [bot access](08-bot-access.md).

**X API v2.** Only allowlisted HTTPS endpoints on `api.x.com`: media upload (a single call for images; initialize, append and finalize for video and GIF), create post, and one read of the credential owner's username when keys are saved.

**Accounts service.** A Cloudflare Worker with D1. Clients report a post id, a publish time and the two caps for the account counter.

## Draskan iPhone

<p align="center"><img src="diagrams/02-containers-iphone.svg" width="822" alt="On the creator's iPhone, the creator uses the app. Bots leave drafts in inbox folders in the Files app, and Grok Bot can change settings through App Intents with a session it got from a one-time code, only while Draskan is open. The app keeps the X keys in the device Keychain, publishes through X API v2 only when it is unpaired, and otherwise asks the Mac to publish over the encrypted direct link."></p>

<sub>Files: [SVG](diagrams/02-containers-iphone.svg) · [PNG](diagrams/02-containers-iphone.png) · [Mermaid source](diagrams/src/02-containers-iphone.mmd)</sub>

<details><summary>Mermaid version (rendered by GitHub from the same source)</summary>

```mermaid
%%{init: {"theme":"base","fontFamily":"Arimo, Arial, Helvetica, sans-serif","themeVariables":{"fontFamily":"Arimo, Arial, Helvetica, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryTextColor":"#111827","primaryBorderColor":"#374151","lineColor":"#4B5563","secondaryColor":"#EDE9FE","tertiaryColor":"#FFFFFF","clusterBkg":"#F9FAFB","clusterBorder":"#6B7280","edgeLabelBackground":"#FFFFFF","titleColor":"#111827"},"flowchart":{"nodeSpacing":28,"rankSpacing":44,"wrappingWidth":170,"padding":10}}}%%
flowchart TB
  accTitle: Draskan iPhone containers
  accDescr: On the creator's iPhone, the creator uses the app. Bots leave drafts in inbox folders in the Files app, and Grok Bot can change settings through App Intents with a session it got from a one-time code, only while Draskan is open. The app keeps the X keys in the device Keychain, publishes through X API v2 only when it is unpaired, and otherwise asks the Mac to publish over the encrypted direct link.
  subgraph T["Draskan iPhone: containers (C4 level 2)"]
    direction TB
    creator["<b>Creator</b><br/>[Person]"]:::person
    subgraph BOTS["Trust boundary: bots, each in its own service"]
      direction LR
      gbd["<b>Grok Build</b><br/>[Bot]"]:::bot
      gb["<b>Grok Bot</b><br/>[Bot]"]:::bot
      gk["<b>Grok</b><br/>[Bot]"]:::bot
    end
    subgraph IOS["Trust boundary: creator's iPhone"]
      direction TB
      intents["<b>App Intents</b><br/>[Grok Bot settings]<br/>session token, app open"]:::app
      iinbox["<b>Inbox folders</b><br/>[Files app]<br/>one per bot channel"]:::store
      app["<b>iPhone app</b><br/>[SwiftUI]<br/>queue, review, edit,<br/>Publish; asks the Mac<br/>when paired"]:::approve
      kc["<b>Keychain</b><br/>[this device only]"]:::store
      intents -->|"settings changes"| app
      iinbox -->|"validated JSON and media"| app
      app -->|"reads keys to sign"| kc
    end
      direction LR
      mac["<b>Draskan desktop</b><br/>[Creator's Mac]"]:::app
      x["<b>X API v2</b><br/>[External]"]:::ext
      acc["<b>Accounts service</b><br/>[External]"]:::ext
    BOTS ~~~ creator
    creator ==>|"presses Publish"| app
    gb -->|"link code, then session"| intents
    BOTS -->|"JSON and media files"| iinbox
    app <-->|"TLS 1.3 direct link"| mac
    app -->|"HTTPS, only when unpaired"| x
    app -->|"counter: post id, time, caps"| acc
  end
  subgraph LEG["Legend"]
    direction LR
    l1["Person"]:::person
    l2["Bot"]:::bot
    l3["Draskan component"]:::app
    l4["Data store"]:::store
    l5["External system"]:::ext
    l6["Person approves"]:::approve
    l7["Not permitted"]:::deny
    l1 ~~~ l2 ~~~ l3 ~~~ l4
    l5 ~~~ l6 ~~~ l7
  end

  T ~~~ LEG
  classDef person fill:#DBEAFE,stroke:#1E3A8A,stroke-width:2px,color:#111827
  classDef bot fill:#EDE9FE,stroke:#5B21B6,stroke-width:2px,color:#111827
  classDef app fill:#DCFCE7,stroke:#166534,stroke-width:2px,color:#111827
  classDef store fill:#F3F4F6,stroke:#374151,stroke-width:1.5px,color:#111827
  classDef ext fill:#FFFFFF,stroke:#4B5563,stroke-width:1.5px,stroke-dasharray:5 4,color:#111827
  classDef approve fill:#FEF3C7,stroke:#92400E,stroke-width:2px,color:#111827
  classDef deny fill:#FEE2E2,stroke:#991B1B,stroke-width:2px,stroke-dasharray:5 4,color:#111827
  classDef frame fill:#FFFFFF,stroke:#9CA3AF,stroke-width:1px,color:#111827
  class T frame
  linkStyle 4 stroke:#B45309,stroke-width:3px
```

</details>

**iPhone app.** SwiftUI, iOS 17 or later, iPhone only, system frameworks only. Bots drop files into its inbox folders. Grok Bot can call App Intents for settings with a session it got from a one-time code, and only while Draskan is open. Keys sit in the device Keychain and are not synced with iCloud. When paired with a Mac, the app asks the Mac to publish; when unpaired, it publishes itself.

**On-device stores.** Posts and media live in the app's data directory on each device. The iPhone does not keep heavy originals once the Mac has them: a video is kept as a thumbnail, a large still as a lighter copy.

The website at [draskan.com](https://draskan.com) is static; its account pages talk to the accounts service.
