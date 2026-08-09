# Issue and Pull Request Publication Status

This file is the sole source of truth for every finding's ID, delivery mode, lifecycle status, evidence, and location.
Read and update this ledger instead of inferring state from chat history, clone reports, or earlier reviews.
`FORMAT.md` owns research, drafting, implementation authorization, approval, and publication rules.

Next finding ID: ISSUE-2026-030

## Datastore Findings

### ISSUE-2026-001 — datastore: SQL where visitors duplicate dialect-independent traversal

Status: Hold — upstream prior-art and focused database verification are pending.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; runtime divergence is not reproduced.
Internal priority: High.
Confidence: High.
Type: DRY — algorithm duplication.
Publication target: Undecided.

#### Summary

The PostgreSQL and SQLite where builders duplicate expression traversal, parameter creation, and null handling.
Only a small set of SQL rendering operations has a database-specific reason to differ.

#### Evidence

- `src/NzbDrone.Core/Datastore/WhereBuilderPostgres.cs:22-398` contains the PostgreSQL implementation.
- `src/NzbDrone.Core/Datastore/WhereBuilderSqlite.cs:22-398` contains the SQLite implementation.
- Clone analysis found a 307-line exact clone and 329 duplicated lines across two clone regions.
- A complete file diff found only nine changed lines involving class names, `ANY`, `IN`, `LIKE`, and `ILIKE`.
- `src/NzbDrone.Core/Datastore/WhereBuilder.cs:8-24` currently owns only shared parameters and span unwrapping.
- `src/NzbDrone.Core/Datastore/Extensions/BuilderExtensions.cs:158-162` selects a builder only by database type.

#### Shared change pressure

Any new LINQ expression, parameter rule, null rule, or operator dispatch applies to both database backends.

#### Impact

A one-sided edit can make repository filtering backend-dependent.
No current query mismatch, data corruption, or user-visible failure has been reproduced.

#### Proposed direction

Move dialect-independent traversal and parameter handling into `WhereBuilder`.
Use narrow dialect hooks for collection membership and case-insensitive string SQL.

#### Risks and boundaries

PostgreSQL array parameters and SQLite parameter limits must remain distinct.
Generated SQL, parameter names, null handling, and concrete-value detection must remain unchanged.

#### Verification

- Run existing datastore query coverage against SQLite and PostgreSQL.
- Compare SQL and parameters for membership, null, contains, starts-with, and ends-with expressions.
- Confirm each shared visitor and parser decision has one owner after consolidation.

#### Missing publication evidence

- Search Sonarr issues and pull requests for existing PostgreSQL where-builder work.
- Compare Radarr's current implementation and history only as a sibling-project research lead.
- Establish the smallest abstraction preferred by current Sonarr maintainers.

### ISSUE-2026-002 — persistence: specification converters duplicate polymorphic JSON parsing

Status: Hold — serialized compatibility and upstream prior-art are pending.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; persisted-data failure is not reproduced.
Internal priority: Medium.
Confidence: High.
Type: DRY — mapping duplication.
Publication target: Undecided.

#### Summary

The AutoTagging and CustomFormat converters duplicate the same polymorphic list wrapper and token parser.
Only the specification interface and type namespace differ.

#### Evidence

- `src/NzbDrone.Core/Datastore/Converters/AutoTagSpecificationConverter.cs:10-72` contains one converter.
- `src/NzbDrone.Core/Datastore/Converters/CustomFormatSpecificationConverter.cs:10-72` contains the other.
- Both writers serialize specifications as objects containing `Type` and `Body`.
- Both readers validate the same token sequence and build the same list shape.
- `src/NzbDrone.Core/Datastore/TableMapping.cs:190-191` registers both converters side by side.

#### Shared change pressure

Changes to the persisted specification wrapper or token-validation policy apply to both rule families.

#### Impact

A one-sided format change could make one specification family incompatible with its persisted representation.
No current round-trip failure or stored-data loss has been reproduced.

#### Proposed direction

Introduce a generic specification-list converter that preserves the current wrapper exactly.
Supply only a focused type resolver for each concrete specification interface.

#### Risks and boundaries

Do not migrate to a different polymorphism format during consolidation.
Unknown-type failures, token validation, assembly names, and stored JSON must remain compatible.

#### Verification

- Round-trip representative existing JSON for both specification families.
- Compare serialized output before and after consolidation.
- Confirm unknown type names and malformed token sequences retain their current errors.

#### Missing publication evidence

- Search Sonarr issues and pull requests for converter or specification persistence work.
- Identify existing persisted fixtures or database coverage for both converter registrations.
- Compare Radarr only to establish related history, not Sonarr behavior.

### ISSUE-2026-027 — datastore: retry pipeline is rebuilt for every write

Status: Hold — focused allocation measurement and upstream prior-art research are pending.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; allocation and runtime impact are not measured.
Internal priority: Medium.
Confidence: High.
Type: Performance — repeated resilience-pipeline construction.
Publication target: Undecided.

#### Summary

`BasicRepository<TModel>` rebuilds its immutable Polly retry pipeline whenever a write accesses `RetryStrategy`.
Bulk inserts repeat the builder and strategy construction once for every model.

#### Evidence

- `src/NzbDrone.Core/Datastore/BasicRepository.cs:56-71` defines `RetryStrategy` as a rebuilding property.
- `BasicRepository.cs:214` accesses the property for every insert.
- `BasicRepository.cs:223-240` calls the insert path for every model in `InsertMany`.
- `BasicRepository.cs:414,426` access the property for single-model and multi-model updates.
- Polly recommends separating pipeline definition from use and reusing the built pipeline:
  https://www.pollydocs.org/pipelines/

#### Shared change pressure

All repository write paths consume the same immutable SQLite busy-retry policy.

#### Impact

Each write allocates and configures a new builder, retry options, predicate, strategy, and pipeline.
Allocation count, latency, throughput, and garbage-collection impact have not been measured.

#### Proposed direction

Store the existing unchanged builder result in a `private static readonly ResiliencePipeline` field.
Keep one pipeline per closed `TModel` and leave every execution call unchanged.

#### Risks and boundaries

The shared pipeline must remain safe for concurrent repository writes.
Do not move per-operation mutable state into the retry options or introduce a DI registry for this local policy.

#### Verification

- Run the existing `BasicRepositoryFixture` to preserve insert and update behavior.
- Trace allocations across repeated inserts and confirm one pipeline construction per closed `TModel`.
- Exercise an SQLite busy failure and confirm retry count, delay policy, jitter, and logging remain unchanged.

#### Missing publication evidence

- Measure representative allocations and runtime before claiming meaningful performance value.
- Search Sonarr issues and pull requests for Polly pipeline lifetime or repository retry work.
- Verify the current behavior and focused fixture against `upstream/develop`.

## Download Client Findings

### ISSUE-2026-003 — torrent clients: cached seed-goal policy has three owners

Status: Hold — removal eligibility is source-proven; the downstream deletion path needs verification.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; actual data removal and user impact are not established.
Internal priority: High.
Confidence: High.
Type: DRY — logic duplication.
Publication target: Undecided.

#### Summary

RQBit, rTorrent, and Flood independently evaluate cached ratio and seed-time goals.
Each adapter decides when completed items become eligible for moving and removal.

#### Evidence

- `src/NzbDrone.Core/Download/Clients/RQBit/RQBit.cs:98-121` contains one policy copy.
- `src/NzbDrone.Core/Download/Clients/rTorrent/RTorrent.cs:185-208` contains a matching copy.
- `src/NzbDrone.Core/Download/Clients/Flood/Flood.cs:161-180` repeats the same ratio-or-time decision.
- `src/NzbDrone.Core/Download/Clients/TorrentSeedConfiguration.cs:5-10` owns the shared ratio and time limits.
- RQBit and rTorrent normalize ratio permille with division by `1000.0`; Flood already exposes a normalized ratio.

#### Shared change pressure

The meaning of a cached seed goal applies to every client consuming `TorrentSeedConfiguration`.

#### Impact

A one-sided policy edit can make removal eligibility client-dependent.
`CanBeRemoved` is source-proven here, but an actual deletion or data-loss path has not been traced.

#### Proposed direction

Extract a pure seed-goal evaluator over configuration, normalized ratio, and elapsed seed time.
Keep completion state, `RemoveCompletedDownloads`, and client-unit normalization inside each adapter.

#### Risks and boundaries

Do not merge client-specific state machines or server-side seed-limit behavior.
Null ratio and seed-time semantics must remain unchanged.

#### Verification

- Compare ratio-only, time-only, neither-goal, and missing-limit cases for all three clients.
- Trace `CanBeRemoved` consumers before making any data-removal claim.
- Confirm each adapter retains its own completion and configuration gates.

#### Missing publication evidence

- Search Sonarr issues and pull requests for cached seed-goal or removal-policy work.
- Trace the full removal lifecycle and identify the narrowest existing coverage.
- Compare Radarr's client policies only as a research lead.

### ISSUE-2026-004 — qbittorrent: magnet and file uploads duplicate post-add workflow

Status: Hold — the duplicated workflow is source-proven; focused behavioral verification is pending.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; current path divergence is not established.
Internal priority: High.
Confidence: High.
Type: DRY — orchestration duplication.
Publication target: Undecided.

#### Summary

The magnet and torrent-file upload paths repeat the same share-limit, priority, force-start, and tag workflow.
Only the transport call and conflict message have separate reasons to change.

#### Evidence

- `src/NzbDrone.Core/Download/Clients/QBittorrent/QBittorrent.cs:83-152` contains the magnet workflow.
- `src/NzbDrone.Core/Download/Clients/QBittorrent/QBittorrent.cs:159-228` contains the file workflow.
- Both paths compute `setShareLimits`, `moveToTop`, and `forceStart` identically.
- Both call `WaitForTorrent` before the same four optional proxy actions.
- AST matching found identical `Proxy.AddTags` calls at lines 145 and 221.

#### Shared change pressure

Any post-add qBittorrent behavior applies regardless of whether the torrent arrived by magnet or file.

#### Impact

A one-sided edit can make seeding limits, queue priority, force-start, or tags depend on upload type.
No current difference in the resulting proxy calls has been reproduced.

#### Proposed direction

Extract a private `ApplyPostAddActions` method for the shared decisions and proxy calls.
Leave `AddTorrentFromUrl`, `AddTorrentFromFile`, and their conflict messages in the current overrides.

#### Risks and boundaries

Preserve the early return when the torrent never becomes visible.
Do not merge transport-specific validation or error text.

#### Verification

- Compare proxy calls for magnet and file uploads with each post-add option enabled.
- Verify the unavailable-torrent path skips every optional action.
- Confirm the existing conflict exception messages remain transport-specific.

#### Missing publication evidence

- Search Sonarr issues and pull requests for qBittorrent post-add consolidation.
- Identify focused qBittorrent coverage for both add paths and proxy call ordering.

### ISSUE-2026-005 — downloadstation: torrent and usenet clients duplicate validation flow

Status: Hold — diagnostic drift is source-proven; broader functional drift is not reproduced.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; functional user impact is not measured.
Internal priority: High.
Confidence: High.
Type: DRY — validation and orchestration duplication.
Publication target: Undecided.

#### Summary

The two Synology Download Station clients copy path, connection, API-version, ID, and directory helpers.
Their different protocol base classes do not justify duplicate ownership of shared Synology validation.

#### Evidence

- `src/NzbDrone.Core/Download/Clients/DownloadStation/TorrentDownloadStation.cs:309-446` contains shared flow copies.
- `src/NzbDrone.Core/Download/Clients/DownloadStation/UsenetDownloadStation.cs:210-427` contains matching copies.
- Seven clone regions contain 231 duplicated lines.
- Both clients duplicate `TestOutputPath`, `TestConnection`, and `ValidateVersion`.
- Both clients duplicate `ParseDownloadId`, `CreateDownloadId`, and `GetDefaultDir`.
- `UsenetDownloadStation.cs:291` currently logs `Error testing Torrent Download Station`.

#### Shared change pressure

Synology authentication, API-version support, shared-folder validation, and download-ID format apply to both protocols.

#### Impact

One current diagnostic identifies the wrong protocol.
No divergent task lifecycle, removal behavior, or download result has been reproduced.

#### Proposed direction

Move connection, path, and version checks into a narrowly named Download Station validator.
Give download-ID encoding and decoding a separate small owner.

#### Risks and boundaries

Do not create a broad support object that owns validation, status mapping, transport, and lifecycle together.
Torrent seeding and Usenet completion behavior must remain explicit in the concrete clients.

#### Verification

- Exercise missing destination, missing folder, authentication, connection, and API-version failures.
- Compare both clients against the same proxy responses.
- Confirm task addition, completion, and removal remain protocol-specific.

#### Missing publication evidence

- Search Sonarr and Radarr history for previous Download Station consolidation attempts.
- Reproduce the incorrect diagnostic through the current client test endpoint.
- Identify the narrowest existing coverage for both validation paths.

## API Findings

### ISSUE-2026-006 — quality profiles: V3 and V5 duplicate domain validation rules

Status: Hold — domain-rule duplication is source-proven; versioning boundaries need maintainer input.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; divergent API acceptance is not reproduced.
Internal priority: High.
Confidence: High.
Type: DRY — validation duplication.
Publication target: Undecided.

#### Summary

V3 and V5 independently implement the same quality-group, identifier, completeness, and size invariants.
The wire validators differ by API namespace while consuming the same Core quality model and limits.

#### Evidence

- `src/Sonarr.Api.V3/Profiles/Quality/QualityItemsValidator.cs:9-198` contains the V3 list rules.
- `src/Sonarr.Api.V5/Profiles/Quality/QualityItemsValidator.cs:7-195` contains the V5 list rules.
- `src/Sonarr.Api.V3/Profiles/Quality/QualityProfileResourceValidator.cs:6-39` contains V3 size rules.
- `src/Sonarr.Api.V5/Profiles/Quality/QualityProfileResourceValidator.cs:6-39` contains matching V5 size rules.
- Both controller paths apply `ValidItems` and `QualityProfileResourceValidator` to the same profile workflow.

#### Shared change pressure

Quality-group validity, unique quality use, completeness, and Core size limits are domain decisions shared by both APIs.

#### Impact

A one-sided domain-rule edit could make one API version accept a profile rejected by the other.
No current acceptance or error-response divergence has been reproduced.

#### Proposed direction

Extract versions-neutral pure predicates for stable quality-profile invariants.
Keep FluentValidation wiring, resource types, field paths, and error mapping inside each API version.

#### Risks and boundaries

Do not share complete API validators or couple version-specific wire contracts.
Preserve current validation order, error codes, null handling, and field ownership.

#### Verification

- Submit the same invalid profile shapes through V3 and V5 validation paths.
- Compare group, duplicate-quality, completeness, and size-boundary results.
- Confirm API-specific error mapping remains unchanged.

#### Missing publication evidence

- Search Sonarr issues and pull requests for quality-profile validation or V5 migration work.
- Determine which invariants maintainers consider version-neutral.
- Identify existing focused coverage for both API versions.

## Frontend Findings

### ISSUE-2026-007 — frontend tags: four dialogs duplicate apply semantics

Status: Hold — the shared behavior is source-proven; prior-art and UI verification are pending.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; current user-visible divergence is not established.
Internal priority: High.
Confidence: High.
Type: DRY — structural and orchestration duplication.
Publication target: Undecided.

#### Summary

Four tag dialogs independently implement the same add, remove, replace, and result-preview semantics.
Only selected-item acquisition and contextual help text need to differ.

#### Evidence

- `frontend/src/Series/Index/Select/Tags/TagsModalContent.tsx:27-185` contains one implementation.
- `frontend/src/Settings/DownloadClients/DownloadClients/Manage/Tags/TagsModalContent.tsx:26-183` contains another.
- `frontend/src/Settings/ImportLists/ImportLists/Manage/Tags/TagsModalContent.tsx:26-189` contains another.
- `frontend/src/Settings/Indexers/Indexers/Manage/Tags/TagsModalContent.tsx:26-189` contains another.
- All four own identical `tags` and `applyTags` state transitions.
- AST matching found the same `useState('add')` owner in all four files.

#### Shared change pressure

Tag-application modes and preview semantics are one frontend interaction contract across these resource types.

#### Impact

Changes to tag semantics or preview behavior require four synchronized edits.
No current add, remove, or replace result difference has been reproduced.

#### Proposed direction

Create one presentational apply-tags component over current tags, selected tags, help text, and callback.
Keep item selection and data hooks in thin context-specific wrappers.

#### Risks and boundaries

Do not move resource fetching into the shared component.
Avoid render-prop matrices, provider switches, and resource-type conditionals.

#### Verification

- Exercise add, remove, and replace previews on all four pages.
- Confirm each wrapper still uses its own selected-item source and help text.
- Search for remaining owners of the shared apply-mode decision.

#### Missing publication evidence

- Search Sonarr issues and pull requests for tag-modal consolidation or regressions.
- Compare Radarr's related tag dialogs only as sibling-project design evidence.
- Identify the smallest existing UI verification path.

### ISSUE-2026-008 — frontend specifications: two hooks duplicate list mutation policy

Status: Hold — the list algorithms are source-proven; the shared type boundary needs validation.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; current mutation divergence is not established.
Internal priority: Medium.
Confidence: High.
Type: DRY — algorithm duplication.
Publication target: Undecided.

#### Summary

CustomFormat and AutoTagging hooks duplicate specification ID assignment, upsert, removal, and cloning.
The React hooks differ by provider type, but the list transformations are the same pure decisions.

#### Evidence

- `frontend/src/Settings/CustomFormats/CustomFormats/useCustomFormats.ts:136-206` contains one mutation set.
- `frontend/src/Settings/Tags/AutoTagging/useAutoTaggings.ts:125-195` contains the matching set.
- AST matching found four corresponding `manage.updateValue('specifications', ...)` operations in each hook.
- Both implementations use `getNextSpecId` and `DefaultNameCopiedSpecification` identically.

#### Shared change pressure

Specification identity and list mutation semantics apply to both rule editors.

#### Impact

A one-sided edit can make save, delete, or clone behavior depend on the rule family.
No current mutation result difference has been reproduced.

#### Proposed direction

Extract pure upsert, remove, clone, and ID-assignment functions over a minimal specification shape.
Keep provider state, React hooks, and save orchestration explicit in each feature.

#### Risks and boundaries

Do not introduce a generic React hook that merely forwards provider state.
CustomFormat-only and AutoTagging-only fields must remain outside the shared list contract.

#### Verification

- Compare existing and new-item upsert behavior for both specification types.
- Verify deletion, cloning, copied names, and generated IDs.
- Confirm each hook still owns its provider-specific save method.

#### Missing publication evidence

- Search Sonarr issues and pull requests for specification-editor consolidation.
- Identify current focused frontend coverage or a deterministic review path for both hooks.

### ISSUE-2026-026 — frontend restart: status polling calls the provider-action adapter

Status: Hold — browser restart reproduction and focused lifecycle verification are pending.
Delivery mode: Pull request.
Location: Not published.
Evidence class: Source-proven; user-visible restart failure is not reproduced.
Internal priority: High.
Confidence: High.
Type: Frontend correctness — request-boundary mismatch.
Publication target: New pull request.

#### Summary

The restart recovery loop imports `Utilities/requestAction` under the local name `fetchJson`.
Every scheduled status poll throws before sending the intended `/system/status` request.

#### Evidence

- `frontend/src/App/appStore.ts:3-4` imports `getQueryPath` but aliases `Utilities/requestAction` as `fetchJson`.
- `appStore.ts:122-149` passes `url`, `method`, `signal`, and headers, then reschedules failures after five seconds.
- `frontend/src/Utilities/requestAction.js:4-15` calls `Object.keys` on the supplied provider data.
- `requestAction.js:18-31` expects `provider`, `action`, and `providerData`, none of which the poll supplies.
- `frontend/src/System/useSystem.ts:10-15` starts the polling loop after a successful manual restart request.
- `frontend/src/Utilities/Fetch/fetchJson.ts:39-88` owns the typed request and `ApiError` contract used elsewhere.
- Current upstream `v5-develop` at `818ac70df13c84f0ef41d18e6c45d095b6ea22ae` retains the mismatched adapter call.
- Fork commit `5e325f251` applies the typed request-boundary fix; `yarn build` completed successfully.
- Open and closed upstream searches found related restart, SignalR, and `fetchJson` work but no competing implementation.

#### Shared change pressure

Restart status polling has one request boundary, cancellation signal, authentication contract, and retry decision.

#### Impact

The fallback cannot reach the status endpoint because `flattenProviderData(undefined)` throws first.
SignalR reconnection may mask the failure, and a stuck restart state has not been reproduced in a browser.

#### Proposed direction

Import `Utilities/Fetch/fetchJson`, pass `path: getQueryPath('/system/status')`, and retain the current headers and signal.
Classify an online unauthorized response through `ApiError.statusCode` instead of the jQuery `status` shape.

#### Risks and boundaries

Changing only the import is incomplete because `url` and `status` belong to the old request contract.
Preserve abort handling, the five-second retry interval, SignalR ownership, and the existing restart state transitions.

#### Verification

- Trigger a restart that keeps the server unavailable beyond the first five-second poll.
- Confirm the browser sends `GET <urlBase>/api/v5/system/status` after the server returns.
- Confirm `isRestarting` clears on success or `401`, abort stops retries, and no synchronous `TypeError` recurs.

#### Missing publication evidence

- Reproduce the fallback failure and recovery with browser console and network evidence.
- Confirm success, `401`, abort, and retry behavior through the narrowest available frontend or automation path.

### ISSUE-2026-029 — frontend modals: series details bypass the shared open-state hook

Status: Hold — upstream currentness, prior-art, and focused UI verification are pending.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; current user-visible divergence is not established.
Internal priority: Low.
Confidence: High.
Type: Utility reuse — duplicated modal state ownership.
Publication target: Undecided.

#### Summary

`SeriesDetails` and `SeriesDetailsSeason` independently declare ten closed-state booleans and paired open and close callbacks.
The existing `useModalOpenState` hook already owns this state and callback lifecycle for production modal consumers.

#### Evidence

- `frontend/src/Helpers/Hooks/useModalOpenState.ts:3-16` owns a boolean modal state and stable open and close callbacks.
- `frontend/src/Series/Details/SeriesDetails.tsx:212-219,240-287` declares six matching states and callback pairs.
- `frontend/src/Series/Details/SeriesDetailsSeason.tsx:135-139,204-234` declares four matching states and callback pairs.
- The selected declarations and callbacks total 70 nonblank lines.
- Structural searches confirmed that the selected callbacks only set their corresponding modal state to `true` or `false`.
- Existing production consumers establish the hook as the repository's shared owner rather than a proposed new abstraction.
- `frontend/src/Series/Details/SeriesDetails.tsx:264-267` coordinates closing Edit Series before opening Delete Series.
- That coordinator is intentionally different from the pure callbacks.

#### Shared change pressure

The hook owns the closed initial state and stable open and close callback convention.
The ten local copies share that reason to change if the frontend's modal-state convention changes.

#### Impact

Two large components maintain ten copies of behavior already owned by a shared hook.
No current modal behavior divergence, user-visible failure, or performance regression has been reproduced.
The demonstrated value is reduced maintenance surface, not a correctness or performance fix.

#### Proposed direction

- Replace only the ten proven pure state machines with `useModalOpenState`.
- Preserve the current callback names to minimize JSX churn.
- Keep the delete coordinator in `SeriesDetails.tsx:264-267`.
- Have it call the hook-provided edit-close and delete-open callbacks.
- Do not apply a repository-wide codemod.

#### Risks and boundaries

Do not rewrite modal callbacks that execute commands, invalidate cached data, block refreshes, or notify parents.
Keep every hook call unconditional and at component top level.
Preserve the Edit Series to Delete Series transition order and stable callback identity.
Reuse the existing hook without adding another abstraction.

#### Verification

- Run `yarn lint`.
- Run `yarn build` for TypeScript and bundle validation.
- Smoke-test an ordinary series modal, the Edit Series to Delete Series transition, and one season modal in the browser.

#### Missing publication evidence

- Verify the source locations and behavior against current `upstream/develop`.
- Search Sonarr's open and closed issues and pull requests for `useModalOpenState`.
- Include series-detail modal state and related refactors in that search.
- Inspect relevant history to establish realistic shared change pressure and maintainer preference.
- Identify the narrowest existing UI or automation path for the modal transitions.

## Import List Findings

### ISSUE-2026-009 — anilist: custom pagination duplicates import-list error policy

Status: Hold — duplicated status handling is source-proven; current operational drift is not established.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; runtime divergence and user impact are not measured.
Internal priority: Medium.
Confidence: High.
Type: DRY — error and orchestration duplication.
Publication target: Undecided.

#### Summary

AniList overrides pagination and copies the base import-list failure classification and connection-test handling.
Only its server-driven page iteration needs a separate owner.

#### Evidence

- `src/NzbDrone.Core/ImportLists/HttpImportListBase.cs:46-169` owns the ordinary fetch error boundary.
- `src/NzbDrone.Core/ImportLists/AniList/List/AniListImport.cs:49-156` contains the copied boundary.
- `HttpImportListBase.cs:210-248` and `AniListImport.cs:159-214` also duplicate connection-test errors.
- Both classify DNS, HTTP, rate-limit, CAPTCHA, import-list, and unexpected failures identically.
- Only the AniList loop reads `HasNextPage` and `CurrentPage` from the response.

#### Shared change pressure

Provider-status transitions and common import-list error classification apply to every HTTP import list.

#### Impact

A one-sided error-policy edit can make AniList backoff and diagnostics differ from other import lists.
No current status, warning, or retry divergence has been reproduced.

#### Proposed direction

Extract a protected execution boundary that owns the existing catch order and status transitions.
Keep ordinary and AniList pagination algorithms explicit in their current owners.

#### Risks and boundaries

Do not force AniList into the ordinary pageable-request chain.
Preserve exception ordering, retry durations, logging context, and cleanup behavior exactly.

#### Verification

- Exercise DNS, connection, `429`, HTTP, CAPTCHA, parser, and unexpected failures.
- Compare status-service calls and retry durations between the base and AniList paths.
- Verify AniList still follows response-provided pagination.

#### Missing publication evidence

- Search Sonarr issues and pull requests for import-list error-boundary or AniList work.
- Identify focused status-service and AniList coverage.
- Reproduce at least one operational failure before claiming user-visible impact.

## Integration Findings

### ISSUE-2026-010 — plex: import list and notification duplicate OAuth actions

Status: Hold — the shared OAuth workflow is source-proven; prior-art research is pending.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; current authentication divergence is not established.
Internal priority: High.
Confidence: High.
Type: DRY — validation and orchestration duplication.
Publication target: Undecided.

#### Summary

The Plex import-list and notification providers duplicate four OAuth actions and their query validation.
Only the provider-facing token field differs after the shared Plex service calls.

#### Evidence

- `src/NzbDrone.Core/ImportLists/Plex/PlexImport.cs:55-117` contains one action dispatcher.
- `src/NzbDrone.Core/Notifications/Plex/Server/PlexServer.cs:102-163` contains the other.
- Both implement `startOAuth`, `continueOAuth`, `pollOAuth`, and `getOAuthToken`.
- Both validate the same callback, ID, code, and pin query values.
- Both call the same `IPlexTvService` methods.

#### Shared change pressure

Plex PIN authentication and OAuth query requirements are one external protocol contract for both providers.

#### Impact

A one-sided protocol fix can make Plex authentication provider-dependent.
No current authentication failure or response-shape regression has been reproduced.

#### Proposed direction

Create one Plex OAuth action handler that returns typed shared outcomes.
Let each provider map the final token outcome to its existing field name.

#### Risks and boundaries

Do not merge provider settings, server discovery, list fetching, or notification behavior.
Preserve action names, validation messages, and provider-specific result fields.

#### Verification

- Exercise all four actions through both providers.
- Compare missing-query validation and calls into `IPlexTvService`.
- Confirm returned field names remain compatible with each frontend schema.

#### Missing publication evidence

- Search Sonarr issues and pull requests for Plex OAuth or provider action work.
- Identify current frontend consumers of both token response fields.
- Compare Radarr Plex ownership only as sibling-project evidence.

## Indexer Findings

### ISSUE-2026-011 — indexers: Newznab and Torznab duplicate capability decisions

Status: Hold — capability duplication is source-proven; upstream ownership research is pending.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; current indexer behavior divergence is not established.
Internal priority: Medium.
Confidence: High.
Type: DRY — logic and validation duplication.
Publication target: Undecided.

#### Summary

Newznab and Torznab duplicate the required-search predicate and effective page-size calculation.
Their parser, protocol, presets, and torrent-specific validation have separate owners and must remain distinct.

#### Evidence

- `src/NzbDrone.Core/Indexers/Newznab/Newznab.cs:101-139` contains one capability test.
- `src/NzbDrone.Core/Indexers/Torznab/Torznab.cs:85-124` contains the matching predicate.
- `Newznab.cs:167-176` and `Torznab.cs:166-175` duplicate the same page-size fallback.
- Both consume `INewznabCapabilitiesProvider`.
- `src/NzbDrone.Core/Indexers/Torznab/TorznabSettings.cs:44` derives from `NewznabSettings`.

#### Shared change pressure

Supported search parameters and effective page-size semantics come from the same Nab capabilities contract.

#### Impact

A one-sided capability update can make the two Nab adapters interpret the same response differently.
No current search-support or page-size divergence has been reproduced.

#### Proposed direction

Make the capabilities owner expose the required-search decision and effective page size.
Keep provider action dispatch, parser choice, protocol, presets, and Jackett checks local.

#### Risks and boundaries

Do not introduce a deep shared indexer hierarchy or force Torznab behavior through Newznab abstractions.
Do not unify provider definitions whose external protocol semantics differ.

#### Verification

- Compare required-search results for query, TVDB, RID, season, and episode combinations.
- Verify default, maximum, and fallback page-size behavior for both indexers.
- Confirm protocol-specific tests and parsers remain untouched.

#### Missing publication evidence

- Search Sonarr issues and pull requests for Nab capability consolidation.
- Inspect synchronized Newznab and Torznab history for shared change pressure.
- Compare Radarr's related ledger entry only as a research lead.

## Health Check Findings

### ISSUE-2026-012 — indexer health: short and long checks duplicate the cutoff age

Status: Hold — the duplicated cutoff is source-proven; current boundary failure is not reproduced.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; user-visible impact is not measured.
Internal priority: Low.
Confidence: High.
Type: DRY — logic duplication.
Publication target: Undecided.

#### Summary

The short-term and long-term indexer checks independently define the same six-hour partition boundary.
The two opposite predicates require one cutoff owner to avoid gaps or overlaps after future edits.

#### Evidence

- `src/NzbDrone.Core/HealthCheck/Checks/IndexerStatusCheck.cs:33-35` uses `AddHours(-6)` with `After`.
- `src/NzbDrone.Core/HealthCheck/Checks/IndexerLongTermStatusCheck.cs:33-35` uses the same value with `Before`.
- Both checks partition the same `InitialFailure` timeline.

#### Shared change pressure

Any change to the meaning of a long-term indexer failure must update both sides of the same boundary.

#### Impact

A one-sided cutoff edit can make failures appear in both checks or neither check.
No current boundary gap, overlap, or incorrect Health Check has been reproduced.

#### Proposed direction

Define `LongTermFailureAge` once on the long-term check and reference it from both predicates.

#### Risks and boundaries

Keep the two Health Check reasons, messages, and severity results separate.
Do not introduce a shared hierarchy solely for one value.

#### Verification

- Evaluate failures immediately before and after the shared cutoff.
- Confirm each failure appears in exactly one Health Check.
- Search for any remaining independent six-hour indexer-status cutoff.

#### Missing publication evidence

- Search Sonarr issues and pull requests for indexer Health Check boundary work.
- Identify existing focused coverage for both checks.

## Notification Findings

### ISSUE-2026-013 — discord: four event paths duplicate series artwork mapping

Status: Hold — output duplication is source-proven; current event divergence is not established.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; user-visible impact is not measured.
Internal priority: Low.
Confidence: High.
Type: DRY — output duplication.
Publication target: Undecided.

#### Summary

Four Discord event paths duplicate the same configured poster and fanart selection.
The shared mapping is independent of each event's title, fields, color, and message.

#### Evidence

- `src/NzbDrone.Core/Notifications/Discord/Discord.cs:157-170` contains the download-event copy.
- `src/NzbDrone.Core/Notifications/Discord/Discord.cs:271-284` contains the import-complete copy.
- `src/NzbDrone.Core/Notifications/Discord/Discord.cs:404-417` contains the series-add copy.
- `src/NzbDrone.Core/Notifications/Discord/Discord.cs:443-456` contains the series-delete copy.
- All four inspect the same settings and map the same cover types to `Thumbnail` and `Image`.

#### Shared change pressure

Discord artwork settings and cover selection form one output policy across series-related events.

#### Impact

A one-sided artwork change can make Discord events render different images under the same settings.
No current event-specific poster or fanart divergence has been reproduced.

#### Proposed direction

Extract `ApplySeriesArtwork(embed, series)` and call it from the four event paths.
Keep event-specific embed construction explicit.

#### Risks and boundaries

Do not create a generic embed builder or merge event-specific fields.
Preserve missing-image behavior and existing settings semantics.

#### Verification

- Exercise poster-only, fanart-only, both-enabled, and missing-image cases.
- Confirm all four events call one artwork mapper.
- Verify event-specific titles, fields, colors, and timestamps remain unchanged.

#### Missing publication evidence

- Search Sonarr issues and pull requests for Discord artwork or embed refactoring.
- Identify existing notification coverage or a focused payload review path.

## Command Findings

### ISSUE-2026-028 — commands: completed task messages leave the API after five minutes

Status: Hold — UI reproduction, payload measurement, and delivery-mode selection are pending.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; user impact is reported upstream but not independently reproduced.
Internal priority: Medium.
Confidence: High.
Type: UX lifecycle — short-lived completed-command visibility.
Publication target: Existing issue comment.

#### Summary

Completed commands leave the in-memory queue and `/command` response after five minutes.
Users can therefore lose existing task progress messages before they inspect a completed manual search or task.

#### Evidence

- `src/NzbDrone.Core/Messaging/Commands/CommandQueueManager.cs:235-246` removes commands older than five minutes.
- `src/NzbDrone.Core/Jobs/TaskManager.cs:76-80` runs `MessagingCleanupCommand` every five minutes.
- `src/Sonarr.Api.V5/Commands/CommandController.cs:79-87` serves the current in-memory queue through `/command`.
- `frontend/src/Commands/useCommands.ts:17-27` refetches that response every five minutes.
- `src/NzbDrone.Core/Messaging/Commands/CommandRepository.cs:25-30` retains persisted commands for one day.
- Sonarr issue #8523 reports disappearing task context and records a maintainer suggestion of 20–30 minutes:
  https://github.com/Sonarr/Sonarr/issues/8523

#### Shared change pressure

Command cleanup, API visibility, and frontend task messages consume one completed-command retention decision.

#### Impact

Existing command messages become unreachable through `/command` after the in-memory cleanup.
Longer retention does not create missing search rejection details or permanent task history.

#### Proposed direction

Define an owner-local `CompletedCommandRetention` of 20 minutes in `CommandQueueManager`.
Use it only for in-memory cleanup and leave the one-day database retention unchanged.

#### Risks and boundaries

Busy installations will retain more command bodies and exception strings and return larger `/command` payloads.
Do not add a user setting, new activity page, client-side history store, or persistence migration in this change.

#### Verification

- Update the existing `CommandQueueManagerFixture` for the intentional retention contract change.
- Retain a 10-minute-old completed command and remove one older than 20 minutes after `CleanCommands`.
- Measure command count and `/command` payload size on a busy instance before considering a longer window.

#### Missing publication evidence

- Reproduce message visibility before and after the five-minute cleanup in the current UI.
- Measure representative in-memory command counts and API payload growth.
- Complete prior-art research and confirm whether issue #8523 is the canonical target for this evidence.

## Tooling Findings

### ISSUE-2026-024 — test runner: failed test processes are reported as success

Status: Hold — a passing invocation with the pinned SDK and clean contribution branch are pending.
Delivery mode: Pull request.
Location: Not published.
Evidence class: Source-proven; non-zero propagation is observed after the fix.
Internal priority: High.
Confidence: High.
Type: Tooling correctness — masked process failure.
Publication target: New pull request.

#### Summary

`scripts/test.sh` converts every `dotnet test` result into a successful process exit.
Callers cannot use the wrapper's status to distinguish passing and failing test runs.

#### Evidence

- `scripts/test.sh:68-73` captures the `dotnet test` exit status in both supported run modes.
- `scripts/test.sh:79-84` treats every non-negative status as failure text and exits with `0`.
- Process exit statuses are non-negative, so the branch that propagates `EXIT_CODE` is unreachable.
- `AGENTS.md:251-253` explicitly warns that the wrapper can report success after failed tests.
- Current upstream `v5-develop` at `818ac70df13c84f0ef41d18e6c45d095b6ea22ae` retains the unreachable propagation branch.
- Fork commit `c3a8fb47a` propagates the captured status; a real `dotnet test` SDK failure exited `155`.
- Invalid platform, test type, and run type retained exit codes `1`, `2`, and `3`.
- Open and closed upstream searches found test-script relocation and path fixes but no exit-status fix or competing implementation.
- Current GitHub test actions invoke `dotnet test` directly rather than this wrapper.
- The legacy Docker Mono caller omits the required run-mode argument and discards status through later commands.

#### Shared change pressure

Unit, integration, automation, and coverage modes expose one wrapper-level pass-or-fail contract.

#### Impact

Every actual test-runner failure is masked from shells and automation that trust the wrapper exit status.
The current success path also prints the misleading message `Failed tests: 0`.

#### Proposed direction

Return the captured `EXIT_CODE` directly after either `dotnet test` invocation.
Emit failure context only for a non-zero status and keep argument validation exit codes unchanged.

#### Risks and boundaries

Do not change category filters, logging, coverage settings, platform setup, test assembly selection, or downstream callers here.
Direct callers that accidentally relied on the broken zero status will begin receiving the real failure.

#### Verification

- Invoke the repository script with a deliberately invalid test directory and confirm a non-zero exit.
- Run the normal Unit mode and confirm a passing run exits `0`.
- Confirm invalid platform, test type, and run type retain exit codes `1`, `2`, and `3`.

#### Missing publication evidence

- Run a normal passing invocation with the pinned .NET SDK `10.0.302` and confirm exit `0`.
- Prepare a clean contribution branch from current upstream `v5-develop`.

### ISSUE-2026-025 — test runner: hard-coded assembly list omits Sonarr.Http.Test

Status: Hold — built-artifact discovery and cross-platform shell verification are pending.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; skipped fixture execution has not been observed in runner output.
Internal priority: High.
Confidence: High.
Type: Tooling coverage — incomplete test assembly discovery.
Publication target: Undecided.

#### Summary

`scripts/test.sh` maintains a manual assembly list even though it defines an unused `*Test.dll` pattern.
The list omits the live `Sonarr.Http.Test` project and requires another edit for every future test assembly.

#### Evidence

- `scripts/test.sh:6-8` defines `TEST_PATTERN` but separately hard-codes ten assemblies.
- `scripts/test.sh:62-66` builds the runner arguments only from that hard-coded list.
- `src/Sonarr.Http.Test/Sonarr.Http.Test.csproj:1-8` defines the omitted test project.
- `src/Sonarr.Http.Test/Frontend/Mappers/BackupFileMapperFixture.cs` contains a live fixture.
- `src/Sonarr.Http.Test/Frontend/Mappers/StaticResourceMapperBaseFixture.cs` contains another live fixture.
- `AGENTS.md:251-253` explicitly records that the assembly list omits `Sonarr.Http.Test.dll`.

#### Shared change pressure

Every built test project has one reason to be discovered by the repository-owned test wrapper.

#### Impact

Wrapper runs cannot execute the two `Sonarr.Http.Test` fixtures because their assembly is never passed to `dotnet test`.
Future test projects can repeat the omission until the manual list is updated.

#### Proposed direction

Expand the existing `*Test.dll` pattern into a Bash array after `TEST_DIR` normalization.
Use `nullglob`, fail clearly when no assemblies match, and pass the array to the existing runner command.

#### Risks and boundaries

Confirm that no helper assembly uses the `*Test.dll` suffix and that .NET 10 accepts the expanded DLL set.
Preserve platform filters, category filters, coverage settings, and deterministic argument handling.

#### Verification

- Build `_tests`, run Unit mode, and confirm `Sonarr.Http.Test.dll` appears in the actual runner invocation.
- Run `BackupFileMapperFixture` or `StaticResourceMapperBaseFixture` through the resulting wrapper path.
- Exercise an empty test directory and confirm the script fails before invoking `dotnet test`.

#### Missing publication evidence

- Inspect the complete built `_tests` assembly set on Linux, macOS, and Windows.
- Verify multiple-DLL `dotnet test` behavior with the pinned .NET 10 SDK.
- Search Sonarr issues and pull requests for wildcard test discovery and `Sonarr.Http.Test` coverage.

## Performance Findings

### ISSUE-2026-014 — frontend series: single-item hooks rebuild the full series index

Status: Hold — representative render and allocation measurements are pending.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; performance impact is not measured.
Internal priority: High.
Confidence: High.
Type: Performance — repeated indexing.
Publication target: Undecided.

#### Summary

Each `useSeries` hook instance builds and retains a complete ID map for the same React Query series snapshot.
Row-level `useSingleSeries` consumers therefore duplicate work and memory instead of sharing one index.

#### Evidence

- `frontend/src/Series/useSeries.ts:610-616` builds `new Map` from every series inside hook-local `useMemo`.
- `frontend/src/Series/useSeries.ts:665-674` calls `useSeries` for each `useSingleSeries` consumer.
- Series index rows, queue rows, and calendar events call `useSingleSeries` per rendered item.
- The series index uses virtualization, which bounds mounted consumers but does not remove the duplicate maps.

#### Shared change pressure

Every single-series lookup consumes the same `/series` snapshot and has one reason to share its ID index.

#### Impact

Render-time CPU and retained map memory scale with mounted consumers multiplied by library size.
Representative latency, allocation, and heap impact have not been measured.

#### Proposed direction

Move map creation to one reference-memoized selector owned by the series query data.
Replace the shared map when React Query supplies a new data reference.

#### Risks and boundaries

Do not introduce a new global store or an unbounded multi-version cache.
Preserve React Query freshness, structural sharing, and the current empty-data behavior.

#### Verification

- Measure render duration and retained heap for a large library before and after the change.
- Exercise series index, queue, calendar, and series-detail consumers after a query refresh.
- Confirm every consumer observes updated series objects after cache mutation or invalidation.

#### Missing publication evidence

- Benchmark representative large-library rendering and retained allocations.
- Search Sonarr issues and pull requests for current series-hook or frontend normalization work.
- Verify the finding against current `upstream/develop`.

### ISSUE-2026-015 — import lists: sync repeatedly scans stable ID collections

Status: Hold — representative import-list benchmarks and upstream prior-art are pending.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; performance impact is not measured.
Internal priority: High.
Confidence: High.
Type: Performance — repeated linear joins.
Publication target: Undecided.

#### Summary

Import-list processing repeatedly scans definitions, exclusions, existing series, and the growing add queue by stable IDs.
Library cleanup also scans every stored list item for every library series.

#### Evidence

- `src/NzbDrone.Core/ImportLists/ImportListSyncService.cs:146` scans import-list definitions per item.
- `ImportListSyncService.cs:220` scans every exclusion per item.
- `ImportListSyncService.cs:229` reverse-scans the full series-to-TVDB dictionary per item.
- `ImportListSyncService.cs:240` scans the growing `seriesToAdd` list per item.
- `ImportListSyncService.cs:372-379` materializes matching list items for every library series.

#### Shared change pressure

These joins all consume stable identifiers already available before their processing loops begin.

#### Impact

CPU and temporary allocations grow superlinearly with list size, library size, and queued additions.
Representative sync duration and allocation impact have not been measured.

#### Proposed direction

Build dictionaries and hash sets for definitions, exclusions, and existing series once per sync.
Keep the ordered `seriesToAdd` list and add a separate TVDB-ID lookup for pending additions.

#### Risks and boundaries

Preserve list order, duplicate handling, tag merging, exclusion behavior, and existing-series precedence.
Do not replace provider-specific mapping or network lookups with a generic import-list framework.

#### Verification

- Measure sync duration and allocations with large list and library snapshots.
- Compare added, skipped, excluded, tagged, and unmonitored series before and after indexing.
- Confirm duplicate list entries retain their current tag-merging and insertion order.

#### Missing publication evidence

- Benchmark realistic large import lists and libraries.
- Search Sonarr issues and pull requests for import-list sync performance work.
- Verify current behavior and line locations against `upstream/develop`.

### ISSUE-2026-016 — media cleanup: file and episode lists scan each other

Status: Hold — scan benchmarks and focused lifecycle verification are pending.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; performance impact is not measured.
Internal priority: High.
Confidence: High.
Type: Performance — reciprocal linear membership checks.
Publication target: Undecided.

#### Summary

Media-file cleanup checks every file against all episodes and every episode against all files.
It also updates each episode whose file ID is missing through an individual repository call.

#### Evidence

- `src/NzbDrone.Core/MediaFiles/MediaFileTableCleanupService.cs:52` scans episodes for every series file.
- `MediaFileTableCleanupService.cs:74-81` scans series files for every episode and updates matches individually.
- `src/NzbDrone.Core/MediaFiles/DiskScanService.cs:134` invokes cleanup during each series disk scan.
- `src/NzbDrone.Core/Tv/EpisodeService.cs:172-174,200-203` exposes equivalent single and batch update paths.

#### Shared change pressure

File-assignment validity is one ID-membership decision over the two snapshots loaded at the start of cleanup.

#### Impact

Membership work is proportional to episodes multiplied by files and repeats during series scans.
Scan latency, comparison counts, and database-write savings have not been measured.

#### Proposed direction

Build hash sets for assigned and present episode-file IDs before both loops.
Collect episodes requiring the existing update and submit them through the batch update path.

#### Risks and boundaries

Keep media-file deletion events, delete reasons, missing-file handling, and episode detachment semantics unchanged.
Do not batch or bypass the deletion lifecycle itself.

#### Verification

- Measure cleanup time for a series with many episodes and files.
- Compare deleted files, delete reasons, and final episode-file links.
- Confirm missing-file and no-linked-episode events still execute in the same order.

#### Missing publication evidence

- Benchmark representative large-series disk scans.
- Identify existing focused coverage for media-file cleanup and episode detachment.
- Search upstream issues and pull requests for scan or cleanup performance work.

### ISSUE-2026-017 — calendar: each episode linearly scans all loaded series

Status: Hold — endpoint benchmarks and upstream prior-art are pending.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; performance impact is not measured.
Internal priority: High.
Confidence: High.
Type: Performance — repeated linear lookup.
Publication target: Undecided.

#### Summary

Calendar endpoints load all series and use `SingleOrDefault` over that list for each episode in the requested window.
The same join shape exists in JSON and feed paths across V3 and V5.

#### Evidence

- `src/Sonarr.Api.V5/Calendar/CalendarController.cs:37-50` loads all series and scans them per episode.
- `src/Sonarr.Api.V5/Calendar/CalendarFeedController.cs:41-55` repeats the same lookup.
- `src/Sonarr.Api.V3/Calendar/CalendarController.cs:38-49` contains the V3 JSON equivalent.
- `src/Sonarr.Api.V3/Calendar/CalendarFeedController.cs:42-54` contains the V3 feed equivalent.
- `frontend/src/Calendar/useCalendar.ts:127-140` reaches the V5 JSON endpoint from the calendar UI.

#### Shared change pressure

All four endpoints join episodes to the same already-loaded series snapshot by `SeriesId`.

#### Impact

Lookup CPU grows with episodes in the window multiplied by total library series.
Endpoint latency and allocation impact have not been measured.

#### Proposed direction

Create one ID dictionary from the existing `allSeries` snapshot in each endpoint.
Replace only the per-episode lookup and leave the database query and response flow unchanged.

#### Risks and boundaries

Preserve tag filtering, missing-series skips, episode ordering, feed fields, and API-version contracts.
Do not introduce a new batch query or shared cross-version controller abstraction for this fix.

#### Verification

- Measure JSON and ICS endpoint duration with a large library and wide calendar window.
- Compare response models, ordering, tag filters, and subresources semantically.
- Confirm missing series continue to be skipped.

#### Missing publication evidence

- Benchmark representative calendar requests.
- Search Sonarr issues and pull requests for calendar performance or lookup work.
- Verify all four paths against current `upstream/develop`.

### ISSUE-2026-018 — frontend episode files: context consumers repeat full-array lookup

Status: Hold — render and allocation measurements are pending.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; performance impact is not measured.
Internal priority: High.
Confidence: High.
Type: Performance — repeated context lookup.
Publication target: Undecided.

#### Summary

`EpisodeFileProvider` exposes only an array, so each `useEpisodeFile` consumer scans every file by ID.
Series, calendar, Wanted, and episode-detail views can repeat the same lookup across rows and cells.

#### Evidence

- `frontend/src/EpisodeFile/EpisodeFileProvider.tsx:10-24` stores the file array directly in context.
- `EpisodeFileProvider.tsx:27-36` runs `find` over the array for every hook consumer.
- `frontend/src/Series/Details/SeriesDetailsProvider.tsx:10-16` loads every file for the series into that context.
- `frontend/src/Series/Details/EpisodeRow.tsx:94` performs one row-level lookup.
- Status, quality, language, media-info, summary, and calendar components also consume `useEpisodeFile`.

#### Shared change pressure

All consumers resolve IDs against one provider-owned episode-file snapshot.

#### Impact

Render-time lookup work scales with consumers multiplied by files in the provider snapshot.
Representative rendering and allocation impact have not been measured.

#### Proposed direction

Let the provider expose a memoized value containing the ordered items and one ID map.
Make `SeriesDetailsProvider` compose `EpisodeFileProvider` instead of writing the context directly.

#### Risks and boundaries

Keep fetching, query invalidation, item order, and provider filters unchanged.
Do not combine this change with normalization of unrelated episode or queue queries.

#### Verification

- Measure render duration in series, calendar, and Wanted views with many episode files.
- Confirm file details update after query refresh and deletion.
- Inspect provider and consumer render counts to avoid an unstable context value.

#### Missing publication evidence

- Benchmark representative file-heavy views.
- Search Sonarr issues and pull requests for episode-file context or frontend normalization work.
- Identify the narrowest existing UI verification path.

### ISSUE-2026-019 — queue: bulk removal rebuilds pending state for every ID

Status: Hold — request benchmarks and exact error-contract verification are pending.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; performance impact is not measured.
Internal priority: High.
Confidence: High.
Type: Performance — repeated queue reconstruction.
Publication target: Undecided.

#### Summary

Queue bulk removal resolves each requested ID through a fresh pending-queue reconstruction.
Tracked-download fallback also performs a linear queue lookup per ID before any removal begins.

#### Evidence

- `src/Sonarr.Api.V5/Queue/QueueController.cs:94-118` resolves all IDs before executing removals.
- `src/NzbDrone.Core/Download/Pending/PendingReleaseService.cs:194-226` maps, groups, and sorts the pending queue.
- `PendingReleaseService.cs:270-272` rebuilds that queue for each `FindPendingQueueItem` call.
- `src/NzbDrone.Core/Queue/QueueService.cs:36-39` scans the tracked queue by ID.
- `QueueController.cs:120-128` starts mutation only after the lookup loop completes.

#### Shared change pressure

Bulk removal resolves many IDs against one stable pre-mutation pending and tracked snapshot.

#### Impact

Request CPU and temporary allocations multiply with selected IDs and queue size.
Bulk-removal latency has not been measured.

#### Proposed direction

Build pending and tracked ID dictionaries once before the collection loop.
Keep the subsequent removal order and duplicate elimination unchanged.

#### Risks and boundaries

Preserve unknown-ID exceptions, mixed pending and tracked handling, duplicates, and removal side effects.
Do not reuse a pre-mutation snapshot for `grab/bulk`, which mutates pending releases after each grab.

#### Verification

- Measure bulk removal with many mixed IDs and large pending and tracked queues.
- Compare duplicate, unknown, pending-only, tracked-only, and mixed request outcomes.
- Confirm removal order and download-client side effects remain unchanged.

#### Missing publication evidence

- Benchmark representative bulk-removal requests.
- Search Sonarr issues and pull requests for queue lookup or bulk-action work.
- Identify focused controller coverage for mixed queue IDs and error behavior.

### ISSUE-2026-020 — history: download ID recovery repeatedly scans one snapshot

Status: Hold — history-size benchmarks and focused result verification are pending.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; performance impact is not measured.
Internal priority: Medium.
Confidence: High.
Type: Performance — repeated membership and grouping scans.
Publication target: Undecided.

#### Summary

Missing-download-ID recovery repeatedly scans the same history snapshot through list and lazy-enumerable membership checks.
The path is used for new imports whose event does not already contain a download ID.

#### Evidence

- `src/NzbDrone.Core/History/HistoryService.cs:105-109` filters history with list-backed episode membership.
- `HistoryService.cs:111-115` leaves processed download IDs lazy and calls `Contains` while scanning history.
- `HistoryService.cs:121-138` filters remaining grabs again for each imported episode.
- `HistoryService.cs:196-208` reaches this recovery path when `EpisodeImportedEvent.DownloadId` is empty.

#### Shared change pressure

Download ID recovery classifies one fixed history result by episode and processed download ID.

#### Impact

CPU and temporary lists can grow superlinearly with retained history for the same series and quality.
Import latency and realistic history cardinality have not been measured.

#### Proposed direction

Use hash sets for membership and one lookup grouped by episode ID.
Retain the current imported-episode iteration order when selecting the final download ID.

#### Risks and boundaries

Preserve first-match behavior, ambiguity handling, and every current `null` result.
Do not add cross-event caching or change history query freshness in this optimization.

#### Verification

- Measure recovery time across increasing history sizes.
- Compare resolved download IDs and all ambiguity and `null` outcomes.
- Confirm event handlers continue to observe the same history state.

#### Missing publication evidence

- Benchmark the path with representative long-lived series history.
- Identify focused history coverage for manual and API imports without a download ID.
- Search upstream issues and pull requests for download ID recovery work.

### ISSUE-2026-021 — XEM: every mapping scans the complete episode list

Status: Hold — mapped-series benchmarks and upstream prior-art are pending.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; performance impact is not measured.
Internal priority: Low.
Confidence: High.
Type: Performance — repeated composite-key lookup.
Publication target: Undecided.

#### Summary

XEM mapping resolves each TVDB season and episode pair through a full scan of the series episode list.
The complete episode snapshot is already loaded before mapping begins.

#### Evidence

- `src/NzbDrone.Core/DataAugmentation/Xem/XemService.cs:40-48` fetches mappings and all series episodes.
- `XemService.cs:58-62` calls `SingleOrDefault` over all episodes for every mapping.
- `XemService.cs:83-90` performs extrapolation and one batch update after mapping.
- `XemService.cs:235-255` reaches the path only for series with available XEM mapping.

#### Shared change pressure

Every mapping uses the same composite identity of TVDB season and episode number.

#### Impact

Mapping CPU grows with mapping count multiplied by episode count.
The path is secondary and its cost relative to XEM I/O has not been measured.

#### Proposed direction

Build one dictionary keyed by `(SeasonNumber, EpisodeNumber)` before the mapping loop.
Replace only the per-mapping lookup and preserve loop order.

#### Risks and boundaries

Preserve invalid-mapping handling, logs, extrapolation, and final episode update behavior.
Do not cache mappings across refreshes or change XEM freshness.

#### Verification

- Measure mapped-series refresh time and the mapping phase separately.
- Compare every scene-number and `UnverifiedSceneNumbering` field.
- Confirm missing TVDB episodes retain the current skip and log behavior.

#### Missing publication evidence

- Benchmark a large XEM-mapped series and isolate CPU from network time.
- Search Sonarr issues and pull requests for XEM refresh performance work.
- Verify current mapping invariants against `upstream/develop`.

### ISSUE-2026-022 — episode refresh: known IDs trigger individual database reads

Status: Hold — query-count measurement and focused ordering verification are pending.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; performance impact is not measured.
Internal priority: Low.
Confidence: High.
Type: Performance — N+1 database lookup.
Publication target: Undecided.

#### Summary

Post-refresh search keeps all recently changed episode IDs but reloads each episode through an individual database query.
The episode service already exposes a batch method for the same ID set.

#### Evidence

- `src/NzbDrone.Core/Tv/EpisodeRefreshedService.cs:39-49` calls `GetEpisode` once for every cached ID.
- `EpisodeRefreshedService.cs:67-98` builds and stores the complete ordered ID list.
- `src/NzbDrone.Core/Tv/EpisodeService.cs:69-72` exposes `GetEpisodes(IEnumerable<int>)`.
- The search command is created only after all episode reads finish.

#### Shared change pressure

The cached ID list is the sole input for loading, missing-file filtering, and search-command creation.

#### Impact

Database roundtrips grow linearly with recently added or renumbered episodes.
Query latency and realistic batch sizes have not been measured.

#### Proposed direction

Load the IDs once through `GetEpisodes(IEnumerable<int>)` and index the result by ID.
Reconstruct the result in the cached ID order before creating the search command.

#### Risks and boundaries

Preserve missing-file filtering, episode ordering, absent-ID behavior, and one final command.
Do not parallelize episode searches or change command backpressure.

#### Verification

- Count database statements for a refresh containing multiple eligible episodes.
- Compare command episode IDs, order, and missing-file exclusions.
- Confirm an absent episode ID retains current failure or skip behavior.

#### Missing publication evidence

- Measure query count and duration for representative refresh batches.
- Identify focused episode-refresh and post-scan coverage.
- Search upstream issues and pull requests for this N+1 lookup.

### ISSUE-2026-023 — archives: failed TGZ extraction leaves nested streams open

Status: Hold — handle growth is source-proven; a failing extraction has not been reproduced.
Delivery mode: Undecided.
Location: Not published.
Evidence class: Source-proven; runtime handle growth is not measured.
Internal priority: Low.
Confidence: High.
Type: Resource lifecycle — missing failure-path disposal.
Publication target: Undecided.

#### Summary

TGZ extraction manually closes its archive and streams only after successful extraction.
An exception before those calls leaves the nested resources undisposed.

#### Evidence

- `src/NzbDrone.Common/ArchiveService.cs:107-113` opens the input, GZip, and TAR resources.
- `ArchiveService.cs:113` can throw while extracting contents.
- `ArchiveService.cs:114-117` closes the resources only on the success path.
- `ArchiveService.cs:31-38` routes every non-ZIP archive through this method.
- `src/NzbDrone.Core/Update/InstallUpdateService.cs:138-140` reaches archive extraction for update packages.

#### Shared change pressure

The archive service owns the complete lifetime of all three nested extraction resources.

#### Impact

Each failed extraction can retain file or compression resources until later cleanup.
Repeated handle growth and user-visible impact have not been reproduced or measured.

#### Proposed direction

Use deterministic disposal or `try/finally` for all three resources.
Dispose in reverse construction order while preserving the original exception.

#### Risks and boundaries

Confirm SharpZipLib ownership rules before relying on outer-resource disposal of inner streams.
Preserve extraction, validation, destination, and exception behavior.

#### Verification

- Repeat extraction of a deliberately corrupted TGZ archive.
- Observe process handle counts and confirm they remain stable.
- Confirm the same exception reaches the caller and successful extraction remains unchanged.

#### Missing publication evidence

- Reproduce a failing TGZ extraction and record handle counts.
- Search Sonarr issues and pull requests for archive disposal or update extraction failures.
- Verify SharpZipLib disposal ownership from the pinned dependency source.