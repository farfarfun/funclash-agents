> **FunClash 3.x** — See the [workspace guide](../README.md). Native Flutter paths are relative to apps/funclash-client. The remote panel lives in controller/. Use GitHub Actions for verification and packaging.

# Commands

## Building

Cargo resolves the FunRoute dependency from `core/Cargo.toml` and `core/Cargo.lock`. Use GitHub Actions for
builds and checks on resource-constrained machines. The packaging entry point is `tool/setup.dart`.

```bash
dart tool/setup.dart macos
dart tool/setup.dart linux
dart tool/setup.dart windows
dart tool/setup.dart android
```

Android tag releases require the `KEYSTORE`, `SERVICE_JSON`, `KEY_ALIAS`, `STORE_PASSWORD`, and `KEY_PASSWORD` GitHub secrets, plus the `ANDROID_SIGNING_CERT_SHA256` repository variable set to the release certificate's SHA-256 fingerprint (hex without colons). The release build fails when any value is missing or the certificate changes.

Flutter runs `plugins/setup/hook/build.dart` on each build and test. The hook uses `CoreBuilder` in
`plugins/setup/setup_hooks/` to stage the Rust desktop Core and any platform Helper in `libclash/`.
Android's `:core` Gradle module uses Cargo, cargo-ndk and the NDK to build `libfunclash_core.so` per ABI.
Deleting the hook's fingerprint cache forces the next desktop build to rebuild its artifacts.

```bash
rm -rf .dart_tool/setup_build_cache
```

Flutter hides the hook's output on success, so to see why the Core was or was
not rebuilt read `.dart_tool/setup_build_cache/hook.log`; each invocation starts
with a `===` line carrying its timestamp and target.

The desktop hook checks the Cargo and Rust compiler versions even on a cache hit. It also runs for tests and
root-package scripts started with `dart run`. The root `pubspec.yaml` controls both native build hooks.

```yaml
hooks:
  user_defines:
    setup:
      build_assets: true   # false disables the desktop Core and Helper hook
    rust_api:
      build_assets: true   # false does the same for the Rust library
```

CI flips `setup` to `false` with `yq` in its throwaway checkout before
`dart run tool/changelog.dart` and `flutter test`. The `rust_api` hook
stays on there because the editor tests in `test/plugins/code_forge/` and the socket
test in `test/core/desktop/ipc_native_test.dart` load the Rust library the hook
builds; the release-notes job, which runs no tests, flips both.
Never commit `false`: a build with it set stages whatever `libclash/` already
holds and bundles no Rust library, which is why `tool/setup.dart` refuses to package
while it is set. Locally, `false` is worth setting for a Dart-only test loop,
but the hook cache keys on the user-define, so the first build afterwards runs
the hooks again. The editor and IPC socket tests still need the Rust library: keep `rust_api`
on, or point `FRB_DART_LOAD_EXTERNAL_LIBRARY_NATIVE_LIB_DIR` at a directory that
holds a `rust_api` library built from the same sources.

## Flutter Development

Use the default Flutter SDK directly:

```bash
flutter pub get
flutter run
flutter test
```

Use `flutter test`, not `dart test`, because models pull in Flutter types.

A development build takes over the host exactly like a release: it creates the TUN device, sets the system proxy, on
macOS rewrites the system DNS, registers itself as the login item, and on Windows and Linux starts its Core through the
shared privileged Helper, which stops the Core an installed FunClash is running. Only the data directory is kept apart,
and only for some builds: a macOS debug build is `com.farfarfun.funclash.debug` and an Android debug build `com.farfarfun.funclash.dev`,
while profile and release builds, and every build on Windows and Linux, share the directory and preferences of the
installed app. Safe mode keeps all of the host changes off and never opens the Core's listeners or external
controller, so it does not compete with the installed app for the mixed, DNS, RESTful API and other loopback ports:

```bash
flutter run --dart-define-from-file=env.json --dart-define=SAFE_MODE=true
```

The build is bannered `SAFE MODE`, the tray shows the
`status_4` bug icon with a menu of only show and exit and no traffic title, and the settings keep their values, so
nothing has to be flipped back before a normal run. See the safe mode section of `architecture.md` for the owners that consult the flag.

### Driving The Remote Panel

Desktop packaging bundles the matching Web panel and fresh settings enable both
panel and LAN access. Existing choices persist. Development builds can stage
that same archive before building the desktop:

```bash
dart run tool/build_panel.dart
```

`tool/setup.dart` builds this archive automatically for desktop targets, or
accepts `--panel-archive assets/panel/panel.zip` to reuse a version-checked build.
Linux without a display uses `funclash-headless`/Xvfb; see README for CLI and
systemd usage. Host smoke runs must still use `SAFE_MODE=true` and a temporary
`--data-dir`, and must only terminate their own processes.

Then turn on Remote panel in Settings → General and open the link that section
copies. The panel has to come from the host's own origin — `PanelServer`
refuses any other `Origin` — so serving `build/web` from a second HTTP server
will not do. Safe mode hosts no bridge at all, and neither does Android.

The panel requires WebAssembly to preserve the database's 64-bit profile IDs.
Use current Chrome or Edge; the JavaScript fallback shows an initialization
error before connecting, because it would round IDs and address the wrong files.

## Code Generation

Run code generation after modifying models, providers, or database schema:

```bash
dart run build_runner build --delete-conflicting-outputs
dart run build_runner watch
```

Code generation covers:

- Riverpod providers through `riverpod_generator`.
- Models through `freezed` and `json_serializable`.
- Database tables through `drift_dev`.

The Dart-Rust bindings in `plugins/rust_api` are generated by `flutter_rust_bridge_codegen` from
`plugins/rust_api/flutter_rust_bridge.yaml`; rerun it from that directory after changing anything under
`rust/src/api/`:

```bash
cd plugins/rust_api && flutter_rust_bridge_codegen generate
```

Generated output paths, configured in `build.yaml`:

- `lib/models/generated/*.g.dart`, `*.freezed.dart`.
- `lib/providers/generated/*.g.dart`.
- `lib/database/generated/*.g.dart`.

Tray and Windows app icons are generated, not hand-edited. `tool/assets_source/images/icon/*.svg` is
the source of truth; the script needs `rsvg-convert` (librsvg) on `PATH`:

```bash
dart run tool/generate_status_icons.dart
```

It writes the tray PNGs with Flutter `2.0x/`–`4.0x/` resolution variants to `assets/images/tray/unix/`,
multi-size tray `.ico` files to `assets/images/tray/windows/`, and `windows/runner/resources/app_icon.ico`
from `assets/images/icon.png`, also copying it to `assets/images/icon.ico`. Keep the macOS app icons,
Web icons and Android launcher images in sync with that PNG, preserving adaptive and maskable safe zones.
When that PNG changes, update the hash suffix in `web/index.html` and
`web/manifest.json` too, so browsers discard their cached app icons.
macOS draws its menu bar icon as a template: `status_1` renders the silhouette from
`tool/assets_source/images/icon/glyph.svg` and `status_4` reuses `status_4.svg`, both recolored to black into
`assets/images/tray/macos/`; the sources keep their colors. `glyph.svg` is also the geometry of the Android notification drawables
`android/service/src/main/res/drawable/ic.xml` and `ic_service.xml`; change them together. `pubspec.yaml` declares the three tray directories with `platforms:` so each
build only bundles the format its tray loads; a new status icon needs a source SVG and an entry in the
script's `statusIconNames`, nothing in `pubspec.yaml`.

## Testing

Tests use `package:test/test.dart` for pure Dart logic and `flutter_test` for provider and widget tests. `mocktail` is the mocking framework.

```bash
flutter test test/models/
flutter test test/core/
flutter test test/core/desktop/
flutter test test/providers/
flutter test test/common/
flutter test test/database/
flutter test test/widgets/
flutter test test/setup_test.dart
flutter test plugins/proxy/test/proxy_test.dart
```

`plugins/setup/setup_hooks/` is a pure Dart package and is tested with `dart test` from its own directory, which is
also what CI runs; `tool/check_plugins.sh` does not descend into it. It must stay out of `flutter test`, because a test
run of `plugins/setup` would execute the build hook itself.

Native plugin code under `plugins/*/{linux,macos,windows}` is compiled by the CI `desktop` job, which runs
`flutter build <platform> --debug` on every push; `tool/check_plugins.sh` only analyzes and tests the Dart side.

Root `flutter test` only discovers the root package's `test/` directory by default. Include bundled plugin Dart tests by passing paths explicitly, or run `flutter test` from that plugin package directory, or run `bash tool/check_plugins.sh` to analyze and test every plugin package the way CI does. Native plugin tests under platform folders are not run by `flutter test`.

For the current Core/service architecture, useful focused checks are:

```bash
flutter test test/core/desktop/
flutter test test/core/service_test.dart
flutter test test/core/protocol_contract_test.dart
flutter test test/manager/core_manager_test.dart
flutter test test/providers/action_test.dart test/providers/system_action_test.dart
flutter test test/widgets/core_status_button_test.dart
```

What those suites own:

- `test/core/desktop/`: replaceable IPC transport, RPC request correlation/failure, direct/Helper process leases, and
  latest-intent desktop lifecycle convergence. `ipc_native_test.dart` runs the transport over a real socket through
  the Rust `IpcServer`; the server's own behavior is covered by `cargo test` in `plugins/rust_api/rust`.
- `test/core/service_test.dart`: `CoreService` composition and terminal close behavior.
- `test/core/protocol_contract_test.dart` covers Dart method and event envelopes, including event batches.
- `test/core/funroute_config_test.dart` checks the shared profile fixture used by `core/tests/bridge.rs`.
- `test/providers/action_test.dart`: Core start/restart orchestration and overlapping restart requests.
- `test/providers/system_action_test.dart`: ordered, idempotent exit cleanup and watchdog behavior.
- `test/widgets/core_status_button_test.dart`: 600-millisecond connecting presentation hold, immediate failure display,
  long-running connecting state, and disconnected restart.

## Native Component Verification

CI checks the FunRoute bridge with the locked dependency graph.

```bash
cargo fmt --manifest-path core/Cargo.toml -- --check
cargo test --locked --manifest-path core/Cargo.toml
```

The Windows Helper's loopback/session protocol tests are host-independent by default. Windows CI additionally enables its
service implementation:

```bash
cargo fmt --manifest-path platform/services/helper/Cargo.toml -- --check
cargo test --manifest-path platform/services/helper/Cargo.toml
cargo test --manifest-path platform/services/helper/Cargo.toml --features windows-service
```

The last command requires Windows for meaningful service coverage. Native Android lifecycle edits should at minimum
compile the modules they touch, with the JDK 17 that CI installs. On macOS the Homebrew `openjdk@17` keg is not
registered with `java_home`, so export it by prefix:

```bash
cd android
export JAVA_HOME="$(brew --prefix openjdk@17)/libexec/openjdk.jdk/Contents/Home"   # elsewhere: any JDK 17
./gradlew :core:buildDebugCore :core:compileDebugKotlin -Ptarget-platform=android-arm64
./gradlew :service:compileDebugKotlin
./gradlew :app:compileDebugKotlin
```

Always-on VPN entry, system VPN revoke, actual permission UI, and rapid device start/stop still require Android device or
emulator validation; Kotlin compilation cannot prove those system callbacks.

## Changelog And Release

The changelog is derived from Conventional Commits by `tool/changelog.dart` and written to two committed files:
`CHANGELOG.md` for readers and `changelog.json` for the renderers. See `.agents/rules.md` for the `Changelog:` trailers
that decide the wording.

The app ships no changelog of its own. `render release` appends the released version as JSON inside an HTML comment
(`<!-- funclash:changelog:json … -->`), so the release body GitHub already returns to `checkForUpdate` carries the
notes shown in the update dialog. `parseReleaseChangelog` reads that block and falls back to the English
bullets when a release predates it.

```bash
dart run tool/changelog.dart verify                  # what CI checks
dart run tool/changelog.dart release --version 0.8.96
dart run tool/changelog.dart build --unreleased      # changelog.json only, includes untagged work
dart run tool/changelog.dart render release --out release.md
dart run tool/changelog.dart render telegram --out telegram.md
```

Releasing a stable version, in order:

```bash
tool/bump_version.sh all
dart run tool/changelog.dart release --version 0.8.96
git commit -am "chore(release): v0.8.96"
git tag v0.8.96
git push origin master && git push origin v0.8.96
```

Push the tag by name. Every release tag here is lightweight, and `--follow-tags` carries annotated tags only: it skips a
lightweight one silently, so the branch lands, the tag does not, and the release workflow never fires.

`tool/release.sh` queries the latest stable FunRoute release with GitHub CLI and updates the Cargo manifest and
lockfile before committing. For a manual tag, run `bash tool/funroute.sh --update` and commit any changes first.
The release workflow checks the pin and builds all platforms with the committed lockfile.

`tool/release.sh` supports stable releases and `-pre.N` builds. It resolves the version (bumping
the patch when pubspec still names an already tagged one), prints the notes the tag would ship, and only pushes with
`--push`:

```bash
tool/release.sh pre --dry-run     # plan and notes, changes nothing
tool/release.sh pre --push        # bump, tag vX.Y.Z-pre.N, push
tool/release.sh stable --push     # changelog, chore(release) commit, tag, push
```

Release preparation commits use `chore(release):` for both stable and prerelease versions. Pushing the version
tag runs the full checks and builds. Avoid `[skip ci]` because it can also suppress the tag workflow.

The release commit comes before the tag on purpose: the generated wording is reviewable in the diff before it ships, and
the tag is what `render release` reads. CI never writes the changelog back to the repository; it only runs `verify`.
Wording in
`changelog.json` may be edited by hand as long as no derivable entry disappears and every entry still points at a commit
inside that version's range.

Entries at or below `v0.8.96` are frozen: they predate the pipeline, live under the `<!-- changelog:frozen -->` marker
in `CHANGELOG.md`, and are never regenerated.

`verify` compares a version only when its tag is reachable from `HEAD`, because that is the same scope the builder walks
(`git tag --merged`). A branch cut before the newest release cannot derive that version at all, so `verify` names it as
skipped and moves on instead of reporting drift that does not exist. Checking mere tag existence is what made every such
branch fail on an unrelated release.

A `vX.Y.Z-beta.N` tag publishes a GitHub prerelease with versioned downloads and `SHA256SUMS`. The stable
release stays latest. The `pre` command creates a `-pre.N` tag for Actions artifacts only. Both use
`build --unreleased` for notes. Bump the patch in `pubspec.yaml` before the first prerelease of a cycle so
the changelog tool can collect changes since the previous stable tag.

### Website

The landing page lives in [farfarfun/packages](https://github.com/farfarfun/packages), at
<https://farfarfun.github.io/packages/funclash/> (Chinese) and `/en/funclash/`. This repository no longer builds a site
of its own: one organisation-wide generator renders a page per package from `packages.toml`, the APT index it just
built and each project's releases, so the downloads, versions and changelog here follow a release with nothing to
deploy from this side. `docs/package-spec.md` over there is the contract; what this repository owes it is:

- **Artifact names.** The download table sorts files by platform and architecture from the name alone, and the cask
  needs both `FunClash-<version>-macos-{arm64,amd64}.dmg`. A file whose name carries no platform word still shows up,
  under "other files".
- **`SHA256SUMS`.** The cask's checksums come from it, and every download row offers its hash from the same file.
- **`CHANGELOG.md`.** The generated format (`## v<version> (<date>)`, a bold group title, `- **scope** text (hash)`)
  is what renders the timeline with labels; a file it cannot parse end to end degrades to a list of versions.
- **`docs/snapshots/preview*.png`.** The page fetches them at build time from `master` — keep the names.

`docs/snapshots/*.png` are rendered, not taken by hand: `test/snapshots_test.dart` seeds the providers, draws the real
`HomePage` at 1280x800 in both themes, and writes each page through a repaint boundary. The tests skip unless asked:

```bash
flutter test test/snapshots_test.dart --dart-define=SNAPSHOTS=true
```

The `snapshots` job in `build.yaml` runs that after a stable release uploads, and commits the result back to `master` —
the one place CI writes to the repository. Adding a page means adding it to `_pages`, and `preview` is the dashboard
because that is the name the landing page fetches.

Page copy (tagline, the four feature cells, screenshot alts) is `site/pages/funclash.toml` in that repository, in both
languages. To check what the site makes of a release, run `python3 scripts/sitedata.py packages.toml --check funclash`
there.

## Verify

Run the `build` workflow manually on a branch or push a `v*` tag for the release workflow.
The root Dart jobs cover the following checks.

```bash
bash tool/hooks/test.sh
flutter pub get
dart format --output=none --set-exit-if-changed lib test tool plugins
flutter analyze --no-fatal-infos
dart run tool/changelog.dart verify   # master and tags only
flutter test --reporter expanded --coverage
dart run tool/check_coverage.dart coverage/lcov.info 75
```

`tool/hooks/` holds the scripts the git hooks run, and `tool/hooks/test.sh` runs every `*_test.sh` beside them, so a
new hook script needs only its test file next to it, not a workflow step.

Run `flutter analyze` before committing; CI fails on anything it reports.

Root analysis excludes `plugins/**`, and root tests do not discover nested plugin packages. Separate jobs check
the local Flutter plugins, the Android JVM tests, the FunRoute bridge, the Rust API and the Helper. Windows also
tests the Helper with `windows-service`. Manual runs compile debug desktop builds. Release uploads wait for all
target builds and the required checks.

`bash tool/check_plugins.sh` is that plugin gate, and CI runs the same script.
It discovers every `plugins/*/pubspec.yaml`, analyzes each package, and runs
`flutter test` wherever `test/*_test.dart` exists. Adding a plugin package needs
no workflow edit; enumerating packages by hand in the workflow is what
previously left `plugins/tray` unanalyzed and untested.

## Worktree Tooling

```bash
bash tool/worktrees.sh list       # every worktree with owner tool and dirty/clean state
bash tool/worktrees.sh prune      # remove clean worktrees; add --force to drop dirty ones too
```
