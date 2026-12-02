# Umbra

Umbra is a private, AMOLED-dark Firefox-based browser for Windows and Arch Linux,
built on **Firefox ESR 153.8.0esr** with Manifest V2 extension support, uBlock
Origin built in, native vertical tabs, containers, userscripts and Firefox Sync.

This repository hosts **release downloads only**. The source code is not
published.

## Download

Grab the latest build from [Releases](../../releases/latest). Each release
contains the Windows and Linux installers, portable archives, the Arch package
and a `SHA256SUMS.txt` file.

| Platform | File | What it is |
|---|---|---|
| Windows | `Umbra-Setup-x64.exe` | Per-user installer (no administrator access needed) |
| Windows | `umbra-win64-153.8.0esr.zip` | Portable build; unzip and run `Umbra.cmd` |
| Arch / CachyOS | `Umbra-Installer-linux-x86_64.run` | Per-user installer with a desktop entry |
| Arch / CachyOS | `umbra-linux64-153.8.0esr.tar.gz` | Portable build; extract and run `umbra` |
| Arch / CachyOS | `umbra-browser-153.8.0esr.1.0.1-1-x86_64.pkg.tar.zst` | pacman package |

## Install

### Windows

Run `Umbra-Setup-x64.exe`. It installs under
`%LOCALAPPDATA%\Programs\Umbra`, stores the profile in
`%LOCALAPPDATA%\Umbra\Profile`, protects it with current-user NTFS permissions,
and creates Start Menu and desktop shortcuts. Uninstall it from Settings → Apps
or the Start Menu; the browser profile is kept.

The portable ZIP keeps its profile inside the extracted folder.

### Arch / CachyOS

```bash
chmod +x Umbra-Installer-linux-x86_64.run
./Umbra-Installer-linux-x86_64.run
```

The installer puts Umbra under `~/.local/opt/umbra` and creates a desktop entry.
Remove it with `./Umbra-Installer-linux-x86_64.run --uninstall`; the profile in
`~/.local/share/umbra/profile` is kept.

Or install the package:

```bash
sudo pacman -U umbra-browser-153.8.0esr.1.0.1-1-x86_64.pkg.tar.zst
```

## Verify the download

Every release includes `SHA256SUMS.txt`:

```bash
sha256sum -c SHA256SUMS.txt
```

On Windows, compare the output of `Get-FileHash <file> -Algorithm SHA256` with
the matching line.

## First run

On a fresh profile, Umbra asks you to choose a default search engine (Startpage
is preselected), whether to enable container tabs, and whether to use horizontal
or vertical tabs. Every choice can be changed later in Settings.

The Windows installer includes the optional, default-on Umbra HID Bridge
(OpenMouse); clear its checkbox in the component list to skip it. The bridge
runs only while an allowed OpenMouse page is open and can be controlled under
Settings → Tabs and browsing → Performance.

## Notes

- Builds are unsigned. Windows SmartScreen or Defender may warn on first launch;
  allow the file if you trust the download.
- After updating an existing profile, fully quit and reopen Umbra twice so
  uBlock Origin refreshes its cached managed settings.
- Umbra Toolkit and FMHY SafeGuard can be removed from `about:addons`. Use
  **Settings → Tabs and browsing → Bundled extensions → Restore bundled
  extensions** (or **Tools → Restore bundled extensions**) to install either
  bundled XPI again without reinstalling the browser.

## License

Umbra's own code is MIT-licensed. It repackages Firefox ESR, which is licensed
under the Mozilla Public License 2.0, and includes third-party add-ons under
their own licenses. The full `LICENSE` and `THIRD_PARTY.md` notices are included
in every download.

Umbra is an independent build and is not affiliated with, endorsed by, or
supported by Mozilla. Firefox is a trademark of the Mozilla Foundation.
