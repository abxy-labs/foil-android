# Foil Android SDK

Foil is a native Android SDK for collecting encrypted device, app,
runtime, and behavioral signals that help your backend make risk decisions for
signup, login, checkout, account recovery, and other sensitive flows.

The public Android package is distributed through Maven Central as protected
binary AAR artifacts. Source code, private symbol mappings, native symbols,
and internal build artifacts are retained privately.

## Packages

| Artifact | Required | Description |
| --- | --- | --- |
| `com.usefoil:foil-android` | Yes | Core Foil Android SDK. |
| `com.usefoil:foil-android-gms` | No | Optional Google ecosystem helpers for apps that already ship Google Play Services. |

## What's new in 1.6.0

- New `FoilClient.Instance`. Each instance has its own configuration,
  session and capture limit, so separate parts of your app can use Foil
  without replacing each other's configuration. `FoilClient.shared` is the
  default instance, and the existing `FoilClient` methods use it.
- New `limitCapture(view)` records behavioral signals only inside one view
  while it is on screen. See [Limit capture to a view](#limit-capture-to-a-view).
- `getSession()` and `waitForFingerprint()` throw `FoilError.NotConfigured`
  as soon as you call `configure`, `destroy` or `resetLocalState` on the same
  client while they wait. They never return a session from the new
  configuration.

## Requirements

- Android 6.0 Marshmallow / API 23+
- Kotlin 1.9+
- Android Gradle Plugin 8.2+
- Java 17 toolchain
- A Foil publishable key, starting with `pk_live_` or `pk_test_`

## Installation

Add Maven Central and Google to dependency resolution:

```kotlin
// settings.gradle.kts
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
    }
}
```

Add the SDK dependency:

```kotlin
// app/build.gradle.kts
dependencies {
    implementation("com.usefoil:foil-android:1.6.0")
}
```

If your app already uses Google Play Services and wants the optional Google
continuity helpers, add:

```kotlin
dependencies {
    implementation("com.usefoil:foil-android-gms:1.6.0")
}
```

## Quick Start

Configure Foil once from your `Application`:

```kotlin
import android.app.Application
import com.usefoil.foil.FoilClient
import com.usefoil.foil.FoilConfiguration

class MyApp : Application() {
    override fun onCreate() {
        super.onCreate()

        FoilClient.configure(
            context = this,
            configuration = FoilConfiguration(
                publishableKey = "pk_live_your_publishable_key",
            ),
        )
    }
}
```

When the user performs a sensitive action, request a sealed session handoff
and send it to your backend with the rest of the action payload:

```kotlin
import androidx.lifecycle.lifecycleScope
import com.usefoil.foil.FoilClient
import kotlinx.coroutines.launch

fun submitSignup() {
    lifecycleScope.launch {
        val handoff = FoilClient.getSession()

        api.signup(
            SignupRequest(
                email = email,
                password = password,
                foilSessionId = handoff.sessionId,
                foilSealedToken = handoff.sealedToken,
            ),
        )
    }
}
```

Your server verifies the sealed token with Foil and decides whether to
allow, challenge, review, or deny the action. Do not make trust decisions in
the app itself.

## Configuration

```kotlin
val config = FoilConfiguration(
    publishableKey = "pk_live_your_publishable_key",
    enableBehavioralSignals = true,
    enableCloudIdentifier = false,
    enableAutoAttachTouches = false,
    lockAgainstExternalDebuggers = false,
    apiEndpoint = "https://api.usefoil.com",
    initialPath = "/checkout",
)

FoilClient.configure(context, config)
```

| Option | Default | Description |
| --- | --- | --- |
| `publishableKey` | Required | Your client-side Foil key. Must start with `pk_live_` or `pk_test_`. Secret keys are rejected. |
| `enableBehavioralSignals` | `true` | Captures native lifecycle, navigation, viewport, scroll, form, clipboard, selection, motion, and touch behavior. |
| `enableCloudIdentifier` | `false` | Enables an optional cloud continuity hint when the optional GMS helper is present and available. |
| `enableAutoAttachTouches` | `false` | Automatically attaches touch dynamics to resumed activities. Leave off if you attach touches manually. |
| `lockAgainstExternalDebuggers` | `false` | Optional production hardening that can block debugger/profiler attachment while the app is running. Test carefully before enabling. |
| `apiEndpoint` | Production API | Override only for development or private deployments. |
| `initialPath` | `null` | Optional route attached to the first session document. Do not include query strings or sensitive values. |
| `clientSessionId` | `null` | Your own ID for the app session or flow, such as a checkout ID. Foil records it on the session so your backend can prove the session ID came from this app session. See [Bind the session to your flow](#bind-the-session-to-your-flow). |
| `clientUserId` | `null` | Your own ID for the signed-in user. Foil records it on the session so your backend can prove the session ID came from this user's app session. |

Runtime integrity and anti-tamper collection is always enabled. It is part of
the baseline SDK behavior rather than an app-side integration option.

## Session Handoff

`getSession()` returns a `SessionHandoff`:

```kotlin
data class SessionHandoff(
    val sessionId: String,
    val sealedToken: String,
)
```

- `sessionId` identifies the Foil session.
- `sealedToken` is the server-verifiable handoff token.
- The SDK does not expose scores, verdicts, visitor IDs, or risk decisions to
  the device.

Call `getSession()` immediately before the sensitive action. Avoid calling it
only at app launch, because Foil is most useful when it includes the
behavior leading up to the action.

## Backend Verification

Send `sessionId` and `sealedToken` to your own backend. Your backend should
verify the token with Foil, then apply your product policy.

Example request shape:

```json
{
  "email": "user@example.com",
  "foil": {
    "sessionId": "sess_...",
    "sealedToken": "..."
  }
}
```

Recommended policy:

- Keep Foil secret keys on your server only.
- Treat the mobile SDK as an evidence collector, not a policy engine.
- Make allow/challenge/deny decisions server-side.
- Decide explicitly whether each flow should fail open or fail closed if
  Foil is unavailable.

### Bind the session to your flow

A session ID copied from one app session could be sent with a request from
another. To rule that out, pass your own identifiers when you configure Foil:

```kotlin
FoilClient.configure(
    context,
    FoilConfiguration(
        publishableKey = "pk_live_your_publishable_key",
        clientSessionId = checkoutId,
        clientUserId = userId,
    ),
)
```

Foil records both values on the session. When your backend calls
`POST /v1/sessions/:sessionId/evaluate`, it passes the same values as
`client_session_id` and `client_user_id`, and Foil rejects the call if the
session started with other values. Send `require_client_claim: true` to also
reject a session that started without them. Pass either value or both.

To bind a new flow, such as a new checkout, call `configure` again with the
new value. Foil trims leading and trailing whitespace. A value that is empty
after trimming or longer than 256 characters makes `configure` throw
`FoilError.InvalidClientIdentifier` (`config.invalid_client_identifier`),
whose message names the field.

## Behavioral Capture

When `enableBehavioralSignals` is enabled, Foil starts native behavioral
capture automatically. The SDK avoids collecting raw form values, raw hints,
or raw view identifiers.

Touch dynamics can be attached manually for screens where gesture behavior is
important:

```kotlin
import com.usefoil.foil.FoilClient

override fun onResume() {
    super.onResume()
    FoilClient.observeTouches(rootView, contextId = "checkout")
}
```

The observer wraps an existing `View.OnTouchListener` when present, so your
existing gestures and scroll handlers continue to work.

### Limit capture to a view

To record behavioral signals for one part of your app, pass its root view to
`limitCapture`. Foil then records touches, form input and keyboard activity
only inside that view, and only while the view is attached and visible.
Device signals are unaffected. Pass `null` to record app-wide again.

```kotlin
FoilClient.limitCapture(checkoutRoot)
```

The client holds the view weakly and keeps the limit when you call
`configure` again.

### Separate clients

`FoilClient` methods use the default client, `FoilClient.shared`. To keep a
part of your app on its own configuration and session, create a
`FoilClient.Instance` and keep a reference to it:

```kotlin
val checkoutFoil = FoilClient.Instance()
checkoutFoil.configure(applicationContext, FoilConfiguration(publishableKey = "pk_live_..."))
checkoutFoil.limitCapture(checkoutRoot)
val handoff = checkoutFoil.getSession()
```

Configuring one client does not affect another. Clients in one app share
device-level state such as the install identifier.

## Optional GMS Helpers

The `foil-android-gms` artifact is optional. Add it only if your app
already depends on Google Play Services and wants the additional Google
ecosystem continuity and attestation support.

Apps without the helper still use the core SDK normally.

## Permissions and Privacy

The SDK does not require dangerous Android permissions. Your app needs
`android.permission.INTERNET` to talk to the Foil API.

Foil collects encrypted signals that help distinguish trustworthy,
automated, tampered, replayed, or anomalous sessions. Signal categories
include:

- Device and OS characteristics
- App and installation characteristics
- Network and runtime environment shape
- Runtime integrity and tamper-resistance signals
- Native behavioral timing and interaction patterns
- Optional Google ecosystem continuity hints
- Android platform attestation support facts

The SDK is designed to avoid collecting raw form input values. Sensitive
values should stay in your app and backend; Foil receives encrypted
session evidence for server-side verification.

## API Reference

| API | Description |
| --- | --- |
| `FoilClient.configure(context, configuration)` | Validates configuration and starts collection. |
| `FoilClient.getSession()` | Flushes a bounded batch and returns a server-verifiable handoff. |
| `FoilClient.waitForFingerprint()` | Waits for the durable fingerprint to be ready. Optional for most integrations. |
| `FoilClient.pauseCollection()` | Temporarily pauses active collection without destroying SDK state. |
| `FoilClient.resumeCollection()` | Resumes active collection after a pause. |
| `FoilClient.observeTouches(view, contextId)` | Manually attaches touch dynamics to a view. |
| `FoilClient.resetLocalState()` | Clears local SDK session state for development and test flows. |
| `FoilClient.destroy()` | Stops collection and releases resources. Mostly useful in tests. |
| `FoilClient.limitCapture(view)` | Records behavioral signals only inside `view` while it is on screen. Pass `null` to record app-wide. |
| `FoilClient.Instance()` | Creates a client with its own configuration and session. It has the same methods as `FoilClient`. |
| `FoilClient.shared` | The default client that the `FoilClient` methods use. |

## Error Handling

Foil throws `FoilError` subclasses for SDK-defined failures. The
errors carry stable codes and retryability semantics.

Handle failures explicitly and keep the product policy in your backend:

```kotlin
suspend fun foilHandoff(): SessionHandoff {
    try {
        return FoilClient.getSession()
    } catch (error: FoilError) {
        telemetry.record(error.code, error.requestId, error.retryable)
        throw error
    }
}
```

Do not silently substitute an unverified action for a missing handoff. Choose
and enforce the product policy on the backend.

## Security and Distribution

The public repository contains package metadata and documentation only. It is
not a source mirror.

The public Maven artifacts include protected binary AARs plus placeholder
sources and javadocs jars for Maven Central compliance. Private mappings,
native symbols, and debug artifacts are retained by Foil.

## Versioning

Foil follows semantic versioning for public mobile SDK packages.

```kotlin
implementation("com.usefoil:foil-android:1.6.0")
implementation("com.usefoil:foil-android-gms:1.6.0")
```

Pin exact versions in production builds and upgrade intentionally.

## Support

For SDK access, integration help, or production verification setup, contact
Foil support.
