# 08 — Bot access

**Question:** what can each bot reach, and behind which gate? The first diagram shows the gates; the second shows Grok Bot linking and using settings, step by step. An [animated version](diagrams/animated/grok-bot-settings-animated.svg) is on the [repository home](../README.md).

## Gates

<p align="center"><img src="diagrams/08-bot-access.svg" width="879" alt="Every bot channel needs a token made on the Mac and bound to one channel. Grok, Grok Build and Grok Bot can create and edit only their own pending drafts. Grok Bot can also change settings, but only after the creator turns it on by hand, gives it a one-time code, and while Draskan is running. On the iPhone, Grok Bot uses App Intents with its own session and only while Draskan is open. No bot can publish, read keys, or touch the publish lock."></p>

<sub>Files: [SVG](diagrams/08-bot-access.svg) · [PNG](diagrams/08-bot-access.png) · [Mermaid source](diagrams/src/08-bot-access.mmd)</sub>

<details><summary>Mermaid version (rendered by GitHub from the same source)</summary>

```mermaid
%%{init: {"theme":"base","fontFamily":"Arimo, Arial, Helvetica, sans-serif","themeVariables":{"fontFamily":"Arimo, Arial, Helvetica, sans-serif","fontSize":"15px","primaryColor":"#F3F4F6","primaryTextColor":"#111827","primaryBorderColor":"#374151","lineColor":"#4B5563","secondaryColor":"#EDE9FE","tertiaryColor":"#FFFFFF","clusterBkg":"#F9FAFB","clusterBorder":"#6B7280","edgeLabelBackground":"#FFFFFF","titleColor":"#111827"},"flowchart":{"defaultRenderer":"elk","nodeSpacing":12,"rankSpacing":24,"wrappingWidth":120,"padding":4}}}%%
flowchart TB
  accTitle: What each bot can reach
  accDescr: Every bot channel needs a token made on the Mac and bound to one channel. Grok, Grok Build and Grok Bot can create and edit only their own pending drafts. Grok Bot can also change settings, but only after the creator turns it on by hand, gives it a one-time code, and while Draskan is running. On the iPhone, Grok Bot uses App Intents with its own session and only while Draskan is open. No bot can publish, read keys, or touch the publish lock.
  subgraph T["Draskan: what each bot can reach (access gates)"]
    direction TB
    subgraph BOTS["Bots"]
      direction LR
      gk["<b>Grok</b><br/>[Bot]"]:::bot
      gbd["<b>Grok Build</b><br/>[Bot]"]:::bot
      gb["<b>Grok Bot</b><br/>[Bot]"]:::bot
    end
    i1["iPhone code, then session"]:::lbl
    i2["tool calls"]:::lbl
    i3["new drafts as inbox files,<br/>validated on import"]:::lbl
    intents["<b>iPhone App Intents</b><br/>theme, notifications, caps, cache, sync;<br/>session token, app open"]:::app
    tok["<b>Channel token</b><br/>made on the Mac, stored as a hash,<br/>bound to one channel"]:::app
    l4["Grok Bot"]:::lbl
    l5["Grok, Grok Build"]:::lbl
    on["<b>Creator turns the channel on</b><br/>in Connect to Grok, by hand;<br/>Grok Bot can only turn itself off"]:::approve
    code["<b>One-time code</b><br/>creator chooses Yes, gives the code;<br/>10 min, single use, 5 tries"]:::approve
    l6["linked"]:::lbl
    l7["linked, Draskan running"]:::lbl
    drafts["<b>Draft operations</b><br/>create, edit, attach or remove image or video;<br/>own pending drafts only"]:::app
    settings["<b>Settings operations</b><br/>queue order, caps, theme, notifications,<br/>pairing, cache, X keys (write-only)"]:::app
    never["<b>No bot can</b><br/>publish, change the publish lock,<br/>read X keys, buy, invite or sign out"]:::deny
    gb --> i1 --> intents
    BOTS --> i2 --> tok
    BOTS --> i3 --> drafts
    tok --> l4 --> on --> code
    tok --> l5 --> drafts
    code --> l6 --> drafts
    code --> l7 --> settings --> never
  end
  subgraph LEG["Legend"]
    direction LR
    l1["Person"]:::person
    l2["Bot"]:::bot
    l3["Draskan component"]:::app
    l4x["Data store"]:::store
    l5x["External system"]:::ext
    l6x["Person approves"]:::approve
    l7x["Not permitted"]:::deny
    l1 ~~~ l2 ~~~ l3 ~~~ l4x
    l5x ~~~ l6x ~~~ l7x
  end
  T ~~~ LEG
  classDef person fill:#DBEAFE,stroke:#1E3A8A,stroke-width:2px,color:#111827
  classDef bot fill:#EDE9FE,stroke:#5B21B6,stroke-width:2px,color:#111827
  classDef app fill:#DCFCE7,stroke:#166534,stroke-width:2px,color:#111827
  classDef store fill:#F3F4F6,stroke:#374151,stroke-width:1.5px,color:#111827
  classDef ext fill:#FFFFFF,stroke:#4B5563,stroke-width:1.5px,stroke-dasharray:5 4,color:#111827
  classDef approve fill:#FEF3C7,stroke:#92400E,stroke-width:2px,color:#111827
  classDef deny fill:#FEE2E2,stroke:#991B1B,stroke-width:2px,stroke-dasharray:5 4,color:#111827
  classDef lbl fill:#FFFFFF,stroke:#6B7280,stroke-width:1px,color:#111827
  classDef frame fill:#FFFFFF,stroke:#9CA3AF,stroke-width:1px,color:#111827
  class T frame
```

</details>

| Gate | Rule |
|---|---|
| Channel token | Made on the Mac when a bot is switched on in *Connect to Grok*; stored only as its SHA-256; bound to one channel (`grok`, `grok-bot` or `grok-build`). A token of another channel, or a client that claims a different channel, is refused |
| Switch | Every bot is off by default. Only the creator can turn Grok Bot on; Grok Bot can turn itself off. Grok Bot can also switch Grok Build on or off |
| One-time code (Mac) | Shown only after the creator chooses Yes on *Set up with Grok Bot?*: 8 characters, 10 minutes, single use, void after 5 wrong tries, kept in memory as a hash |
| One-time code (iPhone) | Same rule on the phone; it gives Grok Bot a session token, and only the token's hash is stored. Every intent also needs Draskan open in the foreground |
| Draft scope | Draft operations act only on the calling channel's own pending drafts |
| Running app | The tools socket exists only while Draskan runs |

| Operation group | Grok | Grok Build | Grok Bot |
|---|---|---|---|
| Inbox files (new drafts) | yes | yes | yes |
| Create and edit a draft; attach or remove an image or video | yes | yes | yes, after the code |
| Settings: queue order, caps, theme, notifications, pairing, clear cache, bot switches (Grok Bot: itself off only; Grok Build on or off) | no | no | yes, after the code |
| X keys: save or delete, values never returned | no | no | yes, Mac only |
| iPhone App Intents: theme, notifications, caps, clear cache, sync now | no | no | yes, with an iPhone session |
| Publish, publish lock, read keys, purchases, collaborators, sign out | no | no | no |

## Grok Bot links and changes settings

<p align="center"><img src="diagrams/08-bot-settings-sequence.svg" width="716" alt="The creator turns Grok Bot on by hand and chooses Yes to set it up. Draskan shows a one-time code; the creator gives it to Grok Bot, which links with it through a local command the creator approves. Grok Bot can then read and change settings and save X keys without reading them back. A publish request has no tool and is refused. On the iPhone, Grok Bot links with its own code and uses App Intents while Draskan is open."></p>

<sub>Files: [SVG](diagrams/08-bot-settings-sequence.svg) · [PNG](diagrams/08-bot-settings-sequence.png) · [Mermaid source](diagrams/src/08-bot-settings-sequence.mmd)</sub>

<details><summary>Mermaid version (rendered by GitHub from the same source)</summary>

```mermaid
%%{init: {"theme":"base","fontFamily":"Arimo, Arial, Helvetica, sans-serif","themeVariables":{"fontFamily":"Arimo, Arial, Helvetica, sans-serif","fontSize":"14px","actorBkg":"#F3F4F6","actorBorder":"#374151","actorTextColor":"#111827","actorLineColor":"#6B7280","signalColor":"#374151","signalTextColor":"#111827","noteBkgColor":"#FFFFFF","noteTextColor":"#111827","noteBorderColor":"#6B7280","labelBoxBkgColor":"#E5E7EB","labelBoxBorderColor":"#374151","labelTextColor":"#111827","loopTextColor":"#111827","activationBkgColor":"#E5E7EB","activationBorderColor":"#374151","sequenceNumberColor":"#FFFFFF"},"sequence":{"mirrorActors":false,"wrap":true,"width":125,"actorMargin":22,"messageFontSize":14,"noteFontSize":14,"actorFontSize":14,"messageMargin":30,"boxMargin":8,"noteMargin":8}}}%%
sequenceDiagram
  accTitle: Grok Bot links and changes settings
  accDescr: The creator turns Grok Bot on by hand and chooses Yes to set it up. Draskan shows a one-time code; the creator gives it to Grok Bot, which links with it through a local command the creator approves. Grok Bot can then read and change settings and save X keys without reading them back. A publish request has no tool and is refused. On the iPhone, Grok Bot links with its own code and uses App Intents while Draskan is open.
  box rgb(219,234,254) Person
    participant C as Creator
  end
  box rgb(237,233,254) Bots
    participant G as Grok Bot
  end
  box rgb(220,252,231) Trust boundary: creator's devices
    participant M as Draskan desktop
    participant P as Draskan iPhone
  end
  rect rgb(255,255,255)
  Note over C,P: Draskan: Grok Bot links and changes settings (sequence). Solid arrow = request, dashed = reply.
  rect rgb(254,243,199)
    C->>M: turns Grok Bot on and chooses Yes on Set up with Grok Bot (person approves)
    M-->>C: one-time code, 10 min, single use, 5 tries
    C->>G: gives the code in the chat
  end
  G->>M: link with the code (local command on the Mac)
  M-->>G: connected
  G->>M: read settings: queue order, caps, theme, notifications, link state
  M-->>G: current values, no keys and no tokens
  G->>M: set daily cap, queue order or theme (all or nothing)
  M-->>G: applied, caps sync to the iPhone
  G->>M: save X keys
  M-->>G: saved, values never returned
  G->>M: ask to publish a post
  M-->>G: refused: no publish tool exists
  rect rgb(254,243,199)
    C->>P: chooses Yes on Set up with Grok Bot (person approves)
    P-->>C: one-time code for the iPhone
  end
  G->>P: link intent with the code
  P-->>G: session token, only its hash is kept
  G->>P: theme, notifications, caps, clear cache or sync now
  P-->>G: applied while Draskan is open
  end
```

</details>
