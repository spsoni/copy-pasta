# Status board — copy-pasta

> ≤20 lines, always. In-flight + next + blocked. Story detail lives in stories/; releases in each product's CHANGELOG.

## Done
- 001–003: monorepo, format spec + vectors, paste hardening → JetBrains 2.1.1 (2026-11-17, see stories/).

## Now
- 004–005 VS Code extension released: `spsoni.copy-pasta-files` 0.1.2 on the Marketplace (2026-11-18)

## Next
1. JetBrains 2.1.2 (wording, ZIP caps); Open VSX (`OVSX_PAT`); dependency upgrades (see decision below)
2. 006 Rust CLI `copy-pasta copy | paste`, passing the vectors
3. 007 macOS Finder integration (Quick Action first) · 008 Windows Explorer menu
4. 009 public website on GitHub Pages (owner's request, 2026-11-17)

## Blocked / decisions for owner
- **Dependency upgrades (audit 2026-12-17; tests green on main).** Choose: **wave (a) only (recommended)** / (a)+(b) / hold all. (a) = vsce 4.1.1, ovsx 1.4.0, minimatch override 11.0.8 (clears both moderate advisories in the dev-only packaging tools; replaces PR #17, whose 11.0.1 clears only one), Gradle 9.9.3, IntelliJ Platform Gradle Plugin 2.20.1, Qodana 2026.3.2, Kotlin 2.5.0, pin free-disk-space to a SHA. (b), one branch each + review: TypeScript 7 (#15), ktlint 15 (#34), download-artifact v8 (#13). Close with reason: #5, #2 (stale duplicates), #35 @types/node 26, #28 @types/vscode 1.146 (both must match the VS Code 1.90 / Node 20 floor); add Dependabot ignore rules for those two majors. Hold: test-electron 4 (needs Node 24.5), platform floor/JDK.
- Optional: Open VSX namespace `spsoni` + token (`OVSX_PAT`) for VSCodium/Cursor users.
- macOS signing/notarization (Apple Developer account) and Windows signing, before 007/008 ship.
