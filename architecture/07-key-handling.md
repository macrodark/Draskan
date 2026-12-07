# 07 — Key handling

**Question:** where do the creator's X keys live, who can write them, and who never sees them? Notation: data flow.

<p align="center"><img src="diagrams/07-key-handling.svg" width="750" alt="The creator pastes four OAuth 1.0a values. On the Mac they are stored in an encrypted file; on the iPhone in the Keychain. After pairing they are copied over the encrypted direct link. Grok Bot can save, replace or delete them on the Mac but never read them back, and those values pass through Grok Bot's own service. Grok and Grok Build have no key access. The accounts service never receives keys. Only the device that publishes signs requests to X API v2."></p>

<sub>Files: [SVG](diagrams/07-key-handling.svg) · [PNG](diagrams/07-key-handling.png) · [Mermaid source](diagrams/src/07-key-handling.mmd)</sub>

<details><summary>Mermaid version (rendered by GitHub from the same source)</summary>

```mermaid
%%{init: {"theme":"base","fontFamily":"Arimo, Arial, Helvetica, sans-serif","themeVariables":{"fontFamily":"Arimo, Arial, Helvetica, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryTextColor":"#111827","primaryBorderColor":"#374151","lineColor":"#4B5563","secondaryColor":"#EDE9FE","tertiaryColor":"#FFFFFF","clusterBkg":"#F9FAFB","clusterBorder":"#6B7280","edgeLabelBackground":"#FFFFFF","titleColor":"#111827"},"flowchart":{"nodeSpacing":28,"rankSpacing":44,"wrappingWidth":170,"padding":10}}}%%
flowchart TB
  accTitle: X key handling
  accDescr: The creator pastes four OAuth 1.0a values. On the Mac they are stored in an encrypted file; on the iPhone in the Keychain. After pairing they are copied over the encrypted direct link. Grok Bot can save, replace or delete them on the Mac but never read them back, and those values pass through Grok Bot's own service. Grok and Grok Build have no key access. The accounts service never receives keys. Only the device that publishes signs requests to X API v2.
  subgraph T["Draskan: X key handling (data flow)"]
    direction TB
    creator["<b>Creator</b><br/>[Person]<br/>pastes 4 OAuth 1.0a values"]:::person
    gb["<b>Grok Bot</b><br/>[Bot, own service]<br/>write-only, Mac only;<br/>values pass through its service"]:::bot
    other["<b>Grok, Grok Build</b><br/>[Bots]<br/>no key operation"]:::deny
    subgraph DEV[" "]
      direction LR
      devl["<b>Trust boundary: creator's devices</b>"]:::cap
      dk["<b>Desktop key store</b><br/>[encrypted file on the Mac]"]:::store
      pk["<b>iPhone Keychain</b><br/>[this device only]"]:::store
      dk <-->|"copied after pairing, encrypted direct link"| pk
    end
    x["<b>X API v2</b><br/>[External]"]:::ext
    acc["<b>Accounts service</b><br/>[External]<br/>never receives keys"]:::ext
    creator ==>|"saves keys in Settings"| DEV
    gb -->|"save, replace or delete; values never returned"| dk
    dk -->|"signs requests when the Mac publishes"| x
    pk -->|"signs requests only when unpaired"| x
    DEV ~~~ acc
    other ~~~ DEV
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
  linkStyle 1 stroke:#B45309,stroke-width:3px
```

</details>

Draskan does not issue X credentials. The creator pastes their own four OAuth 1.0a values (`apiKey`, `apiSecret`, `accessToken`, `accessSecret`) on a device they own.

**On the computer.** The values are stored encrypted (AES-256-GCM) in a file in the app data directory. They are opened with a master key. By default that master key is a local file with restricted permissions. An optional setting can keep it sealed with the macOS Keychain through Electron `safeStorage`.

**On the iPhone.** The values are stored in the device Keychain, accessible only when the device is unlocked, and not synchronized with iCloud.

**Between the creator's own devices.** After pairing, the two devices can copy the keys across the encrypted direct link, both ways, so the owner can enter them once. Collaborators never send or receive keys and never use the owner's X API credentials.

**What is not a key store.** The accounts service stores no X credentials. It may store an indicator that keys have been entered and a one-way identifier derived from the numeric X user id, so one X account maps to one Draskan account. MACRODARK servers are not used as a key locker.

**Grok Bot.** On the Mac, Grok Bot can save, replace or delete the four values, but never read them back: the tool returns only whether keys are saved. Grok Bot runs in its own service and sends local commands to the Mac, so the values it saves pass through that service. Grok and Grok Build have no key operation, and the iPhone's App Intents cannot touch keys. See [decision 0008](../decisions/0008-grok-bot-controls-settings-and-writes-keys.md).

**Use.** The X client signs requests with those credentials and will only call the allowlisted publish and username endpoints on `api.x.com`. A call to any other URL is refused.
