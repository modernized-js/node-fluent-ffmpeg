# Changelog

All notable changes to `@modernized/fluent-ffmpeg` are documented here. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); the project follows [Semantic Versioning](https://semver.org/).

From **1.0.0** onward the public API is considered stable and strict SemVer applies — any breaking change (including type-only breaking changes) gets a major bump. The `0.x` releases (through `0.1.5`) used a relaxed convention where upstream bug fixes that corrected already-broken behaviour were treated as `fix` rather than `BREAKING`; those notes are preserved verbatim in their version sections below for historical accuracy.

## [Unreleased]

## [1.0.4] - 2026-12-05

### Fixed

- **`getAvailableFilters()` works with ffmpeg 8** (#83, closes #82). ffmpeg 8.0 removed the "Command support" flag column from `ffmpeg -filters` rows (`fftools/opt_common.c` `show_filters()` prints `" %c%c%c %-17s …"` in n7.1.1 and `" %c%c %-17s …"` in n8.0.1), and the parser required three flag columns, so the filter table came back empty. The flag prefix is now stripped by its own expression with the third flag optional, before the name / pads / description are matched. On ffmpeg 7 the parsed table is unchanged: the full `ffmpeg -filters` output of 7.1.1 (444 rows) parses identically with the old and new parsers.
- **`which` is back on `^6.0.1`** (#85). The 2026-09-25 dependency update (#79) had raised it to `^7.0.0`, whose `engines.node` (`^22.22.2 || ^24.15.0 || >=26.0.0`) is narrower than this package's `>=22`: on Node 22.9–22.22.1 or 24.0–24.14, npm warns and yarn v1 refuses to install. That change was never published (`1.0.3` ships `^6.0.1`); this release keeps it that way. The resolver API used in `lib/utils.ts` is identical in which 6 and 7.

### Internal

- Routine dependency maintenance (#77, #79, #80, #81, #84): devDependencies refreshed (`@types/node`, `eslint`, `eslint-config-prettier`, `eslint-plugin-prettier`, `eslint-plugin-security`, `eslint-plugin-sonarjs`, `globals`, `prettier`, `tsx`, `typescript-eslint`), lockfile deduplicated, CI checkout hardened. TypeScript held at `^6.0.3`. Runtime dependencies are unchanged from `1.0.3` (`which ^6.0.1`).
- jscpd and knip added as warn-only duplication / dead-code scanners (#78).
- `parseFiltersOutput` is exported from `lib/capabilities.ts` and covered for both row formats by `test/capabilities-filters.test.ts` without an ffmpeg binary; it is not part of the package entry point.

## [1.0.3] - 2026-07-31

### Changed

- **`size()` no longer accepts a spec whose digits follow a word character.** The `WxH` and `Wx?` matchers are now anchored with `\b`, so `size('x099x9')` raises `Invalid size specified` instead of being silently parsed as `099x9`. The documented forms — `'640x480'`, `'640x?'`, `'?x480'`, `'50%'` — are unaffected, as is any spec that starts at a non-word character. The unanchored matchers rescanned from every offset, which is quadratic in the length of the spec; `\b` pins the start and matches how the neighbouring percent matcher was already written.

### Internal

- Routine devDependency refresh (#76): `@types/node` 26.1.1 → 26.1.2, `eslint` 10.7.0 → 10.8.0, `eslint-plugin-sonarjs` 4.0.3 → 4.2.0, `globals` 17.7.0 → 17.8.0, `prettier` 3.9.5 → 3.9.6, `typescript-eslint` 8.64.0 → 8.65.0. TypeScript deliberately held back. No runtime dependencies changed.
- The sonarjs bump moved `super-linear-regex` into its `recommended` set, which flagged the ffmpeg output parsers in `lib/capabilities.ts`. Two ambiguities were removed: the redundant trailing `$` after the description group (every caller splits on line breaks first, so `(.*)` already ends the match) and `formatRegexp`'s `[d ]?\s+`, where the optional device-flag column and the separator both matched a space. The latter became `d? {1,2}`, sized against the three layouts ffmpeg emits — `-devices` 2-column rows (` D  lavfi`), `-formats` 3-column rows (` D   3dostr`), and `-formats` device rows (` D d lavfi`). Equivalence with the previous patterns was verified differentially over real ffmpeg 7.x capability output, the parity fixtures, and 200k fuzz inputs; the parsed results are identical.

## [1.0.2] - 2026-07-16

### Internal

- Routine devDependency refresh (#74): `@types/node` 25.9.3 → 26.1.1, `eslint` 10.5.0 → 10.7.0, `globals` 17.6.0 → 17.7.0, `prettier` 3.8.4 → 3.9.5, `tsx` 4.22.4 → 4.23.1, `typescript-eslint` 8.61.1 → 8.64.0. No runtime dependencies changed; published package contents are identical to `1.0.1`.

## [1.0.1] - 2026-06-17

### Internal

- Routine devDependency refresh (#72): `@types/node` 25.6.2 → 25.9.3, `eslint` 10.3.0 → 10.5.0, `eslint-plugin-prettier` 5.5.5 → 5.5.6, `eslint-plugin-security` 4.0.0 → 4.0.1, `prettier` 3.4.2 → 3.8.4, `tsx` 4.19.2 → 4.22.4, `typescript-eslint` 8.20.0 → 8.61.1. No runtime dependencies changed; published package contents are identical to `1.0.0`.

## [1.0.0] - 2026-05-18

First stable release. **No code changes since `0.1.5`** — this release promotes the surface that shipped through the `0.1.x` line to a stable, SemVer-guaranteed API.

The cumulative public surface as of `1.0.0` is the sum of every `0.1.x` entry below, notably:

- The full chainable `FfmpegCommand` API mirrored after the original `@types/fluent-ffmpeg` (DefinitelyTyped), re-implemented in TypeScript.
- Typed event channels: `start`, `progress`, `stderr`, `codecData` (variadic — one `InputInfo` per input), `error` (err typed as the exported `ReportingError`, carrying optional `inputStreamError` / `outputStreamError`), `filenames`, `end`.
- Exported types consumers can import by name: `ReportingError`, `PipeOptions`, `ArgValue`, `FfmpegCommandThis`, the `Ffprobe*` family, the capability-info records (`CodecInfo` / `EncoderInfo` / `FormatInfo` / `FilterInfo`), `ScreenshotsConfig`, `FfmpegCommandOptions`, and the rest of `lib/types.ts`.
- Constructor `skipMetadata` option; per-input `durationInput()` / `setInputDuration()`.
- All upstream bug-fix parity through [fluent-ffmpeg#1131](https://github.com/fluent-ffmpeg/node-fluent-ffmpeg/pull/1131) / [#928](https://github.com/fluent-ffmpeg/node-fluent-ffmpeg/pull/928) / [#1017](https://github.com/fluent-ffmpeg/node-fluent-ffmpeg/pull/1017) / [#1301](https://github.com/fluent-ffmpeg/node-fluent-ffmpeg/pull/1301) and the earlier #37–#54 set.

Consumers already on `0.1.5` can upgrade to `1.0.0` with no code or type changes.

## [0.1.5] - 2026-05-12

### Fixed

- **Scientific-notation in `seekInput` / `setStartTime` / `durationInput` / `setInputDuration` / `seek` / `seekOutput` / `duration` / `setDuration` / `withDuration`.** A numeric argument that JavaScript stringifies to scientific notation (e.g. `duration(1e-7)` → `'1e-7'`) was passed verbatim to ffmpeg, which rejects the form. Numeric inputs now flow through a new `utils.formatNumberForCall()` helper (built on `Intl.NumberFormat('en-US', { useGrouping: false, maximumFractionDigits: 10 })`) so the argv token is always a fixed-point string. Mirrors upstream [fluent-ffmpeg#1131](https://github.com/fluent-ffmpeg/node-fluent-ffmpeg/pull/1131). **De facto behaviour change**: the internal option list now always stores these args as `string` (e.g. `['-t', '10']`) instead of preserving the input `number` (`['-t', 10]`). The eventual ffmpeg argv is unchanged (both forms become `'10'` at spawn time); only consumers that introspect `cmd._inputs[i].options.get()` or `cmd._getArguments()` and assert on the element type see the difference.
- **`-loglevel +level` blocked the `progress` event.** When the user added `-loglevel +level`, every stderr line gained a `[info]` / `[warning]` / `[error]` prefix and `parseProgressLine` rejected the whole line (the leading bracketed token has no `=`). The parser now strips a leading `[<level>]` prefix before key=value splitting, so `progress` events fire under that loglevel too. Mirrors upstream [fluent-ffmpeg#928](https://github.com/fluent-ffmpeg/node-fluent-ffmpeg/pull/928).
- **`filenames` event leaked the internal screenshot-pipeline array.** A consumer that stored or mutated the array received from `cmd.on('filenames', ...)` corrupted the in-flight screenshot generation. Emit a defensive `[...filenames]` copy. Mirrors upstream [fluent-ffmpeg#1017](https://github.com/fluent-ffmpeg/node-fluent-ffmpeg/pull/1017).
- **`codecData.audio_details` / `video_details` were `undefined` for inputs missing the corresponding stream.** Consumers destructuring `audio_details.length` (or similar) on an audio-only / video-only input crashed. Both arrays are now initialised to `[]` at `Input #N` time and replaced when their `Stream #N:M:` line matches. Mirrors upstream [fluent-ffmpeg#1301](https://github.com/fluent-ffmpeg/node-fluent-ffmpeg/pull/1301).

## [0.1.4] - 2026-05-11

### Fixed

- **Type declaration of `mergeToFile(target, tmpFolder?: string)` was a lie.** The implementation never had any `tmpFolder` handling — `mergeToFile`, `concatenate`, and `concat` are aliases for the same unified function that simply forwards its second argument to `output(target, options)` (which expects `PipeOptions`). Callers passing a tmpFolder string (e.g. `cmd.mergeToFile('out.mp4', '/tmp')`) were silently broken at runtime; the second argument was being treated as a `PipeOptions` object. The type now matches reality: `mergeToFile(target, options?: PipeOptions)`. **This is a type-only breaking change** for consumers relying on the old (incorrect) `tmpFolder?: string` signature; runtime behaviour is unchanged. If you actually need an upstream-style `mergeToFile` with intermediate-file semantics, that's a separate feature request.

### Changed

- **`FfmpegCommandThis._getArguments()` return type widened from `(string | number)[]` to `ArgValue[]`** (= `string | number | FilterSpec`) to reflect the implementation's actual return type. `_getArguments` is an internal `_`-prefixed method, but it's part of the exported `FfmpegCommandThis` interface, so this is a **type-only breaking change** for any consumer that explicitly typed an `_getArguments()` return as `(string | number)[]`. Runtime behaviour is unchanged — the implementation has always returned `ArgValue[]`; the previous narrower declaration was inaccurate. `ArgValue` was already exported from the public types module.

### Internal

- `FfmpegCommandPrototype` is now `Partial<FfmpegCommandThis>` instead of `Record<string, unknown>`. The 11 internal `applyXxx(proto: FfmpegCommandPrototype)` patch points across `lib/options/*.ts`, `lib/recipes.ts`, `lib/processor.ts`, `lib/capabilities.ts`, and `lib/ffprobe.ts` now type-check against the real method shapes declared on `FfmpegCommandThis`: typos in method names and signature mismatches between an alias chain and its interface declaration are caught at build time. No public API surface change — `FfmpegCommandPrototype` is not re-exported from the package entry point and was never user-facing. Eliminates one `as unknown as` cast at the prototype-assignment site in `lib/fluent-ffmpeg.ts`.
- Replaced remaining `Record<string, unknown>` and `string | unknown` parameter / return types in internal helpers with their real shapes: the `writeToStream` / `pipe` / `stream` and `mergeToFile` / `concat` / `concatenate` impls in `lib/recipes.ts` now declare `PipeOptions` instead of `Record<string, unknown>`; the `source` parameter of `resolvePercentTimemarks` and `replaceFilenameTokens` is now `string | Readable` instead of `string | unknown`; the structural `{ options: { find: (...) => unknown[] | undefined } }` parameters in `lib/capabilities.ts`'s `findUnavailableFormats` / `findUnavailableCodecs` now use the real `ArgList` shape so `find()` returns `ArgValue[] | undefined` directly. `PipeOptions` is now exported from `lib/types.ts` so internal modules can reference it (it was previously a non-exported `interface` only used inside the same file). No public API surface change; runtime behaviour unchanged.
- `OutputState.pipeopts` and the `addOutput` / `output` impl in `lib/options/output.ts` now declare `PipeOptions` instead of `Record<string, unknown>`. The `addOutput(target, pipeopts?: PipeOptions)` / `output(target?, pipeopts?: PipeOptions)` interface declarations on `FfmpegCommandThis` were already correct; the impl side was the looser one. Same `Record<string, unknown>` → `PipeOptions` cleanup as the recipes-side one above, applied to the central `output()` path.

## [0.1.3] - 2026-05-10

### Added

- **#53** — New chainable `durationInput(d)` (and its `setInputDuration(d)` alias) that mirrors the existing `seekInput(s)` / `setStartTime(s)` pair — applies `-t <duration>` to the **current input** rather than the global output. Lets consumers express the canonical multi-input pattern `ffmpeg -t N -ss S -i input1 -t N -ss S -i input2 …`. Mirrors upstream [fluent-ffmpeg#1247](https://github.com/fluent-ffmpeg/node-fluent-ffmpeg/issues/1247). The existing output-side `.duration()` is unchanged. (#56)
- **#54** — New `skipMetadata: true` option on `FfmpegCommand` constructor that suppresses the background ffprobe metadata fetch. For remote URL inputs, this avoids the duplicate HTTP probe that fluent-ffmpeg otherwise issues (one ffprobe + one ffmpeg = two GETs to the same resource); useful for large files, slow networks, or metered bandwidth. `progress.percent` is unavailable when set. Mirrors upstream [fluent-ffmpeg#1191](https://github.com/fluent-ffmpeg/node-fluent-ffmpeg/issues/1191). (#57)

### Fixed

- **#43** — `resolveBundledPresetsDir()` no longer crashes with `ReferenceError: __dirname is not defined` when a downstream tool (SvelteKit / Vite SSR / esbuild ESM mode) re-emits the compiled CJS as part of an ESM bundle. Falls back to the relative `'presets'` string in that case, so module load succeeds and preset resolution surfaces the existing error path. Mirrors upstream [fluent-ffmpeg#1283](https://github.com/fluent-ffmpeg/node-fluent-ffmpeg/issues/1283). (#48)
- **#37** — `formatRegexp` now consumes the optional 3rd `[d ]?` flag column emitted by ffmpeg for virtual / device demuxers (`lavfi`, `gdigrab`, `iec61883`, …). `inputFormat('lavfi')` no longer raises _"Input format lavfi is not available"_. Mirrors upstream [fluent-ffmpeg#1282](https://github.com/fluent-ffmpeg/node-fluent-ffmpeg/issues/1282) / [#1262](https://github.com/fluent-ffmpeg/node-fluent-ffmpeg/issues/1262). (#45)
- **#38** — `inputOptions` (`-headers`, `-rtsp_transport`, `-allowed_extensions`, …) are now forwarded to the ffprobe sidecar via a new `buildFfprobeArgv()` helper, so the duration probe no longer silently 401s on auth-protected URLs / RTSP feeds and `progress.percent` works for those inputs. Mirrors upstream [fluent-ffmpeg#1146](https://github.com/fluent-ffmpeg/node-fluent-ffmpeg/issues/1146). (#45)
- **#39** — `setFfmpegPath` / `setFfprobePath` now invalidate the cached capability tables (`codecs` / `encoders` / `formats` / `filters`) so a second run after a path swap re-probes the new binary instead of trusting stale data. `setFfmpegPath` additionally clears an auto-derived `ffprobePath` (sibling-of-ffmpeg or `PATH` lookup) while leaving an explicit `setFfprobePath` value intact. Mirrors upstream [fluent-ffmpeg#1285](https://github.com/fluent-ffmpeg/node-fluent-ffmpeg/issues/1285). (#45)
- **#40** — `pipeOutputStream` now detaches its `close` / `error` listeners on `ffmpegProc.exit`. Consumers piping many short ffmpeg jobs into the same long-lived `Writable` (e.g. a `PassThrough` fed to a media server) no longer accumulate listeners and trip Node's `MaxListenersExceededWarning`. Mirrors upstream [fluent-ffmpeg#1129](https://github.com/fluent-ffmpeg/node-fluent-ffmpeg/issues/1129). (#46)
- **#41** — `extractProgress` now coerces `bitrate=N/A`, `size=N/A`, and any other non-finite parse to `0` instead of `NaN`. Common scenarios (output to pipe before first frame, copy codec, fragmented mp4, hardware encoders mid-keyframe) no longer render garbage in consumer progress UIs. Mirrors upstream [fluent-ffmpeg#1201](https://github.com/fluent-ffmpeg/node-fluent-ffmpeg/issues/1201). (#46)
- **#42** — `inputOptions(['-headers', 'Cookie: a=b'])` no longer splits the value on the embedded space. The heuristic now splits an array entry only when it has exactly 2 space-separated parts AND the first part starts with `-` (preserving the legacy preset shape `'-me_method umh'`). Mirrors upstream [fluent-ffmpeg#1151](https://github.com/fluent-ffmpeg/node-fluent-ffmpeg/issues/1151). (#47)

### Changed

- **De facto behaviour change for `inputOptions` / `outputOptions` array form** (bug-fix direction; see #42): array entries shaped like `[..., 'value with space']` where the value does NOT start with `-` are now passed verbatim instead of being split. Function signatures are unchanged; only the observable argv changes, and only in the direction of "broken → correct". The legacy preset shape (`outputOptions(['-me_method umh', '-subq 5'])`) and the positional vararg shape (`inputOptions('-headers', 'Cookie: a=b')`) are unaffected.
- `extractProgress` now uses `parseFloat` uniformly (via a new `numericFieldOrZero` helper) where it previously used `parseInt` for `frames` / `currentFps` / `targetSize`. `ProgressReport` types these as plain `number` (no integer contract), so a value like `fps=29.97` now reports `29.97` instead of `29` — strictly more accurate.

### Internal

- `lib/capabilities.ts`, `lib/ffprobe.ts`, and `lib/options/custom.ts` switched from `export = applyX` to `export default applyX` so named helpers (`parseFormatsOutput`, `buildFfprobeArgv`, `flattenOptions`) can coexist for unit-test consumption. The internal consumer in `lib/fluent-ffmpeg.ts` continues to work unchanged via `esModuleInterop`. No public API impact.

## [0.1.2] and earlier

Pre-existing releases are not retroactively documented; this changelog starts with the unreleased changes above.
