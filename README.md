# SysAudit

A portable, single-file Windows system audit tool. Copy one `.exe` to a USB drive, double-click it, press **Scan**, and get an inventory of the computer you're standing at. No installer, no admin rights required, no internet connection needed.

Results are saved next to the exe, so the drive keeps a history of every machine you've audited.

> **Authorized use only.** Run SysAudit only on computers you own or have explicit permission to audit.

## Features

- **One file, no install.** Everything (server, scanner, dashboard UI) is compiled into a single `SysAudit.exe`.
- **Own app window.** Opens in a standalone window (no tabs, no address bar, no console) using Microsoft Edge, which ships with Windows 10 and 11. Chrome and Brave also work.
- **Dashboard with a Scan button** and a **Recent computers** list. Open any entry to see its full details.
- **Saved on the drive** in `SysAuditData\computers.json`. Export everything to JSON, delete single scans, or clear all.
- **Read-only.** It collects information and never changes the system.
- **Local only.** The built-in server listens on `127.0.0.1`. Nothing is ever sent over the network.

## What a scan collects

| Category | Details |
|---|---|
| Operating system | Edition, version, build, architecture, install date, last boot |
| Hardware | Manufacturer, model, CPU, RAM, graphics, BIOS version and serial number |
| Storage | Fixed drives with size and free space |
| Network | Adapters, MAC addresses, IP addresses |
| Software | Installed programs with version and publisher |
| Accounts | Local account names and whether they are enabled |
| Patching | The 15 most recent Windows updates |
| Security posture | Antivirus products detected, firewall profile status, listening TCP ports |

## Usage

1. Download `SysAudit.exe` from the [Releases](../../releases) page.
2. Copy it to a USB drive (or anywhere you like).
3. Double-click it.
4. Press **Scan this computer**. A scan takes roughly 10 to 40 seconds.
5. Close the window when you're done. The program exits completely, so you can eject the drive right away.

Run it as administrator for the most complete results. Some queries (local accounts, firewall state, antivirus) can come back empty without elevated rights.

### Where data is stored

Scans are saved to `SysAuditData\computers.json` in the same folder as the exe. If that location is read-only, SysAudit falls back to `%AppData%\SysAudit` and tells you in the dashboard. The most recent 200 scans are kept.

> The saved data includes things like serial numbers, MAC and IP addresses and installed software lists. Treat the `SysAuditData` folder as sensitive, and don't commit it to a public repository.

## Requirements

- Windows 10 or 11 (64-bit)
- Windows PowerShell 5.1 (built in), used to query system information
- Microsoft Edge, Chrome or Brave for the app window. If none is found, SysAudit opens your default browser instead.

## Troubleshooting

**Windows SmartScreen or antivirus warns about the file.**
The exe isn't code-signed, so Windows shows an "unknown publisher" warning. Choose *More info*, then *Run anyway*.

**A scan note says details could not be collected.**
PowerShell may be restricted on that computer (for example by a school or work policy, or security software). SysAudit still saves the basics (hostname, user, network adapters) and writes the full PowerShell output to `SysAuditData\last-scan-debug.txt`. Include that file when opening an issue.

**Some sections show "Not available".**
Try running as administrator.

## Disclaimer

This tool is provided as is, without warranty. You are responsible for using it lawfully and only on systems you are authorized to audit.

## License

Add a license of your choice here (for example [MIT](https://choosealicense.com/licenses/mit/)).
