# Fork Release & Update Workflow (Linux / `SomeonesGon/GameSentenceMiner`)

## Pushing Changes to `main`
- Every push to `origin/main` (unless the commit message contains `[skip ci]` or the actor is `github-actions[bot]`) triggers `.github/workflows/release_exe.yml` (**Build Electron App**).
- Stable releases build Windows, Linux, and macOS arm64 artifacts and publish them to one GitHub Release.
- Because CI commits a version bump back to `main`, **always run `git pull --rebase origin main` before pushing** new commits if a CI build ran since your last push.

## Beta Branch & Beta Updates
- The `beta` branch is the source of beta (pre-release) builds. Every push to `origin/beta` triggers `.github/workflows/dev_release_exe.yml` (**Build Electron App for Development Release**), which computes the next `-beta.N` version, builds Windows/Linux/macOS artifacts, and publishes a GitHub Release marked as a pre-release.
- `.github/workflows/build_overlay_server.yml` also runs on `beta` so beta builds get matching overlay server binaries.
- Beta releases publish `beta-linux.yml`, `beta.yml`, and `beta-mac.yml` update manifests alongside the normal manifests, so the app's **Beta Updates** setting (`pullPreReleases`) can use electron-updater's `beta` channel.
- Release builds made from `beta` include `prerelease.json` with `branch: beta`. The app reads it on startup and turns on **Beta Updates** automatically for that install.

## Automated Versioning & Stable Release Publishing
`.github/workflows/release_exe.yml` performs these steps automatically on push to `main`:
1. **Version:** Computes the next stable version from the existing tags (`scripts/compute-version.cjs`), commits the update to `package.json` and `pyproject.toml` back to `main` with `[skip ci]`, and renders the release notes with the Downloads table.
2. **Prebuilt Python wheels:** Builds the platform-specific backend wheel with `cibuildwheel` on each runner and places it in `electron-src/assets/python-wheel/` so every app bundle carries a matching `.whl`.
3. **Platform builds:** Builds the Rust `gsm_overlay_server`, `GSM_Overlay`, and Electron app for Windows (`Setup.exe`, unpacked zip, `latest.yml`), Linux (`AppImage`, `latest-linux.yml`), and macOS arm64 (`.dmg`, `latest-mac.yml`, `latest-mac-arm64.yml`).
4. **Publish release:** Creates a GitHub Release (`v<version>`, non-prerelease) on `SomeonesGon/GameSentenceMiner` and uploads all platform assets. If SignPath secrets are configured, Windows builds are signed; otherwise unsigned Windows artifacts are published.
5. **Legacy workflows:** `release_linux.yml`, `release_windows.yml`, and `release_mac.yml` are manual-only and do not run on push.

## Auto-Updater & Backend Sync Behavior
- **App updates (`electron-updater`):** `package.json` (`build.publish[0].owner`) and `electron-src/main/services/update_manager.ts` (`autoUpdater.setFeedURL`) point to `SomeonesGon/GameSentenceMiner`. Running the AppImage checks `latest-linux.yml` from this fork's GitHub Releases. With **Beta Updates** on, it uses the `beta` channel (`beta-linux.yml` / `beta.yml` / `beta-mac.yml`) and is offered only pre-release builds from the `beta` branch.
- **Python backend sync:** `electron-src/main/services/python_ops.ts` (`getBundledBackendSpecifier`) installs the bundled `.whl` from `resources/assets/python-wheel/` via `uv pip install --no-deps`, avoiding upstream PyPI lookups and read-only AppImage FUSE mount errors. `electron-src/main/update_checker.ts` uses `bundledVersion` directly.
- **Do not manually bump `package.json` / `pyproject.toml` versions** on feature/fix commits — CI handles the bump automatically on push to `main`.
