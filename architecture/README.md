# Architecture

These documents describe Draskan as implemented in the product working tree labeled GOLD 0.1.0 (96), reviewed on 2026-12-06 (America/New_York). They do not include product source.

| Doc | Subject |
|---|---|
| [01 — System context](01-system-context.md) | Creators, devices, website, accounts service, X |
| [02 — Containers](02-containers.md) | Desktop engine, iPhone app, local stores, accounts, X |
| [03 — Sync](03-sync.md) | How the iPhone and the computer stay in agreement |
| [04 — Data path](04-data-pass.md) | Inbox to queue to X |
| [05 — Rate limits](05-rate-limits.md) | Spacing, daily and monthly caps, entitlement |
| [06 — Media](06-media.md) | Counts, types, sizes, what the iPhone keeps |
| [07 — Key handling](07-key-handling.md) | Where X credentials live and how they move |

Diagrams are in [diagrams/src](diagrams/src) (Mermaid) and rendered next to them as SVG and PNG. Each diagram in a document matches its `.mmd` source.

The public product site is [draskan.com](https://draskan.com). These documents are written so they do not contradict that site. Where the implementation is more precise than the public copy (for example, the post-to-post lock is a random interval between two and three minutes, and the public site says "2 min between posts"), the implementation is described here and the difference is noted.
