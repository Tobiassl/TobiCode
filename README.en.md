<p align="center"><img src="docs/logo.png" width="116" alt="TobiCode Portable"></p>

# TobiCode Portable & Remote

[Español](README.md) | [English](README.en.md)

Portable AI assistant for IT diagnostics, troubleshooting, system recovery and remote technical support.

[![Release](https://img.shields.io/github/v/release/Tobiassl/TobiCode?include_prereleases&color=087f8c)][all]
[![Preview](https://img.shields.io/badge/status-Preview-975600)][tag]
[![Downloads](https://img.shields.io/github/downloads/Tobiassl/TobiCode/total)][all]
[![Stars](https://img.shields.io/github/stars/Tobiassl/TobiCode?style=flat&color=087f8c)](https://github.com/Tobiassl/TobiCode)
[![Last commit](https://img.shields.io/github/last-commit/Tobiassl/TobiCode)](https://github.com/Tobiassl/TobiCode/commits/main/)

## Downloads · 1.0.0-preview

[![Windows x64](https://img.shields.io/badge/Windows-x64-0969da?style=for-the-badge)][win]
[![Linux x64](https://img.shields.io/badge/Linux-x64-08696e?style=for-the-badge)][linux]
[![macOS Intel](https://img.shields.io/badge/macOS-Intel-465569?style=for-the-badge)][intel]
[![macOS Apple Silicon](https://img.shields.io/badge/macOS-ARM64-465569?style=for-the-badge)][arm]
[![Android Remote APK](https://img.shields.io/badge/Android-Remote_APK-157347?style=for-the-badge)][apk]

[**All releases**][all] · [**SHA256SUMS.txt**][sha] · [![WinPE](https://img.shields.io/badge/WinPE-Windows_ZIP-465569)][win]

**On a Windows PC?** Download the Windows ZIP, extract it and open `TobiCode.exe`. The separate APK is for your phone. Verify SHA-256 first.

| ZIP / APK | MiB | Includes |
|---|---:|---|
| [TobiCode-Windows-x64.zip][win] | 302.0 | Desktop, CLI, WinPE, Remote APK |
| [TobiCode-Linux-x64.zip][linux] | 146.4 | CLI · x86_64 |
| [TobiCode-macOS-Intel.zip][intel] | 128.0 | CLI · Intel |
| [TobiCode-macOS-ARM64.zip][arm] | 129.9 | CLI · Apple Silicon |
| [TobiCode-Remote.apk][apk] | 2.4 | Android · 1.0.3-preview |

[![Support](https://img.shields.io/badge/Support-Revolut-08696e)][support]

## TobiCode Desktop

![Desktop home screen in a test environment](docs/screenshots/Desktop.png)

<!-- YouTube: add the reviewed public demo here. -->

## Key features

TobiCode adapts [OpenCode 2.6.7](https://github.com/anomalyco/opencode/tree/v2.6.7) for IT support. It keeps chat and model selection and adds portable launchers, diagnostic tools and an Android companion. You can carry the folder on a writable USB drive.

- **Performance and networking:** inspect CPU usage, memory, disks, events and connectivity. SMART data and temperatures depend on hardware and permissions.
- **Blue screens:** look up stop codes and locate Windows crash dumps. A single clue cannot identify a faulty driver with certainty.
- **Recovery:** [download TestDisk and PhotoRec separately](docs/Recuperacion.md). Use them on a copy of a disk image. Save recovered files to a different drive.
- **Cleanup:** on Windows, simulate, exclude categories and confirm in chat and on the computer before deleting temporary files or DirectX cache. Recycle Bin and updates are read-only. Linux and macOS support analysis and simulation.
- **Spanish dictation:** Desktop includes local Vosk recognition. Focus the message box and use the microphone or F10. Accuracy with live speech still needs testing.

## Which edition should I use?

| Edition | Recommended use | Pairs Android |
|---|---|---|
| Desktop · Windows | Graphical interface and bench diagnostics | Yes |
| CLI · Windows | Terminal and support tools | No |
| WinPE · Windows | Experimental recovery in an existing PE environment | No |
| CLI · Linux / macOS | Terminal, BSOD lookup and cleanup simulation | No |

<details><summary>TobiCode CLI · Windows terminal</summary>

![Test terminal session rendered from ANSI output](docs/screenshots/CLI.png)

</details>

<details><summary>TobiCode WinPE · recovery launcher</summary>

![Launcher ANSI output in the lab; physical boot pending](docs/screenshots/WinPE-Rescate.png)

</details>

## TobiCode Remote

[Android dependencies and licenses](docs/Android.md)

<img src="docs/logo-remote.png" width="86" alt="TobiCode Remote">

On Android you can read one local session and, if authorized, send text. Pairing shares a single chat, lasts at most eight hours and is revoked from the PC. Tool permissions remain on the PC. Remote provides no full desktop control or model switching from the phone.

1. Install the [Remote APK][apk] on Android 10 or later. Coming from 1.0.2, update it (same signature) and pair again. Open a local session in **Windows Desktop** and use a trusted LAN. Internet access is inactive in this build: do not open router ports.
2. In Settings → **TobiCode Remote** → **Pair phone**, choose **Connect phone by LAN**. Scan the QR in Remote and compare the six digits on both devices before approving on the PC. The QR is single-use and expires in two minutes: keep it private.
3. Closing Desktop ends the authorization. Use **Disconnect and revoke** on the PC to withdraw access, especially if you lose the phone. A local task may keep running and is cancelled separately.

```mermaid
flowchart TD
  A[Remote · Android] <-->|TLS · QR fingerprint| B[Desktop · Windows]
  B --> C[Chat] --> D[Tools subject to PC permissions]
```

<details><summary>View the Windows pairing screen</summary>

![Desktop settings before generating the QR code](docs/screenshots/Remote.png)

</details>

## Examples for technicians

Try these prompts on Windows. Start with a read-only diagnosis and review the data before sharing it.

- Which processes are using the most CPU and memory right now?
- Check the SSD’s SMART status and identify any missing readings.
- Review available critical events from the past seven days.
- Look for recent crash dumps and explain stop code 0x124.
- Simulate temporary file cleanup without deleting anything.
- Check network configuration and DNS resolution.
- Which recovery tools are available on this USB drive?

<details><summary>Desktop draft example · unsent, Spanish interface</summary>

![Diagnostic draft on a test PC](docs/screenshots/Draft.png)

</details>

## Installation and setup

1. Download your package and [SHA256SUMS.txt][sha]. Compare all 64 characters of the result with the matching line. Stop if they differ.

| System | Verify before extracting |
|---|---|
| Windows · PowerShell | `Get-FileHash .\TobiCode-Windows-x64.zip` |
| Linux | `sha256sum TobiCode-Linux-x64.zip` |
| macOS | `shasum -a 256 TobiCode-macOS-ARM64.zip` · replace ARM64 with Intel for Intel Macs |
| APK · PowerShell | `Get-FileHash .\TobiCode-Remote.apk` |

2. Extract the entire ZIP into a new writable directory. On Windows open `TobiCode.exe`, `TobiCode-CLI.exe` or, in PE, `TobiCode-WinPE.exe`. On Linux/macOS open a terminal in the folder and run `./TobiCode-CLI`. Preserve executable permissions.
3. Open Settings → Providers in Desktop or press F7 in the terminal. Choose a service, authenticate and select a model. Store your master password in a secure password manager. Start with synthetic data.

## Included MCP servers

MCP connects the assistant to tools. Availability depends on edition, system and permissions.

| Platform | Tools |
|---|---|
| Windows · Support | Performance, services, devices, networking, events and cleanup |
| Windows · Server | Local server queries |
| Windows · USB | Recovery, portable tools and BSOD analysis |
| Windows · Browse | Browser queries; may access the network |
| Linux / macOS | BSOD and cleanup; cleanup requires Python 3.9+ |

## Compatibility and requirements

- **Windows x64:** Desktop and terminal tested in the lab. Windows Server, physical WinPE and Sergei Strelec pending. No boot image is included.
- **Linux x64:** CLI tested on Debian 13 x64 in an unprivileged container on WSL 2. [Restricted networking, BSOD, recovery and master password](docs/STABILITY.md). **Intel and Apple Silicon Macs:** hardware testing pending. The optional Mac download from CGSecurity is for Intel; Apple Silicon may require Rosetta.
- **Android 10+:** the 1.0.3-preview APK is installed and launches on the test phone; a full session on hardware, restarts and network switching remain pending. Internet access is inactive.

## Privacy and security

Protect `Data/` and `Workspace/`. AI providers may receive prompts and tool output. Use a separate profile for each client and encrypt the drive. [Privacy](PRIVACIDAD.md) · [Security](SECURITY.md).

## Frequently asked questions

**Is it free?** The download is free.

**Do I need a subscription?** TobiCode requires none. Providers may bill per request or plan.

**Do I need an API key?** It depends on the provider. Some support account sign-in.

**Does it work offline?** Some local tools do. Cloud models require connectivity.

**Can I use a USB drive?** Yes, if writable. Close the app before moving the entire folder.

**Does it run on Sergei Strelec?** An experimental PE launcher is included. This environment still needs testing.

**What about Windows Server?** No version matrix has been verified. Test in a lab first.

**Can I use it on client computers?** Obtain permission, check usage and provider terms and limit shared data.

**Where are conversations stored?** The portable profile stores sessions under `Data/`. Providers may keep their own copies.

**Is data sent over the internet?** Yes, depending on provider, browsing and network queries.

**Why might Windows show a warning?** Launchers lack production signatures. Verify the source and hash and keep protections enabled.

**Is it open source?** The development repository is private. Packages contain readable runtime scripts. Third-party components retain their licenses.

**How does it differ from OpenCode?** It adds a portable profile, diagnostics, recovery and Remote to OpenCode.

**Can I use my phone?** Yes, as a Windows Desktop session companion with direct chat input.

**How do I update safely?** Close the app and back up the folder with encryption. Extract the new version separately. Check profile compatibility before migrating and retain the old copy.

**How can I contribute?** [Report a bug or suggest a feature](https://github.com/Tobiassl/TobiCode/issues/new/choose) using synthetic data. See SECURITY.md for security concerns.

## Known limitations

This preview may fail. macOS builds are not notarized. Keep SmartScreen, Gatekeeper and antivirus enabled. Switching accounts or computers may require pairing Remote again. In a CLI test, moving the folder hid a session from the project list. Export by ID still worked. Keep the original path and an encrypted backup.

## Releases and updates

See the [changelog](CHANGELOG.md) and [published versions][all]. The green **Code → Download ZIP** button only downloads documentation.

## Donations

[Support via Revolut][support] is optional. No features are paywalled. Use F9 in the app or `/donar` in the terminal. Confirm the recipient in Revolut.

<a href="https://revolut.me/tobiasslpc"><img src="docs/revolut.png" width="148" alt="Revolut QR"></a>

## Professional technical support

[WhatsApp Business catalog](https://wa.me/c/34624329353) · Paid services are separate from donations. Never send credentials.

## Credits, licenses and attribution

Based on OpenCode and Rune. Third-party MIT terms do not automatically apply to TobiCode. Redistribution checks remain open. [Notices](AVISOS.md) · [Third parties](TERCEROS.md).

[all]: https://github.com/Tobiassl/TobiCode/releases
[tag]: https://github.com/Tobiassl/TobiCode/releases/tag/v1.0.0-preview
[support]: https://revolut.me/tobiasslpc
[win]: https://github.com/Tobiassl/TobiCode/releases/download/v1.0.0-preview/TobiCode-Windows-x64.zip
[linux]: https://github.com/Tobiassl/TobiCode/releases/download/v1.0.0-preview/TobiCode-Linux-x64.zip
[intel]: https://github.com/Tobiassl/TobiCode/releases/download/v1.0.0-preview/TobiCode-macOS-Intel.zip
[arm]: https://github.com/Tobiassl/TobiCode/releases/download/v1.0.0-preview/TobiCode-macOS-ARM64.zip
[apk]: https://github.com/Tobiassl/TobiCode/releases/download/v1.0.0-preview/TobiCode-Remote.apk
[sha]: https://github.com/Tobiassl/TobiCode/releases/download/v1.0.0-preview/SHA256SUMS.txt
