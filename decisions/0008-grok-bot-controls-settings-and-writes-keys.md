# 0008. Grok Bot controls settings and can write X keys, never read them

**Status:** accepted

**Context.** Grok Bot is meant to run Draskan for the creator, not only to leave drafts: change the queue order and the caps, the theme and notifications, turn pairing on or off, clear the cache, and set up the X keys. Each of those powers widens what a bot can change. The X keys are the most sensitive value in the app.

**Decision.** On the Mac, Grok Bot (and no other bot) gets the settings operations and a write-only key operation: it can save, replace or delete the creator's X keys, and the result says only whether keys are saved. It can never read them, publish, change the publish lock, buy, invite or sign out. It needs a channel token made on the Mac, the creator switching it on by hand, and a one-time code the creator gives it; it can switch itself off but not on. On the iPhone it gets App Intents for theme, notifications, caps, cache and sync, with a session from its own one-time code and only while Draskan is open; none of those touch keys.

**Consequences.** The creator can let Grok Bot do the whole setup. Grok Bot runs in its own service and reaches the Mac through local commands, so key values it saves pass through that service: that is the one place X keys leave the creator's devices, and it happens only when the creator asks Grok Bot to save them. Typing the keys into Draskan avoids it. Turning Grok Bot off in *Connect to Grok* ends its access. Decision [0007](0007-draft-tools-never-publish.md) still holds.
