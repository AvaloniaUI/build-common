# AGENTS.md

AvaloniaUI library and component repositories share these build files, usually through a git submodule at `build-common/` in the repository root. Add logic here only when at least two repositories need it. Keep consumer-specific logic in the consumer.

## Style
- Use concise, simple technical English everywhere: code, comments, docs, commit messages, PR descriptions.
- Comments say why, not what. Keep them to one or two short lines.
- Prefer C# for new scripts, build logic and complex workflow steps. Use a method in `nuke/` or a small NUKE build like `scripts/source-release`.
- Use Bash for short shell steps or when it makes the task clearly simpler. Existing `pwsh` steps may stay. Keep Bash and `pwsh` in separate files.
- Don't add other script languages (Python, JavaScript, etc.).

## Open source
- This repository is public. Keep private repository names, paths and structure, internal feeds, nonpublic URLs and customer details out of code, comments, docs, commits and PRs.
- Shared files must work in public consumers without private packages or feeds. Keep secret inputs optional unless the feature requires them.

## Changing build-common from another repository
- The submodule pin is often old. Branch from `origin/main`, not from the pinned commit.
- Merge here first, then bump the pin in the consumer. Never pin a consumer to an unmerged commit.
- A pin bump brings every change since the old pin. Report changes that affect the consumer.

## Compatibility
- Every consumer imports `Common.props`. Keep new behavior out of that file. Use a new opt-in `targets/*Enable.targets` file or enable the behavior with an opt-in property in an existing targets file.
- In targets, set defaults only when empty (`Condition="'$(X)' == ''"`) so consumers can override them.
- Preserve the existing switches, including `SuppressNullableWarnings`, `DisableNullableErrors`, `IsTrimmable`, `IsAotCompatible`, `ILLinkTreatWarningsAsErrors`, `EnableRuntimeMarshalling`, `ResxGenerator` and `ResxGeneratorIsPublic`.
- Don't rename, move or remove anything consumers reference: targets files, properties, public `nuke/` APIs, workflow inputs, `avalonia.snk`, `babel.rules`, `branding/icon.png`. Consumers use them by path, and `Statics` hardcodes them.
- Many consumers use `TreatWarningsAsErrors`. A new warning, analyzer or `WarningsAsErrors` entry breaks their builds.
- Pin exact package versions in targets.
- Never change `avalonia.snk` or `AvaloniaPublicKey`. The strong-name identity and every `InternalsVisibleTo` depend on them.
- `AvaloniaLicensingVersion` is the AvaloniaUI.Licensing version all components ship with. Bump it only to a version published on nuget.org. Some consumers override it.
- `babel.rules` applies to every obfuscated product. Put rules for one product in that repository (`Babel.Obfuscate` takes several rules files).

## nuke/
- `nuke/NukeExtensions.csproj` targets .NET 10 and Nuke 10. Consumer build projects must use the same or newer versions.
- `ManagePackageVersionsCentrally` is off, so the project builds in consumers with or without central package management. Keep versions in the csproj.
- `Statics` assumes `build-common` at the repository root.
- `SbomGenerator.cs` is kept in sync with `nukebuild/SbomGenerator.cs` in AvaloniaUI/Avalonia. Make the same change there, or say in the PR that it is needed.

## Workflows and actions
- Consumers call `library-cicd.yml@main`. A merge to `main` goes live in all of them at once, without a pin bump. New inputs must be optional, and defaults must keep the current behavior.
- Callers pin `source-release.yml` to a SHA, but it runs `scripts/source-release` from the caller's submodule. The two versions can differ, so keep the staging build's arguments compatible in both directions.
- `.github/actions/*` are public API too.
- In `run:` scripts, pass inputs through `env:`, not `${{ }}` inside the script.

## Verification and documentation
- There is no CI or test project here. Build what you changed:
  - `dotnet build nuke/NukeExtensions.csproj`
  - `dotnet build scripts/source-release/SourceRelease.csproj`
- For props and targets, build at least one consumer with its submodule on your branch, in Release (trim warnings are errors only there).
- For workflows, run a consumer workflow against your branch (`@<branch>`) before the merge.
- Update `README.md` when you change workflow inputs or how consumers set something up.
