---
name: gortex-infra-config-6-dirs
description: "Work in the infra/config +6 dirs area — 232 symbols across 12 files (78% cohesion)"
---

# infra/config +6 dirs

232 symbols | 12 files | 78% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `src/features/transactional-outbox/contracts/outbox.types.go`
- `src/features/transactional-outbox/domain/machines/outbox.machine.go`
- `src/features/transactional-outbox/index.go`
- `src/features/transactional-outbox/service/outbox.service.go`
- `src/features/transactional-outbox/tests/outbox.machine_test.go`
- `src/features/transactional-outbox/tests/outbox.rules_test.go`
- `src/features/transactional-outbox/tests/outbox.scenario_test.go`
- `src/infra/config/auth_config.go`
- `src/infra/config/config_test.go`
- `src/infra/config/database_config.go`
- `src/infra/config/messaging_config.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | Until, New |
| `src/features/transactional-outbox/contracts/outbox.types.go` | ClaimOutboxEventsInput, LeaseDuration, TenantID, BatchLimit, Topic, ... |
| `src/features/transactional-outbox/domain/machines/outbox.machine.go` | NewOutboxStateMachine, OutboxStateMachine |
| `src/features/transactional-outbox/index.go` | deps, ServiceDeps, NewStateMachine, NewService, Service, ... |
| `src/features/transactional-outbox/service/outbox.service.go` | relayErr, ctx, err, Repo, Tracer, ... |
| `src/features/transactional-outbox/tests/outbox.machine_test.go` | closure@35, t, machine, unknownTopic, transient, ... |
| `src/features/transactional-outbox/tests/outbox.rules_test.go` | TestClassifyPublishError, t, testCases, closure@51, tc |
| `src/features/transactional-outbox/tests/outbox.scenario_test.go` | second, batches, topic, unpublished, f, ... |
| `src/infra/config/auth_config.go` | validateJWT |
| `src/infra/config/config_test.go` | closure@387, closure@389, closure@386, cases, good, ... |
| `src/infra/config/database_config.go` | mode, environment, err, validateTransportSecurity, Validate |
| `src/infra/config/messaging_config.go` | validateSecurity, brokers, environment, Validate |

## Connected Communities

- **dead-letter-queue/tests +28 dirs** (13 cross-edges)
- **infra/observability +38 dirs** (9 cross-edges)
- **domain/rules +54 dirs** (8 cross-edges)
- **tenant-isolation/service +9 dirs** (5 cross-edges)
- **. +10 dirs** (5 cross-edges)
- **infra/config +20 dirs** (4 cross-edges)
- **infra/observability +20 dirs** (4 cross-edges)
- **workflow-definitions/tests +21 dirs** (3 cross-edges)
- **. +3 dirs · withIdentityHeaders** (3 cross-edges)
- **. +4 dirs · ListSagas** (2 cross-edges)
- **distributed-tracing/tests +16 dirs** (2 cross-edges)
- **infra/observability +23 dirs** (2 cross-edges)
- **domain/rules +29 dirs** (2 cross-edges)
- **v1/handlers +42 dirs** (2 cross-edges)
- **workflow-definitions/tests +34 dirs** (2 cross-edges)
- **infra/observability +61 dirs** (2 cross-edges)
- **features · buildKafkaMessage** (1 cross-edges)
- **transactional-outbox/tests · TestPostgresOutbox_PartitionKey… · outbox.postgres.integration_test (34)** (1 cross-edges)
- **features/transactional-outbox · NewKafkaPublisherAdapterWithOpt…** (1 cross-edges)
- **infrastructure/adapters +12 dirs** (1 cross-edges)
- **. +5 dirs** (1 cross-edges)
- **. +4 dirs · Evaluate5LayerAuthorization** (1 cross-edges)
- **features · CanTransitionOutboxStatus** (1 cross-edges)
- **infrastructure/adapters +43 dirs** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-367")
explore(operation:"context", task:"understand infra/config +6 dirs", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
