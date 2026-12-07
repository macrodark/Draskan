# Glossary

| Term | Meaning in these documents |
|---|---|
| Accounts service | MACRODARK service for sign-in, entitlement and the publish counter. It does not store posts, media or X keys |
| Bot channel | One of `grok`, `grok-bot`, `grok-build`: an inbox folder and a token scope for one bot |
| Baseline / revision | The last agreed content hash of a post, used to decide whether to push, pull or resolve a conflict |
| Create post | The X API call that creates the tweet. It is not retried automatically if the result is unclear |
| Direct link | Encrypted connection between the creator's iPhone and computer, used for sync and, after pairing, for key copy |
| Draft | A post that has not been published yet; also an inbox file before it is imported |
| Entitlement | Permission to publish after the free grant (500 published posts) is used |
| Grok Bot | The bot that can write and edit drafts and, after a one-time code, change settings and write X keys; it cannot publish |
| Inbox | Local folders where draft tools drop JSON and media; imported or rejected on the device |
| MCP module | Optional local tools module on the computer: six draft operations for every bot channel and settings operations for Grok Bot; it cannot publish |
| One-time code | Code the creator gives Grok Bot to link it: 10 minutes, single use, 5 tries |
| Pairing | The one-time process that joins an iPhone to a computer and enables the direct link |
| Publish lock | A shared 2–3 minute wait after a publish, owned by the computer and shown on both devices |
| Rendezvous | Encrypted iCloud record used only so the two devices can find each other |
| Standalone | The iPhone when it is not paired; it can publish by itself |
| Uncertain publish | A create on X that timed out or returned a server error; not retried automatically. The computer blocks that post for ten minutes; an unpaired iPhone keeps the shared lock for at least two minutes |
| X credentials | The creator's four OAuth 1.0a values for the X API |
