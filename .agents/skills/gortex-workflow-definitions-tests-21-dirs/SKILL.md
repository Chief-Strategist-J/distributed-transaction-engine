---
name: gortex-workflow-definitions-tests-21-dirs
description: "Work in the workflow-definitions/tests +21 dirs area — 473 symbols across 24 files (61% cohesion)"
---

# workflow-definitions/tests +21 dirs

473 symbols | 24 files | 61% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `src/api/rest/v1/handlers/operational-dashboard.handler.go`
- `src/features/authentication-authorization/domain/rules/authentication-authorization.rules.go`
- `src/features/compensation-engine/tests/compensation.postgres.integration_test.go`
- `src/features/compensation-retry/infrastructure/adapters/compensation-retry.postgres.repository.adapter.go`
- `src/features/compensation-retry/service/compensation-retry.service.go`
- `src/features/dead-letter-queue/infrastructure/adapters/dead-letter-queue.memory.repository.adapter.go`
- `src/features/fencing-tokens/infrastructure/adapters/fencing-tokens.memory.repository.adapter.go`
- `src/features/inbox-deduplication/infrastructure/adapters/inbox-deduplication.memory.repository.adapter.go`
- `src/features/operational-dashboard/contracts/operational-dashboard.types.go`
- `src/features/operational-dashboard/service/operational-dashboard.service.go`
- `src/features/retry-policies/infrastructure/adapters/retry-policies.memory.repository.adapter.go`
- `src/features/scheduled-execution/infrastructure/adapters/scheduled-execution.memory.repository.adapter.go`
- `src/features/scheduled-execution/service/scheduled-execution.service.go`
- `src/features/sequential-execution/infrastructure/adapters/sequential-execution.memory.repository.adapter.go`
- `src/features/transaction-state-machine/tests/transaction-state-machine.performance_test.go`
- `src/features/transactional-outbox/tests/outbox.kafka.integration_test.go`
- `src/features/workflow-definitions/index.go`
- `src/features/workflow-definitions/infrastructure/adapters/workflow-definitions.repository.adapter.go`
- `src/features/workflow-definitions/tests/workflow-definitions.integration_test.go`
- `src/features/workflow-definitions/tests/workflow-definitions.performance_test.go`
- `src/features/workflow-definitions/tests/workflow-definitions.scenario_test.go`
- `src/features/workflow-versioning/infrastructure/adapters/workflow-versioning.memory.repository.adapter.go`
- `src/infra/observability/middleware.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | ReplaceAll, Sscanf, Fprintf, fmt, Sprintf, ... |
| `src/api/rest/v1/handlers/operational-dashboard.handler.go` | ctx, scopeType, swallowedErr2, heartbeatTicker, session, ... |
| `src/features/authentication-authorization/domain/rules/authentication-authorization.rules.go` | providerSecret, nonce, mac, ComputeWebhookSignature, msg, ... |
| `src/features/compensation-engine/tests/compensation.postgres.integration_test.go` | planID, ctx, db, TestPostgresCompensationAdapter_RealDatabaseInvariants, err, ... |
| `src/features/compensation-retry/infrastructure/adapters/compensation-retry.postgres.repository.adapter.go` | pubID, stepType, err, pubID, err, ... |
| `src/features/compensation-retry/service/compensation-retry.service.go` | recordID, nextRetry, status, firstTime, sagaUUID, ... |
| `src/features/dead-letter-queue/infrastructure/adapters/dead-letter-queue.memory.repository.adapter.go` | pauseKey, now, recKey, CreateSystemicIncident, record, ... |
| `src/features/fencing-tokens/infrastructure/adapters/fencing-tokens.memory.repository.adapter.go` | holderID, pubID, resourceID, rawUUID, lease, ... |
| `src/features/inbox-deduplication/infrastructure/adapters/inbox-deduplication.memory.repository.adapter.go` | key, ctx, exists, msg, InsertInboxRecord, ... |
| `src/features/operational-dashboard/contracts/operational-dashboard.types.go` | Version, DataAgeMs, Tiles, Success, Details, ... |
| `src/features/operational-dashboard/service/operational-dashboard.service.go` | impersonationTenant, err, err, expiresAt, ctx, ... |
| `src/features/retry-policies/infrastructure/adapters/retry-policies.memory.repository.adapter.go` | policy, SavePolicy, ctx, k |
| `src/features/scheduled-execution/infrastructure/adapters/scheduled-execution.memory.repository.adapter.go` | schedule, key, SaveSchedule, ctx |
| `src/features/scheduled-execution/service/scheduled-execution.service.go` | logicalTime, sagaID, occID, pubID, buildDispatchedOccurrence, ... |
| `src/features/sequential-execution/infrastructure/adapters/sequential-execution.memory.repository.adapter.go` | SaveContextEntry, entry, key |
| `src/features/transaction-state-machine/tests/transaction-state-machine.performance_test.go` | w, wg, elapsed, totalOps, svc, ... |
| `src/features/transactional-outbox/tests/outbox.kafka.integration_test.go` | repo, err, ctx, err, tracer, ... |
| `src/features/workflow-definitions/index.go` | RepositoryPort, repo, MemoryAdapter, Service, NewService, ... |
| `src/features/workflow-definitions/infrastructure/adapters/workflow-definitions.repository.adapter.go` | GetByNameAndVersion, ok, ctx, MemoryWorkflowDefinitionsRepositoryAdapter, Save, ... |
| `src/features/workflow-definitions/tests/workflow-definitions.integration_test.go` | name, err, repo, err, svc, ... |
| `src/features/workflow-definitions/tests/workflow-definitions.performance_test.go` | name, ctx, svc, BenchmarkWorkflowRegistrationThroughput, i, ... |
| `src/features/workflow-definitions/tests/workflow-definitions.scenario_test.go` | repo, TestScenario_DeepChainDAGScalability, ctx, i, diamondSteps, ... |
| `src/features/workflow-versioning/infrastructure/adapters/workflow-versioning.memory.repository.adapter.go` | InsertEntityCohort, ctx, InsertBundle, InsertPromotion, exists, ... |
| `src/infra/observability/middleware.go` | flusher, ok, Flush |

## Entry Points

- `src/features/operational-dashboard/service/operational-dashboard.service.go::DashboardService.ExecuteAction`
- `src/features/operational-dashboard/service/operational-dashboard.service.go::DashboardService.PreviewAction`
- `src/api/rest/v1/handlers/operational-dashboard.handler.go::OperationalDashboardHandler.StreamEvents`
- `src/features/transactional-outbox/tests/outbox.kafka.integration_test.go::TestTransactionalOutbox_RealKafkaAndPostgresEndToEnd`
- `src/features/fencing-tokens/infrastructure/adapters/fencing-tokens.memory.repository.adapter.go::MemoryFencingRepositoryAdapter.AcquireOrTakeover`

## Connected Communities

- **dead-letter-queue/tests +28 dirs** (28 cross-edges)
- **domain/rules +54 dirs** (27 cross-edges)
- **infra/observability +20 dirs** (26 cross-edges)
- **distributed-tracing/tests +16 dirs** (19 cross-edges)
- **infrastructure/adapters +43 dirs** (13 cross-edges)
- **infrastructure/adapters +12 dirs** (12 cross-edges)
- **tenant-isolation/service +9 dirs** (10 cross-edges)
- **infrastructure/adapters +18 dirs** (8 cross-edges)
- **infra/config +20 dirs** (7 cross-edges)
- **domain/rules +29 dirs** (5 cross-edges)
- **infra/observability +38 dirs** (4 cross-edges)
- **workflow-definitions/tests +34 dirs** (4 cross-edges)
- **infra/config +6 dirs** (3 cross-edges)
- **infrastructure/adapters +20 dirs** (3 cross-edges)
- **infrastructure/adapters +17 dirs** (3 cross-edges)
- **infra/observability +61 dirs** (3 cross-edges)
- **v1/handlers +10 dirs** (3 cross-edges)
- **. +10 dirs** (2 cross-edges)
- **features · TestSagaService_BusinessKeyDedu…** (2 cross-edges)
- **. +4 dirs · Write** (2 cross-edges)
- **infrastructure/adapters +3 dirs** (2 cross-edges)
- **infra/observability +23 dirs** (2 cross-edges)
- **features/transaction-state-machine · TestEndToEndLifecycleFromCreati…** (2 cross-edges)
- **. +5 dirs** (1 cross-edges)
- **features/compensation-engine · NewPostgresAdapter** (1 cross-edges)
- **features/operational-dashboard · TestValidateSnapshotMatch** (1 cross-edges)
- **features/transactional-outbox · NewKafkaPublisherAdapterWithOpt…** (1 cross-edges)
- **features/operational-dashboard · TestValidateVisualStateActionab…** (1 cross-edges)
- **. +6 dirs** (1 cross-edges)
- **v1/handlers +42 dirs** (1 cross-edges)
- **features/operational-dashboard · DashboardTileSnapshot** (1 cross-edges)
- **rest/v1 · GetOverview** (1 cross-edges)
- **. +4 dirs · ListSagas** (1 cross-edges)
- **. +2 dirs · TestVerifier_RejectsAttackTokens** (1 cross-edges)
- **. +2 dirs · dialController** (1 cross-edges)
- **infra/chassis +2 dirs · TestDrainCancelsStragglingHandl…** (1 cross-edges)
- **infra/config +2 dirs** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-444")
explore(operation:"context", task:"understand workflow-definitions/tests +21 dirs", format:"gcx")
relations(operation:"usages", target:{symbol:"src/features/operational-dashboard/service/operational-dashboard.service.go::DashboardService.ExecuteAction"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
