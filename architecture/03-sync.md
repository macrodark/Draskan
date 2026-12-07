# 03 — Sync

When an iPhone and a computer are paired, they keep a shared queue. The computer is the publisher to X. The iPhone is a mirror and can ask the computer to publish. If the iPhone is not paired, it publishes on its own.

<p align="center"><img src="diagrams/03-sync.svg" width="580" alt="The computer writes an encrypted presence record to iCloud. The iPhone first tries its saved addresses and opens a TLS 1.3 direct link; only if none answers does it read the presence record and meet the computer. Every pass starts with the computer's snapshot. Deletions go first, then the iPhone's own posts, then new desktop posts. For each post, one side is sent or the published record, otherwise the computer, wins; media goes in resumable pieces before the post record. A check runs about every eight seconds and a full pass runs when something changed."></p>

<sub>Files: [SVG](diagrams/03-sync.svg) · [PNG](diagrams/03-sync.png) · [Mermaid source](diagrams/src/03-sync.mmd)</sub>

<details><summary>Mermaid version (rendered by GitHub from the same source)</summary>

```mermaid
%%{init: {"theme":"base","fontFamily":"Arimo, Arial, Helvetica, sans-serif","themeVariables":{"fontFamily":"Arimo, Arial, Helvetica, sans-serif","fontSize":"14px","primaryColor":"#F3F4F6","primaryTextColor":"#111827","primaryBorderColor":"#374151","lineColor":"#4B5563","secondaryColor":"#EDE9FE","tertiaryColor":"#FFFFFF","clusterBkg":"#F9FAFB","clusterBorder":"#6B7280","edgeLabelBackground":"#FFFFFF","titleColor":"#111827"},"flowchart":{"nodeSpacing":28,"rankSpacing":44,"wrappingWidth":330,"padding":10}}}%%
flowchart TB
  accTitle: iPhone and computer sync
  accDescr: The computer writes an encrypted presence record to iCloud. The iPhone first tries its saved addresses and opens a TLS 1.3 direct link; only if none answers does it read the presence record and meet the computer. Every pass starts with the computer's snapshot. Deletions go first, then the iPhone's own posts, then new desktop posts. For each post, one side is sent or the published record, otherwise the computer, wins; media goes in resumable pieces before the post record. A check runs about every eight seconds and a full pass runs when something changed.
  subgraph T["Draskan: iPhone and computer sync (sequence of messages, top to bottom)"]
    direction TB
    s1["<b>1 · Grok Bot, Grok or Grok Build → Draskan iPhone</b><br/>draft JSON and media into the iPhone inbox folder"]:::bot
    s2["<b>2 · Draskan desktop → iCloud</b><br/>write the encrypted presence record (fingerprint, port, addresses)"]:::app
    s3["<b>3 · Draskan iPhone → Draskan desktop</b><br/>open a TLS 1.3 direct link to a saved address"]:::app
    d1{"a saved address answers?"}:::choice
    s4["<b>4 · Draskan iPhone → iCloud</b><br/>read the encrypted presence record"]:::app
    s5["<b>5 · iCloud → Draskan iPhone</b><br/>fresh addresses and key fingerprint"]:::ext
    s6["<b>6 · Draskan iPhone and Draskan desktop</b><br/>tries the fresh addresses, then both sides dial at once; TLS 1.3 link"]:::app
    s7["<b>7 · Both devices</b><br/>frames sealed with AES-256-GCM"]:::note
    s8["<b>8 · Repeating check, about every 8 s</b><br/>full pass when something changed (backs off to 15 min when the link is down)"]:::note
    s9["<b>9 · Draskan iPhone → Draskan desktop</b><br/>ask for the snapshot"]:::app
    s10["<b>10 · Draskan desktop → Draskan iPhone</b><br/>posts, settings, counter"]:::app
    s11["<b>11 · Order of the pass</b><br/>deletions, then iPhone posts, then new desktop posts"]:::note
    d2{"one side changed<br/>or both?"}:::choice
    s12a["only one side changed:<br/>that side is sent"]:::note
    s12b["both sides changed: published on X wins,<br/>otherwise the computer wins"]:::note
    s13["<b>12 · Draskan iPhone → Draskan desktop</b><br/>media in 2 MiB resumable pieces, then the post record"]:::app
    s14["<b>13 · Draskan desktop → Draskan iPhone</b><br/>thumbnail, light copy or original for a pulled post"]:::app
    s1 ~~~ s2 ~~~ s3 --> d1
    d1 -->|"yes"| s7
    d1 -->|"no"| s4 --> s5 --> s6 --> s7
    s7 --> s8 --> s9 --> s10 --> s11 --> d2
    d2 --> s12a --> s13
    d2 --> s12b --> s13
    s13 --> s14
  end
  subgraph LEG["Legend"]
    direction LR
    l2["Bot"]:::bot
    l3["Draskan component"]:::app
    l5["External system"]:::ext
    l2 ~~~ l3 ~~~ l5
  end
  T ~~~ LEG
  classDef person fill:#DBEAFE,stroke:#1E3A8A,stroke-width:2px,color:#111827
  classDef bot fill:#EDE9FE,stroke:#5B21B6,stroke-width:2px,color:#111827
  classDef app fill:#DCFCE7,stroke:#166534,stroke-width:2px,color:#111827
  classDef ext fill:#FFFFFF,stroke:#4B5563,stroke-width:1.5px,stroke-dasharray:5 4,color:#111827
  classDef note fill:#F3F4F6,stroke:#374151,stroke-width:1.5px,color:#111827
  classDef choice fill:#F3F4F6,stroke:#374151,stroke-width:1.5px,color:#111827
  classDef frame fill:#FFFFFF,stroke:#9CA3AF,stroke-width:1px,color:#111827
  class T frame
```

</details>

**Transport.** Sync uses an encrypted direct link between the two devices (TLS 1.3, application frames encrypted with AES-256-GCM). The iPhone initiates: it tries the addresses it already knows first, and reads the presence record only if none answers. The default listening port on the computer is 47610. The creator's iCloud account is used only as a rendezvous: an encrypted presence record so the two devices can find each other, and a silent push that can wake the link. Posts, media and keys do not travel through iCloud or through the accounts service.

On the iPhone, that internet path is the one that is used. The computer can still listen on a local network for collaborators; that path is not how the paired iPhone syncs.

**When a pass runs.** The iPhone runs a loop for the life of the app: about every eight seconds while the link is up, and immediately after a local change. If the link is down, the loop backs off (from eight seconds up to fifteen minutes) and probes the socket instead of hammering a full pass. A background refresh may be scheduled, and an iCloud presence push can wake the link.

**Agreement.** Each post has a stable UUID. A revision is a hash of the post's content (text, status, publish identity and media checksums), not of keys or paths. If only one side changed since the last shared revision, that side is sent. If the media already matches by checksum, the bytes are not sent again. Media that does need to move is sent in resumable pieces.

**Conflicts.** If both sides changed the same post, a published post on X wins. If the iPhone already published and the computer still has the post pending, the published record is kept. In any other conflict, the computer wins. A published post is not put back in the queue through sync. Identity of a published post (its X id) cannot be changed through sync.

**What is not synced over this link.** MACRODARK account sessions travel through the accounts service, not this link. X keys may travel over this same direct link after pairing, and only between the owner's devices; that path is described in [key handling](07-key-handling.md). Collaborator content is not overwritten by the owner's sync.
