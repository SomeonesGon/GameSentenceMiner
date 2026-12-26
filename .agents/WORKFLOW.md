# Fork Release & Update Workflow (Linux / `SomeonesGon/GameSentenceMiner`)

## Pushing Changes to `main`
- Every push to `origin/main` (unless the commit message contains `[skip ci]` or the actor is `github-actions[bot]`) triggers `.github/workflows/release_linux.yml` (**Build Electron App (Linux)**).
- Because CI commits a version bump back to `main`, **always run `git pull --rebase origin main` before pushing** new commits if a CI build ran since your last push.

## Automated Versioning & Linux Release Publishing
`.github/workflows/release_linux.yml` performs these steps automatically on push to `main`:
1. **Version bump:** Increments the patch version in `package.json` (e.g., `2026.11.4` → `2026.11.5`) and runs `npm run sync:version` to update `pyproject.toml`.
2. **Prebuilt Python wheel:** Runs `python -m pip wheel --no-deps --wheel-dir electron-src/assets/python-wheel .` (compiling `_native.abi3.so` with Rust in CI) so the AppImage bundles a ready-to-install `.whl` at `resources/assets/python-wheel/`.
3. **AppImage build:** Builds the Rust `gsm_overlay_server`, `GSM_Overlay`, and the Electron AppImage (`npm run app:dist` + `npm run verify:overlay-package`), producing `dist/GameSentenceMiner-<version>.AppImage` and `dist/latest-linux.yml`.
4. **Commit version bump:** Commits `package.json` and `pyproject.toml` back to `main` with `[skip ci]`.
5. **Publish release:** Creates a GitHub Release (`v<version>`, non-prerelease) on `SomeonesGon/GameSentenceMiner` with `dist/*.AppImage` and `dist/latest-linux.yml`.

## Auto-Updater & Backend Sync Behavior
- **App updates (`electron-updater`):** `package.json` (`build.publish[0].owner`) and `electron-src/main/services/update_manager.ts` (`autoUpdater.setFeedURL`) point to `SomeonesGon/GameSentenceMiner`. Running the AppImage checks `latest-linux.yml` from this fork's GitHub Releases.
- **Python backend sync:** `electron-src/main/services/python_ops.ts` (`getBundledBackendSpecifier`) installs the bundled `.whl` from `resources/assets/python-wheel/` via `uv pip install --no-deps`, avoiding upstream PyPI lookups and read-only AppImage FUSE mount errors. `electron-src/main/update_checker.ts` uses `bundledVersion` directly.
- **Do not manually bump `package.json` / `pyproject.toml` versions** on feature/fix commits — CI handles the bump automatically on push to `main`.
