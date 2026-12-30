<div align="center">

<img src="docs/Winhanceport.png" alt="Winhance Portable logo" width="180">

# Winhance Portable

**Build a Windows `autounattend.xml` from any device, right in your browser.**

[🇬🇧 English](README.md) · [🇫🇷 Français](READMEfr.md)

🌐 **[Open Winhance Portable](https://kevinr99089.github.io/Winhance-Portable/)**

</div>

---

## What is Winhance Portable?

Winhance Portable is a single, self-contained HTML page that extends the idea behind [Winhance](https://github.com/memstechtips/Winhance) to more devices. Open it on a phone, a tablet or any computer, pick the Windows settings, apps and tweaks you want, and download the result:

- an `autounattend.xml` file, for a new Windows installation;
- a `.bat` or `.ps1` file, for a PC where Windows is already installed.

**Nothing is executed on the device where you open the page.** It only builds a file. The changes happen later, when you install Windows with the XML or run the script yourself.

## Why Winhance Portable?

Winhance is a great tool, but it runs on Windows. Winhance Portable lets you prepare the same kind of configuration from anywhere:

- **Any device**: Android, iOS, tablet, Linux, macOS or Windows. All it needs is a modern browser.
- **Made for phones first**: large touch targets, a floating bottom bar and category tiles.
- **No installation, no backend**: it is one static `.html` page hosted on GitHub Pages. You can also save the file and use it offline.
- **Private**: your choices stay in your browser's local storage and are never sent anywhere.

## Features

- **More than 900 options** in 4 families, with instant search. Tap a result to go straight to the option. Options that depend on another setting appear greyed out, below the setting that unlocks them.
- **Guided mode**: an optional step-by-step tour for first-time users.
- **Windows apps & features**: keep or remove built-in apps and capabilities, and turn on or remove features such as Hyper-V, Windows Sandbox or WSL.
- **External software**: more than 220 programs, installed through `winget`, with the Microsoft Store, Chocolatey or a direct download for a few of them.
- **Additions that are not in Winhance**, such as Bitwarden, NordPass, Signal, Quick Share, Docker Desktop, CPU-Z, GPU-Z, HWMonitor, OCCT, CrystalDiskMark, balenaEtcher, TranslucentTB, Logitech G HUB, SteelSeries GG and Corsair iCUE. They are marked with a red asterisk on the page.
- **Settings that are not in Winhance** either: a selection from [WinUtil](https://github.com/ChrisTitusTech/winutil), and privacy settings that block app access to your personal data, limit sync and reduce what Edge sends. They have the same red asterisk.
- **Clear descriptions**: when it is not obvious, the text says what turning a setting off or on blocks.
- **Optimizations**: privacy and security (including the AI features of Windows, Edge and Office), power (plugged in and on battery), gaming, updates, notifications and sound.
- **Customization**: theme, taskbar, Start menu, File Explorer, context menu, time, region and language.
- **Windows setup**: edition and product key, first-run screens, accounts, disk partitioning, computer name, your own installers and PowerShell scripts.
- **Presets** for one category or for all of them: **Winhance recommended** or **Windows default**.
- **Import** a `.winhance`, `.xml`, `.bat` or `.ps1` file to continue from it: the page detects the type by itself. For `.bat` and `.ps1`, only files made with WinHance Portable are supported, and they do not contain the options that only apply during Windows setup. Commands and scripts the page cannot display are kept, and you can untick the ones you do not want.
- **Contradiction check**: when you tap **Download**, before you choose a format, the page looks for choices that work against each other, such as removing Edge while no other browser is ticked. It lists them in one window: tick the ones to fix, then tap **Continue**.
- **Profiles**: save several configurations in your browser.
- **French and English interface**, chosen from the device language.
- **Light and dark themes** that follow the system setting.

## How to use it

1. Open [Winhance Portable](https://kevinr99089.github.io/Winhance-Portable/), or a saved copy of the page.
2. Pick a family in the bottom bar (**Software**, **Optimize**, **Customize**, **Setup**), then a category in the tiles. You can also use the search, or start **Guided mode** from the menu.
3. Make your choices:
   - **Windows apps**: checked = kept, unchecked = removed.
   - **Windows features**: choose **Unchanged**, **Turn on** or **Remove** from the list.
   - **External software**: checked = installed, unchecked = nothing is installed.
   - **Settings**: use the switch, or pick an option from the list. A blue marker shows what you changed.
4. Open the **Menu** and tap **Download**. If the page finds contradictions, tick the ones to fix. Then choose a format:

| File | When to use it | How |
| --- | --- | --- |
| `autounattend.xml` | New Windows installation | Put it at the root of your Windows installation USB drive, then start the PC from it |
| `WinHance-Apply.bat` (recommended) | Windows already installed | Double-click |
| `WinHance-Apply.ps1` | Windows already installed | Right-click, then run with PowerShell |

The `.bat` and `.ps1` files ask for administrator rights and a confirmation. They skip everything that only makes sense during setup, such as disks, accounts, edition and first-run screens. Windows may show a warning when you launch them, because they are not signed.

## Categories at a glance

| Family | Categories |
| --- | --- |
| Software | Windows apps & features, External software |
| Optimize | Privacy & Security, Power, Gaming & Performance, Updates, Notifications, Sound |
| Customize | Windows theme, Taskbar, Start menu, File Explorer, Context menu, Time, region and language |
| Setup | Windows, Screens, Account, Disk, Computer, Cleanup, Programs, Scripts |

## Good to know

> [!WARNING]
> The disk options in **Setup** erase the entire chosen disk without asking. Nothing is erased unless you turn them on.

> [!IMPORTANT]
> Passwords and product keys are written in plain text in the generated file. Do not share it.

- **Always test in a virtual machine before using a real PC.** These tweaks change deep system settings.
- Only the settings you change are added to the file, apart from a few whose original value depends on the PC, the region or the Windows version.
- **Windows default** removes your choices from the file. On a PC that was already modified, the `.bat` and `.ps1` files therefore do not restore the original values.
- By default, the XML selects Windows Home with a generic key, which does not activate Windows, and accepts the license agreement. Both can be changed in **Setup**.
- User settings (HKCU) apply to the **first account that signs in**, or to the account that runs the script.
- Installing external software requires an internet connection and App Installer (`winget`). If you removed it, the page offers to keep it.
- The contradiction check only knows the cases built into the page, and it does not read your own scripts.

## Credits

Winhance Portable is inspired by [Winhance](https://github.com/memstechtips/Winhance) ([winhance.net](https://winhance.net/index.html)) by memstechtips, and reuses parts of it. Some settings come from [WinUtil](https://github.com/ChrisTitusTech/winutil) by Chris Titus Tech. This is an independent project, not affiliated with or endorsed by the original authors or Microsoft.

AI-assisted (by Claude). Designed and directed by me.

## License

The original parts of this project are under the MIT License. The parts that come from Winhance remain under the [PolyForm Shield License 1.0.0](https://polyformproject.org/licenses/shield/1.0.0/), and those that come from WinUtil under its MIT License. See [LICENCE.md](LICENCE.md) for details.

## Disclaimer

This tool is provided as is, without any warranty. You are responsible for the configuration you generate and for testing it before using it.
