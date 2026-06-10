# Copilot instructions

## Repository purpose

This repository produces Microsoft Configuration Builders for classic .NET Framework configuration. The packages are reusable libraries and package-authoring assets for ASP.NET and other .NET Framework applications, not end-user applications.

The repository intentionally provides a small set of Microsoft-backed key/value builders while keeping `Microsoft.Configuration.ConfigurationBuilders.Base` useful as a public extension surface for third-party `KeyValueConfigBuilder` implementations.

## Package and versioning rules

- NuGet package versions carry SemVer compatibility. Treat same-major package compatibility as the default expectation.
- Keep assembly versions as broad as compatibility allows, generally `Major.0.0.0`.
- Keep file/informational versions specific enough to identify the build or commit.
- Do not update dependencies during unrelated work. If a fix or feature truly requires a dependency update, explain why and get maintainer approval before making it.
- Keep `.csproj` package references, `.nuspec` dependency declarations, config transforms, docs, and install script substitutions aligned.

## Build and test

Prefer existing repo entry points:

```powershell
build.cmd
test.cmd
```

Use direct MSBuild only for investigation or targeted debugging:

```powershell
nuget restore MicrosoftConfigurationBuilders.sln -NonInteractive
msbuild MicrosoftConfigurationBuilders.msbuild /t:Build /p:Configuration=Release /m /nr:false
msbuild MicrosoftConfigurationBuilders.msbuild /t:BuildAll /p:Configuration=Release /m /nr:false
```

The in-repo tests validate product behavior. Optional tests that require live Azure services or other external setup should remain opt-in and should not block ordinary local validation unless the user explicitly asks to configure those resources.

## Configuration Builders-specific guidance

- `Base` is not just an internal helper package; it is the supported base for external/forked key/value builders.
- Microsoft-provided dependent builders should not require a newer `Base` package within the same major version unless they genuinely use new Base APIs.
- New Base features may light up when paired with newer builders, but older same-major behavior should remain compatible when possible.
- Install/uninstall PowerShell scripts, shared script preprocessing, and config XDT files are package contract surfaces. Update them deliberately when package type names, assembly versions, default parameters, or migration behavior change.
- Be careful with obsolete/migrated parameters such as `optional` to `enabled`, `Expand` to `Token`, and key/value common parameters. Preserve upgrade behavior unless the user explicitly asks for a breaking change.
- Do not add new Microsoft-provided backing stores casually. This repo is extensible by design; third-party/custom builders do not all need to live here.

## Documentation

Keep docs and package readmes consistent with behavior changes. The docs in `docs\` explain public concepts and should be treated as part of the user-facing product.
