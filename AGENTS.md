<!-- gortex:communities:start -->
## Community Skills

| Area | Description | Explore |
|------|-------------|---------|
| Infrastructure Adapters 43 Dirs | 1094 symbols | `analyze(operation:"communities", id:"community-426")` |
| Infra Observability 61 Dirs | 1075 symbols | `analyze(operation:"communities", id:"community-205")` |
| Infra Config 20 Dirs | 806 symbols | `analyze(operation:"communities", id:"community-451")` |
| Domain Rules 29 Dirs | 689 symbols | `analyze(operation:"communities", id:"community-370")` |
| Infra Observability 20 Dirs | 652 symbols | `analyze(operation:"communities", id:"community-412")` |
| Dead Letter Queue Tests 28 Dirs | 586 symbols | `analyze(operation:"communities", id:"community-306")` |
| Infra Observability 38 Dirs | 585 symbols | `analyze(operation:"communities", id:"community-321")` |
| Domain Rules 54 Dirs | 542 symbols | `analyze(operation:"communities", id:"community-430")` |
| Tenant Isolation Service 9 Dirs | 524 symbols | `analyze(operation:"communities", id:"community-436")` |
| Infra Observability 23 Dirs | 505 symbols | `analyze(operation:"communities", id:"community-408")` |
| Workflow Definitions Tests 21 Dirs | 473 symbols | `analyze(operation:"communities", id:"community-444")` |
| Infrastructure Adapters 12 Dirs | 439 symbols | `analyze(operation:"communities", id:"community-405")` |
| V1 Handlers 42 Dirs | 364 symbols | `analyze(operation:"communities", id:"community-422")` |
| Workflow Definitions Tests 34 Dirs | 354 symbols | `analyze(operation:"communities", id:"community-327")` |
| Features Optimistic Concurrency Control Mutatewithocc | 281 symbols | `analyze(operation:"communities", id:"community-256")` |
| Infrastructure Adapters 18 Dirs | 277 symbols | `analyze(operation:"communities", id:"community-424")` |
| Infrastructure Adapters 17 Dirs | 264 symbols | `analyze(operation:"communities", id:"community-427")` |
| Domain Rules 2 Dirs | 256 symbols | `analyze(operation:"communities", id:"community-309")` |
| Domain Rules 3 Dirs Queryerror | 238 symbols | `analyze(operation:"communities", id:"community-324")` |
| Infra Config 6 Dirs | 232 symbols | `analyze(operation:"communities", id:"community-367")` |

<!-- gortex:communities:end -->

## Mandatory: no hardcoded values, no fake or in-memory adapters

- Never write hardcoded strings, numbers, URLs, ports, limits or timeouts in code. Read them from config, constants files or the contracts, and ask the owner when a value has no source.
- Never write in-memory, fake, stub or mock adapters or repositories in production code. Adapters talk to the real backing system (Postgres, NATS, Kubernetes, Docker, cloud APIs). If one already exists, delete it first. No fakes anywhere, tests included: every test uses the real database, broker and APIs.
- Contract order when rules conflict: integration, then data, then API, then domain. The harmonization contract settles any conflict between them.

## Trigger: `deploy agent`

Whenever the user says `"deploy agent"`, OR whenever you internally spawn, invoke, or delegate work to any subagent or swarm worker in any repository:
1. **Mandatory Read Gate:** Read `../llm-obs-policies/rules/contracts/agent-contract/v1.0-decomposition-contract/v1.0-decomposition-contract.md` and `v1.0-part-ix-multi-agent-delegation-and-handoff.md` before invoking any subagent or swarm worker.
2. **Decompose First:** Break the task into explicit sub-problems with typed interfaces, dependency order, and verification criteria per `v1.0-part-iv-interfaces-between-sub-problems.md` and `v1.0-part-vi-solving-and-verifying-each-piece.md` before calling `invoke_subagent` or `swarm`.
3. **Attest:** State the decomposition graph and handoff contracts before spawning agents.

## Contracts by task

The contracts are the files in `../llm-obs-policies/rules/contracts/contracts-by-task/`; edit the part that holds the rule. Run these gates before any change. A word such as "api" selects its TASK code; do not wait to be told which files apply.

- **GATE-1 Match.** Compare the request with the triggers below. Take every TASK code that matches, and check its "also load when" condition. TASK-13 applies before you say work is done. If nothing matches, ask.
- **GATE-2 Read.** Take the TASK-00 files and every file of each matched task (`api/001` means `api/001-*.md`, `api/*` means the whole folder) and read them as `../llm-obs-policies/rules/contracts/contracts-by-task/TASKS.md` says: every heading and rule line, and in full every section that holds a rule that applies or might apply. For `TASK-03` endpoints, see also `../llm-obs-policies/rules/contracts/contracts-by-task/build-api-endpoint.md` (checklist only; if it differs from a cited rule, the rule wins). For TASK-14 read the files in full. A summary does not count, and a matched line without its section does not count.
- **GATE-3 Declare.** Before editing, state the TASK codes, the file codes read, and the rule IDs and inline codes (such as `[API-001.01]`) that apply to this change. An inline code labels a line that uses must, never, forbidden or required; obey it where it states a rule. Codes are permanent: a new rule takes the next free number in its file.
- **GATE-4 Obey.** Every MUST and MUST NOT applies. If two rules disagree, contract-harmonization wins; if it does not settle it, stop and ask. Never invent a value: ask.
- **GATE-5 Prove.** Before saying done, list each declared rule ID as `met` (file:line or test run), `not met` or `not applicable` (reason). No evidence means `not met`.
- **GATE-6 Report.** Any `not met`, unread section or unrun check goes first in your reply.

A citation of a file named `vN.N-<name>-contract.md` means the folder `<name>/`.

| Code | When the request mentions | Read | Also load when |
|---|---|---|---|
| TASK-00 | every task | contract-harmonization/001,002 | - |
| TASK-01 | new feature, new module, scaffold | package-feature-structure/001,002,003; core-domain/003,007; contract-harmonization/001,003 | - |
| TASK-02 | business rule, validation, state, workflow, service, domain | core-domain/001,003,004,005,006,007 | - |
| TASK-03 | api, endpoint, route, REST, gRPC, GraphQL, handler, request, response, status code, OpenAPI, webhook | api/*; package-feature-structure/002,003; observability-and-debuggability/001,002; core-domain/003,004; testing/*; security-scanning-and-vulnerability-discovery/003 | it reads or writes the database: TASK-04; it publishes or consumes events: TASK-05; it calls anything outside: TASK-06 |
| TASK-04 | database, table, column, index, query, migration, schema, tenant | data/*; package-feature-structure/003 | - |
| TASK-05 | event, topic, queue, consumer, producer, outbox, inbox | package-feature-structure/002,003; contract-harmonization/002,003; integration/002,003; core-domain/004 | - |
| TASK-06 | vendor, third party, external API, SDK, cloud, webhook, retry, timeout | integration/*; contract-harmonization/002,004; integration-measurement/001,002 | - |
| TASK-07 | saga, process, orchestration, compensation, multi-step | orchestration/*; contract-harmonization/002,003,004 | - |
| TASK-08 | UI, portal, page, component | package-feature-structure/003; api/001,002 | - |
| TASK-09 | test, coverage, conformance | testing/*; integration/004; core-domain/004; security-scanning-and-vulnerability-discovery/006,007,008 | - |
| TASK-10 | trace, span, log, metric, alert | observability-and-debuggability/* | - |
| TASK-11 | auth, permission, secret, scan, vulnerability, encryption | security-scanning-and-vulnerability-discovery/*; data/005; integration/003; api/003 | - |
| TASK-12 | incident, outage, stuck, production bug | core-domain/008; observability-and-debuggability/003; security-scanning-and-vulnerability-discovery/004,009 | - |
| TASK-13 | review, PR, merge, done, release | contract-harmonization/005,010; package-feature-structure/004; integration/005; api/004; data/005; core-domain/006; contract-adoption-and-gap-register/* | - |
| TASK-14 | change a contract, appendix, proof, formula, decision record, or a rule in another list cites one of these sections | contract-harmonization/006,007,008,009,011; core-domain/002,009; integration-measurement/003; package-feature-structure/005,006,007 | - |
