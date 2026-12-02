# Installation

[← Back to VultraCord](../README.md) · [Latest release](https://github.com/Vultra-LLC/vultracord-releases/releases/latest)

## Linux

1. Fully Quit Vultracord if it is running; do not Log Out. Vesktop can stay open.
2. Download **Vultracord-linux.run** from the release page.
3. Enable execution in the file's permissions, then run it as your ordinary user. If it is in Downloads, you can use:

   ```sh
   chmod +x "$HOME/Downloads/Vultracord-linux.run" && "$HOME/Downloads/Vultracord-linux.run"
   ```

4. Review any proposed missing requirements. The installer requests native authorization only for reviewed system-package operations; the app and installer remain non-root.
5. Open **Vultracord** from your application menu after setup. You do not need a Python command for each launch.

### Requirements

- Linux x64, Python 3.11 or newer, and a dialog backend such as Tk, zenity or kdialog.
- Missing Python/GUI bootstrap is allowlisted for Arch, Debian12/13, Ubuntu24.04/26.04 and Fedora44/45. Other distributions may require manual preparation; support is not implied by this list.
- A compatible Node22 or newer is reused. Otherwise, the installer offers a verified app-private official Node download without changing your system Node or shell PATH. npm is not needed to run the prebuilt app.
- Pinned native files are checked before missing system-library inspection. Package installation requires consent and successful rechecks; unknown requirements fail with an explanation.

No GitHub login, FUSE, sudo command, repository change or disabled sandbox is required. Original runtime acquisition uses publisher downloads with pinned hash checks. An obsolete optional game-distribution component requiring retired OpenSSL1.1 remains unavailable; obsolete crypto is not installed.

### Existing installations & updates

Keep the existing kit in place to preserve its profile. Optional whole-folder moves require separate confirmation. Customized shortcuts and unknown files remain protected rather than silently replaced.

The repaired launcher checks for signed Linux updates during startup. Fully Quit from the tray, then reopen from the application menu. Update downloads use anonymous HTTPS and Ed25519 verification. Never delete retained update journals or backups to bypass a refusal.

## Windows

Windows10/11 x64 Setup runs per user and creates Start Menu/Desktop launch entries with private dependencies. Do not run it as Administrator or disable Windows protections.

### GUI-only install or recognized v0.1.14 bootstrap

1. Download the **new v0.1.15 Vultracord-Windows-Setup.exe** from [this release](https://github.com/Vultra-LLC/vultracord-releases/releases/tag/v0.1.15).
2. If Vultracord is running, choose **Quit** from its tray menu. Closing the window is not a full Quit. Keep it closed during setup; do not Log Out or delete your profile.
3. Run Setup normally. For a new installation, follow its GUI. For the exact authenticated, unmodified public **v0.1.14 / sequence15** installation, review and approve the offered profile-preserving controller bridge. Consent defaults to No. The bridge preserves the kit, private tools, profile and sessions, and requires both the stable root and kit to be idle.
4. After setup succeeds, open Vultracord from its normal shortcut. The new controller supports Windows-specific signed startup auto-apply. For later startup checks, fully Quit from the tray before reopening.
5. If the GUI specifically reports a busy installation, fully Quit and retry Setup. If it remains blocked, send only an installer/app screenshot showing the sanitized stage/category, with private information hidden. No scripts, terminal commands or standalone diagnostics are required.

The old public v0.1.14 controller is check-only: it cannot self-install this new controller. This one-time GUI bootstrap is separate from later signed kit updates. General controller self-update is not supported.

**Not every existing Windows installation is supported.** Older broken launchers and unknown/customized roots do not meet the exact published15 bridge authority. Setup refuses them rather than overwriting or silently repairing them. Keep their installation/profile intact; do not delete, rename or alter files to bypass refusal. Partial staging collisions before a journal remain blocked and retained; never delete journals, backups or staging to force progress.

**Native feedback still needed:** actual Win32 token/ACL/reparse checks, filesystem locks/sharing/rename/durability, Job/process drain, install-to-launch, tray/full-Quit/relaunch and concurrent shortcuts remain unverified on Windows. The cause of the earlier generic `OPERATION_BLOCKED` report is unknown; it is not proven to be `KIT_BUSY` or fixed by this release. An untrusted-app popup's cause is also unverified. Setup is **not Authenticode-signed**; the kit is bound by separate signed release metadata, not a Windows publisher certificate. Do not bypass Windows protections. This is a public tester release, not a claim that all Windows behavior is proven.

Linux startup updating is unchanged. No renderer or Linux feature change is included in this release.

## Troubleshooting

- **Setup reports a retained update transaction:** use the current installer. Completed, verified transactions can be retained safely; interrupted/corrupt state must not be deleted to force installation.
- **Btrfs capacity warnings:** current installers handle dynamically reported inode totals while retaining actual disk-space safety checks. Reformatting or disabling capacity checks is not required.
- **Theme permission prompts:** approve an external origin only if you trust it, then restart when prompted. Theme approvals do not grant script or general connection permissions.
- **Failed theme CSS retrieval:** use a release containing the native CSS-reader repair (0.1.10 or newer). Preview and Apply should not require opening general renderer connections.

### Legacy Linux launcher repair

<details>
<summary>Only for installations older than0.1.6 whose launcher never checks for updates</summary>

An already-broken checker cannot fetch its own repair. Fully Quit Vultracord, then run this **once**, only if the standard installation folder exists:

```sh
cd "$HOME/.local/share/vultracord/app" && PATH="$HOME/.local/share/vultracord/dependencies/node-v22.23.5/bin:$PATH" python3 original-linux-release-update.py --config release-update-config.json --apply --kit "$PWD" --owner-machine-test --tag v0.1.6-launch-updater
```

Afterward use the normal application menu. If the folder is missing or customized, stop rather than guessing another location or deleting data. This is not a routine update command.

</details>

## Protect your data

Never send passwords, tokens, QR/login codes, signed-in profiles, raw logs or dumps. Preserve existing profiles, themes, media and update backups. A metadata-only diagnostic is preferable to sharing private contents.

For historical implementation and verification details, see [Technical notes](TECHNICAL-NOTES.md).
