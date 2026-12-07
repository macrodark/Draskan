# Architecture

These documents describe Draskan as implemented in the product working tree labeled GOLD 0.1.0 (96), reviewed on 2026-12-06 (America/New_York). They do not include product source.

| Doc | Subject |
|---|---|
| [01 — System context](01-system-context.md) | Creator, Grok Bot, Grok, Grok Build, devices, accounts service, X API v2 |
| [02 — Containers](02-containers.md) | Desktop engine, bot inboxes and tools module, iPhone app and App Intents, stores |
| [03 — Sync](03-sync.md) | How the iPhone and the computer stay in agreement |
| [04 — Data path](04-data-pass.md) | Bot draft to queue to person to X; draft lifecycle |
| [05 — Rate limits](05-rate-limits.md) | Spacing, daily and monthly caps, entitlement |
| [06 — Media](06-media.md) | Counts, types, sizes, what the iPhone keeps |
| [07 — Key handling](07-key-handling.md) | Where X keys live, who can write them |
| [08 — Bot access](08-bot-access.md) | What each bot can reach and behind which gate |

## Diagram conventions
- One question per diagram, stated in its title. C4 for structure, sequence for messages, a state machine for the draft lifecycle.
- The same names everywhere: Creator, Grok Bot, Grok, Grok Build, Draskan desktop, Draskan iPhone, X API v2, Accounts service, iCloud.
- Every arrow says what moves and over which channel. Dashed frames are trust boundaries; amber marks the step a person approves; red marks what no bot can do.
- Legend: blue = person, violet = bot, green = Draskan component, grey = data store, dashed white = external system, amber = person approves, red = not permitted. Dark text on light fills, 4.5:1 contrast or better; the SVG and PNG files carry a white background so they read the same in light and dark mode.
- Sources are in [diagrams/src](diagrams/src) (Mermaid). The SVG and PNG next to them are rendered from those files, and the Mermaid block in each document is the same text.
- [diagrams/animated](diagrams/animated) holds two self-contained animated SVGs (CSS only, no script, no external resource). They stop on their final frame when the viewer asks for reduced motion, and each links its static diagram.

The public product site is [draskan.com](https://draskan.com). These documents are written so they do not contradict that site. Where the implementation is more precise than the public copy (for example, the post-to-post lock is a random interval between two and three minutes, and the public site says "2 min between posts"), the implementation is described here and the difference is noted.
