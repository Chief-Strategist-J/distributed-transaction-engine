---
name: gortex-domain-rules-3-dirs-queryerror
description: "Work in the domain/rules +3 dirs · queryError area — 238 symbols across 11 files (75% cohesion)"
---

# domain/rules +3 dirs · queryError

238 symbols | 11 files | 75% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `src/features/transaction-query-api/contracts/transaction-query-api.types.go`
- `src/features/transaction-query-api/domain/rules/transaction-query-api.aggregate.rules.go`
- `src/features/transaction-query-api/domain/rules/transaction-query-api.authorization.rules.go`
- `src/features/transaction-query-api/domain/rules/transaction-query-api.cost.rules.go`
- `src/features/transaction-query-api/domain/rules/transaction-query-api.money.rules.go`
- `src/features/transaction-query-api/domain/rules/transaction-query-api.normalization.rules.go`
- `src/features/transaction-query-api/domain/rules/transaction-query-api.pagination.rules.go`
- `src/features/transaction-query-api/domain/rules/transaction-query-api.registry.rules.go`
- `src/features/transaction-query-api/domain/rules/transaction-query-api.validation.rules.go`
- `src/shared/errors/application.error.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | LoadLocation, ParseInLocation |
| `src/features/transaction-query-api/contracts/transaction-query-api.types.go` | Size, Store, Selective, TenantID, AsOfSequence, ... |
| `src/features/transaction-query-api/domain/rules/transaction-query-api.aggregate.rules.go` | validateAggregateExpression, validateMoneyAggregate, err, err, state, ... |
| `src/features/transaction-query-api/domain/rules/transaction-query-api.authorization.rules.go` | principal, IsEnumerationSensitive |
| `src/features/transaction-query-api/domain/rules/transaction-query-api.cost.rules.go` | tokens, timeBound, tokens, input, message, ... |
| `src/features/transaction-query-api/domain/rules/transaction-query-api.money.rules.go` | RootCurrency, uniformCurrency, index, node, groupFixesCurrency, ... |
| `src/features/transaction-query-api/domain/rules/transaction-query-api.normalization.rules.go` | parseErr, resolveTimeLiteral, instant, value, instant, ... |
| `src/features/transaction-query-api/domain/rules/transaction-query-api.pagination.rules.go` | duplicate, filter, key, ValidateCursorClaims, now, ... |
| `src/features/transaction-query-api/domain/rules/transaction-query-api.registry.rules.go` | definition, operator, SupportsOperator, supported |
| `src/features/transaction-query-api/domain/rules/transaction-query-api.validation.rules.go` | children, seen, collection, err, state, ... |
| `src/shared/errors/application.error.go` | Rule, ErrorDetail, Issue, Field |

## Connected Communities

- **infra/observability +38 dirs** (13 cross-edges)
- **domain/rules +29 dirs** (9 cross-edges)
- **domain/rules +54 dirs** (8 cross-edges)
- **workflow-definitions/tests +34 dirs** (5 cross-edges)
- **features/transaction-query-api · DerivePrincipal** (3 cross-edges)
- **infra/observability +61 dirs** (3 cross-edges)
- **domain/rules · IsTimeBounded** (2 cross-edges)
- **features/transaction-query-api · HasEntitlement** (2 cross-edges)
- **infrastructure/adapters +43 dirs** (2 cross-edges)
- **domain/rules · isSelective** (1 cross-edges)
- **infrastructure/adapters +25 dirs** (1 cross-edges)
- **. +10 dirs** (1 cross-edges)
- **transaction-query-api/contracts +4 dirs** (1 cross-edges)
- **domain/rules +2 dirs** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-324")
explore(operation:"context", task:"understand domain/rules +3 dirs · queryError", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
