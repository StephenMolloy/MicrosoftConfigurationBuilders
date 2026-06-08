# Agent instructions

This repository produces classic ASP.NET / .NET Framework NuGet packages for Microsoft Configuration Builders. Treat the packages as reusable libraries, not end-user applications.

## Versioning

- Follow SemVer for public package compatibility.
- The Base package is the conceptual base for the other builders. Runtime packages should not require exact version matching unless a prerelease compatibility break requires it.
- Preserve the existing policy in `tools\MicrosoftConfigurationBuilders.settings.targets`: non-RTM builds use `BuildQuality`, and Base dependency floors are intentionally SemVer-compatible for RTM packages.
- Do not change assembly versioning or NuGet package versioning without validating generated package versions.

## Dependencies

- Keep dependency minimums as low as practical for consumers.
- Do not raise dependency floors just because newer packages exist.
- Raise a dependency floor when required for a known vulnerability, supportability issue, or API compatibility with code compiled in this repo.
- Keep project references and `.nuspec` dependency floors aligned so the package does not compile against APIs that consumers are not required to install.
- Test-only and sample-only packages may be updated independently, but avoid churn unless it improves validation reliability.

## Build and test

Use a Visual Studio Developer PowerShell or make sure Visual Studio MSBuild is on `PATH`.

```powershell
nuget restore MicrosoftConfigurationBuilders.sln -NonInteractive
msbuild MicrosoftConfigurationBuilders.msbuild /t:Build /p:Configuration=Release /m /nr:false
msbuild MicrosoftConfigurationBuilders.msbuild /t:BuildAll /p:Configuration=Release /m /nr:false
```

`Build` compiles assemblies, runs unit tests, and builds NuGet packages. `BuildAll` also builds samples.

## Package validation

After building, inspect packages under `.binaries\Packages\Release`.

- Confirm package IDs and prerelease versions.
- Confirm dependency floors in each `.nuspec`.
- Confirm install/uninstall scripts and shared scripts have been preprocessed.
- Install the locally produced packages into representative .NET Framework ASP.NET projects before publishing.
