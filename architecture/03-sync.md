# 03 — Sync

When an iPhone and a computer are paired, they keep a shared queue. The computer is the publisher to X. The iPhone is a mirror and can ask the computer to publish. If the iPhone is not paired, it publishes on its own.

```mermaid
flowchart TD
  Loop[iPhone sync loop: about every 8 seconds, or right after a local change] --> Gate{May a full pass run?}
  Gate -->|link is down: back off, then probe| Probe[Probe the direct link]
  Probe -->|link recovered| Pass
  Gate -->|yes| Pass[One content pass]
  Pass --> Order[Deletions first, then iPhone posts, then new desktop posts]
  Order --> Link[Encrypted direct link]
  CloudKit[iCloud: encrypted presence and pairing only] -.-> Link
  Link --> Rev{Compare each post to the last shared revision}
  Rev -->|only this device changed| Push[Send that side]
  Rev -->|same content| Keep[Keep, do not resend media]
  Rev -->|both changed| Policy{Conflict policy}
  Policy -->|already published on X on the phone, still pending on the computer| PhoneWins[The published record wins]
  Policy -->|any other conflict| DeskWins[The computer wins]
```

**Transport.** Sync uses an encrypted direct link between the two devices (TLS 1.3, application frames encrypted with AES-256-GCM). The iPhone initiates. The default listening port on the computer is 47610. The creator's iCloud account is used only as a rendezvous: an encrypted presence record so the two devices can find each other, and a silent push that can wake the link. Posts, media and keys do not travel through iCloud or through the accounts service.

On the iPhone, that internet path is the one that is used. The computer can still listen on a local network for collaborators; that path is not how the paired iPhone syncs.

**When a pass runs.** The iPhone runs a loop for the life of the app: about every eight seconds while the link is up, and immediately after a local change. If the link is down, the loop backs off (from eight seconds up to fifteen minutes) and probes the socket instead of hammering a full pass. A background refresh may be scheduled, and an iCloud presence push can wake the link.

**Agreement.** Each post has a stable UUID. A revision is a hash of the post's content (text, status, publish identity and media checksums), not of keys or paths. If only one side changed since the last shared revision, that side is sent. If the media already matches by checksum, the bytes are not sent again. Media that does need to move is sent in resumable pieces.

**Conflicts.** If both sides changed the same post, a published post on X wins. If the iPhone already published and the computer still has the post pending, the published record is kept. In any other conflict, the computer wins. A published post is not put back in the queue through sync. Identity of a published post (its X id) cannot be changed through sync.

**What is not synced over this link.** MACRODARK account sessions travel through the accounts service, not this link. X keys may travel over this same direct link after pairing, and only between the owner's devices; that path is described in [key handling](07-key-handling.md). Collaborator content is not overwritten by the owner's sync.
