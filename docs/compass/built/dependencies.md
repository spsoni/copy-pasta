# Built: dependencies and supply-chain pins

What's on main for build, test and packaging dependencies. Last rewritten for PR #36 (wave (a), 2026-12-17).

## Policy
- **VS Code extension: zero runtime dependencies.** CI fails if `dependencies` is non-empty. Dev dependencies are
  exact-pinned, at least two weeks old, and installed with `ignore-scripts` (`.npmrc`).
- **Packaging tools live apart** in `vscode/tools/` with their own lockfile, so their advisories never enter the
  extension's tree. A transitive fix that the tools don't allow yet goes in `overrides`.
- **JetBrains plugin:** no third-party libraries. The build plugins are pinned in `intellij/gradle/libs.versions.toml`.
  The Gradle wrapper is pinned with `distributionSha256Sum`.
- **GitHub Actions:** official actions (`actions/*`, `gradle/*`, `JetBrains/*`) by major tag. Third-party actions are
  pinned to a full commit SHA, with the version in a comment.
- **Compatibility floors hold some packages back on purpose:**
  - `@types/vscode` 1.90.0 = `engines.vscode`;
  - `@types/node` 20 = the Node that VS Code 1.90 runs;
  - `platformVersion` 2025.3.6, Kotlin `apiVersion` 2.2 and JDK 21 = the IDE 253 floor.

  `.github/dependabot.yml` ignores `@types/vscode` entirely and `@types/node` majors, so Dependabot no longer proposes
  them. Raise a floor only as a recorded decision, together with what it guards (`engines.vscode`, `pluginSinceBuild`).
  **Raise `engines.vscode` → update or remove the `@types/vscode` ignore in the same PR**: with a blanket ignore,
  nothing else will remind anyone.

## Dependabot (2026-12-20)
- **Grouped:** each ecosystem (gradle `/intellij`, npm `/vscode`, npm `/vscode/tools`, github-actions) opens at most
  two PRs a week: `<ecosystem>-minor-patch` and `<ecosystem>-major`. This keeps the repo within the two-open-PRs rule.
- **Cooldown 14 days on all four ecosystems** (gradle and actions had none before), matching the two-weeks-old rule.
- A major group PR is taken only after a local `make check` / `make vscode-check` and green CI; one that fails is closed
  with a reason and, if it can't be fixed soon, an `ignore` for that major is added here and in AGENTS.md.

## Current pins (wave (a))
| Dependency | Version |
|---|---|
| @vscode/vsce (tools) | 4.1.1 |
| ovsx (tools) | 1.4.0 |
| minimatch (tools, override) | 11.0.10: clears GHSA-g3hv-75wg-m249, GHSA-c859-jr93-m5j4, GHSA-3924-r96c-gp9w |
| Gradle wrapper | 9.9.3 |
| IntelliJ Platform Gradle Plugin | 2.20.1 |
| Qodana Gradle plugin + action | 2026.3.2 |
| jlumbroso/free-disk-space | `ceedf095f4ec1a097402bc6bd80831f2e1a6fde6` (v2.0.0) |

## Not taken (owner decision 2026-12-17: wave (a) only)
These need their own branch and a full review: TypeScript 7 (#15), ktlint 15 (#34), download-artifact v8 (#13) and
Kotlin 2.5 (#31).

## Lessons
- **Check the newest fix range again before pinning an override.** The audit's minimatch 11.0.8 was overtaken by an
  advisory published two weeks later (GHSA-3924, 11.0.6–11.0.9). Re-run `npm audit` after the install, not just
  before it.
- **A third-party action tracked by `@main` changed owners unnoticed.** The free-disk-space repository moved to a new
  org, and new maintainers made v2.0.0, a breaking release. Pin a SHA and read the action.yml diff before every bump.
- **With `distributionSha256Sum` set, a bare `./gradlew wrapper` fails.** Pass `--gradle-version X` and
  `--gradle-distribution-sha256-sum` (from `services.gradle.org/distributions/gradle-X-bin.zip.sha256`), and bump
  `gradleVersion` in `gradle.properties` too.
