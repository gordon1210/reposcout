# HANDOFF.md

A running handoff for the next agent picking up **reposcout**. Read this first for
*where the project is and why*, then the compact root `AGENTS.md` and every matching normative
reference it routes to under `docs/agents/` for *how to work in the repo*. Use `README.md` for
user-facing behavior.

_Last updated: 2026-12-06 · latest release 0.6.1 · JSON `SCHEMA_VERSION` 2.0 ·
`ANALYZER_VERSION` 28_

---

## North star (don't lose this)

reposcout exists to give **agents and humans a fast, consolidated status for a repo or
any path inside it**, so they can make decisions *before* diving in:

- **Does readable source fit in a context window?** → `summary.source.tokens` and
  `summary.assessment`; `summary.tokens` and `summary.files` remain complete inventory.
- **Give an agent only the first decision view.** → `--agent-summary` returns hard-bounded JSON
  with coverage, inventory, assessment, leading signals, and optional direct-versus-expansion
  context evidence. Seed/graph coverage and analyzer-specific partiality qualify empty results;
  use ordinary summary/full output for specialized detail blocks.
- **Just tell me the verdict.** → `summary.assessment` (`fits_context_known`, `fits_context`,
  `cleanup_worth_complete`, `cleanup_worth`, `unavailable_signals`, `reasons`) — the one-glance
  answer without treating a disabled analyzer as zero evidence.
- **Is it worth cleaning up?** → `summary.assessment.production_duplication`,
  `summary.top_production_duplicates`, `summary.complexity`, and `summary.top_functions`; use the
  raw all-health-corpus duplication fields only when that broader scope is intentional.
- **What should I read vs skip, and where's the risk?** → `summary.top_risks`,
  `summary.skip_candidates`, `summary.symbols`, `summary.test_presence`,
  `summary.top_hotspots`, `summary.top_token_files`.
- **What fits the task's actual budget, and why?** → `--context` plus repeatable
  `--focus`; top-level `context.files` is a hard-budgeted reading order with reasons and bounded
  body-free symbol outlines. A diff scope automatically seeds a change-aware plan.
- **What does this change require next?** → exactly one of `--since` / `--staged` / `--working`
  plus `--change-summary` returns a bounded decision report with reading order, known impact,
  matching-test evidence, confidence gaps, and validation categories rather than a generic health
  dump.
- **Read a known definition without guessing its end?** → `reposcout read [PATH]` with repeatable
  `--symbol FILE SYMBOL` or `--line FILE LINE`; `--outline FILE` is a body-free alternative.
  Explicit `--file FILE` supplies complete module context; `--range FILE START END` supplies an
  exact inclusive physical-line excerpt without expanding defaults or clipping at EOF/budget.
  Requested bounds remain distinct from shared source chunks; no declaration is fabricated.
  Unix-only worktree/index/revision source, SHA-256 expectations and rendered token/byte budgets preserve
  identity and visible omissions. See [source queries](docs/source-queries.md).
- **Which definitions changed?** → `reposcout changes [PATH]` with one diff scope returns body-free
  old/new definition evidence; `--source` explicitly delivers complete captured definitions.
  `--changed-definitions` adds a separately bounded body-free block to change-summary or review.
- **Where is a declaration, and what can this binary do?** → `reposcout locate SYMBOL [PATH]`
  and zero-scan `reposcout capabilities -f json`.
- **Need to invalidate persistent facts while debugging?** → `reposcout cache clear [PATH]`
  clears both analysis and Git-history caches for the canonical scan root; `--all` is explicit.
- **Why is a run slow, growing, or dead?** → repeat the same command with a fresh
  `--debug-log <FILE>`. Flushed NDJSON stages, per-file timing, two-second memory heartbeats, and
  Type-2 inner counters survive ordinary errors and most crashes.
- **How broad is the work actually observed to be?** → `work_scope`, `--by-dir`, change-summary,
  context, and impact expose bounded raw scope evidence without making delegation or routing
  decisions for the caller.
- **Need only one conditional machine decision?** → the bundled skill's progressive decision-query
  guidance combines the narrowest analyzer with one bounded, completeness-aware `jq` result
  instead of passing an entire report into agent context.

The design bias is therefore **high signal, low noise, machine-readable, fast**. When in
doubt, optimize for "an agent can trust and act on this in one glance" over completeness.

## Current state

- **Pinned PR review preparation.** `review-context --base REF [--head HEAD] [--merge-base]`
  captures changes and repository graph inputs separately for both immutable trees through the
  shared snapshot/scanner/cache pipeline. It returns changed declarations, static import impact,
  concrete references, test hints and whole-file token costs. Source and diff bodies are opt-in;
  optional context selection has an independent source budget. Analysis gaps and selection/output
  omissions remain explicit. Tokenizer selection stays default/config/CLI; agent allocation and
  automatic task splitting are outside RepoScout's product scope. Cached per-file facts are
  unchanged by this query; its report and capability field are additive (schema 2.0).
  Hunk/mapping availability is explicit even for a half-captured change pair. Unchanged resolver
  configs do not become ambient context candidates; relation projection alternates revisions.
  Resolved symbol references survive partial or unavailable declaration mapping with an explicit
  `changed-file` basis, without asserting that the referenced declarations changed.
  Pure insertions/deletions retain existing declaration counterparts through unchanged header
  start lines, names and kinds, including nested and indentation-delimited functions. Incomplete
  counterpart seeds keep mapping partial and preserve file-based reference evidence. Strategy 2 reduces
  declaration/range details before dropping changed-file identities; per-side output omissions
  remain separate from analysis availability. Omitted compact identities are reconsidered against
  both actual output budgets. In body-free output, affordable direct changed-declaration references,
  including direct test callers, take precedence over weaker context metadata. Human output admits each reference
  with its needed revision/hash handles atomically, including already captured handles beyond the
  initial candidate prefix; final 100-entry caps remain. Smaller alternatives and existing
  type/import/file-based fallback survive failed admission. Explicit source/diff requests retain
  their established body allocation; source-selection order, costs and coverage remain unchanged.
  Snapshot read handoffs use Git file modes and blob
  identity independently of live source parents, while current policy still applies.
  Review deadlines are cooperative through final rendering. Literal Unix backslash paths retain
  source evidence but are explicitly outside the shared graph's representable path universe.
  Opt-in `--brief` renders a compact Table/Markdown projection (full up to a 4,096-token default
  ceiling; an explicit `--budget` wins) with diff hunks, distance-1 impact, counted transitive
  dependents and head-snapshot doc mentions. Repeated identifier renames fold to sites only where
  every site provably renames an in-tree binding of its file (allowlisted grammars, tree-wide name
  checks), and unedited declarations moved without rebinding fold to destinations; hunks of other
  repeated edits show changed lines only. `docs/review-context.md` holds the exact folding rules; summaries
  collapse in three levels before a budget is rejected. Detail never shrinks as the budget grows,
  so just above a finer level's start the brief can leave part of its budget unused (about half
  of the default on a synthetic 400-hunk file; the generated complex PRs use nearly all of it).
  See [review context](docs/review-context.md) for limits and trust boundaries.
  The bundled skill keeps its repository scouting, source, context-planning, health,
  configuration-consent, reporting and CLI-trust guidance and adds a self-contained committed-review
  procedure; its description names `review-context --brief` for change questions and
  `--agent-summary` for exploration. Detailed guides are conditional on needed unfamiliar semantics, including
  working/staged/deep-review workflows. Targeted native evidence is appropriate when
  the next question needs no structural discovery; small diffs or known refs never waive needed
  consumer/binding checks. Retain exact source provenance and validate remaining uncertainty
  truthfully. This guidance does not change query allocation, defaults, or quality requirements.
  For body-free committed-review orientation, Table is preferred only when its revision handles,
  relations and uncertainty fields answer the next reading question. JSON remains the route for
  automation, exact counters/spans/endpoint identities and ambiguous escaped paths; exact source
  quotations retain literal bytes. No duplicate format request is required.  Output-size differences alone do not establish model-token savings.

- **Tokenizer dependency refresh.** `tiktoken-rs` 0.12.1 updates its regex backends while keeping
  the supported encoding assets and user-selected/default encoding unchanged. Analyzer 24
  invalidates cached per-file facts so token counts are recomputed with the updated backend;
  published golden vectors continue to cover both supported encodings. JSON schema remains 2.0.

- **Cognitive complexity precision.** Rust and Go `else if` chains stay at one nesting level;
  explicit nested blocks still accumulate nesting. Boolean runs flatten through parentheses
  without duplicate ownership, Rust `let` chains count their `&&`, and GDScript binary `and`/`or`
  expressions contribute cognitive points. Negated groups, calls and nested functions keep their
  own Boolean sequence boundaries. Analyzer 23 invalidates affected per-file cache facts without
  changing JSON schema 2.0. See [metrics](docs/metrics.md) and [0.3.3](CHANGELOG.md#033---2026-09-25).

- **Source and refresh reliability.** Ordinary Unix source reads retain a root
  descriptor and reject symlink/FIFO races. Discovery and snapshot queries share bounded ignore
  policy. Type-1 sampling and work limits expose partiality, including production-duplication
  completeness, while rare-first seed processing preserves longer continuations. Cache files are
  partitioned by analysis profile. Daemon scans reload configuration and observe targeted Git
  metadata (including worktrees); dashboard responses validate nested schema-2.0 data. These are
  scan-wide, I/O and projection changes and did not alter cached per-file facts in 0.3.2.

- **Task-query program.** Lexical `find`,
  explicit definition `plan`, conservative worktree `consumers`, and scan diagnostic seeds share
  existing capture/analysis/cache facts. Analyzer 23 covers current parse-derived facts, including
  C# and corrected complexity; schema remains 2.0. Product scope and limits are in
  [task queries](docs/task-queries.md) and [task diagnostics](docs/task-diagnostics.md).
  The [evaluation harness](scripts/agent-eval/README.md) distinguishes synthetic fixtures,
  canonical provider-call ledgers and externally attested native session windows. The historical, pre-review [38-run pilot](docs/agent-evaluation.md) passed all bounded
  retrieval/behavior oracles; all
  six routing comparisons and the composed workflow increased total tokens. No general net-saving
  or code-repair claim is established. Broader M2 evidence remains outside this pilot.

- **Opt-in Codex review evaluation.** A separate [review study](docs/codex-review-evaluation.md)
  uses signed disposable synthetic Git commits, independent domain probes and blinded review adjudication.
  It compares competent native tools with RepoScout plus the canonical skill, with a separately
  identified CLI-availability ablation. Controller authentication, raw traces and private oracles stay
  outside the evaluated tool filesystem. Runs are serial, preflight isolation is mandatory and
  every assigned outcome remains visible. Current exec usage has its own explicit observation
  basis; it does not replace historical ledgers or imply complete billing data. Evaluate input,
  cache-write, cache-read and output separately; input includes cache read. Episode totals exclude
  separate orchestration and independent judging. Live model runs stay outside ordinary CI.
  Private raw records, detailed exports, packets and adjudication provenance stay outside Git;
  campaign preparation defaults to a fresh private temporary directory. Explicit output paths
  reject Git checkouts and symlink aliases. `publish` emits only a strict typed public summary
  of every assigned outcome and the four nullable token fields. The publication policy rejects
  raw result trees, archives and authoring receipts; historical pilot bytes stay pinned.
  The repository-owned pre-push hook checks all outgoing commit versions, while the CLI gate
  reads exact index/commit objects. It is a scoped artifact policy, not a generic privacy scanner.
  Runtime-specific usage calibration is an explicit private input, with unknown scope by default.
  External fixture source reads enforce byte/file ceilings before opening excess data.
  Results must retain adverse and unknown outcomes; offline harness tests do not
  establish review improvements or model-token savings. External fixture presets
  support bounded development, heldout and follow-up tasks with fixed schedules.
  New campaigns validate runtimes and namespace isolation before consumption,
  retain prerequisite failures and attributable partial costs, and preserve
  exact revision/source evidence across follow-ups.
  Campaigns run either Codex or Claude Code, recorded in the plan. The `reposcout-guided` arm
  names the skill in the task and measures value, while the neutral arm measures adoption; the
  two are never pooled. Generated complex TypeScript stages (`complex-development`, sealed
  `complex-holdout`, `complex-holdout-b` and `complex-holdout-c`) measure the comparisons where
  native review is expensive.

- **Snapshot reads and changed definitions.** `read --snapshot worktree|index|REF`
  selects one captured side; Git refs are pinned once to tree OIDs. `changes` compares HEAD with
  worktree/index or a supplied ref directly with the worktree and derives hunks, mappings and
  returned source from the same captured buffers. It accounts separately for capture gaps,
  wrapper/unmapped/ambiguous evidence, work limits and output omissions. Up to 32 changed pairs
  share a 32 MiB input ceiling; the direct output defaults remain 4,096 tokens / 65,536 bytes.
  `--changed-definitions` embeds body-free evidence in change-summary/review under its own
  4,096-token / 16,384-byte compact-JSON budget. Agent-summary remains unchanged.

- **Explicit source queries.** On Unix, `read` selects known definitions, exact line ranges, complete files or body-free file
  outlines, with at most 32 targets, eight ambiguity candidates and 100 outline declarations.
  The default output budget is 4,096 tokens / 65,536 bytes including all rendered metadata and
  newline. Each selected definition, range or file is delivered completely or explicitly omitted.
  File reads include module imports and registrations, share overlapping source chunks, and do
  not require declaration extraction. Recognized-format policy and captured identities stay intact.
  Cached definition facts use analyzer version 28 while the additive schema remains 2.0.
  The tree-sitter 0.27.0 runtime previously required analyzer 19 for parser recovery changes;
  analyzer 21 added the task-query facts, analyzer 22 added C# facts, and analyzer 23 corrects
  cognitive complexity; analyzer 25 records Python `from` import names for namespace packages;
  analyzer 26 records the module scope for call/reference sites outside declarations and JS/TS
  catch, loop and destructuring shadow bindings; analyzer 27 refreshes PHP facts for
  tree-sitter-php 0.25. Analyzer 28 refreshes parse-derived facts for Tree-sitter 0.27.2
  and the PHP 0.25.2 grammar, including `match` expressions within casts and `clone`.
  Non-Unix builds reject both source and outline queries before source I/O, with no fallback;
  `source_query.available` and `platforms: ["unix"]` disclose this capability boundary. Other
  inventory behavior is unchanged.

- **Godot 4 support.** GDScript/shader AST analysis and Godot scene/resource/project
  dependency context reuse the shared pipeline; 36 formats are recognized. Scope and static-analysis
  limits are documented in [Godot support](docs/godot.md) and [0.2.2](CHANGELOG.md#022---2026-09-07).

- **C# and JSON Lines support.** C# uses a bundled grammar for precise line/marker facts,
  callable complexity, imports, declarations and duplication. Its graph resolves unique local
  namespaces and conservative local inheritance/implementation relationships without pretending
  to evaluate MSBuild, generated code, source generators or compiler semantics. `.jsonl` joins
  `.json` and `.jsonc` as recognized JSON inventory.

- **Feature-complete for the core purpose, plus a full scouting/CI layer.** Tokens
  (tiktoken `o200k_base` default / `cl100k_base`), complexity (per-function
  cyclomatic/cognitive/nesting + Halstead + MI), duplication (exact + verified Type-2, ranked and
  tokenized in the configured worker pool), line metrics, markers, imports, git churn. Minified
  files and recognized JavaScript/CSS chunks remain inventory/navigation facts but are excluded
  from duplication by default; `--dup-include-artifacts` is the explicit opt-in. On top of that:
  per-file symbol counts, don't-read `skip_hint`s, test-presence, a composite per-file `top_risks`
  ranking, and a one-glance health `assessment`.
- **Source-first zero-config health.** Complete inventory, tokens/context size, and line facts
  retain every recognized format, but actionable health analysis defaults to programming/build source.
  HTML, CSS/SCSS, JSON, YAML, TOML, Markdown, XML, and text require repeated
  `--health-include` / `health_includes`, or explicit `--health-scope all` /
  `health_scope = "all"`. Repeatable `--health-exclude` / `health_excludes` path globs are applied
  last and retain inventory while removing complexity, markers, duplication, risk, test-presence,
  and cleanup signals. Human reports collapse content formats into one rollup and rank source
  files; duplication coverage denominators contain only eligible analyzed files.
- **Large-run observability and bounded Type-2 work.** Global `--debug-log` records flushed
  lifecycle/stage/file/render/error/panic events plus liveness/memory and detailed Type-2 progress.
  CLI duplication orchestration schedules rare fingerprint buckets first and caps each format pool
  at 10,000,000 seed pairs, 250,000 compact matches, and 10,000,000 suppression checks. Hitting a
  cap keeps useful verified groups but marks Type-2 and production-duplication evidence partial in
  debug, JSON, table, and Markdown output. A percentage is a lower bound when skipped Type-2 work
  is the only gap; source omissions can move the complete-repository percentage either way.
  `capabilities` advertises the limits.
- **Scan modes.** `--by-dir[=DEPTH]` (per-directory rollup), `--since`/`--staged`/`--working`
  (diff-scoped scan), `--impact` (full-topology first-class-language reverse dependents for a diff),
  `--change-summary` (bounded change decision that defaults to the agent profile and implies
  context/impact), `--baseline <file>` + `--fail-on-regression` (compare vs a saved report, gate
  CI), and
  `--graph` (heuristic mixed-language import graph for every first-class language: stable
  adjacency/edges, fan-in/out, cycles, orphans, TS/JS config aliases/package metadata, Python
  relative/absolute imports, Composer namespace/static-include resolution, Rust modules/Cargo
  crates, Go packages/modules, and unique local C# namespaces).
  `--graph-focus` + direction/depth answer bounded dependency and blast-radius questions, while
  DOT/Mermaid export the same projection. The opt-in `--context` plan ranks focus paths, graph
  neighbors, matching tests, support files, risk, churn, and complexity under hard token/file
  limits, then attaches bounded structural outlines. With a diff scope it uses a separate
  full-tree planning universe for changed files/tests/dependents without widening report metrics.
  That universe has its own `context.planning_diagnostics`; top-level diagnostics stay scoped.
- **Layered team configuration.** Resolution is CLI > nearest project > global > defaults;
  project files override only fields they define. `reposcout config` exposes source paths,
  loaded keys, precedence, and effective values for humans or agents. Human reports end with a
  short configuration hint when no project configuration is active and distinguish built-in
  defaults from an already useful global configuration.
- **Automation profiles and trust boundaries.** `--profile agent` omits duplication/churn unless
  explicitly requested; `--profile safe` also ignores project config and applies conservative
  worker/history/context/duplication and discovery-policy guardrails;
  `--no-project-config` selects only the trust boundary. `--error-format json` makes failures
  structured, and `execution` records provenance, timings, cache behavior, and graph-fact coverage.
- **Trust signals.** Every report now carries top-level `diagnostics` (discovered/analyzed/
  unsupported/unreadable files, bounded unsupported-path examples, walker errors, and partial
  Type-2 reasons/omitted work); malformed config files fail loudly instead of silently falling
  back to defaults.
- **Security boundaries.** Scan/explain/locate/read/changes output files use symlink-safe atomic replacement,
  including anchored Unix parent traversal. A file-target `changes` query protects its parent
  directory against output writes, including sibling source paths. Release tags are validated, shell context crosses
  through environment variables, release commits must be reachable from `main`, and the latest
  trusted Rust and release-helper CI runs for the exact commit must pass all required jobs before
  packaging begins. Release archives are smoke-tested, expected publish files and checksums are
  checked, and published assets receive attestations. The GNU/Linux release build stays on
  Ubuntu 22.04 for its glibc baseline while Apple Silicon uses macOS 15 and global jobs use
  Ubuntu 24.04. The daemon is loopback-first and bearer-token authenticated;
  unauthenticated mode is loopback-only, while remote plain HTTP is explicit and intended only
  behind TLS.
- **Output:** `table` (human), `json` (agent), `markdown` (PRs/issues), `sarif` (SARIF
  2.1.0 for code scanning / CI), `ndjson` (streamable), and graph-only `dot` / `mermaid`.
  `--agent-summary` is the smallest general agent payload: JSON-only, fixed section caps, explicit
  projection omissions, and a hard 16 KiB document ceiling. `--summary` drops heavy arrays while
  retaining explicitly requested context/graph/directory/impact answers. Terminal tables share the detected width, shorten
  paths from the front, omit empty language rows, use semantic color, and place detailed inventory
  first so the overview, configuration hint, and most decision-relevant verdicts remain nearest
  the prompt.
- **Frontend:** `apps/web` is the Shadcn-based live daemon dashboard with an on-demand, searchable,
  bounded dependency-graph explorer. SSE reconnects reconcile the canonical snapshot and lagged
  streams reconnect instead of silently losing state. Daemon scans retain source facts and resolver
  configs for revision integrity, while graph topology is built and cached only when requested. The
  explorer groups mixed repositories into deterministic architecture scopes, supports breadcrumb
  drill-down and file neighborhoods, highlights direct relationships on one click, opens nodes on
  double-click, and provides factual scope/file/connection inspectors. Dense views retain readable
  zoom and subdued idle topology plus a populated high-contrast minimap; `apps/landing` is a
  standalone, responsive public product page on the same React/TypeScript/Vite/Tailwind stack,
  with bespoke styling and the RepoScout fox artwork.
- **Quality gates:** Rust formatting, clippy, and test suites; dashboard Vitest; and production
  builds for both frontend packages. Both apps use the TypeScript 7 compiler. The shared ESLint
  package uses Microsoft's [TypeScript 6 compatibility alias](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/#running-side-by-side-with-typescript-6-0)
  (`@typescript/typescript6`) for the TypeScript API:
  TypeScript 7.0 has no programmatic API, and `typescript-eslint` requires TypeScript below 6.1.
  Revisit this alias when `typescript-eslint` and the local rule support the new compiler API;
  keep app compilers independent of lint tooling. Frontend linting also tests the local import-alias
  rule; it reads inherited/JSONC paths with TypeScript's config parser, independent of `TS_NODE_*`.
  Exact mappings and trailing `/*` prefix mappings require one target per alias. Empty or
  unsupported mappings fail explicitly instead of skipping lint; directory fixes preserve `/`.
- **Development scenarios:** `./scripts/test-scenarios.sh` runs opt-in behavioral scenarios
  over isolated synthetic repositories, using the release binary and serial two-worker CLI
  processes. These scenarios compile but stay ignored in ordinary tests/CI. Expectations cover
  revision identity, navigation/impact and inventory/health/cache boundaries; see
  [development scenarios](docs/development-scenarios.md).
  The `journeys` group checks response-driven CLI chains and private step transcripts; those
  contract checks alone do not establish that users obtain sufficient evidence. The `acceptance`
  group follows [independently frozen user requirements](docs/user-acceptance-cases.md) for PR
  reviews, a support-ticket investigation and tariff maintenance. Python 3 probes establish
  fixture behavior independently. Missing necessary evidence remains a failing opt-in case,
  including when the CLI honestly discloses it. No model or agent harness is involved.
  The [acceptance baseline](docs/user-acceptance-results.md) exposed missing module-level bindings
  in declaration reads: nine of 18 tests failed; PR review and specific new-debt cases passed.
  Explicit `read --file` and C/D driver updates close that gap without changing the requirements,
  fixtures or budgets: all 18 acceptance tests now pass. The seven existing journeys, 121 affected
  CLI regressions and 20 query unit tests pass too; all-target Clippy, compilation of all test
  targets and the release rebuild passed under a user-authorized, monitored compiler exception.
  The [results](docs/user-acceptance-results.md) retain the RED baseline, output-size comparisons,
  resource measurements and unexecuted checks; no model-token or review-quality gain is claimed.
  The opt-in `efficiency` group implements five of the six independently frozen
  [efficiency cases](docs/user-efficiency-cases.md): noisy checkout reviews, import/configuration
  changes, independently wired applications, sparse invoice evidence and caller-owned context
  reuse. The retry case was deferred because its investigation risks overlap existing tests.
  Complete CLI responses, arguments, repeated source and phase costs are recorded against the
  original limits; existing acceptance criteria remain unchanged. See the separate
  [efficiency results](docs/user-efficiency-results.md) for observed gaps, validation and limits.
  Explicit `read --range` closes the two sparse-evidence gaps: all 28 efficiency tests now pass,
  including the four formerly red cases. I retrieves its actual binding/helper in four calls;
  K emits five follow-up source lines instead of 12 by retaining the seven unchanged body lines.
  Two [follow-up cases](docs/user-efficiency-followups.md) additionally cover later multiline
  imports and two disjoint binding changes around retained context. They exposed driver gaps,
  corrected without weakening their frozen obligations or budgets; the original cases stay intact.
  The results preserve both RED baselines and do not infer model-session savings.
  PR review corrected argument accounting to include the actual prepared executable before launch;
  a failed-read/retry regression covers complete argv, including spaced and Unicode arguments.
  A [manual GitHub workflow](.github/workflows/development-scenarios.yml) runs all seven families
  or one selected family, serially, retaining bounded diagnostics for three days. It has no
  automatic triggers. The separate Linux [measurement tool](docs/scenario-measurements.md)
  records cold/warm known-source query costs and individual CLI kernel peak RSS; it is not a
  discovery benchmark or model harness.
- **Development install:** `~/.local/bin/reposcoutdev` is a symlink to
  `target/release/reposcout`; `reposcout` is reserved for the public release.
  **Rebuild release after any code change** (`cargo build --release`) — see `AGENTS.md` and
  `docs/agents/validation.md`.
- **CI gates:** `--fail-on "max-cyclomatic>30,duplicated-pct>5,…"` (exit 2), or
  `--baseline b.json --fail-on-regression` to fail when any metric worsens.

## Mental model (60 seconds)

`src/model.rs` is the **serde contract**: every analyzer writes into these structs,
every reporter reads from them, integration tests assert the shape. `config.rs` resolves
global/project layers before `main.rs` applies CLI overrides. `scan.rs`
orchestrates: discover files (`walk`), analyze each in parallel (`rayon`), consult the
`cache`, run cross-file duplication, attach `git` churn, aggregate a `Summary`, and optionally
derive reusable graph analyses plus the bounded plan in `context.rs`. Diff-scoped context keeps
the primary analysis scoped and builds a distinct cached planning universe; `graph.rs` owns the
shared topology used by both context and impact.
`query.rs` owns task-oriented capabilities/symbol lookup and explicit source queries over shared
analysis facts; definition spans, hashes and returned bytes belong to the same captured file
content, without an atomic cross-file snapshot guarantee;
`report/agent_summary.rs` owns the hard-bounded pure scouting projection;
`debug_log.rs` owns the process-wide diagnostic session; `dup/fuzzy/plan.rs` owns deterministic
rare-first Type-2 admission; and `report::render` turns the `ScanReport` into table/json/markdown.

Analyzer signatures are decoupled and mostly frozen; `scan.rs` is their only caller.
Read `AGENTS.md` and `docs/agents/architecture-contracts.md` before changing any of them.

## Recent direction

RepoScout's core analyzers matured into a source-first, cache-backed scouting layer with bounded
context, change, graph, review, and machine-query contracts. The current focus is trustworthy
evidence and human/agent usability: explicit completeness, production-focused duplication,
guardrailed execution, safe outputs and releases, and concise terminal/JSON projections.

The detailed release history lives in `CHANGELOG.md`; do not rebuild it here. Keep only direction
that a new maintainer still needs to interpret the current architecture and roadmap.

## Known limitations & sharp edges

1. **Duplication matches text, not semantics.** `top_duplicates` is a strong cleanup
   signal, but a few entries can be real-yet-not-extractable (e.g. identical per-file
   import preambles). We deliberately do **not** try to classify "extractable vs not" —
   `similarity` + `copies` + `locations` let the reader judge in a second. Don't add a
   fragile heuristic here without strong evidence it beats the current honesty.
2. **Default CLI Type-1 and Type-2 analysis is bounded on pathological pools.** Reported matches retain the
   same verifier/precision, but recall is partial when `diagnostics.type1_analysis_partial` or
   `diagnostics.type2_analysis_partial` is true. Combined percentages are lower bounds when skipped
   clone-detection work is the only gap; omitted source can also change the denominator. Do not remove
   limits or silently auto-escalate; a higher-effort mode should be reconsidered only if real usage
   shows that partial results materially reduce the tool's value.
3. **Vendored / generated source can still affect inventory and non-duplication health signals.**
   Minified files and recognized bundles/chunks are excluded from duplication by default, but all
   recognized content still affects inventory and token counts, and other generated or vendored
   source can still enter complexity, markers, risk, and test-presence. Use `health_excludes` /
   `--health-exclude` to retain such paths only as inventory/navigation facts, or `excludes` /
   `--exclude` to remove them from the complete scan. `.gitignore` is respected by default;
   lockfiles are excluded by default.
4. **First-class complexity covers Rust, Python, JS, TS/TSX, Go, PHP, C#, GDScript, and Godot shaders.** Generic code
   languages get tokens/lines/markers/dup plus *heuristic* complexity flagged `approximate`
   (contributes to `mi_avg`/`mi_min` but not to per-function cyclomatic/cognitive stats).
   Non-source formats always retain inventory/line facts and receive health analysis only when
   their format or all-content scope is explicitly selected.
5. **Heuristic thresholds.** `min_dup_tokens=50`, `min_dup_lines=3`,
   `near_dup_min_similarity=0.85` are defaults that worked well in practice, tunable via
   `reposcout.toml`. There's no magic here — revisit them if a repo type shows noise.
6. **Per-file cache entries store `FileReport` plus reusable source facts**, keyed by content hash
   + version + the effective per-file analysis profile (token encoding/enablement, complexity,
   imports, markers, and health-file eligibility/excludes). Declaration outlines enrich entries only
   for queries/context; graph import, parse, and type-relation facts enrich them lazily for CLI graph
   consumers and are captured by daemon refreshes to preserve immutable revision inputs.
   Churn has a separate OS-cache index of immutable commit events and exact result views.
   `Duplication`, graph topology, and `Summary` remain scan-wide computations. `--no-cache`
   disables both per-file and churn caches. Analysis cache writes are best-effort across scans,
   explicit/snapshot reads, changes, and definition plans; failures preserve results and remain
   quiet unless `--debug-log` is enabled, which records the cache path and underlying cause.
   Cache failures never trigger repository-local storage or retries with broader permissions.
7. **`SCHEMA_VERSION` is `2.0`.** Test-presence output is optional and carries framework evidence,
   so consumers must treat an absent field as “no supported configured runner found.” Detection
   uses the bounded discovery universe for the requested scope plus fixed-name runner evidence in
   target ancestors through the Git root, reads candidate manifests through the bounded no-follow
   path, and scopes runner defaults to the evidence directory. The ancestor probe supplies project
   context without widening the analyzed file scope. Explain, rollups, baselines, risk output, and
   aggregate reports do not publish inferred source-to-test or `untested_*` claims. Additive fields
   (e.g. `similarity`, `top_duplicates`) have been treated as non-breaking for this pre-release tool.
   **Bump it and update the integration tests for any breaking JSON change.** Additive fields must
   carry `#[serde(default)]` so old baseline/cache JSON still deserializes before explicit
   compatibility checks.
8. **The dependency graph and `--impact` cover every first-class language heuristically.** `graph.rs`
   resolves relative imports, TypeScript `baseUrl`/`paths`, deterministic local package metadata,
   unambiguous Python absolute/`src` and namespace-package imports, Composer PSR-4/PSR-0 maps, and static PHP includes,
   plus Rust module/Cargo-local paths, Go module-local package imports, unique local C# namespaces,
   and project-scoped Godot resource/UID/global-name relationships. C# type relationships are
   conservative syntax evidence; Godot inheritance is file-level dependency evidence, not separate
   symbol topology. It is not a compiler,
   package manager, or SCIP/language-server index. Custom package conditions, external packages,
   symbol-level Rust references, and exact intra-package Go file references remain outside the
   graph. Each edge names its resolver; unresolved imports, parse/config errors,
   and impact confidence make uncertainty explicit. Treat orphans, cycles, and impact as strong
   hints, not proofs.
9. **`ANALYZER_VERSION` (cache.rs) gates the cache, not `SCHEMA_VERSION`.** Any change to
   what a `FileReport` contains needs an `ANALYZER_VERSION` bump or stale cache entries
   will resurface. Summary/top-level-only changes don't. `--no-cache` sidesteps it.
10. **The context plan ranks whole files and outlines declarations; it does not pack source
   fragments.** Every first-class language can contribute graph relationships; other recognized
   languages retain non-graph ranking signals. It deliberately omits a file that cannot fit the hard token/file
   budget but retains a bounded `outline_only` projection for oversized explicit focus/change
   seeds, and independently caps outline symbols/bytes. Focus misses/ambiguity remain explicit. In diff mode, `context` may reference
   unchanged full-tree files even though `summary`, `files`, and findings remain diff-scoped.
   Context strategy `3` records explicit focus as structured high-confidence distance-zero
   evidence. Agent-summary classifies this and other direct evidence without changing the ordered
   underlying `context.files` contract; without a focus or change seed, it keeps the direct tier
   empty and presents general candidates only as bounded expansion. Oversized explicit seeds remain
   visible in the outline-only tier. Change-summary strategy `2` preserves focus evidence in the
   merged reading order.
11. **Ignore-policy failures make discovery partial.** Ordinary discovery and worktree/index/revision
   queries share the configured ignore-file byte, line-count and line-length limits. Invalid,
   unreadable or over-limit rules exclude their governed scope and expose rejection/partiality
   diagnostics instead of silently widening discovery. Repository-owned ancestor rules stop at
   the Git root, or at the scan target outside Git; `safe` disables repository-owned ignores.

## Candidate next steps (ideas, not commitments)

See `ROADMAP.md` for evidence-gated opportunities. None are release blockers or committed next
steps: higher-effort Type-2 analysis, additional team profiles, external diagnostic seeds,
historical trends, additional distribution channels, and optional precision-index interoperability
all require real usage evidence. MCP/read-only protocol work is explicitly out of scope; stable CLI
JSON/NDJSON and shared query contracts remain the integration baseline. The bar remains: does the
feature directly improve a scouting decision without making the default path slow or the evidence
less honest?

## Working agreements (the easy-to-forget ones)

- Fresh shells don't have cargo on PATH: `source "$HOME/.cargo/env"` first.
- **Rebuild `--release` after every code change** so the global symlink stays current.
- Run local builds and checks serially under the
  [validation guardrails](docs/agents/validation.md#resource-safety-guardrails). The RSS cap covers
  the whole session, not each process. Dedicated measurements and evaluations keep their own budgets.
- Global flags come **after** any subcommand (git-style; `args_conflicts_with_subcommands`).
- Add cross-cutting duplication policy in `dup/mod.rs` orchestration (currently
  `analyze_with_diagnostics`), not in the frozen `exact::detect` / `fuzzy::detect` adapters.
- Treat `HANDOFF.md` as a maintained current-state contract: update it in the same patch whenever
  architecture, defaults, trust boundaries, versions, limitations, or working agreements change;
  keep historical release detail in `CHANGELOG.md` instead.
- Do not edit skills.sh-managed `.agents/skills` files by hand. Edit only the canonical
  `skills/reposcout` package when changing RepoScout's own skill, then run the repository sync/check
  script to refresh its `.agents` mirror.
- For dependency alerts, trace the transitive path and exhaust the package manager's targeted
  lockfile/security update path before adding policy. Overrides, direct transitive pins, ignores,
  and release-age exclusions require proof, narrow scope, and an explicit removal condition;
  remove stale exceptions whose governing policy is inactive.
- Keep the root `AGENTS.md` as a compact mandatory router with essential safety and architecture
  invariants inline. Detailed normative guidance belongs in focused `docs/agents/` references;
  update routing and affected references together, and keep the root at or below roughly 9.6 KiB
  so the project-instruction ceiling retains headroom.
- Apply the [metric regression expectations](docs/agents/metrics.md#metric-regression-expectations)
  and [bug-fix evidence rules](docs/agents/validation.md#bug-fix-evidence-and-review) when
  changing or reviewing analyzer semantics.
- Validation before commit covers Rust formatting, clippy, and tests; dashboard build/tests;
  the landing build; `cargo build --release`; and a repo-local sanity scan. The full proportional
  checklist is in `docs/agents/validation.md`.
