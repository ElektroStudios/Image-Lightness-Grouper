---
name: image-lightness-grouper
description: Maintain Image Lightness Grouper (ILG), its VB.NET net48 WinForms GUI, standalone CLI, shared Core and xUnit v3 tests. Use for CIE L* lightness, alpha, SkiaSharp/GDI+ decoding, grouping safety, parallel processing, settings, progress, controls, theming, builds and release work. Usar al implementar, revisar, corregir, probar o documentar este repositorio.
---

# Image Lightness Grouper

## Required workflow
1. Identify the actual working tree, user changes, target frameworks, project includes and relevant existing tests. The inspected baseline is not permission to replace a newer checkout.
2. Always read [coding standards](references/coding-standards.md), [repository baseline](references/repository-and-standards.md) and [lessons and regressions](references/lessons-and-regressions.md). Preserve their full requirements. Select the remaining references by task; read all affected cross-cutting contracts before editing.
3. Keep the three production projects distinct: Core owns shared processing and CLI contracts, GUI owns presentation, CLI is a real console executable. Avoid duplicating logic or deleting working functionality, API or XML documentation.
4. Apply the smallest coherent change, investigate shared helpers and dependent tests, and preserve all unrelated work. Explicit user constraints (including static-only) prevail. Project-specific requirements override general defaults where relevant.
5. Follow [testing and verification](references/testing-and-verification.md) and [delivery and release](references/delivery-and-release.md). Report only checks actually performed, and any blocked verification.

## Reference map
- [Lightness and image decoding](references/lightness-and-decoding.md): CIE L*, straight alpha, formats, pixel ownership and native libraries.
- [Filesystem and grouping](references/filesystem-and-grouping.md): range folder recognition, safe moves, scanning, conflicts and cancellation.
- [Parallelism and progress](references/parallelism-and-progress.md): memory policy, counters, concurrent reporting and outcome states.
- [CLI and startup](references/cli-and-startup.md): independent executable, parser, help, path validation and exit codes.
- [UI, controls and settings](references/ui-controls-and-settings.md): layout, preferences, themes, log and inherited fonts.

## Definition of done
- Existing user-visible behavior and public contracts preserved except for authorized fixes; file moves never overwrite or silently lose data.
- Tests cover the actual changed behavior, failure boundaries and prior regressions; no weakened expectations or invented results. Windows-only behavior remains explicitly unverified until tested there.
- English code, XML docs, UI text and commit drafts; Spanish user-facing explanation. Preserve encoding, designer editability, project registration, native deployment and release conventions.
- Do not use another image grouping project's algorithm, dependencies, options or test results as requirements here. Historical predecessor fixes are relevant only when corroborated by the current ILG implementation.
