# MCSS2 - Minecraft Server Save 2

![header](readme_header.png)

An improved automated backup utility for Minecraft servers with local storage, optional dimension support, and Discord notifications.

## Description

MCSS2 (Minecraft Server Save 2) is the successor to MCSS, a Go-based backup tool for Minecraft server administrators. This version removes the FTP dependency in favor of local storage, adds optional Nether and End dimension backups, and improves the configuration system.

## Features

- **Selective Region Backup:** Save only the region files within a specified diameter from spawn
- **Optional Dimension Support:** Configure whether to backup Nether and/or End dimensions
- **Automatic Dimension Scaling:** Nether backup diameter automatically calculated (1:8 ratio)
- **Player Data Backup:** Includes player data files in each backup
- **Local Storage:** Saves backups to a configurable local directory (no FTP required)
- **Backup Rotation:** Maintains one month of daily backups plus yearly monthly snapshots
- **Discord Notifications:** Sends detailed backup reports via Discord webhook
- **Compressed Archives:** Creates tar.gz archives for efficient storage
- **Improved Config Location:** Reads config from executable directory

## What's New in V2

- Removed FTP dependency - backups stored locally
- Optional Nether dimension backup
- Optional End dimension backup
- Configuration file location relative to executable
- Simplified backup management
- Improved error handling

## Tech Stack

- **Language:** Go (Golang)
- **Dependencies:**
  - `github.com/mholt/archiver` - Archive creation
  - `github.com/jinzhu/now` - Date/time utilities
- **Notification:** Discord Webhooks

## Requirements

- Go 1.11 or later
- Sufficient disk space for backups
- Discord webhook URL (optional, for notifications)

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/dootbin/MCSS2.git
   cd MCSS2
   ```

2. Install dependencies:
   ```bash
   go mod download
   ```

3. Build the application:
   ```bash
   go build -o mcss2
   ```

4. Configure the `config.json` file (see Configuration section)

## Configuration

Create or edit `config.json` in the same directory as the executable:

```json
{
  "SaveDir": "/path/to/backup/storage",
  "ServerRootDirectory": "/home/user/servers",
  "SaveDiameter": "500",
  "SaveName": "MyServerBackup",
  "ServerName": "minecraft_server",
  "WorldName": "world",
  "WebHookURL": "https://discord.com/api/webhooks/...",
  "SaveEnd": "1",
  "SaveNether": "1"
}
```

### Configuration Options

| Option | Description |
|--------|-------------|
| `SaveDir` | Directory where backups will be stored |
| `ServerRootDirectory` | Root directory containing your Minecraft server |
| `SaveDiameter` | Diameter in blocks to save around spawn |
| `SaveName` | Prefix for backup file names |
| `ServerName` | Name of the folder containing your server jar |
| `WorldName` | Name of the world folder to backup |
| `WebHookURL` | Discord webhook URL for notifications |
| `SaveEnd` | Set to "1" to backup The End dimension, "0" to skip |
| `SaveNether` | Set to "1" to backup Nether dimension, "0" to skip |

### Dimension Scaling

- **Overworld:** Uses `SaveDiameter` directly
- **Nether:** Automatically uses `SaveDiameter / 8` (due to 1:8 coordinate ratio)
- **End:** Uses `SaveDiameter` directly

## Usage

Run the backup utility:

```bash
./mcss2
```

For automated backups, add to crontab:

```bash
# Daily backup at 4 AM
0 4 * * * /path/to/mcss2
```

## Project Structure

```
MCSS2/
├── main.go              # Main application logic
├── config.json          # Configuration file
├── config/
│   └── config.go        # Configuration parsing
├── copy/
│   └── copy.go          # File copy utilities
├── messenger/
│   └── messenger.go     # Discord webhook integration
├── README.md
└── readme_header.png    # Header image
```

## World Structure Support

The utility expects standard Minecraft server world structure:

```
ServerRootDirectory/
└── ServerName/
    └── WorldName/
        ├── region/              # Overworld regions
        ├── playerdata/          # Player data
        └── ...
    └── WorldName_nether/
        └── DIM-1/
            └── region/          # Nether regions
    └── WorldName_the_end/
        └── DIM1/
            └── region/          # End regions
```

## Backup Naming Convention

Backups are named using the pattern: `{SaveName}.{Month}.{Day}.{Year}.tar.gz`

Example: `MyServer.1.15.2024.tar.gz`

## Backup Rotation Policy

- **Daily backups:** Kept for one month (rolling 30 days)
- **Monthly backups:** End-of-month backups retained for one year
- Old backups are automatically deleted from the save directory

## Discord Notifications

The utility sends detailed reports including:
- Region copy status for enabled dimensions (Overworld, Nether, End)
- Number of regions copied vs. expected
- Player data copy status
- File deletion status for rotation
- Overall backup completion status

## Comparison with MCSS v1

| Feature | MCSS v1 | MCSS2 |
|---------|---------|-------|
| Storage | FTP Server | Local Directory |
| End Dimension | No | Optional |
| Nether Dimension | Always | Optional |
| Config Location | Working Directory | Executable Directory |
| Dependencies | cURL required | No external tools |

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is available for use under standard open source terms.

## Author

Benjamin Miles - 2019
