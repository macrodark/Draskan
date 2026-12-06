# 05 — Rate limits

The public site states pacing as "2 min between posts · 67 / day · 2000 / month" ([features](https://draskan.com/features/)). The implementation matches those defaults and is slightly more specific on the spacing.

**Spacing.** There is a minimum gap of two minutes between posts. On top of that, after any publish on either device, both devices are locked for one random interval between two and three minutes. The computer owns that lock and the iPhone displays it. A publish that fails without posting rolls the lock back. If a create on X may already have succeeded, the post is not retried automatically and the creator is asked to check their X profile. On the computer (including when a paired iPhone asked it to publish), that post cannot be sent again for ten minutes. On an unpaired iPhone, the shared lock is kept for at least the two-minute minimum; the phone does not apply a separate ten-minute timer.

**Daily and monthly caps.** Defaults are 67 posts a day and 2000 a month. The creator can change them in the app. The daily count cuts over at 19:00 America/New_York; unused daily allowance can carry into the next day. The monthly count cuts over at 00:00 America/New_York on the first of the month. When the creator is signed in, the account-level counter (real publishes, across devices) is what the header shows.

**Entitlement.** The first 500 published posts are free, as the [pricing page](https://draskan.com/pricing/) also states. After that, publishing requires an active subscription. Creating or queuing a post does not consume that grant once the creator is signed in; a real publish does. The same pricing page states that plans are not available for purchase yet. This repository does not add prices or offer terms beyond what that page already publishes.

**Other limits that affect sync, not posting cadence.** At most 25 deletions from the iPhone are applied in one minute; further deletions are refused for that minute and retried later. Staged media on the computer is capped at 16 GiB.
