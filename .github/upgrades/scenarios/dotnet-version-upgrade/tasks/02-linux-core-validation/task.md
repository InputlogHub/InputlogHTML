# 02-linux-core-validation: Validate Linux consumption

Build the Linux target with the .NET 10 SDK, verify restore and output packaging, and check consuming projects for reference or API regressions. Run available tests and document Windows-only features that remain outside the Linux target.

## Research findings

- The previous wildcard source set failed because shared analysis summaries referenced excluded reporting and Windows input types.
- `Core/InputLog.Core.Linux.csproj` now uses an explicit conservative source boundary: Bigram analysis, Copytask model/element types, general analysis descriptions, general eyetrack descriptions, CSV IO, and MathNet utilities.
- The Linux target intentionally does not include WinForms, Office Interop, native input, service references, reporting templates/formatters, legacy conversion writers, or revision/pause-parser layers.
- The Linux project has only a net10.0 target and a cross-platform MathNet package dependency.

**Done when**: The Linux target builds warning-free, its output can be restored and consumed by a Linux-compatible project, and applicable tests pass or their absence is documented.
