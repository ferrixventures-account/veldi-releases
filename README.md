# Veldi releases

This repository only hosts the signed, notarized installers of Veldi, the Mac
app by Ferrix Ventures, as GitHub release assets. It holds no source code:
Veldi's code is private.

- Each Veldi version is one release, tagged `v<version>` (for example
  `v1.3.0`), with the installer `Veldi-<version>.dmg` attached. A beta is
  tagged `v<version>` too (for example `v1.4.0-beta.1`) and marked as a
  pre-release. Releases are immutable: an asset is never replaced, because a
  version's bytes are what its update signature covers.
- Only the newest version is kept: the newest stable release, and the newest
  beta while one is newer than it. Older releases are deleted once a newer
  one is live.

Download Veldi from https://veldi.ferrix.ventures/download. Installed copies
update themselves through Sparkle; the update feed points here, and its EdDSA
signature covers every installer.
