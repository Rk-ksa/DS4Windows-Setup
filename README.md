# DS4Windows 3.3.3 x64 Setup (Unofficial)

This package installs the DS4Windows 3.3.3 x64 application for the current Windows user.

## Requirements

- Windows 10 or 11, 64-bit.
- Microsoft .NET 8 Desktop Runtime, x64. If it is missing, install it from the [official Microsoft download page](https://dotnet.microsoft.com/download/dotnet/8.0).

## Install

1. Download `DS4Windows-3.3.3-x64-Setup.exe` from the repository's main page.
2. Run it. It installs to `%LocalAppData%\Programs\DS4Windows`, creates Desktop and Start Menu shortcuts, and registers an uninstall entry under Windows Apps.
3. Launch DS4Windows. Follow its welcome screen to install ViGEmBus if prompted. HidHide and FakerInput are optional.
4. To remove it, open **Settings → Apps → Installed apps** and uninstall **DS4Windows 3.3.3 (Unofficial)**.

The installer does not include the .NET runtime. Personal profiles, settings, and logs from the build computer are not included. Uninstalling the app preserves the current user's DS4Windows settings in `%AppData%\DS4Windows`.

## Source and license

DS4Windows is licensed under GPL-3.0. See the [upstream source and releases](https://github.com/ds4windowsapp/DS4Windows/releases) and the [full GPL-3.0 license](https://www.gnu.org/licenses/gpl-3.0.txt). This is an unofficial installer package and is not an official DS4Windows release.

## Integrity

See `SHA256SUMS.txt` for the installer checksum.
