# Testing and verification

## Current suite
- net48 xUnit v3 4.0.3, runner.visualstudio 4.0.1, Test SDK 18.12.0; win-x64 test runner. 138 Fact and 34 Theory attribute occurrences in supplied VB files (not executed-case counts). Preserve tests and namespace layout; no MSTest migration or blanket skips. TestInfrastructure: ReferenceLightness, TestImageFactory, TemporaryDirectory, RecordingConsoleWriter, StaThreadRunner, SettingsSnapshot, SharedStateCollection and TestEnvironment.
- Core: LightnessCalculatorTests, ImageLightnessReaderTests, ParallelismCalculatorTests, ImageGroupingServiceTests, ImageGroupingModelTests and DirectoryPathResolverTests. Cover formula independent reference, mixed pixel colors, alpha exact equality and extremes, all ignored, format/stride and invalid inputs, known-good JPEG/PNG/BMP/TIFF/WebP/ICO, corrupt files, mismatched extension, file release, all ranges, deterministic names, natural order, x86 override and memory extremes, atomic counters, conflicts/partial completion, renamed output with every step and ancestor rejection. Compare file hashes before/after moves and ensure existing destination unchanged. Add valid AVIF fixture where codec support needs proof; current tests include AVIF routing and corrupt-file rejection, not proof of valid AVIF decode.
- CLI tests: CommandLineParserTests, CommandLineApplicationTests, CommandLineOutputTests, CommandLineProcessTests. Help precedence, duplicate aliases, malformed switches/paths, defaults and range limits, generated help examples, stdout/stderr, real return code and actual moved files. Missing native DLL test uses private copied output, never alter real build binaries. Capture both streams asynchronously, enforce timeout before blocking reads, kill/dispose only spawned test process. No real user folders or settings.
- UI tests: ControlTests, MainFormTests, BufferedProgressTests, StartupArgumentsTests, UserPreferencesTests, ThemeManagerTests, ThemePaletteTests. Use StaThreadRunner, SharedStateCollection, SettingsSnapshot, restore shared theme/startup/settings in Finally. Respect existing Windows-only skips and actual native dependency boundaries. Do not weaken assertions for Mono/Windows differences. Verify native control heights after handle creation and inherited fonts, caret, log and settings with actual Windows. Test cancellation via deterministic synchronization, not arbitrary sleeps.
- Historical attached conversation concerns predecessor Organizer: 347 MSTest cases, 159 portable passed and 188 skipped in Linux. It is not ILG's suite. Historical ILG conversation reported 300/313 passing with 13 Windows-only skips under Mono before final remote commits; do not report those as current results. Compilation against reference assemblies or Mono UI preview does not prove Windows GDI+/DWM behavior.

## Build and verification
Run only if requested/permitted; obey static-only. Locate installed MSBuild with .slnx support, net48 targeting pack and SDK. Do not install tools without authorization, reset user's working tree, change dependencies or create stub solutions to claim a real build. Preserve actual AppVeyor commands; Sonar resource override separate. Example PowerShell 5.1 from repo root:

```powershell
$solution = 'Source\Image Lightness Grouper.slnx'
$testProject = 'Source\Image Lightness Grouper.Tests\Image Lightness Grouper.Tests.vbproj'
nuget restore $solution
if ($LASTEXITCODE -ne 0) { throw 'NuGet restore failed.' }
msbuild $solution /p:Configuration=Release /maxcpucount
if ($LASTEXITCODE -ne 0) { throw 'Solution build failed.' }
msbuild $testProject /p:Configuration=Release -restore
if ($LASTEXITCODE -ne 0) { throw 'Test project build failed.' }
$runner = 'Source\Image Lightness Grouper.Tests\bin\Release\net48\win-x64\Image Lightness Grouper.Tests.exe'
if (-not (Test-Path -LiteralPath $runner -PathType Leaf)) { throw 'Test executable not found.' }
& $runner
$testExitCode = $LASTEXITCODE
if ($testExitCode -ne 0) { throw "Test runner failed: $testExitCode" }
```

Inspect actual summary and, where supported, export machine-readable results using verified runner options. Require nonzero executed cases and no failures for a successful run; explicitly report skips and uncovered platform behavior. A zero exit code alone is not full-suite verification. Do not run stale binaries after failed build. Record commands, target, tool versions, exit status, warnings, counts and limitations. No invented measurements.

Manual Windows matrix: x86/x64 GUI and CLI native deployment (including missing component in isolated copy), real WebP/AVIF/ICO and alpha colors, safe temporary folders and junction boundaries, high-volume cancellation and UI response, 110% text scale/other DPI, both themes, keyboard/drop/browse, progress reset after invalid root, log horizontal/vertical position and selection, startup argument and settings persistence. Validate CLI from cmd/PowerShell with redirected output and exit codes. No claim of visual verification from a build.
