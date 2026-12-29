# DS4Windows 3.3.3 x64 Setup (Unofficial)

This release packages the DS4Windows 3.3.3 x64 application in a per-user Windows installer.

## Requirements

- Windows 10 or 11, 64-bit.
- Microsoft .NET 8 Desktop Runtime, x64. If it is missing, install it from the [official Microsoft download page](https://dotnet.microsoft.com/download/dotnet/8.0).

## Install

1. Download `DS4Windows-3.3.3-x64-Setup.exe` from the repository's main page.
2. Run it. It installs DS4Windows for the current Windows user and creates Desktop and Start Menu shortcuts.
3. Launch DS4Windows. Follow its welcome screen to install ViGEmBus if prompted. HidHide and FakerInput are optional.

The installer does not include the .NET runtime. It includes the complete DS4Windows application files and creates an uninstall entry. Personal profiles and logs from the build computer are not included.

## Source and license

DS4Windows is licensed under GPL-3.0. See the [upstream source and releases](https://github.com/ds4windowsapp/DS4Windows/releases) and the [full GPL-3.0 license](https://www.gnu.org/licenses/gpl-3.0.txt). This is an unofficial installer package and is not an official DS4Windows release.

## Integrity

See `SHA256SUMS.txt` for the installer checksum.
