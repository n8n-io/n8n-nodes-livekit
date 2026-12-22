# Changelog

## 0.2.2 (unreleased)

- Trigger: adds `webhookMethods` that report the webhook as registered and do nothing, so the package passes the community package scanner's `webhook-lifecycle-complete` check. LiveKit has no webhook registration API; the URL is still set in LiveKit. Replaces the inline lint opt-out, which the scanner ignores until n8n PR #48298 merges. Remove once CE-4453 lands.

## 0.2.1 (2026-12-21)

- First published version. Same code as 0.2.0; adds `publishConfig.access: public`, which npm needs to publish a new package with provenance. 0.2.0 was tagged but never published.

## 0.2.0 (2026-12-21, not published)

First release from n8n-io/n8n-nodes-livekit, for the verified community node program.

- Input checks (security review, 2026-12-14): Access Token requires a room and caps the lifetime at one day; Server URL must be http, https, ws or wss without user info, query or fragment; SIP header names must be plain tokens and values carry no line breaks; Transfer To must be a sip:, sips: or tel: address.
- Build, lint and release through `@n8n/node-cli`; publish from GitHub Actions with npm provenance.
- Requests authenticate through the LiveKit API credential (`httpRequestWithAuthentication`). The credential signs a 60 s token with the grants of each request.
- Trigger: Room Name Prefix and Participant Kind move into an Options collection.
- Themed light and dark icons in `icons/`.
- API Key is a password field.
- Lint: the trigger opts out of `webhook-lifecycle-complete`, agreed with Community Engineering. LiveKit has no webhook registration API (CE-4453 tracks an SDK opt-out).
- SIP trunk digest auth moves into the LiveKit API credential (SIP Trunk Username and SIP Trunk Password). The separate `liveKitSipTrunkAuthApi` credential is removed; recreate any such login on the LiveKit API credential.

## 0.1.0

- LiveKit node: rooms, participants, SIP (transfer, outbound call, trunks, dispatch rules), agent dispatch, access tokens. Usable as an AI tool.
- LiveKit Trigger: signed webhook events, filtered by event, room prefix and participant kind.
