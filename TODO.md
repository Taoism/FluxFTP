# FluxFTP TODO

This is the consolidated FluxFTP backlog. The desktop backlog is reconciled
against the publish workspace's completion marks. Completed Android work and
remaining companion requirements are combined here as well.

## Open work

### Security and vulnerability review

- [ ] Audit FluxFTP and its shipped dependencies for known CVEs and other
  security vulnerabilities; fix confirmed issues and keep the dependency
  versions and review results current. The 0.146.0 updater hardens Windows
  staging with a random access-controlled directory and repeats the package
  digest check before installation; Debian staging also uses a private directory
  and digest checks. The 2026-11-18 audit updates PySide6 and setuptools, adds a
  pip-audit CI check, builds patched miniupnpc 2.3.5 Windows wheels, and updates
  bundled rclone to v1.76.0 built with Go 1.26.11; govulncheck is clean for
  reachable vulnerabilities. The Python dependency scan found no known
  vulnerabilities. The 0.147.4 package audit found unused Qt PDF/VirtualKeyboard
  copies in Linux packages and Qt Network CVE-2026-116337 with no direct FluxFTP
  call path; source packagers now prune the unused copies. The Linux release
  build now compiles SQLite 3.54.1 from the official source archive, verifies
  its hash, and records SQLite provenance; extracted portable and Debian package
  smoke checks passed. FluxFTP 0.147.5 is now superseded by the coordinated
  0.148.0 release for Windows, Ubuntu and Debian; all package checksums were
  verified. At v0.148.0, the Windows package was installed locally, with
  0.147.5 kept as a rollback copy. The Linux bundles include verified SQLite
  3.54.1 and omit the unused Qt PDF/VirtualKeyboard copies. That Windows build
  used local CPython 3.13.18, OpenSSL 4.1.0 by default, and OpenSSL 3.5.9 as
  fallback.
  Windows and Linux release builds now use locally extracted,
  checksum-pinned CPython 3.13.18 runtimes without changing system Python or
  PATH. The v0.148 Windows runtime was verified with OpenSSL 3.5.9 and SQLite
  3.54.1.
  The 2026-11-20 review confirmed the 0.148.0 Qt 6.11.3 inventory and proved
  five unused Windows QML/Quick DLLs can be omitted for packaged startup and the
  F6 smoke check. The next release packagers now exclude Qt Network bindings,
  native libraries and related plugins to remove the CVE-2026-116337 code path.
  Qt's two official 6.11 backport patches now apply to the QtBase 6.11.3 source;
  the adapted HTTP reply tests pass on Ubuntu 24.04. A Windows packaging
  candidate made from the 0.148.0 bundle now excludes Qt Network and passes
  packaged startup and F6 smoke checks. Build compatible patched Windows and
  Linux runtime artifacts and validate their TLS/startup workflows in release
  candidates before replacing the exclusion. The published 0.148.0 packages
  are unchanged.
  OpenSSL 3.5.10 and 4.1.1 became available on 2026-12-01. Both Windows runtime
  branches were updated and published in v0.150.0; CI passed for Windows,
  Ubuntu, and Debian, and v0.150.0 is installed locally with v0.149.0 retained
  as rollback. Complete per-file Linux native-library version/provenance mapping.
  Complete per-file Linux native-library version/provenance mapping. See
  `docs/SECURITY_AUDIT.md`.

### Platform builds and release

- [x] Build an x86_64 Ubuntu/Debian Linux package as a portable `.tar.gz`.
  Built on Ubuntu 24.04 with the pinned Linux rclone backend, recorded its
  `GLIBC_2.38` floor, and passed the packaged checksum/GUI smoke checks on
  Debian 13.7. Artifact and build steps are in `publish/dist` and
  `publish/docs/BUILDING.md`.
- [x] Publish the Ubuntu/Debian Linux archive and dedicated checksum to the
  public `v0.132.0` GitHub release.
- [x] Build a native Debian 13 amd64 `.deb` installer, declare GUI/runtime
  dependencies, add the desktop entry and launcher, and verify APT dependency
  resolution plus isolated dpkg install, app launch and removal. The package is
  staged in `publish/dist/fluxftp_0.132.0-1_amd64.deb` with
  `publish/dist/SHA256SUMS-debian13.txt`.
- [x] Publish the Debian `.deb` installer and checksum to the public
  `v0.132.0` release.
- [ ] Build and publish an x86_64 Fedora 45 portable `.tar.gz`. Set up the
  tested Python 3.13/PySide6 packaging environment, pip, Git and Go for the
  patched rclone backend, then run packaged GUI smoke checks. Keep its glibc
  baseline separate from Ubuntu/Debian.
- [x] Extend the automated release process to coordinate Windows, Ubuntu and
  Debian packages from the same source tag, with per-platform checksums and
  smoke/install checks. Release requirements are in
  `publish/docs/RELEASE_CHECKLIST.md`.
- [ ] Sign production packages. Signing credentials and macOS/Linux build hosts
  are not currently available.
- [ ] Build an iOS version of FluxFTP and validate it on Apple hardware.
- [ ] Provide broader screen-reader coverage and macOS/Linux accessibility
  validation.
- [ ] Build a FluxFTP website with product overview, screenshots,
  downloads/releases, documentation and support links.
- [x] Create an original Flux Capacitor inspired FluxFTP icon and wordmark;
  wire the icon into the desktop window and Windows packaging.
- [x] Verify the installed Windows executable at `D:\Program Files\FluxFTP\fluxftp.exe`
  displays the official icon and fix the package icon if it does not. Its
  embedded 32×32 icon matches `fluxftp/assets/fluxftp.ico` pixel-for-pixel.

### Desktop features

- [x] Avoid leaving empty destination folders when skip rules remove every
  file from a recursively transferred subtree. Cleanup is limited to newly
  created folders; pre-existing destination directories are preserved.

- [ ] Add an opt-in local web interface so FluxFTP can be opened in a browser
  at `http://localhost:<port>`. Reuse the desktop app's authenticated session
  and transfer engine, keep the service bound to loopback by default, and provide
  clear controls to start and stop the local server.

- [x] Make the F6 key open Options from anywhere in the main window; show F6 on
  the Options toolbar tooltip and share the same action with Edit and Tools.
- [x] Double-click any column divider to size that column to its contents;
  keep workspace tabs beneath the Workspaces heading and mark duplicated tab
  pairs, and start Quick Connect with blank fields.
- [x] Put workspace tabs and a new-workspace button beside the single
  Workspaces heading, name tabs after connected sites (both site names for
  FXP), and show a close button on the active tab only when multiple workspaces are open.
- [x] Add a Files progress column to the transfer queue for folder transfers.
- [x] Add right-click Hide panel actions and saved-site Edit site actions to
  the Workspaces site menus.

- [x] Fix Backspace navigation so pressing Backspace in a remote directory view
  navigates to the parent directory (`..`).
- [x] Fix double-click activation for file and folder items in the browser panes.
- [x] Fix opening Options from the F6/Edit menu path; it now shares one action
  across Edit and Tools.
- [x] Allow users to select and copy text displayed in read-only text boxes
  and other non-editable text fields throughout the interface.
- [x] Add a show/hide control to the password field in the saved-site editor;
  keep the password masked by default and let the user reveal it on demand.
- [x] Add a hotkey manager modeled on the supplied FTPRush reference. Show a
  searchable or scrollable action table with Name, Hotkey, and Apply to columns;
  include actions even when no shortcut is assigned. Support Global, Remote,
  Local, and Queue scopes, including actions available in more than one scope.
  Cover the reference action groups: window and panel navigation, site and
  connection actions, local/remote file and directory commands, selection and
  search, queue submission and control, transfer modes, logs, layouts, and
  scripting. Let users assign and clear shortcuts, save changes across
  launches, and restore the shipped factory-default shortcut map at any time,
  independent of their saved custom assignments. Detect duplicate shortcuts
  where their scopes overlap, and explain conflicts before applying a change.
- [x] Review and fix rendering of items in the left sidebar. The workspace
  overview now stretches its last visible column across the dock, including
  when optional columns are hidden.
- [x] Remember the positions and arrangement of panels and windows across
  launches. Main and dialog geometry, dock positions/visibility/floating
  geometry, panel sizes, and pane split ratios are persisted and restored.
- [x] Add FluxFTP CLI scripting compatibility for RushApp FTP Transfer
  (`rush_cmdline.exe`, `Script RushApp.FTP.Transfer(...)`), with `{~N}` path
  parameters, saved-site bookmark paths, and upload/download/FXP, file/folder,
  and logout flags. The shim queues work through the authenticated loopback API;
  unsupported RushScript statements and transfer options are rejected.
- [x] Add direct View → Dock panels → Move to Bottom commands for Queue,
  Workspaces, and each log panel.
- [x] Preserve fractional high-DPI scaling and refresh FluxFTP's custom font and
  toolbar sizing when moving the window between monitors or changing DPI.
- [x] Check GitHub releases in the background, automatically download and verify
  compatible updates, and install on exit so the next launch uses the new version.
  Windows may request administrator approval when the install folder requires it.
- [x] Add an FTP Rush-style FluxFTP layout preset with the two-pane workspace
  above a bottom tab area for the transfer queue and logs. Keep panels movable
  and persist the user's customized dock layout when FluxFTP exits. Make the
  Tools panel and each pane's icons, address bar, and filter independently movable;
  double-clicking the pane divider centers the two workspaces.
- [x] Add an opt-in debug mode reachable from Tools → Enable Debug Logging.
  It captures application/connection traces, redacted Qt runtime messages,
  Python/OpenSSL/Qt versions, Debian version, display count/geometry and session
  type. Status-bar buttons copy the log path or open its folder. Passwords are
  omitted; hosts and paths may appear. Debian package checks verify logging.
- [x] Fix and verify the F6 shortcut on Debian. The shared Options action uses
  application shortcut scope; focused tests cover the queue, logs and both panes.
  The Debian 13 package build and extracted package smoke check exercise F6 under
  Qt 6.11.3. It passed in the offscreen WSL Debian runtime with one virtual
  800×800 screen. The shortcut path has no monitor-detection dependency, so the
  single-monitor hypothesis is not supported by this evidence; an interactive
  physical Debian desktop was not available for reproducing the original report.
- [x] Define and implement the auto-trading workflow before enabling trades.
  The accepted definitions are: "cowboy" means manual ledger submission to a
  configured route, "rational" means rule-based discovery, and "same as
  previous" requests no additional behavior. Implemented `.fluxftprc` TOML
  validation and preview, bounded stable-folder manifests, durable `trade.DB`
  state and event history, duplicate suppression, recovery controls, bounded
  retries/backoff, queue prioritization and active-trade limits, post-transfer
  verification, global and per-route controls, one-shot manual submission,
  built-in TLS-first IRC, and HexChat/AdiIRC loopback bridge adapters. The global
  switch defaults off. Configuration, state policy, adapter setup and acceptance
  scenarios are documented in `docs/AUTO_TRADING.md`; run the focused batch
  recorded in `tests.md` before further changes.
  Original requirements, retained for traceability:
  - FTP Method 2: poll each configured source site every 10 seconds and compare
    directory listings to detect newly created source folders; determine a
    reliable comparison method (the initial idea was to export two `ls`
    snapshots and compare them). Record each detected trade in local
    `trade.DB`, then FXP the content from source to destination. Clarify the
    unspecified "extra feature" described as "same as previous."
  - IRC-triggered trades: investigate whether FluxFTP can receive matching
    messages from HexChat, then record and process them through `trade.DB`.
    Also assess a built-in IRC mode that connects and idles in configured
    channels under a trading-instance nickname, watches configured matching
    expressions, and submits matching trades through `trade.DB`.
  - `trade.DB`: local ledger of file and folder locations; support population
    through both "cowboy" and "rational" methods (define these terms), and
    decide whether to encrypt it and/or offer automatic wiping and its
    retention trigger.
  - `.fluxftprc`: define hierarchical trading rules for each configured
    source and destination, including sections, whitelists, and blacklists.
    Proposed rule shape: `bookmark:(source or destination):path:whitelist:blacklist`.
    A bookmark names the entry (example: `siteA`); `source` marks a path for
    automatic sending, and `destination` marks a path for automatic receiving.
    Complete the remaining syntax and semantics before implementation.
  - Define trade detection precisely: make the 10-second polling interval
    configurable; determine how listings are compared; detect when a source
    folder is stable and fully uploaded before trading; and specify behavior
    for renamed, deleted, or partially uploaded folders.
  - Define a durable trade lifecycle and stable trade ID, with explicit states
    such as detected, waiting for stability, eligible, transferring, verified,
    complete, failed, paused, and cancelled. Persist transitions and recover
    queued or in-progress trades safely after restart.
  - Prevent duplicate submissions caused by repeated polls, duplicate IRC
    messages, or restarts. Specify whether source changes update an existing
    trade or create a new one.
  - Define transfer conflict and completion behavior: skip, replace, or rename
    existing destination content; verify transferred files before completion;
    handle partial transfers; and set retry limits, backoff, and terminal
    failure behavior.
  - Complete `.fluxftprc` syntax and semantics with examples for source and
    destination pairs, nested paths, multiple rules, whitelist/blacklist
    precedence, conflicting rules, and invalid configuration. Evaluate a
    readable validated format and provide a dry-run preview of matched trades.
  - Specify `trade.DB` fields, schema migration and backup behavior, retention,
    and any wipe policy or trigger. Keep credentials out of the ledger unless
    a reviewed design requires otherwise. Define the "cowboy" and "rational"
    population methods in concrete terms.
  - Define IRC input format and matching expressions, allowed channels and
    senders, and how matches map to configured source/destination rules. Decide
    whether HexChat integration is required or optional, define reconnect and
    disconnect behavior, and validate all IRC input as untrusted before it can
    create a trade.
  - Define operational limits and offline behavior, including concurrent
    connections, queue priority, bandwidth limits, and source-site outages.
  - Add controls and visibility: preview rules before enabling them, allow
    per-rule pause/disable and a global trading-off switch, and log why each
    candidate trade matched or was rejected.
  - Write acceptance scenarios for polling detection, incomplete-folder
    exclusion, duplicate suppression, IRC-triggered trades, transfer
    verification and retry, and restart recovery. Include end-to-end examples
    for a polled folder, an IRC-triggered trade, and a failed transfer/retry.
- [x] Validate SSHFS mounts end to end on Windows with WinFsp/SSHFS-Win and a
  trusted SFTP server. The opt-in integration test mounts a drive, reads a
  fixture file, and confirms unmount cleanup.
- [x] Add CLI mode for saved-site listing, remote directory listings, transfer
  submission and queue inspection/control, with JSON output and exit codes.
  Credentials and API bearer token come from FluxFTP's encrypted vault; remote
  operations are routed through the running desktop's loopback API and its
  established authentication and host-trust flow.
- [x] Continue modularizing the application: separate UI, transfer/queue
  orchestration, protocol and cloud backends, configuration/persistence, and
  automation behind clear interfaces while preserving behavior. Separated
  components now include the saved-site editor (`site_dialog.py`), shared worker
  (`worker.py`), two-pane UI (`pane.py`), menus/toolbar/quick-connect
  (`window_chrome.py`), pane-level connection workflows (`window_connections.py`),
  background execution/trust handling (`window_workers.py`), queue
  submission/lifecycle (`transfer_queue.py`),
  durable queue storage and engine/controller, protocol/cloud connection
  construction (`connection_factory.py`), protocol handshakes
  (`protocol_connectors.py`), byte transfer/resume/ASCII operations
  (`connection_transfer.py`), saved-site/credential/data-folder persistence
  (`configuration_persistence.py`), configuration backup UI
  (`configuration_backup_ui.py`), automation service lifecycle
  (`automation_runtime.py`), startup widget/service composition
  (`window_initializer.py`), and native connection listing/file operations
  (`connection_operations.py`), debug-log window controls
  (`window_diagnostics.py`), display/appearance preference pages (`preferences_display_pages.py`), and
  connection/proxy preference pages (`preferences_connection_pages.py`). `Window.__init__` now delegates to the
  initializer, while `core.Connection` composes protocol handshakes, transfer
  behavior, and listing/file operations as mixins. Preferences, cloud provider utilities, encrypted account storage, backend
  job coordination, automation script schema/execution (`automation_scripts.py`), automation
  engine/UI, deployment rollback/journaling (`deployment_rollback.py`), and recursive transfer-tree orchestration (`transfer_service.py`) are separated. The deferred 100,001-item regression tests passed on 2026-11-19; the incremental capacity-mapping plan remains open.
- [ ] Validate GitLab and GitHub Actions artifact deployments against live
  projects. Both pickers, encrypted token storage, bounded/safe artifact imports,
  deployment previews and rollback provenance are implemented. Both pickers now
  offer OAuth device sign-in: FluxFTP opens the provider's verification page,
  displays its one-time code, and can remember the resulting token in the
  encrypted credential vault. Manual token entry remains available. OAuth
  application client IDs must be configured; GitLab applications need the
  `device_code` grant and `read_api` scope, and GitHub Apps need Actions read
  permission. Focused mocked client/archive and OAuth-flow tests pass; live
  project checks remain.
- [x] Expose and verify the **Import GitHub Actions artifact** option in the
  0.132.0 Deployment Profile editor. The rebuilt package includes the GitHub
  client and dialog; profile-editor import and provenance tests pass. Live
  authentication and artifact selection against a real project remain open.
- [x] Expose and verify the **Import GitLab pipeline artifact** option in the
  0.132.0 Deployment Profile editor. The rebuilt package includes the GitLab
  client and dialog; profile-editor import and provenance tests pass. Live
  authentication and artifact selection against a real project remain open.
- [x] Use cloud-provider brand icons/logos in account setup, Cloud Accounts,
  and cloud site selection. Source the providers' official brand assets and
  follow their usage, color and attribution guidance; retain readable text labels
  and accessible names alongside the marks.
- [x] Compare deployment revisions and show changed files, including text
  diffs for configuration and website files. Deployment journals now retain
  bounded UTF-8 snapshots for changed text/config files; Deployment Profiles
  offers a two-revision comparison with changed paths and unified text diffs.
  Files absent from a deployment plan are labeled without implying deletion.
- [x] Add a dedicated quick switcher for workspace presets (sites, folder
  pairs, tabs and layout), extending existing workspace persistence. Tools →
  Workspace Presets (Ctrl+Alt+W) saves and applies named sets, excludes
  credentials, and confirms before replacing current tabs or queued items.

### Android and iOS companion

- [ ] Complete the Android companion as a mobile-designed 1:1 feature mirror
  of the desktop client. The initial Android remote-control client is in
  `C:\codex\fluxftp\publish\android`; it stores the bearer token encrypted
  with Android Keystore and supports adaptive queue controls and transfer
  submission.
- [ ] Extend the desktop API and companion with full site and file browsing
  and feature parity. All server connections, saved credentials, browsing and
  transfer work must run on the desktop host; phones must not connect directly
  to FTP/SFTP/cloud servers or receive their credentials.
- [ ] Add secure pairing and tunnel setup, explicit device authorization,
  connection recovery and revocation. Keep the desktop API off public
  interfaces.
- [ ] Obtain a release signing key for the Android app.
- [ ] Provide authenticated remote access/control from authorized Android
  and iOS phones/tablets, including transfer monitoring/submission and
  start/pause/resume/cancel and queue management.

#### Secure remote-connectivity sequence

- [ ] Tailscale proof of concept (rough estimate: 2–4 days): use the loopback
  JSON API through Tailscale Serve; verify pairing and access over mobile data,
  including relay fallback, with no router or port-forwarding setup for users.
- [ ] Productize Tailscale setup (rough estimate: 1–3 weeks): guided host/device
  pairing and sign-in, connection status, reconnect/recovery, device revocation,
  safe token handling, and Windows/Android workflow checks.
- [ ] If Tailscale Serve is insufficient, evaluate an optional SSH tunnel inside
  the encrypted tailnet (rough estimate: 2–5 additional days), forwarding only
  to the desktop loopback API with host-key verification and lifecycle handling.
- [ ] Keep standalone WireGuard as an alternative (rough estimate: 4–8 weeks),
  requiring peer enrollment/key lifecycle, coordination/discovery, NAT traversal,
  relay fallback, recovery/revocation, packaging and mobile-data validation.

### Network interoperability

- [ ] Continue real-network active FTP and production protected-FXP
  interoperability testing. External-internet UPnP active FTP remains
  unresolved: mapping readback, WAN/public-egress match and owned mapping
  cleanup passed, but public GNU active transfer and external SOCKS callback
  timed out. Router/upstream-path investigation is next; local filtering is
  not conclusively excluded. Evidence is in `logs/eset-ftp-capture-analysis.json`,
  `logs/upnp-external-20261025.json` and
  `logs/upnp-proxy-callback-20261025.json`.

## Test backlog

- [x] Map queue capacity with incremental stress runs: used 5,000-file steps
  through 230,000 files. All sizes passed; stop here by decision (no failure
  found). Results are recorded in `tests.md`.
- [x] Resume the clean full desktop regression requested on 2026-11-19. The
  current 1,116-test collection completed in 45 named batches of 25 (last batch
  16); after correcting one stale Edit-menu expectation, the affected 25-test
  batch passed. Three tests were skipped. The 11 failure markers from the
  interrupted 2026-11-20 attempt remain unidentified because it produced no
  per-test report. For ordinary releases, reconcile `tests.md` with prior
  batch history and use focused batches.
- [x] Add focused tests for the extracted startup composition in
  `window_initializer.py`, covering smoke-mode settings isolation, service
  initialization, and widget wiring.
- [x] Add focused connection-operation tests for `connection_operations.py`,
  covering Unix/DOS LIST parsing, MLSD/LIST/STAT selection, passive-to-active
  fallback, timezone formatting, and remote mutation methods.
- [x] Run focused tests for the other modularized boundaries: queue lifecycle
  and storage, connection construction and protocol handshakes, transfer/resume,
  configuration persistence/backup, and automation lifecycle. Reuse and extend
  the matching existing tests instead of duplicating coverage.
- [x] Exercise CLI/API workflows end to end: authentication, saved-site access,
  listing, transfer submission, queue controls, JSON output, and error exit
  codes.
- [ ] Validate GitLab and GitHub Actions artifact deployments against live test
  projects, including selection, safe import boundaries, preview, rollback
  provenance, and failure recovery. Mocked API/archive and deployment regression
  tests pass locally; project access and tokens are needed for live runs.
- [x] Run packaged GUI smoke checks for each Linux release artifact and validate
  the automated Windows release workflow on a release tag. The v0.148.0
  workflow passed its Windows, Ubuntu, Debian and asset-publishing jobs; the
  Ubuntu archive and Debian installer checksums were verified after download.
  The locally installed Windows package passed startup, credential-vault and
  F6 smoke checks. Fedora 45 packaging remains pending.
- [ ] Continue real-network active FTP, protected-FXP, and UPnP interoperability
  checks; record server, proxy/router path, and cleanup results.

## Completed

- [x] Compare destination content with the source before resuming where
  supported. Local prefixes use SHA-256; full files use a shared native hash
  where available, with size/mtime as a local fallback. Unknown or changed
  content is shown in the conflict dialog; changed prefixes disable Resume.
- [x] Show folder icons in both remote and local folder views.
- [x] Add an authenticated loopback JSON API for queue inspection, transfer
  submission and queue controls. The bearer token is stored in FluxFTP's
  encrypted credential vault; remote use requires an authenticated SSH/VPN
  tunnel.
- [x] Add a command palette for commands, sites, folders, deployment profiles
  and workspaces (Ctrl+Shift+P); it also saves/applies workspace presets.
- [x] Add unified upload/download bandwidth limits shared across native/cloud
  transfer engines, including scheduled limits. Theme selection applies live,
  so no restart notice is needed.
- [x] Add recursive remote search filters for filename masks, size range and
  modification date, with open-folder and download-to-other-pane actions.
- [x] Add optional upload-on-save for remote editing, remote conflict checks
  and opt-in recoverable local backups.
- [x] Add transfer preflight checks for local free space, destination folder
  access and existing destination paths.
- [x] Add reusable queue recipes for endpoints, paths, filename masks, byte
  limits and readback verification policy, with preview before queueing.
- [x] Add actionable Windows completion/failure notifications linking to
  Transfer History.
- [x] Add a connection health dashboard showing recent setup latency,
  throughput, retries and failures from transfer history.
- [x] Publish the GitHub repository with versioned downloadable releases and
  SHA-256 checksums.
- [x] Complete the initial Android companion client: encrypted bearer-token
  storage, adaptive phone/tablet queue controls, transfer submission against
  saved sites, and loopback-only HTTP policy. Emulator phone/tablet API 36.1
  profiles are installed.
- [x] Improve queue and active-transfer controls, add the certification
  checker, and add SCP support.
- [x] Complete production protected CPSV FXP testing through the saved proxy:
  fresh/resumed transfers, downloaded SHA-256 verification and cleanup passed.
