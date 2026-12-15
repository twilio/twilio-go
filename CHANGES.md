twilio-go changelog
====================

[2026-12-15] Version 1.34.1
---------------------------
**Accounts**
- Add private BlockList Networks API to block carrier networks by MCC-MNC and list the MCC-MNC catalog
- Add private BlockList Numbers API to block phone numbers and 1k prefixes for Messaging and Verify
- Add Messaging GeoPermissions Inheritance API to fetch, enable or disable sub-account inheritance of SMS Geo Permissions

**Api**
- # API Changes
- ## 2026-12-10
- The operations are gated by `api.audiences.enabled` alone: removed `api.unified.version.preview` from every operation's `betaFeature` and from every transaction's `betaFeaturesEnabled`.
- `DeleteSnapshot` declares the `Idempotency-Key` header. The API already honoured it; a retried delete with the same key replays the original `202`.
- `CreateSnapshot`: the description says it creates an immutable snapshot.
- `ListAudienceSchemas`: removed the `includeSample` query parameter, which always returned `400`, and `sampleValues` from schema elements.
- `SchemaMetadata`: `version`, `identifierType` and `constraints` are nullable, as is `SchemaElement.description`, matching the responses. `version` is set on trait group elements only.
- **Content updates**:
- `ListAudienceSchemas` example: the Contact and Identity elements no longer show a `version`, and the transaction test expects `version: null` on them, as the API returns.
- ## 2026-12-08
- **Added 2 new path(s)**, enabled in `dev-us1` and `stage-us1`:
- `/v1/AudienceSchemas` (ListAudienceSchemas)
- `/v1/AudienceSchemas/Validations` (CreateAudienceSchemaValidations)
- ## 2026-12-07
- Enabled the API in `stage-us1` and `prod-us1`
- ## 2026-12-04
- `AudienceOperation.error` is the shared `Error` schema, the same shape as a synchronous error response. Removed `AudienceOperationError`.
- The Audiences operations use the shared error responses (`BadRequest`, `Unauthorized`, `Forbidden`, `NotFound`, `PreconditionFailed`, `UnprocessableContent`, `TooManyRequests`). Removed the `Audience*` copies, which had the same bodies.
- **Content updates**:
- `BadRequest` shows only the general examples; operations that can return a specific `400` list it in their own response.
- ## 2026-12-03
- Replaced the unified Cohorts API (`spec/api/v1/cohorts`, removed) with this Audiences API. Its earlier log is below.
- Removed `storeType` from `CreateAudienceRequest` and from snapshot store sources; a store is identified by `storeId` alone. Removed `StoreType`.
- A snapshot's store source is `StoreSource` (`storeId` + `criteria`), replacing `AudienceStoreSource`, and the `202` response is `Accepted`, replacing `AudienceAccepted` (no wire change).
- ## 2026-11-18
- **Added 6 new path(s)**:
- `/v1/Audiences` (ListAudiences, CreateAudience)
- `/v1/Audiences/{audienceId}` (FetchAudience, PatchAudience, DeleteAudience)
- `/v1/AudienceSnapshots` (ListSnapshots, CreateSnapshot)
- `/v1/AudienceSnapshots/{snapshotId}` (FetchSnapshot, DeleteSnapshot)
- `/v1/AudienceSnapshots/{snapshotId}/Profiles` (ListSnapshotProfiles)
- `/v1/AudienceOperations/{operationId}` (FetchAudienceOperation)
- # Earlier history: the unified Cohorts API
- Until 2026-12-03 the unified API served the Cohort resources, from `spec/api/v1/cohorts`
- (2026-11-03 to 2026-12-03) and before that from this folder. Its log follows.
- ## 2026-11-17
- Added the computed trait operations: `/v1/ComputedTraitDefinitions`, `/v1/ComputedTraits` and `/v1/ComputedTraitOperations`.
- ## 2026-11-05
- `iamOperation` names carry the `/v1` prefix, for example `GET-/v1/Cohorts`.
- Docs visibility is `public` again.
- Added the `CohortUpdateAccepted` response, and the error examples say `storeType` and `storeId` must be provided together.
- ## 2026-11-04
- Docs visibility set to `hidden`.
- ## 2026-11-03
- Moved the spec from `spec/api/v1/audiences` to `spec/api/v1/cohorts`.
- ## 2026-10-23
- Renamed the label schemas to tags: `ResourceLabels` to `ResourceTags`, `ResourceLabelsPatch` to `ResourceTagsPatch` and `Labels` to `Tags`.
- Restored the CORS `options` operations, which the previous deploy dropped.
- ## 2026-10-20
- Added a CORS `options` operation to every path.
- ## 2026-10-14
- The API is documented publicly at `beta` maturity (was `private` and `preview`).
- Removed `readOnly` from the cohort snapshot ID schema and from one snapshot `profileCount` property.
- ## 2026-10-02
- Simplified the `instance` and `pointer` descriptions of the error schema.
- ## 2026-09-29
- Normalized operationIds: `UpdateCohort` is `PatchCohort` and `FetchOperation` is `FetchCohortOperation`.
- `partitionCount` and `partitionCountOverride` reference the shared `PartitionCount` schema.
- ## 2026-09-22
- Simplified the `criteria` field description.
- ## 2026-09-18
- Moved `readOnly` on the snapshot count fields (`profileCount`, `partitionCount`) from the shared schema to the response usage sites, so the counts stay read-only in responses (no change for API consumers).
- ## 2026-09-17
- Renamed 3 `Get*` operations to `Fetch*` to match the operationId standard: `FetchCohort`, `FetchSnapshot`, `FetchOperation`.
- Removed the unused `ExpressionId` schema and made the operation error example cohort-native, so no `aud_` identifiers remain in the spec.
- Kept `libraryVisibility: hidden` across the whole surface (info, path items, and operations).
- ## 2026-09-08
- Removed the deprecated header-based-versioning unified specs, consolidating audiences onto the path-based `api.twilio.com/v1` surface.
- ## 2026-08-31
- Published the unified audiences spec at `api.twilio.com/v1`.
- ## 2026-08-26
- Fixed the Cohort operation response mapping in the unified audiences API.
- ## 2026-08-19
- Migrated the unified audiences spec to the Cohort surface (Audiences renamed to Cohorts).
- Switched `downstreamServiceName` to `audiences-domain`.
- ## 2026-08-05
- Added the `api.unified.version.preview` beta feature.
- Made the unified APIs available in prod us1.
- ## 2026-07-30
- Fixed example values.
- ## 2026-07-29
- Added the initial version of the audiences API to the unified APIs.
- ## 2026-12-02
- The `Location` header of a created Redaction Configuration is now an absolute `https` URL.

**Audiences**
- ## 2026-12-07
- **The Audiences admin operations are available in prod** (`prod-us1`): `AdminListAudiences`, `AdminFetchAudience`, `AdminListAudienceSnapshots`, `AdminFetchAudienceSnapshot`, `AdminFetchAudienceOperation`, `AdminListAudienceOperations`, `AdminListAudienceSnapshotOperations` and `AdminListAccountAudienceOperations`.
- ## 2026-12-04
- **The Audiences admin operations are available in stage** (`stage-us1`): `AdminListAudiences`, `AdminFetchAudience`, `AdminListAudienceSnapshots`, `AdminFetchAudienceSnapshot`, `AdminFetchAudienceOperation`, `AdminListAudienceOperations`, `AdminListAudienceSnapshotOperations` and `AdminListAccountAudienceOperations`.
- **`AudienceOperation.error` is now the shared `Error` schema**, the same shape as a synchronous error response, with a required `code` (read off the error's `type`). Removed `AudienceOperationError`.
- **Renamed schemas** (no wire change): the Audiences store source is `StoreSource` (`storeId` and `criteria`), and the Cohorts one, which keeps `storeType`, is `CohortStoreSource`. Removed `AudienceStoreSource`.
- **The Audiences admin operations use the shared error responses** (`BadRequest`, `Unauthorized`, `Forbidden`, `NotFound`, `TooManyRequests`). Removed the `Audience*` copies, which had the same bodies.
- **Content updates**:
- `BadRequest` shows only the general examples; `storeTypeMissingStoreId` is listed only on `AdminListCohorts`, the one operation that can return it
- `AudienceOperationDetail` has an `audienceSnapshotFailed` example that includes `code`
- ## 2026-12-03
- **Removed properties from `Audience`**: `storeType`. It is no longer returned or required.
- **Removed the `storeType` query parameter** from `AdminListAudiences` (`/preview/Audiences`). The `storeId` filter no longer has to be paired with `storeType`, and the "storeType without storeId" 400 example is removed.
- **Changed the `AdminFetchAudienceSnapshot` response** (`/preview/AudienceSnapshots/{audienceSnapshotId}`): the snapshot is returned directly instead of wrapped in `{ "audienceSnapshot": ... }`. The `AudienceSnapshotDetailResult` schema is removed and the response references `AudienceSnapshot`.
- **`AudienceSnapshot.source`** now uses the new `AudienceStoreSource` schema (`storeId` and `criteria`, replacing `StoreSource`), which no longer carries `storeType`. The other shape, `AudienceSource` (`audienceId`), is unchanged.
- **Content updates**:
- Updated description for `AdminListAudiences`
- Updated schema description for `ProfileCount`
- Updated schema description for `PartitionCount`
- Updated the `StoreId` and `Tags` parameter descriptions
- Path parameters of the Audience, AudienceSnapshot and AudienceOperation operations (and the Cohort ones) now reference the shared ID schemas and show the TTID format (`aud_audience_...`, `aud_snapshot_...`, `aud_operation_...`)
- Audiences examples use `aud_audience_...` IDs, `/preview/Audiences` and `audiences` instead of the Cohorts values (`Error.instance`, `PaginationMeta.key`, `NotFound` and `BadRequest` examples)
- ## 2026-12-10
- **Content updates**:
- Removed parameter(s) from `ListAudienceSchemas`: includeSample
- Updated description for `CreateAudienceSnapshot`
- ## 2026-12-04
- **Added 2 new path(s)**:
- `/preview/AudienceSchemas` (ListAudienceSchemas)
- `/preview/AudienceSchemas/Validations` (CreateAudienceSchemaValidations)
- **Removed 3 path(s)**:
- `/preview/Audiences/Schemas` (ListSchemaElements)
- `/preview/Audiences/SchemaValidations` (CreateSchemaValidations)
- `/preview/Audiences/Schemas/{id}` (FetchSchema)
- ## 2026-12-03
- `AudienceOperation.error` is now the shared `Error` schema, the same shape as a synchronous error response, with a required `code` (read off the error's `type`, for example 24009). Removed `AudienceOperationError`
- Renamed schemas so the Audiences surface has the generic names (no wire change):
- the Audiences store source is `StoreSource` (`storeId` + `criteria`), and the Cohorts one, which keeps `storeType`, is `CohortStoreSource`; removed `AudienceStoreSource`
- the Audiences 202 response is `Accepted` and the Cohorts one is `CohortAccepted`; removed `AudienceAccepted`
- The Audiences operations use the shared error responses (`BadRequest`, `Unauthorized`, `Forbidden`, `NotFound`, `PreconditionFailed`, `UnprocessableContent`, `TooManyRequests`). Removed the `Audience*` copies, which had the same bodies
- **Content updates**:
- `BadRequest` shows only the general examples. Operations that can return a specific 400 list it in their own 400: the criteria examples on CreateAudience, UpdateAudience, CreateCohort and UpdateCohort, plus `tooManyVariables` on the create-snapshot operations, and `storeTypeMissingStoreId` on ListCohorts
- `AudienceOperationDetail` has an `audienceSnapshotFailed` example that includes `code`
- Added `prod-us1` to `supportedRealms` of the 11 Audiences operations (`/preview/Audiences`, `/preview/AudienceSnapshots`, `/preview/AudienceOperations`), enabling them in production
- Removed `storeType` from `CreateAudienceRequest`; an audience's store is identified by `storeId` alone. A request that still sends `storeType` is accepted, and the value is ignored
- `CreateAudienceSnapshot`: a store `source` is now `AudienceStoreSource` (`storeId` + `criteria`) instead of `StoreSource`, so it no longer has `storeType`
- **Content updates**:
- `CreateAudience` and `UpdateAudience` descriptions no longer list `storeType` as a required or immutable field, and the `CreateAudience` and `CreateAudienceSnapshot` examples no longer send it
- Updated the `CreateAudienceSnapshotRequest` and `AudienceStoreSource` descriptions to match
- `ListSchemaElements`: the `tags` parameter's schema has an example (`category:ROOT`)
- `ListComputedTraitDefinitions` example: the `twilio.frequency_cap` definition lists its `maxSends` parameter
- `ListComputedTraits` example: a second computed trait and a `nextToken`, showing a page with more to fetch

**Cdp**
- # API Changes
- ## 2026-11-26
- Add the CDP Admin API on the `cdp.admin-api` subdomain with `GET /v1/Whoami`, served by `cdp-oneadmin-gateway` in `dev-us1` and `stage-us1`.

**Content**
- Add the `twilio/pay` content type to the Content v1 `types`, with Pix, Boleto, payment link and One Tap (`payment_offsite_card`) payment methods

**Data-ingress**
- ## 2026-12-03
- **Added 4 new path(s)**:
- `/v1/ControlPlane/KnowledgeSources` (ListKnowledgeSources, CreateKnowledgeSource)
- `/v1/ControlPlane/KnowledgeSources/{sourceId}` (FetchKnowledgeSource, PatchKnowledgeSource, DeleteKnowledgeSource)
- `/v1/ControlPlane/KnowledgeSources/{sourceId}/Datasets` (ListKnowledgeDatasets, CreateKnowledgeDataset)
- `/v1/ControlPlane/KnowledgeSources/{sourceId}/Datasets/{datasetId}` (FetchKnowledgeDataset, PatchKnowledgeDataset, DeleteKnowledgeDataset)
- **Content updates**:
- `Dataset.sourceCategory` now includes `KNOWLEDGE`

**Iam**
- Changed the account access of the PUT /v1/Organization/AgentsRegistration/Permissions request: accountSids takes up to 100 accounts (was 20), and a subaccount can be chosen on its own. Each account is chosen by itself, so choosing a main account no longer covers its subaccounts (an agent is refused on a subaccount that is not chosen) and a subaccount sid is no longer a 400; account_type in account_access can now be SUBACCOUNT. A consent already made on a subaccount of a chosen main account stays valid until it is revoked. Deploy after id-oauth-authorizer-service, which accepts 100 accounts, so the spec does not promise more than the service accepts
- Added the nullable route_category (for example ACCOUNT_MCP, ORGANIZATION_MCP or ACCOUNT_CLI: the route category of the section's or part's context in the agent's category) to each of the sections of the GET /v1/Account/AuthorizedApps response, to each of the sections of an MCP or CLI connection in GET /v1/Account/AuthorizedApps/{consentSid}, GET /v1/Account/AuthorizedApps/list, GET /v1/Organization/AuthorizedApps/{consentSid} and GET /v1/Organization/AuthorizedApps, and to each part of the GET and PUT /v1/Organization/AgentsRegistration/Permissions response, so a client such as Console can read the permissions of a context with the resource grant category the service holds for it, for CLI as for MCP. The field is ignored in a request. It is null when the service that answered does not return it yet, so the spec can be deployed before the services. The Organization AuthorizedApps endpoints return it once id-oauth-provider runs with the authorizer client that carries it
- Added the nullable type (MCP or CLI) to the agent of the GET /v1/Account/AuthorizedApps response, so a consent page can tell a CLI flow from an MCP one when it loads, from the same call, and word its labels accordingly; a value it does not know is for a generic label, and the permissions to show come from route_category on each section. It is null when the service that answered does not return it yet. The type of a connection in the list and detail responses is unchanged
- Added the POST /v1/Ciam/PasswordEvents and POST /v1/Ciam/MfaEvents routes, the Destinations webhook sinks for CIAM's events, routed to id-user-service and id-mfa-service (dev-us1, stage-us1, prod-us1). Both pass the raw body (transparentBody) and the X-Twilio-Signature header and bodySHA256 query parameter downstream, so the services can check the signature

**Knowledge**
- ## 2026-12-13
- **Added 1 new path(s)**:
- `/v2/ControlPlane/KnowledgeMigrations/{accountSid}/KnowledgeBases/{kbId}/Knowledge/{knowledgeId}/Refresh` (AdminRefreshKnowledgeMigrationSource)
- ## 2026-12-11
- **Added 4 new path(s)**:
- `/v2/ControlPlane/KnowledgeMigrations/{accountSid}/NotCompletedSources` (AdminListKnowledgeMigrationNotCompletedSources)
- `/v2/ControlPlane/KnowledgeMigrations/{accountSid}/OrphanedKnowledgeBases` (AdminListKnowledgeMigrationOrphanedKnowledgeBases)
- `/v2/ControlPlane/KnowledgeMigrations/{accountSid}/AcceptedOrphanedKnowledgeBases` (AdminListKnowledgeMigrationAcceptedOrphanedKnowledgeBases, AdminCreateKnowledgeMigrationAcceptedOrphanedKnowledgeBase)
- `/v2/ControlPlane/KnowledgeMigrations/{accountSid}/AcceptedSources` (AdminListKnowledgeMigrationAcceptedSources, AdminCreateKnowledgeMigrationAcceptedSource)
- **Content updates**:
- `AdminListKnowledgeMigrationNotCompletedSources`, `AdminListKnowledgeMigrationOrphanedKnowledgeBases`, `AdminListKnowledgeMigrationAcceptedOrphanedKnowledgeBases`, `AdminCreateKnowledgeMigrationAcceptedOrphanedKnowledgeBase`, `AdminListKnowledgeMigrationAcceptedSources`, `AdminCreateKnowledgeMigrationAcceptedSource`: enabled in prod-us1
- `AdminListKnowledgeMigrationHistory`: `MigrationHistoryEntry` adds the `detail` string and four `event` values (`source_accepted`, `source_acceptance_removed`, `orphaned_knowledge_base_accepted`, `orphaned_knowledge_base_acceptance_removed`)
- `AdminListKnowledgeMigrationRuns`: `MigrationRun` adds `acceptedNotCompleted`, the not-completed replica records an operator accepted and `notCompleted` leaves out; the `notCompleted` description names the abandoned-upload File exclusion
- `AdminFetchKnowledgeMigrationReadiness`, `AdminCreateKnowledgeMigrationTransition` (dry run): `MigrationReadiness` adds the optional `acceptedSources` and `acceptedOrphanedKnowledgeBases` arrays
- `ReadinessFailure`: `condition` allows 7 (a knowledge base that left the control plane but still has records on the replica)
- ## 2026-12-09
- **Content updates**:
- `AdminFetchKnowledgeMigrationChunkCounts`: enabled in prod-us1
- `StorageCutoverError`: `reason` can be `M2_NOT_FINISHED` (a Pre-copy or Cutover that changes data, started while an account that owns knowledge bases is not `cnd_only` or has a transition running)
- `StorageCutoverProgress`: `waiting` can be `settle` (the wait for a flag change to reach every service)
- ## 2026-12-08
- **Added 1 new path(s)**:
- `/v2/ControlPlane/KnowledgeMigrations/{accountSid}/ChunkCounts` (AdminFetchKnowledgeMigrationChunkCounts)
- ## 2026-11-30
- **Content updates**:
- `AdminListKnowledgeChunks`: RestProxy adds the `X-Knowledge-One-Admin` header, so the downstream service checks the user's chunk access with XCS (Content Reader or a JIT grant). The gateway now requires Support Reader (`knowledge/read`) instead of `knowledge.chunks/list`
- ## 2026-11-26
- **Added 3 new path(s)**:
- `/v2/ControlPlane/KnowledgeStorageCutover` (AdminFetchKnowledgeStorageCutover)
- `/v2/ControlPlane/KnowledgeStorageCutover/Runs` (AdminListKnowledgeStorageCutoverRuns, AdminCreateKnowledgeStorageCutoverRun)
- `/v2/ControlPlane/KnowledgeStorageCutover/Runs/{runId}` (AdminFetchKnowledgeStorageCutoverRun)
- **Content updates**:
- `StorageCutoverRunCreate`, `StorageCutoverPlan`, `StorageCutoverRun`: the run can be `cutover` or `rollback` as well as `precopy`
- `StorageCutover`: `manual`, and `runsAllowed` can list `cutover` and `rollback`
- `StorageCutoverProgress`: `waiting` (`flip` or `unfreeze`) for a manual run

**Lookups**
- Rename the `operationId` of the Lookup Bulk Jobs endpoints (`GET/POST /v2/Jobs`, `GET /v2/Jobs/{JobSid}`, `PATCH /v2/Jobs/{JobSid}/stop`) to `ListLookupBulkJobs`, `CreateLookupBulkJob`, `FetchLookupBulkJob` and `PatchLookupBulkJob`, so they are included in the public spec and helper libraries

**Memory**
- ## 2026-12-04
- No path changes (schema only)
- Marked `intelligenceServiceId` on the `Store` schema returned by `AdminFetchStore` as deprecated. It stays required and nullable, and is always `null`.
- ## 2026-12-08
- **Added 1 new path(s)** for Memory config operations:
- `/v1/ControlPlane/MemoryConfigOperations/{operationId}` (FetchMemoryConfigOperation)
- Returns the status of an asynchronous trait or observation extraction strategy write, and 404 for any other operation.
- The endpoint is in preview, hidden from the helper libraries and gated behind the `api.memory.2026Q3` beta feature.
- The endpoint is served in stage and prod as well as dev.
- ## 2026-12-04
- No path changes (schema only)
- Marked `intelligenceServiceId` on the `Store` schema returned by `FetchStore` as deprecated. It stays required and nullable, and is always `null`.
- ## 2026-12-03
- **Added 2 new path(s)** for Entity Types:
- `/v1/ControlPlane/Stores/{storeId}/EntityTypes` (ListEntityTypes, CreateEntityType)
- `/v1/ControlPlane/Stores/{storeId}/EntityTypes/{entityTypeName}` (FetchEntityType, UpdateEntityType, DeleteEntityType)
- The endpoints are in preview, hidden from the helper libraries and gated behind the `api.memory.2026Q3` beta feature.
- The endpoints are in preview, hidden from the helper libraries and gated behind the `api.memory.2026Q3` beta feature.

**Verify**
- Add `Email.From`, `Email.FromName` and `Email.TemplateId` optional parameters to service create and update, and the `email` object (`from`, `from_name`, `template_id`) to the service response, behind the `api.verify.twilio-email.preview-enabled` beta flag.
- Add `AitProtection` resource to the Verify Service to fetch and replace the AIT Protection configuration of a channel (`Enabled`, `Mode`).
- Add `Include` optional parameter on Fetch Service. With `Include=validity_period`, the response adds `verification_expiration_time_in_minutes`, the number of minutes a verification created with the Service stays valid. The property is omitted from the Service resource otherwise.

**Voice**
- Add mediaTransformations to Recording Configuration.


[2026-12-03] Version 1.34.0
---------------------------
**Twiml**
- Add `callerDisplayName` attribute to `<Dial>` verb for SIP From display name
- Add support for `<Failover>` noun with `<Language>` children under `<ConversationRelay>`, and `turnMinSilence` attribute to `<ConversationRelay>`

**Accounts**
- Update SMS Pumping Protection API `ProtectionMode` values to `sms-pumping-protection` and `disabled`
- Change library and docs visibility of the SMS Pumping Protection API to public

**Api**
- Added optional parameter `CallerDisplayName` for create call api

**Audiences**
- ## 2026-11-16
- **Added 8 new path(s)**:
- `/preview/Audiences` (AdminListAudiences)
- `/preview/Audiences/{audienceId}` (AdminFetchAudience)
- `/preview/Audiences/{audienceId}/AudienceOperations` (AdminListAudienceOperations)
- `/preview/AudienceSnapshots` (AdminListAudienceSnapshots)
- `/preview/AudienceSnapshots/{audienceSnapshotId}` (AdminFetchAudienceSnapshot)
- `/preview/AudienceSnapshots/{audienceSnapshotId}/AudienceOperations` (AdminListAudienceSnapshotOperations)
- `/preview/AudienceOperations/{audienceOperationId}` (AdminFetchAudienceOperation)
- `/preview/AudienceOperations` (AdminListAccountAudienceOperations)
- ## 2026-12-02
- Schema elements are now identified by `id` instead of `name` + `kind`:
- `FetchSchema` moves from `/preview/Audiences/Schemas/{name}` to `/preview/Audiences/Schemas/{id}`
- `SchemaElement`, `SchemaDefinition` and `SchemaRef` drop `kind` and `name`, and gain required `id`, `displayName` and `tags`
- `ListSchemas` filters by `tags` (for example `tags=category:TRAIT_GROUP`) instead of `kind`
- Added `SchemaTags` and `SchemaTypeId`, and removed `SchemaElementKind`
- Removed `storeType` from `Audience`
- Removed `storeType` from `AudienceSnapshot.source` when the snapshot was taken directly from a store (the source is now `AudienceStoreSource`: `storeId` + `criteria`)
- Moved `ListSchemas` and `ValidateSchema` under the `Audiences` tag (previously `Schemas`)
- ## 2026-12-01
- Removed `stage-us1` from `supportedRealms` of the ComputedTrait operations (they stay dev-only)
- **Breaking changes**:
- `ListAudiences`: removed the `storeType` query parameter; filter by `storeId` alone
- `FetchAudienceSnapshot`: the response is the `AudienceSnapshot` itself, no longer wrapped in `{"audienceSnapshot": ...}` (`AudienceSnapshotDetailResult` is removed)
- **Content updates**:
- `ListAudienceSnapshotProfiles`: `profiles` has `maxItems: 1000`
- Path parameters (`audienceId`, `audienceSnapshotId`, `audienceOperationId`, `cohortId`, `cohortSnapshotId`, `cohortOperationId`, `computedTraitDefinitionId`, `computedTraitId`, `computedTraitOperationId`) reference their ID schema and carry its description, instead of a plain string
- Updated description for `ListAudiences` and the `StoreId` and `Tags` parameters (no `storeType` pairing)
- Shared error, pagination and count examples and descriptions use Audience wording (`/preview/Audiences` instances, `audienceNotFound`, `meta.key: audiences`, `ProfileCount` and `PartitionCount`, and `CreateAudienceSnapshot` in the daily rate-limit headers)
- ## 2026-11-25
- Added `stage-us1` to `supportedRealms` of the Audiences, AudienceSnapshots and AudienceOperations operations and the ComputedTrait operations (enable the public API in stage)
- **Content updates**:
- Added parameter(s) to `UpdateAudience`: Idempotency-Key
- Added parameter(s) to `DeleteAudience`: Idempotency-Key
- ## 2026-11-18
- **Added 3 new path(s)**:
- `/preview/Audiences/Schemas` (ListSchemaElements)
- `/preview/Audiences/Schemas/{name}` (FetchSchema)
- `/preview/Audiences/SchemaValidations` (CreateSchemaValidations)
- **Added 6 new path(s)**:
- `/preview/Audiences` (ListAudiences, CreateAudience)
- `/preview/Audiences/{audienceId}` (FetchAudience, UpdateAudience, DeleteAudience)
- `/preview/AudienceSnapshots` (ListAudienceSnapshots, CreateAudienceSnapshot)
- `/preview/AudienceSnapshots/{audienceSnapshotId}` (FetchAudienceSnapshot, DeleteAudienceSnapshot)
- `/preview/AudienceSnapshots/{audienceSnapshotId}/Profiles` (ListAudienceSnapshotProfiles)
- `/preview/AudienceOperations/{audienceOperationId}` (FetchAudienceOperation)
- ## 2026-11-16
- **Added 6 new path(s)**:
- `/preview/ComputedTraitDefinitions` (ListComputedTraitDefinitions)
- `/preview/ComputedTraitDefinitions/{computedTraitDefinitionId}` (FetchComputedTraitDefinition)
- `/preview/ComputedTraits` (ListComputedTraits, CreateComputedTrait)
- `/preview/ComputedTraits/{computedTraitId}` (FetchComputedTrait, UpdateComputedTrait, DeleteComputedTrait)
- `/preview/ComputedTraits/{computedTraitId}/Status` (FetchComputedTraitStatus)
- `/preview/ComputedTraitOperations/{computedTraitOperationId}` (FetchComputedTraitOperation)

**Conversations**
- Add Contexts endpoints (create, list, fetch, delete) under Conversations v2 (dev-us1, beta)

**Destinations**
- ## 2026-11-30
- **Added 1 new path(s)**:
- `/v1/ControlPlane/Subscriptions/{subscriptionId}/Mappings` (FetchSubscriptionMappings, UpdateSubscriptionMappings)

**Iam**
- Added the nullable added_by (the name of the user, looked up when read), added_by_sid and date_added to each account of account_access in the GET and PUT /v1/Organization/AgentsRegistration/Permissions response: who added the account to the selection and when. An account that stays in the selection keeps all three when it is saved again, and an account chosen before this was recorded has null for all three
- Changed the refusals of POST /v1/Organization/AgentsRegistration to status 400 with code 70001 and an error_type (AGENT_ALREADY_REGISTERED, AGENT_REGISTERED_IN_OTHER_CATEGORY, AGENT_CLIENT_URL_INVALID, AGENT_TYPE_INVALID or AGENT_TYPE_NOT_ALLOWED_FOR_URL), so Console shows the message to the admin. A URL that is already registered was a 409 with code 1308, and the 409 response is removed; the other refusals were a 400 with a generic code, so only their code changes. The messages are unchanged, and 403 and 404 are unchanged. A consumer that matches the 409 or the old code has to match 400 and error_type instead
- Added accountAccess (mode ALL_ACCOUNTS or SPECIFIC_ACCOUNTS, with up to 20 accountSids) to the PUT /v1/Organization/AgentsRegistration/Permissions request, to limit the agents of a CIMD category to chosen accounts, and account_access (the mode and the accounts, each with its name and type) to the GET and PUT responses, and AGENT_NOT_ENABLED_FOR_ACCOUNT to the error_type of a GET /v1/Account/AuthorizedApps 401. A chosen account covers its subaccounts, so accountSids takes main accounts only (a subaccount is a 400) and a subaccount of a chosen account is not refused
- Added the GET /v1/Organization/AgentsRegistration/KnownClients route (dev-us1, stage-us1, prod-us1): the agents each CIMD category, MCP and CLI, knows, with each one's name, its CIMD document URL and whether the caller's organization has registered it, so a screen can offer them instead of asking an admin to paste a URL. Not paged. The caller must be an agent admin in the organization, as for the list of registrations
- Added the nullable is_subaccount to the account of an MCP or CLI connection in GET /v1/Account/AuthorizedApps/{consentSid}, GET /v1/Account/AuthorizedApps/list, GET /v1/Organization/AuthorizedApps/{consentSid} and GET /v1/Organization/AuthorizedApps: true for a subaccount, false for a main account, null when the account could not be read. The Organization endpoints return it once id-oauth-provider runs with the authorizer client that carries it; until then it is null
- Changed the 404 body of GET /v1/Account/AuthorizedApps, for an oidcLoginState whose auth flow is unknown, expired or already finished (an MCP agent and an OAuth application alike): the code is now 70001 instead of the generic not-found code, the message is "This consent request has expired or was already completed", and the body adds error_type AUTH_FLOW_NOT_FOUND. The status stays 404. A consumer that matches on the old not-found code for this response has to match 70001 or the status instead
- Added the MCP agent consent fields to GET /v1/Account/AuthorizedApps: agent, account, organization, sections (the offered permissions per context) and redirect, and a 401 body with redirect and client_id when the account is on the Legacy Console, has no organization, or its organization is not in the MCP private beta or has not registered or enabled the agent (code 70001 for all four; error_type says which: ACCOUNT_NOT_ON_ONE_CONSOLE, ACCOUNT_NOT_IN_ORG, AGENT_PRIVATE_BETA_DISABLED or AGENT_NOT_ENABLED_IN_ORG, and the last two also carry organization_sid and organization_friendly_name). oauth_app_sid, client_sid, consent_state and app_permissions are now nullable, since an MCP agent response does not use them

**Insights**
- Added `CONTAINS` and `NOT_CONTAINS` filter operators to Query and QueryJobs.

**Instrumentation**
- ## 2026-12-02
- **CreateInsightsQueryResults enabled in `stage-us1`**: `POST /v1/Insights/Query` sets its own `supportedRealms` (`dev-us1`, `stage-us1`) and enables IAM in `stage-us1`. Still behind `api.events-ingress.enabled`. The spec default stays `dev-us1`, so no other operation changes
- ## 2026-12-01
- **Control Plane and BehavioralEvents enabled in `stage-us1`**: every `/v1/ControlPlane/*` operation, CreateBehavioralEvents and its preflight set their own `supportedRealms` (`dev-us1`, `stage-us1`); the Control Plane operations also enable IAM in `stage-us1`. The spec default stays `dev-us1`, so no other operation changes
- ## 2026-11-18
- **Added CreateInsightsQueryResults** (`dev-us1`, behind `api.events-ingress.enabled`): `POST /v1/Insights/Query` queries event counts for an account's event producers with the Insights Platform's DataMart query contract over the `EventCounts` cube. Rest Proxy rewrites it to `/v1/DataMart/Query` on `events-domain`. IAM operation `POST-/v1/Insights/Query`
- Added the `EventStats` tag, the `BehavioralEventsQueryRequest`, `BehavioralEventsQueryResponse`, `InsightsQueryRequest`, `InsightsQueryResponse`, `QueryDefinition`, `InsightsPaginationMeta` and `InsightsErrorResponse` schemas, and the `BehavioralEventsBadRequestError` and `BehavioralEventsInternalServerError` responses. 400 and 500 return insights-api's error body (`code` is the HTTP status), declared with v0.1's optional `more_info` and `status`
- Results come back in one page of up to `pageSize` rows (no page token on this route); send `pageSize=1000`. `meta.pageSize` is the size requested
- ## 2026-11-16
- **CreateBehavioralEvents CORS preflight allows `Content-Encoding`** (`dev-us1`): the OPTIONS response for `/v1/EventProducers/{producerId}/BehavioralEvents` adds `Content-Encoding` to `Access-Control-Allow-Headers`, so browsers can send gzip bodies, and sets `Access-Control-Max-Age: 600` so browsers cache the preflight for 10 minutes
- **CreateBehavioralEvents 429s expose `Retry-After` to browsers** (`dev-us1`): `restProxyCorsHeadersOverride: false` on the POST. rest-proxy keeps CORS headers the downstream sends and adds its missing defaults (such as `Access-Control-Allow-Origin`) to every response, including 429s. The gateway's 429 sets `Access-Control-Expose-Headers: ETag, Twilio-Request-Id, Retry-After` (events-domain #229), so this only applies to 429s from the gateway's rate limiter

**Intelligence**
- Added admin `GET /v1/RedactionConfigurations` and `GET /v1/RedactionConfigurations/{id}` (read-only, OneAdmin)
- Exposed admin `GET /v1/RedactionConfigurations` and `GET /v1/RedactionConfigurations/{id}` in prod-us1

**Knowledge**
- ## 2026-11-18
- **Content updates**:
- `AdminCreateKnowledgeMigrationRetry`: optional `kind` (`retry` or `repair`) in the request; with `repair` the dry run returns a `RepairPlan` and the start returns a `RepairRun`; new 422 reasons `NOT_CND_PRIMARY_OR_CND_ONLY` and `NOTHING_TO_REPAIR` (real run only; a dry run with nothing to repair returns the plan with `toRepair` 0)
- `AdminFetchKnowledgeMigrationRetry`: returns a `RepairRun` for the handle of a repair
- Added schemas: RepairSkipReason, RepairCounts, RepairRecord, RepairPlanBody, RepairPlan, RepairRunRecord, RepairRun
- Added properties to `RetryCreate`: kind

**Lookups**
- Replace the `Next` query parameter and `next` response field of `GET /v2/Jobs` with the `PageToken` query parameter and `metadata` (`next_page_token`, `previous_page_token`, `page_size`) in the response **(breaking change)**
- Add `POST /v2/PhoneNumbers/Query` endpoint to lookup a phone number sending all the inputs in the request body

**Memory**
- ## 2026-11-26
- **Added 4 new path(s)** for Entities:
- `/v1/Stores/{storeId}/Entities` (ListEntities, CreateEntities)
- `/v1/Stores/{storeId}/Entities/Query` (CreateEntitiesQuery)
- `/v1/Stores/{storeId}/Entities/{entityId}` (FetchEntity, UpdateEntity, DeleteEntity)
- `/v1/Stores/{storeId}/Entities/{entityId}/ReferencedBy` (ListEntityReferencedBy)
- The endpoints are in preview, hidden from the helper libraries and gated behind the `api.sierra.enabled` beta feature.

**Segment**
- ## 2026-11-19
- Add Query Athena routes through the oneadmin-gateway DB service: `POST /v1/Segment/Db/Athena/Queries`, `POST /v1/Segment/Db/Athena/Queries/{QueryId}/Results`, `GET /v1/Segment/Db/Athena/Queries/{QueryId}/Csv`, `GET /v1/Segment/Db/Athena/Stored/ListTables`
- Warehouse Tool CLI parity: remove `POST /v1/Segment/WarehouseTool/Warehouses/{WarehouseId}/Schemas/DisableCollections` (use `Schemas/UpdateCollections` with `disable`)
- Warehouse Tool: `run_id` is optional on `GET .../Sync` and `GET .../Sync/Tasks`; `source`, `collection` and `date` are required on `GET /Objects/Get`, `/Objects/Count` and `/Objects/Changes` (`internal_id` also required on Get); `backfill_id` is required on `GET /Backfill`
- Warehouse Tool: `Backfill/Start` takes `notify` as a boolean and `allowed_tables` as an array of strings; document from/to vs full rules; `Feature/Enable` requires `project` when `profile_sync` is true; document `Schemas/Update` and `Schemas/UpdateCollections` enable/disable/type rules

**Serverless**
- Add Build Status Details endpoint

**Verify**
- Add `Risk.TelemetryId` optional parameter on Verification creation to request a device risk evaluation.
- Add `risk_response` to the Verification resource, the outcome of the device risk evaluation (`allow`, `block`, `unavailable` or `error`), recorded on Verification creation when an evaluation was requested and returned by create, fetch and update. Omitted when no evaluation was requested.
- Document the 403 (`60413`) returned on Verification creation when the device risk evaluation blocks it and the service enforces the result.


[2026-11-17] Version 1.33.1
---------------------------
**Twiml**
- Add `conversation_id` and `conversation_configuration` attributes to `<ConversationRelay>` and `<Transcription>` nouns
- Add support for `<MediaFilter>` noun under `<Start>` and `<Stop>` verbs

**Accounts**
- Enable the Compliance Signals Check API in prod.
- Add Compliance Signals Check API

**Audiences**
- ## 2026-11-04
- **Content updates**:
- Updated description for `AdminListOperations`
- Updated description for `AdminListCohorts`
- Updated description for `AdminListCohortSnapshots`
- Updated description for `AdminFetchCohortOperation`
- Updated description for `AdminListSnapshotOperations`
- Updated description for `AdminListCohortOperations`
- Updated schema description for `OperationStatus`
- Added properties to `Cohort`: cohortId
- Updated schema description for `CohortOperationResult`
- Updated schema description for `CohortOperation`
- ## 2026-11-04
- **Content updates**:
- Updated description for `ListCohorts`
- Updated description for `UpdateCohort`
- Updated description for `DeleteCohort`
- Updated description for `ListCohortSnapshots`
- Updated description for `CreateCohortSnapshot`
- Updated description for `DeleteCohortSnapshot`
- Updated description for `FetchCohortOperation`
- Updated schema description for `OperationStatus`
- Added properties to `Cohort`: cohortId
- Updated schema description for `CohortOperationResult`
- ...and 1 more changes

**Destinations**
- ## 2026-11-10
- **Content updates**:
- Updated description for `TriggerReplay`
- Updated description for `FetchReplayStatus`
- ## 2026-11-10
- Minor updates (formatting, metadata)

**Iam**
- Added the optional clientSid query parameter to GET /v1/Account/AuthorizedApps/list: keeps only the items of one application or agent by the item's client_sid (for an MCP or CLI connection, the agent's registration_sid), an exact match like the one GET /v1/Organization/AuthorizedApps already has. A value that is not an OAuth app SID is a bad request
- Added the optional app_permissions and allowed_permissions to the response of GET /v1/Organization/AuthorizedApps/{consentSid}, for an OAuth application: what the application is configured for and what the organization allowed it, as the account detail already has. The response is the new iam.v1.organization-consent-detail, iam.v1.consent plus those two fields, so the lists are unchanged. Both are empty arrays for an MCP or CLI connection, whose grant is in sections. Added offered to each of the sections of an MCP or CLI connection: what consent would offer the context now (the pool narrowed by the organization's agent permissions and by what the user who consented holds), worked out when the detail is fetched, so the detail page can show the full set and tick what the mode, read and write grant. It is nullable: empty on a list and when the detail could not read it, null when the service that answered does not return it yet, so the spec can be deployed before the services. GET /v1/Account/AuthorizedApps/{consentSid} returns it too, on the sections of an MCP or CLI connection (iam.v1.account-consent-detail), so any admin of the account sees it, including permissions the consenting user held but did not select
- Added the CIMD category type (MCP or CLI) to the POST /v1/Organization/AgentsRegistration request, where the Twilio CLI's URL may be registered as CLI only and any other URL as MCP only, and a type left out is taken from the URL and cimd_category to its response, a type query parameter to GET and a type to the PUT /v1/Organization/AgentsRegistration/Permissions request, whose organization and user parts are null for CLI, and CLI to the GET /v1/Account/AuthorizedApps type

**Instrumentation**
- ## 2026-11-10
- Synced with the instrumentation Control Plane spec (dev-us1, stage-us1):
- Replaced `/v1/ControlPlane/EventProducers/{producerId}/EventSchemas` (AdminListEventProducerSchemaAttachments) with `/v1/ControlPlane/EventProducers/{producerId}/EventSchemaAttachments` (AdminListEventSchemaAttachments); items carry `attachmentId` and `eventName`, the list key is `eventSchemaAttachments`
- Event schemas: `definition { type, eventName, eventProperties }` and typed `eventIdentifiers` replace `name`, `type`, `identifiers` and `properties`; no `deletedAt`
- Event producers: removed Memory Store `storeIds` and `NO_STORE` readiness
- `EventSchemaProperty.key` has `minLength: 1`
- Updated descriptions and transaction tests
- ## 2026-11-10
- **Control Plane synced with the events-domain spec after the API review** (`dev-us1`):
- Schema attachments are their own sub-resource with an `attachmentId`:
- Replaced `/v1/ControlPlane/EventProducers/{producerId}/EventSchemas` (AttachEventProducerSchemaVersion, ListEventProducerSchemaAttachments) with `/v1/ControlPlane/EventProducers/{producerId}/EventSchemaAttachments` (CreateEventSchemaAttachment, ListEventSchemaAttachments); the list key is `eventSchemaAttachments`
- Replaced `DELETE /v1/ControlPlane/EventProducers/{producerId}/EventSchemas/{schemaId}/Versions/{version}` (DetachEventProducerSchemaVersion) with `DELETE /v1/ControlPlane/EventProducers/{producerId}/EventSchemaAttachments/{attachmentId}` (DeleteEventSchemaAttachment); an unknown or already-detached id is `404` `550118`
- Event schemas: the type and its fields move into `definition { type, eventName, eventProperties }` in create and in responses; PatchEventSchema sends any of `description`, `eventIdentifiers` and `definition { eventProperties }`
- Removed DeleteEventSchema and `deletedAt`; schemas and versions aren't deleted
- `550106` is returned only by DeleteEventProducer
- PatchEventSchema: `definition` needs `eventProperties` (`minProperties: 1`); new `400` examples. CreateEventSchema: `eventProperties` on an auto capture schema returns the same `400` message as PatchEventSchema
- `EventSchemaProperty.key` has `minLength: 1`
- Replaced the `CustomEventSchemaCreate`, `AutoCaptureEventSchemaCreate`, `CustomEventSchemaUpdate`, `AutoCaptureEventSchemaUpdate` and `EventProducerSchemaAttach*` components with `EventSchemaDefinition`, `CustomEventSchemaDefinition`, `AutoCaptureEventSchemaDefinition`, `EventSchemaUpdateDefinition`, `EventSchemaDefinitionView` and `EventSchemaAttachment*`
- Updated descriptions, examples and transaction tests
- ## 2026-11-06
- **Event ingestion moves to the BehavioralEvents request shape** (`dev-us1`), matching the deployed events-api:
- Replaced `POST /v1/EventSources/{sourceId}/Batch` (IngestEventBatch) with `POST /v1/EventProducers/{producerId}/BehavioralEvents` (CreateBehavioralEvents); the old path is no longer served
- The body is `events` (1 to 8 `BehavioralEvent`s, each with `eventId`, `sessionId`, `anonymousId`, `index`, `occurredAt`, `schemaName`, optional `schemaVersion`, `identifiers` and `properties`) instead of `batch`
- Added the optional `Content-Encoding: gzip` header, the `403` disabled-producer response (`550052`) and the write-key `401` codes (`20401`, `550050`)
- Removed the now-unused `Event`, `DeviceContext`, `SessionContext`, `InstrumentationContext`, `EventBatchRequest`, `EventBatchResponse` and `EventBatchSuccess` components
- **Control Plane synced with the events-domain spec** (`dev-us1`):
- Removed `/v1/ControlPlane/Operations/{operationId}` (FetchControlPlaneOperationStatus, with its `Retry-After` header) and DeleteEventSchemaVersion; every Control Plane operation is synchronous
- Removed Memory Store: `storeIds` on event producers and `NO_STORE` readiness; readiness is `NO_SCHEMA` or `READY`
- Event schemas: `name`, `identifiers` and `properties` renamed to `eventName`, `eventIdentifiers` and `eventProperties`; identifiers are `{ key, dataType }` (`STRING` or `NUMBER`), 1 to 5, and are not repeated in `eventProperties`
- Schema attachments: `schemaName` renamed to `eventName`
- DeleteEventProducer `409` is `550106` (schema version attached), replacing `550107` (Memory Store attached); DeleteEventSchema no longer returns `550103`; PatchEventSchema `409` adds `550111` for the version limit
- Updated descriptions, examples and transaction tests

**Knowledge**
- ## 2026-11-05
- **Added 3 new path(s)**:
- `/v2/ControlPlane/KnowledgeMigrations/{accountSid}/FailedRecords` (AdminListKnowledgeMigrationFailedRecords)
- `/v2/ControlPlane/KnowledgeMigrations/{accountSid}/Retries` (AdminCreateKnowledgeMigrationRetry)
- `/v2/ControlPlane/KnowledgeMigrations/{accountSid}/Retries/{retryId}` (AdminFetchKnowledgeMigrationRetry)

**Memory**
- ## 2026-11-09
- Added `PatchProfileTraits` (`PATCH /v1/Stores/{storeId}/Profiles/{profileId}/Traits`) to create or
- update up to 100 traits on a profile in one request, optionally recording where each value came from
- (`source`) and when it was observed (`occurredAt`). Setting a value to `null` removes the trait. The
- endpoint is hidden from the helper libraries and gated behind the `api.memory.2026Q3` beta feature.
- `ListProfileTraits` now returns `source` on each trait (behind the `api.memory.2026Q3` beta feature), when one was set.
- Additive and backwards compatible: existing request and response fields are unchanged.
- ## 2026-11-06
- Documented the `409` response on `CreateProfile`, returned when an identifier belongs to a profile
- that is pending deletion. The `Conflict` response now includes a `Retry-After` header with the
- number of seconds to wait before retrying.

**Routes**
- Add `GET`/`POST` `/v3/RcsAgents/{agentId}` to assign and fetch the Inbound Processing Region for RCS agents
- Set SDK and docs visibility of `GET`/`POST` `/v3/RcsAgents/{agentId}` to `private`, maturity to `preview`

**Segment**
- ## 2026-11-17
- Add Warehouse Tool routes under `/v1/Segment/WarehouseTool` (read, run/replay/backfill, feature and schema updates, stop task, SQL sessions)
- ## 2026-11-11
- Add Cob routes: `DELETE /v1/Segment/Cob/Records/{Family}/{Name}`, `POST /v1/Segment/Cob/Records`, `POST /v1/Segment/Cob/Records/{Family}/{Name}/Clone`

**Trusthub**
- Document the 409 (error code 60736) returned by DELETE /v1/CustomerProfiles/{CustomerProfileSid}/ChannelEndpointAssignments/{Sid} and DELETE /v1/TrustProducts/{TrustProductSid}/ChannelEndpointAssignments/{Sid} when a Branded Calling trust product still depends on the phone number.


[2026-11-05] Version 1.33.0
---------------------------
**Twiml**
- Add ElevenLabs voices to `<Say>` verb.
- Add `partialPromptOnHangup`, `eagerEotThreshold`, `asrSmartFormat`, `ttsTextNormalization`, `ttsLanguageTextNormalization`, `elevenlabsLanguageTextNormalization`, `includeInPrompt`, `customerName`, `applicationReconnect`, `echoPromptFiltering`, `turnDetection` attributes to `<ConversationRelay>`, and `hints`, `asrSmartFormat`, `ttsTextNormalization`, `ttsLanguageTextNormalization` attributes to `<Language>`

**Api**
- # API Changes
- ## 2026-09-22
- Simplified the `criteria` field description.
- ## 2026-09-18
- Moved `readOnly` on the snapshot count fields (`profileCount`, `partitionCount`) from the shared schema to the response usage sites, so the counts stay read-only in responses (no change for API consumers).
- ## 2026-09-17
- Renamed 3 `Get*` operations to `Fetch*` to match the operationId standard: `FetchCohort`, `FetchSnapshot`, `FetchOperation`.
- Removed the unused `ExpressionId` schema and made the operation error example cohort-native, so no `aud_` identifiers remain in the spec.
- Kept `libraryVisibility: hidden` across the whole surface (info, path items, and operations).
- ## 2026-09-08
- Removed the deprecated header-based-versioning unified specs, consolidating audiences onto the path-based `api.twilio.com/v1` surface.
- ## 2026-08-31
- Published the unified audiences spec at `api.twilio.com/v1`.
- ## 2026-08-26
- Fixed the Cohort operation response mapping in the unified audiences API.
- ## 2026-08-19
- Migrated the unified audiences spec to the Cohort surface (Audiences renamed to Cohorts).
- Switched `downstreamServiceName` to `audiences-domain`.
- ## 2026-08-05
- Added the `api.unified.version.preview` beta feature.
- Made the unified APIs available in prod us1.
- ## 2026-07-30
- Fixed example values.
- ## 2026-07-29
- Added the initial version of the audiences API to the unified APIs.
- ## 2026-07-20
- Deployed the audiences-domain OAS to the dev edge.
- ## 2026-07-06
- Added the prod-us1 realm to the audiences public API.
- ## 2026-06-23
- Changed the `storeType` enum from `MEMORA` to `TWILIO`.
- ## 2026-05-04
- Added the stage-us1 realm and `x-rate-limit` to the audiences API.
- ## 2026-04-08
- Added the initial audiences endpoints.
- # API Changes
- ## 2026-10-28
- Enabled the Redaction Configurations and Redaction Catalog resources in prod-us1.
- ## 2026-10-27
- Enabled the Redaction Configurations and Redaction Catalog resources in stage-us1.
- ## 2026-09-28
- Added the Redaction Configurations resource (`/v1/RedactionConfigurations`) as a private beta in dev-us1, gated by the `api.redaction.enabled` beta feature.
- Added the Redaction Catalog resource (`/v1/RedactionCatalog`), under the same beta feature. It is restricted to One Console.
- Add `ApplicationSid` parameter to TwimlSession and TwimlProcess Create endpoints

**Audiences**
- ## 2026-10-23
- **Content updates**:
- Updated description for `AdminFetchRecord`
- Updated description for `AdminListCohorts`
- Updated description for `AdminListCohortSnapshots`
- Updated description for `AdminFetchCohortOperation`
- Updated description for `AdminListSnapshotOperations`
- Updated schema description for `OperationStatus`
- Added properties to `Cohort`: tags
- Removed properties from `Cohort`: labels
- Added properties to `CohortSnapshot`: tags
- Removed properties from `CohortSnapshot`: labels
- ## 2026-10-23
- **Content updates**:
- Updated description for `ListCohorts`
- Updated description for `CreateCohort`
- Updated description for `UpdateCohort`
- Updated description for `ListCohortSnapshots`
- Updated description for `CreateCohortSnapshot`
- Updated description for `FetchCohortOperation`
- Updated schema description for `OperationStatus`
- Added properties to `Cohort`: tags
- Removed properties from `Cohort`: labels
- Added properties to `CohortSnapshot`: tags
- ...and 8 more changes
- ## 2026-10-14
- Minor updates (formatting, metadata)
- ## 2026-10-07
- Minor updates (formatting, metadata)

**Conversations**
- Enable the Imports endpoints (list, create, fetch, cancel) and the Import Outcomes list endpoint in prod-us1
- Add GET /v2/Imports/{ImportId}/Outcomes to list an import's per-resource outcomes (dev-us1 and stage-us1)
- Add `EMAIL` to the Conversations v2 Communication channel enum.

**Deletions**
- ## 2026-10-28
- Enable the User Data Deletions API in the `stage-us1` realm.

**Destinations**
- ## 2026-11-03
- Enable Replay admin APIs for prod-us1 and prod-ie1 realms

**Iam**
- Raised the most permissions in a POST /v1/Account/AuthorizedApps section, and in a part of the PUT /v1/Organization/AgentsRegistration/Permissions request, to 2000 for MCP agents; the limit of other consents is unchanged
- Lowered the most permissions in a POST /v1/Account/AuthorizedApps section to 150, which is what an XMS policy holds
- Made the GET and PUT /v1/Organization/AgentsRegistration/Permissions routes available in stage-us1 and prod-us1
- Added the MCP agent consent fields to GET /v1/Account/AuthorizedApps: agent, account, organization, sections (the offered permissions per context) and redirect, and a 401 body with redirect when the account's organization has not registered or enabled the agent (code 25110, with organization_sid) or the account has no organization (code 25111). oauth_app_sid, client_sid, consent_state and app_permissions are now nullable, since an MCP agent response does not use them
- Added sections (at least 1) with permissionSelectionMode (ALL_READ, ALL_READ_WRITE, SPECIFIC) and permissions (at most 200) to the POST /v1/Account/AuthorizedApps request, and response_mode and form_params to its 201 response
- Made the /v1/Organization/AgentsRegistration routes available in stage-us1 and prod-us1
- Added created_by (the name of the user who registered the agent) and created_by_sid to the /v1/Organization/AgentsRegistration responses; both are null for a registration made before the user was recorded
- Moved the POST /v1/actions/post_login (PostLoginActionRequest) webhook payload to camelCase (accountSid, nodeId, actionId, userContext, authenticationContext, requestContext, ipAddress, userAgent, requestId, clientId, identifierType); replaced timestamp with the RFC 3339 sentAt, made authorizationDetails a JSON array, made completedAt an RFC 3339 string, and added userContext (isFirstLogin, user) with the CIAM id at userContext.user.userId
- Added the optional type, agent, account, organization, sections, last_used and expires_at to the iam.v1.consent responses of the GET /v1/Account/AuthorizedApps and GET /v1/Organization/AuthorizedApps lists, for MCP connections. The list shows an MCP connection beside the OAuth applications, and deleting it revokes the whole connection
- Added a 404 to PUT /v1/Account/AuthorizedApps/{consentSid} for an MCP connection, which cannot be updated
- Added the GET and PUT /v1/Organization/AgentsRegistration/Permissions routes for what any agent may do in the caller's organization (dev-us1)
- Renamed the properties of the /v1/Organization/AgentsRegistration responses to snake_case (registration_sid, friendly_name, client_url, date_created, date_updated), as the other IAM responses are; the request bodies keep clientUrl and enabled
- Fixed the pagination meta of the GET /v1/Organization/AgentsRegistration response: it is mapped from the service's snake_case fields, as in the other IAM list routes, so key, pageSize and the tokens are no longer null
- Added the /v1/Organization/AgentsRegistration routes (list, register, fetch, enable or disable, remove) for the MCP agents an organization lets its users connect (dev-us1)

**Instrumentation**
- # API Changes
- ## 2026-10-12
- Initial read-only admin-api spec for the Behavioral Events (events-domain) One Admin console: event producers (list, fetch), write keys (list), event schemas (list, fetch). dev-us1 and stage-us1 only.
- ## 2026-10-27
- **Control Plane create, update and attach are synchronous** (`dev-us1`), matching the deployed service:
- CreateEventProducer returns `201` with the event producer (`ETag`, `Idempotent-Replayed`), not `202` with an operation
- PatchEventProducer returns `200` with the event producer (`ETag`), not `202`; `If-Match` is its only header parameter
- AttachEventProducerSchemaVersion returns `201` with the attachment (`Idempotent-Replayed`), not `202`
- ## 2026-10-21
- **Replaced the Control Plane with the private-beta API** (`/v1/ControlPlane/…`), enabled in `dev-us1` only:
- Removed the EventSources, Datasets, EventSources EventSchemas and AutoInstrumentationRules operations
- Added `/v1/ControlPlane/EventProducers` (CreateEventProducer, ListEventProducers)
- Added `/v1/ControlPlane/EventProducers/{producerId}` (FetchEventProducer, PatchEventProducer, DeleteEventProducer)
- Added `/v1/ControlPlane/EventProducers/{producerId}/WriteKeys` (CreateWriteKey, ListWriteKeys)
- Added `/v1/ControlPlane/EventProducers/{producerId}/WriteKeys/{writeKey}` (DeleteWriteKey)
- Added `/v1/ControlPlane/EventProducers/{producerId}/EventSchemas` (AttachEventProducerSchemaVersion, ListEventProducerSchemaAttachments)
- Added `/v1/ControlPlane/EventProducers/{producerId}/EventSchemas/{schemaId}/Versions/{version}` (DetachEventProducerSchemaVersion)
- Added `/v1/ControlPlane/EventSchemas` (CreateEventSchema, ListEventSchemas)
- Added `/v1/ControlPlane/EventSchemas/{schemaId}` (FetchEventSchema, PatchEventSchema, DeleteEventSchema)
- Added `/v1/ControlPlane/EventSchemas/{schemaId}/Versions` (ListEventSchemaVersions)
- Added `/v1/ControlPlane/EventSchemas/{schemaId}/Versions/{version}` (FetchEventSchemaVersion, DeleteEventSchemaVersion)
- Updated `/v1/ControlPlane/Operations/{operationId}` (FetchControlPlaneOperationStatus) to the new operation shape; now `dev-us1` only

**Knowledge**
- ## 2026-10-27
- **Added 1 new path(s)**:
- `/v2/ControlPlane/KnowledgeMigrations/{accountSid}/Limits` (AdminFetchKnowledgeMigrationLimits)
- ## 2026-10-21
- **Content updates**:
- `AdminListKnowledgeMigrations`: the `state` query parameter is optional; without it the list returns every account with knowledge bases
- Added properties to `MigrationSummary`: knowledgeBaseCount
- ## 2026-10-19
- **Added 7 new path(s)**:
- `/v2/ControlPlane/KnowledgeMigrations` (AdminListKnowledgeMigrations)
- `/v2/ControlPlane/KnowledgeMigrations/{accountSid}` (AdminFetchKnowledgeMigration)
- `/v2/ControlPlane/KnowledgeMigrations/{accountSid}/History` (AdminListKnowledgeMigrationHistory)
- `/v2/ControlPlane/KnowledgeMigrations/{accountSid}/Readiness` (AdminFetchKnowledgeMigrationReadiness)
- `/v2/ControlPlane/KnowledgeMigrations/{accountSid}/Runs` (AdminListKnowledgeMigrationRuns)
- `/v2/ControlPlane/KnowledgeMigrations/{accountSid}/Transitions` (AdminListKnowledgeMigrationTransitions, AdminCreateKnowledgeMigrationTransition)
- `/v2/ControlPlane/KnowledgeMigrations/{accountSid}/Transitions/{transitionId}` (AdminFetchKnowledgeMigrationTransition)

**Lookups**
- Add test api support for Lookup Bulk Jobs endpoints

**Memory**
- ## 2026-10-14
- No path changes (schema only)
- Added optional `dataAsOf` to the `Store` schema returned by `AdminFetchStore`.
- ## 2026-10-14
- Added optional `dataAsOf` to the `Store` schema returned by `FetchStore`.
- ## 2026-10-08
- Added `FetchProfileOperation` (`GET /v1/ProfileOperations/{operationId}`) to check the status and
- progress of an asynchronous profile operation. The response includes a `Retry-After` header with
- the minimum number of seconds to wait before polling again. The endpoint is hidden from the
- helper libraries and gated behind the `api.memory.2026Q3` beta feature.
- The `202` responses of `UpdateProfilesBulk` and `CreateProfilesImportV2` now return `operationId`,
- `createdAt` and `statusUrl` (behind the `api.memory.2026Q3` beta feature), plus the `Operation-Id`,
- `Location` and `Retry-After` response headers. Use `statusUrl` with `FetchProfileOperation` to
- track the operation.
- Additive and backwards compatible: existing request and response fields are unchanged.

**Messaging**
- Add data access policy admin endpoints (`GET/PUT /v1/Accounts/{AccountSid}/DataAccessPolicy`) to the messaging admin-api, backed by `postflight-messaging-api` (dev-us1 and stage-us1 only)
- Enable data access policy admin endpoints (`GET/PUT /v1/Accounts/{AccountSid}/DataAccessPolicy`) in prod-us1 and prod-ie1

**Segment**
- # API Changes
- ## 2026-11-04
- Add read-only Cob routes: `GET /v1/Segment/Cob/Whoami`, `/Records`, `/Audits`, `/Audits/{Family}/{Name}`
- ## 2026-10-30
- Add `GET /v1/Whoami` (One Admin identity check for the Segment oneadmin-gateway)

**Trusthub**
- Make id, sessionId and sessionToken required and non-nullable in the A2P embedded session response. **(breaking change)**

**Voice**
- Add internal console ProvisioningStatus endpoint.

**Webhooks**
- ## 2026-10-28
- **Changed**: Rule `prefix` and `value` are limited to 1000 characters. A `prefix` must end with `/` and a `value` must not.
- ## 2026-10-13
- API maturity level changed from `beta` to `ga`. Library visibility changed from `private` to `public`.


[2026-10-12] Version 1.32.0
---------------------------
**Audiences**
- ## 2026-10-06
- Minor updates (formatting, metadata)
- ## 2026-10-05
- Minor updates (formatting, metadata)
- ## 2026-10-02
- **Added 1 new path(s)**:
- `/preview/Cohorts/{cohortId}/Operations` (AdminListCohortOperations)
- ## 2026-10-01
- **Content updates**:
- Updated description for `AdminListSnapshotOperations`
- ## 2026-09-28
- **Content updates**:
- Updated description for `AdminListCohortSnapshots`
- Updated description for `AdminFetchCohortSnapshot`
- Updated schema description for `Criteria`
- Added properties to `OperationPayload`: cohortId
- Removed properties from `OperationPayload`: audienceId
- Updated schema description for `OperationResult`
- Added properties to `OperationResult`: cohortId
- Removed properties from `OperationResult`: audienceId
- Updated schema description for `Record`
- Updated schema description for `Cohort`
- ...and 3 more changes
- ## 2026-10-01
- Minor updates (formatting, metadata)
- ## 2026-09-28
- **Content updates**:
- Updated schema description for `CohortOperationResult`
- Updated schema description for `PartitionCount`

**Conversations**
- Add PATCH /v2/Imports/{id} to cancel an import, and the `CANCELED` import status (dev-us1 and stage-us1)
- Add Imports endpoints for 1console (private visibility, dev-us1 and stage-us1)
- Add `traitExtractionStrategyIds` and `observationExtractionStrategyIds` to the Conversations v2 Admin Configuration schema.
- Align the Conversations v2 Capabilities list and create contracts with the backend `domainId` field.

**Data-ingress**
- ## 2026-10-01
- Minor updates (formatting, metadata)
- ## 2026-09-17
- Add support for Hubspot connector
- ## 2026-10-01
- Minor updates (formatting, metadata)
- ## 2026-09-17
- Add support for Hubspot connector

**Events**
- Remove the Replays API (`/v1/Replays`, beta feature `api.eventstreams.replay`); the feature was never GA and is being sunset **(breaking change)**

**Knowledge**
- ## 2026-09-24
- **Routing updates**:
- Changed `downstreamServiceName` from `memora-domain` to `enterprise-knowledge-domain` for all operations

**Memory**
- ## 2026-09-30
- The `source` field on observations and conversation summaries, and the `source` filter
- on `ListProfileObservations`, now also accept forward slashes (`/`). The pattern is
- `^[a-zA-Z0-9 _./-]+$`. This is additive and backwards compatible: every previously
- valid value is still accepted.
- `UpdateStore`, `UpdateTraitGroup`, and `UpdateDataMapping` now require a body with at least one property. An empty `{}` gets a 400.

**Messaging**
- Add opt-out configuration admin endpoints (`GET/PUT/DELETE /v1/Accounts/{AccountSid}/OptOuts/{OptOutSid}/...`) to the messaging admin-api (dev-us1 and stage-us1 only)
- Add create opt-out configuration endpoint (`POST /v1/Accounts/{AccountSid}/OptOuts`) to the messaging admin-api (dev-us1 and stage-us1 only)
- Add update messaging service endpoint (`PUT /v1/Accounts/{AccountSid}/Services/{MessagingServiceSid}`) to the messaging admin-api (dev-us1 and stage-us1 only)
- Enable messaging service add-ons, update messaging service, and opt-out configuration admin endpoints in prod-us1 and prod-ie1
- Add WhatsApp display name change support to Sender API: `pending_display_name`, `pending_display_name_status` and `pending_display_name_status_date` on fetch, and `display_name_status` on update and partial update

**Routes**
- Set SDK and docs visibility of `GET`/`POST` `/v3/ShortCodes/{isoCountryCode}/{shortCode}` to `public`, maturity to `ga`


[2026-09-28] Version 1.31.2
---------------------------
**Twiml**
- Add `audio_format` and `sample_rate` to Stream for HDCodec

**Api**
- # API Changes
- ## 2026-09-22
- Simplified the `criteria` field description.
- ## 2026-09-18
- Moved `readOnly` on the snapshot count fields (`profileCount`, `partitionCount`) from the shared schema to the response usage sites, so the counts stay read-only in responses (no change for API consumers).
- ## 2026-09-17
- Renamed 3 `Get*` operations to `Fetch*` to match the operationId standard: `FetchCohort`, `FetchSnapshot`, `FetchOperation`.
- Removed the unused `ExpressionId` schema and made the operation error example cohort-native, so no `aud_` identifiers remain in the spec.
- Kept `libraryVisibility: hidden` across the whole surface (info, path items, and operations).
- ## 2026-09-08
- Removed the deprecated header-based-versioning unified specs, consolidating audiences onto the path-based `api.twilio.com/v1` surface.
- ## 2026-08-31
- Published the unified audiences spec at `api.twilio.com/v1`.
- ## 2026-08-26
- Fixed the Cohort operation response mapping in the unified audiences API.
- ## 2026-08-19
- Migrated the unified audiences spec to the Cohort surface (Audiences renamed to Cohorts).
- Switched `downstreamServiceName` to `audiences-domain`.
- ## 2026-08-05
- Added the `api.unified.version.preview` beta feature.
- Made the unified APIs available in prod us1.
- ## 2026-07-30
- Fixed example values.
- ## 2026-07-29
- Added the initial version of the audiences API to the unified APIs.
- ## 2026-07-20
- Deployed the audiences-domain OAS to the dev edge.
- ## 2026-07-06
- Added the prod-us1 realm to the audiences public API.
- ## 2026-06-23
- Changed the `storeType` enum from `MEMORA` to `TWILIO`.
- ## 2026-05-04
- Added the stage-us1 realm and `x-rate-limit` to the audiences API.
- ## 2026-04-08
- Added the initial audiences endpoints.
- Add `TwimlProcessStatusCallbackEvents` parameter to CreateTwimlProcess endpoint
- Add `twiml_process` resource alongside `twiml_session` (`twiml_session` is deprecated and will be removed in a future release)

**Audiences**
- ## 2026-09-14
- Minor updates (formatting, metadata)
- ## 2026-09-11
- **Content updates**:
- Updated summary for `AdminFetchRecord`
- Updated summary for `AdminFetchCohort`
- Updated summary for `AdminFetchCohortSnapshot`
- Updated summary for `AdminFetchCohortOperation`
- Updated schema description for `ResourceLabels`
- ## 2026-09-22
- **Content updates**:
- Updated schema description for `Criteria`
- ## 2026-09-18
- Minor updates (formatting, metadata)
- ## 2026-09-17
- Minor updates (formatting, metadata)
- ## 2026-09-17
- **Content updates**:
- Updated description for `CreateCohort`
- Updated description for `ListCohortSnapshots`
- Updated description for `CreateCohortSnapshot`
- Updated description for `FetchCohortSnapshot`
- Updated description for `ListCohortSnapshotProfiles`
- Updated schema description for `Criteria`
- Updated schema description for `Cohort`
- Updated schema description for `CohortSnapshot`
- Updated schema description for `CohortOperationResult`
- Updated schema description for `CohortOperation`
- ## 2026-09-15
- Minor updates (formatting, metadata)
- ## 2026-09-14
- **Content updates**:
- Updated summary for `FetchCohort`
- Updated summary for `FetchCohortSnapshot`
- Updated summary for `FetchCohortOperation`
- Updated schema description for `ResourceLabels`

**Capabilities**
- Add a feature-gated preview endpoint to create Capabilities.

**Conversations**
- Add the feature-gated Capabilities list and create endpoints to Conversations v2.

**Data-ingress**
- ## 2026-09-07
- Minor updates (formatting, metadata)
- ## 2026-09-09
- **Added 16 new path(s)**:
- `/v1/DataSyncs/{syncId}` (FetchDataSync)
- `/v1/CloudAppSources/{sourceId}/Objects` (ListCloudAppObjects)
- `/v1/WarehouseSources/{sourceId}/Preview` (CreateWarehousePreview)
- `/v1/WarehouseSources/{sourceId}/Preview/{operationId}` (FetchWarehousePreview)
- `/v1/DataSample/{operationId}` (FetchDataSample)
- `/v1/ControlPlane/CloudAppSources/{sourceId}` (FetchCloudAppSource, PatchCloudAppSource, DeleteCloudAppSource)
- `/v1/ControlPlane/CloudAppSources/{sourceId}/Datasets` (ListCloudAppDatasets, CreateCloudAppDataset)
- `/v1/ControlPlane/CloudAppSources/{sourceId}/Datasets/{datasetId}` (FetchCloudAppDataset, PatchCloudAppDataset, DeleteCloudAppDataset)
- `/v1/ControlPlane/WarehouseSources/{sourceId}` (FetchWarehouseSource, PatchWarehouseSource, DeleteWarehouseSource)
- `/v1/ControlPlane/WarehouseSources/{sourceId}/Datasets` (ListWarehouseDatasets, CreateWarehouseDataset)
- ...and 6 more paths
- **Removed 31 path(s)**:
- `/v1/DataSyncs/{SyncId}` (FetchDataSync)
- `/v1/CloudAppSources/{SourceId}/Objects` (ListCloudAppObjects)
- `/v1/WarehouseSources/{SourceId}/Preview` (CreateWarehousePreview)
- `/v1/WarehouseSources/{SourceId}/Preview/{OperationId}` (FetchWarehousePreview)
- `/v1/DataSample/{OperationId}` (FetchDataSample)
- `/v1/ControlPlane/CloudAppSources/{SourceId}` (FetchCloudAppSource, PatchCloudAppSource, DeleteCloudAppSource)
- `/v1/ControlPlane/CloudAppSources/{SourceId}/Datasets` (ListCloudAppDatasets, CreateCloudAppDataset)
- `/v1/ControlPlane/CloudAppSources/{SourceId}/Datasets/{DatasetId}` (FetchCloudAppDataset, PatchCloudAppDataset, DeleteCloudAppDataset)
- `/v1/ControlPlane/WarehouseSources/{SourceId}` (FetchWarehouseSource, PatchWarehouseSource, DeleteWarehouseSource)
- `/v1/ControlPlane/WarehouseSources/{SourceId}/Datasets` (ListWarehouseDatasets, CreateWarehouseDataset)
- ...and 21 more paths

**Destinations**
- ## 2026-09-24
- **Content updates**:
- Removed `GET` from the `method` enum on the `webhook` destination type's config options
- ## 2026-09-22
- **Content updates**:
- Added `CDP` to the `categories` enum on `DestinationType`
- ## 2026-09-14
- Enable admin APIs for stage-us1 and prod-ie1 realms
- ## 2026-09-11
- **Content updates**:
- Updated description for `CreateDestination`
- Updated description for `UpdateDestination`
- Updated description for `DeleteDestination`
- Updated schema description for `CredentialInput`
- Updated schema description for `DestinationCredentialOptions`
- ## 2026-09-11
- **Content updates**:
- Updated description for `ListDestinationTypes`
- Updated description for `GetDestinationType`
- Updated description for `CreateDestination`
- Updated description for `UpdateDestination`
- ## 2026-09-10
- Made `ListDestinationTypes` and `GetDestinationType` unauthenticated (`security: []`).
- Removed `iamOperation`, `addAuthorizationHeader`, and `betaFeature` from these operations.

**Iam**
- Removed user_context from the POST /v1/actions/post_login (PostLoginActionRequest) webhook payload; the login email is read from authentication_context.methods
- Replaced acr and completed_factors with authentication_context (acr, amr, methods) on the POST /v1/actions/post_login (PostLoginActionRequest) webhook payload
- Made request_context and request_context.ip_address required on the POST /v1/actions/post_login (PostLoginActionRequest) webhook payload

**Intelligence**
- Added optional `rule.operators[]` parameter override field to `POST /v3/RuleExecutions
- Change Summary in `POST /v3/RuleExecutions`

**Knowledge**
- ## 2026-09-23
- **Content updates**:
- Added properties to `WebSourceDetails`: errors
- **Routing updates**:
- Changed `downstreamServiceName` from `memora-domain` to `enterprise-knowledge-domain` for all operations

**Memory**
- ## 2026-09-18
- **Added 2 new path(s)**:
- `/v1/ControlPlane/TraitExtractionStrategies` (AdminListTraitExtractionStrategies)
- `/v1/ControlPlane/TraitExtractionStrategies/{traitStrategyId}` (AdminFetchTraitExtractionStrategy)
- ## 2026-09-03
- No path changes (schema description only)
- Clarified the `DataMappingCore` description: the PATCH body requires at least one field.
- ## 2026-09-10
- **Added 2 new path(s)** for Observation Extraction Strategies:
- `/v1/ControlPlane/ObservationExtractionStrategies` (ListObservationExtractionStrategies, CreateObservationExtractionStrategy)
- `/v1/ControlPlane/ObservationExtractionStrategies/{observationExtractionStrategyId}` (FetchObservationExtractionStrategy, UpdateObservationExtractionStrategy, DeleteObservationExtractionStrategy)
- **Content updates**:
- Updated `CreateObservationExtractionStrategyInput` description to document that at least one of `allowedCategories`/`prohibitedCategories` must be provided with a non-empty list
- ## 2026-09-07
- **Added 1 new path(s)** for Profile:
- `/v1/Stores/{storeId}/Profiles/BulkDeletions` (CreateProfilesBulkDeletion)
- ## 2026-09-03
- `UpdateStore`, `UpdateTraitGroup`, `UpdateDataMapping`, and `UpdateTraitExtractionStrategy` now require a body with at least one property. An empty `{}` gets a 400.

**Routes**
- Add `GET`/`POST` `/v3/ShortCodes/{isoCountryCode}/{shortCode}` to assign and fetch the Inbound Processing Region for short codes

**Verify**
- Add `aaguid` and `date_last_approved` to passkeys factors `metadata`.

**Voice**
- Add typed Recording AccountDefaultConfiguration public API endpoints.

**Webhooks**
- ## 2026-09-24
- **Changed**: `GET /v1/Webhooks/Settings` now documents each item as the full `Setting` rather than `SettingSummary`, adding `auth`, `signature`, `connection` and `edgeZones` to the list response. The service already returned these fields; only the schema understated them. Additive for consumers — no field is removed or renamed. The now-unreferenced `SettingSummary` schema is removed.


[2026-09-09] Version 1.31.1
---------------------------
**Library - Chore**
- [PR #340](https://github.com/twilio/twilio-go/pull/340): update release pipeline. Thanks to [@kridai](https://github.com/kridai)!

**Audiences**
- ## 2026-09-01
- Backticked brace- and angle-bracket-bearing tokens in descriptions for MDX safety.
- Updated a prose reference to the renamed `FetchCohortSnapshot` operation.
- ## 2026-09-01
- Renamed 3 `Get*` operations to `Fetch*` to match the operationId standard: `FetchCohort`, `FetchCohortSnapshot`, `FetchCohortOperation`. The transpiler skips operations whose operationId does not start with a standard keyword, which had been dropping all three from generated output.
- Set `libraryVisibility` to `private` (was `hidden`) so the spec is eligible for the private docs pipeline.
- Backticked brace- and angle-bracket-bearing tokens in descriptions for MDX safety.
- ## 2026-08-28
- **Removed 6 path(s)**:
- `/preview/Audiences` (ListAudiences, CreateAudience)
- `/preview/Audiences/{audienceId}` (FetchAudience, UpdateAudience, DeleteAudience)
- `/preview/Snapshots` (ListSnapshots, CreateSnapshot)
- `/preview/Snapshots/{snapshotId}` (FetchSnapshot, DeleteSnapshot)
- `/preview/Snapshots/{snapshotId}/Profiles` (ListSnapshotProfiles)
- `/preview/Operations/{operationId}` (FetchOperation)

**Conversations**
- Add PATCH support for partial updates to Configuration
- Add `VIDEO` to the Conversations v2 Communication channel enum.

**Data-ingress**
- # API Changes
- ## 2026-09-01
- Minor updates (formatting, metadata)
- ## 2026-08-12
- Minor updates (formatting, metadata)
- ## 2026-08-12
- Initial release with 13 paths and 13 operations

**Destinations**
- ## 2026-09-08
- Added `prod-ie1` to `supportedRealms` and `iamOperationEnabledRealms` for all endpoints
- ## 2026-09-01
- Removed the unused `admin-api` placeholder from `supportedRealms` on the public endpoints;
- One Admin routes now live in `admin_openapi.yaml`.
- **Added 6 new path(s)** (admin_openapi.yaml):
- `/v1/ControlPlane/Destinations` (AdminListDestinations)
- `/v1/ControlPlane/Destinations/{destinationId}` (AdminGetDestination)
- `/v1/ControlPlane/Subscriptions` (AdminListSubscriptions)
- `/v1/ControlPlane/Subscriptions/{subscriptionId}` (AdminGetSubscription)
- `/v1/ControlPlane/Subscriptions/{subscriptionId}/EventTypes` (AdminListSubscribedEvents)
- `/v1/ControlPlane/Subscriptions/{subscriptionId}/EventTypes/{eventType}` (AdminGetSubscribedEvent)
- ## 2026-08-26
- Minor updates (formatting, metadata)
- ## 2026-08-26
- Minor updates (formatting, metadata)
- ## 2026-08-25
- **Content updates**:
- Updated description for `CreateDestination`

**Email**
- # API Changes
- ## 2026-09-02
- **Added 1 new path(s)**:
- `/v1/Sends/Cohorts` (sendCohort)
- ## 2026-08-28
- **Content updates**:
- Updated summary for `sendTransactional`
- Added parameter(s) to `sendTransactional`: X-Twilio-Version
- Updated schema description for `SuppressionsGroup`
- Added properties to `SuppressionsGroup`: type
- Removed properties from `SuppressionsGroup`: mode
- Updated schema description for `SuppressionsGlobal`
- Added properties to `SuppressionsGlobal`: type
- Removed properties from `SuppressionsGlobal`: mode
- Updated schema description for `Suppressions`
- Updated schema description for `LongRunningOperationResponse`
- ## 2026-08-27
- **Content updates**:
- Updated description for `SendEmail`
- Added parameter(s) to `SendEmail`: Content-Encoding, Idempotency-Key
- Updated schema description for `Envelope`
- Updated schema description for `SuppressionsGroup`
- Updated schema description for `SuppressionsGlobal`

**Iam**
- Removed redirect_urls from the GET /v1/Account/AuthorizedApps/{consentSid} response
- Added company_name, homepage_url, tos_url, and redirect_urls to the GET /v1/Account/AuthorizedApps/{consentSid} response
- Added GET /v1/Account/AuthorizedApps/{consentSid} - fetch authorized app details, including allowed permissions, by consent identifier SID
- added container-scoped entitlements endpoint (GET /v2/Container/{containerId}/Entitlements)

**Instrumentation**
- # API Changes
- ## 2026-09-04
- **Content updates**:
- Added `IdempotencyKeyHeader` to Create/Patch/Delete `AutoInstrumentationRule`; corrected the shared header's description
- Added `operationId`/`createdAt` to `LongRunningOperationResponse`; corrected example `status` from `RUNNING` to `PENDING`
- Renamed `Signal.timestamp` → `occurredAt`, `HourlyStats.hourTimestamp` → `hourAt`; uppercased `Signal.type` and `ListSignals`' `signalType` enums to SCREAMING_SNAKE_CASE
- Renamed `UserBehaviors` request/response fields to camelCase; added the `summaryDelivery` webhook callback
- Reshaped `PaginationMeta` (added required `key`, corrected `pageSize` bounds) and all 6 list operations (`ListEventSources`, `ListEventSourceDatasets`, `ListEventSchemas`, `ListAutoInstrumentationRules`, `ListSignals`, `ListSignalStats`) to the `meta` envelope; added `ListSignalStats`' `500` response
- Narrowed the domain's default `supportedRealms` to `dev-us1` only; `POST /v1/UserBehaviors` (`AnalyzeUserBehaviors`) keeps its own `dev-us1`/`stage-us1` override (prod withheld pending stage validation) — every other operation is now dev-only
- ## 2026-08-31
- **Content updates**:
- Fixed stale `tdi_` TTID prefix throughout (path params, examples, transaction URLs) to `events_`; unified dataset/schema ID formats (`tdi_dat_`/`tdi_dataset_` → `events_dataset_`, `tdi_schema_` → `events_evsch_`); fixed rule-version examples to match the real `version: integer` field
- Fixed `operationId` to use the domain-agnostic `proc_job_` TTID prefix; corrected the `OperationId` parameter's length constraint (`max=34` → `max=35`) and added a `pattern`
- Fixed two length constraints hardcoded for the old `tdi_` prefix length: `IngestEventBatch`'s `sourceId` path parameter (`maxLength` 37 → 40); removed the stale, redundant `Twilio-Write-Key` header parameter
- Added the missing `AutoInstrumentationRuleId` regex `pattern`
- Fixed `info.title` ("Twilio Data Ingress - Instrumentation API" → "Events Domain - Instrumentation API")
- **Added 1 new API path**:
- `/v1/UserBehaviors` (AnalyzeUserBehaviors)
- ## 2026-07-28
- **Initial release** — 21 paths, 37 operations across three API surfaces:
- **Control Plane** (`/v1/ControlPlane/…`):
- `/v1/ControlPlane/EventSources` (CreateEventSource, ListEventSources)
- `/v1/ControlPlane/EventSources/{sourceId}` (FetchEventSource, PatchEventSource, DeleteEventSource)
- `/v1/ControlPlane/EventSources/{sourceId}/WriteKeys` (CreateWriteKey, ListWriteKeys)
- `/v1/ControlPlane/EventSources/{sourceId}/WriteKeys/{writeKey}` (DeleteWriteKey)
- `/v1/ControlPlane/EventSources/{sourceId}/Datasets` (CreateEventSourceDataset, ListEventSourceDatasets)
- `/v1/ControlPlane/EventSources/{sourceId}/Datasets/{datasetId}` (FetchEventSourceDataset, PatchEventSourceDataset, DeleteEventSourceDataset)
- `/v1/ControlPlane/EventSources/{sourceId}/EventSchemas` (CreateEventSchema, ListEventSchemas)
- `/v1/ControlPlane/EventSources/{sourceId}/EventSchemas/{schemaId}` (FetchEventSchema, PatchEventSchema, DeleteEventSchema)
- `/v1/ControlPlane/EventSources/{sourceId}/AutoInstrumentationRules` (CreateAutoInstrumentationRule, ListAutoInstrumentationRules)
- `/v1/ControlPlane/EventSources/{sourceId}/AutoInstrumentationRules/{autoInstrumentationRuleId}` (FetchAutoInstrumentationRule, PatchAutoInstrumentationRule, DeleteAutoInstrumentationRule)
- `/v1/ControlPlane/EventSources/{sourceId}/AutoInstrumentationRules/{autoInstrumentationRuleId}/Versions` (ListAutoInstrumentationRuleVersions)
- `/v1/ControlPlane/EventSources/{sourceId}/AutoInstrumentationRules/{autoInstrumentationRuleId}/Versions/{version}` (FetchAutoInstrumentationRuleVersion)
- `/v1/ControlPlane/Datasets` (ListDatasets)
- `/v1/ControlPlane/Datasets/{datasetId}` (FetchDataset)
- `/v1/ControlPlane/Operations/{operationId}` (FetchControlPlaneOperationStatus)
- `/v1/ControlPlane/Datasets` (ListDatasets)
- `/v1/ControlPlane/Datasets/{datasetId}` (FetchDataset)
- **Event Ingestion** (`/v1/EventSources/…`):
- `/v1/EventSources/{sourceId}/Batch` (IngestEventBatch)
- `/v1/EventSources/{sourceId}/AutoInstrumentationRules/{autoInstrumentationRuleId}/Preview` (TriggerAutoInstrumentationPreview)
- `/v1/EventSources/{sourceId}/AutoInstrumentationRules/{autoInstrumentationRuleId}/Preview/{operationId}` (GetAutoInstrumentationPreviewResult)
- **Signal API** (`/v1/EventSources/…`):
- `/v1/EventSources/{sourceId}/Signals` (IngestSignals, ListSignals)
- `/v1/EventSources/{sourceId}/Signals/{signalKey}` (GetSignalBySignalKey)
- `/v1/EventSources/{sourceId}/SignalStats` (ListSignalStats)

**Memory**
- ## 2026-08-27
- **Added 2 new path(s)** for Trait Extraction Strategies:
- `/v1/ControlPlane/TraitExtractionStrategies` (ListTraitExtractionStrategies, CreateTraitExtractionStrategy)
- `/v1/ControlPlane/TraitExtractionStrategies/{traitStrategyId}` (FetchTraitExtractionStrategy, UpdateTraitExtractionStrategy, DeleteTraitExtractionStrategy)

**Messaging**
- Remove the WhatsApp Senders v1 endpoints (`/v1/Channels/WhatsApp/Senders`) from RestProxy; the sender was routed to the sunsetting `messaging-whatsapp-k8s-orch` downstream. Use the Senders v2 API (`/v2/Channels/Senders`) instead.

**Voice**
- ## 2026-09-03
- Added `links.conversation` to Transcription resources as the absolute Conversations API URL for the
- transcript's `conversationId`. It is present once the transcript has been stored; the `links` object
- is omitted otherwise.
- ## 2026-09-01
- Removed `mediaUrl` from `CreateRequestWithMediaUrl`'s required fields so a request with neither `sourceId` nor `mediaUrl` reaches the downstream service, which rejects it with the specific error code 17500 instead of a generic gateway 400
- Set `additionalProperties: false` on both `CreateRequestWithSourceId` and `CreateRequestWithMediaUrl` so the two `oneOf` variants stay mutually exclusive: `sourceId` is undeclared on the media-URL variant and `mediaUrl` is undeclared on the source-ID variant, keeping every request shape resolvable to exactly one variant


[2026-08-27] Version 1.31.0
---------------------------
**Library - Chore**
- [PR #337](https://github.com/twilio/twilio-go/pull/337): update CI/CD pipeline as per oss publishing. Thanks to [@kridai](https://github.com/kridai)!

**Twiml**
- Remove `<Assistant>` noun from `<Connect>` verb as part of the AI Assistants deprecation **(breaking change)**
- Add `passports` attribute to `<Dial>` verb for SHAKEN/STIR passport passthrough

**Accounts**
- Add `SuppressEmailNotification` parameter to the Secondary Auth Token and Auth Token promotion endpoints. Set it to `true` to suppress the email notification sent to account owners and administrators. Defaults to `false`, preserving existing behavior.
- Add SMS Pumping Protection GET and POST API

**Ai**
- Removing ai workbench apis

**Api**
- Add missing `uri` property to the `twiml_session` resource

**Data-ingress**
- ## 2026-08-07
- **Removed 1 API path**:
- `/v1/DataQuery` (Realtime DataQuery)
- ## 2026-07-07
- **Added 1 new API path  (data plane)**:
- `/v1/DataQuery` (Realtime DataQuery)
- ## 2026-06-17
- **Content updates**:
- Added properties to `OAuthJWTBearerCredentials`: privateKey, privateKeyPassphrase
- ## 2026-06-12
- **Added 16 new path(s)**:
- `/v1/DataSyncs/{syncId}` (FetchDataSync)
- `/v1/CloudAppSources/{sourceId}/Objects` (ListCloudAppObjects)
- `/v1/WarehouseSources/{sourceId}/Preview` (CreateWarehousePreview)
- `/v1/WarehouseSources/{sourceId}/Preview/{operationId}` (FetchWarehousePreview)
- `/v1/DataSample/{operationId}` (FetchDataSample)
- `/v1/ControlPlane/CloudAppSources/{sourceId}` (FetchCloudAppSource, PatchCloudAppSource, DeleteCloudAppSource)
- `/v1/ControlPlane/CloudAppSources/{sourceId}/Datasets` (ListCloudAppDatasets, CreateCloudAppDataset)
- `/v1/ControlPlane/CloudAppSources/{sourceId}/Datasets/{datasetId}` (FetchCloudAppDataset, PatchCloudAppDataset, DeleteCloudAppDataset)
- `/v1/ControlPlane/WarehouseSources/{sourceId}` (FetchWarehouseSource, PatchWarehouseSource, DeleteWarehouseSource)
- `/v1/ControlPlane/WarehouseSources/{sourceId}/Datasets` (ListWarehouseDatasets, CreateWarehouseDataset)
- ...and 6 more paths
- **Removed 16 path(s)**:
- `/v1/DataSyncs/{SyncId}` (FetchDataSync)
- `/v1/CloudAppSources/{SourceId}/Objects` (ListCloudAppObjects)
- `/v1/WarehouseSources/{SourceId}/Preview` (CreateWarehousePreview)
- `/v1/WarehouseSources/{SourceId}/Preview/{OperationId}` (FetchWarehousePreview)
- `/v1/DataSample/{OperationId}` (FetchDataSample)
- `/v1/ControlPlane/CloudAppSources/{SourceId}` (FetchCloudAppSource, PatchCloudAppSource, DeleteCloudAppSource)
- `/v1/ControlPlane/CloudAppSources/{SourceId}/Datasets` (ListCloudAppDatasets, CreateCloudAppDataset)
- `/v1/ControlPlane/CloudAppSources/{SourceId}/Datasets/{DatasetId}` (FetchCloudAppDataset, PatchCloudAppDataset, DeleteCloudAppDataset)
- `/v1/ControlPlane/WarehouseSources/{SourceId}` (FetchWarehouseSource, PatchWarehouseSource, DeleteWarehouseSource)
- `/v1/ControlPlane/WarehouseSources/{SourceId}/Datasets` (ListWarehouseDatasets, CreateWarehouseDataset)
- ...and 6 more paths
- ## 2026-06-11
- **Added 3 new Signal API path(s) for public exposure (data plane)**:
- `/v1/EventSources/{sourceId}/Signals` (ListSignals)
- `/v1/EventSources/{sourceId}/Signals/{signalKey}` (GetSignalBySignalKey)
- `/v1/EventSources/{sourceId}/SignalStats` (ListSignalStats)
- **Added new Signal API schemas**:
- Signal, SignalListResponse, HourlyStats, SignalStatsResponse
- ## 2026-05-26
- **Added 12 new path(s) for public exposure**:
- `/v1/ControlPlane/EventSources` (CreateEventSource, ListEventSources)
- `/v1/ControlPlane/EventSources/{SourceId}` (FetchEventSource, PatchEventSource, DeleteEventSource)
- `/v1/ControlPlane/EventSources/{SourceId}/WriteKeys` (CreateWriteKey, ListWriteKeys)
- `/v1/ControlPlane/EventSources/{SourceId}/WriteKeys/{WriteKey}` (DeleteWriteKey)
- `/v1/ControlPlane/EventSources/{SourceId}/Datasets` (CreateEventSourceDataset, ListEventSourceDatasets)
- `/v1/ControlPlane/EventSources/{SourceId}/Datasets/{DatasetId}` (FetchEventSourceDataset, PatchEventSourceDataset, DeleteEventSourceDataset)
- `/v1/ControlPlane/EventSources/{SourceId}/EventSchemas` (CreateEventSchema, ListEventSchemas)
- `/v1/ControlPlane/EventSources/{SourceId}/EventSchemas/{SchemaId}` (FetchEventSchema, PatchEventSchema, DeleteEventSchema)
- `/v1/ControlPlane/AutoInstrumentationRule` (CreateAutoInstrumentationRule, ListAutoInstrumentationRules)
- `/v1/ControlPlane/AutoInstrumentationRule/{AutoInstrumentationRuleId}` (FetchAutoInstrumentationRule, PatchAutoInstrumentationRule, DeleteAutoInstrumentationRule)
- `/v1/ControlPlane/AutoInstrumentationRule/{AutoInstrumentationRuleId}/Versions` (ListAutoInstrumentationRuleVersions)
- `/v1/ControlPlane/AutoInstrumentationRule/{AutoInstrumentationRuleId}/Versions/{Version}` (FetchAutoInstrumentationRuleVersion)
- **Added new schemas**:
- EventSource, EventSourceCreate, EventSourceUpdate
- WriteKey, WriteKeyCreate
- EventSourceDataset, EventSourceDatasetCreate, EventSourceDatasetUpdate
- EventSchema, EventSchemaCreate, EventSchemaUpdate, EventSchemaField, EventSchemaProperty
- AutoInstrumentationRule, AutoInstrumentationRuleCreate, AutoInstrumentationRuleUpdate
- AutoInstrumentationRuleVersion, AutoInstrumentationRuleVersionsResponse
- ## 2026-06-12
- **Added 16 new path(s)**:
- `/v1/DataSyncs/{syncId}` (FetchDataSync)
- `/v1/CloudAppSources/{sourceId}/Objects` (ListCloudAppObjects)
- `/v1/WarehouseSources/{sourceId}/Preview` (CreateWarehousePreview)
- `/v1/WarehouseSources/{sourceId}/Preview/{operationId}` (FetchWarehousePreview)
- `/v1/DataSample/{operationId}` (FetchDataSample)
- `/v1/ControlPlane/CloudAppSources/{sourceId}` (FetchCloudAppSource, PatchCloudAppSource, DeleteCloudAppSource)
- `/v1/ControlPlane/CloudAppSources/{sourceId}/Datasets` (ListCloudAppDatasets, CreateCloudAppDataset)
- `/v1/ControlPlane/CloudAppSources/{sourceId}/Datasets/{datasetId}` (FetchCloudAppDataset, PatchCloudAppDataset, DeleteCloudAppDataset)
- `/v1/ControlPlane/WarehouseSources/{sourceId}` (FetchWarehouseSource, PatchWarehouseSource, DeleteWarehouseSource)
- `/v1/ControlPlane/WarehouseSources/{sourceId}/Datasets` (ListWarehouseDatasets, CreateWarehouseDataset)
- ...and 6 more paths
- **Removed 16 path(s)**:
- `/v1/DataSyncs/{SyncId}` (FetchDataSync)
- `/v1/CloudAppSources/{SourceId}/Objects` (ListCloudAppObjects)
- `/v1/WarehouseSources/{SourceId}/Preview` (CreateWarehousePreview)
- `/v1/WarehouseSources/{SourceId}/Preview/{OperationId}` (FetchWarehousePreview)
- `/v1/DataSample/{OperationId}` (FetchDataSample)
- `/v1/ControlPlane/CloudAppSources/{SourceId}` (FetchCloudAppSource, PatchCloudAppSource, DeleteCloudAppSource)
- `/v1/ControlPlane/CloudAppSources/{SourceId}/Datasets` (ListCloudAppDatasets, CreateCloudAppDataset)
- `/v1/ControlPlane/CloudAppSources/{SourceId}/Datasets/{DatasetId}` (FetchCloudAppDataset, PatchCloudAppDataset, DeleteCloudAppDataset)
- `/v1/ControlPlane/WarehouseSources/{SourceId}` (FetchWarehouseSource, PatchWarehouseSource, DeleteWarehouseSource)
- `/v1/ControlPlane/WarehouseSources/{SourceId}/Datasets` (ListWarehouseDatasets, CreateWarehouseDataset)
- ...and 6 more paths

**Deletions**
- # API Changes
- ## 2026-06-23
- Initial public Rest Proxy registration for the User Data Deletions API
- (`POST` / `GET /v1/UserDataDeletions`, `GET /v1/UserDataDeletions/{deletionId}`,
- `GET /v1/Operations/{operationId}`).
- A single request may mix identifier formats: E.164 phone numbers, email
- addresses, and profile IDs.

**Destinations**
- # API Changes
- ## 2026-08-12
- Minor updates (formatting, metadata)
- ## 2026-08-12
- **Content updates**:
- Added properties to `DestinationType`: releaseStatus
- Removed properties from `DestinationType`: maturity
- ## 2026-08-07
- **Content updates**:
- Updated summary for `ListDestinationSupportedEventTypes`
- ## 2026-08-07
- **Content updates**:
- Updated summary for `ListDestinationSupportedEventTypes`
- ## 2026-08-07
- **Added 3 new path(s)**:
- `/v1/Catalog/DestinationSupportedEventTypes` (ListDestinationSupportedEventTypes)
- `/v1/ControlPlane/Subscriptions/{subscriptionId}/EventTypes` (ListSubscribedEvents, CreateSubscribedEvent)
- `/v1/ControlPlane/Subscriptions/{subscriptionId}/EventTypes/{eventType}` (GetSubscribedEvent, UpdateSubscribedEvent, DeleteSubscribedEvent)
- **Removed 3 path(s)**:
- `/v1/ControlPlane/Subscriptions/{subscriptionId}/SubscribedEvents` (ListSubscribedEvents, CreateSubscribedEvent)
- `/v1/ControlPlane/Subscriptions/{subscriptionId}/SubscribedEvents/{eventType}` (GetSubscribedEvent, UpdateSubscribedEvent, DeleteSubscribedEvent)
- `/v1/Catalog/DestinationEventTypes` (ListDestinationEventTypes)
- ## 2026-08-04
- Minor updates (formatting, metadata)
- ## 2026-08-04
- Minor updates (formatting, metadata)
- ## 2026-08-04
- Minor updates (formatting, metadata)
- ## 2026-08-04
- Minor updates (formatting, metadata)
- ## 2026-08-04
- **Content updates**:
- Added properties to `SubscriptionResponse`: eventTypes
- ## 2026-08-03
- **Content updates**:
- Added properties to `DestinationType`: documentationUrl, maturity, tier, categories
- ## 2026-07-27
- Minor updates (formatting, metadata)
- ## 2026-07-23
- **Content updates**:
- `meta` is now a required property in the response of `ListDestinations`, `ListSubscriptions`, and `ListSubscribedEvents`
- `CreateSubscribedEvent` request body schema consolidated onto `SubscribedEventInput` (previously `SubscribedEventCreate`, a duplicate schema)
- Added response examples for `ListDestinations`, `ListSubscriptions`, and `ListSubscribedEvents`
- ## 2026-07-23
- **Added 1 new path(s)**:
- `/v1/Catalog/DestinationEventTypes` (ListDestinationEventTypes)
- ## 2026-07-22
- **Content updates**:
- Added parameter(s) to `ListDestinations`: namePrefix
- Updated description for `UpdateSubscription`
- Added properties to `SubscriptionUpdate`: eventTypes
- ## 2026-07-16
- Initial release with 9 paths and 18 operations

**Events**
- Add `stage-ie1` realm support for EventTypes and Schemas endpoints (datataps-catalog)

**Memory**
- ## 2026-08-18
- **Breaking change**:
- Removed the deprecated `CSV` and `DATASET` values from the `DataMappingType` enum.
- `INGRESS`, `DATASET_CLOUDAPP`, and `DATASET_WAREHOUSE` are the only valid values now.
- Removed the `DataMappingFromCSV` and `DataMappingFromDataSet` schemas and their
- `oneOf`/discriminator entries on `DataMappingFromTypes`, along with the corresponding
- `CSV`/`DATASET` discriminator mapping keys.
- Any caller still sending `type: CSV` or `type: DATASET` on `CreateDataMapping` or
- `UpdateDataMapping` (or filtering `ListDataMappings`/`ListDataMappingSuggestions` by
- those values) will get a 400.
- ## 2026-08-10
- No path changes (updated metadata only)
- `DataMappingType` gains `INGRESS`, `DATASET_CLOUDAPP`, and `DATASET_WAREHOUSE`.
- `CSV` and `DATASET` remain valid and unchanged; they are deprecated aliases and
- will be removed in a follow-up change.
- `DataMappingFromTypes` gains three `oneOf` members and three discriminator keys:
- `DataMappingFromIngress` (renames `DataMappingFromCSV`),
- `DataMappingFromCloudAppDataSet` and `DataMappingFromWarehouseDataSet`
- (both split from `DataMappingFromDataSet`, distinguishing a cloud-app-backed
- TDI dataset from a warehouse-backed one).
- Additive and backwards compatible: existing `CSV` and `DATASET` payloads are
- unaffected.
- ## 2026-08-10
- **Content updates**:
- Removed `Events` endpoints from the spec, as they were hidden, never implemented, and are not part of the public API
- ## 2026-08-07
- **New functionality**:
- Added `pageSize`, `pageToken`, and `orderBy` query parameters to `ListProfileImportsV2`, plus a `meta` object in its response, to support pagination.
- **Content updates**:
- Updated the `ListProfileImportsV2` description to document the new pagination behavior.
- Corrected the example presigned upload URL on `CreateProfilesImportV2` to match the real S3 bucket naming convention.
- Corrected the `meta.key` example on `ListProfileTraits`'s response (was `profiles`, now `traits`) to accurately describe which response field it points to.
- ## 2026-08-07
- **Content updates**:
- Updated `matchingRules` description in `IdentityResolutionSettingsCore` to remove compound `AND` rule documentation
- ## 2026-07-30
- **Content updates**:
- Increased the maximum value for the Twilio error `code` from `99999` to `999999`
- ## 2026-07-28
- **Content updates**:
- Updated the `pageSize` description on the pagination `Meta` schema to clarify it reflects the number of items actually returned, not the requested or default page size.
- ## 2026-07-13
- **Content updates**:
- Renamed `ListProfiles` response schema references from `ProfileID`/`ProfilesMeta` to `IdentityProfileID`/`IdentityProfilesMeta` (new `IdentityProfilesMeta` schema added; `ProfileID`/`ProfilesMeta` retained for other operations).
- ## 2026-07-08
- **Content updates**:
- Updated description for `CreateDataMappingSuggestion`
- Updated description for `FetchDataMappingSuggestion`
- ## 2026-07-06
- **Added 2 new path(s)**:
- `/v1/ControlPlane/Stores/{storeId}/DataMappings/Suggestions` (ListDataMappingSuggestions, CreateDataMappingSuggestion)
- `/v1/ControlPlane/Stores/{storeId}/DataMappings/Suggestions/{suggestionId}` (FetchDataMappingSuggestion)
- ## 2026-06-26
- **Content updates**:
- Minor updates (formatting, metadata)
- Updated x-twilio location parameter from `instance` to `list` for all endpoints that don't end with a /{param}
- Updated description for `UpdateProfileTraits`
- Updated summary for `UpdateProfileTraits`
- Removed properties from `MappingTraitItem`: fieldName
- Removed `additionalProperties` from `allof` schemas since it isn't supported and causes invalid lint errors on example blocks.
- matruity ga and libraryVisibility public
- ## 2026-06-24
- **Content updates**:
- Add ConversationID as an optional query parameter for ListObservations and ListConversationSummaries
- ## 2026-05-01
- Updated description & summary for `UpdateProfileTraits`
- Updated description for `FetchIdentityResolutionSettings`
- Removed properties from `MappingTraitItem`: fieldName
- Updated patch Observations to not require `occurredAt`, `content`, or `source`
- ## 2026-04-28
- **Content updates**:
- Updated description for `UpdateProfileTraits`
- Updated summary for `UpdateProfileTraits`
- Added properties to `TraitDefinition`: validationRule
- Removed properties from `MappingTraitItem`: fieldName

**Messaging_admin**
- Add Intelligent Alerts endpoints at `/v1/Messaging/IntelligentAlertsEvents/*`, routing to intelligent-alerts-api via messaging-monkey-backend. Account SID is a required query parameter (`accountSid`) on all three endpoints.

**Voice**
- ## 2026-08-05
- Added GET /v3/Transcriptions to list and filter transcriptions (status, sourceId, languageCode, createdAfter/createdBefore) with pageSize/pageToken pagination. createdAfter is inclusive and createdBefore exclusive. Returns 422 (error code 17535) when a sourceId's historical item count exceeds the service scan cap

**Webhooks**
- # API Changes
- ## 2026-08-24
- **Changed**: Created Webhooks Config API ( https://docs.google.com/document/d/1zkAJD8a8MgoxWifdYDl_d465Az3W6CcD9fuCC2xlSXE/edit?tab=t.0#heading=h.u9e0ry6oe89j ), that includes 7 new resource(s)**: SharedKeys, AuthProfiles, Settings, Rules, Operations, Tests, EdgeZones in /v1/Webhooks referencing webhooks-config downstream.


[2026-05-07] Version 1.30.9
---------------------------
**Library - Fix**
Releasing new version due to checksum error.

[2026-05-07] Version 1.30.8
---------------------------
**Library - Fix**
Releasing new version due to checksum error.

[2026-05-07] Version 1.30.7
---------------------------
**Library - Fix**
- [PR #331](https://github.com/twilio/twilio-go/pull/331): secops issue for TwiML Markup Attributes Overwrite Via OptionalA…. Thanks to [@manisha1997](https://github.com/manisha1997)!

**Conversations**
- update actions api visibility

**Memory**
- ## 2026-05-07
- **Content updates**:
- include store api


[2026-05-06] Version 1.30.6
---------------------------
**Twiml**
- Set `recording_configuration_id` attribute to public visibility in `<Conference>`, `<Dial>`, `<Record>` verbs and `<Recording>` noun

**Api**
- Add RecordingConfigurationId parameter for CreateCall, CreateCallRecording, CreateConferenceRecording, and CreateParticipant endpoints

**Authy**
- # Changelog
- ## v1
- Added Authy API v1 under `/v1` — initial onboarding of Public API (`/v1/protected/*`), Device API (`/v1/json/*`), and Dashboard API (`/v1/dashboard/*`) behind REST Proxy using transparent proxy mode.

**Data-ingress**
- ## 2026-04-21
- **Content updates**:
- Updated description for `CreateDataSync`
- Updated description for `DeleteCloudAppDataset`
- Updated description for `DeleteWarehouseDataset`
- ## 2026-04-20
- Minor updates (formatting, metadata)
- ## 2026-04-17
- updated operationId for dataplane APIs,Minor updates (formatting, metadata)
- ## 2026-04-15
- libraryVisibility to private
- ## 2026-04-14
- **Added 1 new path(s)**:
- `/v1/DataSyncs/Latest` (GetLatestDataSyncs)

**Memory**
- ## 2026-04-21
- **Content updates**:
- Remove Prefer/Async-Operation headers
- ## 2026-04-21
- **Content updates**:
- Added 301 response for `ListIdentifiers` and `GetIdentifier`
- Added 308 response for `DeleteProfile`, `CreateIdentifier`, `PatchIdentifier`, and `DeleteIdentifier`
- ## 2026-04-14
- **Modified 1 path(s)**:
- `/v1/ControlPlane/Stores/{storeId}` (added delete)
- Minor updates (formatting, metadata)

**Voice**
- ## 2026-04-17
- Added `I-Twilio-Auth-Account` to `downstreamRequest` headers in POST /v3/Transcriptions transactions to document RestProxy account header injection
- ## 2026-04-10
- Added initial version of Transcriptions V3 API
- Added POST /v3/Transcriptions endpoint to create a new transcription from a source ID or media URL


[2026-04-14] Version 1.30.5
---------------------------
**Twiml**
- Add `backgroundNoiseReduction`, `speechTimeout`, `deepgramSmartFormat`, `ignoreBackchannel`, `events` attributes to `<ConversationRelay>`

**Api**
- Enabled incoming phone numbers(IPN) public apis in stage-ie1

**Data-ingress**
- ## 2026-04-09
- **Content updates**:
- Added parameter(s) to `GetDataSync`: datasetId
- ## 2026-04-09
- Minor updates (formatting, metadata)
- ## 2026-04-06
- Minor updates (formatting, metadata)
- ## 2026-04-06
- Minor updates (formatting, metadata)
- ## 2026-04-06
- Minor updates (formatting, metadata)
- ## 2026-04-06
- Minor updates (formatting, metadata)
- ## 2026-04-06
- **Content updates**:
- Added properties to `CloudAppSourceUpdate`: config
- Added properties to `CloudAppDatasetUpdate`: schedule
- Added properties to `WarehouseSourceUpdate`: config
- Added properties to `WarehouseDatasetUpdate`: schedule
- ## 2026-04-06
- **Content updates**:
- Updated description for `GetCloudAppPreviewResult`
- Updated description for `GetWarehousePreviewResult`
- Updated description for `GetDataSampleResult`
- ## 2026-03-27
- Add schema oneOf back without discriminator
- ## 2026-03-26
- Minor updates (formatting, metadata)
- ## 2026-03-26
- Added prod-us1 to supportedRealms for all endpoints
- ## 2026-03-25
- Minor updates (formatting, metadata)
- ## 2026-03-24
- Minor updates (formatting, metadata)
- ## 2026-03-24
- Minor updates (formatting, metadata)
- ## 2026-03-24
- Minor updates (formatting, metadata)
- ## 2026-03-24
- **Added 10 new path(s)**:
- `/v1/DataSyncs` (ListDataSyncs, TriggerDataSync)
- `/v1/DataSyncs/{SyncId}` (GetDataSync)
- `/v1/CloudAppSources/{SourceId}/Objects` (ListCloudAppObjects)
- `/v1/CloudAppSources/{SourceId}/Objects/{Name}/Properties` (ListCloudAppObjectProperties)
- `/v1/CloudAppSources/{SourceId}/Objects/{Name}/Preview` (PreviewCloudAppObjectData)
- `/v1/CloudAppSources/{SourceId}/Objects/{Name}/Preview/{OperationId}` (GetCloudAppPreviewResult)
- `/v1/WarehouseSources/{SourceId}/Preview` (PreviewWarehouseData)
- `/v1/WarehouseSources/{SourceId}/Preview/{OperationId}` (GetWarehousePreviewResult)
- `/v1/DataSample` (TriggerDataSample)
- `/v1/DataSample/{OperationId}` (GetDataSampleResult)
- ## 2026-03-24
- Minor updates (formatting, metadata)
- ## 2026-03-24
- Use `explode: true` for query params when getting by ids and limit max items to 25
- Make schema description for `Schema` more specific by using oneOf without discriminator for now.

**Insights**
- Added Insights Domains endpoints under `/v3/InsightsDomains/*` (Query + Metadata) to provide a versioned, GA-ready namespace alongside existing `/preview` endpoints.

**Mcp**
- # API Changes
- ## 2026-04-07
- **Added 1 new path(s)**:
- `/v1/docs` (InvokeDocsMcp)

**Memory**
- ## 2026-04-09
- **Removed 2 path(s)**:
- `/v1/Stores/{storeId}/Profiles/Import` (ListProfileImports, CreateProfilesImport)
- `/v1/Stores/{storeId}/Profiles/Import/{importId}` (FetchProfileImport)
- libraryVisibility: private, docsVisibility: private
- ## 2026-04-08
- **Content updates**:
- Added 301 response for `GetProfile` and `GetProfileTraits`
- Added canonical ID header to response for `GetProfile` and `GetProfileTraits`
- Add 308 response for `PatchProfile`
- ## 2026-04-07
- Added `AGENT` and `UNKNOWN` values to `ParticipantType` enum
- ## 2026-04-06
- **Content updates**:
- Added async operation support to `UpdateTraitGroup` 202 response (Operation-Id, Location, Retry-After headers; statusUrl in body)
- Added async operation support to `CreateDataMapping`, `UpdateDataMapping`, `DeleteDataMapping` 202 responses (Operation-Id, Location, Retry-After headers; statusUrl in body)
- ## 2026-03-30
- **Content updates**:
- Updated description for `FetchProfileMemory`
- ## 2026-03-27
- **Content updates**:
- Updated schema description for `TraitGroupCore`
- ## 2026-03-25
- **Content updates**:
- Removed properties from `TraitDefinition`: displayName
- ## 2026-03-25
- **Content updates**:
- Updated description for `UpdateProfileTraits`
- Updated description for `FetchIdentityResolutionSettings`
- Updated description for `UpdateIdentityResolutionSettings`
- Updated schema description for `IdentityResolutionSettingsCore`
- Updated schema description for `TraitGroupCore`
- Made all fields besides `idType` optional w/ defaults for schema `IdentifierConfig`
- ## 2026-03-24
- **Content updates**:
- Added properties to `OperationStatus`: result


[2026-03-24] Version 1.30.4
---------------------------
**Data-ingress**
- # API Changes
- ## 2026-03-23
- Added stage-us1 to supportedRealms for all endpoints
- ## 2026-03-20
- **Content updates**:
- Removed estimatedCompletionTime from `LongRunningOperationResponse`
- Moved operationId from `LongRunningOperationResponse` to headers
- ## 2026-03-18
- **Added 1 new path(s)**:
- `/v1/ControlPlane/Operations/{OperationId}` (GetControlPlaneOperationStatus)
- ## 2026-03-11
- Minor updates (formatting, metadata)
- ## 2026-03-11
- Minor updates (formatting, metadata)
- ## 2026-03-11
- Minor updates (formatting, metadata)
- ## 2026-03-11
- Minor updates (formatting, metadata)
- ## 2026-03-11
- Minor updates (formatting, metadata)
- ## 2026-03-05
- Initial release with 10 paths and 22 operations

**Memory**
- ## 2026-03-19
- **Added 1 new path(s)**:
- `/v1/ControlPlane/Operations/{operationId}` (FetchOperation)
- ## 2026-03-11
- Minor updates (formatting, metadata)


[2026-03-10] Version 1.30.3
---------------------------
**Library - Docs**
- [PR #325](https://github.com/twilio/twilio-go/pull/325): Errorv1 bug fix preview. Thanks to [@manisha1997](https://github.com/manisha1997)!

**Twiml**
- Rename `recording_configuration` to `recording_configuration_id` attribute in `<Conference>`, `<Dial>`, `<Record>` verbs and `<Recording>` noun

**Ace**
- # ACE Signals API Changes
- ## 2026-02-18
- Initial release: POST /signals, GET/POST /signals/{signal_id}/results, GET /health
- Enables OneAdmin integration for synchronous signal ingestion and policy result polling
- Supports permission-based authorization for signal operations
- Health endpoint available for monitoring without authentication

**Api**
- Added optional parameter `Confirmation` to Payments create endpoint to enable payment confirmation prompt before gateway submission
- Added optional parameter `RequireMatchingInputs` to Payments create endpoint for input confirmation in agent-assisted payment flows
- Added matcher capture types (`payment-card-number-matcher`, `expiration-date-matcher`, `security-code-matcher`, `postal-code-matcher`) to Payments update endpoint

**Memory**
- ## 2026-03-06
- **Modified 1 path(s)**:
- `/v1/Stores/{storeId}/Profiles/{profileId}/ConversationSummaries/{summaryId}` (added patch, get)


[2026-02-18] Version 1.30.2
---------------------------
**Library - Chore**
- [PR #321](https://github.com/twilio/twilio-go/pull/321): update tests for V1 error response. Thanks to [@tiwarishubham635](https://github.com/tiwarishubham635)!

**Api**
- Remove inequality examples from Calls StartTime and EndTime filter descriptions

**Memory**
- ## 2026-02-06
- Minor updates (formatting, metadata)
- ## 2026-02-06
- Minor updates (formatting, metadata)
- ## 2026-02-06
- ## 2026-01-23
- ## 2026-01-23
- **Added 3 new path(s)**:
- `/v1/Stores/{storeId}/Profiles/Imports` (ListProfileImportsV2, CreateProfilesImportV2)
- `/v1/Stores/{storeId}/Profiles/Imports/{importId}` (FetchProfileImportV2)
- **Removed 6 path(s)**:
- `/v1/KnowledgeBases/{kbId}/Knowledge` (ListKnowledge, CreateKnowledge)
- `/v1/KnowledgeBases/{kbId}/Search` (KnowledgeSearch)
- `/v1/KnowledgeBases/{kbId}/Knowledge/{knowledgeId}` (RetrieveKnowledge, PatchKnowledge, DeleteKnowledge)
- `/v1/KnowledgeBases/{kbId}/Knowledge/{knowledgeId}/Chunks` (ListKnowledgeChunks)
- `/v1/ControlPlane/KnowledgeBases` (ListKnowledgeBases, CreateKnowledgeBase)
- `/v1/ControlPlane/KnowledgeBases/{kbId}` (GetKnowledgeBase, UpdateKnowledgeBase, DeleteKnowledgeBase)
- ## 2026-01-05
- ## 2026-01-05
- Initial release with 26 paths and 48 operations


[2026-02-05] Version 1.30.1
---------------------------
**Library - Fix**
- [PR #318](https://github.com/twilio/twilio-go/pull/318): region API domain processing. Thanks to [@manisha1997](https://github.com/manisha1997)!

**Twiml**
- Add `recording_configuration` attribute to `<Recording>` noun

**Api**
- Clarify the behavior of date filters with the Calls API
- Added Phone Number `type` property to `/IncomingPhoneNumbers` resource

**Memory**
- ## 2026-01-23
- No path changes (updated metadata only)
- ## 2026-01-22
- No path changes (updated metadata only)
- ## 2026-01-22
- **Modified 1 path(s)**:
- `/v1/Stores/{storeId}/Profiles/{profileId}` (added delete)


[2026-01-22] Version 1.30.0
---------------------------
**Library - Chore**
- [PR #311](https://github.com/twilio/twilio-go/pull/311): add token pagination. Thanks to [@tiwarishubham635](https://github.com/tiwarishubham635)!
- [PR #316](https://github.com/twilio/twilio-go/pull/316): update yaml dependency. Thanks to [@tiwarishubham635](https://github.com/tiwarishubham635)!
- [PR #312](https://github.com/twilio/twilio-go/pull/312): add support for v1 error response. Thanks to [@tiwarishubham635](https://github.com/tiwarishubham635)!
- [PR #310](https://github.com/twilio/twilio-go/pull/310): test correct percent encoding for url params. Thanks to [@tiwarishubham635](https://github.com/tiwarishubham635)!

**Library - Feature**
- [PR #313](https://github.com/twilio/twilio-go/pull/313): support Response headers. Thanks to [@tiwarishubham635](https://github.com/tiwarishubham635)!

**Twiml**
- Added support for <Uri> and <Headers> inside <Dial><Sip>

**Assistants**
- AI Assistants v1 release

**Autopilot**
- Remove Export resource from Autopilot Assistant
- Add dialogue_sid param to Query list resource
- Add Restore resource to Autopilot Assistant
- Add one new property in Query i.e dialogue_sid
- Add Export resource to Autopilot Assistant.
- Adds two new properties in Assistant i.e needs_model_build and development_stage
- Add Webhooks resource to Autopilot Assistant.
- Introduce `autopilot` subdomain with all resources from `preview.understand`

**Compliance**
- Added the new InventoryComplianceInsights API under version `/v1`.

**Content**
- changes for adding v2 endpoints

**Marketplace**
- Initial transition to Marketplace domain

**Memory**
- # API Changes
- ## 2026-01-15
- No path changes (updated metadata only)
- ## 2026-01-13
- **Added 1 new path(s)**:
- `/v1/Stores/{storeId}/Profiles/{profileId}/ConversationSummaries/{summaryId}` (DeleteProfileConversationSummary)
- ## 2026-01-12
- No path changes (updated metadata only)
- ## 2026-01-12
- No path changes (updated metadata only)
- ## 2026-01-12
- No path changes (updated metadata only)
- ## 2026-01-12
- **Added 2 new path(s)**:
- `/v1/Stores/{storeId}/Profiles/Imports` (ListProfileImportsV2, ImportProfilesV2)
- `/v1/Stores/{storeId}/Profiles/Imports/{importId}` (GetProfileImportV2)
- ## 2026-01-13
- No path changes (updated metadata only)
- ## 2026-01-07
- No path changes (updated metadata only)
- ## 2026-01-05
- No path changes (updated metadata only)
- ## 2025-12-17
- No path changes (updated metadata only)
- ## 2025-12-17
- No path changes (updated metadata only)
- ## 2025-12-17
- **Added 1 new path(s)**:
- `/v1/Stores/{storeId}/Profiles/{profileId}/Observations/{observationId}/Revisions` (ListObservationRevisions)

**Sender-ids**
- Added all v2 sender-id-service endpoints

**Trusthub**
- Add new delete endpoint for compliance_registration.

**Voice**
- Add ProvisioningStatus public API endpoints.

**Wise_owl**
- Init API as open-api spec
- Updated Get Chat, Send Message and Create Chat to include `contexts` in Message, instead of root Chat

**Www**
- Port APIs from oauth.twilio.com to www.twilio.com


[2026-01-07] Version 1.29.1
---------------------------
**Api**
- Added optional parameter `clientNotificationUrl` for create call api
- Added optional parameter `clientNotificationUrl` for create participant api


[2025-12-17] Version 1.29.0
---------------------------
**Trunking**
- Corrected the type used for phone number capabilities when accessed through a Trunk. **(breaking change)**
- Corrected the type used for phone number capabilities when accessed through a Trunk. **(breaking change)**

**Trusthub**
- Added new parameters in in toll-free initialize api payload.
- Remove the invalid status transition to Draft from the examples
- Change the value of email to a valid one in the examples.


[2025-12-03] Version 1.28.8
---------------------------
**Library - Chore**
- [PR #308](https://github.com/twilio/twilio-go/pull/308): region API domain processing. Thanks to [@manisha1997](https://github.com/manisha1997)!

**Api**
- Add `twiml_session` resource for calls
- Add `twiml_session` resource for calls

**Monitor**
- Update default output properties

**Trusthub**
- Added customer_profile_sid in toll-free initialize api payload.


[2025-11-20] Version 1.28.7
---------------------------
**Memory**
- # Memory API Changes
- Added initial Memory API endpoints with darkseagreen badge status


[2025-11-11] Version 1.28.6
---------------------------
**Twiml**
- Add new noun `<ConversationRelaySession>`
- Add support for `<Recording>` noun under `<Start>` verb


[2025-10-28] Version 1.28.5
---------------------------
**Ai**
- Add `error` as possible transcript status
- Add `error` as possible transcript status

**Chat**
- Updated v2 UserChannel `channel_status` from `not_participating` to `notParticipating`

**Intelligence**
- Make intelligence work with RestProxy
- Add additional enums to better represent the possible states
- Add `error` enum to transcription status to better align with possible outputs
- Add `json` output type to text classification

**Trusthub**
- Remove required parameter Primary Profile Sid from compliance_inquiry and compliance_inquiry_individual

**Accounts**
- Add Messaging GeoPermissions API changes


[2025-10-14] Version 1.28.4
---------------------------
**Api**
- Updated description for property `CallerDisplayName` for participant create request
- Updated description for property `CallerDisplayName` for participant create request

**Accounts**
- FILE_IS_AUTO_GENERATED: false


[2025-09-30] Version 1.28.3
---------------------------
**Library - Chore**
- [PR #302](https://github.com/twilio/twilio-go/pull/302): change oauth token endpoint. Thanks to [@tiwarishubham635](https://github.com/tiwarishubham635)!

**Insights**
- Replace `field` with `key` in Request Filters and Response Metadata Filters and  for Reports API


[2025-09-25] Version 1.28.2
---------------------------
**Api**
- Added optional parameter `CallerDisplayName` for conference participant outbound
- Updated description for property `to` in the participant create request


[2025-09-18] Version 1.28.1
---------------------------
**Api**
- Add `date_created` property to media resource and date_created filtering parameters for read action
- Updated the Recordings Resource `channels` property to clarify channels = # of channels in the recording resource and how to specify the # of channels in recording download

**Intelligence**
- Add encryption_credential_sid field in transcripts and services in v2

**Trusthub**
- Remove beta feature flag for all TH APIs
- Remove beta feature flag for ComplianceInquiries API to support OneConsole traffic

**Twiml**
- Add new noun `<AiSession>`


[2025-09-04] Version 1.28.0
---------------------------
**Api**
- Remove usage category enum from usage record and usage triggers API **(breaking change)**


[2025-08-28] Version 1.27.2
---------------------------
**Studio**
- Add `type` to Step resource APIs

**Verify**
- Allow to update all passkeys parameters in the service update


[2025-08-18] Version 1.27.1
---------------------------
**Accounts**
- Update beta feature flag for consent and contact bulk upsert APIs

**Api**
- Add multiple missing usage categories to usage records and usage triggers api
- Add `channels-whatsapp-template-marketing` and `channels-whatsapp-template-utility` to usage categories

**Conversations**
- Fix `state` spelling for `initializing` enum value
- Update `state` to include `intializing` for ServiceConversationWithParticipants and ConversationWithParticipants

**Flex**
- Adding new optional parameter `identity` to `web_channels` API in version `v2`

**Trusthub**
- Add required Permissions to the ComplianceInquiries API

**Verify**
- Add passkeys support to Verify API creating and updating services.
- Update `ienum` type for Factor creation
- Add passkeys as challenge and factor type


[2025-07-24] Version 1.27.0
---------------------------
**Library - Docs**
- [PR #294](https://github.com/twilio/twilio-go/pull/294): Remove preview messaging reference. Thanks to [@tiwarishubham635](https://github.com/tiwarishubham635)!

**Events**
- Remove `SinkSid` parameter when updating subscriptions. **(breaking change)**

**Twiml**
- Remove Duplicates.
- Add Polly Generative voices.
- Add Latest Google (Chirp3-HD) voices.


[2025-07-10] Version 1.26.5
---------------------------
**Library - Fix**
- [PR #291](https://github.com/twilio/twilio-go/pull/291): revert cluster test change to interface. Thanks to [@tiwarishubham635](https://github.com/tiwarishubham635)!

**Flex**
- update team name for web_channel, webchat_init_token, webchat_refresh_token


[2025-07-03] Version 1.26.4
---------------------------
**Bulkexports**
- Changed the type of 'details' field to be a list of objects instead of a single object

**Conversations**
- Updates to `method` casing for ConfgurationAddress, ConversationScopedWebhook, and ServiceConversationScopedWebhook for RestProxy compatibility

**Proxy**
- remove shortcodes resource as its no longer used

**Serverless**
- Change log field level from type `ienum` to `string` in Logs api

**Taskrouter**
- Remove `URL-encoded` from attributes param definition in tasks

**Trunking**
- Added `symmetric_rtp_enabled` property on Trunks.

**Twiml**
- Add support for `<WhatsApp>` noun under `<Dial>` verb


[2025-06-12] Version 1.26.3
---------------------------
**Api**
- Change DependentPhoneNumber `capabilities` type `object` and `date_created`, `date_updated` to `date_time<rfc2822>`
- Updated the `Default` value from 0 to 1 in the Recordings Resource `channels` property

**Serverless**
- Update `ienum` type level in Logs api

**Verify**
- Update Channel list in Verify Attempst API
- Update `ienum` type for Conversion_Status in Verify Attempts API

**Twiml**
- Add `us2` to the list of supported values for the region attribute in the `<Conference>` TwiML noun.


[2025-05-29] Version 1.26.2
---------------------------
**Library - Chore**
- [PR #289](https://github.com/twilio/twilio-go/pull/289): add mocking for Oauth. Thanks to [@manisha1997](https://github.com/manisha1997)!

**Api**
- Added several usage category enums to `usage_record` API

**Numbers**
- Update the porting documentation

**Verify**
- Update `ienum` type for Channels in Verify Attempts API


[2025-05-13] Version 1.26.1
---------------------------
**Library - Docs**
- [PR #285](https://github.com/twilio/twilio-go/pull/285): add changelog for jwt v5. Thanks to [@tiwarishubham635](https://github.com/tiwarishubham635)!

**Accounts**
- Changes to add date_of_consent param in Bulk Consent API

**Api**
- Change `friendly_name`, `date_created` and `date_updated` properties to type `string`.

**Twiml**
- Update twiml definition for `<ConversationRelay>` and `<Assistant>`


[2025-05-05] Version 1.26.0
---------------------------
**Library - Chore**
- [PR #282](https://github.com/twilio/twilio-go/pull/282): add access token example. Thanks to [@manisha1997](https://github.com/manisha1997)!
- [PR #277](https://github.com/twilio/twilio-go/pull/277): retract 1.25.0. Thanks to [@tiwarishubham635](https://github.com/tiwarishubham635)!
- [PR #275](https://github.com/twilio/twilio-go/pull/275): cluster test. Thanks to [@manisha1997](https://github.com/manisha1997)!

**Library - Feature**
- [PR #281](https://github.com/twilio/twilio-go/pull/281): orgs api. Thanks to [@manisha1997](https://github.com/manisha1997)!

**Library - Fix**
- [PR #280](https://github.com/twilio/twilio-go/pull/280): update github.com/golang-jwt/jwt to address vulnerability. Thanks to [@sigi-glovebox](https://github.com/sigi-glovebox)! **(breaking change)**
  - The JWT library been updated to version v5 and may require changes to your code. We recommend adding indirect dependency to your go.mod file to ensure compatibility. For example, you can add the following line to your go.mod file:
  ```
  require (
        github.com/golang-jwt/jwt/v5 v5.2.2 // indirect
    )
  ```

**Api**
- Add `response_key` for `Usage Triggers` fetch endpoint.

**Flex**
- Add Update Interaction API
- Adding `webhook_ttid` as optional parameter in Interactions API

**Serverless**
- Add node22 as a valid Build runtime
- Add node20 as a valid Build runtime

**Video**
- removed `transcribe_participants_on_connect` and `transcriptions_configuration` from the room resource **(breaking change)**
- Added `transcribe_participants_on_connect` and `transcriptions_configuration` to the room resource


[2024-04-08] Version 1.25.1
---------------------------
**Library - Chore**
- Retract v1.25.0 due to build issue [#276](https://github.com/twilio/twilio-go/issues/276)

[2025-04-07] Version 1.25.0
---------------------------
**Library - Chore**
- [PR #268](https://github.com/twilio/twilio-go/pull/268): Added patch method support. Thanks to [@sbansla](https://github.com/sbansla)!
- [PR #274](https://github.com/twilio/twilio-go/pull/274): Readme changes. Thanks to [@manisha1997](https://github.com/manisha1997)!
- [PR #273](https://github.com/twilio/twilio-go/pull/273): update readme. Thanks to [@manisha1997](https://github.com/manisha1997)!

**Library - Feature**
- [PR #272](https://github.com/twilio/twilio-go/pull/272): Oauth design (#269). Thanks to [@manisha1997](https://github.com/manisha1997)!

**Studio**
- Add documentation for parent_step_sid field in Step resource


[2025-03-20] Version 1.24.1
---------------------------
**Library - Chore**
- [PR #265](https://github.com/twilio/twilio-go/pull/265): update go versions. Thanks to [@manisha1997](https://github.com/manisha1997)!

**Accounts**
- Update Safelist API docs as part of prefix supoort

**Flex**
- Removing `first_name`, `last_name`, and `friendly_name` from the Flex User API

**Messaging**
- Add missing tests under transaction/phone_numbers and transaction/short_code


[2025-03-11] Version 1.24.0
---------------------------
**Api**
- Add the missing `emergency_enabled` field for `Address Service` endpoints

**Messaging**
- Add missing enums for A2P and TF

**Numbers**
- add missing enum values to hosted_number_order_status

**Twiml**
- Convert Twiml Attribute `speechModel` of type enum to string **(breaking change)**

**DataType Changes**
- Some attributes in multiple APIs has changed from Dictionary to Object **(breaking change)**. Please refer to the [API documentation](https://github.com/twilio/twilio-oai]) for more details.


[2025-02-20] Version 1.23.13
----------------------------
**Flex**
- Adding Digital Transfers APIs under v1/Interactions

**Numbers**
- Convert webhook_type to ienum type in v1/Porting/Configuration/Webhook/{webhook_type}

**Trusthub**
- Changing TrustHub SupportingDocument status enum from lowercase to uppercase since kyc-orch returns status capitalized and rest proxy requires strict casing


[2025-02-11] Version 1.23.12
----------------------------
**Api**
- Change downstream url and change media type for file `base/api/v2010/validation_request.json`.

**Intelligence**
- Add json_results for Generative JSON operator results

**Messaging**
- Add DestinationAlphaSender API to support Country-Specific Alpha Senders

**Video**
- Change codec type from enum to case-insensitive enum in recording and room_recording apis


[2025-01-28] Version 1.23.11
----------------------------
**Api**
- Add open-api file tag to `conference/call recordings` and `recording_transcriptions`.

**Events**
- Add support for subaccount subscriptions (beta)

**Insights**
- add new region to conference APIs

**Lookups**
- Add new `parnter_sub_id` query parameter to the lookup request


[2025-01-13] Version 1.23.10
----------------------------
**Messaging**
- Adds validity period Default value in service resource documentation


[2025-01-09] Version 1.23.9
---------------------------
**Numbers**
- Change beta feature flag to use v2/BulkHostedNumberOrders


[2024-12-12] Version 1.23.8
---------------------------
**Library - Chore**
- [PR #257](https://github.com/twilio/twilio-go/pull/257): pass query params in delete. Thanks to [@tiwarishubham635](https://github.com/tiwarishubham635)!


[2024-12-05] Version 1.23.7
---------------------------
**Api**
- Add optional parameter `intelligence_service` to `transcription`
- Updated `phone_number_sid` to be populated for sip trunking terminating calls.

**Numbers**
- Add Update Hosted Number Order V2 API endpoint
- Update Port in docs

**Twiml**
- Add optional parameter `intelligence_service` to `<Transcription>`
- Add support for new `<ConversationRelay>` and `<Assistant>` noun
- Add `events` attribute to `<Dial>` verb


[2024-11-15] Version 1.23.6
---------------------------
**Api**
- Added `ivr-virtual-agent-custom-voices` and `ivr-virtual-agent-genai` to `usage_record` API.
- Add open-api file tag to realtime_transcriptions

**Taskrouter**
- Add `api-tag` property to workers reservation
- Add `api-tag` property to task reservation


[2024-10-24] Version 1.23.5
---------------------------
**Conversations**
- Expose ConversationWithParticipants resource that allows creating a conversation with participants


[2024-10-17] Version 1.23.4
---------------------------
**Api**
- Add response key `country` to fetch AvailablePhoneNumber resource by specific country.

**Messaging**
- Make library and doc public for requestManagedCert Endpoint


[2024-10-03] Version 1.23.3
---------------------------
**Messaging**
- Add A2P external campaign CnpMigration flag

**Numbers**
- Add address sid to portability API

**Verify**
- Add `SnaClientToken` optional parameter on Verification check.
- Add `EnableSnaClientToken` optional parameter for Verification creation.


[2024-09-25] Version 1.23.2
---------------------------
**Accounts**
- Update docs and mounts.
- Change library visibility to public
- Enable consent and contact bulk upsert APIs in prod.

**Serverless**
- Add is_plugin parameter in deployments api to check if it is plugins deployment


[2024-09-18] Version 1.23.1
---------------------------
**Library - Fix**
- [PR #256](https://github.com/twilio/twilio-go/pull/256): reverting go imports to previous version. Thanks to [@AsabuHere](https://github.com/AsabuHere)!

**Intelligence**
- Remove public from operator_type
- Update operator_type to include general-availablity and deprecated

**Numbers**
- Remove beta flag for bundle clone API


[2024-09-05] Version 1.23.0
---------------------------
**Iam**
- updated library_visibility public for new public apikeys

**Numbers**
- Add new field in Error Codes for Regulatory Compliance.
- Change typing of Port In Request date_created field to date_time instead of date **(breaking change)**


[2024-08-26] Version 1.22.4
---------------------------
**Api**
- Update documentation of `error_code` and `error_message` on the Message resource.
- Remove generic parameters from `transcription` resource
- Added public documentation for Payload Data retrieval API

**Flex**
- Adding update Flex User api

**Insights**
- Added 'branded', 'business_profile' and 'voice_integrity' fields in List Call Summary

**Intelligence**
- Add `words` array information to the Sentences v2 entity.
- Add `X-Rate-Limit-Limit`, `X-Rate-Limit-Remaining`, and `X-Rate-Limit-Config` headers for Operator Results.
- Change the path parameter when fetching an `/OperatorType/{}` from `sid<EY>` to `string` to support searching by SID or by name
- Add `X-Rate-Limit-Limit`, `X-Rate-Limit-Remaining`, and `X-Rate-Limit-Config` headers for Transcript and Service endpoints.

**Messaging**
- Adds two new channel senders api to add/remove channel senders to/from a messaging service
- Extend ERC api to accept an optional attribute in request body to indicate CNP migration for an ERC

**Numbers**
- Modify visibility to public in bundle clone API
- Add `port_date` field to Port In Request and Port In Phone Numbers Fetch APIs
- Change properties docs for port in phone numbers api
- Add is_test body param to the Bundle Create API
- Change properties docs for port in api

**Trusthub**
- Add new field in themeSetId in compliance_inquiry.

**Verify**
- Update `custom_code_enabled` description on verification docs


[2024-07-02] Version 1.22.3
---------------------------
**Intelligence**
- Deprecate account flag api.twilio-intelligence.v2


[2024-06-27] Version 1.22.2
---------------------------
**Library - Chore**
- [PR #253](https://github.com/twilio/twilio-go/pull/253): updated changelog. Thanks to [@tiwarishubham635](https://github.com/tiwarishubham635)!
- [PR #252](https://github.com/twilio/twilio-go/pull/252): retract v1.22.0 due to known bug. Thanks to [@tiwarishubham635](https://github.com/tiwarishubham635)!
- [PR #249](https://github.com/twilio/twilio-go/pull/249): remove duplicate setting of header params. Thanks to [@tiwarishubham635](https://github.com/tiwarishubham635)!

**Api**
- Add `transcription` resource
- Add beta feature request managed cert

**Flex**
- Changed mount name for flex_team v2 api

**Intelligence**
- Add `X-Rate-Limit-Limit`, `X-Rate-Limit-Remaining`, and `X-Rate-Limit-Config` as Response Headers to Operator resources

**Numbers**
- Added include_constraints query parameter to the Regulations API

**Twiml**
- Add support for `<Transcription>` noun


[2024-06-25] Version 1.22.1
---------------------------
**Library - Chore**
- [PR #252](https://github.com/twilio/twilio-go/pull/252): retract v1.22.0 due to known bug. Thanks to [@tiwarishubham635](https://github.com/tiwarishubham635)!

[2024-06-18] Version 1.22.0
---------------------------
**Events**
- Add `status` and `documentation_url` to Event Types

**Lookups**
- Removed unused `fraud` lookups in V1 only to facilitate rest proxy migration

**Numbers**
- Add date_created field to the Get Port In Request API
- Rename the `status_last_time_updated_timestamp` field to `last_updated` in the Get Port In Phone Number API **(breaking change)**
- Add Rejection reason and rejection reason code to the Get Port In Phone Number API
- Remove the carrier information from the Portability API

**Proxy**
- Change property `type` from enum to ienum

**Trusthub**
- Add skipMessagingUseCase field in compliance_tollfree_inquiry.


[2024-06-06] Version 1.21.1
---------------------------
**Api**
- Mark MaxPrice as obsolete

**Lookups**
- Update examples for `phone_number_quality_score`

**Messaging**
- List tollfree verifications on parent account and all sub-accounts


[2024-05-24] Version 1.21.0
---------------------------
**Library - Chore**
- [PR #245](https://github.com/twilio/twilio-go/pull/245): added put method support. Thanks to [@sbansla](https://github.com/sbansla)!

**Library - Fix**
- [PR #246](https://github.com/twilio/twilio-go/pull/246): added body param in mock_client. Thanks to [@tiwarishubham635](https://github.com/tiwarishubham635)!

**Api**
- Add ie1 as supported region for UserDefinedMessage and UserDefinedMessageSubscription.

**Flex**
- Adding validated field to `plugin_versions`
- Corrected the data type for `runtime_domain`, `call_recording_webhook_url`, `crm_callback_url`, `crm_fallback_url`, `flex_url` in Flex Configuration
- Making `routing` optional in Create Interactions endpoint

**Intelligence**
- Expose operator authoring apis to public visibility
- Deleted `language_code` parameter from updating service in v2 **(breaking change)**
- Add read_only_attached_operator_sids to v2 services

**Numbers**
- Add API endpoint for GET Porting Webhook Configurations By Account SID
- Remove bulk portability api under version `/v1`. **(breaking change)**
- Removed porting_port_in_fetch.json files and move the content into porting_port_in.json files
- Add API endpoint to deleting Webhook Configurations
- Add Get Phone Number by Port in request SID and Phone Number SID api
- Add Create Porting webhook configuration API
- Added bundle_sid and losing_carrier_information fields to Create PortInRequest api to support Japan porting

**Taskrouter**
- Add back `routing_target` property to tasks
- Add back `ignore_capacity` property to tasks
- Removing `routing_target` property to tasks due to revert
- Removing `ignore_capacity` property to tasks due to revert
- Add `routing_target` property to tasks
- Add `ignore_capacity` property to tasks

**Trusthub**
- Add new field errors to bundle as part of public API response in customer_profile.json and trust_product.json **(breaking change)**
- Add themeSetId field in compliance_tollfree_inquiry.

**Verify**
- Update `friendly_name` description on service docs


[2024-04-18] Version 1.20.1
---------------------------
**Flex**
- Add header `ui_version` to `web_channels` API

**Messaging**
- Redeploy after failed pipeline

**Numbers**
- Add Delete Port In request phone number api and Add Delete Port In request api


[2024-04-04] Version 1.20.0
---------------------------
**Library - Feature**
- [PR #239](https://github.com/twilio/twilio-go/pull/239): added support for application/json content type in request body. Thanks to [@tiwarishubham635](https://github.com/tiwarishubham635)!

**Api**
- Correct conference filtering by date_created and date_updated documentation, clarifying that times are UTC.

**Flex**
- Remove optional parameter from `plugins` and it to `plugin_versions`

**Lookups**
- Add new `pre_fill` package to the lookup response

**Messaging**
- Cleanup api.messaging.next-gen from Messaging Services endpoints
- Readd Sending-Window after fixing test failure

**Verify**
- Add `whatsapp.msg_service_sid` and `whatsapp.from` parameters to create, update, get and list of services endpoints

**Voice**
- Correct conference filtering by date_created and date_updated documentation, clarifying that times are UTC.

**Twiml**
- Add new `token_type` value `payment-method` for `Pay` verb


[2024-04-01] Version 1.19.1
---------------------------
**Library - Chore**
- [PR #238](https://github.com/twilio/twilio-go/pull/238): Merge '2.0.0-rc' to 'main'. Thanks to [@tiwarishubham635](https://github.com/tiwarishubham635)!
- [PR #241](https://github.com/twilio/twilio-go/pull/241): Revert "feat!: Merge '2.0.0-rc' to main". Thanks to [@tiwarishubham635](https://github.com/tiwarishubham635)!

**Api**
- Add property `queue_time` to conference participant resource
- Update RiskCheck documentation
- Correct call filtering by start and end time documentation, clarifying that times are UTC.
- Correct precedence documentation for application_sid vs status_callback in message creation
- Mark MaxPrice as deprecated

**Flex**
- Adding optional parameter to `plugins`
- Making `plugins` visibility to public

**Media**
- Remove API: MediaProcessor

**Messaging**
- Remove Sending-Window due to test failure
- Add Sending-Window as a response property to Messaging Services, gated by a beta feature flag
- Add new `errors` attribute to the Brand Registration resource.
- Mark `brand_feedback` attribute as deprecated.
- Mark `failure_reason` attribute as deprecated.
- The new `errors` attribute is expected to provide additional information about Brand registration failures and feedback (if any has been provided by The Campaign Registry). Consumers should use this attribute instead of `brand_feedback` and `failure_reason`.

**Numbers**
- Correct valid_until_date field to be visible in Bundles resource
- Adding port_in_status field to the Port In resource and phone_number_status and sid fields to the Port In Phone Number resource
- Correcting mount_name for porting port in fetch API

**Oauth**
- Modified token endpoint response
- Added refresh_token and scope as optional parameter to token endpoint
- Add new APIs for vendor authorize and token endpoints

**Trusthub**
- Add update inquiry endpoint in compliance_registration.
- Add new field in themeSetId in compliance_registration.
- Add new field in statusCallbackUrl in compliance_registration.
- Add new field in isvRegisteringForSelfOrTenant in compliance_registration.

**Voice**
- Correct call filtering by start and end time documentation, clarifying that times are UTC.

**Twiml**
- Add support for new Google voices (Q1 2024) for `Say` verb - gu-IN voices
- Add support for new Amazon Polly and Google voices (Q1 2024) for `Say` verb - Niamh (en-IE) and Sofie (da-DK) voices
- Expanded description of Action parameter for Message verb


[2024-02-27] Version 1.19.0
---------------------------
**Library - Chore**
- [PR #230](https://github.com/twilio/twilio-go/pull/230): cluster tests enabled. Thanks to [@sbansla](https://github.com/sbansla)!

**Api**
- remove feedback and feedback summary from call resource

**Flex**
- Adding `routing_properties` to Interactions Channels Participant

**Lookups**
- Add new `line_status` package to the lookup response
- Remove `live_activity` package from the lookup response **(breaking change)**

**Messaging**
- Add tollfree multiple rejection reasons response array

**Trusthub**
- Add ENUM for businessRegistrationAuthority in compliance_registration. **(breaking change)**
- Add new field in isIsvEmbed in compliance_registration.
- Add additional optional fields in compliance_registration for Individual business type.

**Twiml**
- Add support for new Amazon Polly and Google voices (Q1 2024) for `Say` verb


[2024-02-09] Version 1.18.0
---------------------------
**Library - Fix**
- [PR #228](https://github.com/twilio/twilio-go/pull/228): added validation check for user credentials. Thanks to [@tiwarishubham635](https://github.com/tiwarishubham635)!

**Api**
- Updated service base url for connect apps and authorized connect apps APIs **(breaking change)**
- Update documentation to reflect RiskCheck GA
- Added optional parameter `CallToken` for create participant api

**Events**
- Marked as GA

**Flex**
- Adding `flex_instance_sid` to Flex Configuration
- Adding `provisioning_status` for Email Manager
- Adding `offline_config` to Flex Configuration

**Insights**
- add flag to restrict access to unapid customers
- decommission voice-qualitystats-endpoint role

**Intelligence**
- Add text-generation operator (for example conversation summary) results to existing OperatorResults collection.

**Lookups**
- Remove `carrier` field from `sms_pumping_risk` and leave `carrier_risk_category` **(breaking change)**
- Remove carrier information from call forwarding package **(breaking change)**

**Messaging**
- Add update instance endpoints to us_app_to_person api
- Add tollfree edit_allowed and edit_reason fields
- Update Phone Number, Short Code, Alpha Sender, US A2P and Channel Sender documentation
- Add DELETE support to Tollfree Verification resource

**Numbers**
- Add Get Port In request api

**Push**
- Migrated to new Push API V4 with Resilient Notification Delivery.

**Serverless**
- Add node18 as a valid Build runtime

**Taskrouter**
- Add `jitter_buffer_size` param in update reservation
- Add container attribute to task_queue_bulk_real_time_statistics endpoint
- Remove beta_feature check on task_queue_bulk_real_time_statistics endpoint

**Trusthub**
- Add optional field NotificationEmail to the POST /v1/ComplianceInquiries/Customers/Initialize API
- Add additional optional fields in compliance_tollfree_inquiry.json
- Rename did to tollfree_phone_number in compliance_tollfree_inquiry.json
- Add new optional field notification_email to compliance_tollfree_inquiry.json

**Verify**
- `Tags` property added again to Public Docs **(breaking change)**
- Remove `Tags` from Public Docs **(breaking change)**
- Add `VerifyEventSubscriptionEnabled` parameter to service create and update endpoints.
- Add `Tags` optional parameter on Verification creation.
- Update Verify TOTP maturity to GA.


[2024-01-25] Version 1.17.0
---------------------------
**Oauth**
- updated openid discovery endpoint uri **(breaking change)**
- Added device code authorization endpoint
- added oauth JWKS endpoint
- Get userinfo resource
- OpenID discovery resource
- Add new API for token endpoint


[2024-01-14] Version 1.16.1
---------------------------
**Library - Chore**
- [PR #218](https://github.com/twilio/twilio-go/pull/218): added versions file. Thanks to [@sbansla](https://github.com/sbansla)!

**Push**
- Migrated to new Push API V4 with Resilient Notification Delivery.


[2023-12-14] Version 1.16.0
---------------------------
**Api**
- Updated service base url for connect apps and authorized connect apps APIs **(breaking change)**

**Events**
- Marked as GA

**Insights**
- decommission voice-qualitystats-endpoint role

**Numbers**
- Add Get Port In request api

**Taskrouter**
- Add `jitter_buffer_size` param in update reservation

**Trusthub**
- Add additional optional fields in compliance_tollfree_inquiry.json

**Verify**
- Remove `Tags` from Public Docs **(breaking change)**


[2023-12-01] Version 1.15.3
---------------------------
**Verify**
- Add `VerifyEventSubscriptionEnabled` parameter to service create and update endpoints.


[2023-11-17] Version 1.15.2
---------------------------
**Api**
- Update documentation to reflect RiskCheck GA

**Messaging**
- Add tollfree edit_allowed and edit_reason fields
- Update Phone Number, Short Code, Alpha Sender, US A2P and Channel Sender documentation

**Taskrouter**
- Add container attribute to task_queue_bulk_real_time_statistics endpoint

**Trusthub**
- Rename did to tollfree_phone_number in compliance_tollfree_inquiry.json
- Add new optional field notification_email to compliance_tollfree_inquiry.json

**Verify**
- Add `Tags` optional parameter on Verification creation.


[2023-11-06] Version 1.15.1
---------------------------
**Flex**
- Adding `provisioning_status` for Email Manager

**Intelligence**
- Add text-generation operator (for example conversation summary) results to existing OperatorResults collection.

**Messaging**
- Add DELETE support to Tollfree Verification resource

**Serverless**
- Add node18 as a valid Build runtime

**Verify**
- Update Verify TOTP maturity to GA.


[2023-10-19] Version 1.15.0
---------------------------
**Accounts**
- Updated Safelist metadata to correct the docs.
- Add Global SafeList API changes

**Api**
- Added optional parameter `CallToken` for create participant api

**Flex**
- Adding `offline_config` to Flex Configuration

**Intelligence**
- Deleted `redacted` parameter from fetching transcript in v2 **(breaking change)**

**Lookups**
- Add new `phone_number_quality_score` package to the lookup response
- Remove `disposable_phone_number_risk` package **(breaking change)**

**Messaging**
- Update US App To Person documentation with current `message_samples` requirements

**Taskrouter**
- Remove beta_feature check on task_queue_bulk_real_time_statistics endpoint
- Add `virtual_start_time` property to tasks
- Updating `task_queue_data` format from `map` to `array` in the response of bulk get endpoint of TaskQueue Real Time Statistics API **(breaking change)**


[2023-10-05] Version 1.14.1
---------------------------
**Library - Chore**
- [PR #211](https://github.com/twilio/twilio-go/pull/211): twilio help changes. Thanks to [@kridai](https://github.com/kridai)!

**Lookups**
- Add test api support for Lookup v2


[2023-09-21] Version 1.14.0
---------------------------
**Conversations**
- Enable conversation email bindings, email address configurations and email message subjects

**Flex**
- Adding `console_errors_included` to Flex Configuration field `debugger_integrations`
- Introducing new channel status as `inactive` in modify channel endpoint for leave functionality **(breaking change)**
- Adding `citrix_voice_vdi` to Flex Configuration

**Taskrouter**
- Add Update Queues, Workers, Workflow Real Time Statistics API to flex-rt-data-api-v2 endpoint
- Add Update Workspace Real Time Statistics API to flex-rt-data-api-v2 endpoint


[2023-09-07] Version 1.13.0
---------------------------
**Api**
- Make message tagging parameters public **(breaking change)**

**Flex**
- Adding `agent_conv_end_methods` to Flex Configuration

**Messaging**
- Mark Mesasging Services fallback_to_long_code feature obsolete

**Numbers**
- Add Create Port In request api
- Renaming sid for bulk_hosting_sid and remove account_sid response field in numbers/v2/BulkHostedNumberOrders **(breaking change)**

**Pricing**
- gate resources behind a beta_feature


[2023-08-24] Version 1.12.0
---------------------------
**Api**
- Add new property `RiskCheck` for SMS pumping protection feature only (public beta to be available soon): Include this parameter with a value of `disable` to skip any kind of risk check on the respective message request

**Flex**
- Changing `sid<UO>` path param to `sid<UT>` in interaction channel participant update endpoint **(breaking change)**

**Messaging**
- Add Channel Sender api
- Fixing country code docs and removing Zipwhip references

**Numbers**
- Request status changed in numbers/v2/BulkHostedNumberOrders **(breaking change)**
- Add bulk hosting orders API under version `/v2


[2023-08-10] Version 1.11.0
---------------------------
**Insights**
- Normalize annotations parameters in list summary api to be prefixed

**Numbers**
- Change Bulk_hosted_sid from BHR to BH prefix in HNO and dependent under version `/v2` API's. **(breaking change)**
- Added parameter target_account_sid to portability and account_sid to response body

**Verify**
- Remove beta feature flag to list attempts API.
- Remove beta feature flag to verifications summary attempts API.


[2023-07-27] Version 1.10.1
---------------------------
**Api**
- Added `voice-intelligence`, `voice-intelligence-transcription` and `voice-intelligence-operators` to `usage_record` API.
- Added `tts-google` to `usage_record` API.

**Lookups**
- Add new `disposable_phone_number_risk` package to the lookup response

**Verify**
- Documentation of list attempts API was improved by correcting `date_created_after` and `date_created_before` expected date format.
- Documentation was improved by correcting `date_created_after` and `date_created_before` expected date format parameter on attempts summary API.
- Documentation was improved by adding `WHATSAPP` as optional valid parameter on attempts summary API.

**Twiml**
- Added support for he-il inside of ssm_lang.json that was missing
- Added support for he-il language in say.json that was missing
- Add `statusCallback` and `statusCallbackMethod` attributes to `<Siprec>`.


[2023-07-13] Version 1.10.0
---------------------------
**Flex**
- Adding `interaction_context_sid` as optional parameter in Interactions API

**Messaging**
- Making visiblity public for tollfree_verification API

**Numbers**
- Remove Sms capability property from HNO creation under version `/v2` of HNO API. **(breaking change)**
- Update required properties in LOA creation under version `/v2` of Authorization document API. **(breaking change)**

**Taskrouter**
- Add api to fetch task queue statistics for multiple TaskQueues

**Verify**
- Add `RiskCheck` optional parameter on Verification creation.

**Twiml**
- Add Google Voices and languages


[2023-06-28] Version 1.9.0
--------------------------
**Lookups**
- Add `reassigned_number` package to the lookup response

**Numbers**
- Add hosted_number_order under version `/v2`.
- Update properties in Porting and Bulk Porting APIs. **(breaking change)**
- Added bulk Portability API under version `/v1`.
- Added Portability API under version `/v1`.


[2023-06-15] Version 1.8.0
--------------------------
**Api**
- Added `content_sid` as conditional parameter
- Removed `content_sid` as optional field **(breaking change)**

**Insights**
- Added `annotation` to list summary output


[2023-06-01] Version 1.7.2
--------------------------
**Api**
- Add `Trim` to create Conference Participant API

**Intelligence**
- First public beta release for Voice Intelligence APIs with client libraries

**Messaging**
- Add new `errors` attribute to us_app_to_person resource. This attribute will provide additional information about campaign registration errors.


[2023-05-18] Version 1.7.1
--------------------------
**Conversations**
- Added  `AddressCountry` parameter to Address Configuration endpoint, to support regional short code addresses
- Added query parameters `start_date`, `end_date` and `state` in list Conversations resource for filtering

**Insights**
- Added annotations parameters to list summary api

**Messaging**
- Add GET domainByMessagingService endpoint to linkShortening service
- Add `disable_https` to link shortening domain_config properties

**Numbers**
- Add bulk_eligibility api under version `/v1`.


[2023-05-04] Version 1.7.0
--------------------------
**Conversations**
- Remove `start_date`, `end_date` and `state` query parameters from list operation on Conversations resource **(breaking change)**

**Twiml**
- Add support for new Amazon Polly voices (Q1 2023) for `Say` verb


[2023-04-19] Version 1.6.0
--------------------------
**Library - Docs**
- [PR #204](https://github.com/twilio/twilio-go/pull/204): consolidate. Thanks to [@stern-shawn](https://github.com/stern-shawn)!

**Messaging**
- Remove `messaging_service_sids` and `messaging_service_sid_action` from domain config endpoint **(breaking change)**
- Add error_code and rejection_reason properties to tollfree verification API response

**Numbers**
- Added the new Eligibility API under version `/v1`.


[2023-04-05] Version 1.5.0
--------------------------
**Conversations**
- Expose query parameters `start_date`, `end_date` and `state` in list operation on Conversations resource for sorting and filtering

**Insights**
- Added answered by filter in Call Summaries

**Lookups**
- Remove `disposable_phone_number_risk` package **(breaking change)**

**Messaging**
- Add support for `SOLE_PROPRIETOR` brand type and `SOLE_PROPRIETOR` campaign use case.
- New Sole Proprietor Brands should be created with `SOLE_PROPRIETOR` brand type. Brand registration requests with `STARTER` brand type will be rejected.
- New Sole Proprietor Campaigns should be created with `SOLE_PROPRIETOR` campaign use case. Campaign registration requests with `STARTER` campaign use case will be rejected.
- Add Brand Registrations OTP API


[2023-03-22] Version 1.4.0
--------------------------
**Api**
- Revert Corrected the data type for `friendly_name` in Available Phone Number Local, Mobile and TollFree resources
- Corrected the data type for `friendly_name` in Available Phone Number Local, Mobile and TollFree resources **(breaking change)**

**Messaging**
- Add `linkshortening_messaging_service` resource
- Add new endpoint for GetDomainConfigByMessagingServiceSid
- Remove `validated` parameter and add `cert_in_validation` parameter to Link Shortening API **(breaking change)**


[2023-03-09] Version 1.3.5
--------------------------
**Library - Chore**
- [PR #203](https://github.com/twilio/twilio-go/pull/203): drop generated ignore files. Thanks to [@childish-sambino](https://github.com/childish-sambino)!

**Api**
- Add new categories for whatsapp template

**Lookups**
- Remove `validation_results` from the `default_output_properties`

**Supersim**
- Add ESimProfile's `matching_id` and `activation_code` parameters to libraries


[2023-02-22] Version 1.3.4
--------------------------
**Api**
- Remove `scheduled_for` property from message resource
- Add `scheduled_for` property to message resource


[2023-02-08] Version 1.3.3
--------------------------
**Lookups**
- Add `disposable_phone_number_risk` package to the lookup response
- Add `sms_pumping_risk` package to the lookup response


[2023-01-25] Version 1.3.2
--------------------------
**Library - Docs**
- [PR #202](https://github.com/twilio/twilio-go/pull/202): use long property descriptions if available. Thanks to [@childish-sambino](https://github.com/childish-sambino)!

**Library - Fix**
- [PR #199](https://github.com/twilio/twilio-go/pull/199): Nullable Page URLs. Thanks to [@claudiachua](https://github.com/claudiachua)!

**Api**
- Add `public_application_connect_enabled` param to Application resource

**Messaging**
- Add new tollfree verification API property (ExternalReferenceId)]

**Verify**
- Add `device_ip` parameter and channel `auto` for sna/sms orchestration

**Twiml**
- Add support for `<Application>` noun and `<ApplicationSid>` noun, nested `<Parameter>` to `<Hangup>` and `<Leave>` verb


[2023-01-11] Version 1.3.1
--------------------------
**Conversations**
- Add support for creating Multi-Channel Rich Content Messages

**Lookups**
- Changed the no data message for match postal code from `no_data` to `data_not_available` in identity match package

**Messaging**
- Add update/edit tollfree verification API


[2022-12-14] Version 1.3.0
--------------------------
**Api**
- Add `street_secondary` param to address create and update
- Make `method` optional for user defined message subscription **(breaking change)**

**Flex**
- Flex Conversations is now Generally Available
- Adding the ie1 mapping for authorization api, updating service base uri and base url response attribute **(breaking change)**
- Change web channels to GA and library visibility to public
- Changing the uri for authorization api from using Accounts to Insights **(breaking change)**

**Media**
- Gate Twilio Live endpoints behind beta_feature for EOS

**Messaging**
- Mark `MessageFlow` as a required field for Campaign Creation **(breaking change)**

**Oauth**
- updated openid discovery endpoint uri **(breaking change)**
- Added device code authorization endpoint

**Supersim**
- Allow filtering the SettingsUpdates resource by `status`

**Twiml**
- Add new Polly Neural voices
- Add tr-TR, ar-AE, yue-CN, fi-FI languages to SSML `<lang>` element.
- Add x-amazon-jyutping, x-amazon-pinyin, x-amazon-pron-kana, x-amazon-yomigana alphabets to SSML `<phoneme>` element.
- Rename `character` value for SSML `<say-as>` `interpret-as` attribute to `characters`. **(breaking change)**
- Rename `role` attribute to `format` in SSML `<say-as>` element. **(breaking change)**


[2022-11-30] Version 1.2.2
--------------------------
**Flex**
- Adding new `assessments` api in version `v1`

**Lookups**
- Add `identity_match` package to the lookup response

**Messaging**
- Added `validated` parameter to Link Shortening API

**Serverless**
- Add node16 as a valid Build runtime
- Add ie1 and au1 as supported regions for all endpoints.


[2022-11-16] Version 1.2.1
--------------------------
**Library - Chore**
- [PR #198](https://github.com/twilio/twilio-go/pull/198): upgrade GitHub Actions dependencies. Thanks to [@childish-sambino](https://github.com/childish-sambino)!

**Api**
- Set the Content resource to have public visibility as Preview

**Flex**
- Adding new parameter `base_url` to 'gooddata' response in version `v1`

**Insights**
- Added `answered_by` field in List Call Summary
- Added `answered_by` field in call summary


[2022-11-10] Version 1.2.0
--------------------------
**Library - Feature**
- [PR #197](https://github.com/twilio/twilio-go/pull/197): add context.Context support. Thanks to [@natebrennand](https://github.com/natebrennand)!
- [PR #196](https://github.com/twilio/twilio-go/pull/196): introduce base client that utilizes context. Thanks to [@natebrennand](https://github.com/natebrennand)!

**Flex**
- Adding two new authorization API 'user_roles' and 'gooddata' in version `v1`

**Messaging**
- Add new Campaign properties (MessageFlow, OptInMessage, OptInKeywords, OptOutMessage, OptOutKeywords, HelpMessage, HelpKeywords)


[2022-10-31] Version 1.1.1
--------------------------
**Library - Miscellaneous**
- [PR #195](https://github.com/twilio/twilio-go/pull/195): move webhook cluster test. Thanks to [@claudiachua](https://github.com/claudiachua)!

**Api**
- Added `contentSid` and `contentVariables` to Message resource with public visibility as Beta
- Add `UserDefinedMessageSubscription` and `UserDefinedMessage` resource

**Proxy**
- Remove FailOnParticipantConflict param from Proxy Session create and update and Proxy Participant create

**Supersim**
- Update SettingsUpdates resource to remove PackageSid

**Taskrouter**
- Add `Ordering` query parameter to Workers and TaskQueues for sorting by
- Add `worker_sid` query param for list reservations endpoint


[2022-10-19] Version 1.1.0
--------------------------
**Library - Docs**
- [PR #192](https://github.com/twilio/twilio-go/pull/192): Update readme to remove pilot warning. Thanks to [@JenniferMah](https://github.com/JenniferMah)!

**Api**
- Make link shortening parameters public **(breaking change)**

**Oauth**
- added oauth JWKS endpoint
- Get userinfo resource
- OpenID discovery resource
- Add new API for token endpoint

**Supersim**
- Add SettingsUpdates resource

**Verify**
- Update Verify Push endpoints to `ga` maturity
- Verify BYOT add Channels property to the Get Templates response


[2022-10-05] Version 1.0.0
--------------------------
**Note:** This release contains breaking changes, check our [upgrade guide](./UPGRADE.md#2022-10-05-026x-to-1xx) for detailed migration notes.

**Library - Feature**
- [PR #191](https://github.com/twilio/twilio-go/pull/191): Merge 1.0.0 RC branch to main. Thanks to [@rakatyal](https://github.com/rakatyal)! **(breaking change)**
- [PR #165](https://github.com/twilio/twilio-go/pull/165): Add support for x-www-form-urlencoded requests to rv.ValidateBody. Thanks to [@heyztb](https://github.com/heyztb)!

**Library - Test**
- [PR #181](https://github.com/twilio/twilio-go/pull/181): add test-docker rule. Thanks to [@beebzz](https://github.com/beebzz)!
- [PR #172](https://github.com/twilio/twilio-go/pull/172): Adding misc as PR type. Thanks to [@rakatyal](https://github.com/rakatyal)!

**Library - Fix**
- [PR #174](https://github.com/twilio/twilio-go/pull/174): Revert "feat: Add support for x-www-form-urlencoded requests to rv.ValidateBody". Thanks to [@claudiachua](https://github.com/claudiachua)!

**Library - Chore**
- [PR #168](https://github.com/twilio/twilio-go/pull/168): use Docker 'rc' tag for release candidate images. Thanks to [@childish-sambino](https://github.com/childish-sambino)!

**Api**
- Added `virtual-agent` to `usage_record` API.
- Add AMD attributes to participant create request
- Remove `beta feature` from scheduling params and remove optimize parameters. **(breaking change)**
- Added `amazon-polly` to `usage_record` API.

**Conversations**
- Allowed to use `identity` as part of Participant's resource **(breaking change)**

**Flex**
- Removed redundant `close` status from Flex Interactions flow **(breaking change)**
- Adding `debugger_integration` and `flex_ui_status_report` to Flex Configuration
- Add `status`, `error_code`, and `error_message` fields to Interaction `Channel`
- Adding `messenger` and `gbm` as supported channels for Interactions API

**Insights**
- Added `annotation` field in call summary
- Added new endpoint to fetch/create/update Call Annotations

**Lookups**
- Remove `enhanced_line_type` from the lookup response **(breaking change)**
- Adding support for Lookup V2 API

**Messaging**
- Add create, list and get tollfree verification API
- Update alpha_sender docs with new valid characters

**Routes**
- Remove Duplicate Create Method - Update Method will work even if Inbound Processing Region is currently empty/404. **(breaking change)**
- Inbound Proccessing Region API - Public GA

**Studio**
- Corrected PII labels to be 30 days and added context to be PII

**Supersim**
- Allow updating `DataLimit` on a Fleet
- Add support for `sim_ip_addresses` resource to helper libraries

**Verify**
- Verify SafeList API endpoints added.
- Reorder Verification Check parameters so `code` stays as the first parameter **(breaking change)**
- Rollback List Attempts API V2 back to pilot stage.
- Changed summary param `service_sid` to `verify_service_sid` to be consistent with list attempts API **(breaking change)**
- Make `code` optional on Verification check to support `sna` attempts.
- Remove `api.verify.totp` beta flag and set maturity to `beta` for Verify TOTP properties and parameters. **(breaking change)**
- Changed summary param `verify_service_sid` to `service_sid` to be consistent with list attempts API **(breaking change)**

**Video**
- Add `Anonymize` API


[2022-05-18] Version 0.26.0
---------------------------
**Note:** This release contains breaking changes, check our [upgrade guide](./UPGRADE.md#2022-05-18-025x-to-026x) for detailed migration notes.

**Library - Chore**
- [PR #164](https://github.com/twilio/twilio-go/pull/164): rename ApiV2010 to Api. Thanks to [@JenniferMah](https://github.com/JenniferMah)! **(breaking change)**

**Api**
- Add property `media_url` to the recording resources

**Verify**
- Include `silent` as a channel type in the verifications API.


[2022-05-04] Version 0.25.0
---------------------------
**Library - Feature**
- [PR #162](https://github.com/twilio/twilio-go/pull/162): twilio-go stream functions also return error channel. Thanks to [@childish-sambino](https://github.com/childish-sambino)!
- [PR #158](https://github.com/twilio/twilio-go/pull/158): add unmarshaling helper for float32. Thanks to [@childish-sambino](https://github.com/childish-sambino)!

**Library - Chore**
- [PR #159](https://github.com/twilio/twilio-go/pull/159): [DI-1566] modify ua string. Thanks to [@claudiachua](https://github.com/claudiachua)!

**Conversations**
- Expose query parameter `type` in list operation on Address Configurations resource

**Supersim**
- Add `data_total_billed` and `billed_units` fields to Super SIM UsageRecords API response.
- Change ESimProfiles `Eid` parameter to optional to enable Activation Code download method support **(breaking change)**

**Verify**
- Deprecate `push.include_date` parameter in create and update service.


[2022-04-20] Version 0.24.1
---------------------------
**Library - Test**
- [PR #156](https://github.com/twilio/twilio-go/pull/156): fix type on broken cluster test. Thanks to [@childish-sambino](https://github.com/childish-sambino)!

**Library - Fix**
- [PR #155](https://github.com/twilio/twilio-go/pull/155): switch api-def object types to open-api any types. Thanks to [@childish-sambino](https://github.com/childish-sambino)!
- [PR #154](https://github.com/twilio/twilio-go/pull/154): support operations with no 2XX responses. Thanks to [@childish-sambino](https://github.com/childish-sambino)!


[2022-04-06] Version 0.24.0
---------------------------
**Library - Fix**
- [PR #153](https://github.com/twilio/twilio-go/pull/153): use go install instead of go get. Thanks to [@beebzz](https://github.com/beebzz)!

**Library - Feature**
- [PR #152](https://github.com/twilio/twilio-go/pull/152): update cluster tests authentication. Thanks to [@JenniferMah](https://github.com/JenniferMah)!
- [PR #151](https://github.com/twilio/twilio-go/pull/151): add support for Go 1.18. Thanks to [@beebzz](https://github.com/beebzz)!

**Api**
- Updated `provider_sid` visibility to private

**Verify**
- Verify List Attempts API summary endpoint added.
- Update PII documentation for `AccessTokens` `factor_friendly_name` property.

**Voice**
- make annotation parameter from /Calls API private


[2022-03-23] Version 0.23.0
---------------------------
**Library - Docs**
- [PR #150](https://github.com/twilio/twilio-go/pull/150): Renaming RestClientParams to ClientParams and updating docs examples. Thanks to [@rakatyal](https://github.com/rakatyal)!
- [PR #147](https://github.com/twilio/twilio-go/pull/147): fix the 'List*' operation return type documentation. Thanks to [@childish-sambino](https://github.com/childish-sambino)!

**Library - Fix**
- [PR #143](https://github.com/twilio/twilio-go/pull/143): handle buildUrl errors gracefully. Thanks to [@kpritam](https://github.com/kpritam)!
- [PR #148](https://github.com/twilio/twilio-go/pull/148): refactor limit enforcement and fetching next page. Thanks to [@childish-sambino](https://github.com/childish-sambino)!

**Api**
- Change `stream` url parameter to non optional
- Add `verify-totp` and `verify-whatsapp-conversations-business-initiated` categories to `usage_record` API

**Chat**
- Added v3 Channel update endpoint to support Public to Private channel migration

**Flex**
- Private Beta release of the Interactions API to support the upcoming release of Flex Conversations at the end of Q1 2022.
- Adding `channel_configs` object to Flex Configuration

**Media**
- Add max_duration param to PlayerStreamer

**Supersim**
- Remove Commands resource, use SmsCommands resource instead **(breaking change)**

**Taskrouter**
- Add limits to `split_by_wait_time` for Cumulative Statistics Endpoint

**Video**
- Change recording `status_callback_method` type from `enum` to `http_method` **(breaking change)**
- Add `status_callback` and `status_callback_method` to composition
- Add `status_callback` and `status_callback_method` to recording


[2022-03-09] Version 0.22.2
---------------------------
**Library - Chore**
- [PR #142](https://github.com/twilio/twilio-go/pull/142): push Datadog Release Metric upon deploy success. Thanks to [@eshanholtz](https://github.com/eshanholtz)!

**Api**
- Add optional boolean include_soft_deleted parameter to retrieve soft deleted recordings

**Chat**
- Add `X-Twilio-Wehook-Enabled` header to `delete` method in UserChannel resource

**Numbers**
- Expose `failure_reason` in the Supporting Documents resources

**Verify**
- Add optional `metadata` parameter to "verify challenge" endpoint, so the SDK/App can attach relevant information from the device when responding to challenges.
- remove beta feature flag to list atempt api operations.
- Add `ttl` and `date_created` properties to `AccessTokens`.


[2022-02-23] Version 0.22.1
---------------------------
**Api**
- Add `uri` to `stream` resource
- Add A2P Registration Fee category (`a2p-registration-fee`) to usage records

**Verify**
- Remove outdated documentation commentary to contact sales. Product is already in public beta.


[2022-02-17] Version 0.22.0
---------------------------
**Api**
- Detected a bug and removed optional boolean include_soft_deleted parameter to retrieve soft deleted recordings. **(breaking change)**
- Add optional boolean include_soft_deleted parameter to retrieve soft deleted recordings.

**Numbers**
- Unrevert valid_until and sort filter params added to List Bundles resource
- Revert valid_until and sort filter params added to List Bundles resource
- Update sorting params added to List Bundles resource in the previous release

**Preview**
- Moved `web_channels` from preview to beta under `flex-api` **(breaking change)**

**Taskrouter**
- Add `ETag` as Response Header to List of Task, Reservation & Worker

**Verify**
- Add optional `metadata` to factors.


[2022-02-09] Version 0.21.0
---------------------------
**Library - Chore**
- [PR #138](https://github.com/twilio/twilio-go/pull/138): upgrade supported language versions. Thanks to [@childish-sambino](https://github.com/childish-sambino)!

**Api**
- Add `stream` resource

**Conversations**
- Fixed DELETE request to accept "sid_like" params in Address Configuration resources **(breaking change)**
- Expose Address Configuration resource for `sms` and `whatsapp`

**Fax**
- Removed deprecated Programmable Fax Create and Update methods **(breaking change)**

**Insights**
- Rename `call_state` to `call_status` and remove `whisper` in conference participant summary **(breaking change)**

**Numbers**
- Expose valid_until filters as part of provisionally-approved compliance feature on the List Bundles resource

**Supersim**
- Fix typo in Fleet resource docs
- Updated documentation for the Fleet resource indicating that fields related to commands have been deprecated and to use sms_command fields instead.
- Add support for setting and reading `ip_commands_url` and `ip_commands_method` on Fleets resource for helper libraries
- Changed `sim` property in requests to create an SMS Command made to the /SmsCommands to accept SIM UniqueNames in addition to SIDs

**Verify**
- Update list attempts API to include new filters and response fields.


[2022-01-26] Version 0.20.1
---------------------------
**Insights**
- Added new endpoint to fetch Conference Participant Summary
- Added new endpoint to fetch Conference Summary

**Messaging**
- Add government_entity parameter to brand apis

**Verify**
- Add Access Token fetch endpoint to retrieve a previously created token.
- Add Access Token payload to the Access Token creation endpoint, including a unique Sid, so it's addressable while it's TTL is valid.


[2022-01-12] Version 0.20.0
---------------------------
**Library - Chore**
- [PR #135](https://github.com/twilio/twilio-go/pull/135): add sonarcloud coverage analysis. Thanks to [@shwetha-manvinkurke](https://github.com/shwetha-manvinkurke)!
- [PR #132](https://github.com/twilio/twilio-go/pull/132): remove githook dependency from make install. Thanks to [@JenniferMah](https://github.com/JenniferMah)!

**Library - Feature**
- [PR #134](https://github.com/twilio/twilio-go/pull/134): add GitHub release step during deploy. Thanks to [@childish-sambino](https://github.com/childish-sambino)!

**Api**
- Make fixed time scheduling parameters public **(breaking change)**

**Messaging**
- Add update brand registration API

**Numbers**
- Add API endpoint for List Bundle Copies resource

**Video**
- Enable external storage for all customers


[2021-12-15] Version 0.19.0
---------------------------
**Library - Feature**
- [PR #129](https://github.com/twilio/twilio-go/pull/129): run tests before deploying. Thanks to [@childish-sambino](https://github.com/childish-sambino)!

**Library - Docs**
- [PR #131](https://github.com/twilio/twilio-go/pull/131): fix whitespace issue in handling exceptions example. Thanks to [@EmFord](https://github.com/EmFord)!

**Api**
- Add optional boolean send_as_mms parameter to the create action of Message resource **(breaking change)**
- Change team ownership for `call` delete

**Conversations**
- Change wording for `Service Webhook Configuration` resource fields

**Insights**
- Added new APIs for updating and getting voice insights flags by accountSid.

**Media**
- Add max_duration param to MediaProcessor

**Video**
- Add `EmptyRoomTimeout` and `UnusedRoomTimeout` properties to a room; add corresponding parameters to room creation

**Voice**
- Add endpoint to delete archived Calls


[2021-12-01] Version 0.18.2
---------------------------
**Conversations**
- Add `Service Webhook Configuration` resource

**Flex**
- Adding `flex_insights_drilldown` and `flex_url` objects to Flex Configuration

**Messaging**
- Update us_app_to_person endpoints to remove beta feature flag based access

**Supersim**
- Add IP Commands resource

**Verify**
- Add optional `factor_friendly_name` parameter to the create access token endpoint.

**Video**
- Add maxParticipantDuration param to Rooms


[2021-11-17] Version 0.18.1
---------------------------
**Library - Chore**
- [PR #127](https://github.com/twilio/twilio-go/pull/127): consolidate workflows. Thanks to [@eshanholtz](https://github.com/eshanholtz)!
- [PR #126](https://github.com/twilio/twilio-go/pull/126): add event type cluster test. Thanks to [@JenniferMah](https://github.com/JenniferMah)!

**Library - Fix**
- [PR #124](https://github.com/twilio/twilio-go/pull/124): git log retrieval issues. Thanks to [@shwetha-manvinkurke](https://github.com/shwetha-manvinkurke)!

**Frontline**
- Added `is_available` to User's resource

**Messaging**
- Added GET vetting API

**Verify**
- Add `WHATSAPP` to the attempts API.
- Allow to update `config.notification_platform` from `none` to `apn` or `fcm` and viceversa for Verify Push
- Add `none` as a valid `config.notification_platform` value for Verify Push


[2021-11-03] Version 0.18.0
---------------------------
**Library - Fix**
- [PR #125](https://github.com/twilio/twilio-go/pull/125): remove cluster test. Thanks to [@JenniferMah](https://github.com/JenniferMah)!

**Library - Chore**
- [PR #123](https://github.com/twilio/twilio-go/pull/123): migrate to github actions from travis ci. Thanks to [@shwetha-manvinkurke](https://github.com/shwetha-manvinkurke)!

**Api**
- Updated `media_url` property to be treated as PII

**Messaging**
- Added a new enum for brand registration status named DELETED **(breaking change)**
- Add a new K12_EDUCATION use case in us_app_to_person_usecase api transaction
- Added a new enum for brand registration status named IN_REVIEW

**Serverless**
- Add node14 as a valid Build runtime

**Verify**
- Fix typos in Verify Push Factor documentation for the `config.notification_token` parameter.
- Added `TemplateCustomSubstitutions` on verification creation
- Make `TemplateSid` parameter public for Verification resource and `DefaultTemplateSid` parameter public for Service resource. **(breaking change)**


[2021-10-18] Version 0.17.0
---------------------------
**Library - Feature**
- [PR #122](https://github.com/twilio/twilio-go/pull/122): Add PlaybackGrant. Thanks to [@miguelgrinberg](https://github.com/miguelgrinberg)!

**Api**
- Corrected enum values for `emergency_address_status` values in `/IncomingPhoneNumbers` response. **(breaking change)**
- Clarify `emergency_address_status` values in `/IncomingPhoneNumbers` response.

**Messaging**
- Add PUT and List brand vettings api
- Removes beta feature flag based visibility for us_app_to_person_registered and usecase field.Updates test cases to add POLITICAL usecase. **(breaking change)**
- Add brand_feedback as optional field to BrandRegistrations

**Video**
- Add `AudioOnly` to create room


[2021-10-06] Version 0.16.0
---------------------------
**Library - Fix**
- [PR #121](https://github.com/twilio/twilio-go/pull/121): parameter casing with numbers. Thanks to [@shwetha-manvinkurke](https://github.com/shwetha-manvinkurke)!

**Api**
- Add `emergency_address_status` attribute to `/IncomingPhoneNumbers` response.
- Add `siprec` resource

**Conversations**
- Added attachment parameters in configuration for `NewMessage` type of push notifications

**Flex**
- Adding `flex_insights_hr` object to Flex Configuration

**Numbers**
- Add API endpoint for Bundle ReplaceItems resource
- Add API endpoint for Bundle Copies resource

**Serverless**
- Add domain_base field to Service response

**Taskrouter**
- Add `If-Match` Header based on ETag for Worker Delete **(breaking change)**
- Add `If-Match` Header based on Etag for Reservation Update
- Add `If-Match` Header based on ETag for Worker Update
- Add `If-Match` Header based on ETag for Worker Delete
- Add `ETag` as Response Header to Worker

**Trunking**
- Added `transfer_caller_id` property on Trunks.

**Verify**
- Document new pilot `whatsapp` channel.


[2021-09-22] Version 0.15.0
---------------------------
**Library - Feature**
- [PR #116](https://github.com/twilio/twilio-go/pull/116): add jwt token signing and verification logic. Thanks to [@shwetha-manvinkurke](https://github.com/shwetha-manvinkurke)!

**Library - Test**
- [PR #117](https://github.com/twilio/twilio-go/pull/117): increase Client test coverage. Thanks to [@eshanholtz](https://github.com/eshanholtz)!

**Events**
- Add segment sink

**Messaging**
- Add post_approval_required attribute in GET us_app_to_person_usecase api response
- Add Identity Status, Russell 3000, Tax Exempt Status and Should Skip SecVet fields for Brand Registrations
- Add Should Skip Secondary Vetting optional flag parameter to create Brand API


[2021-09-08] Version 0.14.2
---------------------------
**Library - Fix**
- [PR #115](https://github.com/twilio/twilio-go/pull/115): typo in page function. Thanks to [@shwetha-manvinkurke](https://github.com/shwetha-manvinkurke)!

**Api**
- Revert adding `siprec` resource
- Add `siprec` resource

**Messaging**
- Add 'mock' as an optional field to brand_registration api
- Add 'mock' as an optional field to us_app_to_person api
- Adds more Use Cases in us_app_to_person_usecase api transaction and updates us_app_to_person_usecase docs

**Verify**
- Verify List Templates API endpoint added.


[2021-08-25] Version 0.14.1
---------------------------
**Api**
- Add Programmabled Voice SIP Refer call transfers (`calls-transfers`) to usage records
- Add Flex Voice Usage category (`flex-usage`) to usage records

**Conversations**
- Add `Order` query parameter to Message resource read operation

**Insights**
- Added `partial` to enum processing_state_request
- Added abnormal session filter in Call Summaries

**Messaging**
- Add brand_registration_sid as an optional query param for us_app_to_person_usecase api

**Pricing**
- add trunking_numbers resource (v2)
- add trunking_country resource (v2)

**Verify**
- Changed to private beta the `TemplateSid` optional parameter on Verification creation.
- Added the optional parameter `Order` to the list Challenges endpoint to define the list order.


[2021-08-11] Version 0.14.0
---------------------------
**Library - Fix**
- [PR #110](https://github.com/twilio/twilio-go/pull/110): pagination with next_page_url. Thanks to [@shwetha-manvinkurke](https://github.com/shwetha-manvinkurke)!

**Library - Chore**
- [PR #108](https://github.com/twilio/twilio-go/pull/108): shorten generated model names. Thanks to [@shwetha-manvinkurke](https://github.com/shwetha-manvinkurke)!
- [PR #106](https://github.com/twilio/twilio-go/pull/106): integrate with sonarcloud. Thanks to [@shwetha-manvinkurke](https://github.com/shwetha-manvinkurke)!

**Api**
- Corrected the `price`, `call_sid_to_coach`, and `uri` data types for Conference, Participant, and Recording **(breaking change)**
- Made documentation for property `time_limit` in the call api public. **(breaking change)**
- Added `domain_sid` in sip_credential_list_mapping and sip_ip_access_control_list_mapping APIs **(breaking change)**

**Insights**
- Added new endpoint to fetch Call Summaries

**Messaging**
- Add brand_type field to a2p brand_registration api
- Revert brand registration api update to add brand_type field
- Add brand_type field to a2p brand_registration api

**Taskrouter**
- Add `X-Rate-Limit-Limit`, `X-Rate-Limit-Remaining`, and `X-Rate-Limit-Config` as Response Headers to all TaskRouter endpoints

**Verify**
- Add `TemplateSid` optional parameter on Verification creation.
- Include `whatsapp` as a channel type in the verifications API.


[2021-07-28] Version 0.13.0
---------------------------
**Library - Feature**
- [PR #105](https://github.com/twilio/twilio-go/pull/105): publish go docker image. Thanks to [@shwetha-manvinkurke](https://github.com/shwetha-manvinkurke)!
- [PR #92](https://github.com/twilio/twilio-go/pull/92): add pagination. Thanks to [@shwetha-manvinkurke](https://github.com/shwetha-manvinkurke)! **(breaking change)**
- [PR #100](https://github.com/twilio/twilio-go/pull/100): add cluster testing. Thanks to [@shwetha-manvinkurke](https://github.com/shwetha-manvinkurke)!
- [PR #96](https://github.com/twilio/twilio-go/pull/96): Twilio Signature Validation. Thanks to [@pmcanseco](https://github.com/pmcanseco)!
- [PR #95](https://github.com/twilio/twilio-go/pull/95): support env var loading of API credentials. Thanks to [@eshanholtz](https://github.com/eshanholtz)!

**Library - Test**
- [PR #103](https://github.com/twilio/twilio-go/pull/103): add edge case tests. Thanks to [@eshanholtz](https://github.com/eshanholtz)!

**Library - Fix**
- [PR #102](https://github.com/twilio/twilio-go/pull/102): list of stringified json marshaling. Thanks to [@shwetha-manvinkurke](https://github.com/shwetha-manvinkurke)!
- [PR #99](https://github.com/twilio/twilio-go/pull/99): add nil check. Thanks to [@shwetha-manvinkurke](https://github.com/shwetha-manvinkurke)!

**Library - Chore**
- [PR #101](https://github.com/twilio/twilio-go/pull/101): refactor list params to include 'limit'. Thanks to [@shwetha-manvinkurke](https://github.com/shwetha-manvinkurke)!

**Library - Docs**
- [PR #97](https://github.com/twilio/twilio-go/pull/97): add pagination docs. Thanks to [@eshanholtz](https://github.com/eshanholtz)!

**Conversations**
- Expose ParticipantConversations resource

**Taskrouter**
- Adding `links` to the activity resource

**Verify**
- Added a `Version` to Verify Factors `Webhooks` to add new fields without breaking old Webhooks.


[2021-07-14] Version 0.12.0
---------------------------
**Library - Fix**
- [PR #93](https://github.com/twilio/twilio-go/pull/93): list of stringified json marshaling. Thanks to [@eshanholtz](https://github.com/eshanholtz)!

**Conversations**
- Changed `last_read_message_index` and `unread_messages_count` type in User Conversation's resource **(breaking change)**
- Expose UserConversations resource

**Messaging**
- Add brand_score field to brand registration responses


[2021-06-30] Version 0.11.0
---------------------------
**Library - Fix**
- [PR #91](https://github.com/twilio/twilio-go/pull/91): revert client submodule creation. Thanks to [@childish-sambino](https://github.com/childish-sambino)!

**Library - Feature**
- [PR #90](https://github.com/twilio/twilio-go/pull/90): moving client to submodule. Thanks to [@childish-sambino](https://github.com/childish-sambino)!

**Library - Chore**
- [PR #88](https://github.com/twilio/twilio-go/pull/88): split resources into separate files. Thanks to [@childish-sambino](https://github.com/childish-sambino)!
- [PR #87](https://github.com/twilio/twilio-go/pull/87): upgrade openapi-generator to version 5.1.1. Thanks to [@childish-sambino](https://github.com/childish-sambino)!
- [PR #86](https://github.com/twilio/twilio-go/pull/86): use 'int' for integer types. Thanks to [@shwetha-manvinkurke](https://github.com/shwetha-manvinkurke)!

**Library - Docs**
- [PR #89](https://github.com/twilio/twilio-go/pull/89): particulate -> participate, and minor formatting. Thanks to [@stern-shawn](https://github.com/stern-shawn)!
- [PR #85](https://github.com/twilio/twilio-go/pull/85): remove path params docs for operations without them. Thanks to [@childish-sambino](https://github.com/childish-sambino)!

**Conversations**
- Read-only Conversation Email Binding property `binding`

**Supersim**
- Add Billing Period resource for the Super Sim Pilot
- Add List endpoint to Billing Period resource for Super Sim Pilot
- Add Fetch endpoint to Billing Period resource for Super Sim Pilot

**Taskrouter**
- Update `transcribe` & `transcription_configuration` form params in Reservation update endpoint to have private visibility **(breaking change)**
- Add `transcribe` & `transcription_configuration` form params to Reservation update endpoint


[2021-06-16] Version 0.10.0
---------------------------
**Library - Fix**
- [PR #82](https://github.com/twilio/twilio-go/pull/82): array type template. Thanks to [@shamigor](https://github.com/shamigor)!

**Api**
- Update `status` enum for Messages to include 'canceled'
- Update `update_status` enum for Messages to include 'canceled'

**Trusthub**
- Corrected the sid for policy sid in customer_profile_evaluation.json and trust_product_evaluation.json **(breaking change)**


[2021-06-02] Version 0.9.0
--------------------------
**Library - Docs**
- [PR #81](https://github.com/twilio/twilio-go/pull/81): add standalone usage example. Thanks to [@eshanholtz](https://github.com/eshanholtz)!

**Library - Feature**
- [PR #80](https://github.com/twilio/twilio-go/pull/80): add RequestHandler for custom client support. Thanks to [@eshanholtz](https://github.com/eshanholtz)!

**Events**
- join Sinks and Subscriptions service

**Verify**
- Improved the documentation of `challenge` adding the maximum and minimum expected lengths of some fields.
- Improve documentation regarding `notification` by updating the documentation of the field `ttl`.


[2021-05-19] Version 0.8.0
--------------------------
**Library - Chore**
- [PR #79](https://github.com/twilio/twilio-go/pull/79): rename Ip_MessagingVx to IpMessagingVx. Thanks to [@shwetha-manvinkurke](https://github.com/shwetha-manvinkurke)! **(breaking change)**
- [PR #77](https://github.com/twilio/twilio-go/pull/77): remove the unused client pointers. Thanks to [@childish-sambino](https://github.com/childish-sambino)!
- [PR #76](https://github.com/twilio/twilio-go/pull/76): sync the v2010 API with latest generator changes. Thanks to [@childish-sambino](https://github.com/childish-sambino)!
- [PR #75](https://github.com/twilio/twilio-go/pull/75): install pre-commit hooks on install. Thanks to [@childish-sambino](https://github.com/childish-sambino)!
- [PR #73](https://github.com/twilio/twilio-go/pull/73): move contents of 'twilio' folder to the top-level. Thanks to [@childish-sambino](https://github.com/childish-sambino)! **(breaking change)**

**Library - Docs**
- [PR #78](https://github.com/twilio/twilio-go/pull/78): update formatting for godocs. Thanks to [@thinkingserious](https://github.com/thinkingserious)!

**Library - Feature**
- [PR #74](https://github.com/twilio/twilio-go/pull/74): add param setters. Thanks to [@childish-sambino](https://github.com/childish-sambino)!
- [PR #71](https://github.com/twilio/twilio-go/pull/71): add subaccount support for v2010 apis. Thanks to [@shwetha-manvinkurke](https://github.com/shwetha-manvinkurke)! **(breaking change)**

**Events**
- add query param to return types filtered by Schema Id
- Add query param to return sinks filtered by status
- Add query param to return sinks used/not used by a subscription

**Messaging**
- Add fetch and delete instance endpoints to us_app_to_person api **(breaking change)**
- Remove delete list endpoint from us_app_to_person api **(breaking change)**
- Update read list endpoint to return a list of us_app_to_person compliance objects **(breaking change)**
- Add `sid` field to Preregistered US App To Person response

**Supersim**
- Mark `unique_name` in Sim, Fleet, NAP resources as not PII

**Video**
- [Composer] GA maturity level


[2021-05-05] Version 0.7.0
--------------------------
**Library - Chore**
- [PR #70](https://github.com/twilio/twilio-go/pull/70): add check in BuildHost function. Thanks to [@JenniferMah](https://github.com/JenniferMah)!
- [PR #69](https://github.com/twilio/twilio-go/pull/69): update docs links. Thanks to [@thinkingserious](https://github.com/thinkingserious)!
- [PR #66](https://github.com/twilio/twilio-go/pull/66): remove redundant env var tests. Thanks to [@eshanholtz](https://github.com/eshanholtz)!

**Library - Docs**
- [PR #68](https://github.com/twilio/twilio-go/pull/68): update readme to include non v2010 examples. Thanks to [@shwetha-manvinkurke](https://github.com/shwetha-manvinkurke)!

**Api**
- Corrected the data types for feedback summary fields **(breaking change)**
- Update the conference participant create `from` and `to` param to be endpoint type for supporting client identifier and sip address

**Bulkexports**
- promoting API maturity to GA

**Events**
- Add endpoint to update description in sink
- Remove beta-feature account flag

**Messaging**
- Update `status` field in us_app_to_person api to `campaign_status` **(breaking change)**

**Verify**
- Improve documentation regarding `push` factor and include extra information about `totp` factor.


[2021-04-21] Version 0.6.0
--------------------------
**Library - Feature**
- [PR #62](https://github.com/twilio/twilio-go/pull/62): add support for region and edge values in url. Thanks to [@eshanholtz](https://github.com/eshanholtz)!

**Library - Chore**
- [PR #65](https://github.com/twilio/twilio-go/pull/65): update github action linter. Thanks to [@eshanholtz](https://github.com/eshanholtz)!
- [PR #60](https://github.com/twilio/twilio-go/pull/60): add user-agent header on all requests. Thanks to [@shwetha-manvinkurke](https://github.com/shwetha-manvinkurke)!

**Library - Fix**
- [PR #63](https://github.com/twilio/twilio-go/pull/63): parameter names in the request. Thanks to [@shwetha-manvinkurke](https://github.com/shwetha-manvinkurke)!
- [PR #59](https://github.com/twilio/twilio-go/pull/59): custom headers, cleanup docs, regenerate with the latest specs. Thanks to [@shwetha-manvinkurke](https://github.com/shwetha-manvinkurke)!

**Library - Docs**
- [PR #61](https://github.com/twilio/twilio-go/pull/61): Update readme for launch. Thanks to [@garethpaul](https://github.com/garethpaul)!

**Api**
- Revert Update the conference participant create `from` and `to` param to be endpoint type for supporting client identifier and sip address
- Update the conference participant create `from` and `to` param to be endpoint type for supporting client identifier and sip address

**Bulkexports**
- moving enum to doc root for auto generating documentation
- adding status enum and default output properties

**Events**
- Change schema_versions prop and key to versions **(breaking change)**

**Messaging**
- Add `use_inbound_webhook_on_number` field in Service API for fetch, create, update, read

**Taskrouter**
- Add `If-Match` Header based on ETag for Task Delete

**Verify**
- Add `AuthPayload` parameter to support verifying a `Challenge` upon creation. This is only supported for `totp` factors.
- Add support to resend the notifications of a `Challenge`. This is only supported for `push` factors.


[2021-04-07] Version 0.5.0
--------------------------
**Library - Docs**
- [PR #58](https://github.com/twilio/twilio-go/pull/58): update readme and documentation link. Thanks to [@JenniferMah](https://github.com/JenniferMah)!

**Library - Chore**
- [PR #56](https://github.com/twilio/twilio-go/pull/56): refactor client and regenerate with updated mustache. Thanks to [@shwetha-manvinkurke](https://github.com/shwetha-manvinkurke)!
- [PR #55](https://github.com/twilio/twilio-go/pull/55): regenerate after splitting model into separate components. Thanks to [@JenniferMah](https://github.com/JenniferMah)!

**Api**
- Added `announcement` event to conference status callback events
- Removed optional property `time_limit` in the call create request. **(breaking change)**

**Messaging**
- Add rate_limits field to Messaging Services US App To Person API
- Add usecase field in Service API for fetch, create, update, read
- Add us app to person api and us app to person usecase api as dependents in service
- Add us_app_to_person_registered field in service api for fetch, read, create, update
- Add us app to person api
- Add us app to person usecase api
- Add A2P external campaign api
- Add Usecases API

**Supersim**
- Add Create endpoint to Sims resource

**Verify**
- The `Binding` field is now returned when creating a `Factor`. This value won't be returned for other endpoints.

**Video**
- [Rooms] max_concurrent_published_tracks has got GA maturity


[2021-03-25] Version 0.4.0
--------------------------
**Api**
- Added optional parameter `CallToken` for create calls api
- Add optional property `time_limit` in the call create request.

**Bulkexports**
- adding two new fields with job api queue_position and estimated_completion_time

**Events**
- Add new endpoints to manage subscribed_events in subscriptions

**Numbers**
- Remove feature flags for RegulatoryCompliance endpoints

**Supersim**
- Add SmsCommands resource
- Add fields `SmsCommandsUrl`, `SmsCommandsMethod` and `SmsCommandsEnabled` to a Fleet resource

**Taskrouter**
- Add `If-Match` Header based on ETag for Task Update
- Add `ETag` as Response Headers to Tasks and Reservations

**Video**
- Recording rule beta flag **(breaking change)**
- [Rooms] Add RecordingRules param to Rooms


[2021-03-16] Version 0.3.0
--------------------------
**Library - Docs**
- [PR #54](https://github.com/twilio/twilio-go/pull/54): add property descriptions to docs. Thanks to [@JenniferMah](https://github.com/JenniferMah)!
- [PR #51](https://github.com/twilio/twilio-go/pull/51): fix model reference in docs. Thanks to [@shwetha-manvinkurke](https://github.com/shwetha-manvinkurke)!
- [PR #48](https://github.com/twilio/twilio-go/pull/48): adding docs for enums and getting rid of 'description' column in model docs. Thanks to [@shwetha-manvinkurke](https://github.com/shwetha-manvinkurke)!
- [PR #50](https://github.com/twilio/twilio-go/pull/50): remove optional note for nullable properties. Thanks to [@eshanholtz](https://github.com/eshanholtz)!

**Library - Feature**
- [PR #53](https://github.com/twilio/twilio-go/pull/53): regenerating with openapi-generator 5.0.1. Thanks to [@shwetha-manvinkurke](https://github.com/shwetha-manvinkurke)!

**Library - Chore**
- [PR #52](https://github.com/twilio/twilio-go/pull/52): add go linting as a pre commit hook. Thanks to [@shwetha-manvinkurke](https://github.com/shwetha-manvinkurke)!

**Events**
- Set maturity to beta

**Messaging**
- Adjust A2P brand registration status enum **(breaking change)**

**Studio**
- Remove internal safeguards for Studio V2 API usage now that it's GA

**Verify**
- Add support for creating and verifying totp factors. Support for totp factors is behind the `api.verify.totp` beta feature.


[2021-02-25] Version 0.2.0
--------------------------
**Library - Fix**
- [PR #49](https://github.com/twilio/twilio-go/pull/49): re-add enum prefixes. Thanks to [@eshanholtz](https://github.com/eshanholtz)!

**Events**
- Update description of types in the create sink resource

**Messaging**
- Add WA template header and footer
- Remove A2P campaign and use cases API **(breaking change)**
- Add number_registration_status field to read and fetch campaign responses

**Trusthub**
- Make all resources public

**Verify**
- Verify List Attempts API endpoints added.


[2021-02-17] Version 0.1.1
--------------------------


[2021-02-11] Version 0.1.0
--------------------------

