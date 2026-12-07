# 03 — Sync

When an iPhone and a computer are paired, they keep a shared queue. The computer is the publisher to X. The iPhone is a mirror and can ask the computer to publish. If the iPhone is not paired, it publishes on its own.

<p align="center"><img src="diagrams/03-sync.svg" width="716" alt="The iPhone finds the paired computer through an encrypted iCloud presence record, opens a TLS 1.3 direct link, and runs a content pass about every eight seconds: deletions first, then iPhone posts, then new desktop posts, then missing media in resumable pieces. Conflicts resolve to the published record, otherwise to the computer."></p>

<sub>Files: [SVG](diagrams/03-sync.svg) · [PNG](diagrams/03-sync.png) · [Mermaid source](diagrams/src/03-sync.mmd)</sub>

<details><summary>Mermaid version (rendered by GitHub from the same source)</summary>

```mermaid
%%{init: {"theme":"base","fontFamily":"Arimo, Arial, Helvetica, sans-serif","themeVariables":{"fontFamily":"Arimo, Arial, Helvetica, sans-serif","fontSize":"14px","actorBkg":"#F3F4F6","actorBorder":"#374151","actorTextColor":"#111827","actorLineColor":"#6B7280","signalColor":"#374151","signalTextColor":"#111827","noteBkgColor":"#FFFFFF","noteTextColor":"#111827","noteBorderColor":"#6B7280","labelBoxBkgColor":"#E5E7EB","labelBoxBorderColor":"#374151","labelTextColor":"#111827","loopTextColor":"#111827","activationBkgColor":"#E5E7EB","activationBorderColor":"#374151","sequenceNumberColor":"#FFFFFF"},"sequence":{"mirrorActors":false,"wrap":true,"width":125,"actorMargin":22,"messageFontSize":14,"noteFontSize":14,"actorFontSize":14,"messageMargin":30,"boxMargin":8,"noteMargin":8}}}%%
sequenceDiagram
  accTitle: iPhone and computer sync
  accDescr: The iPhone finds the paired computer through an encrypted iCloud presence record, opens a TLS 1.3 direct link, and runs a content pass about every eight seconds: deletions first, then iPhone posts, then new desktop posts, then missing media in resumable pieces. Conflicts resolve to the published record, otherwise to the computer.
  box rgb(237,233,254) Bots
    participant B as Grok Bot, Grok or Grok Build
  end
  box rgb(220,252,231) Trust boundary: creator's devices
    participant P as Draskan iPhone
    participant D as Draskan desktop
  end
  box rgb(255,255,255) External
    participant C as iCloud
  end
  rect rgb(255,255,255)
  Note over B,C: Draskan: iPhone and computer sync (sequence). Solid arrow = request, dashed = reply.
  B->>P: draft JSON and media into the iPhone inbox folder
  P->>C: read the encrypted presence record
  C-->>P: computer's address and key fingerprint
  P->>D: open a TLS 1.3 direct link, frames sealed with AES-256-GCM
  loop about every 8 s, or right after a local change (backs off to 15 min when the link is down)
    P->>D: deletions, then iPhone posts with their revision
    D-->>P: new desktop posts
    alt only one side changed
      Note over P,D: that side is sent
    else both sides changed
      Note over P,D: published on X wins, otherwise the computer wins
    end
    P->>D: missing media in 2 MiB resumable pieces, each checked by hash
    D-->>P: thumbnail or light copy for the phone
  end
  end
```

</details>

**Transport.** Sync uses an encrypted direct link between the two devices (TLS 1.3, application frames encrypted with AES-256-GCM). The iPhone initiates. The default listening port on the computer is 47610. The creator's iCloud account is used only as a rendezvous: an encrypted presence record so the two devices can find each other, and a silent push that can wake the link. Posts, media and keys do not travel through iCloud or through the accounts service.

On the iPhone, that internet path is the one that is used. The computer can still listen on a local network for collaborators; that path is not how the paired iPhone syncs.

**When a pass runs.** The iPhone runs a loop for the life of the app: about every eight seconds while the link is up, and immediately after a local change. If the link is down, the loop backs off (from eight seconds up to fifteen minutes) and probes the socket instead of hammering a full pass. A background refresh may be scheduled, and an iCloud presence push can wake the link.

**Agreement.** Each post has a stable UUID. A revision is a hash of the post's content (text, status, publish identity and media checksums), not of keys or paths. If only one side changed since the last shared revision, that side is sent. If the media already matches by checksum, the bytes are not sent again. Media that does need to move is sent in resumable pieces.

**Conflicts.** If both sides changed the same post, a published post on X wins. If the iPhone already published and the computer still has the post pending, the published record is kept. In any other conflict, the computer wins. A published post is not put back in the queue through sync. Identity of a published post (its X id) cannot be changed through sync.

**What is not synced over this link.** MACRODARK account sessions travel through the accounts service, not this link. X keys may travel over this same direct link after pairing, and only between the owner's devices; that path is described in [key handling](07-key-handling.md). Collaborator content is not overwritten by the owner's sync.
