---
name: gortex-infrastructure-adapters-43-dirs
description: "Work in the infrastructure/adapters +43 dirs area — 1094 symbols across 47 files (62% cohesion)"
---

# infrastructure/adapters +43 dirs

1094 symbols | 47 files | 62% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `src/features/audit-trail/contracts/audit-trail.types.go`
- `src/features/audit-trail/infrastructure/adapters/audit-trail.postgres.repository.adapter.go`
- `src/features/authentication-authorization/contracts/authentication-authorization.types.go`
- `src/features/authentication-authorization/infrastructure/adapters/authentication-authorization.memory.repository.adapter.go`
- `src/features/authentication-authorization/infrastructure/adapters/authentication-authorization.postgres.repository.adapter.go`
- `src/features/authentication-authorization/infrastructure/ports/authentication-authorization.repository.port.go`
- `src/features/compensation-engine/infrastructure/adapters/compensation.postgres.repository.adapter.go`
- `src/features/crash-recovery/infrastructure/adapters/crash-recovery.postgres.repository.adapter.go`
- `src/features/dead-letter-queue/infrastructure/adapters/dead-letter-queue.postgres.repository.adapter.go`
- `src/features/distributed-tracing/contracts/distributed-tracing.types.go`
- `src/features/distributed-tracing/infrastructure/adapters/distributed-tracing.postgres.repository.adapter.go`
- `src/features/fencing-tokens/infrastructure/adapters/fencing-tokens.postgres.repository.adapter.go`
- `src/features/idempotency-keys/contracts/idempotency-keys.types.go`
- `src/features/idempotency-keys/infrastructure/adapters/idempotency-keys.postgres.repository.adapter.go`
- `src/features/idempotency-keys/infrastructure/ports/idempotency-keys.repository.port.go`
- `src/features/inbox-deduplication/infrastructure/adapters/inbox-deduplication.postgres.repository.adapter.go`
- `src/features/manual-intervention/contracts/manual-intervention.types.go`
- `src/features/manual-intervention/infrastructure/adapters/manual-intervention.postgres.repository.adapter.go`
- `src/features/manual-intervention/infrastructure/ports/manual-intervention.repository.port.go`
- `src/features/operational-dashboard/infrastructure/adapters/operational-dashboard.postgres.repository.adapter.go`
- `src/features/optimistic-concurrency-control/infrastructure/adapters/optimistic-concurrency-control.postgres.repository.adapter.go`
- `src/features/parallel-execution/contracts/parallel-execution.types.go`
- `src/features/parallel-execution/infrastructure/adapters/parallel-execution.postgres.repository.adapter.go`
- `src/features/reconciliation-engine/infrastructure/adapters/reconciliation-engine.postgres.repository.adapter.go`
- `src/features/reconciliation-engine/infrastructure/ports/reconciliation-engine.repository.port.go`
- `src/features/saga-orchestration/domain/rules/circuit_breaker.go`
- `src/features/saga-orchestration/infrastructure/adapters/saga-orchestration.dispatcher.adapter.go`
- `src/features/saga-orchestration/infrastructure/adapters/saga-orchestration.postgres.repository.adapter.go`
- `src/features/saga-orchestration/tests/saga_resilience_test.go`
- `src/features/scheduled-execution/infrastructure/adapters/scheduled-execution.postgres.repository.adapter.go`
- `src/features/sequential-execution/infrastructure/adapters/sequential-execution.postgres.repository.adapter.go`
- `src/features/tenant-isolation/infrastructure/adapters/tenant-isolation.system.runtime.adapter.go`
- `src/features/tenant-isolation/infrastructure/ports/tenant-isolation.repository.port.go`
- `src/features/transaction-query-api/index.go`
- `src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.system.runtime.adapter.go`
- `src/features/transaction-query-api/infrastructure/ports/transaction-query-api.repository.port.go`
- `src/features/transaction-query-api/service/transaction-query-api.pipeline.service.go`
- `src/features/transactional-outbox/contracts/outbox.types.go`
- `src/features/transactional-outbox/infrastructure/adapters/outbox.kafka.publisher.adapter.go`
- `src/features/transactional-outbox/infrastructure/adapters/outbox.postgres.repository.adapter.go`
- `src/features/transactional-outbox/tests/outbox.postgres.integration_test.go`
- `src/features/workflow-definitions/infrastructure/adapters/workflow-definitions.postgres.repository.adapter.go`
- `src/features/workflow-versioning/contracts/workflow-versioning.types.go`
- `src/features/workflow-versioning/infrastructure/adapters/workflow-versioning.postgres.repository.adapter.go`
- `src/infra/observability/sqltrace.go`
- `src/shared/errors/application.error.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | NewGCM, NewCipher, Unmarshal, aes, cipher, ... |
| `src/features/audit-trail/contracts/audit-trail.types.go` | ExternalID, Resolved, Source, PublicID, TenantID, ... |
| `src/features/audit-trail/infrastructure/adapters/audit-trail.postgres.repository.adapter.go` | err, record, GetLatestCheckpoint, payloadBytes, err, ... |
| `src/features/authentication-authorization/contracts/authentication-authorization.types.go` | RiskLevel, CallerType, AuthDecision, APIKeyStatus |
| `src/features/authentication-authorization/infrastructure/adapters/authentication-authorization.memory.repository.adapter.go` | ctx, i, status, UpdateAPIKeyStatus, tenantID, ... |
| `src/features/authentication-authorization/infrastructure/adapters/authentication-authorization.postgres.repository.adapter.go` | err, row, err, results, AuthPostgresRepositoryAdapter, ... |
| `src/features/authentication-authorization/infrastructure/ports/authentication-authorization.repository.port.go` | AuthRepositoryPort |
| `src/features/compensation-engine/infrastructure/adapters/compensation.postgres.repository.adapter.go` | newState, err, compBytes, db, err, ... |
| `src/features/crash-recovery/infrastructure/adapters/crash-recovery.postgres.repository.adapter.go` | err, outBytes, err, ctx, err, ... |
| `src/features/dead-letter-queue/infrastructure/adapters/dead-letter-queue.postgres.repository.adapter.go` | tx, correctiveAttemptID, inserted, pause, record, ... |
| `src/features/distributed-tracing/contracts/distributed-tracing.types.go` | ID, IsVIP, SamplingRuleRecord, Enabled, CreatedAt, ... |
| `src/features/distributed-tracing/infrastructure/adapters/distributed-tracing.postgres.repository.adapter.go` | GetSamplingRule, criteriaBytes, eventsBytes, ctx, SaveSamplingRule, ... |
| `src/features/fencing-tokens/infrastructure/adapters/fencing-tokens.postgres.repository.adapter.go` | GetAudits, err, audits, audit, tenantID, ... |
| `src/features/idempotency-keys/contracts/idempotency-keys.types.go` | IdempotencyState |
| `src/features/idempotency-keys/infrastructure/adapters/idempotency-keys.postgres.repository.adapter.go` | newToken, PostgresIdempotencyRepositoryAdapter, val, err, headersBytes, ... |
| `src/features/idempotency-keys/infrastructure/ports/idempotency-keys.repository.port.go` | RepositoryPort |
| `src/features/inbox-deduplication/infrastructure/adapters/inbox-deduplication.postgres.repository.adapter.go` | InsertInboxRecord, err, msg, err, ctx, ... |
| `src/features/manual-intervention/contracts/manual-intervention.types.go` | Reason, PublicID, Source, ApprovalTicketID, TenantID, ... |
| `src/features/manual-intervention/infrastructure/adapters/manual-intervention.postgres.repository.adapter.go` | tenantID, results, sagaID, ctx, SaveAuditRecord, ... |
| `src/features/manual-intervention/infrastructure/ports/manual-intervention.repository.port.go` | ManualInterventionRepositoryPort |
| `src/features/operational-dashboard/infrastructure/adapters/operational-dashboard.postgres.repository.adapter.go` | ctx, audit, err, s, snapshot, ... |
| `src/features/optimistic-concurrency-control/infrastructure/adapters/optimistic-concurrency-control.postgres.repository.adapter.go` | diagUpdatedAt, outboxPubID, err, diagTenantID, cause, ... |
| `src/features/parallel-execution/contracts/parallel-execution.types.go` | BranchState, BranchRole, JoinPolicy, BranchEffectType, GroupState |
| `src/features/parallel-execution/infrastructure/adapters/parallel-execution.postgres.repository.adapter.go` | err, b, stateStr, groupID, policyStr, ... |
| `src/features/reconciliation-engine/infrastructure/adapters/reconciliation-engine.postgres.repository.adapter.go` | status, id, anomaly, ListAnomalies, tenantID, ... |
| `src/features/reconciliation-engine/infrastructure/ports/reconciliation-engine.repository.port.go` | ReconciliationRepositoryPort |
| `src/features/saga-orchestration/domain/rules/circuit_breaker.go` | err, CircuitState, now, GetState, AcquirePermission, ... |
| `src/features/saga-orchestration/infrastructure/adapters/saga-orchestration.dispatcher.adapter.go` | v, output, err, Error, k, ... |
| `src/features/saga-orchestration/infrastructure/adapters/saga-orchestration.postgres.repository.adapter.go` | tenantID, id, initPayloadJSON, id, ReleaseLease, ... |
| `src/features/saga-orchestration/tests/saga_resilience_test.go` | TestSagaService_CircuitBreakerBlocksCascadingFailures, err, cb, err, err, ... |
| `src/features/scheduled-execution/infrastructure/adapters/scheduled-execution.postgres.repository.adapter.go` | ctx, ListDueSchedules, ctx, ctx, scheduleID, ... |
| `src/features/sequential-execution/infrastructure/adapters/sequential-execution.postgres.repository.adapter.go` | e, scanErr, rows, sagaID, valBytes, ... |
| `src/features/tenant-isolation/infrastructure/adapters/tenant-isolation.system.runtime.adapter.go` | err, id, NewID, SystemRuntimeAdapter |
| `src/features/tenant-isolation/infrastructure/ports/tenant-isolation.repository.port.go` | IDGeneratorPort, ClockPort |
| `src/features/transaction-query-api/index.go` | keys, NewSystemRuntimeAdapter |
| `src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.system.runtime.adapter.go` | ExportKey, err, err, err, aead, ... |
| `src/features/transaction-query-api/infrastructure/ports/transaction-query-api.repository.port.go` | ClockPort, IDGeneratorPort, CipherPort, BlindIndexPort, TokenSignerPort |
| `src/features/transaction-query-api/service/transaction-query-api.pipeline.service.go` | CreateCursor, payload, base, prepared, last, ... |
| `src/features/transactional-outbox/contracts/outbox.types.go` | ConfirmOutboxPublishInput, EventID, WorkerID, TenantID |
| `src/features/transactional-outbox/infrastructure/adapters/outbox.kafka.publisher.adapter.go` | k, kafkaHeaders, v, valBytes, partitionKey, ... |
| `src/features/transactional-outbox/infrastructure/adapters/outbox.postgres.repository.adapter.go` | target, ctx, eventID, tx, reason, ... |
| `src/features/transactional-outbox/tests/outbox.postgres.integration_test.go` | err, TestPostgresOutbox_AdapterRejectsInvalidKeyBeforeDatabase, txReal, event, confirmInput, ... |
| `src/features/workflow-definitions/infrastructure/adapters/workflow-definitions.postgres.repository.adapter.go` | err, PostgresWorkflowDefinitionsRepositoryAdapter, Save, err, row, ... |
| `src/features/workflow-versioning/contracts/workflow-versioning.types.go` | MigrationStatus |
| `src/features/workflow-versioning/infrastructure/adapters/workflow-versioning.postgres.repository.adapter.go` | InsertMigration, err, tenantID, ctx, err, ... |
| `src/infra/observability/sqltrace.go` | base, options, Open, beginner, Commit, ... |
| `src/shared/errors/application.error.go` | NewInternalError, message |

## Entry Points

- `src/features/saga-orchestration/infrastructure/adapters/saga-orchestration.postgres.repository.adapter.go::PostgresSagaRepositoryAdapter.CreateSaga`
- `src/features/workflow-definitions/infrastructure/adapters/workflow-definitions.postgres.repository.adapter.go::PostgresWorkflowDefinitionsRepositoryAdapter.Save`
- `src/features/dead-letter-queue/infrastructure/adapters/dead-letter-queue.postgres.repository.adapter.go::PostgresDeadLetterRepositoryAdapter.AdmitAtomic`
- `src/features/idempotency-keys/infrastructure/adapters/idempotency-keys.postgres.repository.adapter.go::PostgresIdempotencyRepositoryAdapter.CommitOutcome`
- `src/features/transactional-outbox/tests/outbox.postgres.integration_test.go::TestPostgresOutboxAdapter_RealDatabaseInvariants`

## Connected Communities

- **domain/rules +54 dirs** (96 cross-edges)
- **infra/observability +61 dirs** (31 cross-edges)
- **infra/config +20 dirs** (25 cross-edges)
- **domain/rules +29 dirs** (23 cross-edges)
- **infrastructure/adapters +12 dirs** (21 cross-edges)
- **infra/observability +38 dirs** (20 cross-edges)
- **workflow-definitions/tests +21 dirs** (15 cross-edges)
- **distributed-tracing/tests +16 dirs** (15 cross-edges)
- **infrastructure/adapters +18 dirs** (14 cross-edges)
- **dead-letter-queue/tests +28 dirs** (12 cross-edges)
- **infra/observability +20 dirs** (12 cross-edges)
- **infrastructure/adapters +17 dirs** (11 cross-edges)
- **infra/observability +1 dirs** (8 cross-edges)
- **workflow-definitions/tests +34 dirs** (8 cross-edges)
- **tenant-isolation/service +9 dirs** (4 cross-edges)
- **transactional-outbox/tests · TestPostgresOutbox_PartitionKey… · outbox.postgres.integration_test (34)** (2 cross-edges)
- **. +1 dirs · normalizeEndpoint** (2 cross-edges)
- **. +10 dirs** (2 cross-edges)
- **chaos +1 dirs** (2 cross-edges)
- **. +3 dirs · withIdentityHeaders** (1 cross-edges)
- **features · CanTransitionOutboxStatus** (1 cross-edges)
- **. +2 dirs · writeError · . · dead-letter-queue.handler** (1 cross-edges)
- **tenant-isolation/tests +3 dirs** (1 cross-edges)
- **domain/rules +3 dirs · FormatExportCell** (1 cross-edges)
- **infra/observability · QueryContext** (1 cross-edges)
- **. +6 dirs** (1 cross-edges)
- **transaction-query-api/contracts +2 dirs** (1 cross-edges)
- **domain/rules · ActionCircuitBreaker** (1 cross-edges)
- **features/idempotency-keys · IdempotencyRecord** (1 cross-edges)
- **. +4 dirs · As** (1 cross-edges)
- **infrastructure/adapters +25 dirs** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-426")
explore(operation:"context", task:"understand infrastructure/adapters +43 dirs", format:"gcx")
relations(operation:"usages", target:{symbol:"src/features/saga-orchestration/infrastructure/adapters/saga-orchestration.postgres.repository.adapter.go::PostgresSagaRepositoryAdapter.CreateSaga"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
