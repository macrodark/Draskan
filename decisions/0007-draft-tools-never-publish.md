# 0007. Draft tools never publish

**Status:** accepted

**Context.** Grok, Grok Bot and similar tools can prepare a post. If they could also publish, the "never auto-post" rule on [draskan.com](https://draskan.com) would be false, and X keys would have to be shared with those tools.

**Decision.** Those tools may write a draft into a local inbox folder, or, on the computer, call a local MCP module that can create or edit a draft and attach media. None of those tools has a publish action. The creator reviews and publishes in Draskan.

**Consequences.** A draft can be rejected or edited before it goes out. Inbox files are imported on the device, not uploaded to MACRODARK. The MCP module is off until the creator turns it on, and every call carries a token bound to one channel. Draft operations never receive the keys. Grok Bot can write keys but not read them; see [decision 0008](0008-grok-bot-controls-settings-and-writes-keys.md).
