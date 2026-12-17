# FireDesk

A free, local-first new tab and home page for **desktop Firefox**. Organize bookmarks, tasks, notes and widgets across separate workspaces. Your dashboard lives in your Firefox profile.

[Download the latest release](https://github.com/drugoi99/FireDesk/releases/latest) · [Version history](https://github.com/drugoi99/FireDesk/releases)

![FireDesk desktop with shortcuts, tasks and a calendar](screenshots/desktop.png)

## Install

FireDesk uses the same signed XPI across desktop operating systems. We tested version 1.5.0 on Linux and version 1.1.0 on Linux and Windows 10. Windows 11 and macOS have not been tested yet.

1. Use desktop Firefox 140 or later. Open [Releases](https://github.com/drugoi99/FireDesk/releases/latest) and download **one** of the Mozilla-signed XPI files.
2. Open `about:addons`, click the gear and select **Install Add-on From File…**. Choose the XPI and confirm.
3. Open a new tab. If Firefox asks, keep the change to your new tab and home page. To change the interface language, open **Settings → Language**.

| Package | Update behavior |
| --- | --- |
| `FireDesk-<version>.xpi` | Recommended. Checks for new releases daily. You decide when to download and install them. |
| `FireDesk-<version>-auto.xpi` | Firefox checks for and installs signed updates according to your preferences in `about:addons`. The extra `.1` in the installed version identifies this build. |
| `FireDesk-<version>-Firefox-Linux.zip` | Standard XPI with a Linux installation guide. Extract the ZIP before installation. |

On Windows 10 and 11 you can also download `FireDesk-<version>-Firefox-Windows.zip`. Use **Extract All** and follow the English or Russian guide inside. The Windows ZIP includes the same standard signed XPI. Its SHA-256 checksum is provided in the matching `.sha256` file.

Both builds use the same extension ID. When upgrading, install the new version over the old one in the same profile. Before removing the extension or moving to a new profile, use **Settings → Export JSON** to save your dashboard. Keep backups private.

## New in FireDesk 1.5.0

- **Bookmarks dock.** Add a dock on any screen edge. Use **+ → From Firefox toolbar → Copy all** to copy web links and nested folders. After copying, you can change or remove these links without affecting Firefox bookmarks. The next import adds missing entries. You can disable icon downloads before you copy.
- **Drag and drop.** Drag a link from Quick access to the dock or Read later to create an independent copy. Drag within the same widget to rearrange items.
- **Utilities.** Choose from 12 tools, including a currency converter, calculator, QR generator, password generator and timer. Drag tools into order, hide unused ones and choose a grid, tiles or a list. Icon sizes range from 32 to 64 pixels.
- **Side widgets.** Place widgets to the left or right of the clock. When the window gets narrow, these widgets move below search.
- **Widget styles.** Try frameless mode or choose your own picture, tint, transparency and borders. Set a shared color for the title, text, menu and field outlines. Apply the result to one widget, the current workspace or every workspace. Calendar and Kanban keep their settings buttons visible in frameless mode.

## Game center and other widgets

Open **Game center** with the controller in the top bar. Hide it in **Settings → What to show**, or add the widget and pin a game in its menu. Crystals, Cascade, Snake, Sudoku, Mines, Solitaire and Merge work offline. The games load when you open the center. Game controls and rules are available in Russian and English. Other languages use English for instructions. The extension saves games, high scores, favorites and sound in your profile, separately from desktop backups. Progress in private windows lasts only until you close the game center.

![FireDesk game center](screenshots/games.png)

Use the eye button in **Add widget** to preview examples. Each widget can have a fixed position, a photo, gradient, border, shadow and custom icon. Additional widgets and settings load on demand.

- A day planner can send one-time system notifications with your permission while Firefox is running. Notifications may display meeting details on the lock screen.
- Sticky notes support basic Markdown. Read later stores tags and reading status. Unit conversion and QR generation work locally. QR input is temporary.
- With permission, Firefox folders reflect live bookmark changes. Open tabs lets you switch, pin or close tabs in regular windows. Local activity counts page opens, link clicks and workspace switches over seven days without saving URLs. Removing the last activity widget clears the counts.
- Weather includes hourly and seven-day forecasts. RSS and currency refresh intervals are optional and run while FireDesk is active. Importing JSON clears automatic refresh schedules, notification flags and Firefox folder selections.
- The markets widget sends your chosen symbol and personal API key to [Twelve Data](https://twelvedata.com/terms) when you request prices. Use a plan that permits personal display. Only the symbol list is saved. The key and quotes stay in the open widget's memory.
- Choosing Yandex or opening FireDesk with Yandex already selected automatically fetches a missing search icon from Wikimedia Commons. After verification the local copy works offline. You can retry from settings.

## Make it yours

- Open **… → Widget appearance** to customize fonts, text size, background opacity, blur and corners. Hide the title and icon together for a compact layout.
- Collapse, expand, duplicate or move widgets between workspaces. Pin a widget to share its contents while keeping a separate layout on each workspace.
- Quick access and bookmark groups now show larger icons. If you clear site data from the shield on a FireDesk tab, the open tab restores cached icons across workspaces. Use **… → Refresh site icons** once for icons lost in older versions.
- Resize Quick access to fit more shortcuts per row. Hover over a shortened name to see it in full.
- Adding links or copying bookmarks fetches site icons. Use **… → Refresh site icons** for links already in the widget. If a site is unavailable, the previous icon stays in place.
- In Quick access, choose **+ → From Firefox bookmarks**, check links and click **Add selected**. Drag icons to rearrange them. **… → Clear all links** clears the group after confirmation and preserves your Firefox bookmarks and tabs.

- Choose which desktop elements and individual widgets are visible in **Settings → What to show**. Set a shared widget color or keep separate colors.
- Browse nested Firefox bookmark folders via **Settings → All bookmarks**. Use **History** in the top bar to find a page or clear visits. Deleting a page removes all visits to its URL from Firefox after confirmation.
- Open a widget’s **…** menu to adjust photo framing, configure RSS feeds or convert currencies. Refresh a feed and save to display available cover thumbnails.
- Switch between workspaces, rearrange widgets and choose a centered, expanding or full-width layout.
- Add bookmarks, search the web, take notes, manage tasks and calendar entries or check weather in several cities.
- Use a focus timer, countdown, world clocks, calculator, habit tracker, Kanban board, photo frame, saved tab sessions, RSS reader and currency converter.
- Choose one of five presets or combine your own wallpaper with gradients, widget colors, blur and clock styles. Save your favorite combinations.
- Choose from English, Russian, German, Spanish, French, Portuguese, Chinese, Japanese, Hindi and Arabic.

![FireDesk with the Flame preset](screenshots/flame.png)

## Updates and privacy

No FireDesk account is needed. FireDesk stores its SQLite dashboard and update preferences in Firefox extension storage and keeps a second local copy in IndexedDB. Existing data migrates automatically when you upgrade. If you clear site data from the address bar on a FireDesk tab, the open tab can restore your desktop and update preferences from memory. If all copies are lost, restore an earlier JSON export. Saved links, tasks, notes and calendar entries work offline. Fonts and the default wallpaper are bundled.

In the standard build, open **Settings → Updates** to check manually, change the interval, turn off automatic checks or hide notifications. A flame next to Settings announces a new release. You can open the release page, snooze the reminder for a day or skip that version. Checks request public release metadata from GitHub without sending your desktop contents or installed version. GitHub receives ordinary network information such as your IP address. In the automatic build, Firefox retrieves the update manifest and signed packages from GitHub.

Firefox may request access to the selected sites when you add links or refresh icons. Declining still saves the links. FireDesk checks each site's homepage for the largest available icon, then tries standard favicon paths if needed. Requests use HTTPS without cookies, a referrer or the saved page path and query. The site may point to a separate image host. When you open a shortcut with a missing icon, FireDesk retries after the page loads if access was already granted. When Yandex is selected and its search icon is missing, FireDesk fetches it automatically from upload.wikimedia.org without cookies, a referrer or search terms. Icons are cached locally and excluded from dashboard exports.

Choose a Firefox search provider or Yandex from the icon next to the search field. If Yandex is missing from Firefox, choosing it and submitting a query opens yandex.ru directly. Firefox bookmark, history and tab access are optional. Browsing history is read only when the panel is open and is excluded from FireDesk backups. Weather uses [Open-Meteo](https://open-meteo.com/) with the names and coordinates of cities you select. The exchange rates widget uses [Frankfurter](https://frankfurter.dev/). The Utilities converter downloads a [daily rate table](https://github.com/fawazahmed0/exchange-api) through jsDelivr and keeps the last table for offline use. The amount and selected currencies stay local. When you add or refresh a feed, FireDesk requests the feed you select and may fetch cover images from other HTTPS hosts without cookies or a referrer. Thumbnails are saved with the headlines. A JSON export may contain private links, session URLs, notes and images.

## About this repository

This repository hosts signed releases, documentation, screenshots and [third-party notices](licenses/). GitHub’s automatically generated source archives contain these public files. To install FireDesk, use an XPI from the release assets. SHA-256 checksums are included with each release.

FireDesk is an independent project. Mozilla, Firefox and other service names and logos belong to their respective owners. Signing by Mozilla does not imply endorsement.
