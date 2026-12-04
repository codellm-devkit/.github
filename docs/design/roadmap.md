# CLDK roadmap

**Pass:** 2026-08-07 (amended 2026-12-04: `codeanalyzer-csharp` contract gaps, candidates 16–24)
**Planned with:** Rahul Krishna
**Status:** current  (supersede by editing, not by adding a second roadmap)

Theme: **bring every `codeanalyzer-*` to canonical schema v2 consistently, then bring
`python-sdk` to v2 with strong backwards compatibility.**

This pass opened on microservice analysis and pivoted. The microservice work is
retained at the bottom as the initiative this one unblocks — the survey done for it is
what surfaced the divergence below.

## The finding

`docs/design/specs/` and the ladder's `canonical-schema.md` already state the v2
contract: one scale-free node with `id` / `kind` / `span` / children, containment as the
single-parent relation, typed overlays (`call_graph`, `cfg`, `cdg`, `ddg`, `summary`,
`param_in`, `param_out`), durable `can://<lang>/<app>/<file>/<type>/<sig>` ids above the
callable line and `@line:col` / `@tag` ordinals below it, source stored once per module.
The contract is not the gap.

The gap is that **every analyzer implements it differently, and each one's conformance
test checks it against its own declared schema rather than against the canonical one.**
That is exactly how `codeanalyzer-python` and `codeanalyzer-typescript` both read
`SCHEMA_VERSION = "2.0.0"` while emitting materially different graphs.

**No consumer sees v2 yet, and that is the opportunity.** The v2 work is unreleased on
both analyzers. `python-sdk/pyproject.toml` pins `codeanalyzer-python==0.3.1` and
`codeanalyzer-typescript==0.4.3`, which emit `SCHEMA_VERSION` **1.2.0** and **1.0.0**
respectively — the v1 vocabulary (`PyApplication` / `PY_HAS_MODULE`; bare `Application` /
`Module` / `Symbol` / `HAS_MODULE`). Both SDK Neo4j backends match their pins exactly.
`codeanalyzer-typescript`'s tags stop at `v1.0.0`; the `2.0.0` schema is a development
tip. So the divergence below is between two **unreleased** lines, and fixing it before
either ships is enormously cheaper than reconciling shipped contracts afterwards.

Measured against the emitters at their development tips, not the docs and not the
released lines:

| | `codeanalyzer-python` 2.0.0 | `codeanalyzer-typescript` 2.0.0 | `codeanalyzer-java` 1.1.0 |
| --- | --- | --- | --- |
| `can://` ids | yes | yes | no |
| Neo4j merge labels | **9** — `PyApplication`, `PyModule`, `PySymbol`, `PyPackage`, `PyDecorator`, `PyCallSite`, `PyAttribute`, `PyVariable`, `PyCFGNode` | **2** — `Application`, `CanNode` | `JApplication`, `JSymbol`, + per-kind |
| Statement/body model | split — `PyCallSite` + `PyCFGNode` | unified — `TSBodyNode` with a `kind` discriminant | **absent from Neo4j** — deferred, `SCHEMA_DECISIONS.md` #9 |
| `cfg` / `cdg` / `ddg` / `summary` / `param_in` / `param_out` | yes, all six | yes, all six | callable→callable only (`J_CONTROL_DEP` / `J_DATA_DEP` / `J_HEAP_DATA_DEP`) |
| Decorators in `analysis.json` | **flat `decorators: List[str]`** — `ast.unparse` output; there is no `PyDecorator` model (`schema/py_schema.py:274`) | structured `TSDecorator` (`SCHEMA_DECISIONS.md` #4) | flat `annotations: string[]` |
| Decorators in **Neo4j** | yes — `:PyDecorator` + `PY_DECORATED_BY`, but the node carries only the raw string (`neo4j/project.py:443`) | **no** | no |
| Entrypoints | none | `TSApplication.entrypoints` — `analysis.json` only | `JEntrypoint` marker + `is_entrypoint` — Neo4j only |
| `MARKER_LABELS` | `[]` | `[]` | `["JEntrypoint"]` |

Three structural problems fall out.

**0. Python and TypeScript have mirror-image decorator gaps.** Python has the graph
projection and flat data; TypeScript has the structured data and no graph projection.
Neither is closer to canonical here — they fail the same contract from opposite sides, and
closing one gap does not inform the other. (Corrected 2026-08-19: this table previously
credited Python with a structured `PyDecorator`. No such model exists — the name is a Neo4j
label whose only property is the unparsed source string. Tracked as
codellm-devkit/codeanalyzer-python#128.)

**1. The two projections disagree inside a single analyzer.** Canonical v2 states plainly
that `analysis.json` and the Neo4j graph are two projections of one structure and *they
must agree*. TypeScript emits structured decorators and an entrypoint collection to JSON
and neither reaches its graph. Nothing checks this today, in any analyzer.

**2. The body-node model is the deepest divergence.** TypeScript's unified `TSBodyNode`
is what canonical v2 describes — one node kind ladder, `kind` as the discriminant,
statements and synthetic vertices sharing an id space. Python splits the same concept
across `PyCallSite` and `PyCFGNode`. Java has neither in its graph. Every downstream
query — dataflow, taint, cross-service reachability — is written against this shape, so
it cannot be papered over at read time.

**3. Entrypoint vocabulary has already been coined three times.** `JEntrypoint` as a
Neo4j marker label, `TSEntrypoint` as a JSON collection, nothing in Python. Canonical v2
does not define entrypoints at all, which is why it drifted. Under the parity clause a
term coined twice is coined wrong permanently — this one is at three and rising.

## Candidates

| # | Feature | Moves schema v2? | Collision group | Blocked by |
| - | ------- | ---------------- | --------------- | ---------- |
| 1 | **Canonical Neo4j projection contract** — merge-label strategy, language namespacing, what "always full-depth" obliges | yes — the projection vocabulary | A | — |
| 2 | **Unified body-node model** — one body/statement node with a `kind` discriminant, replacing the split `PyCallSite` / `PyCFGNode`, and defining what Java must add | yes — node kinds and local-id grammar | A | — |
| 3 | **Projection-parity gate** — CI proof that `analysis.json` and the Neo4j graph carry the same facts for the same run | yes — makes the two-projection clause enforceable | A | 1, 2 |
| 4 | **`can://` grammar conformance** — the per-language `signatureOf()` pinned for each analyzer, including Java which has no `can://` today | yes — identity | A | — |
| 5 | **Shared conformance suite** — each analyzer checked against *canonical* v2, not its own declared schema | yes — defines "conformant" | A | 1, 2, 4 |
| 6 | **Entrypoint vocabulary** — reconcile `JEntrypoint` / `TSEntrypoint` / nothing into one definition present in both projections | yes — new shared vocabulary | B | 1 |
| 7 | `codeanalyzer-python` migration to the settled contract | yes — merge labels, body-node model | — | A |
| 8 | `codeanalyzer-typescript` migration — chiefly closing the Neo4j projection gap (decorators, entrypoints) | yes — additive to its graph | — | A |
| 9 | `codeanalyzer-java` migration — `can://` ids, statement-level CPG in Neo4j (`SCHEMA_DECISIONS.md` #9 follow-up), v1.1.0 to v2 | yes — major | — | A |
| 10 | `codeanalyzer-clang` — assess and migrate; has no `SCHEMA_DECISIONS.md` and no declared schema version | unknown until assessed | — | A |
| 11 | Greenfield analyzers born conformant — go, dotnet (epic #34), kotlin, rust, swift, abap | yes — never migrate | — | A |
| 12 | **`python-sdk` v2 model layer** — one `Node` / `Edge` / `Application` mirroring canonical v2, replacing the four per-language model packages | no — SDK model layer | C | 7, 8, or 9 (any one conformant analyzer) |
| 13 | **Backwards-compatibility policy for the SDK** — what of the existing surface is preserved, how deprecation is signalled, how long the old models keep parsing | no — SDK contract | C | — |
| 14 | ~~SDK TypeScript Neo4j backend vocabulary drift~~ — **withdrawn, not a defect.** See Not now | — | — | — |
| 15 | **Move the SDK's analyzer pins from the 0.x line to the v2 line** — `codeanalyzer-python==0.3.1` and `codeanalyzer-typescript==0.4.3` in `pyproject.toml`, both schema v1 | no — dependency pins, but it is what makes v2 reach a consumer | C | 7, 8 |

## Collision groups

- **Group A — the canonical projection contract**: candidates 1, 2, 3, 4, 5.

  One design session. These are not five decisions that happen to be adjacent; they are
  one decision seen from five sides. The conformance suite (5) cannot check ids it has
  not pinned (4) or a body model it has not chosen (2); the parity gate (3) is
  meaningless without the projection contract (1); and the merge-label strategy (1) is
  decided *by* the body-node model (2), since `TSBodyNode`'s unified label is what makes
  two merge labels sufficient where Python needs nine.

  This group is the keystone of the whole pass: it is what turns "bring everything to
  v2" from a slogan into a checkable predicate.

- **Group B — entrypoint vocabulary**: candidate 6.

  Alone in its group by content, but listed because it is the one piece of *new* shared
  vocabulary this pass coins, and it has already drifted three ways. It could fold into
  Group A's session; kept separate because it is also the hand-off point to the
  microservice initiative, and because deferring it does not block candidates 7–11.

- **Group C — SDK v2 surface**: candidates 12, 13.

  The model layer and the backwards-compatibility policy are one decision. What the new
  models look like and what of the old surface survives cannot be settled separately —
  "strong backwards compatibility" is a constraint on the new model's shape, not a
  wrapper bolted on afterwards.

Candidates 7–11 and 14 consume vocabulary and coin none. They are sequencing, not
contract.

## Dependency order

    A  (projection contract + body-node model + can:// + parity gate + conformance suite)
     │
     ├─▶ 6  entrypoint vocabulary        [Group B; may run inside A's session]
     │
     ├─▶ 7  codeanalyzer-python   ─┐
     ├─▶ 8  codeanalyzer-typescript ├─ any ONE of these unblocks 12
     ├─▶ 9  codeanalyzer-java      ─┘
     ├─▶ 10 codeanalyzer-clang     (assess first — may be larger than a migration)
     └─▶ 11 greenfield: go, dotnet (#34), kotlin, rust, swift, abap

    C  (12 SDK v2 model + 13 backcompat policy + 15 pin move)  ◀── after any one conformant analyzer
     └─▶ (microservice initiative resumes here)

Candidate 15 is the step that makes any of this visible to a user: until the SDK's pins
move off the 0.x line, a conformant analyzer changes nothing a consumer can observe.

Candidate 13 has no blocker and could be settled first: deciding the backwards-compat
policy *before* the model layer is designed is what stops the policy becoming whatever
the implementation happened to make easy.

## Release trains

| Train | Carries | Notes |
| ----- | ------- | ----- |
| — (spec + test suite) | 1, 2, 3, 4, 5, 6 | no release; the deliverable is a spec and a conformance suite |
| `codeanalyzer-python` 3.0.0 | 7 | **major** — merge labels and body-node model change. The 2.0.0 label is currently inaccurate, so the bump is a correction as much as a migration |
| `codeanalyzer-java` 2.0.0 | 9 | **major** — `can://` ids, statement-level CPG |
| `codeanalyzer-typescript` 2.1.0 | 8 | additive MINOR — it is closest to canonical; the work is projecting to Neo4j what it already computes |
| `codeanalyzer-clang` TBD | 10 | scope unknown until assessed |
| greenfield initial releases | 11 | born conformant, never migrate |
| `python-sdk` | 12, 13, 15 | version depends on candidate 13's policy — see below. Candidate 15 moves the pins, so this train is what actually delivers v2 to consumers |

**Python and Java ride one migration, together with the SDK.** Two analyzer majors
landing separately would force the SDK through two compatibility windows.

The SDK's version is candidate 13's decision, not a foregone conclusion: a v2 model
layer added *alongside* the per-language models, with the old surface delegating, is a
minor; replacing them is a major. "Strong backwards compatibility" points at the former,
but the cost is carrying two model layers until the deprecation window closes.

## Amendment 2026-12-04 — `codeanalyzer-csharp` contract gaps

Found by `codeanalyzer-csharp/scripts/eval_e2e.sh` (construct probes plus a source oracle over
five real apps and a live Neo4j load). Evidence per item:
`codeanalyzer-csharp/docs/design/e2e-eval-gaps.md`. C# is candidate 11's dotnet entry; these
are the contract decisions it still has open. The JSON↔Neo4j projection is already 1:1 (the
parity property candidate 3 asks for); the gaps are in what the analysis captures, and in a
projection that predates Group A.

| # | Feature | Moves schema v2? | Collision group | Blocked by |
| - | ------- | ---------------- | --------------- | ---------- |
| 16 | **C# type identity v3**: namespace-qualified type keys, nested `types{}` map (`codeanalyzer-csharp` spec `v2-csharp-type-identity-containment.md`, approved, not implemented) | yes — C# ids, `identity_version` 3 | D | — |
| 17 | **C# overload-safe signatures**: `ref`/`out`/`in` in `signatureOf`, parameterised indexer keys | yes — C# `signatureOf` (candidate 4's per-language pin) | D | — |
| 18 | **C# partial types across files**: one type node with `parts` instead of one per file | yes — C# type ids and containment | D | — |
| 19 | **C# synthesized callables**: primary constructors, field/property initializers, event `#add`/`#remove` | yes — C# member keys | D | — |
| 20 | **C# canonical type-name spelling**: `receiver_type` (and every type-valued field) in the `signatureOf` spelling, not keyword aliases | yes — field values | D | — |
| 21 | `@external` ids carry the declaring type | yes — `@external` is language-neutral (Go emits it too) | A | A |
| 22 | Lambdas and local functions as nested callables (closure ownership and ids) | yes — Go already projects callable→closure as `GO_DECLARES` | A | A |
| 23 | C# Neo4j projection conformance: prefixed labels, node properties, id constraints, body nodes, `CS_EXTENDS`/`CS_IMPLEMENTS`, generated `schema.neo4j.json`, full depth at `-a 1` | yes — projection vocabulary | A | A |
| 24 | C# declaration detail fields: enum members, type parameters and constraints, parameter defaults and attributes, `using static`/`global using` flags | yes — additive, but field names shared with siblings | — | sibling field-name sweep |

**Group D — C# identity v3**: candidates 16–20. All mint C#-only id or type-name segments, so
they are settled in one design session and ship as one `identity_version` 3 migration rather
than v3 then v4 (two regenerate-from-source cycles). Candidate 17 is candidate 4's C#
`signatureOf` pin, decided within Group A's frame but with no cross-language vocabulary.

**Candidates 21–23 join Group A.** Each coins or reuses vocabulary shared across analyzers.
Settling them C#-only would be the coined-twice mistake; C# waits for Group A's spec and becomes
conformant once.

Release train: Group D rides `codeanalyzer-csharp` 0.2.0, the pending release the
type-identity spec already targets (no SDK consumer yet, since `python-sdk` has no C# model).
Candidate 23 rides whichever C# release follows Group A's spec. The graph is rebuilt from
source at that point anyway.

Not now (C#): user-defined operator and conversion uses as call sites (unblocked, low value,
Java precedent available), Bolt live push (CLI convenience; the `cypher-shell` load works), and
inter-service edges (the deferred microservice initiative below). Local, non-contract C# items
(netstandard reference resolution, linked global-usings, eval-harness `-j` check) are
`maintaining-cldk` work and are not on this roadmap.

Starting now (C#): **Group D**, design session in `codeanalyzer-csharp`, reopening the
type-identity spec. It is the only C# candidate with a parent issue.

## Not now

**The list that makes the rest mean something.**

- **The whole microservice initiative** — multi-application read-time normalization, the
  service-boundary vocabulary, cross-service edges, cross-service dataflow, and the
  `SystemAnalysis` facade. It was this pass's original theme and is deliberately
  deferred behind schema consistency: a facade spanning five languages built on graphs
  that disagree about merge labels and body nodes would encode the divergence into its
  own surface. Candidate 6 is the piece kept in scope, because the entrypoint vocabulary
  is coined here whether or not the microservice work starts.
- **Non-HTTP service boundaries** — brokers, gRPC, GraphQL. Downstream of the deferred
  initiative.
- **`codeanalyzer-go` analysis levels L2 to L4** — Go's entry to this roadmap is
  candidate 11, being born conformant. Depth for Go is a separate initiative.
- **Candidate 14, withdrawn — it was not a defect.** The first pass recorded the SDK's
  TypeScript Neo4j backend as drifting from its analyzer, because it queries bare
  `Application` / `Module` / `HAS_MODULE` while `codeanalyzer-typescript`'s schema at the
  development tip emits `TSApplication` / `TSModule` / `TS_HAS_MODULE`. That compared a
  released consumer against an unreleased producer. `pyproject.toml` pins
  `codeanalyzer-typescript==0.4.3`, whose `SCHEMA_VERSION` is `1.0.0` and whose labels are
  exactly the bare ones the SDK queries; the same holds for `codeanalyzer-python==0.3.1`
  at `1.2.0`. Both backends are correctly matched to their pins. Recorded rather than
  deleted, because the mistake is instructive: **compare a consumer against the version it
  pins, not against the working tree.** The real work it pointed at is candidate 15.
- **Unified canonical SDK model classes replacing per-language facades** — candidate 12
  builds the shared model layer; whether `PythonAnalysis` / `JavaAnalysis` /
  `TypeScriptAnalysis` eventually collapse into one facade is a later question, and
  candidate 13's backwards-compatibility policy likely forbids it for now.

## Starting now

**Group A — the canonical projection contract.** Spec only, no implementation, into
`docs/design/specs/`.

No epic is filed. Epics are filed just-in-time when implementation starts, and a
spec-only pass has no pull request to close. The first epic under this roadmap will be
whichever of candidates 7 through 11 is picked up once Group A's spec exists to point at.

Everything else on this roadmap has no issue yet, by design.
