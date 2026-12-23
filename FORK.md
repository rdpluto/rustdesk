# RustDesk Fork — `hide_cm` & `hide-tray`

This is a minimal, generic fork of [rustdesk/rustdesk](https://github.com/rustdesk/rustdesk) (AGPL-3.0) maintained to keep two host-side UI options available in standard free builds:

1. **Hide connection management window (`allow-hide-cm`)** — restores the upstream **Hide connection management window** checkbox under **Settings → Security → Password** and removes the Pro/custom-client gate on the `hide_cm` IPC config query (reverting the restriction introduced in PR #5544). Requires **Approve mode: Accept sessions via password** (`approve-mode = 'password'`) and **Use permanent password** (`verification-method = 'use-permanent-password'`).
2. **Hide tray icon (`hide-tray`)** — honors the existing `hide-tray = 'Y'` option from service/IPC config (not only Pro built-in settings), avoids spawning `--tray` on incoming connections when enabled, and exposes a **Hide tray icon** checkbox under **Settings → Security**.

Both options are **opt-in** and default to off so out-of-the-box behavior matches upstream RustDesk.

## Configuration (`RustDesk2.toml`)

To enable both options headlessly in the host's `RustDesk2.toml` under `[options]`:

```toml
[options]
verification-method = 'use-permanent-password'
approve-mode = 'password'
allow-hide-cm = 'Y'
hide-tray = 'Y'
```

## Branch Layout & Syncing with Upstream

- `master` mirrors `rustdesk/rustdesk:master` cleanly so GitHub's **Sync fork** fast-forwards without conflicts.
- `hide-cm` holds the minimal patch stack rebased on top of the latest upstream release tag.

To update to a newer upstream release (for example `1.5.6`):

```bash
git fetch upstream --tags
git checkout hide-cm
git rebase --onto 1.5.6 <previous-upstream-tag> hide-cm
git push --force-with-lease origin hide-cm
git tag 1.5.6-hide-cm
git push origin 1.5.6-hide-cm
```

Pushing a `*-hide-cm` tag (or manually running **Build Windows x64 (hide_cm)** via `workflow_dispatch`) builds signed-off `x86_64` `.msi` and `.exe` installers plus `SHA256SUMS.txt` via GitHub Actions and publishes a GitHub Release automatically.
