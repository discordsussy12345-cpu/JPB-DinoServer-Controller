# DinoServer for Android

## 1. Fresh setup for newcomers

1. Open the [latest Android controller release](https://github.com/discordsussy12345-cpu/JPB-DinoServer-Controller/releases/latest). Under **Assets**, download the `DinoServer-Android-v*.apk` file and install it on the Android device or emulator where you’ll play.
2. Install the matching **Jurassic Park Builder Localhost APK** on that same device or emulator.
3. Open **DinoServer → Import Cache Folder**. Use **Download cache from GitHub**, then **Verify & import downloaded cache**. If you already downloaded the Android cache ZIP, use the manual import option. Wait for **SUCCESS**.
4. Return to **Park Control**, tap **Start Server**, and wait for **Server running**.
5. Tap **Open Game**, then choose **Play as Guest**. Let the first game load finish.

## 2. Updating the app

1. Close Jurassic Park Builder and stop DinoServer before installing an update.
2. Open DinoServer. From version **1.20.6** onward, the controller checks for updates at launch and starts the download automatically. On older versions of the current controller, open **Controller updates → Check for updates**.
3. Confirm the installation when Android asks. If DinoServer asks you to allow installs from the controller, return to the updater afterward and tap **Verify & install update**.

If the in-app updater fails, install the APK from the [latest release](https://github.com/discordsussy12345-cpu/JPB-DinoServer-Controller/releases/latest) over the current controller. In-place updates keep your saves and cache. Keep the installed app and its storage intact.

### Moving a guest save from Termux

1. Close the game and stop the Termux server. Keep Termux and the original save until you’ve verified the imported park.
2. In Termux, run these commands. Allow storage access if Android asks.

   ```sh
   termux-setup-storage
   find "$HOME" -type d -name guest_saves 2>/dev/null
   ```

3. Replace `/actual/path/to/guest_saves` with the path for the server you played on. This copies its saves into Android Downloads.

   ```sh
   backup_dir="$HOME/storage/downloads/JPB-Termux-Backup-$(date +%Y%m%d-%H%M%S)"
   mkdir -p "$backup_dir" && cp -R "/actual/path/to/guest_saves" "$backup_dir/"
   ```

4. Check that the backup folder contains your `D-*.json` save files. If you’re moving to another device or emulator, copy the backup to its Downloads folder.
5. With only the new controller’s server running, open JPB, choose **Play as Guest** once, and let the park save. Fully close the game and stop DinoServer.
6. In DinoServer, open **Import Guest Save → Check current guest save**. Choose the complete JSON for your old park and tap **Back Up & Import**. Keep the original filename.
7. Restart the server and open the game. Check your park and confirm the progress is still there after reopening the game.

## 3. Diagnosing problems

- **Server won’t start:** Check that the cache import finished with **SUCCESS** and that only one DinoServer instance is running. Open **Server Tools & Help → Diagnostics** for the error.
- **Game won’t connect:** Confirm that DinoServer says **Server running** and that the Localhost APK is on the same Android device or emulator.
- **Quick connection test:** With DinoServer running, open `http://127.0.0.1:9943/status/2.0/` in the browser on that same device or emulator. A response confirms the local server is reachable. If JPB still disconnects, capture the exact game error and the controller diagnostics.
- **Import says there’s no destination save:** Open JPB as Guest once on the new server, let it save, then close the game and stop the server before retrying.
