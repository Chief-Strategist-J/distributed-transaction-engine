---
name: gortex-features-optimistic-concurrency-control-mutatewithocc
description: "Work in the features/optimistic-concurrency-control · MutateWithOCC area — 281 symbols across 12 files (76% cohesion)"
---

# features/optimistic-concurrency-control · MutateWithOCC

281 symbols | 12 files | 76% cohesion

## When to Use

Use this skill when working on files in:
- `src/features/optimistic-concurrency-control/contracts/optimistic-concurrency-control.schema.go`
- `src/features/optimistic-concurrency-control/contracts/optimistic-concurrency-control.types.go`
- `src/features/optimistic-concurrency-control/domain/machines/optimistic-concurrency-control.machine.go`
- `src/features/optimistic-concurrency-control/domain/rules/optimistic-concurrency-control.rules.go`
- `src/features/optimistic-concurrency-control/index.go`
- `src/features/optimistic-concurrency-control/infrastructure/adapters/optimistic-concurrency-control.memory.repository.adapter.go`
- `src/features/optimistic-concurrency-control/infrastructure/ports/optimistic-concurrency-control.repository.port.go`
- `src/features/optimistic-concurrency-control/service/optimistic-concurrency-control.service.go`
- `src/features/optimistic-concurrency-control/tests/optimistic-concurrency-control.conflict-response_test.go`
- `src/features/optimistic-concurrency-control/tests/optimistic-concurrency-control.integration_test.go`
- `src/features/optimistic-concurrency-control/tests/optimistic-concurrency-control.rules_test.go`
- `src/features/optimistic-concurrency-control/tests/optimistic-concurrency-control.tracing_test.go`

## Key Files

| File | Symbols |
|------|---------|
| `src/features/optimistic-concurrency-control/contracts/optimistic-concurrency-control.schema.go` | input |
| `src/features/optimistic-concurrency-control/contracts/optimistic-concurrency-control.types.go` | OutboxEvents, OwnerEpoch, Version, InputID, ChildStepMutations, ... |
| `src/features/optimistic-concurrency-control/domain/machines/optimistic-concurrency-control.machine.go` | NewOCCStrategyMachine |
| `src/features/optimistic-concurrency-control/domain/rules/optimistic-concurrency-control.rules.go` | threshold, currentAttempt, cause, CanRetryConflict, consecutiveConflicts, ... |
| `src/features/optimistic-concurrency-control/index.go` | OCCStrategyMachine, NewOCCRules, NewOCCStrategyMachine, OCCRules |
| `src/features/optimistic-concurrency-control/infrastructure/adapters/optimistic-concurrency-control.memory.repository.adapter.go` | ParkPendingInput, inputID, ctx, ctx, key, ... |
| `src/features/optimistic-concurrency-control/infrastructure/ports/optimistic-concurrency-control.repository.port.go` | RepositoryPort |
| `src/features/optimistic-concurrency-control/service/optimistic-concurrency-control.service.go` | isAppliedNow, res, ctx, pendUUID, ctx, ... |
| `src/features/optimistic-concurrency-control/tests/optimistic-concurrency-control.conflict-response_test.go` | err, request, t, recorder, sagaID, ... |
| `src/features/optimistic-concurrency-control/tests/optimistic-concurrency-control.integration_test.go` | svc, svc, err, err, TestService_DuplicateInputSkipped, ... |
| `src/features/optimistic-concurrency-control/tests/optimistic-concurrency-control.rules_test.go` | t, r, TestRules_ShouldSerializeSaga, t, TestRules_CanRetryConflict, ... |
| `src/features/optimistic-concurrency-control/tests/optimistic-concurrency-control.tracing_test.go` | tenantID, rootSpan, ctx, ctx, svc, ... |

## Connected Communities

- **infra/observability +20 dirs** (17 cross-edges)
- **distributed-tracing/tests +16 dirs** (14 cross-edges)
- **dead-letter-queue/tests +28 dirs** (12 cross-edges)
- **domain/rules +54 dirs** (11 cross-edges)
- **workflow-definitions/tests +21 dirs** (11 cross-edges)
- **infra/observability +23 dirs** (10 cross-edges)
- **workflow-definitions/tests +34 dirs** (8 cross-edges)
- **tenant-isolation/service +9 dirs** (7 cross-edges)
- **infrastructure/adapters +18 dirs** (5 cross-edges)
- **v1/handlers +42 dirs** (3 cross-edges)
- **infrastructure/adapters +12 dirs** (3 cross-edges)
- **v1/handlers +10 dirs** (2 cross-edges)
- **infrastructure/adapters +17 dirs** (2 cross-edges)
- **. +3 dirs · Mutate** (1 cross-edges)
- **. +5 dirs** (1 cross-edges)
- **domain/rules +29 dirs** (1 cross-edges)
- **infrastructure/adapters +43 dirs** (1 cross-edges)
- **infrastructure/adapters +20 dirs** (1 cross-edges)
- **infra/observability +61 dirs** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-256")
explore(operation:"context", task:"understand features/optimistic-concurrency-control · MutateWithOCC", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
