# 01-linux-core-target: Create the Linux-compatible core project

Update the core project definition to provide a dedicated net10.0 Linux-buildable target while preserving the existing Windows functionality. Exclude or separate WinForms, Office Interop, user32.dll, System.Web.Services, registry, and other Windows-only code based on compiler diagnostics and the existing explicit source list. Keep shared analysis, IO, and formatting code available to the Linux target and retain the net48 target for current Windows consumers.

## Research findings

- Affected project: `Core/InputLog.Core.csproj`; it is SDK-style and currently multi-targets `net10.0;net48`.
- The project has `EnableDefaultItems` disabled and an explicit compile list, so Linux source selection must be expressed explicitly or through carefully scoped item conditions.
- Windows-only references include `System.Windows.Forms`, `System.Windows.Forms.DataVisualization`, `System.Web`, `System.Web.Services`, `WindowsBase`, and `Microsoft.Office.Interop.Word`.
- Source inventory found Word Interop and `user32.dll` use under `Core/Plugin/WordLog`, WinForms use in server/UI helper files, charting use under `Core/Reporting/Graphs`, and generated SOAP code under `Core/Web References`.
- The existing net48 target must remain available for Windows consumers. The Linux target should be validated with `dotnet build -f net10.0` and must not rely on Windows-only assemblies.

**Done when**: The Linux core target compiles without Windows-only assembly references or warnings, and the existing Windows target remains available.
