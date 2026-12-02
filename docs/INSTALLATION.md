# Installation

[← Back to VultraCord](../README.md) · [Latest release](https://github.com/Vultra-LLC/vultracord-releases/releases/latest)

## Linux

1. Fully **Quit** Vultracord from its tray menu if running; closing the window is not Quit. Do not Log Out. Vesktop can stay open.
2. Download [Vultracord-linux.run v0.1.17](https://github.com/Vultra-LLC/vultracord-releases/releases/download/v0.1.17/Vultracord-linux.run).
3. In your file manager, open the file's Properties / Permissions and allow it to run as a program. Open it normally as your ordinary user and follow the installer GUI; no terminal or diagnostic scripts are required.
4. Review any proposed missing requirements. The installer requests native authorization only for reviewed system-package operations; the app and installer remain non-root.
5. Open **Vultracord** from your normal application menu. For subsequent signed Linux update checks, fully Quit from the tray and reopen from that menu.

### Requirements

- Linux x64, Python 3.11 or newer, and a dialog backend such as Tk, zenity or kdialog.
- Missing Python/GUI bootstrap is allowlisted for Arch, Debian12/13, Ubuntu24.04/26.04 and Fedora44/45. Other distributions may require preparation; support is not implied by this list.
- A compatible Node22 or newer is reused. Otherwise, the installer offers a verified app-private official Node download without changing system Node or shell PATH. npm is not needed for the prebuilt app.
- Pinned native files are checked before missing system-library inspection. Package installation requires consent and successful rechecks; unknown requirements fail with an explanation.

No GitHub login, FUSE, sudo command, repository change or disabled sandbox is required. Publisher runtime downloads use pinned hash checks. An obsolete optional game-distribution component requiring retired OpenSSL1.1 remains unavailable; obsolete crypto is not installed.

### Existing installations

Keep the existing kit in place to preserve its profile. Customized shortcuts and unknown files remain protected rather than silently replaced. Never delete retained update journals or backups to bypass a refusal. For an old launcher that cannot check for updates, use the current normal installer instead of a terminal repair.

## Windows

Windows10/11 x64 Setup runs per user and creates normal Start Menu/Desktop launch entries with private dependencies. Do not run it as Administrator or disable Windows protections.

### GUI-only install or authenticated controller bridge

1. Choose **Quit** from the Vultracord tray menu. Keep it closed during setup; do not Log Out or delete your profile.
2. Download the [new v0.1.17 Vultracord-Windows-Setup.exe](https://github.com/Vultra-LLC/vultracord-releases/releases/download/v0.1.17/Vultracord-Windows-Setup.exe) and run Setup normally as your ordinary user.
3. Follow its GUI. Approve a profile-preserving controller bridge only if Setup recognizes an authenticated supported root; consent defaults to No. Exact known sequence15/16/17 ready/prepared states and explicitly authenticated migration/partial states are admitted by their frozen authority, not by a guessed version or arbitrary history chain. Unknown/custom roots, modified files or unnamed partial states refuse rather than being overwritten or cleaned up. The bridge preserves kit, private tools, profile and sessions and requires both stable root and kit to be idle.
4. After setup succeeds, open Vultracord from its normal shortcut. For later startup checks, fully Quit from the tray before reopening. Signed kit updates are separate from controller delivery; the old check-only controller cannot replace itself. Use this new Setup for a recognized bridge.
5. If blocked, send only an installer/app screenshot of the sanitized **stage/code/reason**, hiding private information. Infer a busy condition only if the GUI specifically reports busy. No terminal, scripts, standalone diagnostics, profile contents or raw logs/dumps are needed.

### Measured Windows space admission

The Windows client-volume check replaces its former 15%-of-the-whole-drive reserve with a measured conservative working peak plus a fixed **1 GiB reserve**. The GUI safely reports needed/available space. It does not require 75 GB merely because your drive is large.

For the current prepared sequence18 fresh destination, the conservative working budget is **5,548,893,029 bytes**, with **1,282,846,439 bytes** of separate NSIS temporary-extraction budget. These are working-space budgets, not installed footprint or a guarantee that 5 GB free is sufficient. Required space depends on the transaction, retained old/new bytes, destination and temporary volumes; native quota behavior remains a tester gate. Do not bypass a refusal or delete protected data to make room.

### Windows verification limits

**The prior SETUP/relaunch cause remains unknown and is not proven fixed.** Safe GUI diagnostics are available, but neither an admission repair nor matching synthetic dialog proves the cause of a tester's actual failure.

Actual Win32 token/DACL/reparse checks, quota behavior, locks/sharing/rename/durability, Job/process drain, install-to-launch, tray/full-Quit/relaunch and concurrent shortcuts still need native tester feedback. Unknown/customized roots, unknown cache entries and unsupported partial staging collisions refuse; preserve files, journals, backups and staging instead of renaming or deleting them to force progress.

Setup is **not Authenticode-signed**. Ed25519 release metadata binds the kit, not a Windows publisher certificate for the EXE. An untrusted-app popup's cause is unverified. Do not disable or bypass Windows protections. This is a public tester release, not native certification.

## Normal desktop paths on both platforms

Sequence18 launchers restore the ordinary OS user's HOME/XDG or USERPROFILE/APPDATA/TEMP environment and desktop-session bus where applicable. Downloads, browser opening and desktop integrations should use the real PC desktop environment, not a test-desktop home. Actual desktop behavior remains for testers to confirm.

Existing **KIT**, **owner-test-profile**, original Discord appdata, login and settings remain in place. Separate Vultracord appdata is still normal and necessary. This release does not migrate accounts/profiles, delete them, or promise that an old owner folder has been moved or removed. Normal desktop paths do not mean sharing or copying another client's signed-in profile.

Renderer outputs and OS-specific signed updater selection remain unchanged; both platforms' updater assets are included in this Latest release.

## Troubleshooting and data safety

- **Retained update transaction:** use the current installer; completed verified transactions can remain safely. Never delete interrupted/corrupt state to force installation.
- **Btrfs capacity warnings:** Linux handles dynamic inode totals while retaining disk-space checks; reformatting or disabling checks is not required.
- **Theme permissions:** approve an external origin only if trusted, then restart when prompted. Approval does not grant scripts or general network access.
- **Theme CSS retrieval:** the native CSS-reader repair is included; preview/apply should not require opening general renderer connections.
- Never send passwords, tokens, QR/login codes, signed-in profiles, raw logs or dumps. Preserve profiles, themes, media and update backups.

[Technical notes & historical verification](TECHNICAL-NOTES.md)
