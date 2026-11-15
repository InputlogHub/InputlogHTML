# Progress details

- Replaced the wildcard Linux source set with an explicit cross-platform source boundary.
- Added shared event, analysis-summary, reporting abstraction, CSV, Bigram, Copytask, and MathNet source references.
- Validation remains blocked: the shared analysis model has additional transitive dependencies on Windows input types, resource/template infrastructure, and event-part interfaces.
- `dotnet build Core/InputLog.Core.Linux.csproj` still fails with unresolved types including `KeysEx`, `KeyPress`, `IEventPart`, `TimedEventPart`, `IAnalysisSummary`, and Windows Forms usage in `ReportTemplateManager`.
- This requires an architectural decision: either extract a new genuinely platform-neutral domain/core project and update consumers, or accept a reduced Linux API surface. No warning suppression was added.
