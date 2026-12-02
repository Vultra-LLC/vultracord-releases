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

### GUI-only install or authenticated controller bridge

1. Download the **new v0.1.16 Vultracord-Windows-Setup.exe** from [this release](https://github.com/Vultra-LLC/vultracord-releases/releases/tag/v0.1.16).
2. Choose **Quit** from the Vultracord tray menu. Closing the window is not a full Quit. Keep it closed during setup; do not Log Out or delete your profile.
3. Run Setup normally as your ordinary user. For a new installation, follow its GUI. Approve a profile-preserving bridge only when Setup recognizes an authenticated supported root; consent defaults to No. The known sequence16 controller bridge admits exact fresh prepared/ready v0.1.15 states and completed15→16 migration forms. The narrowly authenticated sequence15 path remains separate. Unknown installed hashes are not trusted. The bridge preserves kit, private tools, profile and sessions, and requires both stable root and kit to be idle.
4. After setup succeeds, open Vultracord from its normal shortcut. Signed Windows kit updates remain separate from controller delivery. For later startup checks, fully Quit from the tray before reopening. General controller self-update is not supported.
5. If blocked, send only an installer/app screenshot showing the sanitized **stage/code/reason**, with private information hidden. Only if it specifically reports busy should you infer a busy condition. No terminal commands, scripts, standalone diagnostics, profile contents or raw logs/dumps are needed.

This release adds precise safe setup failure substages/reasons, including propagation through the updater worker IPC. It also repairs a separately source-proven bridge admission problem for authenticated predecessor publisher-cache entries. **Neither change establishes the cause of the tester's reported SETUP/relaunch failure or proves it fixed.**

**Not every existing Windows installation is supported.** Unsupported older/broken or customized roots, unknown or modified cache entries, and partial staging collisions before a journal still refuse. Keep the installation/profile intact; never delete, rename or alter files, journals, backups or staging to force progress. The old check-only controller cannot deliver its own replacement; use the normal new Setup for the supported bridge.

**Native feedback still needed:** actual Win32 token/DACL/reparse checks, filesystem locks/sharing/rename/durability, Job/process drain, install-to-launch, tray/full-Quit/relaunch and concurrent shortcuts remain unverified on Windows. The tester's relaunch cause is **still unknown**; it is not proven to be `KIT_BUSY`, an ACL failure, or fixed by this release. An untrusted-app popup's cause is also unverified. Setup is **not Authenticode-signed**: the externally signed Ed25519 release manifest binds the kit, not a Windows publisher certificate for the EXE. Do not disable or bypass Windows protections. This is a public tester release, not native certification.

Linux updater and renderer behavior are unchanged. Both platforms retain their own signed updater assets in this Latest release.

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
