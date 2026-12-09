# BeneathOresaDeck‑Manager

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-e11d48?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-0891b2?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-0369a1?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-db2777?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a> <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-16a34a?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a>
</div>

**BeneathOresaDeck‑Manager** is a lightweight, cross‑platform tool designed to streamline the management of your deck‑building workflow for the card game *Beneath Oresa*. Whether you are a casual player looking to keep your collection organized or a competitive strategist needing quick access to deck statistics, this utility gives you a single, intuitive interface to create, edit, export, and analyze decks, all while keeping your card data in sync with the official game database.

> *Why this repository?*
> The official game client offers a basic deck editor, but it lacks advanced filtering, bulk editing, and the ability to export decks to external formats. BeneathOresaDeck‑Manager fills that gap with a feature‑rich, open‑source solution that respects the game's terms of service and focuses solely on user‑generated content.

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Configuration](#configuration)
- [Usage](#usage)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

BeneathOresaDeck‑Manager is built with **Electron** and **React** on the front end, and **Node.js** on the back end. It runs on Windows, macOS, and Linux, and can be bundled into a single executable for each platform. The core idea is to provide a **declarative** way of describing a deck: you load a JSON representation of your card collection, then use the UI to drag‑and‑drop cards into slots, apply filters, and instantly see the resulting deck cost, rarity distribution, and play‑style metrics.

The application ships with a **built‑in updater** that pulls the latest card database from the official API (or a mirror if you prefer). This ensures that card names, images, and stats stay current without you having to manually download new files. All user data is stored locally in a lightweight SQLite database, meaning your decks are portable across machines as long as you export/import them.

---

## Key Features

- **Unified Card Repository** – Import your entire card collection from the official API or a local JSON file. The app automatically resolves missing images and metadata.
- **Advanced Filtering & Sorting** – Filter cards by rarity, type, cost, or any custom tag. Sort results alphabetically, by power, or by custom priority.
- **Drag‑and‑Drop Deck Building** – Create decks by dragging cards from the collection into a 30‑card deck area. The UI highlights legal slots and prevents duplicate cards beyond allowed limits.
- **Bulk Operations** – Add or remove multiple cards with a single click. Use the “Bulk Add” dialog to specify a list of card IDs or names and the desired quantity.
- **Export & Import** – Export decks to JSON, CSV, or a custom `.deck` format that can be imported back into the app. Share decks with friends by sending the exported file.
- **Deck Statistics** – Real‑time analytics including total cost, average rarity, most common archetype, and a visual heatmap of card types.
- **Custom Tags & Notes** – Tag any card with user‑defined labels (e.g., “Tough”, “Combo”, “Sideboard”) and add personal notes that are searchable.
- **Theme & Accessibility** – Switch between light, dark, or high‑contrast themes. All controls are keyboard‑navigable and screen‑reader friendly.
- **Cross‑Platform Synchronization** – Export your entire SQLite database to sync across devices. The app can also read a backup file to restore a previous state.
- **Offline Mode** – Once the database is downloaded, you can use the app without an internet connection. All features remain functional.
- **Extensible Plugin System** – Future versions will support third‑party plugins to add new importers, exporters, or visualizations without modifying core code.

---

## Configuration

### 1. Application Settings

Upon first launch, the app will prompt you to set a few preferences. These are stored in `~/.beneathoresadeckmanager/config.json` (Linux/macOS) or `%APPDATA%\BeneathOresaDeckManager\config.json` (Windows).

| Setting | Description | Default |
|---------|-------------|---------|
| `databaseUrl` | URL of the card database API. | `https://api.beneathoresadeck.com/cards` |
| `updateInterval` | How often the app checks for new card data (in minutes). | `1440` (once per day) |
| `theme` | UI theme. | `system` (auto‑detect) |
| `language` | Interface language. | `en` |
| `autoBackup` | Whether to create a daily backup of the SQLite database. | `true` |
| `backupLocation` | Directory where backups are stored. | `~/Documents/BeneathOresaDeckManager/Backups` |

### 2. Custom Tags

Tags are defined in `tags.json` in the same config directory. The format is:

```json
{
 "tags": [
    {"name": "Tough", "color": "#FF0000"},
    {"name": "Combo", "color": "#00FF00"},
    {"name": "Sideboard", "color": "#0000FF"}
 ]
}
```

You can add or remove tags at any time; the UI will reflect changes immediately.

### 3. Database Path

The SQLite database is stored in the app data folder under `db.sqlite`. If you prefer to store it elsewhere, set the `databasePath` in the config file.

---

## Usage

Below is a step‑by‑step guide to get the most out of BeneathOresaDeck‑Manager.

### 1. Launching the App

- **Windows** – Double‑click `BeneathOresaDeckManager.exe`.
- **macOS** – Open the `.app` bundle from the `dist` folder.
- **Linux** – Run `./BeneathOresaDeckManager` from the terminal or double‑click the executable.

The first time you run the app, it will download the latest card database (~120 MB) and create the SQLite file. This may take a few minutes depending on your connection speed.

### 2. Importing Your Collection

If you already have a JSON export from the official client, click **File → Import Collection** and select the file. The app will parse the JSON, resolve any missing metadata, and populate the collection view.

If you prefer to use the built‑in downloader:

1. Go to **Settings → Database**.
2. Ensure `databaseUrl` points to the official API.
3. Click **Refresh**. The app will fetch the latest card list and store it locally.

### 3. Building a Deck

1. **Open Collection** – The left pane shows all available cards. Use the filter bar to narrow down the list.
2. **Drag & Drop** – Drag a card from the collection into the deck area on the right. Each card can be added up to its allowed maximum (usually 3 copies).
3. **Adjust Quantity** – Click the quantity badge on a card in the deck to change the number of copies.
4. **View Stats** – The bottom panel updates in real time, showing total cost, rarity distribution, and other metrics.
5. **Save Deck** – Click **File → Save Deck**. Give it a name and optional description.

### 4. Exporting a Deck

- **JSON** – Ideal for sharing with other players or importing into other tools.
 `File → Export Deck → JSON`

- **CSV** – Useful for spreadsheet analysis.
 `File → Export Deck → CSV`

- **Custom `.deck`** – A compact binary format for the official client.
 `File → Export Deck → .deck`

### 5. Importing a Deck

`File → Import Deck` and select a JSON, CSV, or `.deck` file. The app will merge the deck with your collection, adding any missing cards automatically.

### 6. Managing Tags & Notes

- **Tag a Card** – Right‑click a card in the collection and choose **Tag**. Select existing tags or create a new one.
- **Add Note** – In the card detail view, type your note in the text area. Press **Save** to persist it.

### 7. Synchronizing Across Devices

1. **Export Database** – `File → Export Database`. This creates a `db_backup.sqlite` file.
2. **Import Database** – On another machine, place the file in the app data folder or use `File → Import Database`. The app will replace the current database after confirmation.

---

## Troubleshooting

| Symptom | Possible Cause | Fix |
|---------|----------------|-----|
| **App crashes on startup** | Corrupted SQLite file. | Delete `db.sqlite` and restart; the app will rebuild the database. |
| **Card images missing** | Network error during image download. | Go to **Settings → Database** and click **Refresh Images**. |
| **Deck shows duplicate cards beyond allowed limit** | Bug in card limit enforcement. | Ensure you are using the latest build; if the issue persists, open an issue on GitHub. |
| **Exported JSON is empty** | Export path not writable. | Verify permissions on the target folder. |
| **Search filter not working** | Cache not cleared after adding new tags. | Restart the app or click **Clear Cache** in settings. |

If none of the above solutions resolve your issue, please open a new issue on GitHub with a detailed description and any relevant logs.

---
