# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.14.0] - 2026-12-24

### Changed

- BREAKING: Extracted built-in targets (`git`, `npm`, `bun`, `deno`, `jsr`, `vsce`, `yarn`, `yarn-classic`) into dedicated packages (`@view-ignored/target-*`).
- `view-ignored` is now target-agnostic and exports the core `Target` interface via `view-ignored/target` and `view-ignored`.
- Export `PatternSpec` and `RuleMatchKind` as standard enums for TypeScript compatibility with `verbatimModuleSyntax`.
- Export `extractorUtils` and `extglob` from `view-ignored/patterns` to facilitate custom target and manifest extractor implementations.

### Removed

- Removed `view-ignored/targets` export subpath.
- Removed target-specific unit and packlist test suites (moved to their respective target plugin packages).

## [0.13.2] - 2026-10-09

- Reduce package size (no output minification when building) for readability.
- Move `vign-diff` CLI utility out of public space into `scripts/vign-diff.ts` as an internal tool.
- Optimize matching performance and memory by eliminating closure and option allocations during synchronous rule evaluation and dirent walking.
- Optimize JSON property key matching in `scanJsonRuleRanges` and `findJsonKeyRange` via fast byte-level comparisons on package manifest buffers.

## [0.13.1] - 2026-10-05

- Return `RuleMatchKind.external` with `source` and `range` for file-sourced internal rules.
- Fix `launchExtractor` in `resolveSources.ts` where root-only extractors with `./` paths (like `./.vscodeignore`) mistakenly enabled `inverted: true` mode.
- Remove `.gitignore` from VSCE target extractors as VSCE extension packaging strictly uses `.vscodeignore`.

## [0.13.0] - 2026-10-04

- BREAKING CHANGE: Remove `skipInternal` option (directory traversal now always operates in non-skipping mode).
- BREAKING CHANGE: Remove `totalFiles` and `totalDirs` from `Total` and add `totalMatchedDirs`.
- Parse Git index files (.git/index versions 2, 3, and 4) in Git target to unignore tracked files and directory ancestors.
- Port glob matcher from `picomatch` to `zeptomatch`.
- Add extglob pattern parsing support for glob pattern compilation and package manifest target extraction.
- Introduce `PathMap` for `MatcherContext.paths` to support memory-efficient parent directory match fallback via `.dirs`.
- Expose matched `Rule` reference on `RuleMatch` (`rule?: Rule`) and collect `matchedRules: Set<Rule>` in `MatcherContext`.
- Add `range?: [number, number]` byte offset range tracking for `GlobRule` and `CustomRule`.
- Add `scanJsonRuleRanges` and `findJsonKeyRange` pattern helpers.
- Add `Source.spec`.
- Add `.git` `SkipRule` to all targets to skip `.git` directory traversal.
- Export pattern and target types from `src/index.ts` and simplify `FsAdapter` to `Pick<typeof fs>`.
- Fix `walk.ts` directory pruning to ensure subdirectories are only skipped when explicitly ignored.
- Skip traversing explicitly excluded directories per wildmatch pathname spec in directory walker.
- Fix Git target ignore file aggregation to preserve and combine rules from both `.git/info/exclude` and global `core.excludesfile`.
- Improve target rules and manifest path handling for Bun and Yarn Classic.
- Remove `packageJsonExtractor` from `VSCE` target so `package.json`'s `files` array is not wrongly used to exclude extension files.
- Refine `wildmatch` pattern prefix/suffix handling and `gitignore` escape sequence parsing.
- Parallelize `Git.init` configuration and branch file reading pipeline.
- Optimize single-pattern list compilation in `patternListCompile` and `wildmatchCompile` by skipping duplicate secondary `RegExp` allocations for 1-pattern rules.
- Remove stale `WeakMap` caches in `git` target initialization and `gitConfig` parsing to ensure configuration reads always evaluate live disk state.
- Improve `vign-diff` CLI handling for VSCE target, adding `no-dependencies` command set and stripping CLI status/info output.
- Align command set resolution and header titles in `vign-diff` CLI for inverted modes (`--invert` and `--invert 2`) across all targets.
- Move `Mopsgamer/view-ignored` to `view-ignored/view-ignored` + all related repos.

## [0.12.3] - 2026-08-22

- Minimize README.md and create GitHub Wiki.
- Handle mid-flight `AbortSignal` cancellation during directory scanning and source resolution.
- Fix Bun's rule case-sensitivity mistake.
- Optimize package resolution checks during NPM, Yarn, and Bun directory scans by skipping redundant `package.json` reads inside `node_modules`.

## [0.12.2] - 2026-08-21

- Implement Git's spec-compliant matcher.
- Public function signatures changes:
  - `patternListCompile(options: PatternCompileOptions & { list: PatternList }): PatternListCompiled | null` - Updated return type to `PatternListCompiled | null` and added optional `spec?: PatternSpec` to options.
  - `resolveNegatable(pattern: string, invert: boolean, reuse?: GlobRule): GlobRule` - Removed unused `_options?: PatternCompileOptions` parameter.
  - `wildmatchCompile(options: PatternCompileOptions & { list: PatternList }): PatternListCompiled` - Added new exported function to compile wildmatch pattern list.
- Added `PatternSpec` enum (`gitignore`, `npmignore`)
- Added `PatternListCompiled` type.
- Do not ignore `.DS_Store` automatically.
- Handle Classic Yarn correctly (dotignore files).

## [0.12.1] - 2026-08-15

- Allow `ScanOptions.within` to accept file paths and arrays of file or directory paths.
- Allow `matcherContextAddPath` and `matcherContextRemovePath` to accept arrays of paths.
- Support Git's `core.ignorecase` configuration option for dynamic case-insensitive matching of ignore rules.
- Improve performance and memory usage of directory scanning and walking algorithm.
- Optimize internal `walk.ts` matching loops and `scanParallel.ts` parallel walks.
- Clean up control flow, flatten nested loops, and refactor manifest parsing error handling.
- Clarify and enhance JSDoc documentation of public APIs and options.

## [0.12.0] - 2026-08-08

- Add `SkipRule` to support skipping directory scanning and
  merging a custom `MatcherContext` returned by the rule.
- Drop `PatternCache` and `patternCompile`. Use `patternListCompile`.
- Fix `skipInternal: true` with `inverted: true` should skip folders.
- Replace `Buffer` with `Uint8Array`.
- Add browser output test.
- Rename `Rule.pattern`, `PatternCache.patternContext` to `list`.
- Add `CustomRule`. Split `Rule` into `GlobRule` and `CustomRule`.
- Fix `match.ignored`. Were always false.
- `invert` now supports the value `2`, which enables all paths.
- `Source.rules` is now an array of rules.
- `resolveNegatable` is now less low-level.
  Now it tries to add a compiled pattern to `Rule`.
- Add `vign-diff` CLI utility for hunting bugs.
- Renamed `fastInternal` and `fastDepth` to `skipInternal` and `skipDepth`.
- Allow comments in Deno and JSR manifests for the `json` extension.
- Add `ScanBrowserOptions`.
- Fix `.git/info/exclude` by implementing `InternalRules`.
- Removed `extractGitignoreNocase` and similar functions.
  Added `extractGitignoreRules` and other `Rules` methods.
- Fixed `matcherContextAddPath` and `matcherContextRemovePath`.
  It makes watching stable enough, but we won't add `watch`.
  Use `chokidar` instead of Node's built-in watching,
  as the latter is complete garbage, unless you want to.
  IDEs can provide their own watching API - you can use them.

## [0.11.1] - 2026-05-23

- Fix `EventTarget` types. Bun was polluting prod types.
- Fixed outdated README examples.
- Requires Node 22. Same for v0.11.0.

## [0.11.0] - 2026-05-20

- Performance improvements.
- Added callback API.
- Changed walker APIs to avoid `ctx: MatcherContext` patching.
- Rename `Source.pattern` to `Source.rules`.
- Remove ctx option from some walker methods to allow complete concurrency.
- Removed `arktype`.
- `MatcherStream` extends `EventTarget` instead of Node's `EventEmitter`.

## [0.10.1] - 2026-03-20

- Optimized matching logic by using short-circuit string checks.
- Migrated from `minimatch` to `micromatch` for faster glob evaluation.
- Changed `re` property from `RegExp` to `{ test(str: string): boolean }`
  to support optimized non-regex matching.

## [0.10.0] - 2026-03-02

- Implemented concurrent directory traversal to improve performance during file discovery.
- Removed closures from the API to improve memory efficiency.
- Add `InitState.target`.
- Move `PatternFinderOptions.root` to `Target.root`.
- Move `SignedPatternIgnoresOptions.internal` to `Target.internalRules`.
- Rename `SignedPatternIgnoresOptions` -> `RuleTestOptions`.
- Rename `SignedPatternMatch` -> `RuleMatch`.
- Rename `MatchBase*` -> `RuleMatchBase*`.
- Rename `SignedPattern` -> `Rule`.
- Rename `signedPatternIgnores` -> `ruleTest`.
- Rename `signedPatternCompile` -> `ruleCompile`.
- Rename `PatternMinimatch` -> `PatternCache`.
- Rename `patternMinimatchTest` -> `patternCacheTest`.
- Rename `Pattern` -> `PatternList`.
- Rename `patternCompile` -> `patternListCompile`.
- Rename `stringCompile` -> `patternCompile`.
- Rename `sourcePushNegatable` -> `resolveNegatable`.

## [0.9.1] - 2026-02-28

- Add `MatchKind`.
- Add `SignedPatternMatch` bases.
- Fix `extractJsrJson(c)` source population.
- Remove `PatternMatcher`.

## [0.9.0] - 2026-02-24

- Improve the logic for signed patterns.
  From now on, they are not truly signed patterns,
  but rather positive patterns with the "inverted" property.
  You can use an array to represent complex logic.
- For the "missing-source" case, include the paths.
- Respect `package.json` `main` value
  when determining which files Bun should ignore.
- Validate `package.json` for Deno, NPM, VSCE and classic Yarn.

## [0.8.1] - 2026-02-15

- Add Bun target.
- Add Deno target.
- Remove the "deno.json(c)" extractor JSR.

## [0.8.0] - 2026-02-14

- Add more patterns for NPM (npm-packlist, main),
  VSCE (vscode-vsce, main), Yarn (berry, main).
- Add `YarnClassic` (yarn, main).
- Add `nocase` option.
- Add `stringCompile(string, context, {nocase})`.
- Add `Target.init?(InitState)`.
- Add `MatcherStream.start()`.
- Fix secondary "dirent" emit for directories (overriding event).
- Improve performance by 60 percent by reimplementing internal path conversions.

## [0.7.1] - 2026-02-11

- Add `signal` option for `Target.ignores` and `resolveSources`.

## [0.7.0] - 2026-02-11

- Ignore for "missing-source".
- Change "since" from `0.0.6` to `0.6.0`.
- Provide source value for "no-match", "broken-source", "invalid-pattern".
- Provide pattern and error values for "invalid-internal-pattern".

## [0.6.0] - 2026-02-10

- Replaces the 0.5.x release, which was untested and non functional.
- Introduces improved APIs building on 0.5.x, including new scanning options
  such as `within`, `fastInternal`, `fs`, and more.
- Node 18 support.

## [0.5.2] - 2025-12-15

- Disallow negative depth values.
- Use the `AbortSignal.throwIfAborted` method.
- Fix potentially broken `package.json` `files` pattern processing.
- Add `sourcePushNegatable` helper function.

## [0.5.1] - 2025-12-15

- Improve README targets section and jsdoc comments.
- Fix misleading docs.

## [0.5.0] - 2025-15-12

- BREAKING CHANGE: Rewrote the project.
- BREAKING CHANGE: The command-line tool has been removed, with no plans to add it back.
- Compiled using `@typescript/native-preview`.
- Updated dependencies and the manifest.

## [0.4.8] - 2025-12-08

- Fix maxDepth counting.
- Fix cli progress reporting.
- CWD is not reported anymore.
- Update yaml from 2.8.1 to 2.8.2.

## [0.4.7] - 2025-11-29

- Update dependencies.
- Implement concurrency correctly.
- Refactor.

## [0.4.6] - 2025-08-11

- Fixed incorrect interface implementation for `stream.run()`.
  This fix changes return type for this method
  from `void` to `Promise<DeepStreamDataRoot>`.
  Command-line now awaits this method, which
  fixes `--parsable` and some other related crashes.

## [0.4.5] - 2025-08-03

- Remove extra new line for cli output.
- Improve performance: faster `isMatch`.
- Fix directory edge case: `scripts` now matches `scripts/run.ts`.
- Fix jsonc and manifest validation for jsr. Add test.

## [0.4.4] - 2025-07-09

- Update README.
- Fix boolean cli options.
- Use ora instead of listr2.

## [0.4.3] - 2025-07-07

- Fix negative matching.

## [0.4.2] - 2025-07-03

- Add jsr target.

## [0.4.1] - 2025-07-02

- Update dependencies.
- Do not export internal API.
- Emit to `out`, not `out/src`: package.json not duplicated. Add visible type
  exports.
- Move to `node --test` from `mocha`.
- Move to `eslint` from `xo`.
- Move to Bun from PNPM.

## [0.4.0] - 2025-06-18

- Update dependencies.
- Lint.
- Changed `TargetIcon` type.
- Fixed `ScannerMinimatch.pattern` recursion.

## [0.3.2] - 2024-10-11

- Fix `Cannot find module '../../package.json'`.

## [0.3.1] - 2024-10-11

- Update dependencies.
- Git line endings: lf.

## [0.3.0] - 2024-10-10

- Code linting: move from eslint to xo.
- Changed cli output.
- API Changes.
- Changes for configuration properties. Removed color property (color level).

## [0.2.2] - 2024-08-20

- Fix the cli.

## [0.2.1] - 2024-08-12

- Fix hierarchy loop exit first iteration.
- Fix main field (package.json).

## [0.2.0] - 2024-08-10

- Refactor, add more stuff: changes for the command-line and API.
- Change project structure: move 'lib' -> 'out/src'
- Implement command-line `--plugins`, `--depth` and `--show-sources` options.

## [0.1.1] - 2024-07-14

- Add jsdocs everywhere.
- Add `FileInfo.isIncludedBy`.
- `FileInfo.ignored` is now a getter.

## [0.1.0] - 2024-07-04

- Changed binding api.
- Updated README.

## [0.0.2] - 2024-07-03

- Added 'LICENCE.txt'.
- Added repo links for 'package.json'.

## [0.0.1]

Initial `view-ignored` release.

- API - need more jsdoc comments.
- API for Browser - `fs` and `path` required.
- Cli throught `viewig` and `view-ignored` - command-line client with config and
  scan commands.
- Plugin system - unsupported cli, bad binding api (public Map variable and
  functions).
