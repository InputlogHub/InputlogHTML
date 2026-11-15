# 01.01-linux-boundary: Define the cross-platform source boundary

## Objective
Identify the minimum shared API and source set that can compile on Linux without Windows UI, COM, native input, service, or reporting-template dependencies. Replace the broad wildcard approach with an explicit, reviewable source boundary.

## Research findings

- The first wildcard-based Linux project build failed because shared files have transitive dependencies on excluded layers; simply excluding Windows files is insufficient.
- Directly Windows-coupled areas are `Plugin/**`, `Hooks/**`, `Events/WinLog/**`, `Util/KeyConversion/**`, `Util/Server/**`, Word Interop files, generated Web/Service References, and Windows/reporting UI layers.
- Additional coupled groups include `Analyses/Revision/**`, `Analyses/Linear/**`, `Analyses/Lexical.cs`, `Analyses/LinguisticAnalysis/**`, `Analyses/PauseLocationMarker.cs`, `SystemLogger.cs`, `Reporting/**`, and several conversion/XML writers.
- The current `InputLog.Core.Linux.csproj` uses a broad `**/*.cs` include with exclusions. This creates unresolved symbols such as `ReportValue`, `LinearAnalysis`, `KeysEx`, and pause parser types when dependent files are excluded.
- The next implementation should use a deliberately smaller explicit source set based on compilable shared data/analysis primitives, rather than continuing to add exclusions to the wildcard.

## Done when
The Linux project source boundary is documented and its dependency set is known.
