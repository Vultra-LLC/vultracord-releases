# Vultracord release publication policy

Owner standing instruction: whenever a new Vultracord update is published, mark the newest public release as GitHub **Latest**.

- Apply this to Vultra-LLC/vultracord-releases after its reviewed complete artifact upload; do not leave published updates with make_latest=false.
- GitHub excludes drafts/prereleases from Latest. Publish an ordinary update with explicit draft=false, prerelease=false and make_latest="true". This changes its GitHub channel label, not its actual verification status; retain all native/Windows/experimental caveats in the release notes.
- Read back the exact release and GET /repos/Vultra-LLC/vultracord-releases/releases/latest. Require the latest endpoint to identify the intended new tag and ID before reporting success.
- Keep OS-specific signed manifests and updater selection unchanged; a latest Linux-only update must not replace Windows-specific selection.
- Keep the main README a concise branded download page. Put detailed installation/troubleshooting in docs/INSTALLATION.md, historical verification in docs/TECHNICAL-NOTES.md and new change details in release notes; do not grow the README into a running engineering log. Preserve the supplied assets/VultraCordLogo.png and assets/test.png artwork.
- Preserve existing signature/hash/source/profile and publication checks. This instruction does not authorize untested artifacts, broader automatic deployment or security changes.

Applied and verified for v0.1.10-theme-css-fetch, release ID462779460. Its assets and signed metadata are unchanged; only prerelease/Latest metadata changed.

## Minimal public release contents

Audit every proposed release before publication. Publish only an explicit reviewed filename allowlist—never an entire output directory or a broad upload glob.

- User installers for the platforms actually included.
- Exact archives, signed manifests and signatures required by existing OS-specific clients. Preserve current required names; do not remove or rename machine files just because users normally click the installer.
- One SHA256SUMS.txt covering the included Linux and Windows payload/source files; do not upload a second platform checksum list when the combined list suffices.
- Corresponding preferred source, required build/installer helpers, license and attribution material. Do not confuse GitHub's automatic Source code ZIP (this releases repository) with the complete corresponding mod/installer source.
- Human setup instructions belong in repository docs and release notes, not a standalone WINDOWS-README.md download. Keep release notes concise and user-facing.
- No standalone debug logs/dumps, screenshots, test reports, temporary repairs or redundant developer bundles in ordinary releases. Source archives may contain necessary build/test source, not generated private/test runtime state.

For a combined Linux+Windows release, the current reviewed uploader/reader allowlist is11 uploaded files: the two installers; Linux complete ZIP plus manifest/signature; Windows kit ZIP plus manifest/signature; the two platform installer-source ZIPs; and the combined checksum list. An OS-specific release includes only its applicable set. Run `python3 -B release-tools/tools/release-asset-policy-tests.py` from the source checkout (or `python3 -B tools/release-asset-policy-tests.py` in the development workspace), compare the exact draft asset set, then verify uploaded bytes and mark the published release Latest.

Existing releases and historical repair assets are retained. Deletion/replacement requires a separate dependency/signature/link/source-compliance review and scoped owner approval. This policy does not retroactively authorize destructive cleanup.
