---
name: gortex-domain-rules-54-dirs
description: "Work in the domain/rules +54 dirs area — 542 symbols across 66 files (62% cohesion)"
---

# domain/rules +54 dirs

542 symbols | 66 files | 62% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `src/features/audit-trail/contracts/audit-trail.schema.go`
- `src/features/audit-trail/domain/rules/audit-trail.rules.go`
- `src/features/audit-trail/infrastructure/adapters/audit-trail.memory.repository.adapter.go`
- `src/features/audit-trail/tests/rules_test.go`
- `src/features/authentication-authorization/contracts/authentication-authorization.schema.go`
- `src/features/compensation-engine/contracts/compensation.schema.go`
- `src/features/compensation-retry/contracts/compensation-retry.schema.go`
- `src/features/compensation-retry/domain/machines/compensation-retry.machine.go`
- `src/features/compensation-retry/domain/rules/compensation-retry.rules.go`
- `src/features/crash-recovery/contracts/crash-recovery.schema.go`
- `src/features/dead-letter-queue/contracts/dead-letter-queue.schema.go`
- `src/features/dead-letter-queue/contracts/dead-letter-queue.types.go`
- `src/features/distributed-tracing/contracts/distributed-tracing.schema.go`
- `src/features/distributed-tracing/domain/rules/distributed-tracing.rules.go`
- `src/features/distributed-tracing/tests/rules_test.go`
- `src/features/fencing-tokens/contracts/fencing-tokens.schema.go`
- `src/features/fencing-tokens/contracts/fencing-tokens.types.go`
- `src/features/idempotency-keys/contracts/idempotency-keys.schema.go`
- `src/features/inbox-deduplication/contracts/inbox-deduplication.schema.go`
- `src/features/manual-intervention/contracts/manual-intervention.schema.go`
- `src/features/manual-intervention/domain/rules/manual-intervention.rules.go`
- `src/features/operational-dashboard/contracts/operational-dashboard.schema.go`
- `src/features/operational-dashboard/contracts/operational-dashboard.types.go`
- `src/features/operational-dashboard/domain/rules/operational-dashboard.rules.go`
- `src/features/operational-dashboard/infrastructure/adapters/operational-dashboard.memory.repository.adapter.go`
- `src/features/operational-dashboard/tests/operational-dashboard.rules_test.go`
- `src/features/optimistic-concurrency-control/contracts/optimistic-concurrency-control.schema.go`
- `src/features/parallel-execution/contracts/parallel-execution.schema.go`
- `src/features/reconciliation-engine/contracts/reconciliation-engine.schema.go`
- `src/features/retry-policies/contracts/retry-policies.schema.go`
- `src/features/saga-orchestration/contracts/saga-orchestration.schema.go`
- `src/features/saga-orchestration/service/saga-orchestration.service.go`
- `src/features/scheduled-execution/contracts/scheduled-execution.schema.go`
- `src/features/sequential-execution/contracts/sequential-execution.schema.go`
- `src/features/sequential-execution/contracts/sequential-execution.types.go`
- `src/features/sequential-execution/domain/rules/sequential-execution.rules.go`
- `src/features/sequential-execution/tests/sequential-execution.rules_test.go`
- `src/features/tenant-isolation/contracts/tenant-isolation.schema.go`
- `src/features/tenant-isolation/contracts/tenant-isolation.types.go`
- `src/features/tenant-isolation/domain/rules/tenant-isolation.rules.go`
- `src/features/tenant-isolation/infrastructure/adapters/tenant-isolation.memory.repository.adapter.go`
- `src/features/tenant-isolation/tests/tenant-isolation.schema_test.go`
- `src/features/transaction-query-api/contracts/transaction-query-api.schema.go`
- `src/features/transaction-query-api/contracts/transaction-query-api.types.go`
- `src/features/transaction-query-api/domain/machines/transaction-query-api.machine.go`
- `src/features/transaction-query-api/domain/rules/transaction-query-api.masking.rules.go`
- `src/features/transaction-query-api/domain/rules/transaction-query-api.registry.rules.go`
- `src/features/transaction-query-api/domain/rules/transaction-query-api.validation.rules.go`
- `src/features/transaction-query-api/domain/workflows/transaction-query-api.export.workflow.go`
- `src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.memory.repository.adapter.go`
- `src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.postgres.search.repository.adapter.go`
- `src/features/transaction-state-machine/contracts/transaction-state-machine.schema.go`
- `src/features/transaction-state-machine/service/transaction-state-machine.service.go`
- `src/features/transactional-outbox/contracts/outbox.schema.go`
- `src/features/transactional-outbox/tests/outbox.performance_test.go`
- `src/features/workflow-definitions/contracts/workflow-definitions.schema.go`
- `src/features/workflow-definitions/tests/workflow-definitions.rules_test.go`
- `src/features/workflow-versioning/contracts/workflow-versioning.schema.go`
- `src/features/workflow-versioning/domain/rules/workflow-versioning.rules.go`
- `src/features/workflow-versioning/tests/workflow-versioning.rules_test.go`
- `src/infra/auth/middleware.go`
- `src/infra/auth/trusted.go`
- `src/infra/observability/goroutine.go`
- `src/infra/observability/tracing_config.go`
- `src/shared/errors/application.error.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | TrimSpace, ContainsAny, Cut |
| `src/features/audit-trail/contracts/audit-trail.schema.go` | ValidateListAuditEvents, query, cmd, cmd, ValidateProcessChainerBatch, ... |
| `src/features/audit-trail/domain/rules/audit-trail.rules.go` | ValidateAttribution, cleanTenant, tenantID, actorID, cleanActor |
| `src/features/audit-trail/infrastructure/adapters/audit-trail.memory.repository.adapter.go` | latest, tenantID, ctx, latest, cp, ... |
| `src/features/audit-trail/tests/rules_test.go` | valid, valid, valid, valid, t, ... |
| `src/features/authentication-authorization/contracts/authentication-authorization.schema.go` | ValidateRegisterServiceIdentity, ValidateAuthenticateWebhook, cmd, ValidateAuthenticateService, cmd, ... |
| `src/features/compensation-engine/contracts/compensation.schema.go` | ValidateCompleteStepCompensationInput, step, input, ValidateTriggerCompensationInput, input |
| `src/features/compensation-retry/contracts/compensation-retry.schema.go` | ValidateEvaluateCompensationRetryInput, sagaUUID, err, err, publicID, ... |
| `src/features/compensation-retry/domain/machines/compensation-retry.machine.go` | IsTerminal, state |
| `src/features/compensation-retry/domain/rules/compensation-retry.rules.go` | tenantUsageRatio, ShouldThrottleTenant |
| `src/features/crash-recovery/contracts/crash-recovery.schema.go` | cfg, ValidateCrashRecoveryConfig |
| `src/features/dead-letter-queue/contracts/dead-letter-queue.schema.go` | ValidateRetryInput, ValidateWriteOffInput, input, SanitizeDiagnosticMessage, trimmed, ... |
| `src/features/dead-letter-queue/contracts/dead-letter-queue.types.go` | RecordID, SecondApproverID, TenantID, ResolveSagaActionInput, ActorID, ... |
| `src/features/distributed-tracing/contracts/distributed-tracing.schema.go` | cmd, ValidateRecordSpan, ValidateActivateDeepSession, query, ValidateRegisterAsyncLink, ... |
| `src/features/distributed-tracing/domain/rules/distributed-tracing.rules.go` | kv, ParseBaggage, k, item, v, ... |
| `src/features/distributed-tracing/tests/rules_test.go` | TestParseBaggage_AllowListing, baggage, header, t, exists |
| `src/features/fencing-tokens/contracts/fencing-tokens.schema.go` | ValidateAuditPublicID, ValidateLeasePublicID, ValidateBarrierInput, input, publicID, ... |
| `src/features/fencing-tokens/contracts/fencing-tokens.types.go` | HolderID, Epoch, TenantID, ResourceID, ReleaseLeaseInput |
| `src/features/idempotency-keys/contracts/idempotency-keys.schema.go` | ValidateIngestInput, id, err, err, corrID |
| `src/features/inbox-deduplication/contracts/inbox-deduplication.schema.go` | ComputeCanonicalPayloadHash, bytes, hash, ValidateIngestMessageInput, input, ... |
| `src/features/manual-intervention/contracts/manual-intervention.schema.go` | ValidateExecuteInterventionInput |
| `src/features/manual-intervention/domain/rules/manual-intervention.rules.go` | role, action, DetermineNextState, CheckOperatorRole |
| `src/features/operational-dashboard/contracts/operational-dashboard.schema.go` | decoder, body, err, decoder, req, ... |
| `src/features/operational-dashboard/contracts/operational-dashboard.types.go` | RequestedTenant, ImpersonationTicket, PrincipalID, ScopeType, ConnectStreamRequest |
| `src/features/operational-dashboard/domain/rules/operational-dashboard.rules.go` | req, principalTenant, principalTenant, ResolveStreamScope, impersonationTenant |
| `src/features/operational-dashboard/infrastructure/adapters/operational-dashboard.memory.repository.adapter.go` | session, key, ctx, CreateStreamSession |
| `src/features/operational-dashboard/tests/operational-dashboard.rules_test.go` | t, t, err, ticketTenant, scope, ... |
| `src/features/optimistic-concurrency-control/contracts/optimistic-concurrency-control.schema.go` | ValidateClientEditInput, input, ValidateCASMutationInput |
| `src/features/parallel-execution/contracts/parallel-execution.schema.go` | seenBranches, ValidateStartParallelGroupInput, b, input |
| `src/features/reconciliation-engine/contracts/reconciliation-engine.schema.go` | ValidateEvaluateReconciliationInput, currency |
| `src/features/retry-policies/contracts/retry-policies.schema.go` | sagaUUID, effectiveDeadline, err, effectiveDeadline, err, ... |
| `src/features/saga-orchestration/contracts/saga-orchestration.schema.go` | publicID, input, ValidateExecuteSagaInput, ValidateSagaPublicID |
| `src/features/saga-orchestration/service/saga-orchestration.service.go` | CreateSaga, ctx, instance |
| `src/features/scheduled-execution/contracts/scheduled-execution.schema.go` | input, err, ValidateCreateScheduleInput |
| `src/features/sequential-execution/contracts/sequential-execution.schema.go` | input, ValidateResumeSequentialSagaInput, ValidateStartSequentialSagaInput, input |
| `src/features/sequential-execution/contracts/sequential-execution.types.go` | OwnerEpoch, ExpectedVersion, TenantID, ResumeSequentialSagaInput |
| `src/features/sequential-execution/domain/rules/sequential-execution.rules.go` | ValidateStepOrdering, seenRetriable, n, seenPivot, seenRetriable, ... |
| `src/features/sequential-execution/tests/sequential-execution.rules_test.go` | TestValidateStepOrdering, err, valid, err, t, ... |
| `src/features/tenant-isolation/contracts/tenant-isolation.schema.go` | ValidateCrossTenantReferenceInput, tenantID, validateSuspensionReasonPairing, ValidateResolveTenantInput, err, ... |
| `src/features/tenant-isolation/contracts/tenant-isolation.types.go` | ObservedActiveSagas, UpdateSagaQuotaCounterInput, TenantID, ExpectedVersion, SuspensionReason |
| `src/features/tenant-isolation/domain/rules/tenant-isolation.rules.go` | err, rejectInternalHostname, rejectBlockedAddress, lowered, raw, ... |
| `src/features/tenant-isolation/infrastructure/adapters/tenant-isolation.memory.repository.adapter.go` | CreateSecurityEvent, registered, record, ctx |
| `src/features/tenant-isolation/tests/tenant-isolation.schema_test.go` | TestValidateMessageTenantEnvelopeAcceptsUntrustedTenantFields, hostile, TestValidateResolveTenantInputBounds, err, err, ... |
| `src/features/transaction-query-api/contracts/transaction-query-api.schema.go` | version, ValidateQuerySource, request, text, ValidateExportRequestShape, ... |
| `src/features/transaction-query-api/contracts/transaction-query-api.types.go` | Text, TeamRef, Exactness, Text, Params, ... |
| `src/features/transaction-query-api/domain/machines/transaction-query-api.machine.go` | status, IsExportTerminal |
| `src/features/transaction-query-api/domain/rules/transaction-query-api.masking.rules.go` | IsCompensationState, state |
| `src/features/transaction-query-api/domain/rules/transaction-query-api.registry.rules.go` | MapInternalToBusinessStatus, business, known, internal |
| `src/features/transaction-query-api/domain/rules/transaction-query-api.validation.rules.go` | ValidateProjectionRecord, publicID, business, IsValidTransactionPublicID, record, ... |
| `src/features/transaction-query-api/domain/workflows/transaction-query-api.export.workflow.go` | ExportGenerationSteps |
| `src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.memory.repository.adapter.go` | CreateExportJob, record, key, CreateSavedQuery, job, ... |
| `src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.postgres.search.repository.adapter.go` | FindSearchWatermark, ctx |
| `src/features/transaction-state-machine/contracts/transaction-state-machine.schema.go` | ValidateInitializeStateInput, ValidateTransitionStateInput, input |
| `src/features/transaction-state-machine/service/transaction-state-machine.service.go` | tenantID, GetState, ctx, sagaID |
| `src/features/transactional-outbox/contracts/outbox.schema.go` | partitionKey, payloadBytes, err, err, ValidateCreateOutboxEventInput, ... |
| `src/features/transactional-outbox/tests/outbox.performance_test.go` | err, b, BenchmarkValidatePartitionKey, i |
| `src/features/workflow-definitions/contracts/workflow-definitions.schema.go` | seenStepIDs, err, err, err, step, ... |
| `src/features/workflow-definitions/tests/workflow-definitions.rules_test.go` | TestWorkflowRules_MultiplePivotsRejected, TestWorkflowRules_SSRFRejection, cases, err, input, ... |
| `src/features/workflow-versioning/contracts/workflow-versioning.schema.go` | ValidateDecidePromotion, ValidateResolveVersion, ValidateProposePromotion, cmd, query, ... |
| `src/features/workflow-versioning/domain/rules/workflow-versioning.rules.go` | proposerID, ValidateMakerChecker, trimmedApprover, trimmedProposer, approverID |
| `src/features/workflow-versioning/tests/workflow-versioning.rules_test.go` | TestRules_MakerCheckerValidation, err, t, err, err |
| `src/infra/auth/middleware.go` | found, scheme, r, bearerToken, token, ... |
| `src/infra/auth/trusted.go` | fromPath, r, bodyTenant, fields, r, ... |
| `src/infra/observability/goroutine.go` | attributes, spanCtx, name, raw, parent, ... |
| `src/infra/observability/tracing_config.go` | found, value, parseHeaders, pair, raw, ... |
| `src/shared/errors/application.error.go` | message, NewValidationError |

## Connected Communities

- **infra/observability +38 dirs** (37 cross-edges)
- **workflow-definitions/tests +21 dirs** (14 cross-edges)
- **infra/observability +20 dirs** (8 cross-edges)
- **infrastructure/adapters +43 dirs** (8 cross-edges)
- **dead-letter-queue/tests +28 dirs** (6 cross-edges)
- **transaction-query-api/contracts +4 dirs** (5 cross-edges)
- **workflow-definitions/tests +34 dirs** (5 cross-edges)
- **infra/observability +61 dirs** (5 cross-edges)
- **infra/auth +3 dirs** (4 cross-edges)
- **. +3 dirs · withIdentityHeaders** (4 cross-edges)
- **infra/observability +1 dirs** (4 cross-edges)
- **. +2 dirs · writeError · . · dead-letter-queue.handler** (3 cross-edges)
- **tenant-isolation/tests +3 dirs** (3 cross-edges)
- **infra/config +20 dirs** (3 cross-edges)
- **domain/rules +29 dirs** (2 cross-edges)
- **infrastructure/adapters +18 dirs** (2 cross-edges)
- **. +10 dirs** (2 cross-edges)
- **infra/observability +2 dirs** (2 cross-edges)
- **. +4 dirs · Evaluate5LayerAuthorization** (2 cross-edges)
- **v1/handlers +10 dirs** (2 cross-edges)
- **infra/observability · newLayerSpan** (1 cross-edges)
- **. +2 dirs · writeError · . · transaction-query-api.handler** (1 cross-edges)
- **domain/rules · projectMoney** (1 cross-edges)
- **infra/observability +6 dirs** (1 cross-edges)
- **infra/messaging +2 dirs** (1 cross-edges)
- **domain/rules +3 dirs · queryError** (1 cross-edges)
- **authentication-authorization/contracts +3 dirs** (1 cross-edges)
- **features/tenant-isolation · TestTenantStatusMachineEveryPair** (1 cross-edges)
- **infra/observability +23 dirs** (1 cross-edges)
- **features/transaction-query-api · DerivePrincipal** (1 cross-edges)
- **. +3 dirs · EvaluateDrift** (1 cross-edges)
- **tenant-isolation/service +9 dirs** (1 cross-edges)
- **. +1 dirs · normalizeEndpoint** (1 cross-edges)
- **. +1 dirs · parseStrictAddress** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-430")
explore(operation:"context", task:"understand domain/rules +54 dirs", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
