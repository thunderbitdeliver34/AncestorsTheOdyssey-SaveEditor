# AncestorsTheOdyssey‑SaveEditor

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-4f46e5?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-db2777?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-0d9488?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-1d4ed8?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-9333ea?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
</div>

**Ancestors The Odyssey – Save Editor** is a cross‑platform, open‑source tool designed to read, edit, and rewrite the save files of *Ancestors The Odyssey* (PC, Linux, macOS). The project provides a clean, user‑friendly graphical interface as well as a lightweight command‑line mode, allowing players and modders to adjust character stats, inventory, quest progress, and world state without compromising the integrity of the game’s data structures.

> **Important** – The editor works with the official release versions of the game and is intended strictly for personal use and educational purposes. The software does not modify the game’s executable or any protected assets.

---

## Overview

*Ancestors The Odyssey* is an expansive survival‑sandbox that uses a complex binary format to store player progress. The native save files are 1‑2 MB, compressed, and contain encrypted segments that encode character attributes, equipment, and world‑state flags. Because the game is frequently updated, the community has long sought a reliable way to inspect and tweak these files.

This repository implements a fully‑functional editor that:

- Parses the proprietary save format into a human‑readable representation.
- Provides an intuitive interface for viewing and modifying every editable field.
- Validates changes against the game’s checksum and integrity rules before writing them back.
- Supports batch operations and scripting for advanced users.
- Keeps a full audit trail of edits, enabling easy rollback or comparison between versions.

The codebase is written in **Python 3.11+** and uses only open‑source dependencies. It is packaged as a single executable for Windows, macOS, and Linux, with optional source distribution for developers who wish to contribute or extend the tool.

---

## Key Features

| Feature | Description |
|---------|-------------|
| **Cross‑Platform GUI** | A responsive, modern interface built with PyQt 6, available on Windows, macOS, and Linux. |
| **Command‑Line Interface** | A lightweight CLI (`saveeditor --edit`) for batch processing, automation, and headless servers. |
| **Full Field Access** | Inspect and edit every modifiable field: health, stamina, inventory items, skill points, quest flags, world flags, etc. |
| **Integrity Checking** | Automatic checksum verification before and after edits; the editor refuses to write corrupt files. |
| **Undo / Redo Stack** | Unlimited undo/redo within a session; changes can be reverted without touching the original file. |
| **Export / Import JSON** | Export the entire save state to JSON for documentation or sharing; import JSON to overwrite selected fields. |
| **Scripting API** | A Python API (`ancestors_save`) that can be imported into custom scripts to programmatically modify saves. |
| **Batch Operations** | Apply the same change to multiple files (e.g., set all characters’ health to maximum). |
| **Localization Support** | The UI is fully translatable; new languages can be added by editing the `.qm` files. |
| **Version‑Aware** | The editor automatically detects the game version and uses the corresponding parser. |
| **Extensible Plugin System** | Optional plugins can add new UI panels or data transformations without altering core code. |

---

## Configuration

The editor stores user preferences in a small JSON file located in the user’s configuration directory:

- **Windows**: `%APPDATA%\AncestorsTheOdyssey-SaveEditor\config.json`
- **macOS**: `~/Library/Application Support/AncestorsTheOdyssey-SaveEditor/config.json`
- **Linux**: `~/.config/AncestorsTheOdyssey-SaveEditor/config.json`

Typical configuration options include:

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `theme` | `string` | `"system"` | UI theme (`light`, `dark`, or `system`). |
| `autosave_interval` | `int` | `300` | Seconds between automatic saves of the edited buffer. |
| `last_opened` | `string` | `""` | Path of the most recently opened save file. |
| `supported_versions` | `list` | `["1.0.0", "1.1.0"]` | Versions for which the editor is currently tested. |
| `log_level` | `string` | `"INFO"` | Logging verbosity (`DEBUG`, `INFO`, `WARNING`, `ERROR`). |

The editor will automatically create the configuration file on first launch. Users may edit the file manually to adjust the defaults, or use the **Preferences** dialog in the GUI.

---

## Usage

### 1. Launching the Editor

| Platform | Command |
|----------|---------|
| Windows | `AncestorsTheOdyssey‑SaveEditor.exe` |
| macOS | `open -a AncestorsTheOdyssey‑SaveEditor.app` |
| Linux | `./AncestorsTheOdyssey‑SaveEditor` |

If you prefer the command‑line mode:

```bash
# Edit a single file interactively
saveeditor --gui path/to/savefile.sav

# Apply a simple change and write back
saveeditor --set health=100 path/to/savefile.sav

# Export to JSON
saveeditor --export path/to/savefile.sav > mysave.json
```

### 2. Opening a Save File

1. **GUI** – Click **File → Open**, browse to the `.sav` file, and confirm.
2. **CLI** – Pass the file path as the last argument (see examples above).

The editor will automatically detect the game version and display a warning if the version is unknown.

### 3. Navigating the Data Tree

The left pane displays a hierarchical tree of all editable fields. Expand nodes to reveal sub‑objects such as:

- `PlayerStats` → `Health`, `Stamina`, `Mana`
- `Inventory` → `Items` → `Sword`, `Potion`
- `QuestLog` → `Quests` → `FindTheKey` → `Completed`

Double‑clicking a leaf node opens an inline editor where you can modify the value. For numeric fields, a spinbox is used; for strings, a text field; for booleans, a checkbox.

### 4. Modifying Fields

- **Direct Edit** – Change the value in the inline editor and press **Enter**.
- **Bulk Edit** – Right‑click a node and select **Set Value** to apply the same value to all child fields.
- **Undo/Redo** – Use `Ctrl+Z` / `Ctrl+Y` or the toolbar buttons.

### 5. Validating Changes

After editing, the editor updates the checksum displayed at the bottom. If the checksum changes, the editor warns you that the file will be considered modified. When you click **Save**, the editor writes the updated data and recalculates the checksum. If the checksum does not match the game’s expectations, a dialog will appear and the save will not be written.

### 6. Exporting and Importing

- **Export** – `File → Export → JSON` saves the current buffer to a JSON file.
- **Import** – `File → Import → JSON` loads a JSON file and merges it with the current buffer. Only fields present in the JSON will be updated; all other fields remain unchanged.

The JSON format is a direct representation of the save structure, making it easy to document or share specific modifications.

### 7. Running Scripts

The editor ships with a minimal Python API that can be used in external scripts:

```python
from ancestors_save import SaveFile

sf = SaveFile.load('path/to/savefile.sav')
sf.player_stats.health = 999
sf.inventory.items.append({'id': 42, 'count': 10})
sf.write('path/to/savefile.sav')
```

This API is useful for automated mod packs or for integrating the editor into larger toolchains.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| Editor crashes on launch | Missing runtime dependencies (e.g., PyQt 6) | Reinstall via the official installer or use the source distribution. |
| Save file refuses to open | Unsupported game version or corrupted file | Verify the file’s integrity with the game or use the **Repair** tool in the CLI (`saveeditor --repair`). |
| Checksum mismatch after editing | Incorrect field modification or missing checksum recalculation | Use the **Recalculate** button; ensure you did not change a protected field. |
| GUI freezes when editing large inventories | Memory usage spike | Close other heavy applications; increase `autosave_interval` or use CLI mode. |
| Import JSON fails with “unknown field” | JSON contains fields not present in current version | Update the editor to the latest release or edit the JSON to match the current schema. |
| Undo stack is empty after saving | Editor auto‑clears the stack on write | Use the **Keep History** option in Preferences. |

If the issue persists, consult the **Logs** tab (accessible via `View → Logs`) for detailed diagnostic information. The log file is located in the same directory as the configuration file.

---
