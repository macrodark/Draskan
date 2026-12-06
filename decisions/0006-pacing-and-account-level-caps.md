# 0006. Pacing and account-level caps

**Status:** accepted

**Context.** The product is for creators who post on their own cadence, not for burst posting. Daily and monthly limits need to mean the same thing on both devices and, when the creator is signed in, across every device on the account.

**Decision.** After each publish, both devices wait at least two minutes, and a shared lock of two to three minutes (chosen at random) is applied. Default caps are 67 posts a day and 2000 a month, with the daily cut at 19:00 America/New_York and unused daily allowance carried forward. When the creator is signed in, real publishes are counted on the account, not "posts created." The first 500 published posts are free; after that an active subscription is required. The [public pricing page](https://draskan.com/pricing/) states that plans are not for sale yet.

**Consequences.** The public site's "2 min between posts" is the minimum gap; the extra random lock is visible in the app as a 2–3 minute wait. Caps can be changed by the creator. Entitlement follows the account once the creator is signed in.
