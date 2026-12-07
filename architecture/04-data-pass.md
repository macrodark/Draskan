# 04 — Data path

**Question:** how does a draft from a bot become a post on X? Two views: a sequence of messages, drawn top to bottom so every label stays off the lines, and a state machine for the draft's lifecycle. An [animated version](diagrams/animated/draskan-flow-animated.svg) of the main path is on the [repository home](../README.md).

## Sequence of messages

<p align="center"><img src="diagrams/04-data-pass.svg" width="749" alt="A bot writes a draft into an inbox folder or through the local tools module. Draskan validates it and queues it as pending. The bot may edit its own pending draft. Only the creator presses Publish. Draskan checks the gates, uploads media and creates the post through X API v2 with the creator's keys, then reports only the post id and time to the accounts service. A timeout or server error on create is not retried."></p>

<sub>Files: [SVG](diagrams/04-data-pass.svg) · [PNG](diagrams/04-data-pass.png) · [Mermaid source](diagrams/src/04-data-pass.mmd)</sub>

<details><summary>Mermaid version (rendered by GitHub from the same source)</summary>

```mermaid
%%{init: {"theme":"base","fontFamily":"Arimo, Arial, Helvetica, sans-serif","themeVariables":{"fontFamily":"Arimo, Arial, Helvetica, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryTextColor":"#111827","primaryBorderColor":"#374151","lineColor":"#4B5563","secondaryColor":"#EDE9FE","tertiaryColor":"#FFFFFF","clusterBkg":"#F9FAFB","clusterBorder":"#6B7280","edgeLabelBackground":"#FFFFFF","titleColor":"#111827"},"flowchart":{"nodeSpacing":28,"rankSpacing":44,"wrappingWidth":170,"padding":10}}}%%
flowchart TB
  accTitle: From a bot draft to a post on X
  accDescr: A bot writes a draft into an inbox folder or through the local tools module. Draskan validates it and queues it as pending. The bot may edit its own pending draft. Only the creator presses Publish. Draskan checks the gates, uploads media and creates the post through X API v2 with the creator's keys, then reports only the post id and time to the accounts service. A timeout or server error on create is not retried.
  subgraph T["Draskan: from a bot draft to a post on X (sequence of messages)"]
    direction TB
    B["<b>Grok Bot, Grok or<br/>Grok Build</b><br/>[Bot]"]:::bot
    m1["draft JSON and media<br/>(inbox file or tools module)"]:::lbl
    E["<b>Draskan desktop</b><br/>[Creator's Mac, trust boundary]"]:::app
    m2["validate: schema, channel, no links,<br/>25,000 chars, media rules"]:::lbl
    altinv{"invalid or valid?"}:::choice
    rej["invalid: file moved to .rejected<br/>with a reason"]:::deny
    q["valid: queued as pending,<br/>source = bot channel"]:::app
    opt["the bot revises its own pending draft"]:::lbl
    ed["edit text, attach or remove<br/>image or video"]:::lbl
    upd["updated draft"]:::lbl
    C["<b>Creator</b><br/>[Person]"]:::person
    appr["reviews the draft and presses Publish<br/>(person approves)"]:::approve
    gates["gates: keys present, shared lock, 2-min gap,<br/>daily and monthly caps, entitlement"]:::lbl
    X["<b>X API v2</b><br/>[External]"]:::ext
    up["POST /2/media/upload (image) or<br/>initialize, append, finalize (video, GIF)"]:::lbl
    mid["media ids"]:::lbl
    tw["POST /2/tweets with text and media ids,<br/>OAuth 1.0a with the creator's keys"]:::lbl
    altok{"created, or timeout or 5xx?"}:::choice
    pid["created: post id"]:::lbl
    A["<b>Accounts service</b><br/>[External]"]:::ext
    pt["post id and publish time"]:::lbl
    pub["published"]:::app
    unc["timeout or 5xx: marked uncertain,<br/>not retried, check the X profile"]:::deny
    nopub["No bot channel has a publish operation."]:::deny
    B --> m1 --> E --> m2 --> altinv
    altinv --> rej
    altinv --> q
    q --> opt --> ed --> upd --> C
    C --> appr --> gates --> up --> X
    X --> mid --> tw --> altok
    altok --> pid
    pid --> pt --> A
    pid --> pub
    altok --> unc
    pub ~~~ nopub
    unc ~~~ nopub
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
  classDef lbl fill:#FFFFFF,stroke:#6B7280,stroke-width:1px,color:#111827
  classDef choice fill:#F3F4F6,stroke:#374151,stroke-width:1.5px,color:#111827
  classDef frame fill:#FFFFFF,stroke:#9CA3AF,stroke-width:1px,color:#111827
  class T frame
```

</details>

## Draft lifecycle

<p align="center"><img src="diagrams/04-draft-states.svg" width="801" alt="A draft enters as an inbox file or is created directly as pending. Invalid files are rejected. A pending draft can be edited or deleted. Only the creator moves it to publishing. Publishing ends as published, back to pending when X refused it, or uncertain after a timeout or server error until the creator checks X."></p>

<sub>Files: [SVG](diagrams/04-draft-states.svg) · [PNG](diagrams/04-draft-states.png) · [Mermaid source](diagrams/src/04-draft-states.mmd)</sub>

<details><summary>Mermaid version (rendered by GitHub from the same source)</summary>

```mermaid
%%{init: {"theme":"base","fontFamily":"Arimo, Arial, Helvetica, sans-serif","themeVariables":{"fontFamily":"Arimo, Arial, Helvetica, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryTextColor":"#111827","primaryBorderColor":"#374151","lineColor":"#4B5563","secondaryColor":"#EDE9FE","tertiaryColor":"#FFFFFF","clusterBkg":"#F9FAFB","clusterBorder":"#6B7280","edgeLabelBackground":"#FFFFFF","titleColor":"#111827"},"flowchart":{"nodeSpacing":28,"rankSpacing":44,"wrappingWidth":170,"padding":10}}}%%
stateDiagram-v2
  accTitle: Draft lifecycle
  accDescr: A draft enters as an inbox file or is created directly as pending. Invalid files are rejected. A pending draft can be edited or deleted. Only the creator moves it to publishing. Publishing ends as published, back to pending when X refused it, or uncertain after a timeout or server error until the creator checks X.
  state "Draskan: draft lifecycle (state machine)" as L {
    InboxFile: Inbox file
    Rejected: Rejected, with a reason file
    Pending: Pending in the queue
    Trash: In trash
    Publishing: Publishing
    Uncertain: Pending, marked uncertain
    Published: Published on X
    [*] --> InboxFile: bot writes a file
    [*] --> Pending: creator writes, or bot creates it through the tools module
    InboxFile --> Rejected: fails validation
    InboxFile --> Pending: imported
    Pending --> Pending: edited by the creator, or by the bot that wrote it
    Pending --> Trash: deleted
    Pending --> Publishing: creator presses Publish
    Publishing --> Published: X returns a post id
    Publishing --> Pending: X refused, nothing posted
    Publishing --> Uncertain: timeout or 5xx on create
    Uncertain --> Pending: creator checks X, hold ends
    Published --> [*]
    Rejected --> [*]
  }
  classDef bot fill:#EDE9FE,stroke:#5B21B6,stroke-width:2px,color:#111827
  classDef app fill:#DCFCE7,stroke:#166534,stroke-width:2px,color:#111827
  classDef approve fill:#FEF3C7,stroke:#92400E,stroke-width:2px,color:#111827
  classDef deny fill:#FEE2E2,stroke:#991B1B,stroke-width:2px,color:#111827
  classDef store fill:#F3F4F6,stroke:#374151,stroke-width:1.5px,color:#111827
  classDef frame fill:#FFFFFF,stroke:#9CA3AF,color:#111827
  class InboxFile bot
  class Pending,Published app
  class Publishing approve
  class Rejected,Uncertain deny
  class Trash store
  class L frame
```

</details>

Colors follow the legend in the other diagrams: violet is a bot-written file, green is a normal state, amber is the step only a person starts, red marks a rejected or uncertain draft.

## Steps
**1. Arrival.** A local tool writes media first, then writes the JSON as a temporary file and renames it into place, so the importer never reads a half-written draft. Channels include `grok`, `grok-bot` and `grok-build`, plus a legacy inbox root. The `grok-bot` folder is the supported way for Grok Bot to leave a draft. An optional local MCP module can create and edit drafts on the computer; it has no publish tool.

**2. Import.** The engine scans the inbox on launch, every few seconds, and when it is brought to the front. It ignores a file that was written less than a second ago. The schema name is `draskan.draft/1`. The source field, if present, must match the channel. Text is a string. Media names are plain file names in the same folder (images and video with the types listed in [media](06-media.md)). A missing media file is waited on for a short time, then rejected.

**3. Outcome.** A valid, new draft is moved to an imported folder and queued. A bad draft is moved to a rejected folder with a short reason file. The same draft id is not imported twice; if no id is given, a hash of the file and its media is used.

**4. Queue.** Text is normalized. Links are not allowed. Empty posts are refused. Length is capped at 25,000 characters. Media is stored under a generated name derived from a new post id, not under the inbound file name.

**5. Publish.** The creator confirms. The engine checks, in order: a valid account session when accounts are in use; X keys present; no other publish in flight; the shared post-to-post lock; a hold if a previous create may already have succeeded (ten minutes on the computer; at least the two-minute shared lock on an unpaired iPhone); the two-minute minimum gap; monthly and daily caps; and entitlement (the first 500 published posts are free, then an active subscription is required). When a computer is paired, the iPhone asks the computer to run this path.

**6. X.** Media is uploaded, then the tweet is created. If creating the post fails with a server error or a timeout, the client does not retry that create automatically. The post is marked uncertain so it is not published a second time by accident. Rate-limit and most other retries on media upload are described in [security](../security/README.md).

**7. Done.** On success the post is marked published, its X id is stored, the shared lock is refreshed, and the accounts service is told the post id and the publish time so the account counter can move.
