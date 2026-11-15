# Inputlog.Core Linux Core Target Plan

## Overview

**Target**: Create a separate net10.0 core target that builds and runs on Linux without Windows-only APIs.
**Scope**: Inputlog.Core project, preserving the existing Windows/net48 compatibility target.

## Tasks

### 01-linux-core-target: Create the Linux-compatible core project

Update the core project definition to provide a dedicated net10.0 Linux-buildable target while preserving the existing Windows functionality. Exclude or separate WinForms, Office Interop, user32.dll, System.Web.Services, registry, and other Windows-only code based on compiler diagnostics and the existing explicit source list. Keep shared analysis, IO, and formatting code available to the Linux target and retain the net48 target for current Windows consumers.

**Done when**: The Linux core target compiles without Windows-only assembly references or warnings, and the existing Windows target remains available.

---

### 02-linux-core-validation: Validate Linux consumption

Build the Linux target with the .NET 10 SDK, verify restore and output packaging, and check consuming projects for reference or API regressions. Run available tests and document Windows-only features that remain outside the Linux target.

**Done when**: The Linux target builds warning-free, its output can be restored and consumed by a Linux-compatible project, and applicable tests pass or their absence is documented.
