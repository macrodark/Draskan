# 01 — System context

**Question:** who and what does Draskan talk to? Notation: C4 level 1. The creator and the bots are actors; Draskan is drawn as the two apps inside the creator's trust boundary.

<p align="center"><img src="diagrams/01-system-context.svg" width="762" alt="The creator and three bots (Grok Bot, Grok and Grok Build) work with Draskan on the creator's Mac and iPhone. Bots write and edit drafts, and Grok Bot can also change settings. Only the creator presses Publish. Draskan then publishes through X API v2 with the creator's own OAuth 1.0a keys. An accounts service handles sign-in, entitlement and a publish counter and never receives keys, text or media; iCloud only carries an encrypted presence record."></p>

<sub>Files: [SVG](diagrams/01-system-context.svg) · [PNG](diagrams/01-system-context.png) · [Mermaid source](diagrams/src/01-system-context.mmd)</sub>

<details><summary>Mermaid version (rendered by GitHub from the same source)</summary>

```mermaid
%%{init: {"theme":"base","fontFamily":"Arimo, Arial, Helvetica, sans-serif","themeVariables":{"fontFamily":"Arimo, Arial, Helvetica, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryTextColor":"#111827","primaryBorderColor":"#374151","lineColor":"#4B5563","secondaryColor":"#EDE9FE","tertiaryColor":"#FFFFFF","clusterBkg":"#F9FAFB","clusterBorder":"#6B7280","edgeLabelBackground":"#FFFFFF","titleColor":"#111827"},"flowchart":{"nodeSpacing":28,"rankSpacing":44,"wrappingWidth":170,"padding":10}}}%%
flowchart TB
  accTitle: Draskan system context
  accDescr: The creator and three bots (Grok Bot, Grok and Grok Build) work with Draskan on the creator's Mac and iPhone. Bots write and edit drafts, and Grok Bot can also change settings. Only the creator presses Publish. Draskan then publishes through X API v2 with the creator's own OAuth 1.0a keys. An accounts service handles sign-in, entitlement and a publish counter and never receives keys, text or media; iCloud only carries an encrypted presence record.
  subgraph T["Draskan: system context (C4 level 1)"]
    direction TB
    creator["<b>Creator</b><br/>[Person]<br/>reviews every draft, can edit it,<br/>and presses Publish"]:::person
    subgraph BOTS["Trust boundary: bots, each in its own service"]
      direction LR
      gb["<b>Grok Bot</b><br/>[Bot]<br/>writes, edits, changes settings"]:::bot
      gk["<b>Grok</b><br/>[Bot]<br/>writes and edits drafts"]:::bot
      gbd["<b>Grok Build</b><br/>[Bot]<br/>writes and edits drafts"]:::bot
    end
    subgraph DEV["Trust boundary: creator's devices"]
      direction LR
      mac["<b>Draskan desktop</b><br/>[macOS app]<br/>the only publisher when paired"]:::app
      ios["<b>Draskan iPhone</b><br/>[iOS app]<br/>publishes only when unpaired"]:::app
      mac <-->|"posts, media, keys over an encrypted direct link"| ios
    end
    subgraph EXT[" "]
      direction LR
      x["<b>X API v2</b><br/>[External]<br/>media upload, create post"]:::ext
      acc["<b>Accounts service</b><br/>[Macrodark]<br/>sign-in, entitlement, counter"]:::ext
      icl["<b>iCloud</b><br/>[Apple]<br/>rendezvous only"]:::ext
    end
    BOTS -->|"draft files or local tool calls: drafts and edits"| DEV
    creator ==>|"approves: presses Publish"| DEV
    DEV -->|"HTTPS, OAuth 1.0a with the creator's keys"| x
    DEV -->|"sign-in, counter; never keys, text or media"| acc
    DEV -.->|"encrypted presence record"| icl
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
  linkStyle 2 stroke:#B45309,stroke-width:3px
```

</details>

| Actor or system | Role | Channel and data |
|---|---|---|
| Creator | Writes, reviews and presses Publish. Owns the X developer keys | The app window on the Mac or the iPhone |
| Grok Bot | Writes and edits its own drafts, changes settings, can save or delete X keys without reading them | `grok-bot` inbox folder; local tools module on the Mac; App Intents on the iPhone |
| Grok, Grok Build | Write and edit their own drafts | `grok` and `grok-build` inbox folders; local tools module on the Mac |
| Draskan desktop | Local engine and window. When paired, the only publisher to X | — |
| Draskan iPhone | Compose, review, mirror; publishes only when unpaired | — |
| X API v2 | Destination of approved posts | HTTPS, OAuth 1.0a with the creator's keys: media upload, create post, one `users/me` read |
| Accounts service | Sign-in, entitlement and a count of real publishes | A post id, a publish time and the two caps; never text, media or keys |
| The creator's iCloud | Rendezvous only | An encrypted presence record; no posts, media or keys |

The accounts service is operated by Macrodark. Content sync does not go through it, and the website does not host the creator's queue. No bot has a publish operation ([decision 0007](../decisions/0007-draft-tools-never-publish.md)).
