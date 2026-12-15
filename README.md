# JPB DinoServer Mobile Controller

Android controller downloads and future updates are hosted in this repository, separate from the Windows server releases.

[Download the latest Android controller](https://github.com/discordsussy12345-cpu/JPB-DinoServer-Controller/releases/latest) · [Installation and migration](MOBILE-INSTRUCTIONS.md)

## Read before installing

**This is a separate app, not an in-place update of the old controller.** It uses a new signing key and application ID `org.jpb.dinoserver.controller`, with launcher name **JPB DinoServer Controller (New)**. It can coexist with the older `org.jpb.dinoserver` controller. Keep the old app installed: uninstalling or clearing its storage erases its private saves and cache. The new app cannot automatically read them.

Stop the old server before starting the new one. Import the cache and an accessible guest-save backup into the new app, then verify the park before switching over. If your only save is trapped in the old app's private storage, keep using it until you can obtain a safe export; do not uninstall it.

## Controller features

- Indominus in the surface offer pool, following the existing schedule.
- Guided guest-save import from an old folder or JSON, current-save checking and automatic backups. **MUST PLAY GAME ONCE FIRST TO GET DEVICE/SAVE ID.**
- Startup update checks, download progress, SHA-256 and signing-certificate verification, and Android-confirmed installation.
- Server setup help for same-Android localhost connections and Windows-hosted LDPlayer/phone connections, including firewall troubleshooting.

The first installation is manual. Future versions of this new app can update in place using the same application ID and signing key. Its feed is [android-controller-update.json](android-controller-update.json).

Android 7.0+ (API 24); ARMv7, ARM64, x86 and x86_64. The game APK and Android cache are separate downloads. Optional soundtrack audio was absent from the handoff and is not included. New help text is English. Build, automated tests and lint checks passed; physical-device installation/upgrade testing remains pending.

Save resets, XP stalls and battle timers remain under investigation. This release does not claim to fix those issues.

Download the APK under release **Assets**, not GitHub's generated Source code archive. Signing keys and player data are never included in this repository.

## Moving a guest save from Termux

Follow the [detailed Termux export and controller import guide](TERMUX-SAVE-IMPORT.md). It covers storage permissions, locating saves, exporting to Downloads, LDPlayer transfers, the play-once checker, and verification. Keep the original installation and backups.
