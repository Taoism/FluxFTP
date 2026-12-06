# FluxFTP 0.150.0

## Toolbar

- Make the classic colorful toolbar icon style the default and keep the Windows
  icon style setting compatible with existing preferences.

## Security and runtime

- Update the Windows OpenSSL 3 fallback runtime to 3.5.10 and the OpenSSL 4
  adapter to 4.1.1.
- Record the updated OpenSSL provenance and strengthen runtime version checks.

## Validation

Focused icon, display, toolbar visibility, and OpenSSL regression tests pass.
The maintained Windows package passes its packaged startup smoke check. The
release workflow validates the Windows, Ubuntu, and Debian artifacts.
