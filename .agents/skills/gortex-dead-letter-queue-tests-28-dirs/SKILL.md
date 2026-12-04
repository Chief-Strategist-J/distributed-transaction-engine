---
name: gortex-dead-letter-queue-tests-28-dirs
description: "Work in the dead-letter-queue/tests +28 dirs area — 586 symbols across 37 files (65% cohesion)"
---

# dead-letter-queue/tests +28 dirs

586 symbols | 37 files | 65% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `external-call::dep:github.com/google/uuid`
- `src/api/rest/v1/handlers/audit-trail.handler.go`
- `src/features/audit-trail/contracts/audit-trail.types.go`
- `src/features/audit-trail/domain/machines/audit-trail.machine.go`
- `src/features/audit-trail/index.go`
- `src/features/audit-trail/service/audit-trail.service.go`
- `src/features/audit-trail/tests/integration_test.go`
- `src/features/audit-trail/tests/tracing_test.go`
- `src/features/authentication-authorization/contracts/authentication-authorization.types.go`
- `src/features/authentication-authorization/service/authentication-authorization.service.go`
- `src/features/dead-letter-queue/contracts/dead-letter-queue.schema.go`
- `src/features/dead-letter-queue/contracts/dead-letter-queue.types.go`
- `src/features/dead-letter-queue/domain/machines/dead-letter-queue.machine.go`
- `src/features/dead-letter-queue/domain/rules/dead-letter-queue.rules.go`
- `src/features/dead-letter-queue/infrastructure/adapters/dead-letter-queue.memory.repository.adapter.go`
- `src/features/dead-letter-queue/service/dead-letter-queue.service.go`
- `src/features/dead-letter-queue/tests/dead-letter-queue.integration_test.go`
- `src/features/dead-letter-queue/tests/dead-letter-queue.rules_test.go`
- `src/features/dead-letter-queue/tests/dead-letter-queue.scenario_test.go`
- `src/features/dead-letter-queue/tests/dead-letter-queue.schema_test.go`
- `src/features/dead-letter-queue/tests/dead-letter-queue.tracing_test.go`
- `src/features/distributed-tracing/contracts/distributed-tracing.types.go`
- `src/features/distributed-tracing/domain/rules/distributed-tracing.rules.go`
- `src/features/distributed-tracing/service/distributed-tracing.service.go`
- `src/features/manual-intervention/service/manual-intervention.service.go`
- `src/features/parallel-execution/tests/parallel-execution.postgres.integration_test.go`
- `src/features/reconciliation-engine/service/reconciliation-engine.service.go`
- `src/features/tenant-isolation/infrastructure/adapters/tenant-isolation.system.runtime.adapter.go`
- `src/features/tenant-isolation/tests/tenant-isolation.postgres.integration_test.go`
- `src/features/tenant-isolation/tests/tenant-isolation.schema_test.go`
- `src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.memory.repository.adapter.go`
- `src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.system.runtime.adapter.go`
- `src/features/transaction-query-api/tests/transaction-query-api.edgecases_test.go`
- `src/features/workflow-versioning/contracts/workflow-versioning.types.go`
- `src/features/workflow-versioning/service/workflow-versioning.service.go`
- `src/infra/observability/middleware.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | Read, rand, hex, EncodeToString |
| `external-call::dep:github.com/google/uuid` | github.com/google/uuid |
| `src/api/rest/v1/handlers/audit-trail.handler.go` | r, cloned, enrichCaptureCommand, err, cid, ... |
| `src/features/audit-trail/contracts/audit-trail.types.go` | KeyID, Signature, TenantID, TenantID, CaptureOutboxEventCommand, ... |
| `src/features/audit-trail/domain/machines/audit-trail.machine.go` | CreateNewSegmentID |
| `src/features/audit-trail/index.go` | NewMemoryRepository |
| `src/features/audit-trail/service/audit-trail.service.go` | headHash, alreadyChained, b, res, prevHash, ... |
| `src/features/audit-trail/tests/integration_test.go` | events, tenantID, chainerCmd, secretKey, repo, ... |
| `src/features/audit-trail/tests/tracing_test.go` | secret, keyID, svc, err, tenantID, ... |
| `src/features/authentication-authorization/contracts/authentication-authorization.types.go` | AllowedMethods, SPIFFEID, KeyPrefix, TenantID, SecretKey, ... |
| `src/features/authentication-authorization/service/authentication-authorization.service.go` | now, record, err, b, span, ... |
| `src/features/dead-letter-queue/contracts/dead-letter-queue.schema.go` | input |
| `src/features/dead-letter-queue/contracts/dead-letter-queue.types.go` | MoneyAtStakeCents, CorrelationID, OutcomeClass, StepType, AttemptID, ... |
| `src/features/dead-letter-queue/domain/machines/dead-letter-queue.machine.go` | DeadLetterMachine, NewDeadLetterMachine |
| `src/features/dead-letter-queue/domain/rules/dead-letter-queue.rules.go` | NewDeadLetterRules, disposition, DeadLetterRules, RequiresSecondApprover, CanAdmit, ... |
| `src/features/dead-letter-queue/infrastructure/adapters/dead-letter-queue.memory.repository.adapter.go` | OutboxEvents |
| `src/features/dead-letter-queue/service/dead-letter-queue.service.go` | tr, span, r, WriteOffRecord, deps, ... |
| `src/features/dead-letter-queue/tests/dead-letter-queue.integration_test.go` | resolved, fp, err, repo, admitInput, ... |
| `src/features/dead-letter-queue/tests/dead-letter-queue.rules_test.go` | admissible, r, TestRules_RequiresSecondApprover, t, r, ... |
| `src/features/dead-letter-queue/tests/dead-letter-queue.scenario_test.go` | t, found, ledger, key, bare, ... |
| `src/features/dead-letter-queue/tests/dead-letter-queue.schema_test.go` | admitAndCapturePayload, repo, err, svc, t |
| `src/features/dead-letter-queue/tests/dead-letter-queue.tracing_test.go` | ctx, err, ctx, rootSpan, fetched, ... |
| `src/features/distributed-tracing/contracts/distributed-tracing.types.go` | MaxSpans, TenantID, SamplingRate, StepName, ActivateDeepSessionCommand, ... |
| `src/features/distributed-tracing/domain/rules/distributed-tracing.rules.go` | b, GenerateTraceID, swallowedErr1, GenerateSpanID, b, ... |
| `src/features/distributed-tracing/service/distributed-tracing.service.go` | record, closure@227, ctx, ActivateDeepSession, err, ... |
| `src/features/manual-intervention/service/manual-intervention.service.go` | buildAuditRecord, rawUUID, nextState, input, publicID, ... |
| `src/features/parallel-execution/tests/parallel-execution.postgres.integration_test.go` | workflowDefID, now, err, err, out, ... |
| `src/features/reconciliation-engine/service/reconciliation-engine.service.go` | rawUUID, decision, buildAnomalyRecord, input, externalID, ... |
| `src/features/tenant-isolation/infrastructure/adapters/tenant-isolation.system.runtime.adapter.go` | prefix, NewPublicID, random, err |
| `src/features/tenant-isolation/tests/tenant-isolation.postgres.integration_test.go` | public, tc, err, TestPostgresQuarantineAndSecurityEventConstraints, quarantine, ... |
| `src/features/tenant-isolation/tests/tenant-isolation.schema_test.go` | closure@47, closure@48, t, closure@50, closure@49, ... |
| `src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.memory.repository.adapter.go` | parsed, newID, injected, FindTransactionSagaID, err, ... |
| `src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.system.runtime.adapter.go` | prefix, err, random, NewPublicID |
| `src/features/transaction-query-api/tests/transaction-query-api.edgecases_test.go` | t, record, i, seedTransactions, svc, ... |
| `src/features/workflow-versioning/contracts/workflow-versioning.types.go` | AssignedAt, WorkflowName, CorrelationID, ExternalID, PublicID, ... |
| `src/features/workflow-versioning/service/workflow-versioning.service.go` | bucket, query, bundleID, buildCohortRecord |
| `src/infra/observability/middleware.go` | b, generateRandomHex, byteLen, err |

## Entry Points

- `src/features/audit-trail/service/audit-trail.service.go::AuditTrailService.CreateCheckpoint`
- `src/features/authentication-authorization/service/authentication-authorization.service.go::AuthenticationAuthorizationService.Authorize`
- `src/features/authentication-authorization/service/authentication-authorization.service.go::AuthenticationAuthorizationService.RegisterAPIKey`
- `src/features/authentication-authorization/service/authentication-authorization.service.go::AuthenticationAuthorizationService.RevokeCredential`
- `src/features/distributed-tracing/service/distributed-tracing.service.go::DistributedTracingService.ActivateDeepSession`

## Connected Communities

- **infra/observability +20 dirs** (30 cross-edges)
- **infra/observability +23 dirs** (29 cross-edges)
- **distributed-tracing/tests +16 dirs** (26 cross-edges)
- **domain/rules +54 dirs** (23 cross-edges)
- **workflow-definitions/tests +34 dirs** (20 cross-edges)
- **tenant-isolation/service +9 dirs** (17 cross-edges)
- **workflow-definitions/tests +21 dirs** (13 cross-edges)
- **infra/observability +38 dirs** (8 cross-edges)
- **infra/observability +61 dirs** (8 cross-edges)
- **infrastructure/adapters +12 dirs** (8 cross-edges)
- **v1/handlers +42 dirs** (7 cross-edges)
- **infrastructure/adapters +43 dirs** (5 cross-edges)
- **domain/rules +29 dirs** (3 cross-edges)
- **. +4 dirs · Write** (3 cross-edges)
- **infrastructure/adapters +20 dirs** (3 cross-edges)
- **infra/config +20 dirs** (2 cross-edges)
- **. +4 dirs · Evaluate5LayerAuthorization** (2 cross-edges)
- **infrastructure/adapters +17 dirs** (2 cross-edges)
- **. +2 dirs · ValidateAPIKeySecret** (1 cross-edges)
- **features/dead-letter-queue · TestScenario_OverrideNeedsAnExa…** (1 cross-edges)
- **infrastructure/adapters +25 dirs** (1 cross-edges)
- **features/audit-trail · AuditEventRecord** (1 cross-edges)
- **features/workflow-versioning · WorkflowVersionMigrationRecord** (1 cross-edges)
- **v1/handlers +10 dirs** (1 cross-edges)
- **. +4 dirs · As** (1 cross-edges)
- **features/dead-letter-queue · MemoryIdempotencyLedgerAdapter** (1 cross-edges)
- **infra/config +2 dirs** (1 cross-edges)
- **features/parallel-execution · NewPostgresAdapter** (1 cross-edges)
- **. +3 dirs · EvaluateDrift** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-306")
explore(operation:"context", task:"understand dead-letter-queue/tests +28 dirs", format:"gcx")
relations(operation:"usages", target:{symbol:"src/features/audit-trail/service/audit-trail.service.go::AuditTrailService.CreateCheckpoint"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
