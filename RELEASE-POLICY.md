# Vultracord release publication policy

Owner standing instruction: whenever a new Vultracord update is published, mark the newest public release as GitHub **Latest**.

- Apply this to Vultra-LLC/vultracord-releases after its reviewed complete artifact upload; do not leave published updates with make_latest=false.
- GitHub excludes drafts/prereleases from Latest. Publish an ordinary update with explicit draft=false, prerelease=false and make_latest="true". This changes its GitHub channel label, not its actual verification status; retain all native/Windows/experimental caveats in the release notes.
- Read back the exact release and GET /repos/Vultra-LLC/vultracord-releases/releases/latest. Require the latest endpoint to identify the intended new tag and ID before reporting success.
- Keep OS-specific signed manifests and updater selection unchanged; a latest Linux-only update must not replace Windows-specific selection.
- Keep the main README a concise branded download page. Put detailed installation/troubleshooting in docs/INSTALLATION.md, historical verification in docs/TECHNICAL-NOTES.md and new change details in release notes; do not grow the README into a running engineering log. Preserve the supplied assets/VultraCordLogo.png and assets/test.png artwork.
- Preserve existing signature/hash/source/profile and publication checks. This instruction does not authorize untested artifacts, broader automatic deployment or security changes.

Applied and verified for v0.1.10-theme-css-fetch, release ID462779460. Its assets and signed metadata are unchanged; only prerelease/Latest metadata changed.
