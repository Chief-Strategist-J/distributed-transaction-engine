---
name: gortex-infra-observability-61-dirs
description: "Work in the infra/observability +61 dirs area — 1075 symbols across 82 files (55% cohesion)"
---

# infra/observability +61 dirs

1075 symbols | 82 files | 55% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `src/features/audit-trail/domain/rules/audit-trail.rules.go`
- `src/features/audit-trail/infrastructure/adapters/audit-trail.memory.repository.adapter.go`
- `src/features/audit-trail/tests/rules_test.go`
- `src/features/authentication-authorization/infrastructure/adapters/authentication-authorization.memory.repository.adapter.go`
- `src/features/authentication-authorization/infrastructure/adapters/authentication-authorization.postgres.repository.adapter.go`
- `src/features/authentication-authorization/service/authentication-authorization.service.go`
- `src/features/compensation-engine/infrastructure/adapters/compensation.memory.repository.adapter.go`
- `src/features/compensation-engine/infrastructure/adapters/compensation.postgres.repository.adapter.go`
- `src/features/compensation-retry/contracts/compensation-retry.types.go`
- `src/features/compensation-retry/domain/machines/compensation-retry.machine.go`
- `src/features/compensation-retry/infrastructure/adapters/compensation-retry.memory.repository.adapter.go`
- `src/features/compensation-retry/infrastructure/adapters/compensation-retry.postgres.repository.adapter.go`
- `src/features/compensation-retry/infrastructure/ports/compensation-retry.repository.port.go`
- `src/features/compensation-retry/service/compensation-retry.service.go`
- `src/features/compensation-retry/tests/compensation-retry.integration_test.go`
- `src/features/crash-recovery/domain/rules/crash-recovery.rules.go`
- `src/features/crash-recovery/infrastructure/adapters/crash-recovery.postgres.repository.adapter.go`
- `src/features/crash-recovery/tests/crash-recovery.rules_test.go`
- `src/features/dead-letter-queue/contracts/dead-letter-queue.types.go`
- `src/features/dead-letter-queue/infrastructure/adapters/dead-letter-queue.idempotency.ledger.adapter.go`
- `src/features/dead-letter-queue/infrastructure/adapters/dead-letter-queue.memory.repository.adapter.go`
- `src/features/dead-letter-queue/infrastructure/adapters/dead-letter-queue.postgres.repository.adapter.go`
- `src/features/dead-letter-queue/infrastructure/ports/dead-letter-queue.repository.port.go`
- `src/features/distributed-tracing/contracts/distributed-tracing.types.go`
- `src/features/distributed-tracing/infrastructure/adapters/distributed-tracing.memory.repository.adapter.go`
- `src/features/distributed-tracing/infrastructure/adapters/distributed-tracing.postgres.repository.adapter.go`
- `src/features/distributed-tracing/infrastructure/ports/distributed-tracing.repository.port.go`
- `src/features/idempotency-keys/infrastructure/adapters/idempotency-keys.memory.repository.adapter.go`
- `src/features/inbox-deduplication/contracts/inbox-deduplication.types.go`
- `src/features/inbox-deduplication/domain/rules/inbox-deduplication.rules.go`
- `src/features/inbox-deduplication/index.go`
- `src/features/inbox-deduplication/infrastructure/adapters/inbox-deduplication.memory.repository.adapter.go`
- `src/features/inbox-deduplication/infrastructure/adapters/inbox-deduplication.postgres.repository.adapter.go`
- `src/features/inbox-deduplication/infrastructure/ports/inbox-deduplication.repository.port.go`
- `src/features/inbox-deduplication/service/inbox-deduplication.service.go`
- `src/features/manual-intervention/infrastructure/adapters/manual-intervention.memory.repository.adapter.go`
- `src/features/operational-dashboard/contracts/operational-dashboard.types.go`
- `src/features/operational-dashboard/infrastructure/adapters/operational-dashboard.memory.repository.adapter.go`
- `src/features/operational-dashboard/infrastructure/adapters/operational-dashboard.postgres.repository.adapter.go`
- `src/features/optimistic-concurrency-control/tests/optimistic-concurrency-control.scenario_test.go`
- `src/features/parallel-execution/infrastructure/adapters/parallel-execution.postgres.repository.adapter.go`
- `src/features/parallel-execution/service/parallel-execution.service.go`
- `src/features/retry-policies/contracts/retry-policies.types.go`
- `src/features/retry-policies/infrastructure/adapters/retry-policies.memory.repository.adapter.go`
- `src/features/retry-policies/infrastructure/adapters/retry-policies.postgres.repository.adapter.go`
- `src/features/retry-policies/infrastructure/ports/retry-policies.repository.port.go`
- `src/features/saga-orchestration/contracts/saga-orchestration.types.go`
- `src/features/saga-orchestration/domain/rules/saga-orchestration.rules.go`
- `src/features/saga-orchestration/infrastructure/adapters/saga-orchestration.repository.adapter.go`
- `src/features/sequential-execution/contracts/sequential-execution.types.go`
- `src/features/tenant-isolation/domain/rules/tenant-isolation.rules.go`
- `src/features/tenant-isolation/tests/tenant-isolation.rules_test.go`
- `src/features/transaction-query-api/contracts/transaction-query-api.schema.go`
- `src/features/transaction-query-api/contracts/transaction-query-api.types.go`
- `src/features/transaction-query-api/domain/rules/transaction-query-api.masking.rules.go`
- `src/features/transaction-query-api/domain/rules/transaction-query-api.pagination.rules.go`
- `src/features/transaction-query-api/domain/rules/transaction-query-api.validation.rules.go`
- `src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.memory.repository.adapter.go`
- `src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.postgres.view.repository.adapter.go`
- `src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.system.runtime.adapter.go`
- `src/features/transaction-query-api/service/transaction-query-api.service.go`
- `src/features/transaction-query-api/tests/transaction-query-api.edgecases_test.go`
- `src/features/transaction-state-machine/infrastructure/adapters/transaction-state-machine.postgres.repository.adapter.go`
- `src/features/transactional-outbox/infrastructure/adapters/outbox.memory.repository.adapter.go`
- `src/features/transactional-outbox/tests/outbox.kafka.integration_test.go`
- `src/features/transactional-outbox/tests/outbox.schema_test.go`
- `src/features/workflow-definitions/contracts/workflow-definitions.schema.go`
- `src/features/workflow-definitions/service/workflow-definitions.service.go`
- `src/features/workflow-versioning/index.go`
- `src/features/workflow-versioning/infrastructure/adapters/workflow-versioning.memory.repository.adapter.go`
- `src/infra/auth/middleware.go`
- `src/infra/chassis/chassis_hardening_test.go`
- `src/infra/config/database_config.go`
- `src/infra/database/checksums.go`
- `src/infra/database/migrator.go`
- `src/infra/observability/layers.go`
- `src/infra/observability/logger.go`
- `src/infra/observability/middleware.go`
- `src/infra/observability/redact.go`
- `src/infra/observability/tracing_layers_test.go`
- `src/shared/errors/application.error.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | sha256, Sum256, string, Map, NewReplacer, ... |
| `src/features/audit-trail/domain/rules/audit-trail.rules.go` | seqID, ComputeKeyedEventHash, tenantID, action, action, ... |
| `src/features/audit-trail/infrastructure/adapters/audit-trail.memory.repository.adapter.go` | tenantID, auditID, ctx, IsAuditIDChained, item |
| `src/features/audit-trail/tests/rules_test.go` | err, t, hash1, TestCanonicalEncodeRecord_DifferentiatesBoundaries, err, ... |
| `src/features/authentication-authorization/infrastructure/adapters/authentication-authorization.memory.repository.adapter.go` | spiffeID, GetAPIKeyByPrefix, HasReplayNonce, rec, tenantID, ... |
| `src/features/authentication-authorization/infrastructure/adapters/authentication-authorization.postgres.repository.adapter.go` | SaveAuthDecision, record, ctx, err |
| `src/features/authentication-authorization/service/authentication-authorization.service.go` | value, containsString, want, values |
| `src/features/compensation-engine/infrastructure/adapters/compensation.memory.repository.adapter.go` | sagaID, tenantID, p, GetCompensationPlan, pCopy |
| `src/features/compensation-engine/infrastructure/adapters/compensation.postgres.repository.adapter.go` | resBytes, UpdateStepOutcome, tenantID, res, errorMessage, ... |
| `src/features/compensation-retry/contracts/compensation-retry.types.go` | IsBreakerOpen, BusinessDeadline, Reason, DelayMillis, TenantID, ... |
| `src/features/compensation-retry/domain/machines/compensation-retry.machine.go` | NewCompensationRetryMachine, CompensationRetryMachine |
| `src/features/compensation-retry/infrastructure/adapters/compensation-retry.memory.repository.adapter.go` | lastError, nextRetryAt, PauseStepType, record, ctx, ... |
| `src/features/compensation-retry/infrastructure/adapters/compensation-retry.postgres.repository.adapter.go` | tenantID, res, lastError, stepID, err, ... |
| `src/features/compensation-retry/infrastructure/ports/compensation-retry.repository.port.go` | RepositoryPort |
| `src/features/compensation-retry/service/compensation-retry.service.go` | input, now, escalation, nextRetry, status, ... |
| `src/features/compensation-retry/tests/compensation-retry.integration_test.go` | svc, tenantID, now, TestIntegration_EvaluateService, closure@132, ... |
| `src/features/crash-recovery/domain/rules/crash-recovery.rules.go` | cleanBoot, cleanPod, cleanBoot, cleanPod, BuildIncarnationID, ... |
| `src/features/crash-recovery/infrastructure/adapters/crash-recovery.postgres.repository.adapter.go` | affected, RenewHeartbeat, tenantID, incarnationID, sagaID, ... |
| `src/features/crash-recovery/tests/crash-recovery.rules_test.go` | closure@39, tc, TestIncarnationIDGeneration, t, testCases |
| `src/features/dead-letter-queue/contracts/dead-letter-queue.types.go` | DispositionType |
| `src/features/dead-letter-queue/infrastructure/adapters/dead-letter-queue.idempotency.ledger.adapter.go` | state, found, idempotencyKey, FindExecutionState, tenantID |
| `src/features/dead-letter-queue/infrastructure/adapters/dead-letter-queue.memory.repository.adapter.go` | stepType, mu, secondApproverID, expectedVersion, records, ... |
| `src/features/dead-letter-queue/infrastructure/adapters/dead-letter-queue.postgres.repository.adapter.go` | err, err, evidenceRef, dispositionReason, retEvidence, ... |
| `src/features/dead-letter-queue/infrastructure/ports/dead-letter-queue.repository.port.go` | RepositoryPort |
| `src/features/distributed-tracing/contracts/distributed-tracing.types.go` | TargetValue, PublicID, ExternalID, DeepTargetType, CreatedAt, ... |
| `src/features/distributed-tracing/infrastructure/adapters/distributed-tracing.memory.repository.adapter.go` | results, tenantID, s, traceID, targetType, ... |
| `src/features/distributed-tracing/infrastructure/adapters/distributed-tracing.postgres.repository.adapter.go` | row, targetValue, ctx, db, sagaID, ... |
| `src/features/distributed-tracing/infrastructure/ports/distributed-tracing.repository.port.go` | TracingRepositoryPort |
| `src/features/idempotency-keys/infrastructure/adapters/idempotency-keys.memory.repository.adapter.go` | k, rec, rec, resourceRef, MemoryIdempotencyRepositoryAdapter, ... |
| `src/features/inbox-deduplication/contracts/inbox-deduplication.types.go` | InboxMessageStatus |
| `src/features/inbox-deduplication/domain/rules/inbox-deduplication.rules.go` | storedHash, incomingHash, IsSafeDuplicate, incomingHash, IsIntegrityMismatch, ... |
| `src/features/inbox-deduplication/index.go` | db, PostgresAdapter, NewPostgresAdapter |
| `src/features/inbox-deduplication/infrastructure/adapters/inbox-deduplication.memory.repository.adapter.go` | mu, MarkQuarantined, GetInboxRecord, records, ctx, ... |
| `src/features/inbox-deduplication/infrastructure/adapters/inbox-deduplication.postgres.repository.adapter.go` | res, err, handlerName, GetInboxRecord, row, ... |
| `src/features/inbox-deduplication/infrastructure/ports/inbox-deduplication.repository.port.go` | InboxDeduplicationRepositoryPort |
| `src/features/inbox-deduplication/service/inbox-deduplication.service.go` | closure@109, GetRecord, tenantID, handlerGen, handlerName, ... |
| `src/features/manual-intervention/infrastructure/adapters/manual-intervention.memory.repository.adapter.go` | result, tenantID, ListAuditRecordsByOperator, ctx, result, ... |
| `src/features/operational-dashboard/contracts/operational-dashboard.types.go` | ActionType, VisualState, ActionStatus, ScopeType, SessionStatus |
| `src/features/operational-dashboard/infrastructure/adapters/operational-dashboard.memory.repository.adapter.go` | sagaID, GetSagaStateSnapshot, ctx, ok, tenantID, ... |
| `src/features/operational-dashboard/infrastructure/adapters/operational-dashboard.postgres.repository.adapter.go` | session, statusStr, tenantID, ctx, GetStreamSession, ... |
| `src/features/optimistic-concurrency-control/tests/optimistic-concurrency-control.scenario_test.go` | itoa, value, encoded |
| `src/features/parallel-execution/infrastructure/adapters/parallel-execution.postgres.repository.adapter.go` | succeededCount, group, outBytes, UpdateGroupCAS, PostgresParallelExecutionRepositoryAdapter, ... |
| `src/features/parallel-execution/service/parallel-execution.service.go` | ctx, command, groupID, sagaID, tenantID, ... |
| `src/features/retry-policies/contracts/retry-policies.types.go` | BackoffAlgorithm |
| `src/features/retry-policies/infrastructure/adapters/retry-policies.memory.repository.adapter.go` | pCopy, policyName, k, nextAttempt, delayMillis, ... |
| `src/features/retry-policies/infrastructure/adapters/retry-policies.postgres.repository.adapter.go` | extID, id, corrID, row, db, ... |
| `src/features/retry-policies/infrastructure/ports/retry-policies.repository.port.go` | RepositoryPort |
| `src/features/saga-orchestration/contracts/saga-orchestration.types.go` | payload, ComputePayloadHash, err, hash, raw |
| `src/features/saga-orchestration/domain/rules/saga-orchestration.rules.go` | DeriveForwardIdempotencyKey, stepID, sagaID |
| `src/features/saga-orchestration/infrastructure/adapters/saga-orchestration.repository.adapter.go` | instance, tenantID, externalID, ctx, GetSagaByExternalID, ... |
| `src/features/sequential-execution/contracts/sequential-execution.types.go` | err, bytes, payload, hash, ComputePayloadHash |
| `src/features/tenant-isolation/domain/rules/tenant-isolation.rules.go` | verifiedMemberships, IsCrossTenantReference, principalTenantID, buildMembershipSet, referencedTenantID, ... |
| `src/features/tenant-isolation/tests/tenant-isolation.rules_test.go` | t, TestIsCrossTenantReference |
| `src/features/transaction-query-api/contracts/transaction-query-api.schema.go` | rest, firstMatch, matched |
| `src/features/transaction-query-api/contracts/transaction-query-api.types.go` | MaskRule |
| `src/features/transaction-query-api/domain/rules/transaction-query-api.masking.rules.go` | local, cleaned, business, closure@46, rule, ... |
| `src/features/transaction-query-api/domain/rules/transaction-query-api.pagination.rules.go` | HashTimelineQuery, payload, HashQuery, tenantID, registryVersion, ... |
| `src/features/transaction-query-api/domain/rules/transaction-query-api.validation.rules.go` | encoded, marshalCanonical, node |
| `src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.memory.repository.adapter.go` | ok, tenantID, ctx, fields, row, ... |
| `src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.postgres.view.repository.adapter.go` | tenantID, err, publicID, escapeLikePrefix, fields, ... |
| `src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.system.runtime.adapter.go` | SignToken, encoded, payload, purpose |
| `src/features/transaction-query-api/service/transaction-query-api.service.go` | CreateConsistencyToken, token, transactionID, minSequence, tenantID |
| `src/features/transaction-query-api/tests/transaction-query-api.edgecases_test.go` | searchBody, limit |
| `src/features/transaction-state-machine/infrastructure/adapters/transaction-state-machine.postgres.repository.adapter.go` | tenantID, reason, err, now, fromState, ... |
| `src/features/transactional-outbox/infrastructure/adapters/outbox.memory.repository.adapter.go` | cpy, input, eventIDs, ok, ConfirmPublishedBatch, ... |
| `src/features/transactional-outbox/tests/outbox.kafka.integration_test.go` | known, partitionOfKey, messages, lastIndex, message, ... |
| `src/features/transactional-outbox/tests/outbox.schema_test.go` | key, validOutboxInput, sagaID |
| `src/features/workflow-definitions/contracts/workflow-definitions.schema.go` | err, canonicalData, ComputeSpecHash, name, steps, ... |
| `src/features/workflow-definitions/service/workflow-definitions.service.go` | res, stringsReplaceAll, res, new, res, ... |
| `src/features/workflow-versioning/index.go` | ValidateMakerChecker, approverID, proposerID |
| `src/features/workflow-versioning/infrastructure/adapters/workflow-versioning.memory.repository.adapter.go` | workflowName, GetEntityCohort, ctx, tenantID, cohort, ... |
| `src/infra/auth/middleware.go` | value, raw, jsonStringEquals, want |
| `src/infra/chassis/chassis_hardening_test.go` | mustQuote, encoded, text |
| `src/infra/config/database_config.go` | quoteDSNValue, value, escaped |
| `src/infra/database/checksums.go` | digest, content, FileChecksum |
| `src/infra/database/migrator.go` | ctx, file, db, content, err, ... |
| `src/infra/observability/layers.go` | spans, code, span, annotateTransportError, message |
| `src/infra/observability/logger.go` | Any, key, val |
| `src/infra/observability/middleware.go` | envelope, body, extractErrorEnvelope |
| `src/infra/observability/redact.go` | raw, rule, SanitizeText, cleaned, cleaned, ... |
| `src/infra/observability/tracing_layers_test.go` | cases, t, location, tc, TestLayerFromPath |
| `src/shared/errors/application.error.go` | NewTenantRejectedError, message, canonicalCode |

## Entry Points

- `src/features/transaction-state-machine/infrastructure/adapters/transaction-state-machine.postgres.repository.adapter.go::PostgresTransactionStateMachineRepositoryAdapter.UpdateStateCAS`

## Connected Communities

- **domain/rules +54 dirs** (91 cross-edges)
- **infrastructure/adapters +43 dirs** (61 cross-edges)
- **infrastructure/adapters +17 dirs** (21 cross-edges)
- **workflow-definitions/tests +21 dirs** (21 cross-edges)
- **infra/observability +20 dirs** (15 cross-edges)
- **distributed-tracing/tests +16 dirs** (15 cross-edges)
- **dead-letter-queue/tests +28 dirs** (15 cross-edges)
- **infra/observability +38 dirs** (12 cross-edges)
- **infra/observability +23 dirs** (6 cross-edges)
- **domain/rules +29 dirs** (6 cross-edges)
- **workflow-definitions/tests +34 dirs** (6 cross-edges)
- **infrastructure/adapters +18 dirs** (6 cross-edges)
- **infrastructure/adapters +20 dirs** (4 cross-edges)
- **. +10 dirs** (4 cross-edges)
- **v1/handlers +42 dirs** (3 cross-edges)
- **infrastructure/adapters +3 dirs** (3 cross-edges)
- **. +4 dirs · Write** (3 cross-edges)
- **tenant-isolation/service +9 dirs** (3 cross-edges)
- **infra/chassis +4 dirs** (2 cross-edges)
- **features/compensation-retry · DetermineEscalation** (1 cross-edges)
- **infrastructure/adapters +12 dirs** (1 cross-edges)
- **. +2 dirs · TestVerifier_RejectsAttackTokens** (1 cross-edges)
- **. +4 dirs · As** (1 cross-edges)
- **infra/observability +2 dirs** (1 cross-edges)
- **infra/observability +1 dirs** (1 cross-edges)
- **tenant-isolation/tests +3 dirs** (1 cross-edges)
- **. +4 dirs · Evaluate5LayerAuthorization** (1 cross-edges)
- **. +3 dirs · ParseRetryAfter** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-205")
explore(operation:"context", task:"understand infra/observability +61 dirs", format:"gcx")
relations(operation:"usages", target:{symbol:"src/features/transaction-state-machine/infrastructure/adapters/transaction-state-machine.postgres.repository.adapter.go::PostgresTransactionStateMachineRepositoryAdapter.UpdateStateCAS"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
