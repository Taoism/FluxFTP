# FluxFTP 0.150.1

## Transfer fixes

- Remove newly created destination directories when skip rules exclude every
  item in a recursive folder transfer, including nested skipped-only folders.
- Preserve pre-existing destination folders and ordinary empty source folders.

## Validation

Focused recursive skip, empty-folder, and COMPLETE-marker tests pass. The
coordinated release workflow validates Windows, Ubuntu, and Debian packages.
