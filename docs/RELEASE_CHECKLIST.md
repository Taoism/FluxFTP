# Release checklist

FluxFTP releases target Windows, Ubuntu and Debian. Publish all three platform
artifacts together for the same source version and tag; do not treat the
Windows-only automation as a complete release.

## Required assets

- Windows x64 portable ZIP and its SHA-256 checksum.
- Ubuntu 24.04-built Linux x86_64 portable `.tar.gz` and its dedicated checksum.
  The supported runtime floor is Ubuntu 24.04 or newer and Debian 13 or newer.
- Debian 13 amd64 native `.deb` installer and its dedicated checksum.

## Before publishing

- Build every artifact from the same source tag after all product text/code
  changes are complete. Rebuild all affected artifacts if any source changes.
- Verify the version in each package matches the release tag.
- Run the packaged Windows startup check, Ubuntu/Linux package smoke check,
  Debian stable smoke check, and Debian installer dependency/install/remove
  checks.
- Verify every checksum against its exact artifact.
- Confirm the release asset list contains all three packages and all checksums.

## v0.150.0 candidate preflight (2026-12-05)

The release-focused Windows batch passed 78 tests with 2 environment-dependent
skips. The maintained Windows package was built with OpenSSL 4.1.1 as default
and 3.5.10 as fallback; packaged startup, credential-vault, and F6 smoke checks
returned exit code 0. The focused icon, display, and toolbar visibility batch
passed 46 tests with 2 skips. The release assets and checksums still need to be
verified after the tagged GitHub workflow completes.

The GitHub workflow builds the Ubuntu archive and Debian `.deb` from the same
release tag, runs their packaged checks, and attaches those packages and their
checksums. The maintained Windows builder requires separately validated OpenSSL
4.x and 3.5.10 runtime files. Build and smoke-check the Windows package locally,
then attach its ZIP and `SHA256SUMS.txt` to the draft release before publishing.
The release workflow verifies the attached Windows checksum and package tests.

## Latest coordinated release: v0.150.1

The v0.150.1 release contains the Windows x64 ZIP, Ubuntu 24.04-built portable
archive, and Debian 13 amd64 installer. Candidate run `49364227725` and final
published-release run `49366590358` passed the Windows, Ubuntu, Debian, and
asset-publishing jobs. The published checksum files agree with GitHub's
published asset digests. The Windows archive was downloaded, its checksum and
embedded version/source commit were verified, and its startup and
credential-vault smoke checks passed. FluxFTP 0.150.1 is installed at
`D:\Program Files\FluxFTP`; the previous 0.150.0 installation is preserved at
`D:\Program Files\FluxFTP-backup-0.150.0`.

| Published artifact | SHA-256 |
|---|---|
| `FluxFTP-0.150.1-windows-x64.zip` | `62870fbfa4d6d28294adfb03d6cddbe34d6c223c7386e6bae59a00aaf5b856e9` |
| `FluxFTP-0.150.1-linux-x86_64-ubuntu24.04.tar.gz` | `2a29993383699ee4a93add9219a5be94e176603e376950200ae5e78b09c63693` |
| `fluxftp_0.150.1-1_amd64.deb` | `a4832e5270176b7fc01e9951417c060bd44f4da6f2ccf364bdd45ab82cece07f` |

## Previous coordinated release: v0.150.0

The v0.150.0 release contains the Windows x64 ZIP, Ubuntu 24.04-built portable
archive, and Debian 13 amd64 installer. GitHub Actions release run
`47623599703` passed its Windows, Ubuntu, Debian, and asset-publishing jobs.
The published asset digests agree with their checksum records; the local
Windows ZIP matches the published SHA-256. FluxFTP 0.150.0 is installed at
`D:\Program Files\FluxFTP`, with the previous 0.149.0 installation preserved
at `D:\Program Files\FluxFTP-backup-0.149.0`.

| Published artifact | SHA-256 |
|---|---|
| `FluxFTP-0.150.0-windows-x64.zip` | `50b0b1a5dc9f2ba03d49632eaae10862edd3096edcf0d99dbb4d7ea620075fae` |
| `FluxFTP-0.150.0-linux-x86_64-ubuntu24.04.tar.gz` | `7316505fed5bacfc2bb82e525d71028cc89c6fa1865c0f0c19ff41c280d4216e` |
| `fluxftp_0.150.0-1_amd64.deb` | `2a0fcbcea032cecdd14f4d01ef64b40e1b36c689db0eb32640bc41af7caf7ebb` |

## Historical coordinated release: v0.149.0

The v0.149.0 release contains the Windows x64 ZIP, Ubuntu 24.04-built portable
archive and Debian 13 amd64 installer. Validation run `44991042059` and
published-release run `44991853362` passed all Windows, Ubuntu, Debian and
asset-publishing jobs. All three packages were downloaded after publication;
their SHA-256 values matched the published checksum files. The Windows package
passed startup, credential-vault and F6 shortcut smoke checks before release.
Version 0.149.0 is installed at `D:\Program Files\FluxFTP`; the previous
0.148.0 installation is preserved at `D:\Program Files\FluxFTP-backup-0.148.0`.

| Published artifact | SHA-256 |
|---|---|
| `FluxFTP-0.149.0-windows-x64.zip` | `516c678aa4d41e0a7714facb99b701083ed702fba9eb27cf790657a913f9ff57` |
| `FluxFTP-0.149.0-linux-x86_64-ubuntu24.04.tar.gz` | `31a7d735a3cef763504ba972be25cd4a994933e44b7f2cf02e76a3aec1a9f65a` |
| `fluxftp_0.149.0-1_amd64.deb` | `92716116fdefd0c0381f4676357e6f91501bbf1fa2d9b20955acb70d12e7dfea` |

## Historical coordinated release: v0.148.0

The v0.148.0 release contains the Windows x64 ZIP, Ubuntu 24.04-built portable
archive and Debian 13 amd64 installer. The tagged GitHub Actions workflow
passed all Windows, Ubuntu, Debian and asset-publishing jobs. All three
published package checksums were verified after download. The Windows package
passed startup, credential-vault and F6 shortcut smoke checks before local
installation.

## Historical v0.132.0 release

The v0.132.0 release contains the Windows ZIP, Ubuntu/Debian portable archive,
and Debian `.deb`, with a dedicated checksum for each platform asset. The About
copy and provider-color assets were updated after those binaries were built;
v0.133.0 rebuilds all three packages from one source tag.
