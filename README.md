# WiNShort

WiNShort is a free, open-source Windows folder widget and launcher. Create a
customizable desktop shortcut for a folder, then browse and search its contents
in a compact icon-grid widget. It is built for Windows x64 with .NET 10.

## Features

- Configure a group with a name, folder, and icon.
- Choose from Aurora, Ocean, Sunset, Midnight, and Soft light themes.
- Search the selected folder and open its files, programs, links, and shortcuts.
- Use a rounded gradient design with a short fade-and-slide animation.
- Pin the created Desktop shortcut to the taskbar using Windows' **Pin to taskbar** option.

## Install and use

1. Download `WiNShort-Setup.exe` (recommended) or `WiNShort-win-x64.zip` from
   this repository's **Releases** page.
2. Run the installer, or extract the ZIP to a folder you control.
3. Start **WiNShort Studio** (`WiNShort.Configurator.exe`) and configure a group.
4. Save the group and open its Desktop shortcut to launch the widget.
5. Reopen the widget after changing group settings.

The installer installs for the current user and does not require administrator
access. The portable ZIP can be run without installing. Settings and a copy of
the selected icon are stored under `%LOCALAPPDATA%\WiNShort`.

## Windows Defender and SmartScreen

WiNShort does not make network requests, install services, or require
administrator access. It opens an item only when you click it, then hands that
item to Windows. A URL shortcut or a file opened by a network-capable program
may still connect to the internet. WiNShort is not a sandbox or a security
boundary; only choose folders and files you trust.

New or unsigned Windows applications can show a Microsoft Defender SmartScreen
warning because the publisher or download has not built a reputation. A warning
is not proof that a file is malicious, and this project cannot guarantee that
Defender or another antivirus will classify every build as safe. Do not disable
antivirus protection or bypass a warning unless you have independently verified
that the download came from this project's official release and understand the
risk.

If you believe a release was incorrectly detected, verify that it matches the
release published from this repository, scan it with your security software,
and [submit the file to Microsoft's Security Intelligence portal](https://www.microsoft.com/wdsi/filesubmission)
for false positive analysis. Include the exact release version and detection
name. Code signing can identify a publisher, but does not guarantee that
SmartScreen or antivirus warnings will disappear. Release maintainers should
publish SHA-256 checksums and build from the source corresponding to each release.
Generate a checksum in PowerShell with:

```powershell
Get-FileHash .\WiNShort-Setup.exe -Algorithm SHA256
```

## Build from source

Install the .NET 10 SDK on Windows and publish both apps:

```powershell
dotnet publish .\WiNShort.Launcher\WiNShort.Launcher.csproj -c Release -r win-x64 --self-contained true
dotnet publish .\WiNShort.Configurator\WiNShort.Configurator.csproj -c Release -r win-x64 --self-contained true
```

Place `WiNShort.exe` and `WiNShort.Configurator.exe` from their publish output
folders side by side. Run the configurator to create a group; its Desktop
shortcut launches the widget.

## License

WiNShort is licensed under the MIT License. See [LICENSE](LICENSE).
