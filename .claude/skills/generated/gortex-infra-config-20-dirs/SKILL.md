---
name: gortex-infra-config-20-dirs
description: "Work in the infra/config +20 dirs area — 806 symbols across 38 files (77% cohesion)"
---

# infra/config +20 dirs

806 symbols | 38 files | 77% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `src/features/compensation-engine/tests/compensation.postgres.integration_test.go`
- `src/features/compensation-retry/tests/compensation-retry.postgres.integration_test.go`
- `src/features/dead-letter-queue/infrastructure/adapters/dead-letter-queue.idempotency.ledger.adapter.go`
- `src/features/dead-letter-queue/tests/dead-letter-queue.scenario_test.go`
- `src/features/fencing-tokens/tests/fencing-tokens.postgres.integration_test.go`
- `src/features/idempotency-keys/tests/idempotency-keys.postgres.integration_test.go`
- `src/features/inbox-deduplication/infrastructure/adapters/inbox-deduplication.postgres.repository.adapter.go`
- `src/features/inbox-deduplication/tests/inbox-deduplication.postgres.integration_test.go`
- `src/features/inbox-deduplication/tests/inbox-deduplication.scenario_test.go`
- `src/features/optimistic-concurrency-control/tests/optimistic-concurrency-control.postgres.integration_test.go`
- `src/features/optimistic-concurrency-control/tests/optimistic-concurrency-control.scenario_test.go`
- `src/features/parallel-execution/tests/parallel-execution.postgres.integration_test.go`
- `src/features/parallel-execution/tests/parallel-execution.tracing_test.go`
- `src/features/sequential-execution/tests/sequential-execution.postgres.integration_test.go`
- `src/features/sequential-execution/tests/sequential-execution.tracing_test.go`
- `src/features/tenant-isolation/tests/tenant-isolation.postgres.integration_test.go`
- `src/features/transactional-outbox/infrastructure/adapters/outbox.kafka.publisher.adapter.go`
- `src/features/transactional-outbox/infrastructure/adapters/outbox.postgres.repository.adapter.go`
- `src/features/transactional-outbox/tests/outbox.kafka.integration_test.go`
- `src/features/transactional-outbox/tests/outbox.postgres.integration_test.go`
- `src/infra/chassis/chassis_hardening_test.go`
- `src/infra/chassis/health.go`
- `src/infra/config/auth_config.go`
- `src/infra/config/config.go`
- `src/infra/config/config_test.go`
- `src/infra/config/database_config.go`
- `src/infra/config/messaging_config.go`
- `src/infra/config/parallel_config.go`
- `src/infra/database/checksums.go`
- `src/infra/database/dsn_test.go`
- `src/infra/database/migrator.go`
- `src/infra/database/migrator_test.go`
- `src/infra/messaging/messaging_test.go`
- `src/infra/messaging/security_test.go`
- `src/infra/observability/sql_scope_test.go`
- `src/infra/observability/sqltrace.go`
- `tests/chaos/harness_test.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | Glob, Atoi, ReadFile, IsNotExist, json, ... |
| `src/features/compensation-engine/tests/compensation.postgres.integration_test.go` | t, err, host, password, port, ... |
| `src/features/compensation-retry/tests/compensation-retry.postgres.integration_test.go` | adapter, t, TestPostgres_Integration, db, connStr, ... |
| `src/features/dead-letter-queue/infrastructure/adapters/dead-letter-queue.idempotency.ledger.adapter.go` | tenantID, PostgresIdempotencyLedgerAdapter, ctx, FindExecutionState, idempotencyKey, ... |
| `src/features/dead-letter-queue/tests/dead-letter-queue.scenario_test.go` | err, lookupErr, err, admin, err, ... |
| `src/features/fencing-tokens/tests/fencing-tokens.postgres.integration_test.go` | dbname, host, ctx, db, dsn, ... |
| `src/features/idempotency-keys/tests/idempotency-keys.postgres.integration_test.go` | base, db, admin, newIdempotencyFixture, svc, ... |
| `src/features/inbox-deduplication/infrastructure/adapters/inbox-deduplication.postgres.repository.adapter.go` | NewPostgresInboxDeduplicationRepositoryAdapter, db |
| `src/features/inbox-deduplication/tests/inbox-deduplication.postgres.integration_test.go` | tracer, err, dsn, record, password, ... |
| `src/features/inbox-deduplication/tests/inbox-deduplication.scenario_test.go` | err, readErr, closure@60, base, svc, ... |
| `src/features/optimistic-concurrency-control/tests/optimistic-concurrency-control.postgres.integration_test.go` | name, openScratchInbox, t, closure@32, err, ... |
| `src/features/optimistic-concurrency-control/tests/optimistic-concurrency-control.scenario_test.go` | closure@40, closure@36, base, err, name, ... |
| `src/features/parallel-execution/tests/parallel-execution.postgres.integration_test.go` | t, cancel, host, password, user, ... |
| `src/features/parallel-execution/tests/parallel-execution.tracing_test.go` | port, ctx, err, err, err, ... |
| `src/features/sequential-execution/tests/sequential-execution.postgres.integration_test.go` | err, host, cancel, dbname, user, ... |
| `src/features/sequential-execution/tests/sequential-execution.tracing_test.go` | dispatcher, row, wfID, svc, startInput, ... |
| `src/features/tenant-isolation/tests/tenant-isolation.postgres.integration_test.go` | base, t, err, err, closure@77, ... |
| `src/features/transactional-outbox/infrastructure/adapters/outbox.kafka.publisher.adapter.go` | Close |
| `src/features/transactional-outbox/infrastructure/adapters/outbox.postgres.repository.adapter.go` | e, ctx, headersBytes, events, publishedAt, ... |
| `src/features/transactional-outbox/tests/outbox.kafka.integration_test.go` | request, publisher, header, partitions, address, ... |
| `src/features/transactional-outbox/tests/outbox.postgres.integration_test.go` | err, parsed, admin, db, dbname, ... |
| `src/infra/chassis/chassis_hardening_test.go` | t, TestRun_ProvisionTopicsCommandCreatesTheManifestTopics, cases, err, args, ... |
| `src/infra/chassis/health.go` | brokers, dialer, anyBrokerReachable, err, connection, ... |
| `src/infra/config/auth_config.go` | err, ApplyEnvironment, Leeway, values, firstSet, ... |
| `src/infra/config/config.go` | err, BindAddress, Sagas, val, maxIdle, ... |
| `src/infra/config/config_test.go` | err, err, TestAuthConfig_EnvironmentOverridesAndLoads, cfg, TestConfig_PasswordFileOverride, ... |
| `src/infra/config/database_config.go` | auto, enforced, ApplyEnvironment, root, value |
| `src/infra/config/messaging_config.go` | password, file, applySecurityEnvironment, err, tlsFlag, ... |
| `src/infra/config/parallel_config.go` | ConcurrencyLimit |
| `src/infra/database/checksums.go` | dir, err, file, actual, lock, ... |
| `src/infra/database/dsn_test.go` | db, hostile, base, err, parsed, ... |
| `src/infra/database/migrator.go` | err, RunMigrations, err, err, db, ... |
| `src/infra/database/migrator_test.go` | lock, rendered, err, err, err, ... |
| `src/infra/messaging/messaging_test.go` | t, err, writeManifest, path, content |
| `src/infra/messaging/security_test.go` | err, listener, certificate, closure@73, t, ... |
| `src/infra/observability/sql_scope_test.go` | files, body, file, t, err, ... |
| `src/infra/observability/sqltrace.go` | Ping, ctx, pinger, ok |
| `tests/chaos/harness_test.go` | err, db, parsed, err, name, ... |

## Entry Points

- `src/features/sequential-execution/tests/sequential-execution.tracing_test.go::TestSequentialExecution_EndToEndTracingAndRealDB`
- `src/features/parallel-execution/tests/parallel-execution.tracing_test.go::TestParallelExecution_EndToEndTracingAndRealDB`

## Connected Communities

- **workflow-definitions/tests +21 dirs** (32 cross-edges)
- **tenant-isolation/service +9 dirs** (24 cross-edges)
- **dead-letter-queue/tests +28 dirs** (23 cross-edges)
- **infra/observability +61 dirs** (14 cross-edges)
- **domain/rules +54 dirs** (13 cross-edges)
- **infra/observability +38 dirs** (12 cross-edges)
- **distributed-tracing/tests +16 dirs** (10 cross-edges)
- **v1/handlers +42 dirs** (9 cross-edges)
- **infra/observability +20 dirs** (8 cross-edges)
- **domain/rules +29 dirs** (8 cross-edges)
- **infrastructure/adapters +43 dirs** (6 cross-edges)
- **infra/chassis +2 dirs · Run** (6 cross-edges)
- **features/sequential-execution · HandleStepCompletion** (5 cross-edges)
- **. +3 dirs · withIdentityHeaders** (5 cross-edges)
- **features/inbox-deduplication · ProcessIncomingMessage** (4 cross-edges)
- **infra/chassis +4 dirs** (4 cross-edges)
- **. +2 dirs · HandleBranchCompletion** (4 cross-edges)
- **features/fencing-tokens · TestIntegration_FencingLeaseLif…** (4 cross-edges)
- **features/transactional-outbox · NewKafkaPublisherAdapterWithOpt…** (3 cross-edges)
- **. +1 dirs · normalizeEndpoint** (3 cross-edges)
- **workflow-definitions/tests +34 dirs** (3 cross-edges)
- **infra/observability +23 dirs** (2 cross-edges)
- **. +6 dirs** (2 cross-edges)
- **. +3 dirs · TestConfig_EnvOverrides** (2 cross-edges)
- **infrastructure/adapters +12 dirs** (2 cross-edges)
- **infrastructure/adapters +25 dirs** (2 cross-edges)
- **infra/config +2 dirs** (2 cross-edges)
- **. +10 dirs** (2 cross-edges)
- **. +3 dirs · EvaluateDrift** (2 cross-edges)
- **features/parallel-execution · TestParallelExecutionMachine_Jo…** (1 cross-edges)
- **features/parallel-execution · NewPostgresAdapter** (1 cross-edges)
- **features/compensation-retry · NewPostgresCompensationRetryRep…** (1 cross-edges)
- **features/parallel-execution · ParallelExecutionServiceDeps** (1 cross-edges)
- **features · TestSagaService_BusinessKeyDedu…** (1 cross-edges)
- **features/sequential-execution · TestPostgresSequentialExecution…** (1 cross-edges)
- **features/sequential-execution · EvaluateStepSuccess** (1 cross-edges)
- **infra/messaging · ReconcileSecure** (1 cross-edges)
- **. +2 dirs · RelayPending** (1 cross-edges)
- **features/fencing-tokens · TestScenario_EveryTakeoverRound…** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-451")
explore(operation:"context", task:"understand infra/config +20 dirs", format:"gcx")
relations(operation:"usages", target:{symbol:"src/features/sequential-execution/tests/sequential-execution.tracing_test.go::TestSequentialExecution_EndToEndTracingAndRealDB"}, format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
