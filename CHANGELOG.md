# Changelog

## v2.1.9-preview.6 - 2026-12-31

### Internal

DevOps changes only.
## v2.1.9-preview.5 - 2026-12-20

### Internal

- sync the shared files with vm2.Templates

## v2.1.9-preview.4 - 2026-12-07

### Internal

- add warning that 'global.json' must not contain comments or trailing commas.

## v2.1.9-preview.3 - 2026-12-05

### Fixed

- change AutoMerge.yaml `on:` from `pull_request_target` to `pull_request`

## v2.1.9-preview.2 - 2026-12-01

### Internal

- add comment to D.P.p.

## v2.1.9-preview.1 - 2026-12-01

### Internal

- update .gitignore

## v2.1.8 - 2026-12-01

See prereleases below.

## v2.1.8-preview.8 - 2026-12-01

### Internal

- update the changelog

## v2.1.8-preview.7 - 2026-12-01

### Internal

- diff-shared
- update CLOUDE.md
- diff-shared
- refresh lock file
- grammar fix

## v2.1.8-preview.6 - 2026-10-25

### Fixed

- remove remove_traps

## v2.1.8-preview.5 - 2026-10-22

### Fixed

- instead of examples/*.lock.json -> examples/packages.lock.json

## v2.1.8-preview.4 - 2026-10-19

### Internal

DevOps changes only.

## v2.1.8-preview.3 - 2026-10-15

### Internal

- update NuGet package versions in Directory.Packages.props
- upgrade .NET SDK to 10.0.402
- update lock files

## v2.1.8-preview.2 - 2026-10-12

### Internal

- diff-shared CONVENTIONS.md

## v2.1.8-preview.1 - 2026-10-07

### Internal

- promote to stable v2.1.7
- update changelog for v2.1.7
- update NuGet package versions in Directory.Packages.props

## v2.1.7 - 2026-10-07

See prereleases below.

## v2.1.7-preview.8 - 2026-10-07

### Internal

- update NuGet package versions in Directory.Packages.props
- update changelog for v2.1.7-preview.8

## v2.1.7-preview.8 - 2026-10-07

### Internal

- update NuGet package versions in Directory.Packages.props

## v2.1.7-preview.7 - 2026-10-05

### Internal

- diff-shared

## v2.1.7-preview.6 - 2026-10-05

### Internal

- update variable handling in workflows to simplify argument passing

## v2.1.7-preview.5 - 2026-10-04

### Internal

- change the default diff-shared action for PULL_REQUEST_TEMPLATE.md to "ignore"

## v2.1.7-preview.4 - 2026-10-04

### Internal

- updated the PULL_REQUEST_TEMPLATE.md to mark unit testing and benchmarks as N/A criteria

## v2.1.7-preview.3 - 2026-10-04

### Internal

- diff-shared

## v2.1.7-preview.2 - 2026-10-03

### Internal

- diff-shared

## v2.1.7-preview.1 - 2026-10-03

### Internal

- update changelog to note CI/CD updates
- update changelog for v2.1.6
- diff-shared from SoT

## v2.1.6 - 2026-10-03

See prereleases below.

## v2.1.6-preview.1 - 2026-10-03

### Fixed

- no functional changes, only CI/CD updates
- fix CI workflow to handle preprocessor symbols correctly

### Internal

- promote to stable v2.1.5
- update changelog for v2.1.5
- update shared content markers and clean up CI workflows
- update NuGet username handling and add missing project reference
- add comments for handling custom NuGet server URLs and remove unused project reference
- diff-shared

## v2.1.5 - 2026-09-22

See prereleases below.

## v2.1.5-preview.3 - 2026-09-22

### Internal

- remove deprecated/changed CA1859 diagnostic severity setting

## v2.1.5-preview.2 - 2026-09-22

### Fixed

- change the MinVerDefaultPreReleaseIdentifiers to preview.0; separate artifacts output layout settings with a comment

### Internal

- drop UTF-8 BOM from *.cs files; standardize on charset = utf-8
- update to CI big-bang
- sync via diff-shared
- diffs-hared
- update CI workflows and ignore RebuildBenchHistory.yaml in diff settings, addressing copilot comments
- diff-shared
- address copilot issues
- relaxing a bit and follow the GH quoting rules
- update CI workflow

## v2.1.5-preview.1 - 2026-08-02

### Fixed

- remove TODO comments regarding NUGET_API_KEY in workflows and update package version references
- remove redundant package-projects-len output from workflows

### Internal

- promote to stable v2.1.4
- update changelog for v2.1.4

## v2.1.4 - 2026-07-31

See prereleases below.

## v2.1.4-preview.14 - 2026-07-31

### Fixed

- correct error handling for RELEASE_PAT in workflows
- improve error handling for RELEASE_PAT and NUGET_API_KEY in workflows
- remove redundant error handling for RELEASE_PAT and NUGET_API_KEY in workflows

## v2.1.4-preview.13 - 2026-07-31

### Fixed

- enhance error handling for NUGET_API_KEY in workflows

## v2.1.4-preview.12 - 2026-07-31

### Fixed

- update TODO comments for NUGET_API_KEY in workflows

## v2.1.4-preview.11 - 2026-07-31

### Fixed

- add checks for RELEASE_PAT and NUGET_API_KEY in workflows
- streamline error handling for RELEASE_PAT and NUGET_API_KEY in workflows

## v2.1.4-preview.10 - 2026-07-31

### Fixed

- update TODO comment for NUGET_API_KEY in workflows

## v2.1.4-preview.9 - 2026-07-31

### Fixed

- add NUGET_API_KEY secret to Release workflow for NuGet package publishing

## v2.1.4-preview.8 - 2026-07-31

### Fixed

- remove token configuration from Checkout step in workflows

## v2.1.4-preview.7 - 2026-07-31

### Fixed

- add permissions and token configuration for checkout step in Release workflow
- remove unnecessary permissions section from Prerelease and Release workflows

## v2.1.4-preview.6 - 2026-07-31

### Fixed

- add NUGET_API_KEY to prerelease workflow for NuGet package publishing

## v2.1.4-preview.5 - 2026-07-31

### Fixed

- add nuget_username to release job parameters for stable releases

## v2.1.4-preview.4 - 2026-07-31

### Fixed

- dummy commit for testing

## v2.1.4-preview.3 - 2026-07-30

### Fixed

- improve reminder message for CHANGELOG.md updates in prerelease workflow

## v2.1.4-preview.2 - 2026-07-30

### Fixed

- add permissions and token configuration for GitHub Actions workflow

### Internal

- add NUGET_USERNAME environment variable to Prerelease and Release workflows

## v2.1.4-preview.1 - 2026-07-29

### Internal

- promote to stable v2.1.3
- update changelog for v2.1.3
- update conventions for implicit usings in C# projects
- change `.github/copilot-instructions.md` to refer to both `CONVENTIONS.md` AND to `../CLAUDE.md`
- update Copilot instructions header to reflect correct package name
- enhance conventions for instance and extension methods
- update conventions to include interface honesty and AI co-authorship guidelines
- update package versions for Microsoft.Extensions libraries and SourceLink
- enhance conventions with guidelines for equality and algebraic-law tests
- update package versions for Microsoft.Extensions libraries and SDK
- update System.CommandLine and Microsoft.Testing.Extensions.CodeCoverage versions; add vm2.TestUtilities package

## v2.1.3 - 2026-06-22

See prereleases below.

## v2.1.3-preview.3 - 2026-06-22

### Internal

- diff-shared

## v2.1.3-preview.2 - 2026-06-22

### Internal

- update test project usings to use Microsoft.Extensions.TimeProvider.Testing

## v2.1.3-preview.1 - 2026-06-22

### Fixed

- update conventions for async handling and error management

### Internal

- promote to stable v2.1.2
- update changelog for v2.1.2
- update workflow names and descriptions for clarity; streamline package references and usings
- remove NSubstitute references from project configuration and package lock
- simplify pull request template by removing checklist and clarifying additional notes section

## v2.1.2 - 2026-06-20

See prereleases below.

## v2.1.2-preview.6 - 2026-06-20

### Fixed

- remove package self-reference to vm2.TestUtilities in test projects

## v2.1.2-preview.5 - 2026-06-19

### Internal

- sync CONVENTIONS.md

## v2.1.2-preview.4 - 2026-06-18

### Fixed

- drop TOC from AI docs - they don't need it

## v2.1.2-preview.3 - 2026-06-17

### Internal

- update Copilot instructions and add CLAUDE context documentation

## v2.1.2-preview.2 - 2026-06-15

### Internal

- sync, no code changes
- Bump the minor-and-patch group with 1 update
- AI files; etc.; update dependencies; other small discrepancies
- rename (capitalization) of RefreshLockFiles.yaml

## v2.1.2-preview.1 - 2026-06-11

### Internal

- promote to stable v2.1.1
- update changelog for v2.1.1
- changed comments and UI for clarity
- update cache-pattern description for clarity

## v2.1.1 - 2026-06-10

See prereleases below.

## v2.1.1-preview.2 - 2026-06-09

### Fixed

- correct spelling of 'local_variable' in naming rules and add BenchmarkArtifacts to .gitignore

## v2.1.1-preview.1 - 2026-06-09

### Internal

- promote to stable v2.1.0
- update changelog for v2.1.0
- update dependencies

## v2.1.0 - 2026-06-08

See prereleases below.

## v2.1.0-preview.1 - 2026-06-08

### Added

- add max generation collection thresholds to CI environment variables

### Internal

- update Microsoft.Testing.Extensions.CodeCoverage to version 18.8.0

## v2.0.3-preview.1 - 2026-06-06

### Fixed

- streamline the dev. environment for multi-OS/multi-IDE and for consistent configuration of AI
- remove trailing newline from file header template

### Internal

- promote to stable v2.0.2
- update changelog for v2.0.2
- update comment for text file normalization in .gitattributes
- update commit prefix for consistency in changelog and configuration files
- add repo-specific package versions

## v2.0.2 - 2026-05-29

See prereleases below.

## v2.0.2-preview.3 - 2026-05-29

### Internal

- sync with diff-shared
- update dependencies
- disable AOT

## v2.0.2-preview.2 - 2026-05-28

### Fixed

- ensure consistent line endings in .gitattributes and update project settings for AOT compatibility

## v2.0.2-preview.1 - 2026-05-27

### Fixed

- update regex options for project type detection in Directory.Build.props
- simplify condition for IsProductProject in Directory.Build.props

### Internal

- promote to stable v2.0.1
- update changelog for v2.0.1

## v2.0.1 - 2026-05-26

See prereleases below.

## v2.0.1-preview.1 - 2026-05-26

### Fixed

- update after Copilot comment

### Internal

- promote to stable v2.0.0
- update changelog for v2.0.0

## v2.0.0 - 2026-05-26

See prereleases below.

## v2.0.0-preview.1 - 2026-05-26

### Internal

- promote to stable v1.5.2
- update changelog for v1.5.2

## v1.5.2 - 2026-05-25

See prereleases below.

## v1.5.2-preview.3 - 2026-05-25

### Fixed

- simplify AoT property group and update comment for package references

## v1.5.2-preview.2 - 2026-05-25

### Fixed

- disable AoT, refactor Directory.Build.props

## v1.5.2-preview.1 - 2026-05-21

### Fixed

- correct wording in CI warning message and conventions documentation

### Internal

- promote to stable v1.5.1
- update changelog for v1.5.1

## v1.5.1 - 2026-05-21

See prereleases below.

## v1.5.1-preview.3 - 2026-05-21

### Internal

- sync with diff-shared.sh
- fix typo in conventions for merge or copy action

## v1.5.1-preview.2 - 2026-05-20

### Internal

- update Copilot instructions header for vm2.TestUtilities

## v1.5.1-preview.1 - 2026-05-19

### Internal

- promote to stable v1.5.0
- update changelog for v1.5.0
- remove Microsoft.Extensions.Hosting package references

## v1.5.0 - 2026-05-18

See prereleases below.

## v1.5.0-preview.1 - 2026-05-18

### Added

- add telemetry opt-out and first-time experience skip for .NET CLI
- add NSubstitute package reference to project files

### Internal

- sync with diff-shared
- Bump the minor-and-patch group with 13 updates
- diff-shared
- update Microsoft.NET.ILLink.Tasks to version 10.0.8
- Bump the minor-and-patch group with 1 update
- update SDK version to 10.0.300 and bump Microsoft.NET.ILLink.Tasks to 10.0.8

## v1.4.7-preview.2 - 2026-04-30

### Fixed

- change the dependabot's commit message prefix

## v1.4.7-preview.1 - 2026-04-30

### Fixed

- commit prefix

### Internal

- promote to stable v1.4.6
- update changelog for v1.4.6

## v1.4.6 - 2026-04-29

See prereleases below.

## v1.4.6-preview.1 - 2026-04-29

### Internal

- promote to stable v1.4.5
- update changelog for v1.4.5
- update CI workflow to use centralized input gathering action, update CONVENTIONS.cs
- update CI configuration variables for improved flexibility
- update CI configuration to include TEST_PROJECTS and BENCHMARK_PROJECTS variables

## v1.4.5 - 2026-04-24

See prereleases below.

## v1.4.5-preview.3 - 2026-04-24

### Fixed

- update changelog templates to improve formatting and consistency

### Internal

- clean-up changelog formatting

## v1.4.5-preview.2 - 2026-04-22

### Fixed

- rewrite CHANGELOG to remove invalid/duplicate prerelease sections and correct mislabeled v1.3.1 entries

## v1.4.5-preview.1 - 2026-04-22

### Internal

- add shared conventions document for vm2 packages for claude
- diff-shared

## v1.4.4 - 2026-04-14

### Internal

- add workflow to refresh NuGet lock files
- update dependencies
- update dependencies

## v1.4.3 - 2026-04-14

### Internal

- sync round-3 changelog templates

## v1.4.2 - 2026-04-13

See prereleases below.

## v1.4.2-preview.1 - 2026-04-13

### Fixed

- update commit parser for documentation messages in changelog

### Internal

- refresh repo scaffolding and changelog templates

## v1.4.1 - 2026-04-13

See prereleases below.

## v1.4.1-preview.2 - 2026-04-12

### Fixed

- add support for .slnx files

## v1.4.1-preview.1 - 2026-04-12

### Internal

- Clean-up
- enable both doc and docs in CHANGELOG.md
- update changelog
- promote to stable v1.4.1
- update changelog for v1.4.1

## v1.4.0 - 2026-04-11

See prereleases below.

## v1.4.0-preview.1 - 2026-04-11

### Added

- add TestBase class for enhanced test output handling and Fluent Assertions integration

### Fixed

- update git-cliff template for v2.x compatibility
- add spacing for better readability in changelog template

### Internal

- update DisableTestingPlatformServerCapability condition for Visual Studio builds
- improve documentation in TestBase class and update usings for FluentAssertionsExtensions
- enhance class summary for TestUtilities with detailed description of utility methods

## v1.3.1 - 2026-04-10

### Internal

- promote to stable v1.3.1
- update changelog for v1.3.1

## v1.3.1-preview.1 - 2026-04-10

### Internal

DevOps changes only.

## v1.3.0 - 2026-03-24

See prereleases below.

## v1.3.0-preview.4 - 2026-03-24

### Internal

DevOps changes only.

## v1.3.0-preview.3 - 2026-03-23

### Internal

DevOps changes only.

## v1.3.0-preview.2 - 2026-03-23

### Internal

DevOps changes only.

## v1.3.0-preview.1 - 2026-03-23

### Internal

DevOps changes only.

## v1.2.2 - 2026-02-11

See prereleases below.

## v1.2.1 - 2026-02-05

See prereleases below.

## v1.2.0 - 2026-02-04

See prereleases below.

## v1.1.0 - 2026-01-30

See prereleases below.

## v1.0.3 - 2026-01-16

See prereleases below.

## v1.0.2 - 2025-12-31

### Fixed

- Refine Release workflow trigger/conditions and packaging inputs (PACKAGE_PROJECTS and tag regex).
- Add reason input/logging for manual releases and tidy release/pre-release workflow formatting.

## v1.0.2-preview.20251231.4 - 2025-12-31

### Fixed

- Correct prerelease artifact key handling; align prerelease/release workflow references.
- Add ClearCache workflow and supporting CI/prerelease jobs for cache hygiene.

## v1.0.1 - 2025-12-27

### Changed

- Update stable release workflow reference to the latest vm2.DevOps commit hashes.

## v1.0.1-preview.20251227.11 - 2025-12-27

### Added

- Reason input and logging for manual pre-release and release runs.

## v1.0.0 - 2025-12-27

### Added

- Initial stable release tag aligned with release workflow updates.

## v0.1.0-preview.20251226.10 - 2025-12-26

### Changed

- Refresh workflow references, secrets wiring, and dispatch inputs; ensure README paths in packing.

## v0.1.0-preview.20251226.6 - 2025-12-26

### Added

- Workflow scaffolding (CI, prerelease, release) with GitHub/NuGet publishing support.
- Integration with vm2.DevOps reusable actions and initial repository split from vm2.DevOps.

## v0.1.0-preview.20251226.3 - 2025-12-26

### Added

- Initial CI build/test/benchmark workflow and prerelease wiring.

## Usage Notes

> [!TIP] Be disciplined with your commit messages and let git-cliff do the work of updating this file.
>
> **Added:**
>
> - add new features here
> - commit prefix for git-cliff: `feat:`
>
> **Changed:**
>
> - add behavior changes here
> - commit prefix for git-cliff: `refactor:`
>
> **Fixed:**
>
> - add bug fixes here
> - commit prefix for git-cliff: `fix:`
>
> **Performance**
>
> - add performance improvements here
> - commit prefix for git-cliff: `perf:`
>
> **Removed**
>
> - add removed/obsolete items
> - commit prefix for git-cliff: `revert:` or `remove:`
>
> **Security**
>
> - add security-related changes
> - commit prefix for git-cliff: `security:`
>
> **Internal**
>
> - add internal changes here
> - commit prefix for git-cliff: `refactor:`, `docs:`, `style:`, `test:`, `tests:`, `chore:`, `ci:`, `build:`
>

## References

This format follows:

- [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
- [Semantic Versioning](https://semver.org/)
- Version numbers are produced by [MinVer](./ReleaseProcess.md) from Git tags.
