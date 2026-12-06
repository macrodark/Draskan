# 01 — System context

Draskan is used by one creator, on devices the creator owns. The public site is [draskan.com](https://draskan.com).

```mermaid
flowchart LR
  Creator[Creator] --> Phone[Draskan on iPhone]
  Creator --> Desk[Draskan on computer]
  Phone -->|"encrypted direct link"| Desk
  Phone -.->|"rendezvous only"| iCloud[The creator's iCloud]
  Desk -.->|"rendezvous only"| iCloud
  Desk -->|"accounts and publish count"| Accounts[Accounts service]
  Phone -->|"accounts and publish count"| Accounts
  Desk -->|"publish with the creator's own keys"| X[X]
  Phone -->|"publish only when unpaired"| X
  Bot[Local draft tools] -->|"inbox files or local MCP"| Desk
  Bot -->|"inbox files"| Phone
  Visitor[Anyone] --> Site[draskan.com]
```

| Actor or system | Role in the product |
|---|---|
| Creator | Writes, reviews and confirms Publish. Owns the X developer credentials. |
| Draskan on the computer | Local engine and window. When paired, the only publisher to X. |
| Draskan on the iPhone | Compose, review, mirror, and publish only when unpaired. |
| The creator's iCloud | Pairing rendezvous and presence only. No posts, media or X keys. |
| Accounts service | Sign-in, entitlement and a count of real publishes. No post text, media or X keys. |
| X | Destination of confirmed posts, using the creator's credentials. |
| Local draft tools | May write inbox files (including a Grok Bot channel) or call a local MCP module. They never publish. |

The accounts service is operated by MACRODARK. Content sync does not go through it. The website does not host the creator's queue.
