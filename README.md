<p align="center">
  <img src="images/icon.png" width="128" alt="App icon: a phone with a check mark, milled into brushed aluminium">
</p>

<h1 align="center">I have some tasks but I need screen</h1>

<p align="center">
  The Android to-do app that takes your screen hostage until the job is done.
</p>

<p align="center">
  <a href="https://github.com/Turbolu5000/i-need-screen-updates/releases/latest/download/i-need-screen.apk"><b>Download the latest APK</b></a>
  · Android 8 or newer
</p>

Reminders are easy to swipe away. These aren't. Every task that is due sits on top of your home screen and your apps as a tile of brushed aluminium, right where you were about to tap. It stays there until you do the task and hold the tile to check it off.

<p align="center">
  <img src="images/home.png" width="24%" alt="Home screen with aluminium tiles in the top left corner, one of them opened to show its title">
  <img src="images/black.png" width="24%" alt="Home screen with larger black, rounded tiles in the bottom right corner">
  <img src="images/list.png" width="24%" alt="Task list with sections for due, upcoming and completed tasks">
  <img src="images/edit.png" width="24%" alt="Editing a daily task with three reminder times">
</p>
<p align="center"><sub>The first two pictures are illustrations of the tiles on a home screen. The others show the app itself.</sub></p>

## How it works

| You do this | This happens |
|---|---|
| **Tap** a tile | It pops up and shows the full task |
| **Hold** a tile for about a second | It fills up and disappears: task done |
| Ignore it | It stays |

Tiles start in the top left corner, five in a row and six at most. The next ones move up as you check tasks off, and at least one row of your screen always stays free. On Android 12 and newer, the tiles get out of the way during phone calls.

## Features

- **One-off or recurring tasks:** daily, weekly, every two weeks, monthly, yearly, or every X days, weeks, months or years, forever or until an end date
- **On the weekdays you pick:** Monday to Friday, every other Wednesday, or the 2nd Wednesday or last Friday of the month
- **Several times a day** for a single task, for example 8:00, 13:00 and 20:00
- **172 symbols** with a search that understands English and German, or simply the first letter of the task
- **Make it yours:** aluminium, black metal or matte black tiles, or your own colours with a colour wheel, sharp or rounded corners, tile size, number of tiles, and where on the screen they start (tap any corner, top, bottom or random on a preview phone)
- **Home screen only, or with exceptions:** hide the tiles while any app is open, or only over apps you choose
- **Stats:** how many tasks you finished, how long each one lay around, your streaks, and some useless facts
- **English and German**
- **Vacation mode** hides the tiles while tasks still become due. You decide which ones may cover the screen anyway.
- **Undo** after checking off or deleting a task in the app
- **Export and import** all tasks and stats as a file
- **Tablets and foldables:** list and editor side by side, plus keyboard shortcuts
- **Updates inside the app**

Missed dates of a recurring task normally don't pile up: check it off once and it continues with the next date. If you want them to, turn on **"Trigger repeatedly"** for that task. Its tile then shows 2×, 3× and so on, or you get one tile per date. Either way, the oldest date is completed first.

<details>
<summary>Stats, design and symbols</summary>
<p align="center">
  <img src="images/stats.png" width="32%" alt="Stats with total, streaks, the last seven days and a ranking">
  <img src="images/settings.png" width="32%" alt="Design options for tile material, corners, size, number and starting position">
  <img src="images/symbols.png" width="32%" alt="Symbol picker with categories">
</p>
</details>

## Installation

1. On your phone, download [`i-need-screen.apk`](https://github.com/Turbolu5000/i-need-screen-updates/releases/latest/download/i-need-screen.apk) and open it. Android asks you to allow installs from your browser first.
2. Open the app and follow the card at the top to allow **"Display over other apps"**. Without this permission there are no tiles.
3. Add a task that is due now and go back to your home screen.

**The switch is greyed out?** Android 13 and newer restrict this permission for apps from outside the Play Store. Open the app info, tap ⋮ and choose **"Allow restricted settings"**, then try again.

**The tiles disappear after a while?** Your phone's battery saver is stopping the app. Set battery usage to **"Unrestricted"** in the app info.

## Coming from version 0.15 or older?

Version 0.16 is signed with a new key, so Android refuses to install it over an older version. You only have to do this once:

1. In the old app, open the settings and tap **"Export"**. Your stats are included.
2. Uninstall the old app, then install the latest APK from above.
3. Open the new app and tap **"Import"** in the settings. Allow the tiles again and choose your design, these settings are not part of the file.

Do not uninstall before exporting, or your tasks are gone.

## Updates

The app looks for a new version once a day when you open it, and offers it at the top of the list, together with a short list of what is new. Your tasks are kept. The first time, Android asks you to allow the app to install updates. You can also tap **"Check for updates"** in the settings.

Each download is compared with its published SHA-256 checksum, and Android only accepts updates signed with the same key as the installed app.

## Permissions and privacy

No account, no ads, no tracking. Your tasks and stats are stored on your phone. They only leave it if you export them, or as part of Android's own backup if you have that turned on.

| Permission | What it is for |
|---|---|
| Display over other apps | Showing the tiles |
| Foreground service, start after reboot | Keeping the tiles there |
| Usage access (optional) | Seeing which app is open, only if you use "Home screen only" or exceptions. Checked on your phone, never stored or sent |
| Notifications (optional) | A status line with the number of due tasks |
| Internet, install apps | Fetching updates from this repository, nothing else |

## Good to know

- Android does not let any app cover the status bar or the lock screen.
- Some apps and system dialogs, such as banking apps, hide the tiles while they are open.
- This repository only contains the finished app. The source code is not public.

## Feedback

Found a bug or missing something? [Open an issue](https://github.com/Turbolu5000/i-need-screen-updates/issues). Please include your phone model, Android version and the app version from the bottom of the settings.

## License

Freeware: free to use and to pass on unmodified, but not to sell or modify. See [LICENSE.txt](LICENSE.txt). The open source components inside are licensed under the [Apache License 2.0](LICENSE-APACHE-2.0.txt).
