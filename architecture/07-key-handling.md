# 07 — Key handling

```mermaid
flowchart TD
  User[Creator enters their own X credentials] --> PhoneStore[iPhone: device Keychain, not iCloud]
  User --> DeskStore[Computer: encrypted on disk]
  PhoneStore <-->|"only after pairing, over the direct link"| DeskStore
  DeskStore --> X[X API, allowlisted publish endpoints]
  PhoneStore --> X
  Acc[Accounts service] -.->|"stores no X credentials"| DeskStore
```

Draskan does not issue X credentials. The creator pastes their own four OAuth 1.0a values (`apiKey`, `apiSecret`, `accessToken`, `accessSecret`) on a device they own.

**On the computer.** The values are stored encrypted (AES-256-GCM) in a file in the app data directory. They are opened with a master key. By default that master key is a local file with restricted permissions. An optional setting can keep it sealed with the macOS Keychain through Electron `safeStorage`.

**On the iPhone.** The values are stored in the device Keychain, accessible only when the device is unlocked, and not synchronized with iCloud.

**Between the creator's own devices.** After pairing, the two devices can copy the keys across the encrypted direct link, both ways, so the owner can enter them once. Collaborators never send or receive keys and never use the owner's X API credentials.

**What is not a key store.** The accounts service stores no X credentials. It may store an indicator that keys have been entered and a one-way identifier derived from the numeric X user id, so one X account maps to one Draskan account. MACRODARK servers are not used as a key locker.

**Use.** The X client signs requests with those credentials and will only call the allowlisted publish and username endpoints on `api.x.com`. A call to any other URL is refused.
