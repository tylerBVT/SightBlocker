# SightBlocker: technical explanation

This document describes the whole project so that a developer or an AI assistant can understand it
without opening the code. It is accurate for **v1.0** (git tag `v1.0`, branch `main`).

---

## 1. Summary

SightBlocker is a single-screen native Android app (Kotlin, Android Views) that blocks YouTube for its
owner, as a self-control tool. It becomes the device's **Device Owner** (Android Enterprise / Device Policy
Manager) and uses those privileges to:

1. push a `URLBlocklist` managed policy to Google Chrome,
2. suspend the YouTube app package,
3. prevent its own uninstall / force-stop / clear-data,
4. lock date, time and time zone settings and force automatic network time.

Blocking is one tap. Unblocking needs: type a fixed phrase → wait 20 minutes → type the phrase again within
a 5-minute window (otherwise the request expires).

- Repository: https://github.com/tylerBVT/SightBlocker
- Status: finished v1.0, installed and in use on a Samsung Galaxy A16 (Android 16, Samsung Knox).
- Owner and only user: the developer themself. Not published on the Play Store.

---

## 2. Tech stack

| Item | Value |
|---|---|
| Language | Kotlin (built-in Kotlin support of AGP 9; no separate Kotlin plugin applied) |
| UI | Classic Android Views + XML layout (no Jetpack Compose), AppCompat, Material Components |
| Build | Gradle 9.6.0 (wrapper), Android Gradle Plugin 9.5.1, Kotlin DSL (`*.gradle.kts`), version catalog `gradle/libs.versions.toml` |
| JDK | Gradle daemon toolchain 25 (`gradle/gradle-daemon-jvm.properties`, auto-provisioned via foojay); source/target compatibility Java 11 |
| SDK levels | `compileSdk` 37, `targetSdk` 37, `minSdk` 34 (Android 14) |
| Package / applicationId | `com.example.sightblocker` |
| Version | `versionCode 1`, `versionName "1.0"` |
| Dependencies | `androidx.core:core-ktx` 1.10.1, `androidx.appcompat` 1.6.1, `com.google.android.material` 1.10.0, `androidx.activity:activity-ktx` 1.13.0, `androidx.constraintlayout` 2.1.4 |
| Test deps | JUnit 4.13.2 (unit tests); AndroidX JUnit 1.1.5 + Espresso 3.5.1 (template instrumented test only) |
| Persistence | `SharedPreferences` (file `sightblocker_state`), synchronous `commit()` |
| Shrinking | R8 **disabled** (`isMinifyEnabled = false`); it crashed the release build at launch with `IllegalAccessError` |
| Runtime permissions | None. Power comes from Device Owner status, granted via adb |
| Network / backend | None. Fully offline, no analytics, no server |

---

## 3. Repository layout

```
SightBlocker/
├── README.md                     overview for newcomers
├── TECHNICAL_EXPLANATION.md      this file
├── TESTING.md                    manual test checklist (emulator + real phone)
├── STATUS.md                     development log, decisions, gotchas
├── build.gradle.kts, settings.gradle.kts, gradle.properties, gradle/   build config
├── scripts/
│   ├── provision-emulator.ps1    build, install, make Device Owner on the emulator
│   └── reset-owner.ps1           remove Device Owner + uninstall via adb (debug builds only)
└── app/
    ├── build.gradle.kts          app module, signing config, build types
    └── src/
        ├── main/
        │   ├── AndroidManifest.xml
        │   ├── java/com/example/sightblocker/
        │   │   ├── MainActivity.kt
        │   │   ├── engine/       pure rules, no Android dependencies except PrefsBlockStore
        │   │   │   ├── BlockingEngine.kt
        │   │   │   ├── BlockState.kt     (Status enum, BlockState, Outcome)
        │   │   │   ├── BlockStore.kt     (interface + PrefsBlockStore)
        │   │   │   ├── Enforcer.kt       (interface)
        │   │   │   └── UnlockPhrase.kt
        │   │   └── admin/        everything that touches DevicePolicyManager
        │   │       ├── DeviceOwnerEnforcer.kt
        │   │       ├── PolicyController.kt
        │   │       ├── ChromePolicy.kt
        │   │       ├── BlockedApps.kt
        │   │       └── SightBlockerAdminReceiver.kt
        │   └── res/  layout/activity_main.xml, values/strings.xml, colors, themes,
        │             drawable/card_bg.xml, xml/device_admin.xml, launcher icons
        ├── debug/AndroidManifest.xml   adds android:testOnly="true" to debug builds
        └── test/.../BlockingEngineTest.kt   21 JVM unit tests
```

---

## 4. Architecture

Three layers, with dependencies pointing inward:

```
MainActivity (UI)  ──calls──▶  BlockingEngine (rules)  ──uses──▶  Enforcer (interface)  ◀──implements── DeviceOwnerEnforcer
                                      │                                                          │
                                      └──uses──▶ BlockStore (interface) ◀── PrefsBlockStore      └──▶ PolicyController ──▶ DevicePolicyManager
                                                                                                         uses ChromePolicy, BlockedApps
```

- **`BlockingEngine`** holds *all* the rules (state machine, timers, phrase checks). It has no Android
  imports, gets time from an injectable `now: () -> Long`, and is fully unit-tested with fakes.
- **`Enforcer`** is the seam for "how blocking is actually done". Only one implementation exists
  (`DeviceOwnerEnforcer`). A different mechanism (e.g. a DNS/VPN filter) could be added as another
  `Enforcer` without changing the rules.
- **`PolicyController`** is the only class that calls `DevicePolicyManager`.
- **`MainActivity`** only renders state and forwards taps. It holds no rules.

### 4.1 State machine (`BlockingEngine`)

State is **derived**, not stored. Only two values are persisted:

- `locked: Boolean`: is the block on
- `unlockRequestedAt: Long`: wall-clock ms when an unblock was requested, `0` if none

`state()` computes the `Status` from these and `now()`:

```
UNBLOCKED ──block()──▶ BLOCKED ──requestUnlock(phrase)──▶ WAITING ──(waitMs passes)──▶ READY
READY ──confirmUnlock(phrase)──▶ UNBLOCKED
READY ──(readyWindowMs passes without confirm)──▶ BLOCKED     (request expires; unlockRequestedAt is stale)
WAITING / READY ──cancelUnlock()──▶ BLOCKED
```

| Status | Condition |
|---|---|
| `UNBLOCKED` | `!locked` |
| `BLOCKED` | `locked && unlockRequestedAt == 0`, or the ready window has passed |
| `WAITING` | `elapsed < waitMs` (`remainingMs` = time until READY) |
| `READY` | `waitMs <= elapsed < waitMs + readyWindowMs` (`remainingMs` = time left to confirm) |

`elapsed = (now - unlockRequestedAt).coerceAtLeast(0)`, so moving the clock **backwards** never gains
time. Moving it **forwards** would skip the wait, which is why the clock is locked while blocked (§5.4).

Timers:

| | Wait | Ready window |
|---|---|---|
| Release build | 20 min (`DEFAULT_WAIT_MS`) | 5 min (`DEFAULT_READY_WINDOW_MS`) |
| Debug build | 30 s (`DEBUG_WAIT_MS`) | 60 s (`DEBUG_READY_WINDOW_MS`) |

`MainActivity` picks the debug timers when `ApplicationInfo.FLAG_DEBUGGABLE` is set. Release builds have
no way to shorten the timers.

Engine operations return `Outcome.Ok` or `Outcome.Rejected(reason)` (the UI shows the reason as a Toast):

- `block()`: rejected if not Device Owner or already blocked; calls `enforcer.enforce()`; if that throws,
  stays unblocked. Then `locked = true`, `unlockRequestedAt = 0`.
- `requestUnlock(typed)`: only from `BLOCKED`; phrase must match; sets `unlockRequestedAt = now()`.
- `cancelUnlock()`: only from `WAITING`/`READY`; resets `unlockRequestedAt = 0`.
- `confirmUnlock(typed)`: only from `READY`; phrase must match; calls `enforcer.release()`. If release
  throws, **you stay blocked** (fail-closed). Then `locked = false`.
- `reconcile()`: called on every `onResume`; if `locked`, re-applies `enforce()` (idempotent). This
  repairs anything that drifted (e.g. YouTube reinstalled, policy cleared).

### 4.2 Unlock phrase (`UnlockPhrase`)

```
I declare on my honor that I wish to use internet for honest reasons
```

Exact match, case- and punctuation-sensitive; only leading/trailing whitespace is trimmed. It is shown on
screen and is not a secret. Its purpose is friction.

### 4.3 Persistence (`PrefsBlockStore`)

`SharedPreferences` named `sightblocker_state`, keys `locked` (Boolean) and `unlock_requested_at` (Long).
Writes use `commit()` (synchronous) so the state is on disk before the call returns. DataStore was
deliberately not used, to avoid a dependency for two values. `android:allowBackup="false"`.

---

## 5. Enforcement (Device Owner APIs)

`DeviceOwnerEnforcer.enforce()` calls, in order: `applyChromeBlock`, `applyAppBlock`,
`applyTamperProtection`, `lockClock`. `release()` undoes them. Each call is idempotent.
`isAvailable()` = `DevicePolicyManager.isDeviceOwnerApp(packageName)`.

### 5.1 Chrome website block (`ChromePolicy`)

`dpm.setApplicationRestrictions(admin, "com.android.chrome", bundle)` sends Chrome its **managed
configuration**, which Chrome treats as enterprise policy (visible at `chrome://policy`, source
"Platform"). The bundle is:

- `URLBlocklist` (String[]): `youtube.com`, `youtu.be`, `youtube-nocookie.com`, plus any extra
  domains from the optional **gitignored** file `private-sites.txt` at the project root (one domain per
  line, `#` comments). `app/build.gradle.kts` reads it at build time into `BuildConfig.PRIVATE_SITES`
  (`buildFeatures.buildConfig = true`); a missing file means no extra sites. These extra sites are kept
  out of the public repo on purpose and are never shown in the UI. A domain entry also covers its
  subdomains (e.g. `m.youtube.com`).
- `IncognitoModeAvailability` = `1` (Incognito disabled).

Unblocking sends an empty `Bundle`, which removes all of the restrictions. Chrome enforces the policy
itself, so there is no URL scraping, no Accessibility Service and no VPN.

### 5.2 App block (`BlockedApps`)

`dpm.setPackagesSuspended(admin, ["com.google.android.youtube"], true)`. The suspended app is greyed out,
can't be launched ("Blocked by work policy" / admin message) and gets no notifications.
YouTube Music (`com.google.android.apps.youtube.music`) is intentionally **not** blocked.

### 5.3 Tamper protection (own package only)

- `dpm.setUninstallBlocked(admin, ownPackage, true)`: the app can't be uninstalled.
- `dpm.setUserControlDisabledPackages(admin, [ownPackage])`: no force-stop or clear-data from Settings,
  and `adb shell am force-stop` doesn't kill it.

Only this app is protected. Installing and uninstalling other apps still works (an early version used the
device-wide `DISALLOW_UNINSTALL_APPS` restriction, which was wrong; `clearTamperProtection()` still clears
`DISALLOW_UNINSTALL_APPS` and `DISALLOW_APPS_CONTROL` in case an old build set them).

### 5.4 Clock lock

- `dpm.setAutoTimeEnabled(admin, true)`: forces network time.
- `dpm.addUserRestriction(admin, UserManager.DISALLOW_CONFIG_DATE_TIME)`: date, time and time zone
  can't be changed.

This keeps the wall-clock-based 20-minute wait honest. Cleared on unblock.

### 5.5 Releasing Device Owner

`PolicyController.releaseDeviceOwner()` clears the Chrome policy, unsuspends apps, unlocks the clock,
clears tamper protection, then calls `dpm.clearDeviceOwnerApp(packageName)` (deprecated but functional
for the owner itself). After that the app is a normal app and can be uninstalled.

It's reachable only from the **Device Owner card**, which is visible only while `UNBLOCKED` **and** the
app is Device Owner, behind a confirm dialog. So it sits behind the same unblock friction. Both conditions
are checked again when the dialog is confirmed.

### 5.6 Admin receiver

`SightBlockerAdminReceiver extends DeviceAdminReceiver`, declared in the manifest with
`BIND_DEVICE_ADMIN`, meta-data `@xml/device_admin` (empty `<uses-policies/>`; a Device Owner doesn't need
them). It only logs `onEnabled`/`onDisabled`. Log tag: `SightBlocker`.

The app has **no** boot receiver, service or background work. It never starts by itself. All policies
are persistent system state held by Android, so they stay in force without the app running.
`reconcile()` re-applies them whenever the user opens the app.

---

## 6. UI (`MainActivity`, `activity_main.xml`)

One `ScrollView` with cards (`drawable/card_bg.xml`), edge-to-edge with system-bar insets:

1. **Status**: `statusTitle` (BLOCKED in red / UNBLOCKED in green) and `statusDetail` (countdown
   "Unblock available in m:ss", "Wait is over. Type the phrase again within m:ss…", or "Not Device Owner").
2. **Block**: `btnBlock` "Block YouTube now", enabled only when Device Owner and `UNBLOCKED`.
3. **Unblock**: the phrase (`phraseText`), a help line (Step 1 of 2 / Step 2 of 2), `phraseInput`,
   `btnUnblock` (label: Request unblock → Waiting… → Confirm unblock; enabled only when the typed text
   matches), `btnCancel` (visible while WAITING/READY).
4. **Device Owner** (`ownerCard`): only while unblocked and owner; `btnReleaseOwner` → AlertDialog.

The UI re-renders every second (a `Handler` tick between `onResume` and `onPause`) and on every keystroke.

**Anti-paste on `phraseInput`:** long-press disabled; selection and insertion action modes return
`false` (no Cut/Copy/Paste menu); a `TextWatcher` reverts any change that adds more than one character
at once (paste, autocomplete, suggestion).

---

## 7. Build types and signing

| | debug | release |
|---|---|---|
| Timers | 30 s / 60 s | 20 min / 5 min |
| `android:testOnly` | `true` (via `src/debug/AndroidManifest.xml`) | no |
| Removable from adb (`dpm remove-active-admin`) | yes | **no**: only the in-app card or a factory reset |
| Signing | debug key | release key from `%USERPROFILE%\.sightblocker\keystore.properties` (`storeFile`, `storePassword`, `keyAlias`, `keyPassword`) + `release.jks`, **never committed**. If the file is missing, the release build is unsigned |
| Minify (R8) | off | off |

Device Owner must be provisioned **while the testOnly build is installed** for it to be removable via
adb; installing a testOnly update over a non-testOnly owner doesn't make it removable.

`local.properties` (gitignored) must point to the SDK, e.g. `sdk.dir=C:/Users/<user>/AppData/Local/Android/Sdk`.

---

## 8. Provisioning (installing on a device)

Device Owner can only be set by adb on a device with **no accounts** (Google, Samsung, …) and no extra
users/work profile/Secure Folder:

```
./gradlew installDebug            # or install the signed release APK
adb shell dpm set-device-owner com.example.sightblocker/.admin.SightBlockerAdminReceiver
```

Accounts can be re-added afterwards. On the API 37 emulator image this fails with "already some accounts"
even with none; `scripts/provision-emulator.ps1` works around it by temporarily setting
`global device_provisioned` and `secure user_setup_complete` to `0`.

Removing (debug only): `scripts/reset-owner.ps1` runs `dpm remove-active-admin` then `pm uninstall`.
Known limit: if YouTube is suspended when ownership is removed this way, it **stays suspended**. Fix:
provision again, open the app, unblock and use the Device Owner card.

---

## 9. Tests

`app/src/test/java/com/example/sightblocker/BlockingEngineTest.kt`: 21 plain JVM JUnit tests on
`BlockingEngine`, using an in-memory `BlockStore`, a fake `Enforcer` and a controllable clock. They
cover: initial state, block/not-owner, wrong/correct phrase, wait and READY transitions, countdown values,
last-second confirmation, expiry after the 5-minute window, a fresh wait after expiry, full unlock,
clock moved backwards (no gain) and forwards (skips, documenting why the clock is locked), cancel,
release failure keeps you blocked (fail-closed), reconcile behaviour, and phrase whitespace rules.

```
./gradlew testDebugUnitTest
```

Device-level behaviour (Chrome policy, suspension, tamper, clock lock, escape routes) is tested manually;
see `TESTING.md`. `ExampleUnitTest` / `ExampleInstrumentedTest` are unused Android Studio templates.

---

## 10. Design decisions (and why)

- **Device Owner, not an Accessibility Service or a plain Device Admin.** Those can be turned off in a
  few taps in Settings; a Device Owner can't be removed from the device itself.
- **Chrome managed policy instead of reading the URL bar.** Chrome enforces it natively and reliably.
- **Rules isolated in a pure-Kotlin engine** behind `Enforcer`/`BlockStore` interfaces, so they can be
  tested and so the mechanism can be swapped.
- **Derived state from two persisted values**, so there are no timers or alarms to keep alive, and it
  survives reboots and process death.
- **Fail-closed:** if releasing the block fails, you stay blocked.
- **Block is instant, unblock is slow.** The 20-minute wait plus a 5-minute confirm window makes you
  actively choose twice.
- **Tamper protection only covers this app.** The phone stays fully usable otherwise.
- **SharedPreferences and Views** to keep dependencies minimal.
- **No auto-start, no background service.** The policies persist on their own.

---

## 11. Known limitations / possible future work

- Only Chrome is filtered. **Samsung Internet**, other browsers and in-app WebViews are not blocked.
  Options: suspend other browsers, or add a DNS/VPN-based `Enforcer`.
- The site and app lists are hard-coded (`ChromePolicy.BLOCKED_SITES`, `BlockedApps.PACKAGES`); changing
  them means rebuilding.
- Not hardened: safe mode and USB debugging are not restricted. A factory reset from recovery mode
  always removes the app (no app can block that).
- R8 is disabled (no shrinking/obfuscation).
- `applicationId` is still the template `com.example.sightblocker`. Changing it would require
  re-provisioning Device Owner.
