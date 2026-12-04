---
name: gortex-infrastructure-adapters-17-dirs
description: "Work in the infrastructure/adapters +17 dirs area — 264 symbols across 18 files (61% cohesion)"
---

# infrastructure/adapters +17 dirs

264 symbols | 18 files | 61% cohesion

## When to Use

Use this skill when working on files in:
- `src/features/compensation-engine/infrastructure/adapters/compensation.memory.repository.adapter.go`
- `src/features/fencing-tokens/infrastructure/adapters/fencing-tokens.memory.repository.adapter.go`
- `src/features/operational-dashboard/contracts/operational-dashboard.types.go`
- `src/features/operational-dashboard/infrastructure/adapters/operational-dashboard.memory.repository.adapter.go`
- `src/features/operational-dashboard/infrastructure/ports/operational-dashboard.repository.port.go`
- `src/features/parallel-execution/infrastructure/adapters/parallel-execution.memory.repository.adapter.go`
- `src/features/parallel-execution/infrastructure/ports/parallel-execution.repository.port.go`
- `src/features/reconciliation-engine/infrastructure/adapters/reconciliation-engine.memory.repository.adapter.go`
- `src/features/saga-orchestration/infrastructure/adapters/saga-orchestration.repository.adapter.go`
- `src/features/scheduled-execution/infrastructure/adapters/scheduled-execution.memory.repository.adapter.go`
- `src/features/scheduled-execution/infrastructure/ports/scheduled-execution.repository.port.go`
- `src/features/sequential-execution/infrastructure/adapters/sequential-execution.memory.repository.adapter.go`
- `src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.memory.repository.adapter.go`
- `src/features/transaction-query-api/service/transaction-query-api.service.go`
- `src/features/workflow-versioning/contracts/workflow-versioning.types.go`
- `src/features/workflow-versioning/infrastructure/adapters/workflow-versioning.memory.repository.adapter.go`
- `src/features/workflow-versioning/infrastructure/ports/workflow-versioning.repository.port.go`
- `src/shared/errors/application.error.go`

## Key Files

| File | Symbols |
|------|---------|
| `src/features/compensation-engine/infrastructure/adapters/compensation.memory.repository.adapter.go` | planID, ok, UpdateStepOutcome, stepID, now, ... |
| `src/features/fencing-tokens/infrastructure/adapters/fencing-tokens.memory.repository.adapter.go` | ctx, tenantID, resourceID, key, existing, ... |
| `src/features/operational-dashboard/contracts/operational-dashboard.types.go` | MoneyAtStake, PublicID, ActionType, UpdatedAt, TenantID, ... |
| `src/features/operational-dashboard/infrastructure/adapters/operational-dashboard.memory.repository.adapter.go` | UpdateActionPreviewStatus, previewID, key, tenantID, tenantID, ... |
| `src/features/operational-dashboard/infrastructure/ports/operational-dashboard.repository.port.go` | DashboardRepositoryPort |
| `src/features/parallel-execution/infrastructure/adapters/parallel-execution.memory.repository.adapter.go` | UpdateBranchOutcome, expectedVersion, output, groupID, i, ... |
| `src/features/parallel-execution/infrastructure/ports/parallel-execution.repository.port.go` | ParallelExecutionRepositoryPort |
| `src/features/reconciliation-engine/infrastructure/adapters/reconciliation-engine.memory.repository.adapter.go` | sagaID, tenantID, GetAnomalyBySaga, record, exists, ... |
| `src/features/saga-orchestration/infrastructure/adapters/saga-orchestration.repository.adapter.go` | key, publicID, key, instance, exists, ... |
| `src/features/scheduled-execution/infrastructure/adapters/scheduled-execution.memory.repository.adapter.go` | sch, occurrences, occ, lastOccurrence, exists, ... |
| `src/features/scheduled-execution/infrastructure/ports/scheduled-execution.repository.port.go` | ScheduledExecutionRepositoryPort |
| `src/features/sequential-execution/infrastructure/adapters/sequential-execution.memory.repository.adapter.go` | cp, tenantID, key, sagaID, exists, ... |
| `src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.memory.repository.adapter.go` | tenantID, sq, FindExportJob, ok, ok, ... |
| `src/features/transaction-query-api/service/transaction-query-api.service.go` | GetExport, ctx, err, publicID, job, ... |
| `src/features/workflow-versioning/contracts/workflow-versioning.types.go` | UpdatePromotionDecisionInput, DecidedAt, TenantID, Reason, ID, ... |
| `src/features/workflow-versioning/infrastructure/adapters/workflow-versioning.memory.repository.adapter.go` | tenantID, input, exists, key, exists, ... |
| `src/features/workflow-versioning/infrastructure/ports/workflow-versioning.repository.port.go` | WorkflowVersioningRepositoryPort |
| `src/shared/errors/application.error.go` | NewNotFoundError, message |

## Connected Communities

- **domain/rules +54 dirs** (29 cross-edges)
- **infra/observability +20 dirs** (15 cross-edges)
- **workflow-definitions/tests +21 dirs** (14 cross-edges)
- **distributed-tracing/tests +16 dirs** (10 cross-edges)
- **infrastructure/adapters +18 dirs** (2 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-427")
explore(operation:"context", task:"understand infrastructure/adapters +17 dirs", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
