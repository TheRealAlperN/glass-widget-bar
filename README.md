# Glass Widget Bar

A [Windhawk](https://windhawk.net) mod that puts a frosted-glass widget bar on your Windows desktop: an analog **clock**, a **calendar**, **music controls** and **notes**, all drawn inside one blurred-wallpaper glass frame. Scroll over any cell to switch its widget, like an iPhone widget stack.

![Glass Widget Bar in English, Turkish, German and Japanese, with the optional weather widget](screenshots/glass-widget-bar-weather.gif)

| Widget | What it does |
| --- | --- |
| **Clock** | Analog clock with an orange second hand |
| **Calendar** | Weekday, large day number and month grid; today is highlighted |
| **Music** | Whatever is playing right now (Spotify, browser, Media Player...) with cover art, progress and ⏮ ⏯ ⏭ buttons. Click or drag the progress bar to jump to another position (when the player allows it) |
| **Notes** | Quick notes on smoked glass. Click to write in a frosted-glass editor; notes stay on your PC |
| **Weather** | Optional, off by default (see below) |

## Widget stacks

Each of the three cells is a stack. Hover a cell and turn the mouse wheel to switch its widget with a card-stack animation; the dots on the left show the page. Every cell remembers its page.

![Scrolling over a cell switches its widget with a card-stack animation](screenshots/v061-stacks.gif)

## Edit mode and lock

Right-click the bar and choose **Edit widgets**: each cell shows its widget's name, and the dots become clickable. Pick a widget for every cell, then click **Done** to lock the pages, so a stray scroll no longer changes them. **Lock pages** in the same menu turns the lock on or off. No need to open the Windhawk settings.

![Edit mode: pick each cell's widget with the page dots, then Done locks the pages](screenshots/v061-edit-mode.gif)

## Notes

Click the Notes widget to open the island editor. Type a thought and press **Enter** or the yellow send button (**Shift+Enter** for a new line, **Esc** to close).

![Writing notes in the island editor with the send button](screenshots/v061-notes.gif)

Click a note to expand long text, double-click to edit it. Right-click a note to **Edit**, **Copy**, **Pin to top** or **Delete** it (a deleted note can be brought back with **Undo** for 5 seconds). The **…** menu opens the notes file in your text editor or shows it in Explorer.

![Expanding, editing, pinning, deleting and undoing notes](screenshots/v061-notes-manage.gif)

Notes are stored only on your PC, in `notes.txt` in the mod's storage folder, in a plain format you can read and edit yourself. Changes made in Notepad are picked up automatically. Notes are never sent anywhere.

## Languages

Labels, day names, month names, menus and the notes UI follow your **Windows display language** automatically, or you can pick one in the mod settings:

English · Türkçe · Deutsch · Français · Español · Italiano · Português (Brasil) · Nederlands · Polski · Русский · Українська · Čeština · Svenska · Dansk · Norsk bokmål · Suomi · Ελληνικά · Magyar · Română · Български · Bahasa Indonesia · Tiếng Việt · ไทย · हिन्दी · 日本語 · 한국어 · 简体中文 · 繁體中文

That is 28 languages. Other display languages fall back to English. The first day of the week follows your Windows regional format. Right-to-left languages are not supported yet. The translations are machine-assisted; corrections are very welcome (see [Contributing](#contributing)).

| Türkçe | Deutsch | 日本語 |
| --- | --- | --- |
| ![Turkish](screenshots/tr.png) | ![German](screenshots/de.png) | ![Japanese](screenshots/ja.png) |

## Install

1. Install [Windhawk](https://windhawk.net).
2. Open Windhawk, go to **Explore** and search for **Glass Widget Bar**, then **Install**.
   *(Or use the manual way below.)*

**Manual install:** in Windhawk click **Create a new mod**, replace everything in the editor with the contents of [`glass-widget-bar.wh.cpp`](glass-widget-bar.wh.cpp), press **Compile Mod**, then enable it.

## Usage and settings

- The bar sits on the **desktop layer**: windows cover it. Press **Ctrl+Alt+W** to bring it to the front, press again to send it back. Or set the layer to "Always on top" in the settings.
- Settings: language, position (top or bottom center), layer, distance from the screen edge, frame opacity and blur.
- Works on the primary monitor only, and expects a picture wallpaper. If your wallpaper is very bright, raise the frame opacity.
- The music widget reads the Windows media session, so every app that publishes one is shown. Browsers publish videos the same way as music, so a video playing in a browser can appear in the music widget. If that bothers you, set "Media from web browsers" to "Hide": browser sessions are then skipped and only other apps are shown (music inside a browser is hidden too). Or choose "Music only (auto)": a browser session is also shown when it reports an album title, which Spotify Web, YouTube Music and Apple Music web do (tested in Opera GX) and a plain YouTube video does not. This is a guess from the album field, not a certain split (a video with album data is shown, a song without album data is hidden). A browser is recognised by its app id (Chrome, Edge, Opera, Brave, Vivaldi, Yandex, Firefox); a browser that reports an id without its name, which Firefox may do, is treated like any other app and is not filtered.
- **Weather (optional, off by default).** In the settings, "Weather widget" adds the weather as a stack page and starts the chosen cell on it. With the default "Off" the mod never uses the network. When it is on, the mod contacts two Open-Meteo hosts over HTTPS. **geocoding-api.open-meteo.com** gets the city name you typed and the language code of the bar (it only localizes the place name), to find the coordinates. **api.open-meteo.com** then gets the coordinates, about every 15 minutes (every 2 minutes after a failed request; a city that is not found is not asked again until you change the settings). No API key, no account, and your location is never read from Windows or from your IP address. Weather data by [Open-Meteo.com](https://open-meteo.com/) (CC BY 4.0, free for non-commercial use). The credit "Open-Meteo.com" is shown in the weather area.
- Developed on Windows 11 (64-bit).

## Contributing

Issues and pull requests are welcome. To add or fix a language, edit the `kLangs` and `kUiTexts` tables near the top of `glass-widget-bar.wh.cpp` and add the language to the `language` setting list.

## Credits and license

The glass frame (rounded "squircle" corners, edge glow and edge lines) is ported from **MacOS Style Dock** by [Zach Vaughn](https://github.com/zachvdev), licensed GPL-3.0. This mod is therefore released under the **GNU GPL v3.0**, see [LICENSE](LICENSE).
