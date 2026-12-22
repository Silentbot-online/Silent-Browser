# Silent Browser

This repository contains an Electron desktop application and an Android application, together with a web portal. Source availability is not a production release certification. The desktop shell describes:

- A single window UI to control 5 privacy modes: **Tor, I2P, Tails, Mullvad, Brave**
- A **multi-view** layout that embeds multiple `BrowserView`s (2x3 grid)
- Strong Electron defaults (contextIsolation, sandbox) and basic tracker blocking

**Silent Browser** Android source uses Kotlin and Jetpack Compose (Material 3). Some integrations are described below, but the current Gradle configuration has multiple Firebase and Google authentication dependencies commented out. Their availability is not verified.

## Official links and release evidence

- [Website](https://silentbrowser.silentbot.online/)
- [Web portal](https://browser.silentbot.online/)
- [GitHub Actions](https://github.com/Silentbot-online/Silent-Browser/actions) — check the run against the exact source commit.
- [GitHub Releases](https://github.com/Silentbot-online/Silent-Browser/releases) — no published GitHub Release was available at the time of this review.

Version values currently differ by component: the desktop package and root package declare `0.8.0`; the Android Gradle source declares `versionName 30.0` and `versionCode 30`. These are source manifest values, not verified installed versions. Do not assume the website's downloads were built from the current repository, or that they are signed, compatible upgrades. A debug CI result is not production signing or device QA. Publication requires verified exact-commit CI, matching package identity/version, signed artifacts, certificate and SHA-256 evidence, and platform-specific installation/update verification.

## Project feature descriptions (implementation and runtime availability not certified)
- **Zero-Account Instant Browsing**: Anyone can launch and use all browser tabs, privacy modes, tracker blocking, local bookmarks/history, AI Guard, and Silentbot Portal tools immediately without creating an account.
- **5+1 Privacy Engine Modes**: Brave Shield, Tor Onion posture, I2P Garlic isolation, Mullvad Tunnel posture, Tails Amnesic auto-purge mode, and adaptive Dual-Pane Multi-View.
- **Hardened WebView Engine**: Real-time tracker/ad request interception (`TrackerBlocker`), automatic HTTPS upgrades, third-party cookie blocking, User-Agent spoofing presets, multi-tab management, external `http`/`https` `ACTION_VIEW` link handling, and one-tap Forensic Panic Wipe.
- **9 Search Gateways**: Silent Search (endpoint to be verified), DuckDuckGo, Brave Search, Startpage, Ecosia, Google, Yahoo Search, Mojeek ,and Bing.
- **AI Guard (Firebase AI Logic + App Check)**: Structured JSON URL/domain privacy risk audits (`privacyScore`, `riskLevel`, `summary`, `recommendations`) and streaming AI privacy assistant powered by `silebtai-1.8-flash`.
- **Optional Encrypted Cloud Sync & Vault**: Per-device DataStore vault by default, with optional Google Sign-In (Credential Manager) to sync privacy profiles, bookmarks, history, and AI audits across devices via Cloud Firestore, plus pure-Kotlin QR handoff generation and optional Biometric Vault Lock (`BiometricPrompt`).
- **Silentbot Portal Integration**: Live portal health checks, relay node directory, and cross-platform release catalog fetched via Retrofit & Moshi.
  
Important: The project is intentionally shipped as a **shell**. It does **not** bundle or redistribute third-party privacy tools (Tor/I2P/VPN clients/Tails images). Users can add those binaries into `binaries/` and configure them via `.env`.

## Source layout

- [`app/`](app/) — Android application source and Gradle configuration.
- [`desktop/`](desktop/) — Electron desktop package and source; its own `package.json` defines the available scripts.
- [`public/`](public/) — web portal assets.
- [`.github/workflows/`](.github/workflows/) — CI and release validation definitions. A configured workflow is not evidence of a successful run.
- [`docs/`](docs/) and [`ops/`](ops/) — project documentation and operations material.

## User-provided integrations

- **Tor**: place binaries in `binaries/tor/` and implement `TorService.ts` spawn logic.
- **I2P**: place router binaries in `binaries/i2p/` and implement `I2PService.ts`.
- **Mullvad/WireGuard**: integrate via `MullvadService.ts`.
- **Tails**: requires a user-provided image and a virtualization runtime.

## Security notes

- All embedded views are sandboxed and isolated by partition.
- Permissions are denied by default in `SecurityManager`.

