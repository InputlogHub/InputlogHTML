# .NET Version Upgrade

## Preferences
- **Flow Mode**: Automatic
- **Target Framework**: net10.0
- **Scope**: Create a Linux-compatible core target for `Core/InputLog.Core.csproj`

## Source Control
- **Source Branch**: siebe
- **Working Branch**: upgrade-dotnet-10
- **Pending Changes**: Committed before initialization
- **Commit Strategy**: After Each Task

## Key Decisions Log
- Create a Linux-compatible core target instead of only removing the .NET Framework target. Windows-specific functionality must be excluded or separated from the Linux target.
## Strategy
**Selected**: All-at-Once
**Rationale**: Single project with a dedicated Linux target and no project dependency graph.

### Execution Constraints
- Preserve the existing Windows/net48 compatibility target.
- Keep Windows-only APIs out of the Linux target.
- Validate the Linux target independently with a warning-free build.
