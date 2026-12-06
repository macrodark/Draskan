# 0005. Do not retry an ambiguous create on X

**Status:** accepted

**Context.** Uploading media is mostly idempotent. Creating a tweet is not. Retrying a create after a timeout or a 5xx response can post the same text twice.

**Decision.** The X client may retry rate-limited or 5xx calls on media upload. It does not retry "Create post" after a 5xx or a timeout. That post is marked uncertain, and the creator is asked to check their X profile before anyone tries again. On the computer, the post cannot be sent again for ten minutes and the shared lock is kept. On an unpaired iPhone, the shared lock is kept for at least the two-minute minimum.

**Consequences.** A post can sit in the queue as uncertain even when X already has it, until the creator checks. That is preferred to a silent duplicate. Media upload retries and processing waits are separate from this rule.
