# Repository layout

The source tree of the extension, its native host, and their build scripts.

## Directories

| Path | Content |
| --- | --- |
| `src/` | The TypeScript extension: `extension.ts` (controller, host lifecycle, handshake) and `model.ts` (pure decision functions: name derivation, root and logo selection, color resolution) |
| `test/` | `model.test.ts`, the Node test suite of the pure model |
| `companion/` | The Go/Win32 native host: `main_windows.go` (binding, rendering, triggers), `minimize_windows.go` (the pure minimize observation, phase and cap model), `minimize_hook_windows.go` (the minimize WinEvent hook and controller), and their `_test.go` suites |
| `scripts/` | PowerShell and shell helpers used by the builds |
| `bin/win32-x64/` | The compiled `workspace-halo-host.exe` packaged into the VSIX |
| `dist/` | The bundled `extension.js` and generated `build-provenance.json` |
| `images/` | The extension icon, its transparent variant, and the README screenshot |
| `docs/` | `poc.md`, the original Win32 integration experiment and its acceptance results, and one `vX.Y.Z/` folder per effort (draft, requirement, design, plans, review transcripts); none of it is packaged |
| `.reviews/` | Git-ignored review exchange artifacts and step notes; never packaged |
| `wiki/` | This Diátaxis documentation set |

## Entry-point files

| File | Role |
| --- | --- |
| `package.json` | Extension manifest: `ui` extension kind, `onStartupFinished` activation, the `workspaceHalo.*` configuration schema, the npm scripts, and the [dependency overrides](#npm-dependency-overrides) |
| `esbuild.mjs` | Bundles `src/extension.ts` to `dist/extension.js` |
| `build.bat` | Full build: environment, dependencies, test gate, commit-named VSIX packaging and provenance verification; `build.bat notest` skips the test gate |
| `version.bat` | Audits a built VSIX's internal version, Git identity, local version tag, and SHA-256 |
| `install.bat` | Installs the exact VSIX recorded by build provenance into `%PRGS%\vscodes\current` with `--force`; the `i` doskey alias runs it |
| `senv.bat` | Initializes the project command prompt and its doskey aliases, and configures the `npm-lock-public` Git filter, again whenever its version or its checkout-specific smudge path is stale |
| `.review-validation` | The code-review validation floor, one command per line: `scripts\test-companion.ps1` and `npm test`; not packaged |
| `version.txt` | The next release as `X.Y.Z-SNAPSHOT -- <title>` plus its release-notes summary, read by the release preparation; excluded from the VSIX |
| `workspace-halo-<version>-<commit>[-dirty]-win32-x64.vsix` | The packaged platform-specific extension with visible Git provenance |

## npm scripts

| Script | Effect |
| --- | --- |
| `build:native` | Runs `scripts/build-native-host.ps1`: VCS-stamped `go build` of the host, stripped, into `bin/win32-x64/` |
| `build:provenance` | Writes version, commit, dirty state, and artifact name to `dist/build-provenance.json` |
| `check-types` | `tsc --noEmit` |
| `compile` | Type check, then the esbuild bundle |
| `test` | Type check, then the Node test suite under `test/` |
| `vscode:prepublish` | `build:native`, `compile`, then `build:provenance`, chained automatically by packaging |
| `package:vsix` | `vsce package --target win32-x64` producing the VSIX |

## npm dependency overrides

The `overrides` field of `package.json` forces one transitive dependency,
scoped to the tree of the `@vscode/vsce` packaging tool:

| Package | Forced range | Reason |
| --- | --- | --- |
| `minimatch` | `^11.0.8` | vsce `4.1.1` asks for `^10.2.6`; no 10.x fix |

Every minimatch 10 release is affected by CVE-2026-118764, a denial of
service through amplified glob parts, and by CVE-2026-140006, where
`minimatch.escape()` output matches more or less than its literal input.
Release `11.0.8` fixes both. vsce `4.1.1` only calls
`minimatch(path, pattern, { dot: true })`, which minimatch 11 keeps. It does
not use what 11 removed (`makeRe()`, the `regexp` property, `matchOne()`),
and the VSIX it packages holds the same files. Drop the override once a stable
vsce release declares minimatch 11 itself, as its `4.1.2` prereleases do.

## Helper scripts

| Script | Role |
| --- | --- |
| `scripts/build-native-host.ps1` | Builds the packaged host executable with a repository-local Go cache |
| `scripts/write-build-provenance.ps1` | Generates packaged version, commit, dirty-state, and artifact metadata |
| `scripts/verify-vsix-provenance.ps1` | Checks packaged metadata and the native host VCS stamp against the build tree or, for `version.bat`, the matching local version tag |
| `scripts/build-companion.ps1` | Builds the standalone diagnostic companion `bin/workspace-halo-companion.exe` |
| `scripts/test-companion.ps1` | Runs the Go test suite of the host |
| `scripts/install-dev-dependencies.ps1` | Runs `npm install` with an explicit Node.js home |
| `scripts/run-npm-task.ps1` | Runs one allow-listed npm task with an explicit Node.js home |
| `scripts/npm-lock-smudge.sh` | Git filter keeping `package-lock.json` portable across npm registry mirrors |
