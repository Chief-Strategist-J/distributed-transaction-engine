---
name: gortex-workflow-definitions-tests-34-dirs
description: "Work in the workflow-definitions/tests +34 dirs area — 354 symbols across 37 files (59% cohesion)"
---

# workflow-definitions/tests +34 dirs

354 symbols | 37 files | 59% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `src/features/audit-trail/domain/rules/audit-trail.rules.go`
- `src/features/audit-trail/infrastructure/adapters/audit-trail.memory.repository.adapter.go`
- `src/features/authentication-authorization/infrastructure/adapters/authentication-authorization.memory.repository.adapter.go`
- `src/features/compensation-engine/contracts/compensation.types.go`
- `src/features/compensation-engine/index.go`
- `src/features/compensation-engine/infrastructure/adapters/compensation.memory.repository.adapter.go`
- `src/features/compensation-engine/infrastructure/ports/compensation.repository.port.go`
- `src/features/compensation-engine/service/compensation.service.go`
- `src/features/compensation-retry/infrastructure/adapters/compensation-retry.memory.repository.adapter.go`
- `src/features/dead-letter-queue/contracts/dead-letter-queue.types.go`
- `src/features/dead-letter-queue/infrastructure/adapters/dead-letter-queue.memory.repository.adapter.go`
- `src/features/distributed-tracing/infrastructure/adapters/distributed-tracing.memory.repository.adapter.go`
- `src/features/fencing-tokens/infrastructure/adapters/fencing-tokens.memory.repository.adapter.go`
- `src/features/operational-dashboard/infrastructure/adapters/operational-dashboard.memory.repository.adapter.go`
- `src/features/optimistic-concurrency-control/infrastructure/adapters/optimistic-concurrency-control.memory.repository.adapter.go`
- `src/features/retry-policies/infrastructure/adapters/retry-policies.memory.repository.adapter.go`
- `src/features/scheduled-execution/infrastructure/adapters/scheduled-execution.memory.repository.adapter.go`
- `src/features/sequential-execution/infrastructure/adapters/sequential-execution.memory.repository.adapter.go`
- `src/features/tenant-isolation/infrastructure/adapters/tenant-isolation.memory.repository.adapter.go`
- `src/features/transaction-query-api/contracts/transaction-query-api.types.go`
- `src/features/transaction-query-api/domain/rules/transaction-query-api.pagination.rules.go`
- `src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.memory.repository.adapter.go`
- `src/features/transaction-query-api/service/transaction-query-api.pipeline.service.go`
- `src/features/transaction-state-machine/infrastructure/adapters/transaction-state-machine.repository.adapter.go`
- `src/features/transactional-outbox/service/outbox.service.go`
- `src/features/workflow-definitions/contracts/workflow-definitions.types.go`
- `src/features/workflow-definitions/domain/rules/workflow-definitions.rules.go`
- `src/features/workflow-definitions/tests/workflow-definitions.performance_test.go`
- `src/features/workflow-definitions/tests/workflow-definitions.rules_test.go`
- `src/features/workflow-versioning/domain/rules/workflow-versioning.rules.go`
- `src/features/workflow-versioning/infrastructure/adapters/workflow-versioning.memory.repository.adapter.go`
- `src/features/workflow-versioning/tests/workflow-versioning.rules_test.go`
- `src/infra/chassis/lifecycle.go`
- `src/infra/observability/goroutine.go`
- `src/infra/observability/sqltrace.go`
- `src/shared/errors/application.error.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | make |
| `src/features/audit-trail/domain/rules/audit-trail.rules.go` | keys, k, CanonicalJSONMarshal, v, keys, ... |
| `src/features/audit-trail/infrastructure/adapters/audit-trail.memory.repository.adapter.go` | id, chainedAt, idMap, ctx, i, ... |
| `src/features/authentication-authorization/infrastructure/adapters/authentication-authorization.memory.repository.adapter.go` | NewAuthMemoryRepositoryAdapter |
| `src/features/compensation-engine/contracts/compensation.types.go` | CompensatedSteps, ForwardSteps, Version, SagaID, PlanID, ... |
| `src/features/compensation-engine/index.go` | NewMemoryDispatcher, MemoryDispatcher |
| `src/features/compensation-engine/infrastructure/adapters/compensation.memory.repository.adapter.go` | steps, MemoryCompensationDispatcherAdapter, NewMemoryCompensationDispatcherAdapter, plans, DispatchCompensation, ... |
| `src/features/compensation-engine/infrastructure/ports/compensation.repository.port.go` | CompensationRepositoryPort, CompensationDispatcherPort |
| `src/features/compensation-engine/service/compensation.service.go` | st, stepUUID, uStr, cleaned, planSteps, ... |
| `src/features/compensation-retry/infrastructure/adapters/compensation-retry.memory.repository.adapter.go` | NewMemoryCompensationRetryRepositoryAdapter |
| `src/features/dead-letter-queue/contracts/dead-letter-queue.types.go` | PausedAt, TenantID, CorrelationID, ReviewDeadline, StepType, ... |
| `src/features/dead-letter-queue/infrastructure/adapters/dead-letter-queue.memory.repository.adapter.go` | NewMemoryDeadLetterRepositoryAdapter |
| `src/features/distributed-tracing/infrastructure/adapters/distributed-tracing.memory.repository.adapter.go` | NewTracingMemoryRepositoryAdapter |
| `src/features/fencing-tokens/infrastructure/adapters/fencing-tokens.memory.repository.adapter.go` | NewMemoryFencingRepositoryAdapter |
| `src/features/operational-dashboard/infrastructure/adapters/operational-dashboard.memory.repository.adapter.go` | results, GetTileSnapshots, results, tenantScope, s, ... |
| `src/features/optimistic-concurrency-control/infrastructure/adapters/optimistic-concurrency-control.memory.repository.adapter.go` | NewMemoryOCCRepositoryAdapter |
| `src/features/retry-policies/infrastructure/adapters/retry-policies.memory.repository.adapter.go` | NewMemoryRetryRepositoryAdapter |
| `src/features/scheduled-execution/infrastructure/adapters/scheduled-execution.memory.repository.adapter.go` | NewMemoryScheduledExecutionRepositoryAdapter |
| `src/features/sequential-execution/infrastructure/adapters/sequential-execution.memory.repository.adapter.go` | NewMemorySequentialExecutionRepositoryAdapter |
| `src/features/tenant-isolation/infrastructure/adapters/tenant-isolation.memory.repository.adapter.go` | NewMemoryTenantIsolationRepositoryAdapter |
| `src/features/transaction-query-api/contracts/transaction-query-api.types.go` | Row |
| `src/features/transaction-query-api/domain/rules/transaction-query-api.pagination.rules.go` | keys, last, keys, SortFieldNames, values, ... |
| `src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.memory.repository.adapter.go` | row, key, results, ListTransactions, plan, ... |
| `src/features/transaction-query-api/service/transaction-query-api.pipeline.service.go` | ctx, ordered, prepared, hydrated, ordered, ... |
| `src/features/transaction-state-machine/infrastructure/adapters/transaction-state-machine.repository.adapter.go` | NewMemoryTransactionStateMachineRepositoryAdapter |
| `src/features/transactional-outbox/service/outbox.service.go` | events, requests, err, requests, ctx, ... |
| `src/features/workflow-definitions/contracts/workflow-definitions.types.go` | CompensationEndpoint, ActionType, StepID, ActionEndpoint, When, ... |
| `src/features/workflow-definitions/domain/rules/workflow-definitions.rules.go` | deg, inDegree, cycleEnd, curr, pivotIdx, ... |
| `src/features/workflow-definitions/tests/workflow-definitions.performance_test.go` | steps, i, res, res, BenchmarkDAGTopologyValidation_LargeDAG, ... |
| `src/features/workflow-definitions/tests/workflow-definitions.rules_test.go` | closure@327, TestWorkflowRules_InvalidGraphsReturn400, result, t, TestWorkflowRules_CyclePathDetailedReporting, ... |
| `src/features/workflow-versioning/domain/rules/workflow-versioning.rules.go` | SnapshotLiveInputs, inputs, v, k, cloned |
| `src/features/workflow-versioning/infrastructure/adapters/workflow-versioning.memory.repository.adapter.go` | NewMemoryWorkflowVersioningRepositoryAdapter |
| `src/features/workflow-versioning/tests/workflow-versioning.rules_test.go` | TestRules_SnapshotLiveInputs, t, orig, snap |
| `src/infra/chassis/lifecycle.go` | NewLifecycle |
| `src/infra/observability/goroutine.go` | index, init |
| `src/infra/observability/sqltrace.go` | ok, validator, IsValid |
| `src/shared/errors/application.error.go` | Error |

## Connected Communities

- **infra/observability +38 dirs** (26 cross-edges)
- **domain/rules +29 dirs** (26 cross-edges)
- **domain/rules +54 dirs** (17 cross-edges)
- **workflow-definitions/tests +21 dirs** (8 cross-edges)
- **distributed-tracing/tests +16 dirs** (3 cross-edges)
- **infra/observability +20 dirs** (3 cross-edges)
- **dead-letter-queue/tests +28 dirs** (2 cross-edges)
- **infra/observability +23 dirs** (2 cross-edges)
- **infrastructure/adapters +12 dirs** (2 cross-edges)
- **infrastructure/adapters +43 dirs** (2 cross-edges)
- **features/compensation-engine · BuildCompensationPlan** (1 cross-edges)
- **. +4 dirs · As** (1 cross-edges)
- **domain/rules +3 dirs · FormatExportCell** (1 cross-edges)
- **infra/observability +61 dirs** (1 cross-edges)
- **. +10 dirs** (1 cross-edges)
- **infrastructure/adapters +18 dirs** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-327")
explore(operation:"context", task:"understand workflow-definitions/tests +34 dirs", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
