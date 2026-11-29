# Vultracord — Linux downloads

[Download the Linux installer](https://github.com/Vultra-LLC/vultracord-releases/releases/download/v0.1.4-generated-files/Vultracord-linux.run) · [Release details and all files](https://github.com/Vultra-LLC/vultracord-releases/releases/tag/v0.1.4-generated-files)

No GitHub account, gh CLI or token is needed. Development history stays in the separate private repository. Corresponding shipped GPL source remains available with downloads.

## Windows test installer

[Download Windows Setup.exe](https://github.com/Vultra-LLC/vultracord-releases/releases/download/v0.1.4-generated-files/Vultracord-Windows-Setup.exe) — Windows10/11 x64, ordinary user, private dependencies and Start Menu/Desktop launch. **Native Windows execution is not verified yet.** This unsigned experimental build still needs a real Windows tester for installation/startup/media. Windows automatic app updates are not implemented; Linux updates are unaffected. Do not disable Windows protections. See WINDOWS-README.md in release assets.

## Install once, then use the app menu

1. Quit Vultracord if running—not Log Out. Vesktop may stay open.
2. Download **Vultracord-linux.run**, enable execution in its file permissions and run it as your ordinary user. Alternatively, if downloaded to Downloads:
   ```sh
   chmod +x "$HOME/Downloads/Vultracord-linux.run" && "$HOME/Downloads/Vultracord-linux.run"
   ```
3. Approve any proposed missing requirements. Python/GUI/system-library packages may need your normal **Linux authorization prompt**. Only that package operation is privileged; the app/installer remain non-root. No sudo command, FUSE, GitHub login or password/token sent to a developer is needed.
4. If a real existing kit is selected, keep its location to preserve its profile. Whole-folder moving is optional and separately confirmed. Deleted kits are not inferred from stale menu shortcuts; exact known old shortcuts can be backed up and replaced, while customized files remain protected.
5. Afterwards open **Vultracord** from your application menu. No Python command on each launch.

## Completed-update and generated-file setup repairs

Use the updated installer linked above if setup reported `Existing update transaction retained`. It verifies completed journals and retained backups instead of refusing their presence. Truly interrupted, corrupted or mismatched transactions still stop safely; never delete journals or profiles to bypass them. The shipped setup now admits only the bounded known app-generated startup cache and log filenames by metadata, without reading or moving their contents during installation. Unknown/unsafe files remain refused. The repair also preserves the specific native setup error in graphical dialogs. Original installer/download assets are retained for provenance; normal application update metadata is unchanged.

## Missing requirements

- Python >=3.11 and a dialog backend (Tk, zenity or kdialog) are detected. Missing Python/GUI auto-bootstrap is allowlisted for Arch, Debian 12/13, Ubuntu 24.04/26.04 and Fedora 44/45.
- Compatible Node >=22 is reused; otherwise the installer offers a verified app-private official Node v22.23.5 download. Your system Node and shell PATH are not changed. npm is not required to run the prebuilt app.
- Pinned original native files are checked before library inspection. Mapped missing system libraries require consent/native authorization and a successful recheck. Unknown missing libraries or unavailable native authorization fail with an explanation rather than guessing or weakening security.
- No repositories, default audio/compositor settings or sandbox protections are changed. An obsolete game-distribution module needing retired OpenSSL 1.1 remains unavailable; obsolete crypto is not installed and does not block normal chat/media startup.

First setup acquires original runtime files directly from their publisher and verifies pinned hashes. Updates are anonymous HTTPS with Ed25519 signatures, exact public-file checks and retained backups. Keep existing data and update backups; never delete them to bypass a refusal.

## Source and verification

The optional kit ZIP contains source.tar.xz with corresponding GPL mod source and attribution; linux-installer-source.zip contains editable installer/helpers and tests. Private development history does not make distributed GPL code secret. Original proprietary native binaries and C++ source are not redistributed or claimed recovered.

Verified: real signed installer shell/extraction/menu registration; actual official Node download/extraction/version/cache checks; full pinned native setup and library inspection in a synthetic HOME; simulated missing-dependency/native-authorization/cancellation cases. No host packages were installed during testing. Actual GUI/polkit behavior on every distro and this release's owner Arch/Wayland application launch remain unverified.

Experimental: this is not certification of every addon, hardware feature, live Discord compatibility, two-account sharing or Windows execution. Never send credentials, signed-in profiles, raw logs or dumps.