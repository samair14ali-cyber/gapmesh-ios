# Security Notes

## Fixes applied (v1)

- **C1 (Critical)** - `handleAnnounce`: added `return` after `derivedFromKey != peerID` warning, preventing announcement impersonation from new devices.
- **C2 (Critical)** - `handleMessage`: TTL=0 fallback now requires a previously verified identity matching the peerID prefix.
- **C2-bypass (Critical)** - `handleFileTransfer`: the `else if packet.ttl == 0` branch now also requires a verified identity.
- **C2-signature-branch (Critical)** - `handleFileTransfer`: TTL=0 inside the signature-verification branch now requires a verified identity.
- **C3 (Critical)** - `handleMessage`: for known/verified peers, the packet signature is now re-verified for every message before acceptance.

## Known issues (not yet fixed)

- **H1 (High)** - `handleReceivedPacket` still marks messages as "seen" before signature verification, enabling a targeted denial-of-service on specific message IDs. Fix requires moving `markProcessed` after acceptance in each `handle*` function (manual Xcode edit recommended).
- **M1 (Medium)** - UI does not visually distinguish verified vs. unverified peers (`BitchatPeer` has no `isVerified` field).
- **M3 (Medium)** - `String+sanitized()` does not redact message content; only fingerprints, base64 keys, and peerIDs are filtered.