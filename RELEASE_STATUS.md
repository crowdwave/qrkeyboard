# Release status

Status recorded **2026-12-13**: protocol 4 is deployed at `https://qrkeyboard.com`
(Worker version `d4c9c0b2-f40e-4473-9065-b918d6a23f4e`, SDK snapshot
`/sdk/v1-a3ec241985dfd40c.js`, the manifest's latest; `/v1.js` serves the same
file, and the protocol 3 snapshot `/sdk/v1-5cd229ce2865362b.js` is still served).
Live checks on 2026-12-13 against the hosted origin: the real-Chrome suite passed
15 of 15, including PIN pairing with ML-KEM-768, and the API suite 49 of 49.

Protocol 3 was deployed on 2026-10-21 (Worker version
`3a13b674-a7cb-4772-b454-6e7657f928ba`); its live checks then passed 15 of 15
and 46 of 46, and neoteletext's screen paired through the hosted relay. The
checks on a real phone (`DEPLOY.md` step 5) have not been done for either
release, so the pending-release notes elsewhere stay until they are.

| Behaviour | Checkout | Hosted deployment status |
|---|---|---|
| Live `key` events with `caps: ['keyboard']` | Implemented | Deployed 2026-10-21 |
| Optional PIN pairing | Implemented | Deployed 2026-10-21 |
| Keyboard-only default; Start typing opens a visible editor | Implemented | Updated flow pending deployment |
| Compose-and-send `text` mode | Implemented | Deployed 2026-10-21 |
| Named `action` buttons | Implemented | Deployed 2026-10-21 |
| Application delivery acknowledgements | Implemented | Deployed 2026-10-21 |
| Finish, old-link invalidation, and fresh visitor sessions | Implemented | Deployed 2026-10-21 |
| Protocol 2: per-connection salts, counter nonces, replay rejection | Implemented | Deployed 2026-10-21 |
| PIN attempts counted when pairing starts | Implemented | Deployed 2026-10-21 |
| Dropped phone keeps its place for `rejoinSeconds` (default 5 minutes, 0 to free it at once); Disconnect releases it | Implemented | Deployed 2026-10-21 |
| Phone asks older screens to update | Implemented | Deployed 2026-10-21 |
| Versioned SDK files with SRI (`/sdk/manifest.json`) | Implemented | Deployed 2026-10-21 |
| Message-length budget shown while typing | Implemented | Deployed 2026-10-21 |
| Server QR and provisioning QR only for PIN instances | Implemented | Deployed 2026-10-21 |
| Protocol 3 controls: `layout`, remote / teletext / gamepad presets, key down/up | Implemented | Deployed 2026-10-21 |
| Hosted examples and billboard demos under `/examples/` | Implemented | Deployed 2026-10-21 |
| Configuration hash in the QR and PIN transcript; phone accepts protocol 3 only | Implemented | Deployed 2026-10-21 |
| Closing or reloading the screen page tells the phone to scan again | Implemented | Deployed 2026-10-21 |
| Named `layouts` that follow the screen's `context` | Implemented | Deployed 2026-10-21 |
| Protocol 4: post-quantum PIN pairing (SPAKE2 with ML-KEM-768 from the browser's Web Crypto), 256-bit configuration hash; phone accepts protocols 3 and 4 | Implemented | Deployed 2026-12-13 |

The [starter](examples/index.html) explicitly requests the keyboard and handles
live `key` events. The phone's flow now says **Start typing**, and the starter's
`finish` listener takes effect.

Message and presentation examples describe this release. Protocol 3 is not
compatible with the protocol deployed before it: phones ask screens on an older
SDK to update. Screens
loading `/v1.js` pick up the new SDK on reload; pages that pin a versioned file
must move to a protocol 3 one. Hosting your own receiving page does not update the service.

Protocol 4 is compatible in the other direction: the phone page accepts screens
at protocols 3 and 4, so pages that pin the protocol 3 file keep working. Screens
loading `/v1.js` move to protocol 4 on reload, and their PIN pairing then needs a
phone browser whose Web Crypto offers ML-KEM-768 (Chromium 155 or later on
2026-12-13; not Safari, so no iPhone, nor Firefox or Samsung Internet). Such phones
are told the screen needs a newer browser; pairing without a PIN is unaffected.

Maintainers should update this file with the deployed version/date and actual
live checks after rollout. Also remove the pending-release notes from the README
and quick start once those checks pass. Do not change status merely because local
tests passed. Service rollout instructions are in the private implementation
repository; application developers only need [Deploy your page](DEPLOY.md).
