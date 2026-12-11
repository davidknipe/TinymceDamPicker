# AGENTS.md

Guidance for AI coding agents (and humans) working in this repo.

## What this is

A NuGet package that adds an Optimizely DAM picker button to the TinyMCE editor in **Optimizely CMS 12**.

- Almost all behaviour lives in one client-side file: `TinymceDamPicker/ClientResources/tinymcedampicker/plugin.js`.
- The C# (`ServiceCollectionExtensions.cs`) only registers the plugin with TinyMCE via `services.AddDamSelectButton()`.
- Flow: the toolbar button opens the `cmp.optimizely.com` library picker in a popup, the picker `postMessage`s the selection back, and the plugin posts to the CMS store `EPiServer.Cms.WelcomeIntegration.UI/Stores/episervercmsdamcontentcreation/` when the editor clicks Insert.

## Scope: CMS 12 only (net6.0)

- Do not add a net10.0 target or CMS 13 support as a build tweak. CMS 13 replaces the Welcome DAM integration with `EPiServer.Cms.DamIntegration.UI` (an embedded DAM component, no `episervercmsdamcontentcreation` store, no popup flow), so supporting it needs a rewrite and a CMS 13 test site.
- The package dependencies (TinyMce `[3.2.0, 6.0.0]`, `WelcomeIntegration.UI` 1.3.6+) already keep it installable on CMS 12 only. TinyMce version bounds live in `MSBuild/DependencyVersions.props`.

## Working on plugin.js

- There are no automated tests. Verify changes manually in a real CMS 12 site against the real picker. The PR #12 description has a good checklist: two RTEs on one form, an RTE plus a DAM image field, popup closed without choosing, stray `postMessage`, and navigating between content items.
- The `message` listener is deliberately strict. It checks `event.origin` (the `pickerOrigin` variable), `event.source` (the popup this editor opened), and `Array.isArray(event.data)`. It removes itself after a selection and on editor `remove`. Don't loosen these.
- The popup uses its own window name (`TinymceDamPicker`), not `'Library'`. Optimizely's own DAM image field uses `'Library'`, and `window.open` reuses windows by name, so sharing it makes the two integrations react to each other's selections.
- Known gaps, not yet fixed:
  - Two editors of this plugin share the one popup window name, so a left-open popup can be reused by a second editor.
  - In `onSubmit`, the alt text and src from the DAM are concatenated into an HTML string without escaping. Prefer `editor.dom.createHTML` or `editor.dom.encode`.

## Releasing

1. Bump `VersionPrefix` in `MSBuild/version.props`.
2. Add a row to the Version History table in `README.md` (credit contributors, as earlier rows do).
3. Build: `dotnet restore TinymceDamPicker.sln` then `pwsh MSBuild/pack.ps1`. Add `-versionSuffix "-pr.1"` for test builds. The package is written to `artifacts/packages/`.

Build gotchas:

- `pack.ps1` uses `--no-restore`, so restore first.
- The repo folder must be named `TinymceDamPicker`, because the nuspec paths depend on it.
- `global.json` asks for SDK 6.0.100 but rolls forward to newer SDKs. The project still targets net6.0.
- Building overwrites tracked files in `TinymceDamPicker/modules/_protected/*.zip` (copied from the CMS packages). Run `git checkout -- TinymceDamPicker/modules` before committing so they don't end up in your change.
- Build from a clean, committed `main` so the package's source link points at the release commit.
