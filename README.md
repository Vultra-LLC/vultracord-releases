<p align="center">
  <img src="assets/test.png" alt="VultraCord — desktop customization" width="900" />
</p>

<h1 align="center"><img src="assets/VultraCordLogo.png" alt="" width="36" /> VultraCord</h1>

<p align="center">Make your desktop client your own.</p>

<p align="center">
  <a href="https://github.com/Vultra-LLC/vultracord-releases/releases/latest"><strong>Latest release</strong></a> ·
  <a href="docs/INSTALLATION.md">Installation</a> ·
  <a href="https://github.com/Vultra-LLC/vultracord-releases/releases">Release notes</a>
</p>

## Download

Public downloads for Linux and Windows. No GitHub account or token required.

| Platform | Installer |
| :--- | :--- |
| **Linux · x64** | [Download Vultracord-linux.run](https://github.com/Vultra-LLC/vultracord-releases/releases/download/v0.1.23/Vultracord-linux.run) |
| **Windows · 10/11 x64** | [Download Windows Setup](https://github.com/Vultra-LLC/vultracord-releases/releases/download/v0.1.23/Vultracord-Windows-Setup.exe) |

> **Tester release — not production-certified.** Both platforms start normally without owner-machine flags or a default timed exit. Windows uses measured working space plus a fixed 1 GiB reserve, not a whole-drive percentage. GUI runtime recovery defaults to **Cancel**, retains old runtime files and reuses the same login/profile; unknown/customized roots refuse. Real Win32 ACL/Job/locking, desktop, quota and durability acceptance still needs tester feedback. Setup is not Authenticode-signed; the prior SETUP/relaunch cause is not proven fixed. [Limits & testing →](docs/INSTALLATION.md#windows)

## Your client, customized

- **Themes** — browse a public theme library, preview CSS and manage online or local stylesheets.
- **Custom Profile** — adjust your local profile appearance with dedicated customization controls.
- **Plugins** — configure the included client modifications around your preferences.
- **Native foundation** — built around the original desktop runtime, not a browser-only replacement.

## Install & update

**Linux:** fully Quit from the tray and run the v0.1.23 installer **once, in place**. The old updater's 16 MiB archive limit prevents it from fetching this repair itself. Keep the existing kit, profile and backups. Later ordinary menu launches use the repaired signed update path. This release also carries Linux screenshare source/lifecycle and inherited session-environment repairs; native picker, viewer video, audio and quality still need testing.

**Windows:** fully Quit from the tray, then run v0.1.23 Setup normally as your ordinary user. The current controller recognizes exact authenticated sequence23 prepared/ready roots and retains their signed floor until the new kit is admitted. Existing recognized recovery paths remain; unknown/customized states still refuse. Keep existing data, backups and journals. If blocked, share only the sanitized GUI stage/code/reason with private details hidden.

[Full installation guide, requirements & troubleshooting →](docs/INSTALLATION.md)

## Safety & source

Keep your existing themes, profile and update backups. Do not delete them to bypass an installation warning, and never send passwords, tokens, login codes, signed-in profiles, raw logs or dumps.

Corresponding GPL mod source and attribution are included in the release kits and installer-source archives. Original proprietary runtime files are acquired from their publisher and hash-checked, not redistributed here. See the [license](LICENSE).

[Technical notes & verification boundaries](docs/TECHNICAL-NOTES.md) · [Release policy](RELEASE-POLICY.md)