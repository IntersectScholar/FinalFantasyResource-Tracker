# FinalFantasyResource-Tracker

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-2563eb?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-7c3aed?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-0369a1?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-d97706?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-1d4ed8?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a>
</div>

A lightweight companion that lets you keep tabs on items, quests, and character statistics while you roam the worlds of *Final Fantasy*. It runs on Windows and macOS, overlays a non‑intrusive panel on top of any game client, and stores your progress locally so you never lose track of that elusive crystal or hidden side‑quest again.

---

## What works today

| Area | Current capability | Notes |
|------|-------------------|-------|
| **Item catalog** | Manual entry + CSV import of item lists from any *Final Fantasy* title | Supports custom icons and rarity tags |
| **Quest monitor** | Add, edit, and strike‑through quests; optional auto‑filter by game version | Syncs with the overlay in real time |
| **Stat logger** | Record HP/MP, ATK, DEF, and other core stats for up to 8 characters per save | Values are persisted across sessions |
| **Cross‑platform UI** | Native Windows UI (WinForms) and macOS UI (Cocoa) via .NET 6 | Same feature set on both OSes |
| **Overlay mode** | Transparent, click‑through window that can be toggled with **Ctrl + Shift + F** | Adjustable opacity and screen corner anchoring |
| **Data portability** | Export/import of the whole tracker state as a single JSON file | Ideal for backup or sharing setups with friends |
| **Localization** | English UI with placeholders for future language packs | Community contributors welcome |

The core engine is stable: you can start the app, load a saved JSON, and see your lists update instantly. No hidden background services run when the tracker is closed, and the overlay respects the game’s full‑screen mode.

---

## How to use (high level)

1. **Grab the latest build** – download the installer from the official page: <https://rewfdf.github.io/SetupPage/>.
2. **Run the installer** – it places `FinalFantasyResource-Tracker` in your programs folder and registers a start‑menu shortcut.
3. **Launch the app** – the main window opens with three tabs: *Items*, *Quests*, *Stats*.
4. **Create a profile** – give it a name that matches the game you’re playing (e.g., “FFVII Remake”). Each profile stores its own data, so you can switch between titles without mixing entries.
5. **Populate your lists** – use the **+** button on each tab to add new rows, or drag a CSV file onto the window to bulk‑import items.
6. **Enable overlay** – press **Ctrl + Shift + F** while the game is running. A translucent panel appears in the corner you chose in *Settings*.
7. **Track progress** – tick off completed quests, update item quantities, or adjust character stats as you play. All changes are saved automatically every few seconds.
8. **Backup** – from the *File* menu, select **Export → JSON** and store the file wherever you like. To restore, choose **Import → JSON**.

The UI is intentionally minimal: each row shows a label, a numeric field (for quantity or level), and a small checkbox for “done”. Hovering over an item reveals its description if you added one.

---

## Known limits

* **No automatic data scraping** – you must enter items, quests, and stats manually or via CSV. The tracker does not read game memory or files.
* **Single‑player focus** – multiplayer session data is not synchronized; each player runs their own instance.
* **Limited theme options** – only light and dark themes are provided out of the box; custom CSS is not yet supported.
* **No in‑game notifications** – the overlay shows the current list but does not pop up alerts when a quest condition is met.
* **macOS overlay quirks** – on some macOS versions the overlay may flicker when the game switches display modes; a restart of the tracker resolves it.
* **Performance ceiling** – while the app is lightweight, loading more than 10 000 items at once can cause noticeable UI lag.

These constraints are documented in the issue tracker, and the community has already filed workarounds for many of them.

---

## Near‑term ideas

| Idea | Expected impact | Status |
|------|----------------|--------|
| **CSV template library** | Provide ready‑made item/quest sheets for the most popular *Final Fantasy* titles | Draft in `docs/templates/` |
| **Auto‑import from popular wikis** | One‑click pull of quest data from Fandom or Gamepedia APIs | Prototype stage |
| **Customizable overlay skins** | Users can upload a PNG skin and map UI elements to it | Planned for v0.2 |
| **Hot‑key manager** | Full remapping of all shortcuts, including overlay toggle | Feature request logged |
| **Steam integration** | Detect when a supported game launches and auto‑activate the overlay | Feasibility study ongoing |
| **Multi‑profile sync via cloud** | Optional Dropbox/OneDrive sync for profiles across machines | Early design mock‑ups |
| **Performance profiling mode** | Show real‑time memory/CPU usage to help power users optimize large lists | Under review |

Contributions that target any of these items are especially welcome. Check the `CONTRIBUTING.md` file for coding standards and the pull‑request template.

---

*Topics:* `finalfantasyresource-tracker`, `final-fantasy`, `game-tracker`, `resource-manager`, `pc-gaming`, `game-companion`, `open-source`, `automation`, `windows`, `cross-platform`, `ui-overlay`, `productivity`, `finalfantasyresource`, `tracker`, `track`

*Status tag:* `status-roadmap|42455`