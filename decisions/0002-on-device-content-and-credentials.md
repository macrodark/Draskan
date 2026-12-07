# 0002. Content and X credentials stay on the creator's devices

**Status:** accepted

**Context.** The product is a bridge to X, not a hosted posting API. Handing MACRODARK the creator's posts or X credentials would make MACRODARK a custodian it is not prepared to be, and would break the public promise on [draskan.com](https://draskan.com/features/) that credentials, drafts and posts stay on the creator's devices.

**Decision.** Drafts, media and X keys are stored on the iPhone and on the computer. The accounts service may receive a post id, a publish time and the two caps for counting, and may store a one-way identifier related to the X user id. It does not receive post text, media or X credentials. iCloud is used only as a rendezvous for pairing.

**Consequences.** Losing a device can lose drafts that were only on that device, unless they had already synced to the other one. Backup of content is the creator's, not MACRODARK's. Sync has to work device to device. The public site's sentence "No server carries your posts or media" is true of post content and media files; the accounts counter is not a content path.
