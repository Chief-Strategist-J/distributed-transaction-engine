---
name: gortex-domain-rules-29-dirs
description: "Work in the domain/rules +29 dirs area — 689 symbols across 38 files (68% cohesion)"
---

# domain/rules +29 dirs

689 symbols | 38 files | 68% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `external-call::dep:github.com/lib/pq`
- `src/features/audit-trail/contracts/audit-trail.types.go`
- `src/features/audit-trail/infrastructure/adapters/audit-trail.memory.repository.adapter.go`
- `src/features/audit-trail/infrastructure/ports/audit-trail.repository.port.go`
- `src/features/authentication-authorization/contracts/authentication-authorization.types.go`
- `src/features/authentication-authorization/infrastructure/adapters/authentication-authorization.memory.repository.adapter.go`
- `src/features/authentication-authorization/infrastructure/adapters/authentication-authorization.postgres.repository.adapter.go`
- `src/features/distributed-tracing/infrastructure/adapters/distributed-tracing.memory.repository.adapter.go`
- `src/features/fencing-tokens/infrastructure/adapters/fencing-tokens.memory.repository.adapter.go`
- `src/features/manual-intervention/infrastructure/adapters/manual-intervention.memory.repository.adapter.go`
- `src/features/operational-dashboard/infrastructure/adapters/operational-dashboard.memory.repository.adapter.go`
- `src/features/parallel-execution/domain/machines/parallel-execution.machine.go`
- `src/features/parallel-execution/infrastructure/adapters/parallel-execution.memory.repository.adapter.go`
- `src/features/parallel-execution/infrastructure/ports/parallel-execution.repository.port.go`
- `src/features/parallel-execution/service/parallel-execution.service.go`
- `src/features/parallel-execution/tests/parallel-execution.scenario_test.go`
- `src/features/saga-orchestration/tests/saga_execution_service_test.go`
- `src/features/tenant-isolation/infrastructure/adapters/tenant-isolation.postgres.repository.adapter.go`
- `src/features/tenant-isolation/tests/tenant-isolation.postgres.integration_test.go`
- `src/features/transaction-query-api/contracts/transaction-query-api.types.go`
- `src/features/transaction-query-api/domain/rules/transaction-query-api.authorization.rules.go`
- `src/features/transaction-query-api/domain/rules/transaction-query-api.masking.rules.go`
- `src/features/transaction-query-api/domain/rules/transaction-query-api.registry.rules.go`
- `src/features/transaction-query-api/domain/rules/transaction-query-api.validation.rules.go`
- `src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.memory.repository.adapter.go`
- `src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.postgres.search.repository.adapter.go`
- `src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.postgres.view.repository.adapter.go`
- `src/features/transaction-query-api/infrastructure/queries/transaction-query-api.sql.queries.go`
- `src/features/transaction-query-api/service/transaction-query-api.pipeline.service.go`
- `src/features/transactional-outbox/infrastructure/adapters/outbox.kafka.publisher.adapter.go`
- `src/features/transactional-outbox/infrastructure/ports/outbox.repository.port.go`
- `src/features/transactional-outbox/tests/outbox.scenario_test.go`
- `src/infra/auth/verifier.go`
- `src/infra/config/config_test.go`
- `src/infra/config/database_config.go`
- `src/infra/messaging/messaging_test.go`
- `src/infra/messaging/reconcile.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | context, AddInt32, atomic, Sprint, Fields, ... |
| `external-call::dep:github.com/lib/pq` | github.com/lib/pq |
| `src/features/audit-trail/contracts/audit-trail.types.go` | OccurredAt, SegmentID, ActorIP, ExternalID, VerifiedBy, ... |
| `src/features/audit-trail/infrastructure/adapters/audit-trail.memory.repository.adapter.go` | quarantine, ctx, GetEventsBySegment, limit, ctx, ... |
| `src/features/audit-trail/infrastructure/ports/audit-trail.repository.port.go` | AuditTrailRepositoryPort |
| `src/features/authentication-authorization/contracts/authentication-authorization.types.go` | ServiceIdentityRecord, AllowedMethods, ID, CreatedAt, RevocationRecord, ... |
| `src/features/authentication-authorization/infrastructure/adapters/authentication-authorization.memory.repository.adapter.go` | apiKeys, SaveReplayNonce, revocations, record, record, ... |
| `src/features/authentication-authorization/infrastructure/adapters/authentication-authorization.postgres.repository.adapter.go` | err, SaveServiceIdentity, ctx, record |
| `src/features/distributed-tracing/infrastructure/adapters/distributed-tracing.memory.repository.adapter.go` | record, SaveSpan, ctx, ctx, SaveDeepSession, ... |
| `src/features/fencing-tokens/infrastructure/adapters/fencing-tokens.memory.repository.adapter.go` | audit, RecordAudit, ctx |
| `src/features/manual-intervention/infrastructure/adapters/manual-intervention.memory.repository.adapter.go` | ctx, SaveAuditRecord, record |
| `src/features/operational-dashboard/infrastructure/adapters/operational-dashboard.memory.repository.adapter.go` | ctx, RecordAuditEvent, audit |
| `src/features/parallel-execution/domain/machines/parallel-execution.machine.go` | cmds, Commands, GroupState, Type, quorumCount, ... |
| `src/features/parallel-execution/infrastructure/adapters/parallel-execution.memory.repository.adapter.go` | Compensated, branchID, branchID, Cancelled, Dispatched, ... |
| `src/features/parallel-execution/infrastructure/ports/parallel-execution.repository.port.go` | ParallelDispatcherPort |
| `src/features/parallel-execution/service/parallel-execution.service.go` | commands, sagaID, runGroupCommands, running, failures, ... |
| `src/features/parallel-execution/tests/parallel-execution.scenario_test.go` | branchID, DispatchBranch, current, failure, branchID, ... |
| `src/features/saga-orchestration/tests/saga_execution_service_test.go` | idempotencyKey, input, ctx, input, stepDef, ... |
| `src/features/tenant-isolation/infrastructure/adapters/tenant-isolation.postgres.repository.adapter.go` | name, names, names, ListRegisteredConstraintNames |
| `src/features/tenant-isolation/tests/tenant-isolation.postgres.integration_test.go` | TestPostgresMachineMatchesTransitionTable, stored, from, to, err, ... |
| `src/features/transaction-query-api/contracts/transaction-query-api.types.go` | Keys, FieldUsageKind, Last, KeysetPosition |
| `src/features/transaction-query-api/domain/rules/transaction-query-api.authorization.rules.go` | known, class, usage, class, ClassesTouched, ... |
| `src/features/transaction-query-api/domain/rules/transaction-query-api.masking.rules.go` | principal, definition, seen, DefaultProjection, defaults, ... |
| `src/features/transaction-query-api/domain/rules/transaction-query-api.registry.rules.go` | sorted, key, sortedKeys, source, keys, ... |
| `src/features/transaction-query-api/domain/rules/transaction-query-api.validation.rules.go` | use, warnings, definition, state, warnings, ... |
| `src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.memory.repository.adapter.go` | event, sagaID, tenantID, ctx, key, ... |
| `src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.postgres.search.repository.adapter.go` | builder, scope, compileSearchList, where, err, ... |
| `src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.postgres.view.repository.adapter.go` | CompileAggregateQuery, expressions, builder, field, result, ... |
| `src/features/transaction-query-api/infrastructure/queries/transaction-query-api.sql.queries.go` | ColumnKind, Operand, ColumnSpec, Expression, Kind |
| `src/features/transaction-query-api/service/transaction-query-api.pipeline.service.go` | state, stepEntitle, uses, fields, err |
| `src/features/transactional-outbox/infrastructure/adapters/outbox.kafka.publisher.adapter.go` | headers, topic, Messages, index, ctx, ... |
| `src/features/transactional-outbox/infrastructure/ports/outbox.repository.port.go` | KafkaPublisherPort |
| `src/features/transactional-outbox/tests/outbox.scenario_test.go` | ctx, PublishMessage, PublishBatch, index, headers, ... |
| `src/infra/auth/verifier.go` | parsed, mergeScopes, scope, seen, merged, ... |
| `src/infra/config/config_test.go` | TestDatabaseDSN_QuotesEveryValueSoCredentialsCannotInjectParameters, t, want, got, cfg |
| `src/infra/config/database_config.go` | pairs, pair, pairs, parts, DSN, ... |
| `src/infra/messaging/messaging_test.go` | TestRepositoryManifestIsValidAndTheLockMatchesIt, declared, topic, raw, err, ... |
| `src/infra/messaging/reconcile.go` | count, found, classify, partitions, topic, ... |

## Entry Points

- `src/features/parallel-execution/tests/parallel-execution.scenario_test.go::scriptedDispatcher.DispatchBranch`

## Connected Communities

- **domain/rules +54 dirs** (38 cross-edges)
- **infra/observability +38 dirs** (34 cross-edges)
- **workflow-definitions/tests +34 dirs** (32 cross-edges)
- **transaction-query-api/contracts +4 dirs** (9 cross-edges)
- **infrastructure/adapters +43 dirs** (8 cross-edges)
- **infra/observability +61 dirs** (7 cross-edges)
- **features/transaction-query-api · mapViewError** (4 cross-edges)
- **domain/rules +3 dirs · queryError** (3 cross-edges)
- **workflow-definitions/tests +21 dirs** (3 cross-edges)
- **. +3 dirs · TestSchema_LimitRangeErrorShape** (2 cross-edges)
- **infra/observability +20 dirs** (2 cross-edges)
- **. +6 dirs** (2 cross-edges)
- **infra/config +20 dirs** (2 cross-edges)
- **infrastructure/adapters** (1 cross-edges)
- **features/parallel-execution · EvaluateJoinPolicy** (1 cross-edges)
- **infra/messaging · LoadManifest** (1 cross-edges)
- **tenant-isolation/service +9 dirs** (1 cross-edges)
- **features/transaction-query-api · inTenantTransaction** (1 cross-edges)
- **features/transaction-query-api · HasEntitlement** (1 cross-edges)
- **distributed-tracing/tests +16 dirs** (1 cross-edges)
- **. +1 dirs · newScanTarget** (1 cross-edges)
- **features/parallel-execution · ParallelBranchInstance** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-370")
explore(operation:"context", task:"understand domain/rules +29 dirs", format:"gcx")
relations(operation:"usages", target:{symbol:"src/features/parallel-execution/tests/parallel-execution.scenario_test.go::scriptedDispatcher.DispatchBranch"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
