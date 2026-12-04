---
name: gortex-infrastructure-adapters-18-dirs
description: "Work in the infrastructure/adapters +18 dirs area — 277 symbols across 22 files (66% cohesion)"
---

# infrastructure/adapters +18 dirs

277 symbols | 22 files | 66% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `src/features/fencing-tokens/infrastructure/adapters/fencing-tokens.memory.repository.adapter.go`
- `src/features/manual-intervention/domain/rules/manual-intervention.rules.go`
- `src/features/parallel-execution/infrastructure/adapters/parallel-execution.memory.repository.adapter.go`
- `src/features/saga-orchestration/infrastructure/adapters/saga-orchestration.repository.adapter.go`
- `src/features/saga-orchestration/infrastructure/ports/saga-orchestration.repository.port.go`
- `src/features/scheduled-execution/contracts/scheduled-execution.types.go`
- `src/features/scheduled-execution/infrastructure/adapters/scheduled-execution.memory.repository.adapter.go`
- `src/features/scheduled-execution/infrastructure/adapters/scheduled-execution.postgres.repository.adapter.go`
- `src/features/sequential-execution/infrastructure/adapters/sequential-execution.memory.repository.adapter.go`
- `src/features/sequential-execution/infrastructure/ports/sequential-execution.repository.port.go`
- `src/features/tenant-isolation/infrastructure/adapters/tenant-isolation.memory.repository.adapter.go`
- `src/features/transaction-state-machine/contracts/transaction-state-machine.types.go`
- `src/features/transaction-state-machine/domain/machines/transaction-state-machine.machine.go`
- `src/features/transaction-state-machine/domain/rules/transaction-state-machine.rules.go`
- `src/features/transaction-state-machine/infrastructure/adapters/transaction-state-machine.postgres.repository.adapter.go`
- `src/features/transaction-state-machine/infrastructure/adapters/transaction-state-machine.repository.adapter.go`
- `src/features/transaction-state-machine/tests/transaction-state-machine.machine_test.go`
- `src/features/transaction-state-machine/tests/transaction-state-machine.rules_test.go`
- `src/features/transactional-outbox/contracts/outbox.types.go`
- `src/features/transactional-outbox/infrastructure/adapters/outbox.memory.repository.adapter.go`
- `src/shared/errors/application.error.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | copy |
| `src/features/fencing-tokens/infrastructure/adapters/fencing-tokens.memory.repository.adapter.go` | Renew, holderID, ctx, existing, resourceID, ... |
| `src/features/manual-intervention/domain/rules/manual-intervention.rules.go` | norm, CheckTargetSagaState, state |
| `src/features/parallel-execution/infrastructure/adapters/parallel-execution.memory.repository.adapter.go` | branches, cp, key, exists, CreateGroupAtomic, ... |
| `src/features/saga-orchestration/infrastructure/adapters/saga-orchestration.repository.adapter.go` | ctx, isActionable, mu, workerID, ctx, ... |
| `src/features/saga-orchestration/infrastructure/ports/saga-orchestration.repository.port.go` | SagaRepositoryPort |
| `src/features/scheduled-execution/contracts/scheduled-execution.types.go` | DispatchedSagaID, Source, ScheduleID, LogicalOccurrenceAt, ID, ... |
| `src/features/scheduled-execution/infrastructure/adapters/scheduled-execution.memory.repository.adapter.go` | exists, ctx, occ, SaveOccurrence, key |
| `src/features/scheduled-execution/infrastructure/adapters/scheduled-execution.postgres.repository.adapter.go` | occ, err, ctx, SaveOccurrence |
| `src/features/sequential-execution/infrastructure/adapters/sequential-execution.memory.repository.adapter.go` | res, exists, entries, mu, context, ... |
| `src/features/sequential-execution/infrastructure/ports/sequential-execution.repository.port.go` | SequentialExecutionRepositoryPort |
| `src/features/tenant-isolation/infrastructure/adapters/tenant-isolation.memory.repository.adapter.go` | exists, tombstoned, CreateTenant, record, ctx |
| `src/features/transaction-state-machine/contracts/transaction-state-machine.types.go` | PublicID, SagaStateRecord, CreatedAt, ID, UpdatedAt, ... |
| `src/features/transaction-state-machine/domain/machines/transaction-state-machine.machine.go` | event, handleReconcilingState, handleCompensatingState, handleRunningState, event, ... |
| `src/features/transaction-state-machine/domain/rules/transaction-state-machine.rules.go` | to, from, IsTerminal, CanTransition, state |
| `src/features/transaction-state-machine/infrastructure/adapters/transaction-state-machine.postgres.repository.adapter.go` | fromState, updatedAt, sagaID, err, tenantID, ... |
| `src/features/transaction-state-machine/infrastructure/adapters/transaction-state-machine.repository.adapter.go` | records, expectedVersion, states, fromState, tenantID, ... |
| `src/features/transaction-state-machine/tests/transaction-state-machine.machine_test.go` | err, next, next, err, err, ... |
| `src/features/transaction-state-machine/tests/transaction-state-machine.rules_test.go` | TestRulesDecisionMatrix, terminals, t, state, TestRulesTerminalPredicate, ... |
| `src/features/transactional-outbox/contracts/outbox.types.go` | WorkerID, EventID, ParkOutboxEventInput, Reason, TenantID |
| `src/features/transactional-outbox/infrastructure/adapters/outbox.memory.repository.adapter.go` | ConfirmPublished, e, ParkEvent, input, ok, ... |
| `src/shared/errors/application.error.go` | message, NewConflictError |

## Connected Communities

- **domain/rules +54 dirs** (24 cross-edges)
- **distributed-tracing/tests +16 dirs** (8 cross-edges)
- **workflow-definitions/tests +21 dirs** (7 cross-edges)
- **infrastructure/adapters +17 dirs** (6 cross-edges)
- **infra/observability +38 dirs** (5 cross-edges)
- **workflow-definitions/tests +34 dirs** (5 cross-edges)
- **infrastructure/adapters +43 dirs** (3 cross-edges)
- **domain/rules +29 dirs** (2 cross-edges)
- **infra/observability +20 dirs** (1 cross-edges)
- **. +10 dirs** (1 cross-edges)
- **. +3 dirs · EvaluateDrift** (1 cross-edges)
- **features/transaction-state-machine · TestEndToEndLifecycleFromCreati…** (1 cross-edges)
- **infra/config +20 dirs** (1 cross-edges)
- **infra/config +2 dirs** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-424")
explore(operation:"context", task:"understand infrastructure/adapters +18 dirs", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
