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
| **Linux · x64** | [Download Vultracord-linux.run](https://github.com/Vultra-LLC/vultracord-releases/releases/download/v0.1.15/Vultracord-linux.run) |
| **Windows · 10/11 x64** | [Download Windows Setup](https://github.com/Vultra-LLC/vultracord-releases/releases/download/v0.1.15/Vultracord-Windows-Setup.exe) |

> **Tester release — not production-certified.** Windows Setup now offers a profile-preserving controller bridge only for the exact recognized public v0.1.14 installation, then enables signed startup auto-apply. Older, unknown or customized roots are refused, not overwritten. Native Windows install/launch, locks, tray Quit and relaunch still need GUI tester feedback. [Limits & testing →](docs/INSTALLATION.md#windows)

## Your client, customized

- **Themes** — browse a public theme library, preview CSS and manage online or local stylesheets.
- **Custom Profile** — adjust your local profile appearance with dedicated customization controls.
- **Plugins** — configure the included client modifications around your preferences.
- **Native foundation** — built around the original desktop runtime, not a browser-only replacement.

## Install & update

**Linux:** download the `.run` installer, allow it to execute and run it as your ordinary user. After setup, launch **Vultracord** from your application menu. Signed updates are checked on launch; fully Quit from the tray before reopening.

**Windows:** fully Quit from the tray (closing the window is not Quit), then run the new Setup as your ordinary user. Approve the recognized v0.1.14 controller bridge when offered; the old check-only launcher cannot install this controller itself. After bootstrap, the new controller supports signed startup auto-apply. Use the normal installer/app GUI only; if blocked, send a screenshot of its sanitized stage/category.

[Full installation guide, requirements & troubleshooting →](docs/INSTALLATION.md)

## Safety & source

Keep your existing themes, profile and update backups. Do not delete them to bypass an installation warning, and never send passwords, tokens, login codes, signed-in profiles, raw logs or dumps.

Corresponding GPL mod source and attribution are included in the release kits and installer-source archives. Original proprietary runtime files are acquired from their publisher and hash-checked, not redistributed here. See the [license](LICENSE).

[Technical notes & verification boundaries](docs/TECHNICAL-NOTES.md) · [Release policy](RELEASE-POLICY.md)
