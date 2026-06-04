# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## About

GnirehtetX is an Android app — a fork of [Gnirehtet](https://github.com/Genymobile/gnirehtet) (reverse tethering over USB) that adds app-level internet blocking, custom DNS servers, and auto-stop on disconnect.

## Build Commands

```bash
# Debug build
./gradlew assembleDebug

# Release build (requires app/output.jks + keystore properties in gradle.properties)
./gradlew assembleRelease
# APK: app/build/outputs/apk/release/app-release.apk

# Run unit tests
./gradlew test

# Run instrumented tests (requires connected device/emulator)
./gradlew connectedAndroidTest

# Run a single test class
./gradlew test --tests "com.genymobile.gnirehtet.ExampleUnitTest"
```

## Architecture

**Mixed Java/Kotlin.** The core networking layer is original Gnirehtet Java; all new functionality is Kotlin.

### Core layers

- **`GnirehtetService.java`** — `VpnService` subclass. Creates the VPN interface (VPN address `10.0.0.2`, MTU `0x4000`), starts `Forwarder`, and manages `isRunning`/`isConnected` as static `MutableStateFlow<Boolean>`. Handles connection state messages from `RelayTunnelConnectionStateHandler` (a `Handler` on the main looper).

- **`Forwarder.java`** — Runs two concurrent `ExecutorService` futures: `forwardDeviceToTunnel` (blocking-reads IPv4 packets from the VPN `FileDescriptor`, writes to the relay tunnel) and `forwardTunnelToDevice` (blocking-receives from the relay tunnel, writes to the VPN via `IPPacketOutputStream`). Non-IPv4 packets are silently dropped.

- **Relay tunnel stack** (all Java, bottom-up):
  - `RelayTunnel` — wraps a `LocalSocket` connecting to abstract socket `"gnirehtet"` (the relay server exposed via `adb reverse`). Reads a client ID handshake on connect.
  - `PersistentRelayTunnel` — retry wrapper around `RelayTunnel`: on any I/O error, invalidates the current tunnel and asks `RelayTunnelProvider` for a new one.
  - `RelayTunnelProvider` — manages the lifecycle of a single `RelayTunnel`; notifies `RelayTunnelListener` on connect/disconnect.
  - `RelayTunnelListener` — posts `MSG_RELAY_TUNNEL_CONNECTED` / `MSG_RELAY_TUNNEL_DISCONNECTED` messages to `GnirehtetService`'s handler.

- **`VpnConfiguration.java`** — `Parcelable` passed via Intent from `GnirehtetService.start()`/`GnirehtetActivity` to the service's `onStartCommand`. Carries DNS servers, routes, blocked package names, `stopOnDisconnect`, and `startedByServer`. The `startedByServer` flag is `true` when started via external intent — this controls whether local "overwrite" preferences in `PreferencesManager` take precedence.

- **`domain/Gnirehtet.kt`** — Singleton facade for the UI layer. Builds `VpnConfiguration` by merging intent parameters with user preferences (respecting "overwrite" flags), and delegates start/stop to `GnirehtetService`. Contains the restart-if-running logic used when settings change.

- **`GnirehtetActivity.java`** — Handles external `com.genymobile.gnirehtet.START` / `.STOP` intents (requires `WRITE_SECURE_SETTINGS`). Entry point for automation tools.

### Settings

`BasePreferencesManager` provides a type-safe DSL (`booleanPreference`, `stringPreference`, `enumPreference`, etc.) where each preference is a `Preference<T>` wrapping a `MutableStateFlow` — changes are both persisted to `SharedPreferences` and observed reactively.

`PreferencesManager` extends this with domain logic: changing DNS servers or blocked-app overwrite flags automatically calls `Gnirehtet.restartGnirehtetIfRunning()`. The global `Preferences` lateinit var is initialized in `MainActivity.onCreate` via `ContextUtils.initialize()`.

`PreferencesManager` also handles JSON import/export of all user settings and the blocked-app list.

`BlockedApps` (in `domain/`) is stored separately as a **flat file** (`ContextUtils.AssetsDir/blocked_apps`, one package name per line) — it is *not* in `SharedPreferences`. Changes call `Gnirehtet.restartGnirehtetIfRunning()` directly, bypassing `PreferencesManager`, unless `startedByServer` is true and the overwrite flag is off.

### UI

Jetpack Compose with Navigation Compose. All screens are registered as objects in the `Views` sealed class — entries are discovered via `Views::class.sealedSubclasses` reflection. `Views.getStartView()` handles the setup flow (battery optimizations → notifications permission → main).

### Key data flow

1. User taps start → `Gnirehtet.start()` checks VPN permission → `GnirehtetService.start()` sends foreground service intent
2. `GnirehtetService.onStartCommand()` calls `setupVpn(config)` (builds VPN interface, applies DNS/routes/blocked apps) then `startForwarding()` (connects relay tunnel)
3. `RelayTunnelListener` posts `MSG_RELAY_TUNNEL_CONNECTED`/`DISCONNECTED` messages to `RelayTunnelConnectionStateHandler`, which updates `isConnected` StateFlow and applies stop-on-disconnect logic
4. UI observes `Gnirehtet.isRunning()` and `Gnirehtet.isConnected()` StateFlows

### Fork changes vs original Gnirehtet

The original Gnirehtet did nothing when the relay tunnel dropped — it only set a red failure icon in the notification. These are the meaningful changes this fork introduced:

**Stop on USB disconnect** — the primary fix. Spread across four files:

- `VpnConfiguration.java`: added `stopOnDisconnect` boolean field (and `blockedPackageNames`, `startedByServer`). The field has a mutable `setStopOnDisconnect()` setter so live config can be updated without a full restart.
- `GnirehtetService.java` (`RelayTunnelConnectionStateHandler.handleMessage`): the `MSG_RELAY_TUNNEL_DISCONNECTED` branch now calls `stop(vpnService)` when `lastConfiguration.stopOnDisconnect()` is true, instead of only calling `notifier.setFailure(true)`. Also added `isRunning`/`isConnected` as static `MutableStateFlow<Boolean>` (replacing the old `vpnInterface != null` instance check) so Compose can observe state reactively.
- `PreferencesManager.kt`: `gnirehtetStopOnDisconnect` preference (default `true`) — on by default.
- `domain/Gnirehtet.kt` (`createConfig`): reads `Preferences.shouldStopOnDisconnect()` and passes it into `VpnConfiguration`, respecting the "overwrite" flag when started via external intent.

The disconnect signal path: USB drops → relay TCP socket dies → `RelayTunnelProvider.invalidateTunnel()` → `RelayTunnelListener.notifyRelayTunnelDisconnected()` → `handler.sendEmptyMessage(MSG_RELAY_TUNNEL_DISCONNECTED)` → handler checks `stopOnDisconnect` → `GnirehtetService.stop()` → `close()` tears down the VPN interface.

**Other additions** (not in original): app-level internet blocking via `VpnService.Builder.addDisallowedApplication()` (`BlockedApps.kt`), custom DNS servers (`PreferencesManager.getGnirehtetDnsServers()`), full Compose UI replacing the original minimal Activity, and settings import/export.

### Release signing

Place `app/output.jks` and add to `gradle.properties`:
```
keystore-store-password=...
keystore-key-alias=...
keystore-key-password=...
```
