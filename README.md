# Strike Base (1996) – Lutris installer

Lutris YAML installer for the DOS game **Strike Base** (1996), using the copy hosted on the Internet Archive.

## Install with Lutris

From the project directory:

```bash
lutris -i strike-base.yml
```

Or with the full path:

```bash
lutris -i /path/to/lutris-strike-base/strike-base.yml
```

In Lutris GUI: **Add game** → **Install from a local install script** → choose `strike-base.yml`.

## Requirements

- [Lutris](https://lutris.net/)
- **DOSBox** runner (installed by Lutris when you run the script)
- **python3** and **xorriso** (for extracting the game CD during install)
  - Arch: `sudo pacman -S libisoburn`
  - Debian/Ubuntu: `sudo apt install xorriso`

## Notes

- The installer downloads the archive, extracts it, then converts the CD image (BIN) to a directory so the game can read its data (avoids “Error opening BIGFILE CD”). The game runs from a custom DOSBox config that mounts C: and D: correctly.
