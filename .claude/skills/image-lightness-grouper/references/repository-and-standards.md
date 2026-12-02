# Repository baseline and project-specific standards

Inspected main commit `4d87565f32353a47dc8d5d885a001fc9f2788a5a`, version 1.1.0.0 (changelog v1.1), six commits. The supplied archive and remote blobs match for the 16 checked files after CRLF normalization; actual future checkout wins.

## Solution layout
- `Source/Image Lightness Grouper.slnx` contains four VB projects. `Source/Image Lightness Grouper/Image Lightness Grouper.vbproj` is classic WinExe net48, explicit Compile/resource includes; `ApplicationEvents.vb`, Forms, Controls, Infrastructure, Theming, Win32 and My Project belong here.
- `Source/Image Lightness Grouper.Core/Image Lightness Grouper.Core.vbproj` is SDK-style net48 DLL; Core/LightnessCalculator, ImageLightnessReader, ImageGroupingService, ImageGroupingOptions, ImageGroupingProgress, ImageGroupingSummary, ImageGroupingReport, ParallelismCalculator, DirectoryPathResolver, ProductInfo, CommandLine syntax/help/exit codes, Infrastructure and native memory definitions.
- `Source/Image Lightness Grouper.CLI/Image Lightness Grouper.CLI.vbproj` is SDK-style net48 Exe, references Core, contains Program and CommandLine parser, application and console writers. No WinForms message loop or settings dependence.
- `Source/Image Lightness Grouper.Tests/Image Lightness Grouper.Tests.vbproj` is SDK-style net48, executable xUnit v3, RuntimeIdentifier win-x64, references all three production projects. Preserve InternalsVisibleTo and implicit source inclusion.
- All production projects AnyCPU, Prefer32Bit=false. Strict/Explicit On, Infer Off; root namespaces and explicit namespaces follow existing files. All 92 inspected VB files have UTF-8 BOM; preserve existing CRLF and encoding. Do not apply generic modern runtime APIs to net48.

## Packages and build
- GUI PackageReference: Ookii.Dialogs.WinForms 4.0.0, SkiaSharp 4.156.1, **System.Resources.Extensions 11.0.0**. Core and CLI reference SkiaSharp 4.156.1. Tests also reference SkiaSharp 4.156.1, xunit.v3 4.0.3, xunit.runner.visualstudio 4.0.1, Microsoft.NET.Test.Sdk 18.12.0. No packages.config in current archive. Do not remove active resources dependency based on unrelated migrations.
- Each production project has one `RemoveUnusedSkiaSharpArm64Library` target after Build removing `$(OutDir)arm64` and `$(OutDir)libSkiaSharp.dylib`. Preserve native x86/x64 assets and other required runtime dependencies. Reassess cleanup only when changing supported architectures or runtime.
- AppVeyor Visual Studio 2026 builds solution then test project, invokes xUnit executable; Sonar Windows/JDK17 builds with GenerateResourceUsePreserializedResources=false. That override does not mean resources package was removed. Actual build configurations and artifact contents are authoritative.
- `README.md`, `Docs/CHANGELOG.md`, `.github/workflows/build.yml`, `appveyor.yml`, Images and installer archive (if present) are release surfaces. Do not create another solution/project tree at root.

## Project-specific exceptions
- Real CLI must never pause at end or use MessageBox, including errors and help; generic interactive console defaults do not apply. GUI may use genuine UI dialogs for missing native component, confirmation and fatal operation errors; invalid startup arguments go to its log, not a dialog.
- Preserve natural sorting via Core/Infrastructure/NaturalStringComparer (managed implementation), not a newly added Windows-only sort dependency. Enumeration is sorted, completion of parallel work is not guaranteed ordered.
- ILG measures every included pixel; never substitute a header-only dimensions algorithm. It has no aspect-ratio selector, tolerance, minimum height or ThemedComboBox requirement. Do not introduce obsolete predecessor APIs or its MSTest test configuration.
