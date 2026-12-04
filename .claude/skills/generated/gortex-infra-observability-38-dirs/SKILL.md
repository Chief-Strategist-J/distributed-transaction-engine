---
name: gortex-infra-observability-38-dirs
description: "Work in the infra/observability +38 dirs area — 585 symbols across 48 files (59% cohesion)"
---

# infra/observability +38 dirs

585 symbols | 48 files | 59% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `src/features/audit-trail/domain/rules/audit-trail.rules.go`
- `src/features/audit-trail/infrastructure/adapters/audit-trail.memory.repository.adapter.go`
- `src/features/audit-trail/tests/integration_test.go`
- `src/features/audit-trail/tests/rules_test.go`
- `src/features/authentication-authorization/contracts/authentication-authorization.types.go`
- `src/features/authentication-authorization/infrastructure/adapters/authentication-authorization.memory.repository.adapter.go`
- `src/features/authentication-authorization/tests/authentication-authorization.edgecases_test.go`
- `src/features/compensation-engine/index.go`
- `src/features/compensation-engine/tests/compensation.rules_test.go`
- `src/features/dead-letter-queue/tests/dead-letter-queue.schema_test.go`
- `src/features/distributed-tracing/domain/rules/distributed-tracing.rules.go`
- `src/features/distributed-tracing/tests/rules_test.go`
- `src/features/fencing-tokens/infrastructure/adapters/fencing-tokens.memory.repository.adapter.go`
- `src/features/idempotency-keys/contracts/idempotency-keys.schema.go`
- `src/features/parallel-execution/contracts/parallel-execution.types.go`
- `src/features/parallel-execution/service/parallel-execution.service.go`
- `src/features/parallel-execution/tests/parallel-execution.scenario_test.go`
- `src/features/reconciliation-engine/infrastructure/adapters/reconciliation-engine.memory.repository.adapter.go`
- `src/features/reconciliation-engine/tests/reconciliation-engine.integration_test.go`
- `src/features/retry-policies/domain/rules/retry-policies.rules.go`
- `src/features/saga-orchestration/domain/rules/saga-orchestration.rules.go`
- `src/features/saga-orchestration/infrastructure/adapters/saga-orchestration.repository.adapter.go`
- `src/features/saga-orchestration/tests/saga_execution_rules_test.go`
- `src/features/saga-orchestration/tests/saga_execution_service_test.go`
- `src/features/tenant-isolation/domain/machines/tenant-isolation.machine.go`
- `src/features/tenant-isolation/domain/rules/tenant-isolation.rules.go`
- `src/features/tenant-isolation/tests/tenant-isolation.machine_test.go`
- `src/features/transaction-query-api/domain/rules/transaction-query-api.masking.rules.go`
- `src/features/transaction-query-api/domain/rules/transaction-query-api.normalization.rules.go`
- `src/features/transaction-query-api/domain/rules/transaction-query-api.registry.rules.go`
- `src/features/transaction-query-api/domain/workflows/transaction-query-api.search.workflow.go`
- `src/features/transaction-query-api/index.go`
- `src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.postgres.view.repository.adapter.go`
- `src/features/transaction-query-api/service/transaction-query-api.service.go`
- `src/features/transaction-query-api/tests/transaction-query-api.edgecases_test.go`
- `src/features/transaction-query-api/tests/transaction-query-api.integration_test.go`
- `src/features/transactional-outbox/infrastructure/adapters/outbox.kafka.publisher.adapter.go`
- `src/features/transactional-outbox/tests/outbox.scenario_test.go`
- `src/features/workflow-definitions/infrastructure/adapters/workflow-definitions.repository.adapter.go`
- `src/features/workflow-definitions/tests/workflow-definitions.rules_test.go`
- `src/infra/chassis/middleware.go`
- `src/infra/database/checksums.go`
- `src/infra/observability/goroutine.go`
- `src/infra/observability/instrumentation_coverage_test.go`
- `src/infra/observability/layers.go`
- `src/infra/observability/sqltrace.go`
- `src/infra/observability/tracing_layers_test.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | DecodeString, utf16, Stack, int32, uint64, ... |
| `src/features/audit-trail/domain/rules/audit-trail.rules.go` | lowerKey, nestedMap, exists, sensitiveKeys, v, ... |
| `src/features/audit-trail/infrastructure/adapters/audit-trail.memory.repository.adapter.go` | tenantID, limit, item, results, results, ... |
| `src/features/audit-trail/tests/integration_test.go` | t, quarantined, err, repo, svc, ... |
| `src/features/audit-trail/tests/rules_test.go` | input, nested, t, masked, ok, ... |
| `src/features/authentication-authorization/contracts/authentication-authorization.types.go` | Scopes, ExpiresAt, AllowedCIDRs, RegisterAPIKeyCommand, TenantID, ... |
| `src/features/authentication-authorization/infrastructure/adapters/authentication-authorization.memory.repository.adapter.go` | limit, results, results, tenantID, principalID, ... |
| `src/features/authentication-authorization/tests/authentication-authorization.edgecases_test.go` | registered, svc, registered, index, cases, ... |
| `src/features/compensation-engine/index.go` | RepositoryPort |
| `src/features/compensation-engine/tests/compensation.rules_test.go` | TestBuildCompensationPlan_Reversal, plan, forwardSteps, err, t |
| `src/features/dead-letter-queue/tests/dead-letter-queue.schema_test.go` | files, TestSchema_RegistryReferencesExistingSchemasAndCoversEmittedEvents, emitted, err, t, ... |
| `src/features/distributed-tracing/domain/rules/distributed-tracing.rules.go` | err, err, err, traceID, parts, ... |
| `src/features/distributed-tracing/tests/rules_test.go` | ok, inv, invalids, t, TestParseTraceparent_InvalidFormats |
| `src/features/fencing-tokens/infrastructure/adapters/fencing-tokens.memory.repository.adapter.go` | ctx, GetAudits, limit, result, tenantID, ... |
| `src/features/idempotency-keys/contracts/idempotency-keys.schema.go` | right, compareUTF16, left, index, rightUnits, ... |
| `src/features/parallel-execution/contracts/parallel-execution.types.go` | TenantID, Branches, QuorumCount, StartParallelGroupInput, EffectType, ... |
| `src/features/parallel-execution/service/parallel-execution.service.go` | group, ctx, ch, i, cleaned, ... |
| `src/features/parallel-execution/tests/parallel-execution.scenario_test.go` | failures, blocked, policy, branches, parallelexecutionService, ... |
| `src/features/reconciliation-engine/infrastructure/adapters/reconciliation-engine.memory.repository.adapter.go` | ctx, tenantID, result, rec, result, ... |
| `src/features/reconciliation-engine/tests/reconciliation-engine.integration_test.go` | status, resolvedList, sagaID, err, r, ... |
| `src/features/retry-policies/domain/rules/retry-policies.rules.go` | currentFingerprint, i, fingerprintHistory, IsDeterministicError, consecutive |
| `src/features/saga-orchestration/domain/rules/saga-orchestration.rules.go` | topoOrder, FindInitialExecutableSteps, stepDef, stepID, initialSteps, ... |
| `src/features/saga-orchestration/infrastructure/adapters/saga-orchestration.repository.adapter.go` | ListSagas, end, result, result, offset, ... |
| `src/features/saga-orchestration/tests/saga_execution_rules_test.go` | compSet, t, fwd, comp, TestRules_ComputeReverseCompensationChain, ... |
| `src/features/saga-orchestration/tests/saga_execution_service_test.go` | TestSagaService_DistinctIdempotencyKeysAndOutputPropagation, sagaRepo, dispatcher, tenantID, wfService, ... |
| `src/features/tenant-isolation/domain/machines/tenant-isolation.machine.go` | ListTenantStatusTransitions, transitions, To, From, closure@29, ... |
| `src/features/tenant-isolation/domain/rules/tenant-isolation.rules.go` | hasDeniedHostSuffix, suffix, host |
| `src/features/tenant-isolation/tests/tenant-isolation.machine_test.go` | t, TestListTenantStatusTransitionsIsDeterministic, TestOffboardedIsTerminal, t, transition, ... |
| `src/features/transaction-query-api/domain/rules/transaction-query-api.masking.rules.go` | negative, digits, digits, exponent, digits, ... |
| `src/features/transaction-query-api/domain/rules/transaction-query-api.normalization.rules.go` | normalized, canonical, node, member, normalizeGroup, ... |
| `src/features/transaction-query-api/domain/rules/transaction-query-api.registry.rules.go` | column, cost, row, previous, candidate, ... |
| `src/features/transaction-query-api/domain/workflows/transaction-query-api.search.workflow.go` | progressed, step, ordered, finished, duplicate, ... |
| `src/features/transaction-query-api/index.go` | NewMemoryAdapter |
| `src/features/transaction-query-api/infrastructure/adapters/transaction-query-api.postgres.view.repository.adapter.go` | builder, function, text, function, text, ... |
| `src/features/transaction-query-api/service/transaction-query-api.service.go` | plan, err, cursorStr, ok, principal, ... |
| `src/features/transaction-query-api/tests/transaction-query-api.edgecases_test.go` | t, tc, resp, tenant, principal, ... |
| `src/features/transaction-query-api/tests/transaction-query-api.integration_test.go` | TestTransactionQueryAPI_SearchAndDetailIntegration, detail, t, err, ctx, ... |
| `src/features/transactional-outbox/infrastructure/adapters/outbox.kafka.publisher.adapter.go` | err, requests, request, messages, index, ... |
| `src/features/transactional-outbox/tests/outbox.scenario_test.go` | TestScenario_WholeBatchIsPublishedInOneCall, published, f, index, t |
| `src/features/workflow-definitions/infrastructure/adapters/workflow-definitions.repository.adapter.go` | ListByTenant, tenantID, end, ok, offset, ... |
| `src/features/workflow-definitions/tests/workflow-definitions.rules_test.go` | TestWorkflowRules_MultipleRootsSingleComponentValid, steps, result, TestWorkflowRules_ValidLinearDAG, steps, ... |
| `src/infra/chassis/middleware.go` | Write, payload |
| `src/infra/database/checksums.go` | entries, dir, MigrationFiles, entry, err, ... |
| `src/infra/observability/goroutine.go` | id, shard, stack, registryShard, tracked, ... |
| `src/infra/observability/instrumentation_coverage_test.go` | function, violations, t, reportViolations, identifier, ... |
| `src/infra/observability/layers.go` | id, releaseTracked, id, markTracked, tracked |
| `src/infra/observability/sqltrace.go` | statement, call, describeStatement, fields, matched, ... |
| `src/infra/observability/tracing_layers_test.go` | want, cases, got, input, TestSanitizeTextRedactsSensitiveValues, ... |

## Connected Communities

- **workflow-definitions/tests +34 dirs** (24 cross-edges)
- **domain/rules +29 dirs** (24 cross-edges)
- **domain/rules +54 dirs** (21 cross-edges)
- **tenant-isolation/service +9 dirs** (15 cross-edges)
- **dead-letter-queue/tests +28 dirs** (13 cross-edges)
- **workflow-definitions/tests +21 dirs** (8 cross-edges)
- **infra/observability +61 dirs** (7 cross-edges)
- **v1/handlers +42 dirs** (6 cross-edges)
- **features · TestSagaService_BusinessKeyDedu…** (5 cross-edges)
- **infra/observability +20 dirs** (5 cross-edges)
- **distributed-tracing/tests +16 dirs** (5 cross-edges)
- **infrastructure/adapters +43 dirs** (4 cross-edges)
- **infra/observability +23 dirs** (4 cross-edges)
- **infrastructure/adapters +25 dirs** (3 cross-edges)
- **infra/chassis +4 dirs** (3 cross-edges)
- **infra/config +6 dirs** (3 cross-edges)
- **infra/auth +3 dirs** (2 cross-edges)
- **infra/config +20 dirs** (2 cross-edges)
- **infrastructure/adapters +12 dirs** (2 cross-edges)
- **. +10 dirs** (2 cross-edges)
- **. +1 dirs · normalizeEndpoint** (2 cross-edges)
- **. +3 dirs · EvaluateDrift** (2 cross-edges)
- **domain/rules +6 dirs** (2 cross-edges)
- **features/transaction-query-api · TransactionQueryServiceDeps** (2 cross-edges)
- **infra/observability +2 dirs** (1 cross-edges)
- **features · buildKafkaMessage** (1 cross-edges)
- **. +2 dirs · TestVerifier_RejectsAttackTokens** (1 cross-edges)
- **domain/rules +3 dirs · FormatExportCell** (1 cross-edges)
- **tenant-isolation/tests +3 dirs** (1 cross-edges)
- **. +3 dirs · TestSchema_LimitRangeErrorShape** (1 cross-edges)
- **. +2 dirs · writeError · . · transaction-query-api.handler** (1 cross-edges)
- **dead-letter-queue/tests** (1 cross-edges)
- **features/transaction-query-api · Node** (1 cross-edges)
- **features/reconciliation-engine · MemoryReconciliationRepositoryA…** (1 cross-edges)
- **features/reconciliation-engine · TestReconciliationMachineValidT…** (1 cross-edges)
- **features/parallel-execution · TestParallelExecutionMachine_Jo…** (1 cross-edges)
- **features/parallel-execution · ParallelExecutionServiceDeps** (1 cross-edges)
- **authentication-authorization/contracts +3 dirs** (1 cross-edges)
- **domain/rules · NormalizeNode** (1 cross-edges)
- **infrastructure/adapters +5 dirs** (1 cross-edges)
- **. +4 dirs · As** (1 cross-edges)
- **features/compensation-engine · BuildCompensationPlan** (1 cross-edges)
- **features/reconciliation-engine · EvaluateReconciliationInput** (1 cross-edges)
- **. +3 dirs · withIdentityHeaders** (1 cross-edges)
- **. +2 dirs · HandleBranchCompletion** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-321")
explore(operation:"context", task:"understand infra/observability +38 dirs", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
