# Issue and Pull Request Publication Status

This file is the sole source of truth for every finding's ID, delivery mode, lifecycle status, evidence, and location.
Read and update this ledger instead of inferring state from chat history, clone reports, or earlier reviews.
`FORMAT.md` owns research, drafting, implementation authorization, approval, and publication rules.

Next finding ID: ISSUE-2026-014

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
