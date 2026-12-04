---
name: gortex-tenant-isolation-service-9-dirs
description: "Work in the tenant-isolation/service +9 dirs area — 524 symbols across 15 files (74% cohesion)"
---

# tenant-isolation/service +9 dirs

524 symbols | 15 files | 74% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `src/features/inbox-deduplication/tests/inbox-deduplication.scenario_test.go`
- `src/features/parallel-execution/tests/parallel-execution.scenario_test.go`
- `src/features/tenant-isolation/contracts/tenant-isolation.schema.go`
- `src/features/tenant-isolation/contracts/tenant-isolation.types.go`
- `src/features/tenant-isolation/domain/rules/tenant-isolation.rules.go`
- `src/features/tenant-isolation/infrastructure/adapters/tenant-isolation.memory.repository.adapter.go`
- `src/features/tenant-isolation/infrastructure/ports/tenant-isolation.repository.port.go`
- `src/features/tenant-isolation/service/tenant-isolation.access.service.go`
- `src/features/tenant-isolation/service/tenant-isolation.quarantine.service.go`
- `src/features/tenant-isolation/service/tenant-isolation.quota.service.go`
- `src/features/tenant-isolation/tests/tenant-isolation.integration_test.go`
- `src/features/tenant-isolation/tests/tenant-isolation.postgres.integration_test.go`
- `src/features/tenant-isolation/tests/tenant-isolation.rules_test.go`
- `src/shared/errors/application.error.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | Background |
| `src/features/inbox-deduplication/tests/inbox-deduplication.scenario_test.go` | f, TestScenario_PruneRejectsUnsafeArguments, err, t, err, ... |
| `src/features/parallel-execution/tests/parallel-execution.scenario_test.go` | group, TestScenario_FailedCancelCommandsAreReportedNotSwallowed, repo, svc, stored, ... |
| `src/features/tenant-isolation/contracts/tenant-isolation.schema.go` | input, input |
| `src/features/tenant-isolation/contracts/tenant-isolation.types.go` | SagaQuotaReservation, SuspensionReason, CrossTenantReferenceInput, Action, ReasonCode, ... |
| `src/features/tenant-isolation/domain/rules/tenant-isolation.rules.go` | kindDefined, status, reason, byKind, reason, ... |
| `src/features/tenant-isolation/infrastructure/adapters/tenant-isolation.memory.repository.adapter.go` | ListSecurityEvents |
| `src/features/tenant-isolation/infrastructure/ports/tenant-isolation.repository.port.go` | SagaQuotaServicePort, TenantAccessServicePort |
| `src/features/tenant-isolation/service/tenant-isolation.access.service.go` | span, input, ids, input, resolved, ... |
| `src/features/tenant-isolation/service/tenant-isolation.quarantine.service.go` | err, span, EvaluateMessageTenant, err, status, ... |
| `src/features/tenant-isolation/service/tenant-isolation.quota.service.go` | tenant, spanCtx, ctx, quota, spanCtx, ... |
| `src/features/tenant-isolation/tests/tenant-isolation.integration_test.go` | services, err, services, err, closure@104, ... |
| `src/features/tenant-isolation/tests/tenant-isolation.postgres.integration_test.go` | err, app, t, version, billing, ... |
| `src/features/tenant-isolation/tests/tenant-isolation.rules_test.go` | err, applicationError, err, scope, TestEvaluateAdmissionTableIsExhaustiveAndExact, ... |
| `src/shared/errors/application.error.go` | message, NewQuotaExceededError |

## Connected Communities

- **infra/observability +23 dirs** (18 cross-edges)
- **infra/observability +38 dirs** (15 cross-edges)
- **dead-letter-queue/tests +28 dirs** (14 cross-edges)
- **domain/rules +54 dirs** (12 cross-edges)
- **infra/observability +20 dirs** (10 cross-edges)
- **infra/observability +61 dirs** (8 cross-edges)
- **infra/config +20 dirs** (7 cross-edges)
- **infrastructure/adapters +43 dirs** (6 cross-edges)
- **infrastructure/adapters +17 dirs** (5 cross-edges)
- **tenant-isolation/tests +3 dirs** (4 cross-edges)
- **features/tenant-isolation · ServicesDeps** (3 cross-edges)
- **infrastructure/adapters +18 dirs** (2 cross-edges)
- **features/inbox-deduplication · PruneExpired** (2 cross-edges)
- **v1/handlers +42 dirs** (2 cross-edges)
- **features/tenant-isolation · buildQuarantineRecord** (2 cross-edges)
- **infra/chassis +4 dirs** (1 cross-edges)
- **. +10 dirs** (1 cross-edges)
- **v1/handlers +10 dirs** (1 cross-edges)
- **distributed-tracing/tests +16 dirs** (1 cross-edges)
- **domain/rules +29 dirs** (1 cross-edges)
- **. +4 dirs · As** (1 cross-edges)
- **. +2 dirs · HandleBranchCompletion** (1 cross-edges)
- **features/tenant-isolation · EvaluateMessageTenant** (1 cross-edges)
- **features/tenant-isolation · SecurityEventRecord** (1 cross-edges)
- **infra/observability +1 dirs** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-436")
explore(operation:"context", task:"understand tenant-isolation/service +9 dirs", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
