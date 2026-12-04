---
name: gortex-infra-observability-20-dirs
description: "Work in the infra/observability +20 dirs area — 652 symbols across 32 files (64% cohesion)"
---

# infra/observability +20 dirs

652 symbols | 32 files | 64% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `external-call::dep:go.opentelemetry.io/otel/sdk/resource`
- `src/api/rest/v1/handlers/saga-orchestration.handler.go`
- `src/api/rest/v1/handlers/transaction-state-machine.handler.go`
- `src/api/rest/v1/handlers/workflow-definitions.handler.go`
- `src/api/rest/v1/routers/transaction-state-machine.router.go`
- `src/api/rest/v1/routers/workflow-definitions.router.go`
- `src/features/crash-recovery/service/crash-recovery.service.go`
- `src/features/dead-letter-queue/service/dead-letter-queue.service.go`
- `src/features/inbox-deduplication/service/inbox-deduplication.pruner.service.go`
- `src/features/operational-dashboard/index.go`
- `src/features/operational-dashboard/tests/operational-dashboard.tracing_test.go`
- `src/features/reconciliation-engine/infrastructure/adapters/reconciliation-engine.memory.repository.adapter.go`
- `src/features/saga-orchestration/service/saga-orchestration.service.go`
- `src/features/saga-orchestration/service/saga-poller.service.go`
- `src/features/saga-orchestration/tests/saga_execution_e2e_test.go`
- `src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.memory.repository.adapter.go`
- `src/features/transaction-query-api/tests/transaction-query-api.tracing_test.go`
- `src/features/transaction-state-machine/service/transaction-state-machine.service.go`
- `src/features/workflow-definitions/contracts/workflow-definitions.types.go`
- `src/features/workflow-definitions/service/workflow-definitions.service.go`
- `src/features/workflow-definitions/tests/workflow-definitions.e2e_test.go`
- `src/infra/auth/middleware.go`
- `src/infra/chassis/chassis_hardening_test.go`
- `src/infra/chassis/health.go`
- `src/infra/chassis/middleware.go`
- `src/infra/observability/layers.go`
- `src/infra/observability/logger.go`
- `src/infra/observability/middleware.go`
- `src/infra/observability/observability_test.go`
- `src/infra/observability/tracing_config.go`
- `src/infra/observability/tracing_layers_test.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | NewReader, NewTicker, NewRecorder, NewRequest, recover, ... |
| `external-call::dep:go.opentelemetry.io/otel/sdk/resource` | go.opentelemetry.io/otel/sdk/resource |
| `src/api/rest/v1/handlers/saga-orchestration.handler.go` | ctx, idempKey, err, result, w, ... |
| `src/api/rest/v1/handlers/transaction-state-machine.handler.go` | span, w, input, resp, result, ... |
| `src/api/rest/v1/handlers/workflow-definitions.handler.go` | ctx, statusCode, writeError, svc, parsedLimit, ... |
| `src/api/rest/v1/routers/transaction-state-machine.router.go` | mux, closure@27, RegisterRoutes, handler, NewTransactionStateMachineRouter, ... |
| `src/api/rest/v1/routers/workflow-definitions.router.go` | RegisterRoutes, handler, closure@19, NewWorkflowDefinitionsRouter, handler, ... |
| `src/features/crash-recovery/service/crash-recovery.service.go` | cfg, ticker, err, span, orphan, ... |
| `src/features/dead-letter-queue/service/dead-letter-queue.service.go` | sanitized, state, closure@61, verifyReplayIdempotency, verdict, ... |
| `src/features/inbox-deduplication/service/inbox-deduplication.pruner.service.go` | ctx, retention, service, batchSize, err, ... |
| `src/features/operational-dashboard/index.go` | DashboardServiceDeps, NewService, deps |
| `src/features/operational-dashboard/tests/operational-dashboard.tracing_test.go` | t, h, repo, rec, TestOperationalDashboard_PreviewActionHandler, ... |
| `src/features/reconciliation-engine/infrastructure/adapters/reconciliation-engine.memory.repository.adapter.go` | anomaly, ctx, key, SaveAnomaly |
| `src/features/saga-orchestration/service/saga-orchestration.service.go` | publicID, bytes, err, now, inputHash, ... |
| `src/features/saga-orchestration/service/saga-poller.service.go` | PollAndExecuteNext, execErr, ctx, err, instance |
| `src/features/saga-orchestration/tests/saga_execution_e2e_test.go` | execRec, wfPayload, mux, tenantID, t, ... |
| `src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.memory.repository.adapter.go` | row, record, UpdateTransactionProjection, jobID, ListExportChunks, ... |
| `src/features/transaction-query-api/tests/transaction-query-api.tracing_test.go` | rec, t, h, gotTid, traceID, ... |
| `src/features/transaction-state-machine/service/transaction-state-machine.service.go` | err, err, ctx, input, err, ... |
| `src/features/workflow-definitions/contracts/workflow-definitions.types.go` | WorkflowDefinitionResponse, Message, Meta, StatusCode, Retryable, ... |
| `src/features/workflow-definitions/service/workflow-definitions.service.go` | offset, specHash, limit, ctx, u, ... |
| `src/features/workflow-definitions/tests/workflow-definitions.e2e_test.go` | correlationID, getRecorder, mux, repo, mux, ... |
| `src/infra/auth/middleware.go` | bodyTenantMismatch, tenantID, denied, r, err, ... |
| `src/infra/chassis/chassis_hardening_test.go` | recorder, t, closure@43, guarded, down, ... |
| `src/infra/chassis/health.go` | NewHealthCoordinator, HealthCoordinator, isReady, isLive, h, ... |
| `src/infra/chassis/middleware.go` | writeProblem, WriteHeader, code, closure@21, code, ... |
| `src/infra/observability/layers.go` | RecordError, options, err, err |
| `src/infra/observability/logger.go` | ctx, msg, val, key, writer, ... |
| `src/infra/observability/middleware.go` | routerCtx, reported, ctx, rootSpan, ctx, ... |
| `src/infra/observability/observability_test.go` | logger, closure@61, rec, req, t, ... |
| `src/infra/observability/tracing_config.go` | resource, res, serviceName, err, ctx |
| `src/infra/observability/tracing_layers_test.go` | response, mux, path, handler, method, ... |

## Entry Points

- `src/features/transaction-state-machine/service/transaction-state-machine.service.go::TransactionStateMachineService.TransitionState`
- `src/features/transaction-state-machine/service/transaction-state-machine.service.go::TransactionStateMachineService.InitializeState`
- `src/features/crash-recovery/service/crash-recovery.service.go::CrashRecoveryService.Start`
- `src/features/operational-dashboard/tests/operational-dashboard.tracing_test.go::TestOperationalDashboard_PreviewActionHandler`
- `src/features/transaction-query-api/tests/transaction-query-api.tracing_test.go::TestTransactionQueryAPI_AggregateEndpoint`

## Connected Communities

- **infra/observability +23 dirs** (33 cross-edges)
- **domain/rules +54 dirs** (22 cross-edges)
- **infrastructure/adapters +12 dirs** (16 cross-edges)
- **infra/observability +61 dirs** (16 cross-edges)
- **infra/observability +1 dirs** (15 cross-edges)
- **workflow-definitions/tests +21 dirs** (14 cross-edges)
- **distributed-tracing/tests +16 dirs** (13 cross-edges)
- **infra/observability +38 dirs** (12 cross-edges)
- **v1/handlers +42 dirs** (11 cross-edges)
- **infrastructure/adapters +43 dirs** (11 cross-edges)
- **. +4 dirs · ListSagas** (10 cross-edges)
- **workflow-definitions/tests +34 dirs** (8 cross-edges)
- **dead-letter-queue/tests +28 dirs** (8 cross-edges)
- **infra/chassis +2 dirs · TestErrorSanitizerKeepsSafeClie…** (7 cross-edges)
- **infrastructure/adapters +18 dirs** (7 cross-edges)
- **infra/config +20 dirs** (7 cross-edges)
- **. +10 dirs** (6 cross-edges)
- **. +2 dirs · writeError · . · dead-letter-queue.handler** (4 cross-edges)
- **. +2 dirs · writeError · . · transaction-query-api.handler** (4 cross-edges)
- **infra/auth +3 dirs** (4 cross-edges)
- **features · TestSagaService_BusinessKeyDedu…** (4 cross-edges)
- **infra/observability · forwardToOtel** (3 cross-edges)
- **infrastructure/adapters +20 dirs** (3 cross-edges)
- **tenant-isolation/service +9 dirs** (3 cross-edges)
- **infra/chassis +2 dirs · Run** (3 cross-edges)
- **features/transaction-query-api · TransactionQueryServiceDeps** (2 cross-edges)
- **features/dead-letter-queue · TestScenario_OverrideNeedsAnExa…** (2 cross-edges)
- **rest/v1 · GetOverview** (2 cross-edges)
- **. +4 dirs · Write** (2 cross-edges)
- **tenant-isolation/tests +3 dirs** (2 cross-edges)
- **. +1 dirs · TestRun_ServeRefusesProductionW…** (2 cross-edges)
- **infrastructure/adapters +25 dirs** (2 cross-edges)
- **infra/chassis +4 dirs** (2 cross-edges)
- **features/inbox-deduplication · PruneExpired** (1 cross-edges)
- **infra/chassis +2 dirs · TestDrainCancelsStragglingHandl…** (1 cross-edges)
- **v1/handlers +10 dirs** (1 cross-edges)
- **domain/rules +29 dirs** (1 cross-edges)
- **. +1 dirs · normalizeEndpoint** (1 cross-edges)
- **features/dead-letter-queue · EvaluateReplayIdempotency** (1 cross-edges)
- **infrastructure/adapters +17 dirs** (1 cross-edges)
- **features/operational-dashboard · NewDashboardService** (1 cross-edges)
- **features/crash-recovery · TestStepReconciliationClassific…** (1 cross-edges)
- **. +6 dirs** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-412")
explore(operation:"context", task:"understand infra/observability +20 dirs", format:"gcx")
relations(operation:"usages", target:{symbol:"src/features/transaction-state-machine/service/transaction-state-machine.service.go::TransactionStateMachineService.TransitionState"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
