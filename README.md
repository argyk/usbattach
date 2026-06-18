# usbattach

Interactive CLI for attaching USB devices to WSL2 via [usbipd-win](https://github.com/dorssel/usbipd-win).

Instead of manually looking up bus IDs and typing `usbipd attach --wsl --busid X-Y`, run `usbattach` and pick a device from a numbered list.

## Demo

```
Querying usbipd...

Attachable USB devices:

  [1] 1-3  USB Serial Device (CP2102)  COM3
  [2] 2-1  USB Mass Storage Device     Shared
  [3] 3-2  Arduino Uno                 Attached  ✓ already attached

Select [1-3, q to quit]: 1

Attaching 1-3...

Done. WSL USB devices:
Bus 001 Device 002: ID 10c4:ea60 Silicon Labs CP210x UART Bridge
...
```

## Prerequisites

| Requirement | Notes |
|---|---|
| Windows 11 (or Windows 10 22H2+) | Required for WSL2 USB support |
| [usbipd-win](https://github.com/dorssel/usbipd-win/releases) ≥ 4.0 | Install on Windows |
| WSL2 | The script must be run from inside a WSL2 shell |
| `lsusb` | Usually pre-installed; `sudo apt install usbutils` if missing |

## Installation

```bash
# Copy the script to your local bin
cp usbattach ~/bin/usbattach
chmod +x ~/bin/usbattach

# Make sure ~/bin is on your PATH (add to ~/.bashrc or ~/.zshrc if needed)
export PATH="$HOME/bin:$PATH"
```

## Usage

1. **Bind the device once** (admin PowerShell on Windows — one-time per device):

   ```powershell
   usbipd bind --busid <BUSID>
   ```

2. **Attach from WSL** whenever you need the device:

   ```bash
   usbattach
   ```

   Select the device number and press Enter. The script attaches it and prints the updated `lsusb` output to confirm.

## How it works

1. Calls `powershell.exe usbipd list` to enumerate USB devices.
2. Filters out unbound ("Not shared") devices — only devices you've already bound are shown.
3. Presents a numbered menu, highlighting any already-attached devices in green.
4. Runs `usbipd attach --wsl --busid <BUSID>` on your selection.
5. Verifies the attachment with `lsusb`.

## Troubleshooting

**No devices listed**
The device isn't bound yet. In an admin PowerShell:
```powershell
usbipd list          # find the BUSID
usbipd bind --busid <BUSID>
```

**`powershell.exe` not found**
The script must be run inside WSL, not in a native Linux environment.

**Attach fails with a permissions error**
`usbipd bind` requires an admin shell. Re-run the bind step from an elevated PowerShell prompt.
