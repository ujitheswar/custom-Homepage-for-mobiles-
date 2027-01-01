# Browser Homepage

A customizable, single-file browser homepage designed for mobile first (and desktop too). No build step, no frameworks, no accounts—just open `Browser_Homepage.html` and set it as your browser's homepage or start page.

## Features

- **Smart Search Bar**
  - Built-in engines (Google, Bing, DuckDuckGo, Brave, Wikipedia) plus custom search engines (`%s` templates).
  - Quick **search bangs**: `!g`, `!yt`, `!w`, `!d`, `!br`, `!b`, `!r`, and `!gh` with live pill indicators.
  - Direct URL detection and a **Top / Bottom** thumb-zone toggle.
  - Virtual keyboard resize guard so the grid stays clean while typing on mobile.

- **Android-Style Grid, Dock & Multi-Page Navigation**
  - Exact row/column placement with long-press lift and drag-and-drop.
  - **Pin to all pages** to turn any shortcut into a persistent cross-page dock item.
  - Multi-page support via the **Page Switcher** widget or horizontal touch-swipe gestures.
  - **4-second Undo toast** when deleting shortcuts, widgets, or pages.

- **Widgets**
  - **Grouped Shortcuts** (resizable folders with pinned visible icons and popup grid).
  - **Timetable & Now & Next** (color-coded weekly schedule with live current/next period tracking).
  - **Clock** (digital, stacked, or analog with optional seconds and greeting), **To-do**, **Notes**, **Weather** (Open-Meteo), **Countdown**, **Focus Timer**, **Calendar**, **Photo**, and **GIF**.
  - Smart refresh cadence pauses in background tabs and updates only what needs updating.

- **Theme Studio & Wallpapers**
  - Presets, custom accent colors, glass blur, opacity, roundness, borders, glow, and screen frame.
  - Ambient effects (flowers, leaves, sparkles, snow), custom stickers/GIF overlays, and live preview mode.
  - Dynamic `<meta name="theme-color">`, **Hide shortcut labels**, **Monochrome icons**, **Low-power mode**, and `prefers-reduced-motion` support.

- **Local Storage & Backup**
  - **IndexedDB media store** for wallpapers, stickers, uploaded logos, and photo/GIF widgets (with automatic migration from `localStorage` and fallback support).
  - **Full Homepage Backup (`.json`)** export/import for pages, shortcuts, widgets, timetable, search engines, theme, wallpaper, and embedded media.
  - Separate theme-only JSON copy/paste for sharing looks.

## Usage

1. Download `Browser_Homepage.html`.
2. Open it in your mobile or desktop browser (or host it on GitHub Pages for a clean URL).
3. **Long-press any empty space** (or right-click on desktop) to add shortcuts, add widgets, change wallpaper, or open Theme Studio.
4. Set it as your browser's homepage / start page.

## Backup & Sharing

Open **Change theme → Full homepage backup (all data)**:
- **Download backup** saves your entire setup and media as a single `.json` file.
- **Restore backup** loads a saved or shared `.json` file *(replaces your current setup—back up first).*
