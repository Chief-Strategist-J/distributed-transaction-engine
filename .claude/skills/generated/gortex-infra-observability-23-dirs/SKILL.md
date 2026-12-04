---
name: gortex-infra-observability-23-dirs
description: "Work in the infra/observability +23 dirs area — 505 symbols across 28 files (58% cohesion)"
---

# infra/observability +23 dirs

505 symbols | 28 files | 58% cohesion

## When to Use

Use this skill when working on files in:
- `src/features/audit-trail/contracts/audit-trail.types.go`
- `src/features/audit-trail/service/audit-trail.service.go`
- `src/features/compensation-retry/service/compensation-retry.service.go`
- `src/features/compensation-retry/tests/compensation-retry.tracing_test.go`
- `src/features/crash-recovery/contracts/crash-recovery.types.go`
- `src/features/crash-recovery/service/crash-recovery.service.go`
- `src/features/dead-letter-queue/contracts/dead-letter-queue.types.go`
- `src/features/dead-letter-queue/service/dead-letter-queue.service.go`
- `src/features/distributed-tracing/contracts/distributed-tracing.types.go`
- `src/features/distributed-tracing/service/distributed-tracing.service.go`
- `src/features/fencing-tokens/service/fencing-tokens.service.go`
- `src/features/idempotency-keys/contracts/idempotency-keys.types.go`
- `src/features/idempotency-keys/service/idempotency-keys.service.go`
- `src/features/manual-intervention/domain/rules/manual-intervention.rules.go`
- `src/features/manual-intervention/service/manual-intervention.service.go`
- `src/features/manual-intervention/tests/manual-intervention.rules_test.go`
- `src/features/reconciliation-engine/service/reconciliation-engine.service.go`
- `src/features/tenant-isolation/service/tenant-isolation.quarantine.service.go`
- `src/features/tenant-isolation/service/tenant-isolation.quota.service.go`
- `src/features/transaction-query-api/service/transaction-query-api.pipeline.service.go`
- `src/features/transactional-outbox/service/outbox.service.go`
- `src/features/workflow-versioning/contracts/workflow-versioning.types.go`
- `src/features/workflow-versioning/service/workflow-versioning.service.go`
- `src/features/workflow-versioning/tests/workflow-versioning.tracing_test.go`
- `src/infra/observability/layers.go`
- `src/infra/observability/observability_test.go`
- `src/infra/observability/tracer.go`
- `src/infra/observability/tracing_layers_test.go`

## Key Files

| File | Symbols |
|------|---------|
| `src/features/audit-trail/contracts/audit-trail.types.go` | TenantID, Limit, Action, MaskPII, ListAuditEventsQuery, ... |
| `src/features/audit-trail/service/audit-trail.service.go` | query, ctx, ListEvents, ctx, span, ... |
| `src/features/compensation-retry/service/compensation-retry.service.go` | tenantID, GetRecord, ctx, ctx, closure@233, ... |
| `src/features/compensation-retry/tests/compensation-retry.tracing_test.go` | TestTracing_SpanCreation, tracer, t, ctx, ctx, ... |
| `src/features/crash-recovery/contracts/crash-recovery.types.go` | TenantID, InitialPayload, WorkflowDefinitionID, CurrentState, SpecHash, ... |
| `src/features/crash-recovery/service/crash-recovery.service.go` | orphans, limit, span, ctx, ctx, ... |
| `src/features/dead-letter-queue/contracts/dead-letter-queue.types.go` | SagaID, Status, OutcomeClass, SchemaVersion, TenantID, ... |
| `src/features/dead-letter-queue/service/dead-letter-queue.service.go` | err, span, disp, nextState, span, ... |
| `src/features/distributed-tracing/contracts/distributed-tracing.types.go` | TraceID, ResolveAsyncLinkQuery, TenantID, SpanID, LinkType, ... |
| `src/features/distributed-tracing/service/distributed-tracing.service.go` | ResolveAsyncLink, ctx, linkRecord, ok, span, ... |
| `src/features/fencing-tokens/service/fencing-tokens.service.go` | GetAudits, span, limit, tenantID, ctx, ... |
| `src/features/idempotency-keys/contracts/idempotency-keys.types.go` | ResponseSnapshot, StatusCode, Headers, Body |
| `src/features/idempotency-keys/service/idempotency-keys.service.go` | span, snapshot, ctx, rec, span, ... |
| `src/features/manual-intervention/domain/rules/manual-intervention.rules.go` | role, ValidateOperatorRole |
| `src/features/manual-intervention/service/manual-intervention.service.go` | closure@113, ListAuditBySaga, tenantID, sagaID, ctx, ... |
| `src/features/manual-intervention/tests/manual-intervention.rules_test.go` | err, t, TestManualInterventionRulesRoleValidation, err, r |
| `src/features/reconciliation-engine/service/reconciliation-engine.service.go` | err, ReconciliationService, status, err, rules, ... |
| `src/features/tenant-isolation/service/tenant-isolation.quarantine.service.go` | closure@68, status, ListQuarantinedMessages, ctx, limit, ... |
| `src/features/tenant-isolation/service/tenant-isolation.quota.service.go` | input, span, UpdateSagaQuotaCounter, ctx, err, ... |
| `src/features/transaction-query-api/service/transaction-query-api.pipeline.service.go` | ctx, span, spanCtx, keyset, matches, ... |
| `src/features/transactional-outbox/service/outbox.service.go` | tenantID, closure@147, span, eventID, ctx, ... |
| `src/features/workflow-versioning/contracts/workflow-versioning.types.go` | IntegrityMatch, BundleID, VerifyIntegrityResult, VerifyIntegrityQuery, TenantID, ... |
| `src/features/workflow-versioning/service/workflow-versioning.service.go` | closure@44, closure@248, span, record, err, ... |
| `src/features/workflow-versioning/tests/workflow-versioning.tracing_test.go` | tracer, span, res, err, svc, ... |
| `src/infra/observability/layers.go` | hasMissed, options, End, hasFailed |
| `src/infra/observability/observability_test.go` | span, TestTracerAndErrorRecording, ctx, appErr, t, ... |
| `src/infra/observability/tracer.go` | StartSpan, attrs, location, StartLayerSpan, attrs, ... |
| `src/infra/observability/tracing_layers_test.go` | recorder, ok, rulesSet, namePrefix, t, ... |

## Connected Communities

- **infra/observability +20 dirs** (42 cross-edges)
- **domain/rules +54 dirs** (24 cross-edges)
- **infra/observability +38 dirs** (11 cross-edges)
- **v1/handlers +42 dirs** (11 cross-edges)
- **tenant-isolation/service +9 dirs** (8 cross-edges)
- **infra/observability +6 dirs** (7 cross-edges)
- **infra/observability +1 dirs** (7 cross-edges)
- **infrastructure/adapters +43 dirs** (5 cross-edges)
- **infrastructure/adapters +17 dirs** (3 cross-edges)
- **infra/config +20 dirs** (3 cross-edges)
- **features/dead-letter-queue · TestRules_EvaluateReplaySafety** (2 cross-edges)
- **workflow-definitions/tests +34 dirs** (2 cross-edges)
- **infra/observability · TraceValue** (2 cross-edges)
- **features/workflow-versioning · TestRules_ComputeAndVerifyBundl…** (2 cross-edges)
- **infra/observability +2 dirs** (2 cross-edges)
- **. +10 dirs** (2 cross-edges)
- **infra/observability +61 dirs** (2 cross-edges)
- **features/manual-intervention · TestManualInterventionRulesDeri…** (2 cross-edges)
- **distributed-tracing/tests +16 dirs** (2 cross-edges)
- **features/manual-intervention · TestManualInterventionServiceIn…** (2 cross-edges)
- **dead-letter-queue/tests +28 dirs** (2 cross-edges)
- **features/reconciliation-engine · EvaluateReconciliationInput** (1 cross-edges)
- **domain/rules +29 dirs** (1 cross-edges)
- **. +1 dirs · OpenTracedPostgres** (1 cross-edges)
- **domain/rules +3 dirs · FormatExportCell** (1 cross-edges)
- **features/workflow-versioning · WorkflowVersionMigrationRecord** (1 cross-edges)
- **features/dead-letter-queue · TestMachine_Transitions** (1 cross-edges)
- **v1/handlers +10 dirs** (1 cross-edges)
- **infra/config +6 dirs** (1 cross-edges)
- **. +4 dirs · Write** (1 cross-edges)
- **infrastructure/adapters +18 dirs** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-408")
explore(operation:"context", task:"understand infra/observability +23 dirs", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
