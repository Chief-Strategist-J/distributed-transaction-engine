---
name: gortex-domain-rules-2-dirs
description: "Work in the domain/rules +2 dirs area — 256 symbols across 6 files (79% cohesion)"
---

# domain/rules +2 dirs

256 symbols | 6 files | 79% cohesion

## When to Use

Use this skill when working on files in:
- ``
- `src/features/transaction-query-api/contracts/transaction-query-api.schema.go`
- `src/features/transaction-query-api/contracts/transaction-query-api.types.go`
- `src/features/transaction-query-api/domain/rules/transaction-query-api.normalization.rules.go`
- `src/features/transaction-query-api/domain/rules/transaction-query-api.registry.rules.go`
- `src/features/transaction-query-api/domain/rules/transaction-query-api.validation.rules.go`

## Key Files

| File | Symbols |
|------|---------|
| `` | IsSpace, ValidString, RuneCountInString, DecodeRuneInString, utf8 |
| `src/features/transaction-query-api/contracts/transaction-query-api.schema.go` | operator, parseInList, text, err, parseSortKey, ... |
| `src/features/transaction-query-api/contracts/transaction-query-api.types.go` | ValueKind, Text, Query, Kind, Field, ... |
| `src/features/transaction-query-api/domain/rules/transaction-query-api.normalization.rules.go` | now, sign, RelativeExpression, err, resolveValueTime, ... |
| `src/features/transaction-query-api/domain/rules/transaction-query-api.registry.rules.go` | definition, AllowedEnumValues, audience |
| `src/features/transaction-query-api/domain/rules/transaction-query-api.validation.rules.go` | err, typeValues, state, definition, candidate, ... |

## Connected Communities

- **domain/rules +3 dirs · queryError** (10 cross-edges)
- **transaction-query-api/contracts +4 dirs** (8 cross-edges)
- **domain/rules +29 dirs** (7 cross-edges)
- **infra/observability +38 dirs** (7 cross-edges)
- **. +1 dirs · scanPunctuation** (5 cross-edges)
- **workflow-definitions/tests +34 dirs** (4 cross-edges)
- **domain/rules +54 dirs** (4 cross-edges)
- **. +3 dirs · withIdentityHeaders** (3 cross-edges)
- **. +3 dirs · TestSchema_LimitRangeErrorShape** (3 cross-edges)
- **infra/config +20 dirs** (2 cross-edges)
- **infra/observability +61 dirs** (1 cross-edges)
- **domain/rules · projectMoney** (1 cross-edges)
- **. +2 dirs · ToMinorUnits** (1 cross-edges)
- **. +4 dirs · Evaluate5LayerAuthorization** (1 cross-edges)
- **. +3 dirs · resolveRelative** (1 cross-edges)
- **infra/observability +2 dirs** (1 cross-edges)
- **infra/observability +20 dirs** (1 cross-edges)
- **. +10 dirs** (1 cross-edges)
- **. +1 dirs · TestPostgresEveryNamedConstrain…** (1 cross-edges)
- **features/transaction-query-api · Node** (1 cross-edges)

## How to Explore

```
analyze(operation:"communities", id:"community-309")
explore(operation:"context", task:"understand domain/rules +2 dirs", format:"gcx")
```

_`format: "gcx"` returns the [GCX1 compact wire format](../../docs/wire-format.md) — round-trippable, ~27% fewer tokens than JSON. Drop it for JSON output; agents using `@gortex/wire` or the Go `github.com/gortexhq/gcx-go` package decode either._
