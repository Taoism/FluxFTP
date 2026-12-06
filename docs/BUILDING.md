# Building and testing FluxFTP

## Portable Ubuntu/Debian Linux release

The x86_64 portable archive is built on Ubuntu 24.04 LTS and tested on Debian
13 stable. The packaged application recorded a `GLIBC_2.38` symbol floor; it is
intended for Ubuntu 24.04 or newer and Debian 13 or newer. Debian 12 and older
Ubuntu releases do not meet that floor. Keep the Fedora build separate because
its glibc baseline and native libraries differ.

Install the build prerequisites on Ubuntu 24.04:

```bash
sudo apt update
sudo apt install build-essential curl pkg-config git golang-go \
  binutils libxcb-cursor0 libxkbcommon-x11-0 \
  libxcb-xinerama0 libxcb-icccm4 libxcb-keysyms1 libxcb-image0 \
  libxcb-render-util0 libxcb-randr0 libxcb-shape0 libxcb-xfixes0 \
  libgl1 libegl1 libdbus-1-3
bash scripts/build_linux_release.sh
```

The script downloads the CPython 3.13.18 x86_64 GNU/Linux install-only runtime
from Astral's immutable python-build-standalone 20261110 release, verifies its
SHA-256, and extracts it under `runtime/linux-python-3.13.18-20261110/`. That
local copy does not modify the system Python, PATH or environment variables.
The release build creates its virtual environment from this interpreter and
PyInstaller uses it for the bundled app. The script then builds the pinned rclone
source revision with its FluxFTP OAuth/OneDrive patch, runs the focused rclone
tests, packages the GUI with PyInstaller, and compiles SQLite 3.54.1 from the
official `sqlite-autoconf-3540100.tar.gz` source archive. The SQLite source
SHA3-256 is checked before building; the staged shared library version and
SHA-256 are recorded in `_internal/sqlite-provenance.json` and checked again by
the release packager. Go bootstraps the Go version required by the pinned
rclone source, so the build needs network access. The archive contains the
native rclone backend, SQLite provenance, Python dependency license inventory,
license notices, documentation and per-file checksums. The Python inventory
does not enumerate all bundled native libraries. The archive does not contain
saved accounts or credentials.

To verify the archive on Debian 13:

```bash
sha256sum -c SHA256SUMS.txt
tar -xzf FluxFTP-*-linux-x86_64-ubuntu24.04.tar.gz
cd FluxFTP-*-linux-x86_64-ubuntu24.04
QT_QPA_PLATFORM=offscreen ./FluxFTP --smoke-test
./_internal/cloud_tools/rclone version
```

For a normal desktop session, provide the host's X11/XCB libraries, an active
user D-Bus session and a Secret Service implementation for the encrypted
credential vault. SSHFS mounts also require the host's FUSE/SSHFS packages.
The package is unsigned; publishing a production release requires the normal
release approval and asset review.

To build the native Debian installer from the Ubuntu-built bundle, use the
FluxFTP source checkout on Debian 13 and point `--bundle` to the transferred
`FluxFTP-0.133.0-linux-x86_64-debian` application folder:

```bash
python3 scripts/package_deb.py --bundle /path/to/FluxFTP-0.133.0-linux-x86_64-debian
```

The resulting `.deb` declares the Debian runtime dependencies, installs the
application under `/opt/fluxftp`, and registers a desktop entry and `fluxftp`
launcher. The package builder extracts the package and runs the packaged GUI
smoke check and bundled rclone version check before reporting success.

## Source environment

Use Windows x64, Python 3.13, and the Visual Studio C++ Build Tools for the
primary development path. The project
declares Python 3.11 or newer; the maintained Windows release uses OpenSSL 4.1.x
by default and retains OpenSSL 3.5.x as its bundled fallback. The custom
runtime and OpenSSL 4 adapter are not downloaded or installed by this repository.

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install setuptools==84.2.1 wheel
.\.venv\Scripts\python.exe scripts/build_miniupnpc_windows.py --install
.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
.\.venv\Scripts\python.exe -m fluxftp --smoke-test
```

`build_miniupnpc_windows.py` verifies the pinned miniupnpc 2.3.5 source archive,
builds its extension with MSVC, and installs the wheel. `requirements-windows.txt`
records the maintained release's Python dependency versions. It is a reference
snapshot, not a replacement for installing the project.
No user settings, binaries, runtime caches or credentials are included.

## Cloud backend

Cloud features expect `runtime/rclone/rclone.exe` on Windows (`rclone` elsewhere).
The maintained backend is rclone v1.76.0 with FluxFTP callback-port and OneDrive
default-drive fixes. The patch is included as `scripts/rclone-fluxftp.patch`.
Install Git and Go 1.26.11, then run:

```powershell
.\.venv\Scripts\python.exe scripts/build_cloud_backend.py
```

The script checks out pinned upstream commit
`e982ff36668f5130d94b4f70409babb3d964df42`, verifies the included patch digest,
applies it to a new checkout, runs the patch's tests and builds the backend.
Git/Go need network access to fetch source and modules. It refuses to reuse an
existing source checkout; use `--source` with a fresh directory to rebuild.
Nothing is published. Backend files and source downloads are ignored by Git.

An upstream rclone binary may work for many operations, but does not contain the
OneDrive fixes or satisfy the backend-specific regression checks.

## Tests

Run the source-only checks used by the lightweight CI workflow:

```powershell
$env:QT_QPA_PLATFORM = 'offscreen'
.\.venv\Scripts\python.exe -m pytest tests/test_verification_reports.py tests/test_folder_sync.py tests/test_tools_menu.py tests/test_deployments.py tests/test_trust_service.py tests/test_queue_storage_service.py tests/test_protocol_adapter.py tests/test_job_model.py tests/test_queue_engine.py -q
```

For full regression testing, build the cloud backend first:

```powershell
.\.venv\Scripts\python.exe -m pytest -q
```

Tests use temporary data and loopback FTP/FTPS/SFTP servers. Local listening ports
must be permitted. A few Windows TLS integration checks require the maintained
runtime fixtures; absent fixtures are explicitly skipped in this public copy.
Cloud tests require the patched backend. The CI job runs a focused source suite,
not full provider or production-server certification.

## Development executable

This path uses PyInstaller and the active Python environment, without the custom
runtime-switching hook. Cloud support is optional:

```powershell
.\.venv\Scripts\python.exe scripts/build_development.py
# Or include the locally built backend:
.\.venv\Scripts\python.exe scripts/build_development.py --cloud
```

The output is `dist/FluxFTP-dev/FluxFTP.exe` on Windows. Keep the entire folder
together, including `_internal`; the executable alone is not a portable package.
The build includes the README, user documentation and license notices. No signing,
uploading or publication occurs. Review dependency notices before redistribution.

For a reusable local test package, pass `--test-build`; each run replaces the
same `dist/FluxFTP-Test` folder. Add `--cloud` to include the local rclone backend:

```powershell
.\.venv\Scripts\python.exe scripts/build_development.py --test-build --cloud
```

Keep that folder together when launching `FluxFTP-Test.exe`. It is a local test
build and does not update the published installation.

## Maintained release builder

`build_windows.py` is retained as the release recipe. It requires the local
CPython 3.13.18 runtime under `runtime/windows-python-3.13.18-20261110/`, with
OpenSSL 3.5.10 and SQLite 3.54.1, a verified patched rclone backend and a validated
CPython/OpenSSL 4.x adapter under `runtime/ssl4-adapter`.
The application selects the latest stable OpenSSL 4.x by default and retains the
latest supported OpenSSL 3.5 LTS release as its fallback. Those binary inputs are not
present in this repository, so it is not the fresh-checkout build command.
`release_tools.py` contains separate native packaging/signing helpers. Signing
identities, certificates and private keys are never stored in this repository.

Set up the local runtime and isolated build environment with:

```powershell
.\scripts\setup_windows_release_env.ps1
```

The setup script downloads the immutable CPython 3.13.18 Windows runtime and
SQLite 3.54.1 archive, verifies their hashes, and installs the pinned build
dependencies into that local runtime. It does not install Python or update
system environment variables. For a reusable package,
pass `--test-build` to
`build_windows.py`. It writes `dist/FluxFTP-Test`, retains the latest stable OpenSSL
4.x as the FTP/FTPS default and the latest supported OpenSSL 3.5 LTS as fallback, and replaces the
previous test package only after the new package passes its runtime and checksum
checks:

```powershell
.\runtime\windows-python-3.13.18-20261110\python.exe build_windows.py --test-build
```

Before a public binary release, complete package smoke tests, dependency/license
review, artifact checksums and release notes. GitHub publishing is a separate step.

## Automated public multi-platform releases

Publishing a GitHub Release starts `.github/workflows/public-release.yml`.
The tag must match the version in `pyproject.toml` (for example, `v0.133.0`).
The workflow builds the pinned, patched rclone backend, runs release-focused
tests and source smoke checks, and builds the Ubuntu and Debian packages. The
maintained Windows builder requires the separately validated OpenSSL 4.x adapter,
OpenSSL 3.5.10 base runtime, and SQLite 3.54.1. Build and smoke-check that package locally with
`build_windows.py`, then prepare its ZIP with `scripts/package_windows_release.py`.
Attach the Windows ZIP and its `SHA256SUMS.txt` to the draft release before
publishing. The workflow validates that asset and attaches the Ubuntu and Debian
packages and checksums.

Before a public release, push the candidate tag and use **Actions → Public
multi-platform release → Run workflow** with `publish_assets` disabled. This
produces 30-day Ubuntu and Debian artifacts and runs release checks without
changing a GitHub Release. Prepare and attach the maintained Windows ZIP and
checksum to a draft release, then publish it. A manual run can attach Ubuntu and
Debian assets to an existing release by enabling `publish_assets`.

The workflow's Windows job runs release checks but its hosted development
package is not the published Windows artifact. Publish the Windows ZIP from the
maintained builder so it includes the current OpenSSL 4.x default and OpenSSL
3.5.10 fallback runtime.
It does not claim to sign or notarize Windows, macOS or Linux releases.
Code-signing identities and the required non-Windows build hosts remain separate
prerequisites.
