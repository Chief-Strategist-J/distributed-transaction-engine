---
name: gortex-infrastructure-adapters-12-dirs
description: "Work in the infrastructure/adapters +12 dirs area — 439 symbols across 15 files (67% cohesion)"
---

# infrastructure/adapters +12 dirs

439 symbols | 15 files | 67% cohesion

## When to Use

Use this skill when working on files in:
- `src/features/crash-recovery/infrastructure/adapters/crash-recovery.postgres.repository.adapter.go`
- `src/features/saga-orchestration/contracts/saga-orchestration.types.go`
- `src/features/saga-orchestration/domain/machines/saga-orchestration.machine.go`
- `src/features/saga-orchestration/domain/rules/saga-orchestration.rules.go`
- `src/features/saga-orchestration/infrastructure/adapters/saga-orchestration.dispatcher.adapter.go`
- `src/features/saga-orchestration/infrastructure/adapters/saga-orchestration.postgres.repository.adapter.go`
- `src/features/saga-orchestration/service/saga-orchestration.service.go`
- `src/features/saga-orchestration/tests/saga_execution_rules_test.go`
- `src/features/saga-orchestration/tests/saga_rules_test.go`
- `src/features/scheduled-execution/contracts/scheduled-execution.types.go`
- `src/features/scheduled-execution/domain/rules/scheduled-execution.rules.go`
- `src/features/scheduled-execution/service/scheduled-execution.service.go`
- `src/features/scheduled-execution/tests/scheduled-execution.rules_test.go`
- `src/features/transactional-outbox/service/outbox.service.go`
- `src/infra/observability/goroutine.go`

## Key Files

| File | Symbols |
|------|---------|
| `src/features/crash-recovery/infrastructure/adapters/crash-recovery.postgres.repository.adapter.go` | err, LoadStepExecutions, stateStr, s, inputBytes, ... |
| `src/features/saga-orchestration/contracts/saga-orchestration.types.go` | TenantID, ID, Steps, StepID, LeaseUntil, ... |
| `src/features/saga-orchestration/domain/machines/saga-orchestration.machine.go` | next, SagaStateMachine, current, NewSagaStateMachine, TransitionTo |
| `src/features/saga-orchestration/domain/rules/saga-orchestration.rules.go` | to, inFlightSteps, to, DeriveResumeCompensationSet, compensationSet, ... |
| `src/features/saga-orchestration/infrastructure/adapters/saga-orchestration.dispatcher.adapter.go` | IsAmbiguousError, err, ok |
| `src/features/saga-orchestration/infrastructure/adapters/saga-orchestration.postgres.repository.adapter.go` | err, finalJSON, step, ctx, leaseDuration, ... |
| `src/features/saga-orchestration/service/saga-orchestration.service.go` | stepExec, targetState, repo, tenantID, failureRoute, ... |
| `src/features/saga-orchestration/tests/saga_execution_rules_test.go` | s, fail, s, t, t, ... |
| `src/features/saga-orchestration/tests/saga_rules_test.go` | t, steps, TestRules_IsProcessableState, t, TestRules_DeriveResumeCompensationSet, ... |
| `src/features/scheduled-execution/contracts/scheduled-execution.types.go` | ScheduleType, LastOccurrenceAt, CreatedAt, OverlapPolicy, MaxLatenessSeconds, ... |
| `src/features/scheduled-execution/domain/rules/scheduled-execution.rules.go` | err, ComputeNextOccurrence, loc, loc, schedule, ... |
| `src/features/scheduled-execution/service/scheduled-execution.service.go` | handleExpiredOccurrence, recordSkippedOccurrence, occID, status, ctx, ... |
| `src/features/scheduled-execution/tests/scheduled-execution.rules_test.go` | t, start, next, sch, TestScheduledExecutionRulesNextOccurrence, ... |
| `src/features/transactional-outbox/service/outbox.service.go` | ctx, settleEvent, workerID, tenantID, nextStatus, ... |
| `src/infra/observability/goroutine.go` | err, wrapper, NoteSwallowed |

## Entry Points

- `src/features/saga-orchestration/service/saga-orchestration.service.go::SagaOrchestrationService.CancelSaga`
- `src/features/saga-orchestration/infrastructure/adapters/saga-orchestration.postgres.repository.adapter.go::PostgresSagaRepositoryAdapter.AcquireNextLease`
- `src/features/saga-orchestration/infrastructure/adapters/saga-orchestration.postgres.repository.adapter.go::PostgresSagaRepositoryAdapter.ListSagas`

## Connected Communities

- **infra/observability +20 dirs** (29 cross-edges)
- **infrastructure/adapters +43 dirs** (28 cross-edges)
- **domain/rules +54 dirs** (23 cross-edges)
- **infra/observability +38 dirs** (13 cross-edges)
- **workflow-definitions/tests +34 dirs** (13 cross-edges)
- **workflow-definitions/tests +21 dirs** (7 cross-edges)
- **dead-letter-queue/tests +28 dirs** (7 cross-edges)
- **distributed-tracing/tests +16 dirs** (7 cross-edges)
- **domain/rules +29 dirs** (6 cross-edges)
- **infra/observability +23 dirs** (6 cross-edges)
- **infra/observability +1 dirs** (5 cross-edges)
- **infrastructure/adapters +18 dirs** (4 cross-edges)
- **infra/config +20 dirs** (4 cross-edges)
- **infra/observability +61 dirs** (3 cross-edges)
- **features/saga-orchestration · TestSagaService_DurableRetriesH…** (3 cross-edges)
- **infrastructure/adapters +17 dirs** (2 cross-edges)
- **. +3 dirs · resolveRelative** (2 cross-edges)
- **features/scheduled-execution · TestScheduledExecutionRulesOver…** (2 cross-edges)
- **. +6 dirs** (1 cross-edges)
- **infrastructure/adapters +14 dirs** (1 cross-edges)
- **domain/rules +3 dirs · queryError** (1 cross-edges)
- **features · CanTransitionOutboxStatus** (1 cross-edges)
- **infrastructure/adapters +25 dirs** (1 cross-edges)
- **domain/rules · ActionCircuitBreaker** (1 cross-edges)
- **. +2 dirs · TestVerifier_RejectsAttackTokens** (1 cross-edges)
- **features/saga-orchestration · FindNextExecutableSteps** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-405")
explore(operation:"context", task:"understand infrastructure/adapters +12 dirs", format:"gcx")
relations(operation:"usages", target:{symbol:"src/features/saga-orchestration/service/saga-orchestration.service.go::SagaOrchestrationService.CancelSaga"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
