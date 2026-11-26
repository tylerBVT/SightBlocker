# SightBlocker

**An Android app that blocks YouTube on your own phone, and makes it really hard to turn the block off on impulse.**

Most blocking apps fail the same way: when the craving hits, you open Settings and switch them off in
ten seconds. SightBlocker is built so that this doesn't work. You can't uninstall it, force-stop it,
change the clock or disable it from Settings while the block is on. The only way out is the slow path the
app gives you, and that path is designed to give you 20 minutes to change your mind.

> Status: **finished (v1.0)**. In daily use on a Samsung Galaxy A16 (Android 16).

## What it does

- **Blocks the YouTube website in Chrome.** Chrome shows "youtube.com is blocked". Incognito mode is
  disabled too, so it can't be used as a way round. (A few other sites are blocked as well; the list is in
  `app/src/main/java/com/example/sightblocker/admin/ChromePolicy.kt`.)
- **Blocks the YouTube app.** The icon turns grey and the app won't open. YouTube Music is left alone on purpose.
- **Protects itself.** While blocked, the app can't be uninstalled, force-stopped or have its data cleared,
  and the date, time and time zone can't be changed.

## How you use it

The app is one screen with three cards:

1. **Status**: a big green **UNBLOCKED** or red **BLOCKED**.
2. **Block**: one tap and the block is on, straight away. Blocking is always easy.
3. **Unblock**: this is where the friction is:
   1. Type a long phrase by hand (paste and autocomplete are refused).
   2. **Wait 20 minutes.** The app shows a countdown.
   3. Type the phrase again **within 5 minutes**. If you miss that window, the request expires and you
      start over.

You can cancel an unblock request at any time. The phrase isn't a secret. It's just there to slow you
down, and to make you think before you unblock.

While the app is unblocked, a fourth card (**Device Owner**) lets you remove the app's special powers
so it can be uninstalled like any normal app.

## How it can be so hard to remove

SightBlocker runs as the phone's **Device Owner**. This is the same mechanism companies use to manage
work phones. A Device Owner app can:

- block its own uninstall, force-stop and clear-data,
- push enterprise policies straight into Chrome (a website blocklist that Chrome itself enforces),
- suspend other apps,
- lock system settings like the date and time.

Device Owner can only be granted once, from a computer, with a USB cable (`adb`). The phone also has to
have no accounts on it at that moment. After that, the phone itself can't take it away.

## Honest limits

- Only **Chrome** is covered. Samsung Internet, other browsers, and web views inside other apps are not.
- A **factory reset** (from recovery mode) always removes it. No app can prevent that.
- It's meant to stop impulses, not someone who's determined and has a laptop and an afternoon.

## Getting started (developers)

Requirements: Android Studio, Android SDK 37, JDK 21+, a phone or emulator running **Android 14 or newer**.

```
./gradlew testDebugUnitTest      # 21 unit tests for the blocking rules
./gradlew installDebug           # install the debug build
adb shell dpm set-device-owner com.example.sightblocker/.admin.SightBlockerAdminReceiver
```

Remove all accounts from the device before the `dpm` command. Then open the app; it should say UNBLOCKED
with the Block button enabled.

- **Debug builds** use 30-second / 60-second timers instead of 20 / 5 minutes, and can be removed from a
  computer (`scripts\reset-owner.ps1`).
- **Release builds** use the real timers and can **only** be undone by the app itself or a factory reset.
  Never install one on a phone before the debug build has worked there.

## More documentation

| File | For |
|---|---|
| [`TECHNICAL_EXPLANATION.md`](TECHNICAL_EXPLANATION.md) | Full technical description: architecture, every class, APIs, build, decisions. Written so it can be pasted to an AI assistant. |
| [`TESTING.md`](TESTING.md) | Step-by-step test checklist (emulator and real phone). |
| [`STATUS.md`](STATUS.md) | Development log: decisions made and gotchas learned along the way. |
