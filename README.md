# `runtime.txt` ending in a newline is ignored

Minimal reproduction for the Renovate `runtime-version` manager.

`runtime.txt` contains `python-3.12.1` followed by a newline, which is how most editors save the file.

## Current behavior

Renovate matches `runtime.txt` but extracts no dependency from it, so it never proposes an update.

## Expected behavior

Renovate extracts `python` `3.12.1` and proposes updates, the same as when the file has no trailing newline.

## Steps to reproduce

Run Renovate in a clone of this repository:

```sh
LOG_LEVEL=debug pnpm dlx renovate --platform=local
```
