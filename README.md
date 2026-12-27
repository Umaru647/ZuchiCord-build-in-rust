<div align="center">
  <img src="assets/zuchicord/banner.png" alt="Zuchicord — Discord's client. Zuchicord's footprint." width="100%">
</div>

<div align="center">

**Discord's client. Zuchicord's footprint.**

A lean, unofficial Windows build of Discord's Phoenix client. Same servers, same calls, same people — with about **6.5× less memory** and **3× fewer processes** than the Discord client we measured.

[![Download for Windows](https://img.shields.io/badge/Download-Windows%20x64-49d7d8?style=for-the-badge&logo=windows&logoColor=070d16)](../../releases/latest)

![Version](https://img.shields.io/badge/version-2.0.102043-111c2e?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-49d7d8?style=flat-square)
![Installer](https://img.shields.io/badge/installer-207.5%20MB-49d7d8?style=flat-square)
![Status](https://img.shields.io/badge/status-unofficial-ff6b6b?style=flat-square)

[Benchmark](#the-receipts) · [Install](#install) · [FAQ](#faq) · [Disclaimer](#disclaimer)

</div>

---

## What is Zuchicord?

Zuchicord is a rebranded **Phoenix** build of Discord's desktop client, packaged as a clean per-user Windows installer. It keeps the client you already know — servers, DMs, voice, video and screen share — and strips the setup down to a simple install with no admin prompt.

No new account. No new servers. Just a lighter way to run the app.

| | |
| --- | --- |
| **Platform** | Windows 10/11 x64 |
| **Version** | 2.0.102043 |
| **Installer** | 208.5 MB |
| **Installed size** | ~700 MB |
| **Admin required** | No |
| **Experiments** | Enabled |
| **Price** | Free |

> **Unofficial build.** Zuchicord is not affiliated with, endorsed by, or sponsored by Discord Inc. Discord is a trademark of Discord Inc.

## Screenshots

![Zuchicord login screen](assets/zuchicord/login.png)

## The receipts

We opened Task Manager on the same Windows 11 machine, sat on the login screen and let both clients settle. Here is the snapshot:

![Discord vs Zuchicord memory comparison](assets/zuchicord/benchmark.png)

| Metric | Discord | Zuchicord | Difference |
| --- | ---: | ---: | ---: |
| Processes | 6 | 2 | **3× fewer** |
| Memory | 910.2 MB | 139.8 MB | **6.5× less** |
| CPU | 12.9% | 2.0% | **6.5× less** |
| Disk | 26.7 MB/s | 1.0 MB/s | **26.7× less** |

<sub>Windows 11 Task Manager at the login screen, same machine, no calls running. This is a single snapshot; memory, CPU and disk usage vary with servers, calls and settings.</sub>

## Why Zuchicord?

- **Your Discord, intact.** Servers, DMs, voice, video and screen share work like the client you know.
- **Lighter at idle.** Two processes instead of six in the snapshot above.
- **Experiments on.** Discord's experimental features are enabled by default.
- **No admin prompt.** Installs to your user profile, not Program Files.
- **Clean uninstaller.** Removes the app, shortcuts and registry entries.
- **Automatic updates.** Checks GitHub Releases when Zuchicord starts and installs new builds with one click.
- **No bundled extras.** Just the client and the helpers it needs.

## Download

[**Download Zuchicord-Setup.exe**](../../releases/latest) · Windows 10/11 x64 · 208.5 MB

The latest release is **v2.0.102043**.

<details>
<summary><strong>SHA-256 checksum</strong></summary>

```text
667772DC3EA3F910F19D34D2D7B277A35C604A0B7E3B739869FB34143528B7A8
```

For the current `Zuchicord-Setup.exe` release.
</details>

## Install

1. Download **Zuchicord-Setup.exe** from [Releases](../../releases/latest).
2. Run it. The installer is unsigned, so Windows SmartScreen may warn you. Choose **More info → Run anyway** only if you trust the source.
3. It installs to `%LOCALAPPDATA%\Programs\Zuchicord` and creates Desktop and Start Menu shortcuts.
4. Launch **Zuchicord** and sign in with your Discord account.

No administrator rights are required.

## Uninstall

Open **Settings → Apps → Installed apps → Zuchicord → Uninstall**, or use **Start Menu → Zuchicord → Uninstall Zuchicord**.

Your settings and cache stay in `%APPDATA%\DiscordPhoenix` and `%LOCALAPPDATA%\DiscordPhoenix`, so you can reinstall later without starting over.

## FAQ

<details>
<summary><strong>Is Zuchicord official?</strong></summary>

No. Zuchicord is an unofficial Phoenix build. It is not affiliated with, endorsed by, or sponsored by Discord Inc.
</details>

<details>
<summary><strong>Is it safe to sign in?</strong></summary>

Zuchicord runs Discord's own client code and authentication flow. As with any unofficial build, use your own judgment and download only from this repository's Releases.
</details>

<details>
<summary><strong>Why does it use less memory?</strong></summary>

In the snapshot above, it ran two processes instead of six. Fewer helper processes means less overhead at idle. Memory usage grows with servers, calls and settings.
</details>

<details>
<summary><strong>Does it update itself?</strong></summary>

Yes. Zuchicord checks GitHub Releases when it starts and while it is running. When a new version is available, it shows an update notification. Click **Update** to download, verify and install it automatically, then reopen Zuchicord.
</details>

<details>
<summary><strong>Does it work on macOS or Linux?</strong></summary>

This release is Windows x64 only.
</details>

<details>
<summary><strong>Does uninstalling delete my data?</strong></summary>

No. The uninstaller removes the app, shortcuts and registry entries. Settings and cache stay in `%APPDATA%\DiscordPhoenix` and `%LOCALAPPDATA%\DiscordPhoenix`.
</details>

<details>
<summary><strong>Is it free?</strong></summary>

Yes. Zuchicord is free to download and use. You still need a Discord account.
</details>

## How it's built

Zuchicord starts from Discord's **Phoenix** desktop distribution. The build is patched with [Discord Phoenix Patcher](https://github.com/Vendicated/DiscordPhoenixPatcher), then packaged with a custom per-user NSIS installer.

Branding covers the app icon, login wordmark, QR avatar, window title and file metadata. Experiments are enabled by default. A small updater checks GitHub Releases for new builds and installs them with one click.

This repository is a release page for the branded build. It does not contain Discord's source code.

## Credits

- **Discord Inc.** — the Discord client and Phoenix distribution.
- **[Vendicated](https://github.com/Vendicated)** — Discord Phoenix Patcher.
- Everyone who tested the build and sent feedback.

## Disclaimer

Zuchicord is an unofficial, community-built Phoenix distribution. It is not affiliated with, endorsed by, or sponsored by Discord Inc. **Discord** is a trademark of Discord Inc.

Use Zuchicord at your own risk. Discord's client binaries remain the property of Discord Inc. and are not licensed under an open-source license. The installer and branding are provided as-is, without warranty of any kind.

---

<p align="center"><sub>Built on Phoenix. Not affiliated with Discord Inc.</sub></p>

