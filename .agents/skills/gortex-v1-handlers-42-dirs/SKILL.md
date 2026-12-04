---
name: gortex-v1-handlers-42-dirs
description: "Work in the v1/handlers +42 dirs area — 364 symbols across 69 files (69% cohesion)"
---

# v1/handlers +42 dirs

364 symbols | 69 files | 69% cohesion

## When to Use

Use this skill when working on files in:
- `src/api/rest/v1/handlers/audit-trail.handler.go`
- `src/api/rest/v1/handlers/authentication-authorization.handler.go`
- `src/api/rest/v1/handlers/compensation-engine.handler.go`
- `src/api/rest/v1/handlers/compensation-retry.handler.go`
- `src/api/rest/v1/handlers/crash-recovery.handler.go`
- `src/api/rest/v1/handlers/dead-letter-queue.handler.go`
- `src/api/rest/v1/handlers/distributed-tracing.handler.go`
- `src/api/rest/v1/handlers/fencing-tokens.handler.go`
- `src/api/rest/v1/handlers/idempotency-keys.handler.go`
- `src/api/rest/v1/handlers/inbox-deduplication.handler.go`
- `src/api/rest/v1/handlers/manual-intervention.handler.go`
- `src/api/rest/v1/handlers/operational-dashboard.handler.go`
- `src/api/rest/v1/handlers/optimistic-concurrency-control.handler.go`
- `src/api/rest/v1/handlers/parallel-execution.handler.go`
- `src/api/rest/v1/handlers/reconciliation-engine.handler.go`
- `src/api/rest/v1/handlers/retry-policies.handler.go`
- `src/api/rest/v1/handlers/saga-orchestration.handler.go`
- `src/api/rest/v1/handlers/scheduled-execution.handler.go`
- `src/api/rest/v1/handlers/sequential-execution.handler.go`
- `src/api/rest/v1/handlers/transaction-query-api.handler.go`
- `src/api/rest/v1/handlers/transaction-state-machine.handler.go`
- `src/api/rest/v1/handlers/transactional-outbox.handler.go`
- `src/api/rest/v1/handlers/workflow-versioning.handler.go`
- `src/features/audit-trail/index.go`
- `src/features/audit-trail/infrastructure/adapters/audit-trail.postgres.repository.adapter.go`
- `src/features/audit-trail/service/audit-trail.service.go`
- `src/features/authentication-authorization/contracts/authentication-authorization.types.go`
- `src/features/authentication-authorization/index.go`
- `src/features/authentication-authorization/infrastructure/adapters/authentication-authorization.postgres.repository.adapter.go`
- `src/features/authentication-authorization/service/authentication-authorization.service.go`
- `src/features/authentication-authorization/tests/authentication-authorization.edgecases_test.go`
- `src/features/authentication-authorization/tests/integration_test.go`
- `src/features/authentication-authorization/tests/tracing_test.go`
- `src/features/compensation-engine/index.go`
- `src/features/compensation-retry/index.go`
- `src/features/crash-recovery/index.go`
- `src/features/crash-recovery/infrastructure/adapters/crash-recovery.postgres.repository.adapter.go`
- `src/features/crash-recovery/service/crash-recovery.service.go`
- `src/features/dead-letter-queue/index.go`
- `src/features/fencing-tokens/index.go`
- `src/features/idempotency-keys/index.go`
- `src/features/idempotency-keys/infrastructure/adapters/idempotency-keys.postgres.repository.adapter.go`
- `src/features/idempotency-keys/service/idempotency-keys.service.go`
- `src/features/operational-dashboard/index.go`
- `src/features/operational-dashboard/infrastructure/adapters/operational-dashboard.postgres.repository.adapter.go`
- `src/features/optimistic-concurrency-control/index.go`
- `src/features/parallel-execution/index.go`
- `src/features/parallel-execution/infrastructure/adapters/parallel-execution.memory.repository.adapter.go`
- `src/features/reconciliation-engine/index.go`
- `src/features/reconciliation-engine/service/reconciliation-engine.service.go`
- `src/features/retry-policies/index.go`
- `src/features/retry-policies/infrastructure/adapters/retry-policies.postgres.repository.adapter.go`
- `src/features/retry-policies/service/retry-policies.service.go`
- `src/features/retry-policies/tests/retry-policies.integration_test.go`
- `src/features/retry-policies/tests/retry-policies.tracing_test.go`
- `src/features/saga-orchestration/infrastructure/adapters/saga-orchestration.postgres.repository.adapter.go`
- `src/features/saga-orchestration/service/saga-poller.service.go`
- `src/features/scheduled-execution/index.go`
- `src/features/scheduled-execution/service/scheduled-execution.service.go`
- `src/features/sequential-execution/index.go`
- `src/features/tenant-isolation/index.go`
- `src/features/transactional-outbox/index.go`
- `src/features/transactional-outbox/infrastructure/adapters/outbox.kafka.publisher.adapter.go`
- `src/features/workflow-versioning/index.go`
- `src/features/workflow-versioning/service/workflow-versioning.service.go`
- `src/infra/chassis/spec.go`
- `src/infra/observability/logger.go`
- `src/infra/observability/tracer.go`
- `src/main.go`

## Key Files

| File | Symbols |
|------|---------|
| `src/api/rest/v1/handlers/audit-trail.handler.go` | service, NewAuditTrailHandler |
| `src/api/rest/v1/handlers/authentication-authorization.handler.go` | service, NewAuthenticationAuthorizationHandler |
| `src/api/rest/v1/handlers/compensation-engine.handler.go` | NewCompensationHandler, service |
| `src/api/rest/v1/handlers/compensation-retry.handler.go` | NewCompensationRetryHandler, service |
| `src/api/rest/v1/handlers/crash-recovery.handler.go` | NewCrashRecoveryHandler, service |
| `src/api/rest/v1/handlers/dead-letter-queue.handler.go` | service, NewDeadLetterQueueHandler |
| `src/api/rest/v1/handlers/distributed-tracing.handler.go` | service, NewDistributedTracingHandler |
| `src/api/rest/v1/handlers/fencing-tokens.handler.go` | NewFencingTokensHandler, service |
| `src/api/rest/v1/handlers/idempotency-keys.handler.go` | service, NewIdempotencyKeysHandler |
| `src/api/rest/v1/handlers/inbox-deduplication.handler.go` | NewInboxDeduplicationHandler, service |
| `src/api/rest/v1/handlers/manual-intervention.handler.go` | service, NewManualInterventionHandler |
| `src/api/rest/v1/handlers/operational-dashboard.handler.go` | NewOperationalDashboardHandler, service |
| `src/api/rest/v1/handlers/optimistic-concurrency-control.handler.go` | service, NewOCCHandler |
| `src/api/rest/v1/handlers/parallel-execution.handler.go` | NewParallelExecutionHandler, service |
| `src/api/rest/v1/handlers/reconciliation-engine.handler.go` | service, NewReconciliationHandler |
| `src/api/rest/v1/handlers/retry-policies.handler.go` | NewRetryPoliciesHandler, service |
| `src/api/rest/v1/handlers/saga-orchestration.handler.go` | NewSagaHandler, s |
| `src/api/rest/v1/handlers/scheduled-execution.handler.go` | service, NewScheduledExecutionHandler |
| `src/api/rest/v1/handlers/sequential-execution.handler.go` | service, NewSequentialExecutionHandler |
| `src/api/rest/v1/handlers/transaction-query-api.handler.go` | NewTransactionQueryHandler, service |
| `src/api/rest/v1/handlers/transaction-state-machine.handler.go` | s, NewTransactionStateMachineHandler |
| `src/api/rest/v1/handlers/transactional-outbox.handler.go` | service, NewOutboxHandler |
| `src/api/rest/v1/handlers/workflow-versioning.handler.go` | NewWorkflowVersioningHandler, service |
| `src/features/audit-trail/index.go` | NewService, AuditTrailService, db, NewDefaultService, repo, ... |
| `src/features/audit-trail/infrastructure/adapters/audit-trail.postgres.repository.adapter.go` | db, NewAuditTrailPostgresRepositoryAdapter |
| `src/features/audit-trail/service/audit-trail.service.go` | NewAuditTrailService, ServiceDeps, deps, tracer, tracer, ... |
| `src/features/authentication-authorization/contracts/authentication-authorization.types.go` | TenantID, ExpiresAt, TenantID, ClientIP, AuthenticateServiceCommand, ... |
| `src/features/authentication-authorization/index.go` | auditSvc, ServiceDeps, NewService, repo, deps, ... |
| `src/features/authentication-authorization/infrastructure/adapters/authentication-authorization.postgres.repository.adapter.go` | db, NewAuthPostgresRepositoryAdapter |
| `src/features/authentication-authorization/service/authentication-authorization.service.go` | tracer, Tracer, NewAuthenticationAuthorizationService, AuditSvc, Verifier, ... |
| `src/features/authentication-authorization/tests/authentication-authorization.edgecases_test.go` | svc, err, TestEdgeCases_AuthenticateTokenFailsClosedWithoutVerifier, t |
| `src/features/authentication-authorization/tests/integration_test.go` | err, err, auditRepo, err, err, ... |
| `src/features/authentication-authorization/tests/tracing_test.go` | err, err, repo, svc, err, ... |
| `src/features/compensation-engine/index.go` | Service, ServiceDeps, NewMemoryAdapter, deps, NewService, ... |
| `src/features/compensation-retry/index.go` | CompensationRetryService, NewService, CompensationRetryMachine, NewCompensationRetryMachine, deps, ... |
| `src/features/crash-recovery/index.go` | NewService, repo, db, CrashRecoveryService, CrashRecoveryConfig, ... |
| `src/features/crash-recovery/infrastructure/adapters/crash-recovery.postgres.repository.adapter.go` | db, NewPostgresCrashRecoveryRepositoryAdapter |
| `src/features/crash-recovery/service/crash-recovery.service.go` | repo, cfg, sagaService, NewCrashRecoveryService |
| `src/features/dead-letter-queue/index.go` | deps, db, IdempotencyLedgerPort, DeadLetterRules, NewService, ... |
| `src/features/fencing-tokens/index.go` | NewService, ServiceDeps, NewMemoryAdapter, FencingTokensService, deps |
| `src/features/idempotency-keys/index.go` | IdempotencyService, deps, NewPostgresAdapter, db, ServiceDeps, ... |
| `src/features/idempotency-keys/infrastructure/adapters/idempotency-keys.postgres.repository.adapter.go` | NewPostgresIdempotencyRepositoryAdapter, db, DBExecutor |
| `src/features/idempotency-keys/service/idempotency-keys.service.go` | NewService, ServiceDeps, Tracer, tracer, tracer, ... |
| `src/features/operational-dashboard/index.go` | NewMemoryRepository, DashboardRepositoryPort, db, NewPostgresRepository |
| `src/features/operational-dashboard/infrastructure/adapters/operational-dashboard.postgres.repository.adapter.go` | NewDashboardPostgresRepositoryAdapter, db |
| `src/features/optimistic-concurrency-control/index.go` | NewMemoryAdapter, NewService, ServiceDeps, deps, OCCService |
| `src/features/parallel-execution/index.go` | NewMemoryDispatcher, NewMemoryAdapter, MemoryAdapter, MemoryDispatcher |
| `src/features/parallel-execution/infrastructure/adapters/parallel-execution.memory.repository.adapter.go` | NewMemoryParallelDispatcherAdapter, NewMemoryParallelExecutionRepositoryAdapter |
| `src/features/reconciliation-engine/index.go` | ReconciliationService, deps, NewService, ServiceDeps |
| `src/features/reconciliation-engine/service/reconciliation-engine.service.go` | Repo, Machine, deps, Rules, ServiceDeps, ... |
| `src/features/retry-policies/index.go` | db, NewService, NewPostgresAdapter, ServiceDeps, RepositoryPort, ... |
| `src/features/retry-policies/infrastructure/adapters/retry-policies.postgres.repository.adapter.go` | DBExecutor, db, NewPostgresRetryRepositoryAdapter |
| `src/features/retry-policies/service/retry-policies.service.go` | Tracer, breaker, tracer, breaker, NewService, ... |
| `src/features/retry-policies/tests/retry-policies.integration_test.go` | breakerDecision, i, decision, svc, TestEndToEnd_RetryEvaluationLifecycle, ... |
| `src/features/retry-policies/tests/retry-policies.tracing_test.go` | input, TestRetryPoliciesTracingLifecycle, ctx, t, tracer, ... |
| `src/features/saga-orchestration/infrastructure/adapters/saga-orchestration.postgres.repository.adapter.go` | db, NewPostgresSagaRepositoryAdapter |
| `src/features/saga-orchestration/service/saga-poller.service.go` | handled, workerID, pollInterval, sagaService, logger, ... |
| `src/features/scheduled-execution/index.go` | deps, NewMemoryAdapter, ScheduledExecutionService, NewService, ServiceDeps |
| `src/features/scheduled-execution/service/scheduled-execution.service.go` | Repo, deps, NewService, Machine, ServiceDeps, ... |
| `src/features/sequential-execution/index.go` | NewMemoryAdapter, MemoryAdapter |
| `src/features/tenant-isolation/index.go` | NewMemoryAdapter |
| `src/features/transactional-outbox/index.go` | db, NewMemoryPublisher, PostgresAdapter, MemoryPublisher, NewPostgresAdapter |
| `src/features/transactional-outbox/infrastructure/adapters/outbox.kafka.publisher.adapter.go` | NewMemoryKafkaPublisherAdapter |
| `src/features/workflow-versioning/index.go` | NewMemoryAdapter, deps, WorkflowVersioningService, NewService, ServiceDeps |
| `src/features/workflow-versioning/service/workflow-versioning.service.go` | ServiceDeps, tracer, Repo, Tracer, NewWorkflowVersioningService, ... |
| `src/infra/chassis/spec.go` | Contracts, Tier, Cache, Drain, JobSpec, ... |
| `src/infra/observability/logger.go` | closure@70, GetLogger |
| `src/infra/observability/tracer.go` | name, NewTracer |
| `src/main.go` | closure@74, describeService, closure@444, closure@518 |

## Entry Points

- `src/main.go::describeService`
- `src/features/authentication-authorization/tests/integration_test.go::TestAuth_LifecycleAndEnforcement`

## Connected Communities

- **workflow-definitions/tests +34 dirs** (17 cross-edges)
- **infra/observability +20 dirs** (11 cross-edges)
- **dead-letter-queue/tests +28 dirs** (9 cross-edges)
- **distributed-tracing/tests +16 dirs** (6 cross-edges)
- **infra/config +20 dirs** (5 cross-edges)
- **tenant-isolation/service +9 dirs** (5 cross-edges)
- **domain/rules +29 dirs** (4 cross-edges)
- **features/fencing-tokens · TestIntegration_FencingLeaseLif…** (3 cross-edges)
- **infra/observability +61 dirs** (3 cross-edges)
- **workflow-definitions/tests +21 dirs** (3 cross-edges)
- **features/retry-policies · Evaluate** (3 cross-edges)
- **features/optimistic-concurrency-control · MutateWithOCC** (3 cross-edges)
- **infra/config +2 dirs** (3 cross-edges)
- **infra/observability +38 dirs** (3 cross-edges)
- **infra/chassis +2 dirs · Run** (3 cross-edges)
- **features/transaction-state-machine · TestEndToEndLifecycleFromCreati…** (2 cross-edges)
- **features/compensation-engine · TestCompensationEngine_RealPost…** (2 cross-edges)
- **features/sequential-execution · HandleStepCompletion** (2 cross-edges)
- **features · TestSagaService_BusinessKeyDedu…** (2 cross-edges)
- **infra/config · TestInboxConfig_DefaultsAndOver…** (2 cross-edges)
- **features/inbox-deduplication · ProcessIncomingMessage** (2 cross-edges)
- **features/manual-intervention · TestManualInterventionServiceIn…** (2 cross-edges)
- **infra/observability +23 dirs** (2 cross-edges)
- **authentication-authorization/tests** (2 cross-edges)
- **infra/config +6 dirs** (2 cross-edges)
- **features/tenant-isolation · ServicesDeps** (2 cross-edges)
- **features/transactional-outbox · TestEdgeCases_RejectedInsertLea…** (1 cross-edges)
- **features/dead-letter-queue · NewPostgresAdapter** (1 cross-edges)
- **features/idempotency-keys · Ingest** (1 cross-edges)
- **features/parallel-execution · TestParallelExecutionMachine_Jo…** (1 cross-edges)
- **features/scheduled-execution · NewPostgresScheduledExecutionRe…** (1 cross-edges)
- **rest/v1 · writeError · fencing-tokens.handler** (1 cross-edges)
- **rest/v1 · Commit** (1 cross-edges)
- **rest/v1 · IngestMessage** (1 cross-edges)
- **rest/v1 · GetOverview** (1 cross-edges)
- **features/manual-intervention · TestManualInterventionRulesDeri…** (1 cross-edges)
- **features/reconciliation-engine · MemoryReconciliationRepositoryA…** (1 cross-edges)
- **features/scheduled-execution · TestScheduledExecutionRulesOver…** (1 cross-edges)
- **rest/v1 · TriggerCompensation** (1 cross-edges)
- **infrastructure/adapters +43 dirs** (1 cross-edges)
- **infrastructure/adapters +12 dirs** (1 cross-edges)
- **infrastructure/adapters +20 dirs** (1 cross-edges)
- **features/manual-intervention · NewPostgresManualInterventionRe…** (1 cross-edges)
- **features/transactional-outbox · NewKafkaPublisherAdapterWithOpt…** (1 cross-edges)
- **features/compensation-engine · NewPostgresAdapter** (1 cross-edges)
- **features/parallel-execution · ParallelExecutionServiceDeps** (1 cross-edges)
- **infra/observability +6 dirs** (1 cross-edges)
- **features/workflow-versioning · TestPromotionMachine_Decisions** (1 cross-edges)
- **rest/v1 · writeError · distributed-tracing.handler** (1 cross-edges)
- **. +2 dirs · writeError · . · transaction-query-api.handler** (1 cross-edges)
- **features/fencing-tokens · TestScenario_EveryTakeoverRound…** (1 cross-edges)
- **features/reconciliation-engine · NewPostgresReconciliationReposi…** (1 cross-edges)
- **features/reconciliation-engine · TestReconciliationMachineValidT…** (1 cross-edges)
- **features/transaction-query-api · TransactionQueryServiceDeps** (1 cross-edges)
- **infra/messaging +2 dirs** (1 cross-edges)
- **features/parallel-execution · NewPostgresAdapter** (1 cross-edges)
- **features/workflow-versioning · Transition** (1 cross-edges)
- **v1/handlers +2 dirs · StartSaga** (1 cross-edges)
- **features/compensation-retry · NewPostgresCompensationRetryRep…** (1 cross-edges)
- **rest/v1 · ListAnomalies** (1 cross-edges)
- **features/distributed-tracing · NewDistributedTracingService** (1 cross-edges)
- **infrastructure/adapters +25 dirs** (1 cross-edges)
- **v1/handlers +2 dirs · writeError** (1 cross-edges)
- **rest/v1 · Evaluate** (1 cross-edges)
- **features/workflow-versioning · NewPostgresAdapter** (1 cross-edges)
- **domain/rules +54 dirs** (1 cross-edges)
- **. +4 dirs · ListSagas** (1 cross-edges)
- **features/workflow-definitions** (1 cross-edges)
- **features/reconciliation-engine · EvaluateReconciliationInput** (1 cross-edges)
- **features/authentication-authorization · NewJWTTokenVerifierAdapter** (1 cross-edges)
- **features/manual-intervention · TestEdgeCases_UnauthenticatedMo…** (1 cross-edges)
- **features/sequential-execution · EvaluateStepSuccess** (1 cross-edges)
- **features/sequential-execution · TestPostgresSequentialExecution…** (1 cross-edges)
- **rest/v1 · Intervene** (1 cross-edges)
- **rest/v1 · writeError · authentication-authorization.handler** (1 cross-edges)
- **. +6 dirs** (1 cross-edges)
- **features/authentication-authorization · TestAuthRiskMachine_Transitions** (1 cross-edges)
- **v1/handlers +2 dirs · GetOrphans** (1 cross-edges)
- **features/transaction-state-machine · NewPostgresAdapter** (1 cross-edges)
- **features/scheduled-execution · TestScheduledExecutionMachineVa…** (1 cross-edges)
- **features/audit-trail · TestAuditChainMachine_Transitio…** (1 cross-edges)
- **features/distributed-tracing · NewPostgresRepository** (1 cross-edges)
- **rest/v1 · writeError · compensation-retry.handler** (1 cross-edges)
- **. +3 dirs · Mutate** (1 cross-edges)
- **. +2 dirs · RelayPending** (1 cross-edges)
- **. +2 dirs · writeError · . · dead-letter-queue.handler** (1 cross-edges)
- **rest/v1 · writeError · parallel-execution.handler** (1 cross-edges)
- **rest/v1 · CreateSchedule** (1 cross-edges)
- **features/inbox-deduplication · NewPruner** (1 cross-edges)
- **features/optimistic-concurrency-control · TestPostgresInputDedupeUsesTheI…** (1 cross-edges)
- **rest/v1 · writeError · audit-trail.handler** (1 cross-edges)
- **features/tenant-isolation · NewPostgresTenantIsolationRepos…** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-422")
explore(operation:"context", task:"understand v1/handlers +42 dirs", format:"gcx")
relations(operation:"usages", target:{symbol:"src/main.go::describeService"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
