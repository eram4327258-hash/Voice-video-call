# A7Call Lite
Minimal browser-based voice/video calling prototype for iPhone 5s Safari (iOS 12.5.8) and Android Chrome.

## Publish with GitHub Pages
1. Create a GitHub repository named `a7call-lite`.
2. Upload `index.html` to the repository root.
3. Open **Settings → Pages**.
4. Choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Open the HTTPS Pages address on both phones.
6. Allow camera/microphone access. Each phone gets a call ID. Share IDs, enter the other ID, then choose Voice call or Video call.

## Important limitations
- This is an initial prototype, not a verified working product. Test on the actual iPhone 5s.
- Uses PeerJS 1.3.2 from a CDN and PeerJS's public signalling service. Availability and privacy are not guaranteed.
- Direct WebRTC may fail on restrictive networks without TURN relay. No unlimited free relay can be promised.
- Both browser pages must remain open. Background/locked-screen calls are not supported.
- Use only for non-sensitive testing until the signalling infrastructure and security have been reviewed.
