# Vultracord — Linux downloads

[Download the Linux installer](https://github.com/Vultra-LLC/vultracord-releases/releases/download/v0.1.2-linux-installer/Vultracord-linux.run) · [Release details and all files](https://github.com/Vultra-LLC/vultracord-releases/releases/tag/v0.1.2-linux-installer)

No GitHub account, repository access, gh CLI or token is needed. Development history is maintained separately in a private repository.

## Install once, then use the app menu

1. Quit an existing Vultracord instance (do not Log Out; Vesktop may stay open).
2. Download Vultracord-linux.run, allow it to execute in your file manager's permissions, and run it as your ordinary user. It is a graphical per-user installer; no administrator privileges or FUSE are needed.
3. If an existing kit is detected, choose **Use existing location** to keep its profile. Moving the entire folder is optional and requires separate explicit confirmation; there is no private-profile copy fallback.
4. Open **Vultracord** from your application menu afterwards. No Python command is needed on each launch.

Python 3.11+, Node.js 22+ and a GUI dialog backend (Python Tk, zenity or kdialog) must already be available. No dependencies or system settings are silently changed. First setup downloads the original runtime directly from its publisher and verifies pinned hashes. Later updates use public HTTPS, Ed25519 signatures, exact file checks and retained public backups. Keep your existing kit/data folder if registering it in place.

## Source and safety

The portable source-complete ZIP is optional; its source.tar.xz contains corresponding GPL mod source and attribution. A private development repository does not make that distributed GPL code secret. Original proprietary native binaries and C++ source are not redistributed or claimed recovered. The installer carries its readable GPL Python/bootstrap sources.

This is experimental. Source review and fixture tests do not certify every addon, live Discord compatibility, two-account sharing, hardware, Windows or your Wayland desktop. Never share credentials, signed-in profiles, raw logs or dumps. Never delete transaction backups to bypass an integrity refusal.
