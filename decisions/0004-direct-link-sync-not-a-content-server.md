# 0004. Sync over an encrypted direct link, not a content server

**Status:** accepted

**Context.** The two devices need a shared queue. A MACRODARK relay that saw posts or keys would contradict decision 0002. The creator already has an iCloud account; using it as a content store would put drafts in a third-party store in clear or would require MACRODARK to design a new end-to-end protocol through CloudKit for every payload.

**Decision.** Pairing and sync use an encrypted direct link between the two devices on the internet. iCloud holds only an encrypted rendezvous record and can wake the link. Application frames on the link are encrypted. Media is checked with a content hash and can be resumed in pieces. Conflicts prefer a post already published on X; otherwise the computer wins.

**Consequences.** Both devices need a path to each other on the internet (IPv6 is required for some cross-network cases, as documented in the product). There is no MACRODARK content relay to fall back on. A long outage backs off the iPhone's full sync passes and probes the socket until the link returns.
