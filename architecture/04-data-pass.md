# 04 — Data path

**Question:** how does a draft from a bot become a post on X? Two views: a sequence of messages, drawn top to bottom so every label stays off the lines, and a state machine for the draft's lifecycle. An [animated version](diagrams/animated/draskan-flow-animated.svg) of the main path is on the [repository home](../README.md).

## Sequence of messages

<p align="center"><img src="diagrams/04-data-pass.svg" width="750" alt="A bot writes a draft as an inbox file with its media, or through the local tools module, which creates the text first and attaches media afterwards. Draskan validates the draft before saving it and queues it as pending. A bot may edit a pending draft it created through the tools module. Only the creator presses Publish. Draskan checks the gates in order, uploads the media one by one, then creates the post through X API v2 with the creator's keys. If X returns a post id the post is marked published and then reported to the accounts service. If X refuses, nothing is posted and the draft stays pending. A timeout, a server error or an interrupted create is not retried: the draft is marked uncertain."></p>

<sub>Files: [SVG](diagrams/04-data-pass.svg) · [PNG](diagrams/04-data-pass.png) · [Mermaid source](diagrams/src/04-data-pass.mmd)</sub>

<details><summary>Mermaid version (rendered by GitHub from the same source)</summary>

```mermaid
%%{init: {"theme":"base","fontFamily":"Arimo, Arial, Helvetica, sans-serif","themeVariables":{"fontFamily":"Arimo, Arial, Helvetica, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryTextColor":"#111827","primaryBorderColor":"#374151","lineColor":"#4B5563","secondaryColor":"#EDE9FE","tertiaryColor":"#FFFFFF","clusterBkg":"#F9FAFB","clusterBorder":"#6B7280","edgeLabelBackground":"#FFFFFF","titleColor":"#111827"},"flowchart":{"nodeSpacing":28,"rankSpacing":44,"wrappingWidth":170,"padding":10}}}%%
flowchart TB
  accTitle: From a bot draft to a post on X
  accDescr: A bot writes a draft as an inbox file with its media, or through the local tools module, which creates the text first and attaches media afterwards. Draskan validates the draft before saving it and queues it as pending. A bot may edit a pending draft it created through the tools module. Only the creator presses Publish. Draskan checks the gates in order, uploads the media one by one, then creates the post through X API v2 with the creator's keys. If X returns a post id the post is marked published and then reported to the accounts service. If X refuses, nothing is posted and the draft stays pending. A timeout, a server error or an interrupted create is not retried: the draft is marked uncertain.
  subgraph T["Draskan: from a bot draft to a post on X (sequence of messages)"]
    direction TB
    B["<b>Grok Bot, Grok or<br/>Grok Build</b><br/>[Bot]"]:::bot
    m1["inbox: draft JSON with its media<br/>tools module: text first,<br/>media attached after queueing"]:::lbl
    E["<b>Draskan desktop</b><br/>[Creator's Mac, trust boundary]"]:::app
    m2["validate before saving: schema, media file names,<br/>channel, 25,000 chars, no links, media rules"]:::lbl
    altinv{"invalid or valid?"}:::choice
    rej["invalid: an inbox file is moved to .rejected<br/>with a reason; a tool call gets the error"]:::deny
    q["valid: queued as pending, source = bot channel;<br/>an inbox file is moved to .imported"]:::app
    opt["optional: a pending draft is revised by the creator,<br/>or by the bot that created it through the tools module"]:::lbl
    ed["edit text, attach or remove<br/>image or video"]:::lbl
    upd["updated draft"]:::lbl
    C["<b>Creator</b><br/>[Person]"]:::person
    appr["reviews the draft and presses Publish<br/>(person approves)"]:::approve
    gates["gates in order: account session, keys present, one publish at a time,<br/>shared lock, uncertain hold, 2-min gap, monthly and daily caps,<br/>entitlement; then the shared lock starts"]:::lbl
    X["<b>X API v2</b><br/>[External]"]:::ext
    up["media one by one: POST /2/media/upload (image) or<br/>initialize, append, finalize (video, GIF)"]:::lbl
    mid["media ids; a video waits while X processes it;<br/>the attempt is journaled before create"]:::lbl
    tw["POST /2/tweets with text and media ids,<br/>OAuth 1.0a with the creator's keys"]:::lbl
    altok{"created, refused,<br/>or no clear answer?"}:::choice
    pid["created: post id"]:::lbl
    A["<b>Accounts service</b><br/>[External]"]:::ext
    ref["refused by X: nothing posted, the draft stays<br/>pending with the error (a failed media upload<br/>ends the same way)"]:::deny
    pt["counter: post id and publish time,<br/>plus your two caps (when signed in)"]:::lbl
    pub["marked published, shared lock confirmed"]:::app
    unc["timeout, 5xx or interrupted create: marked<br/>uncertain, not retried, held 10 min,<br/>check the X profile"]:::deny
    nopub["No bot channel has a publish operation."]:::deny
    B --> m1 --> E --> m2 --> altinv
    altinv --> rej
    altinv --> q
    q --> opt --> ed --> upd --> C
    C --> appr --> gates --> up --> X
    X --> mid --> tw --> altok
    altok --> pid
    pid --> pub --> pt --> A
    altok --> ref
    altok --> unc
    ref ~~~ nopub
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

<p align="center"><img src="diagrams/04-draft-states.svg" width="784" alt="A draft enters as an inbox file or is created directly as pending. Invalid files are rejected. A pending draft can be edited or deleted; deleted drafts go to history, then trash. From history a draft is restored to pending or, if it was published, to published; from trash it is restored to history. Only the creator moves a draft to publishing. Publishing ends as published, back to pending when X refused it, or uncertain after a timeout, a server error or an interrupted create. An uncertain draft can be published again after ten minutes."></p>

<sub>Files: [SVG](diagrams/04-draft-states.svg) · [PNG](diagrams/04-draft-states.png) · [Mermaid source](diagrams/src/04-draft-states.mmd)</sub>

<details><summary>Mermaid version (rendered by GitHub from the same source)</summary>

```mermaid
%%{init: {"theme":"base","fontFamily":"Arimo, Arial, Helvetica, sans-serif","themeVariables":{"fontFamily":"Arimo, Arial, Helvetica, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryTextColor":"#111827","primaryBorderColor":"#374151","lineColor":"#4B5563","secondaryColor":"#EDE9FE","tertiaryColor":"#FFFFFF","clusterBkg":"#F9FAFB","clusterBorder":"#6B7280","edgeLabelBackground":"#FFFFFF","titleColor":"#111827"},"flowchart":{"nodeSpacing":28,"rankSpacing":44,"wrappingWidth":170,"padding":10}}}%%
stateDiagram-v2
  accTitle: Draft lifecycle
  accDescr: A draft enters as an inbox file or is created directly as pending. Invalid files are rejected. A pending draft can be edited or deleted; deleted drafts go to history, then trash. From history a draft is restored to pending or, if it was published, to published; from trash it is restored to history. Only the creator moves a draft to publishing. Publishing ends as published, back to pending when X refused it, or uncertain after a timeout, a server error or an interrupted create. An uncertain draft can be published again after ten minutes.
  state "Draskan: draft lifecycle (state machine)" as L {
    InboxFile: Inbox file
    Rejected: Rejected, with a reason file
    Pending: Pending in the queue
    History: In history, deleted
    Trash: In trash
    Publishing: Publishing
    Uncertain: Pending, marked uncertain
    Published: Published on X
    [*] --> InboxFile: bot writes a file
    [*] --> Pending: creator writes, or bot creates it<br/>through the tools module
    InboxFile --> Rejected: fails validation
    InboxFile --> Pending: imported
    Pending --> Pending: edited by the creator, or by<br/>the bot that created it
    Pending --> History: deleted
    Published --> History: deleted
    History --> Published: restored,<br/>was published
    History --> Pending: restored, was<br/>in the queue
    History --> Trash: moved to trash
    Trash --> History: restored
    Trash --> [*]: deleted<br/>forever
    Pending --> Publishing: creator presses<br/>Publish
    Publishing --> Published: X returns<br/>a post id
    Publishing --> Pending: X refused,<br/>nothing posted
    Publishing --> Uncertain: timeout, 5xx or<br/>interrupted create
    Uncertain --> Pending: after 10 minutes<br/>the hold ends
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
  class History,Trash store
  class L frame
```

</details>

Colors follow the legend in the other diagrams: violet is a bot-written file, green is a normal state, amber is the step only a person starts, red marks a rejected or uncertain draft.

## Steps
**1. Arrival.** A local tool writes media first, then writes the JSON as a temporary file and renames it into place, so the importer never reads a half-written draft. Channels include `grok`, `grok-bot` and `grok-build`, plus a legacy inbox root. The `grok-bot` folder is the supported way for Grok Bot to leave a draft. An optional local MCP module can create and edit drafts on the computer; it has no publish tool. Through it a draft is created with its text first and media is attached afterwards, and a bot can edit only a pending draft it created that way.

**2. Import.** The engine scans the inbox on launch, every few seconds, and when it is brought to the front. It ignores a file that was written less than a second ago. The schema name is `draskan.draft/1`. The source field, if present, must match the channel. Text is a string. Media names are plain file names in the same folder (images and video with the types listed in [media](06-media.md)). A missing media file is waited on for a short time, then rejected.

**3. Outcome.** A valid, new draft is moved to an imported folder and queued. A bad draft is moved to a rejected folder with a short reason file. The same draft id is not imported twice; if no id is given, a hash of the file and its media is used.

**4. Queue.** Text is normalized. Links are not allowed. Empty posts are refused. Length is capped at 25,000 characters. Media is stored under a generated name derived from a new post id, not under the inbound file name.

**5. Publish.** The creator confirms. The engine checks, in order: a valid account session when accounts are in use; X keys present; no other publish in flight; the shared post-to-post lock; a hold if a previous create may already have succeeded (ten minutes on the computer; at least the two-minute shared lock on an unpaired iPhone); the two-minute minimum gap; monthly and daily caps; and entitlement (the first 500 published posts are free, then an active subscription is required). When a computer is paired, the iPhone asks the computer to run this path.

**6. X.** Media is uploaded, then the tweet is created. The attempt is journaled before the create call. If X refuses the create, nothing is posted and the draft stays pending with the error; a failed media upload ends the same way. If the create ends in a timeout, a server error or an interruption, the client does not retry it. The post is marked uncertain and held for ten minutes, so it is not published a second time by accident; the creator should check the X profile. When the hold ends the draft returns to pending. Rate-limit and most other retries on media upload are described in [security](../security/README.md).

**7. Done.** On success the post is marked published, its X id is stored, the shared lock is refreshed, and the accounts service is told the post id, the publish time and the creator's two caps (when signed in) so the account counter can move.

**8. Delete and restore.** Deleting a pending or published draft moves it to history. From history it can be restored (to pending, or to published if it had been published) or moved to the trash; from the trash it can be restored to history or deleted forever.
