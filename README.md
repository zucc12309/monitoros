# MonitorOS

Turn a Windows PC, MacBook or mini PC into a Smart TV without replacing its OS. Open streaming apps, play local media through mpv, or [use up to four phones as controllers](#games-and-phone-controllers). Switch back to the normal desktop at any time.

**Status:** MVP on macOS (built and tested). Windows support is compile-checked but not yet run on hardware. See [docs/IMPLEMENTATION_STATUS.md](docs/IMPLEMENTATION_STATUS.md) and [docs/TEST_REPORT.md](docs/TEST_REPORT.md).

## Quick start (macOS)

```bash
./scripts/macos/setup.sh
```

```bash
npm run tauri -- dev
```

Release build (`MonitorOS.app` and a DMG in `target/release/bundle/`):

```bash
./scripts/macos/build.sh
```

Unsigned builds open after right-click › Open.

## Quick start (Windows 10/11)

```powershell
./scripts/windows/setup.ps1
./scripts/windows/build.ps1
```

## Using it

| Want to… | Do |
|---|---|
| Move around | Arrow keys / D-pad. **OK** = Enter. **Back** = Esc. **/** = search |
| Leave TV mode | The **Desktop** button in the rail, the tray menu, or **Cmd/Ctrl + Shift + M** (always works) |
| Watch Netflix, Prime, JioHotstar… | Pick the app. It opens full screen inside MonitorOS; use **← MonitorOS** at top-left to come back. If a service won't play protected video there, switch Settings › Playback to **Chrome/Edge app window** |
| Watch free films | **Free**: public-domain films play in MonitorOS's own player |
| Play your files | **Library** › Add folder (MKV/HEVC/subtitles via mpv) |
| Use your iPhone | Settings › iPhone Remote › Start, scan the QR code and approve the phone on the TV. The D-pad moves between titles. On the touchpad, drag to move, tap to click or scroll with two fingers. **Home** returns to MonitorOS. |

## Games and phone controllers

I tested the multiplayer flow with **Mario Kart Wii**. This repository contains the MonitorOS launcher, controller and Dolphin integration, not the game, game assets, texture packs or emulator.

1. Install Dolphin separately. On the TV, open **Games** and use **Locate Dolphin** if prompted. Choose a local game file you own.
2. Choose **Pair a phone**. Connect phones to the same trusted Wi-Fi network, scan the QR code and approve each device on the TV.
3. Tap **Controller** on each phone. Match the player number to the TV lobby, then choose **Play** on the TV. Use **Remove** to free a slot or **Stop game** to end the session.

The [phone controller](apps/remote/src/controller.ts) sends input through the paired remote connection. The [session manager](crates/gaming-core) assigns player slots and reserves them briefly on disconnect. A [local DSU bridge](crates/gamepad-bridge) passes input to Dolphin on the same computer. See the [Games screen](apps/desktop/src/pages/Games.tsx) and [integration tests](crates/gamepad-bridge/tests/fake_dolphin.rs).

Run `npm test` and `cargo test --locked -p gamepad-bridge -p gaming-core` to check pairing, controller layout and input isolation without a game file.

### What plays inside MonitorOS's own player

- Free/public-domain films
- Your files
- Your IPTV playlists
- Direct streams from add-ons you trust

Subscription services are DRM-protected and play through their own web player inside a MonitorOS window (or Chrome). MonitorOS never decrypts, records or bypasses DRM, and never asks for your streaming passwords.

## Repository layout

```text
apps/desktop        React TV UI + Tauri shell (src-tauri)
apps/remote         iPhone PWA (served by the desktop app on your LAN)
packages/contracts  shared types + remote protocol validation
packages/provider-sdk  Stremio add-on protocol, URL guard, registry, ranking
packages/metadata   catalogue rows, Cinemeta, Internet Archive, services, M3U, search
packages/player     playback routing, player state machine, resume rules
crates/*            core, storage (SQLite + event log), media-engine (mpv, library),
                    provider-runtime (guarded egress), remote-server, platform-macos/-windows
tests/{security,e2e}   cross-package security tests, Playwright E2E
docs/               architecture, research, provider spec, security, test report, roadmap
```

## Tests

```bash
npm test
```

```bash
cargo test --workspace
```

```bash
npm run test:e2e
```

## Docs

- [Architecture](docs/ARCHITECTURE.md)
- [Reference research](docs/REFERENCE_RESEARCH.md)
- [Provider spec](docs/PROVIDER_SPEC.md)
- [Security](docs/SECURITY.md)
- [Test report](docs/TEST_REPORT.md)
- [Roadmap](docs/ROADMAP.md)
