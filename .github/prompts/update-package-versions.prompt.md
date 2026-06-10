# Update package versions

Use this prompt when asked to change one or more package versions in this repository.

Before editing, inventory and present a plan. Do not modify files until the maintainer approves the plan.

## Inventory

Identify:

- requested package scope: one package, selected packages, all packages, or Base plus dependents
- intended version change: major, minor, patch, preview, or RTM
- `tools\MicrosoftConfigurationBuilders.settings.targets` version properties
- per-project version overrides
- `.nuspec` dependency declarations under `src\packages`
- config XDT files and install/uninstall scripts that include type or package versions
- docs/readmes that mention versions or release notes
- tests with expected package or assembly versions

## Planning rules

- NuGet package versions carry SemVer compatibility.
- Assembly versions should generally remain broad, ideally `Major.0.0.0`.
- File/informational versions should remain build-specific.
- Same-major dependent builders should use the lowest compatible `Base` dependency floor unless new Base APIs are required.
- Preview packages follow the same SemVer compatibility expectations as RTM packages.

## Output

Propose a concise change plan that lists files to edit, expected package versions, expected dependency floors, and validation commands. Wait for maintainer approval before editing.
