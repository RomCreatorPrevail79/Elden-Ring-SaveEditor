# Elden‑Ring‑SaveEditor

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-ea580c?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-9333ea?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a> <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-b45309?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-db2777?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-0284c7?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a>
</div>

**Elden‑Ring‑SaveEditor** is a cross‑platform, open‑source utility designed to read, modify, and back up the save‑game data of *Elden Ring*.
It provides a user‑friendly interface that allows players to fine‑tune character stats, inventory, and progression settings while keeping the original game files intact. The project is built with safety, privacy, and maintainability in mind, and it is fully compatible with Windows, macOS, and Linux.

---

## Overview

The *Elden Ring* community often seeks ways to experiment with character builds, inventory layouts, or to recover from accidental data loss. Elden‑Ring‑SaveEditor was created to address these needs without compromising the integrity of the original game files. By providing a simple, intuitive GUI and a powerful command‑line interface, the tool serves both casual players who want quick edits and advanced users who need granular control over save‑game metadata.

Key goals of the project:

- **Safety:** All edits are performed on copies of the original save file. The original data remains untouched until the user explicitly chooses to overwrite it.
- **Transparency:** The editor exposes the underlying data structure in a readable format, allowing users to verify changes before applying them.
- **Extensibility:** The codebase is modular, making it straightforward for contributors to add support for new save‑game fields or to port the tool to other games that use a similar data format.
- **Compliance:** The project adheres to the official *Elden Ring* end‑user license, ensuring that it only reads and writes data that the user has legitimately acquired.

---

## Key Features

- **Full Save‑Game Backup** – Create a timestamped backup of your current save file with a single click.
- **Stat Editing** – Modify Strength, Dexterity, Intelligence, Faith, Arcane, HP, and other core attributes.
- **Inventory Management** – Add, remove, or change quantities of items, weapons, and armor.
- **Progression Tweaks** – Unlock or lock specific game stages, adjust quest flags, and set checkpoint data.
- **Batch Operations** – Apply a series of changes from a JSON or CSV configuration file to streamline repetitive edits.
- **Undo/Redo Stack** – Revert changes in real time without needing to reload the save file.
- **Cross‑Platform Support** – Works seamlessly on Windows (64‑bit), macOS (Intel/Apple Silicon), and Linux (x86_64, ARM).
- **Command‑Line Interface** – Automate edits in CI pipelines, game modding scripts, or custom workflows.
- **Extensive Logging** – Detailed logs of all operations for audit and troubleshooting.
- **User‑Defined Macros** – Save frequently used edit sequences as macros for quick application.
- **Data Integrity Checks** – Verify checksum and file version before applying modifications.

---

## Configuration

The editor uses a lightweight configuration file (`config.yaml`) located in the same directory as the executable or in the user’s home directory (`~/.elden-ring-saveeditor/config.yaml`).
Below is a sample configuration file with detailed explanations of each setting:

```yaml
# config.yaml
# Path to the folder containing your Elden Ring save files.
save_directory: "C:\\Users\\User\\AppData\\Roaming\\Elden Ring\\Saves"

# Backup settings
backup:
 enabled: true # Toggle automatic backup creation.
 format: "yyyyMMdd_HHmmss" # Timestamp format for backup filenames.
 max_backups: 10 # Number of backups to keep; older ones will be deleted.

# Logging
logging:
 level: "INFO" # Options: DEBUG, INFO, WARNING, ERROR, CRITICAL
 file: "elden_ring_saveeditor.log"

# Supported languages
language: "en_US" # Change to "es_ES", "fr_FR", etc. for localized UI.

# UI preferences (GUI only)
ui:
 theme: "dark" # Options: light, dark, system
 window_size:
    width: 1024
    height: 768

# Security
security:
 require_password: false # Prompt for a password before editing a save file.

# Advanced
advanced:
 allow_raw_edit: false # Enable raw binary editing mode (not recommended).
```

**How to edit the configuration:**

1. Open `config.yaml` in any text editor.
2. Modify the values as desired.
3. Save the file and restart the editor to apply changes.

---

## Usage

### 1. Launching the Application

- **GUI**: Double‑click the `EldenRingSaveEditor.exe` (Windows), `EldenRingSaveEditor.app` (macOS), or run `./elden-ring-saveeditor` (Linux).
- **CLI**: Open a terminal and execute:

```bash
elden-ring-saveeditor --help
```

### 2. Selecting a Save File

- **GUI**:
 1. Click *File → Open* or press `Ctrl+O`.
 2. Navigate to the `save_directory` and choose the desired save file (typically named `slot_#.sav`).
 3. The editor will load the file and display its current state.

- **CLI**:

```bash
elden-ring-saveeditor --open "C:/Users/User/AppData/Roaming/Elden Ring/Saves/slot_1.sav"
```

### 3. Making Edits

#### GUI

- **Stats**: Use the numeric fields under the *Stats* tab to adjust core attributes.
- **Inventory**: Drag items into the inventory list or use the *Add Item* button.
- **Progression**: Toggle checkboxes in the *Progression* tab to enable or disable quests and stages.

#### CLI

```bash
# Example: Set Strength to 120
elden-ring-saveeditor --edit "stats.strength=120" --apply

# Example: Add 50 Runes
elden-ring-saveeditor --edit "inventory.runes+=50" --apply

# Example: Unlock all stages
elden-ring-saveeditor --edit "progression.*=true" --apply
```

All CLI operations support a `--dry-run` flag that outputs the changes without writing to the file.

### 4. Applying Changes

- **GUI**: Click *Apply* to write changes to the backup copy. The editor will prompt you to confirm the overwrite of the original file if you wish to replace it.
- **CLI**: The `--apply` flag writes changes directly. Use `--backup` to keep a backup automatically.

### 5. Saving Macros

1. Perform a series of edits in the GUI.
2. Click *Macros → Save Macro*.
3. Name the macro (e.g., `PowerBuild`).
4. Later, select the macro from *Macros → Run* to apply the same edits automatically.

### 6. Running Batch Scripts

Create a JSON file (`batch.json`) with the desired edits:

```json
{
 "stats": {
    "strength": 150,
    "dexterity": 90
 },
 "inventory": {
    "sword_of_light": 1,
    "health_potion": 20
 }
}
```

Run:

```bash
elden-ring-saveeditor --batch "batch.json" --apply
```

The editor will parse the JSON, apply the changes, and produce a log.

---

## Troubleshooting

| Issue | Symptom | Likely Cause | Fix |
|-------|---------|--------------|-----|
| **Application crashes on load** | Unexpected exit or error message | Corrupted save file or unsupported game version | Verify the save file integrity; ensure you are using the latest editor release. |
| **Changes not reflected in game** | Edit appears to work but game shows old data | Editor applied changes to a copy but not the active file | After applying, confirm that the original file is overwritten or that the game is pointing to the correct save slot. |
| **CLI returns “permission denied”** | Error when trying to write to the save file | File is locked by the game or insufficient OS permissions | Close Elden Ring, run the CLI as administrator/root, and try again. |
| **Inventory items appear missing** | Items added via editor do not show in game | Incorrect item ID or quantity format | Double‑check the item ID against the official database; use the *Search* function in the GUI to confirm. |
| **Backup folder not created** | No backups are stored | Incorrect `save_directory` path or write permission | Ensure the path is correct and that the user has write access. |
| **Logging shows “checksum mismatch”** | Editor refuses to apply changes | Save file has been modified outside of the editor | Restore from a backup or run the editor in *dry-run* mode to inspect changes. |

If your problem is not listed, please open an issue on GitHub with the following information:

- OS and version
- Elden Ring version
- Editor version
- Steps to reproduce
- Any relevant logs (copy the contents of `elden_ring_saveeditor.log`)

---
