# Changelog

## Xcode 27.3 RC (27C47)

**Added tools:** `GetCodeCoverage`, `LocalizationStatus`, `StringCatalogReadMetadata`, `StringCatalogWriteStrings`, `XcodeMessageSend`

**Removed tools:** `XcodeGlob`, `XcodeGrep`, `XcodeLS`, `XcodeMV`, `XcodeMakeDir`, `XcodeRead`, `XcodeUpdate`, `XcodeWrite`

**Renamed tools:** `StringCatalogContext` → `StringCatalogTranslationContext`, `StringCatalogEdit` → `StringCatalogWriteTranslation`

**Changed tools:** `AddEntitlement`, `AddInfoPlist`, `BuildProject`, `DeviceInteractionInstallAndRun`, `DeviceInteractionStartSession`, `DeviceInteractionStartWorkspaceSession`, `DeviceInteractionSynthesize`, `DocumentationSearch`, `GetBuildLog`, `GetConsoleOutput`, `GetCrashIssueLogs`, `GetFieldPerformanceIssueLogs`, `GetFileCompilerFlags`, `GetTargetBuildSettings`, `GetTestList`, `GetTopCrashIssues`, `GetTopFieldPerformanceIssues`, `InvokeDebuggerCommand`, `LocalizationPlanner`, `RenderPreview`, `RunAllTests`, `RunCodeSnippet`, `RunProject`, `RunSomeTests`, `StopProject`, `StringCatalogRead`, `UpdateFileCompilerFlags`, `UpdateTargetBuildSetting`, `XcodeListRunDestinations`, `XcodeListSchemes`, `XcodeListTargets`, `XcodeListTestPlans`, `XcodeListWorkspaces`, `XcodeNewTarget`, `XcodeOpenWorkspace`, `XcodeRM`, `XcodeRefreshCodeIssuesInFile`, `XcodeSwitchRunDestination`, `XcodeSwitchScheme`, `XcodeSwitchTestPlan`

The tool count goes from 54 to 51. Compared against 27.2 (27B52); the 27.3 betas were not tracked. The removed file tools have no replacement in the list; `XcodeRM` stays. Changed tools without their own section below change only through `workspaceIdentifier` and `_meta`.

### `workspaceIdentifier` is now required

Every tool that takes `workspaceIdentifier` now lists it in `required` (`XcodeCloseWorkspace` already did). From 27.0 through 27.2 it was optional, and omitting it targeted the current workspace. Breaking for clients that relied on that default if the schema is enforced.

The description now reads *"Identifies the target project or workspace directly when it has been opened without Xcode UI (e.g. workspace1). Acquire these identifiers with XcodeOpenWorkspace or XcodeListWorkspaces."* and no longer mentions the absolute-path form quoted under 27.0 RC.

### String Catalog tools

- The two renamed tools change nothing else apart from the rewording of two `StringCatalogTranslationContext` output descriptions.
- `StringCatalogRead` is retitled *"Read String Keys"* and reworked:
  - **Input:** required `targetLocaleIdentifier` and optional `requestedState` replaced by optional `locale` and `query`. `query` takes a bucket label: `translation.new`, `translation.needs_review`, `translation.translated`, `translation.machine_translated`, `translation.do_not_translate`, `extraction.extracted`, `extraction.manual`, `extraction.stale`, `validation.has_issues`, `validation.no_issues`. The `translation.` and `validation.` buckets need a `locale`; omit `query` to list every key.
  - **Output** (breaking): the four per-state counts, `nextStep`, `requestedState` and `totalForRequestedState` are removed, and `keys` becomes `stringKeys`. `stringKeys`, `filePath`, `total` and the existing `returnedCount` are required; `query` and `nextOffset` are optional. Keep paging while `nextOffset` is present.
  - The description no longer requires the `xcode-integration:translation-coordinator` skill.
- New `LocalizationStatus` returns counts only. Required `queryKind` (`translation`, `extraction` or `validation`); optional `filePath` for one catalog and `locale` for one language, otherwise the whole workspace and all locales. Its bucket labels are the ones `StringCatalogRead` takes as `query`.
- New `StringCatalogReadMetadata`: state, symbol name, source value and validation issues for up to 50 keys per call. Not for translating; points to `StringCatalogTranslationContext` for that.
- New `StringCatalogWriteStrings`: adds manual strings, changes metadata of existing strings, and removes strings, up to 50 keys per call across `strings` and `remove`. Never writes translations or variations; changing the source value of a translated string goes through `StringCatalogWriteTranslation`.

### `LocalizationPlanner`

- **Input:** required `targetLocaleIdentifier` (string) replaced by optional `targetLocaleIdentifiers` (array). Omit it or pass an empty array to build and sync all String Catalogs without adding a language.
- **Output** (breaking): `nextStep` removed; new required `localizableFiles`, grouped by project (`projectPath`, relative to the workspace's parent directory, and `files` with `path` and `targets`). `changesMade` is now a summary of the languages added and files prepared.
- The description now lists its steps: add the languages, build to extract strings, sync every String Catalog, and create catalogs for tables that lack one.

### Device interaction: simulators only

`DeviceInteractionStartSession`, `DeviceInteractionStartWorkspaceSession` and `DeviceInteractionSynthesize` no longer mention physical devices. `deviceIdentifier` drops ECID matching and now names a simulator. Both start-session tools drop the required output `deviceIsSimulator` (breaking for clients that read it). `DeviceInteractionSynthesize` lists a new use, *"Set hinge angle in degrees on foldable devices"*, in its description only.

### New tool: `GetCodeCoverage`

Reports code coverage from the most recent test result without running tests. Optional filters: `files` (path suffixes), `symbols` (substring match against fully qualified function names) and `target`. Returns `overallCoverage`, `summary`, `totalFiles`, `notFound`, `fullReportPath` and `resultBundlePath`.

### New tool: `XcodeMessageSend`

Sends a named message (a dot-path string) with an optional `params` object to Xcode and returns a JSON `response` or `error`. `message='messages.list'` lists the available messages, *"including Xcode actions routed through this interface."*

### `GetTargetBuildSettings`

- New optional input `buildSettingNames`: setting names or patterns to return, case-insensitive, `*` matching any sequence. Omitted returns all settings; an empty list returns none.
- New required output `notFound`: requested names or patterns that matched nothing.

### `RenderPreview`

- `previewVariantOverrides` now accepts a list of variant names for multi-select groups (an empty list turns every variant off) and covers child groups, which can be overridden only while their parent variant is selected.
- `supportedOverrides` gains `previewVariantGroups`, describing multi-select and child groups; `previewVariants` now includes child groups.
- New optional output `producibleOutputsByMode`: for each display mode, the output fields it produces.

### `anthropic/alwaysLoad` in `_meta` (9 tools)

`BuildProject`, `DocumentationSearch`, `RenderPreview`, `RunAllTests`, `RunCodeSnippet`, `RunSomeTests`, `XcodeListWorkspaces`, `XcodeOpenWorkspace` and `XcodeRefreshCodeIssuesInFile` now carry `"_meta": {"anthropic/alwaysLoad": true}`. The key name suggests a hint for clients that defer loading tool definitions to load these up front.

## Xcode 27.2 (27B52)

No changes to `tools/list` compared to RC (27B48).

## Xcode 27.2 RC (27B48)

**Changed tools:** `AddInfoPlist`, `InvokeDebuggerCommand`, `RenderPreview`, `XcodeMakeDir`

The tool count remains at 54. Compared against 27.1 RC (27A9275); the 27.2 betas were not tracked.

### `RenderPreview`

**Input:**
- New optional field `displayMode` — `"static"` (the default) or `"interactive"`, from `supportedOverrides.displayModes` of a previous invocation
- New optional field `snapshotDelay` — seconds to let an interactive preview run before the snapshot; must be at least 0 and less than `timeout`
- New optional field `preferredRenderDestination` — an object with optional `identifier`, `platformName`, `deviceModelName`, `systemVersion`; the first available destination matching every set field is used, and an unmatched request falls back to the automatic destination with a message in `errors`
- `previewLocalizationOverride` now carries the warning not to run parallel invocations when it is set (moved from the old `supportedLocalizations` output field)

**Output** (breaking for strict decoders):
- `previewSnapshotPath` replaced by a `snapshot` object with a required `path`
- `supportedCanvasControlOverrides`, `supportedLocalizations` and `supportedPreviewVariantOverrides` folded into one `supportedOverrides` object as `canvasControls`, `localizations` and `previewVariants`, plus new `displayModes` and `renderDestinations`
- `canvasControls.groupItems` items change from integers to `{index, title?}` objects
- `renderedDestination` gains an `identifier`, now **required**, to pass back as `preferredRenderDestination.identifier`
- `errors` is now **required**

### `AddInfoPlist`

- New `infoPlistValueType` enum value `dictionary` for a single dictionary; `infoPlistDictionaryItems` takes a JSON-encoded dictionary for it and a JSON-encoded array of dictionaries for `dictionaryArray` as before. The descriptions now suggest `dictionary` for App Transport Security settings.

### `XcodeMakeDir`

- New optional input `directoryKind` — `folder` (the default) creates a file system synchronized (buildable) folder, `group` creates a classic Xcode group backed by a directory; falls back to whatever the parent supports. The tool used to create *"directories and groups"*.

### `InvokeDebuggerCommand`

Description only: prefer `p` or `v` over `po` or `expression` because they skip unnecessary expression evaluation; keep `po` and `expression` for calling functions, casting and arithmetic. The examples swap `po` and `frame variable` for `p` and `v`.

## Xcode 27.1 RC (27A9275)

No changes to `tools/list` compared to 27.0 RC (27A266a).

## Xcode 27.0 RC (27A266a)

**Added tools:** `AddEntitlement`, `AddInfoPlist`, `DeviceInteractionEndSession`, `DeviceInteractionInstallAndRun`, `DeviceInteractionStartSession`, `DeviceInteractionStartWorkspaceSession`, `DeviceInteractionSynthesize`, `GetConsoleOutput`, `GetCrashIssueLogs`, `GetFieldPerformanceIssueLogs`, `GetFileCompilerFlags`, `GetTargetBuildSettings`, `GetTopCrashIssues`, `GetTopFieldPerformanceIssues`, `InvokeDebuggerCommand`, `LocalizationPlanner`, `RunProject`, `StopProject`, `StringCatalogContext`, `StringCatalogEdit`, `StringCatalogRead`, `UpdateFileCompilerFlags`, `UpdateTargetBuildSetting`, `XcodeCloseWorkspace`, `XcodeListRunDestinations`, `XcodeListSchemes`, `XcodeListTargets`, `XcodeListTemplates`, `XcodeListTestPlans`, `XcodeListWorkspaces`, `XcodeNewProject`, `XcodeNewTarget`, `XcodeOpenWorkspace`, `XcodeSwitchRunDestination`, `XcodeSwitchScheme`, `XcodeSwitchTestPlan`

**Removed tools:** `XcodeGetCurrentFile`, `XcodeListNavigatorIssues`, `XcodeListWindows`

**Changed tools:** `BuildProject`, `GetBuildLog`, `GetTestList`, `RenderPreview`, `RunAllTests`, `RunCodeSnippet`, `RunSomeTests`, `XcodeGlob`, `XcodeGrep`, `XcodeLS`, `XcodeMV`, `XcodeMakeDir`, `XcodeRM`, `XcodeRead`, `XcodeRefreshCodeIssuesInFile`, `XcodeUpdate`, `XcodeWrite`

The tool count goes from 21 to 54. Compared against 26.6 (17F113) — the 27.0 betas were not tracked. The list is now returned in alphabetical order. `DocumentationSearch` is the only pre-existing tool that is byte-identical.

### `tabIdentifier` → `workspaceIdentifier` (all 17 changed tools)

Every pre-existing tool that took a **required** `tabIdentifier` input now takes an **optional** `workspaceIdentifier` instead — *"Identifies the target workspace directly (used in headless mode): its workspace identifier (e.g. workspace1) or its absolute path."* Omit it to target the current workspace. Every new workspace-bound tool accepts the same field. Identifiers come from `XcodeListWorkspaces` or `XcodeOpenWorkspace`. Breaking for clients that still send `tabIdentifier` if the schema is enforced.

### Removed tools

- `XcodeListWindows` — superseded by `XcodeListWorkspaces` (windows are no longer the addressing unit)
- `XcodeGetCurrentFile` — added in 26.5, gone without a replacement
- `XcodeListNavigatorIssues` — gone; `XcodeRefreshCodeIssuesInFile` remains the only issue tool

### New tools

#### Workspace lifecycle

- `XcodeListWorkspaces` — no input; returns a `message` describing every open workspace with its identifier and path
- `XcodeOpenWorkspace` — required `path`; returns `workspaceIdentifier`, plus optional `workspacePath`, `activeScheme`, `activeRunDestination`
- `XcodeCloseWorkspace` — required `workspaceIdentifier`; only for workspaces opened with `XcodeOpenWorkspace`

#### Schemes, run destinations, test plans

Three list/switch pairs. The list tools identify the active item, cap inline results (100 schemes, 100 test plans, 40 run destinations), and always write the complete list to a grep-friendly file (`fullSchemeListPath`, `fullRunDestinationListPath`, `fullTestPlanListPath`) with a `truncated` flag.

- `XcodeListSchemes` / `XcodeSwitchScheme` — switch by `schemeName` or disambiguated name; the response reports `activeDestinationDisplayTitle` and `activeTestPlanName` because Xcode may adjust both when the previous ones are incompatible
- `XcodeListRunDestinations` / `XcodeSwitchRunDestination` — grouped like the Xcode picker (Devices, Simulators, Build, Incompatible); `includeIncompatible` opts the Incompatible group into the inline list; switch by `displayTitle`
- `XcodeListTestPlans` / `XcodeSwitchTestPlan` — `usesTestPlans` is false with an empty list for schemes not upgraded to test plans; the testing tools operate on the active plan, so switch before running

#### Project structure and build settings

- `XcodeListTargets` — optional `projectPath` and `productTypeFilter`; each entry carries product type and role flags (`isTestTarget`, `supportsHostingTests`, `isAppExtension`, `isAggregate`); Swift package products are not listed
- `XcodeListTemplates` — discover `templateIdentifier` and option keys for the two creation tools; the unfiltered listing is ~200 target templates, so pass `platformFilter`, `categoryFilter`, `nameFilter`, or `kind`
- `XcodeNewProject` — required `templateIdentifier`, `productName`, `destinationPath`; template options go in `options`; returns `projectPath` and `createdTargets`
- `XcodeNewTarget` — required `templateIdentifier`, `productName`; optional `projectPath`, `embedInAppNamed`, `options`; returns the final `targetName` (some templates append a suffix) and `additionalTargetsCreated`
- `GetTargetBuildSettings` / `UpdateTargetBuildSetting` — required `targetName`, optional `projectPath`; update supports `appendValue` and deletion by omitting `buildSettingValue`; the descriptions insist on never reading or editing `project.pbxproj` directly. `UpdateTargetBuildSetting` declares an empty output schema.
- `GetFileCompilerFlags` / `UpdateFileCompilerFlags` — per-file flags from the Compile Sources phase, positioned for incremental `-fbounds-safety` adoption; the update returns `previousFlags` alongside `compilerFlags`
- `AddEntitlement` / `AddInfoPlist` — required `targetName`, key and value type; scalar, array, or dictionary values; both return `result` plus optional `errorDescription`. The descriptions draw the line between the two: privacy usage strings are Info.plist keys, code-signing capabilities are entitlements.

#### Run, debug, console

- `RunProject` — equivalent to Cmd+R; optional `attachDebugger`; returns `runResult`, `buildErrors`, `fullLogPath`, and optional `launchSessionReference` and `processIdentifier`
- `StopProject` — equivalent to Cmd+.; returns `stopResult`
- `InvokeDebuggerCommand` — runs an lldb `command` in the same session as Xcode's debug console; optional `timeout`; returns `output`, `debugSessionActive`, `isWaitingForMore`
- `GetConsoleOutput` — stdout/stderr/OSLog from a launch session, filtered by `outputType` (`stdio` / `oslog` / `all`), regex `pattern`, `oslogSeverity`, `contextLines`, `tailLimit`; returns `units` with `totalCount` and `truncated`

#### Device interaction

- `DeviceInteractionStartSession` — required `deviceIdentifier` and `sessionIdentifier`; boots the device without a workspace, so it cannot build or install
- `DeviceInteractionStartWorkspaceSession` — same, bound to the workspace: only offers devices the active scheme can run on and enables install-and-run
- `DeviceInteractionInstallAndRun` — builds, installs, and starts the app for the session; optional `commandLineArguments`, `environmentVariables`
- `DeviceInteractionSynthesize` — one `interactionCommand` (e.g. `t 100 200` for tap) then captures state; returns `screenshotPath`, `thumbnailScreenshotPath`, `hierarchyPath`, `logsPath`, `applicationState`
- `DeviceInteractionEndSession` — close the `interactionSessionKey`; the descriptions stress that an open session is expensive and affects the user-facing UI

Both start tools return a `skillToTrigger` field — *"The name of the skill that will handle the next step(s)"* — so the server can hand the agent off to a skill for the interaction loop.

#### Field diagnostics

- `GetTopCrashIssues` / `GetCrashIssueLogs` — top crash signatures by device count for the last 14 days from Apple's crash reporting service, then per-signature logs with triage guidance
- `GetTopFieldPerformanceIssues` / `GetFieldPerformanceIssueLogs` — same shape for `launches`, `hangs`, `diskwrites`, `energy`

All four resolve `bundle_id` and `platform` from the active scheme and run destination when omitted, accept `app_version` and `is_beta`, and return `data` as a string with `success` and `message`. Note the snake_case input names, unlike every other tool.

#### Localization

- `LocalizationPlanner` — required `targetLocaleIdentifier`; prepares the project for a new language and returns `nextStep`
- `StringCatalogRead` — keys grouped by translation state for a locale, with `newCount`, `translatedCount`, `needsReviewCount`, `machineTranslatedCount`, and `offset` / `keyLimit` paging
- `StringCatalogContext` — source values, comment, usage locations, similar strings, plural cases, and existing translations for one `stringKey`
- `StringCatalogEdit` — inserts a `translation`, `variationTranslation`, `templateTranslation`, or `stringSetTranslation` for one key and locale

All four descriptions require activating the `xcode-integration:translation-coordinator` or `xcode-integration:translation` skill before calling — the skills ship in Xcode's packaged agent plugin, not in the `tools/list` response.

### `RenderPreview`

**Input:**
- New optional field `previewCanvasControlOverrides` — object with `timelineIndex`, `groupItemIndex`, `toggleState`, driven by the `supportedCanvasControlOverrides` from a previous invocation
- New optional field `previewLocalizationOverride` — a locale identifier from a previous `supportedLocalizations`

**Output:**
- New optional fields `supportedCanvasControlOverrides` (`timelineIndexes`, `groupItems`, `toggleStates`) and `supportedLocalizations`
- New optional fields `displayName`, `sourceLineNumber`, and `renderedDestination` (`platformName`, `deviceModelName`, `systemVersion`)
- `previewSnapshotPath` description now notes that framebuffer areas not visible on the destination device's screen are transparent

### `BuildProject`

- New optional input field `buildForTesting` — also build test targets that a regular build would skip

### `RunAllTests` & `RunSomeTests`

Both tools received the same addition:

- New optional output field `xcresultBundlePath` — path to the `.xcresult` bundle, parseable with `xcresulttool`; `xccov` can extract coverage from it when enabled

### `GetBuildLog`

- `line` in `emittedIssues` items is now optional (was required) — a relaxation, not a break

### `XcodeMV`

- `operation` is a plain string enum (`"move"` / `"copy"`) again, reverting the 26.5 object-with-`rawValue` encoding

### `RunCodeSnippet`

- `title` changed from `RunCodeSnippet` to `Run Code Snippet`; schemas unchanged apart from `workspaceIdentifier`

## Xcode 26.6 (17F113)

**Renamed tools:** `ExecuteSnippet` → `RunCodeSnippet`

**Changed tools:** `DocumentationSearch`

The tool count remains at 21.

### `ExecuteSnippet` → `RunCodeSnippet`

Only `name` and `title` changed — the input and output schemas are byte-identical. Breaking for clients calling the tool by its old name.

### `DocumentationSearch`

- New **required** field `kind` (*"The kind of document"*) in the result `documents` items — breaking change for strict decoders

## Xcode 26.5 (17F42)

**Added tools:** `XcodeGetCurrentFile`

**Changed tools:** `BuildProject`, `ExecuteSnippet`, `RenderPreview`, `RunAllTests`, `RunSomeTests`, `XcodeGlob`, `XcodeGrep`, `XcodeLS`, `XcodeMV`, `XcodeRead`

The tool count goes from 20 to 21.

### New tool: `XcodeGetCurrentFile`

Gets information about the currently active file in the Xcode editor — file path, content, and selection. Content is returned in `cat -n` format with line numbers, up to 600 lines by default with optional `offset`/`limit` for large files.

- **Input:** required `tabIdentifier`; optional `includeContent`, `includeSelection`, `offset`, `limit`
- **Output:** required `isEditable`; optional `filePath`, `content`, `totalLines`, `linesRead`, `startLine`, and a `selection` object with `text`, `lineRange`, `characterRange`

### `RenderPreview`

**Input:**
- New optional field `previewVariantOverrides` — a dictionary mapping variant group names to variant names, using keys/values returned in `supportedPreviewVariantOverrides` by a previous invocation with the same active scheme and run destination

**Output:**
- New optional field `supportedPreviewVariantOverrides` — the supported preview variant overrides, usable as `previewVariantOverrides` in subsequent invocations
- `error` (single object) replaced by `errors` — an array of the same `{message}` objects; the description now also mentions input validation failures

### `BuildProject`

- New **required** output field `fullLogPath` — path of the full log in textual format, containing the complete command lines and any output from the build tasks. Breaking change for strict decoders.

### `RunAllTests` & `RunSomeTests`

Both tools received the same change:

- Required `errors` field in result items renamed to `errorMessages` — breaking change for strict decoders

### `XcodeGrep`, `XcodeGlob` & `XcodeLS`

All three received a new optional output field:

- `packageDependencies` — names of package dependencies whose files are included in results (for `XcodeLS`: items that are package dependencies rather than regular project directories)

`XcodeLS` also gained a new optional output field `message` — *"Optional message about the operation"*.

### `XcodeRead`

- New optional output field `message` — *"Optional message about the operation"*

### `XcodeMV`

- Input field `operation` changed from a string enum (`"move"` / `"copy"`) to an object with a required `rawValue` string property; the `enum` values remain in the schema. Looks like a Swift `RawRepresentable` encoding change — clients sending plain strings may break if the schema is enforced.

### `ExecuteSnippet`

Description-only schema changes, but one documents a behavior change:

- `timeout` default is now documented as **600 seconds** (previously 120)
- `codeSnippet` and `error` wording changed from "executed" to "run"; the `error` description now notes it can be a compile-time or runtime error

## Xcode 26.4.1 (17E202)

No changes to `tools/list` compared to 26.4 RC (17E192).

## Xcode 26.4 RC (17E192)

**Changed tools:** `ExecuteSnippet`, `RunAllTests`, `RunSomeTests`, `XcodeGrep`, `XcodeRead`, `XcodeUpdate`, `XcodeWrite`

No tools were added or removed — the tool count remains at 20.

### Description-only changes: `XcodeGrep`, `XcodeRead`, `XcodeUpdate`, `XcodeWrite`

All four tools received **JSON encoding / escaping guidance** appended to their descriptions. These clarify how backslashes, quotes, and newlines behave in input and output:

- **`XcodeGrep`** — new text: *"Input pattern uses standard regex syntax, not JSON escaping. To find `\d` in source code, use pattern `\\d`. Output results are JSON-encoded e.g. backslashes, quotes, and newlines appear escaped (`\\`, `\"`, `\n`)."*
- **`XcodeRead`** — new text: *"Output is JSON-encoded e.g. backslashes, quotes, and newlines appear escaped (`\\`, `\"`, `\n`). Account for this when interpreting file content."*
- **`XcodeUpdate`** — new text: *"Input oldString and newString use literal characters e.g. if XcodeRead shows `\\d`, use `\d` in parameters to match it."*
- **`XcodeWrite`** — new text: *"Input content uses literal characters e.g. if XcodeRead shows `\\d`, use `\d` in the content parameter to write it."*

### `ExecuteSnippet`

**Input:**
- New required input field `purpose` — a short human-readable description of the purpose of running the code snippet (must not use the word "test")

**Output (`error` object):**
- `message` description changed from *"The error message with potential underlying errors included"* to *"A very short message describing the error"*
- New required output field `summary` — a longer summary of the error and its cause
- New optional output fields: `detailsPath` (path to a file with full error details), `recoveryAdvice` (advice on how to resolve the error)

### `RunAllTests` & `RunSomeTests`

Both tools received the same addition:

- New optional output field `fullConsoleLogsPath` — path to a text file containing all logs that would be printed in the console from `print`, `NSLog`, etc. during test build and execution

## Xcode 26.3 (17C529)

No changes to `tools/list` compared to RC 2 (17C528).

## Xcode 26.3 RC 2 (17C528)

**Changed tools:** `GetTestList`, `RunAllTests`, `RunSomeTests`

All changes are **output-only** — no input schemas were modified. All new fields were added to both `properties` and `required`, making this a **breaking change** for strict decoders written against RC.

### `GetTestList`

- Description expanded to document the 100-test truncation limit, `fullTestListPath`, and grep-friendly format with keys `TEST_TARGET`, `TEST_IDENTIFIER`, `TEST_FILE_PATH`
- New required output fields:
  - `fullTestListPath` — path to a file containing the complete test list
  - `summary` — human-readable summary string
  - `counts` — object with `total`, `enabled`, `disabled` test counts
  - `totalTests` — total count before truncation
  - `truncated` — boolean flag

### `RunAllTests` & `RunSomeTests`

Both tools received the same additions:

- New required output field `fullSummaryPath` — path to a text file with all test results and complete issue details
- Each result item now includes a required `errors` field — array of error message strings
