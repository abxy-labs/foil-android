# Changelog

## 1.6.0

### New

- New `FoilClient.Instance`. Each instance has its own configuration,
  session and capture limit, so separate parts of your app can use Foil
  without replacing each other's configuration. `FoilClient.shared` is the
  default instance, and the existing `FoilClient` methods use it, so your
  current code works unchanged. Each instance stores its own session and
  queued batches, even when two use the same publishable key, and
  `resetLocalState` clears only that instance's.
- New `limitCapture(view)` on `FoilClient` and `FoilClient.Instance`. Once
  you call it, behavioral capture records only touches, form input and
  keyboard activity inside that view, and only while some of the view is on
  screen. A view scrolled out of sight or hidden pauses capture. Pass `null` to record app-wide again. Device signals
  are unaffected. The client holds the view weakly and keeps the limit when
  you call `configure` again.

### Changed

- `getSession()` and `waitForFingerprint()` now throw
  `FoilError.NotConfigured` (`client.not_configured`) as soon as you call
  `configure`, `destroy` or `resetLocalState` on the same client while they
  wait. They never return a session from the new configuration. Call them
  again after configuring.

## 1.5.0

The first release since 1.2.2. Versions 1.3.0 and 1.4.0 were not published,
so this release includes their changes.

### New

- New `FoilConfiguration` options `clientSessionId` and `clientUserId`, both
  `null` by default. Pass your own session or flow ID and user ID. Foil
  records them on the session, and your backend passes the same values as
  `client_session_id` and `client_user_id` to
  `POST /v1/sessions/:sessionId/evaluate`. Foil rejects the call if the
  session started with other values (with `require_client_claim: true`, also
  if it started without them), so a session ID copied from one app session
  cannot be used with another. To bind a new flow, call `configure` again
  with the new value. `configure` trims both values and throws the new
  `FoilError.InvalidClientIdentifier` (`config.invalid_client_identifier`),
  whose message names the field, when a value is empty or longer than 256
  characters.
- `FoilClient.sessionId` returns the live session ID without waiting. Java
  reads it with `FoilClient.getSessionId()`. Send it to your backend and
  evaluate the session with `POST /v1/sessions/:sessionId/evaluate`. It is
  empty until the first exchange with Foil completes and after `destroy()` or
  `resetLocalState()`.
- New `FoilConfiguration` options, all `true` by default:
  - `enableLocationSignals`: when `false`, the SDK does not read the last
    known location.
  - `enableLoopbackProbes`: when `false`, the SDK skips its probes of local
    services on the device.
  - `enableMotionSignals`: when `false`, the SDK skips its startup motion
    sample. With `enableBehavioralSignals` also off, it registers no motion
    sensor listeners.

### Changed

- The first `getSession()` returns sooner. Collection overlaps the session
  handshake, and the first snapshot batch can return the session token, so
  no separate results request is needed.
- With `enableBehavioralSignals` off, the first snapshot is sent shortly
  after `configure` while the app is in the foreground. A session your
  server evaluates by ID no longer stays `pending` until `getSession()` runs.
- Behavioral batches carry the latest interaction summary and the motion
  recorded so far, so a session your server evaluates by ID scores on the
  same evidence `getSession()` sends.
- Motion sensors, the HTTP client and other startup work run on background
  threads instead of your app's main thread.
- The SDK's encrypted store uses its own Keystore key, so each install starts
  one new session after you upgrade.
- Startup timing marks can be logged for benchmarking with
  `adb shell setprop log.tag.FoilPerf DEBUG`. They are off by default.

### Dependencies and permissions

- The SDK no longer adds the AndroidX Biometric dependency or the
  `USE_BIOMETRIC` and `USE_FINGERPRINT` permissions. It reads biometry status
  only when your app declares `USE_BIOMETRIC`.
- The Play Install Referrer library is now optional, so the SDK no longer
  adds its bind permission. Install referrer fields are read only when your
  app ships the library. The SDK's consumer R8 rules cover it, so minified
  builds need no extra rules.
- The SDK's manifest adds the install-time `DETECT_SCREEN_CAPTURE` and
  `DETECT_SCREEN_RECORDING` permissions. Neither shows a prompt.
- `libfoil_native.so` is aligned to 16 KB pages, as Google Play requires for
  apps that target Android 15 and later.

### Fixed

- An exception in an SDK callback on your app's threads can no longer crash
  your app, and `configure()` never throws.
- The SDK no longer replaces your decor view's
  `OnApplyWindowInsetsListener` or drops touch and editor-action listeners
  your app set.
- The SDK no longer resets hidden API exemptions your app has set.
- The first `getSession()` on Android 6 no longer crashes with
  `NoSuchMethodError` in apps that don't use core library desugaring.
- A `getSession()` or `waitForFingerprint()` in flight when `configure()`,
  `destroy()` or `resetLocalState()` runs now fails at once with
  `client.not_configured` instead of waiting out its timeout.
- The SDK is StrictMode-clean for apps that run `detectAll()` with
  `penaltyDeath()`.
- The published AAR keeps `Modifier.foilFormField`, `Modifier.foilAction`,
  `FoilFormRole`, `FoilActionKind` and `DispatchHealthSnapshot`, which 1.2.2
  left out.

## 1.2.2

- Artifacts are published as `com.usefoil:foil-android` and
  `com.usefoil:foil-android-gms`.
- The public API, package namespace and default endpoint use the Foil name.
  To upgrade from an earlier version, update your dependency coordinates and
  imports.
