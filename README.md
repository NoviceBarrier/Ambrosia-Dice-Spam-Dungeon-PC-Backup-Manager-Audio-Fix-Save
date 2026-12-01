# Ambrosia Dice Spam Dungeon PC Backup Manager & Audio Fix

**Author:** NoviceBarrier
**Category:** Games, Trainers & Mods
**Domain:** gaming-utilities

---

## Overview

A lightweight, open‑source solution for managing save files of *Ambrosia Dice Spam Dungeon* on PC. It automates the backup process and resolves common audio glitches that can occur after updates or mod installations.

---

## Features

- **Automatic backups** of game saves with timestamped versions.
- **One‑click audio repair** to restore missing or corrupted sound files.
- **Configurable schedules** for periodic backup creation.
- **Simple command‑line interface** for integration with other scripts or mod managers.
- **Cross‑platform support** (Windows 10+ and Linux).

---

## Installation

1. Download the latest release from the setup page:

 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. Extract the archive to a location of your choice.

3. Ensure the `ambrosia-dice-spam-dungeon` folder is accessible (default path: `C:\Games\AmbrosiaDiceSpamDungeon`).

---

## Usage

### Command‑line

```bash
# Create a backup of the current save
ambrosia-backup --backup

# Repair audio files
ambrosia-backup --fix-audio

# Combine both actions
ambrosia-backup --backup --fix-audio
```

## Contributing

Contributions are welcome! Feel free to open issues or submit pull requests. Please follow these steps:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Commit your changes with clear messages.
4. Open a pull request targeting the `main` branch.

---

## License

This project is licensed under the **MIT License**. See the `LICENSE` file for details.

---

## Support

For questions, bug reports, or feature requests, open an issue on GitHub or join the discussion in the repository’s **Discussions** tab.

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```