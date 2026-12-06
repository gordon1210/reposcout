# Changelog

All notable user-facing changes to `reposcout` are recorded here. Unreleased work stays
at the top, released versions are listed newest first, and new entries are prepended
within their section.

## [Unreleased]

### Security

- Update the frontend lint toolchain's transitive `cross-spawn` and `minimatch` dependencies.

### Changed

- Update the dashboard to React Flow 13 while preserving graph zoom and viewport margins.
- Update the daemon filesystem watcher to notify 9 for more reliable recursive watches.
  Building from source now requires Rust 1.91 or later.

### Fixed

- Recognize PHP `match` expressions used as cast or `clone` operands. Analyzer version 28
  refreshes cached parse-derived facts for the updated PHP grammar and Tree-sitter runtime.

## [0.6.1] - 2026-11-23

### Security

- Update the HTTPS updater's certificate verifier and bundled trust store to reject distrusted
  emSign intermediates. To upgrade from v0.6.0, follow the
  [verified installation procedure](docs/getting-started.md#verified-installation).
  See [RUSTSEC-2026-0382](https://rustsec.org/advisories/RUSTSEC-2026-0382.html) and
  [RUSTSEC-2026-0381](https://rustsec.org/advisories/RUSTSEC-2026-0381.html).

### Fixed

- Parse newer PHP syntax with tree-sitter-php 0.25: files with a group `use` declaration behind
  a leading backslash now report their imports and functions instead of parse errors, and
  `clone` with arguments, partial application such as `$f(?, 2)` and asymmetric visibility such
  as `private(set)` no longer count as parse errors. Analyzer version 27 refreshes cached facts.

## [0.6.0] - 2026-10-12

### Added

- Add an `unresolved dispatch:` line to the `review-context --brief` header for added methods
  that implement an existing member name without any resolved caller, with bounded head receiver
  call sites. The brief note now says that it is static and that repository checks still run
  before concluding. The bundled skill traces inputs of new registry, interface, enum or config
  variants into unchanged validating or storing code, requires an executed check for a no-issues
  verdict and a minimal witness for findings, since a green suite does not cover new variants.

- Add a Claude Code runtime to the local review evaluations, isolated and accounted like the
  Codex runtime, and a `reposcout-guided` arm whose task names the skill; guided and neutral
  results are never pooled. Add generated complex TypeScript review stages
  (`complex-development`, sealed `complex-holdout`, `complex-holdout-b` and `complex-holdout-c`)
  of about 500 files with 15k–100k-token diffs and a 1,200-second episode limit. Sandboxed runs
  also provide common file utilities such as `mkdir`, `mktemp`, `rm`, `tar` and `diff`.

- Add `review-context --brief`, a compact Table/Markdown review brief with changed definitions,
  diff hunks, direct consumers, nonzero analysis gaps of the changed files and head-snapshot doc
  mentions within a 4,096-token default ceiling; an explicit `--budget` always wins. Identifier
  renames repeated across hunks fold into rule summaries with their sites only where every site
  provably renames an in-tree binding of its file, and whole declarations moved unchanged fold
  into summaries naming their destinations. Hunks explained by other repeated edits show only
  their changed lines; deviations from a repeated edit, reorders, indentation changes in
  indentation-sensitive languages and moves between test and non-test files stay visible. Old
  spellings still present in head are listed for verification. Direct importers without resolved
  call/reference evidence, such as Python modules, list bounded usage lines that name the change's
  identifiers. Omitted hunks are counted exactly and listed or grouped with
  `git diff --no-indent-heuristic` commands on resolved commits; JSON output is unchanged.

- Add bounded external fixture bundles, shared signed review identities and fixed development,
  heldout and three-case follow-up schedules for larger local Codex evaluations, preserving all historical
  cases and results. Qualification and real model results remain separate from harness tests.

- Add opt-in Codex review evaluations over disposable synthetic repositories, with independent
  domain oracles, isolated baseline/RepoScout/skill comparisons, blinded quality adjudication and
  complete assigned-run reporting. Historical negative results remain intact; evaluator tests
  and smaller source outputs are not presented as evidence of model-token savings.

### Changed

- Describe the bundled skill by review task (judging merge or ship safety, explaining what
  changed, finding defects, regressions and risks) and name `review-context --brief` before
  `git diff` or `git log`. For exploring a codebase, planning work or choosing files to read, the
  description names `reposcout --agent-summary .` before `ls`, `find` or `grep` sweeps and still
  lists symbol lookup, definition reads, dependencies and change impact, so agents choose RepoScout
  for review and exploration questions without being told to.
  The review step explains rename sites, compact `[Rn]` hunks and the brief's fetch commands, and
  asks agents to check that moved code's names resolve the same at the destination. Each finding
  cites the documented rule or base behavior it breaks, the breaking head line and one affected
  caller on the active path.
- Start committed reviews in the bundled skill with one `review-context --brief` call and read
  only what it leaves open. Listed consumers are leads: before concluding that nothing breaks,
  agents check each call site in context or run the tests that exercise it.
- Add the committed two-revision review procedure to the bundled skill next to its repository
  scouting, source, context-planning, health, configuration-consent, reporting and CLI-trust
  guidance, and move committed-review details into their own reference. Load detailed guides only
  for needed unfamiliar semantics; preserve pinned source, exact quotations, trust boundaries and
  uncertainty without a mandatory guide-reading chain. When the CLI is missing, the skill tells
  the user and continues without it.
- Prefer body-free Table orientation in the committed-review skill when its revision handles,
  relationships and uncertainty fields answer the reading question. Keep JSON for automation,
  exact structured details and literal source, without requiring duplicate format requests or
  changing CLI defaults. Deterministic output-size checks do not establish model-token savings.
- Reuse pinned source provenance in committed reviews and choose validation for unresolved
  questions. Keep working/staged/deep-review routes available without treating extra replay
  breadth as better review quality or requiring a fixed tool sequence.

### Fixed

- Resolve call and reference sites outside every declaration, such as module-level code, route
  registrations and anonymous test callbacks (`describe`/`it`), from a synthetic `(module)` source
  (kind `module`) in review-context instead of reporting them as missing-owner. JavaScript and
  TypeScript `catch` parameters, `for…of`/`for…in` declarations, shorthand destructuring and arrow
  parameters now shadow same-named imports. `consumers` does not return module-scope sources as
  hits because they have no readable declaration. Analyzer version 26 refreshes cached facts.
- Resolve Python `from package import module` imports through PEP 420 namespace packages (no
  `__init__.py`) to the imported module files, so graph, impact and review consumers include
  those importers. On regular packages, `from package import name` keeps the `__init__.py`
  dependency and also links an existing `name` submodule. Missing modules below a scanned package
  directory now count as unresolved imports instead of silently disappearing. Bumped the cached
  analyzer version to 25.

- Render `review-context` Table and Markdown diff and source bodies with real newlines instead of
  literal `\n`, still escaping other control characters.

- Keep live evaluation campaigns, detailed reports, controller evidence and private grading
  packets outside Git checkouts. Add a strict typed public-summary export and a lightweight
  publication policy that rejects raw results, archives and local authoring records.
- Bound external review-fixture reads before loading source bytes, rejecting excessive byte/file
  counts and nonregular files. Make counter-scope calibration an explicit private input instead
  of relying on a controller-specific runtime fingerprint.

- Retain affordable direct changed-declaration references before weaker body-free `review-context`
  metadata under output pressure, including resolved test callers. Human formats admit needed
  revision/hash handles together with each reference, including handles beyond the initial
  candidate prefix; failed packets roll back without losing smaller alternatives. Source
  selection, coverage, output caps and JSON shape remain unchanged. Explicit source/diff requests
  retain their established body allocation.
- Accept semantically verified clean review answers with the empty or partial evidence arrays
  permitted by their visible contract. Preserve strict checks on supplied quotations, revisions,
  findings and execution claims, and retain original grades alongside versioned offline corrections.
- Require a distinct tool network namespace as well as a denied socket probe, retaining the
  observed namespace, operation and error. Preserve attributable normalized costs before an
  invalid review follow-up in separate partial-cost summaries without inventing complete totals
  or adding cumulative counters twice; original evaluation exports remain unchanged.
- Pin and copy the review evaluator's required runtimes, including Node outside `/usr/bin`, and
  verify launcher/import availability before consuming a model assignment. Preserve redacted
  private failure phases and pin differences, stop batches on shared prerequisite failures, and
  count failed main-arm episodes as incomplete pairs without rewriting historical outcomes.
- State the review episode's zero-based step ID and retained-evidence indexing convention in
  delivered evaluation prompts and answer schemas. Preserve the ambiguous campaign's original
  strict grades as excluded calibration; do not rewrite answers or relax source checks.
- Confirm owned evaluation processes have fully exited before accepting transient missing-process
  observations, bind retained execution fences to their PID namespace, and preserve private
  observation diagnostics. Keep failed campaigns and separate recovery evidence intact.
- Align prepared review fixtures' Git index with each pinned head, including follow-up revisions,
  and adjudicate alternative witness representations without treating their shape as a proven
  behavior error. Preserve affected observed campaigns as excluded calibration evidence.

## [0.5.0] - 2026-10-07

### Added

- Add opt-in synthetic development scenarios for review preparation, investigations, repository
  health and bounded evidence reuse, with an exclusively manual GitHub workflow. A separate Linux
  measurement tool records known-source cold/warm query costs and individual CLI peak RAM.

- Add explicit `read --range FILE START END` for exact, inclusive physical-line excerpts. Small
  module bindings and changed imports can be retrieved without repeating unrelated function
  bodies; existing snapshot/hash checks, source deduplication and output limits remain shared.
  Ranges preserve exact bytes, expose requested bounds and never silently clip at EOF or budget.

- Add explicit `read --file FILE` for complete, budgeted source including module imports and
  registration tables. Batched file and definition reads share captured identities, snapshot and
  hash checks, source deduplication and output limits; compact defaults remain unchanged.

### Changed

- Update the bundled agent skill for explicit file/range reads, snapshot/hash identity and
  reuse of unchanged source, including the limits of bounded import-context reads.

### Fixed

- Update transitive `source-map-js` to 1.2.2 in frontend build/test tooling to fix
  CVE-2026-93749 (indexed source-map denial of service), without dependency overrides.
- Keep frontend linting compatible with TypeScript 7 app builds by using Microsoft's TypeScript 6
  API compatibility package for ESLint and the local import-alias rule. App compilers remain on
  TypeScript 7 with the full existing lint checks.

## [0.4.1] - 2026-10-05

### Fixed

- Read historical Git-tree and index source independently of current source-parent symlinks,
  retaining Git file-mode checks, current ignore/exclusion policy, hash checks and worktree
  no-follow protection.
- Preserve changed-file identities under tight `review-context` output budgets by reducing large
  declaration/range lists first, with per-side omission counts, and removing oversized identities
  before smaller independent changes when whole entries still cannot fit. Reconsider omitted
  impact/context evidence and requested bodies when eviction frees enough output space.
- Retain both revisions' declaration and caller evidence for pure body insertions and deletions
  in `review-context`, matching counterparts through unchanged declaration headers rather than
  treating adjacent declarations as changed.

## [0.4.0] - 2026-10-04

### Added

- Add `review-context` for revision-pinned PR preparation: base/head change inventory and changed
  declarations, per-revision static impact, test hints, whole-file source-token costs, and an
  optional budgeted reading list with explicit source/diff delivery. Analysis gaps, selection
  exclusions and output omissions remain separate. The command uses the user's tokenizer and
  leaves all agent allocation and work splitting to the caller.

### Changed

- Refresh `tiktoken-rs` and `thiserror` through their existing dependency constraints. Bump the
  cached analyzer version to 24 so per-file facts are recomputed with the updated tokenizer and
  regex backends; default/configured encoding selection and JSON schema 2.0 remain unchanged.
- Require successful Rust and release-helper CI for the exact tagged commit before release builds;
  a missing or incomplete latest run now stops publication immediately. Release helper fixtures
  run on every `main` push and on relevant pull requests.
- Use macOS 15 for Apple Silicon release builds and Ubuntu 24.04 for global release jobs while
  retaining Ubuntu 22.04 for the Linux binary compatibility baseline. Refresh cargo-dist to 0.33.0,
  cargo-auditable to 0.7.6, the Rust toolchain action snapshot, and pnpm within version 11.
- Build downloadable macOS development binaries only on `main` pushes and manual Rust CI runs.
  Keep internal release transport artifacts for seven days and omit the dist binary upload on PR
  plan-only runs.

### Fixed

- Remove vulnerable `braces` from frontend lint tooling by replacing the import-alias plugin
  with a tested local rule, retaining alias enforcement and fixes. Update `brace-expansion`
  through its existing constraints; no audit ignores or dependency overrides are added.
- Preserve unknown PR change mappings when either revision cannot be captured and retain resolved
  references under incomplete mapping with an explicit file-based change basis, prioritizing
  external callers over internal references; keep unrelated resolver configurations out of the
  reading list and retain both revisions' relations under
  output limits. Show identity and typed evidence in human output, enforce cooperative review
  deadlines through analysis and rendering, and explicitly exclude ambiguous Unix backslash
  paths from graph inputs without losing their source/change evidence.
- Fail release portability checks when `otool` or `objdump` fails, and run a tiny scan from each
  packed binary before publication. Require both target archives, checksums, installer, SBOM,
  source archive, and manifest before attestation and release.
- Trigger Frontend CI when its own workflow changes, and prevent ordinary CI checkouts from
  retaining Git credentials.

## [0.3.3] - 2026-09-25

### Changed

- Bumped the cached analyzer version to 23 for corrected per-function cognitive complexity and
  nesting facts; the JSON report schema remains 2.0.

### Fixed

- Keep Rust and Go `else if` chains at one nesting level while preserving the higher cost of
  explicitly nested `if` blocks.
- Count Boolean operator sequences once through transparent parentheses, including Rust `let`
  chains and GDScript `and`/`or` expressions. Operator changes and negated groups remain distinct;
  Boolean expressions inside calls or nested functions retain their own scope.

## [0.3.2] - 2026-09-22

### Fixed

- Anchor ordinary Unix source reads to an open root directory and open files nonblocking, so
  concurrent parent symlink swaps cannot redirect analysis and FIFO replacements cannot stall it.
- Preserve longer exact duplicates behind heavily repeated prefixes. Type-1 candidate sampling
  and work limits now expose partiality in diagnostics, capabilities, work scope, agent summaries,
  and production-duplication completeness.
- Enforce ignore-file byte, line-count and line-length limits through one shared policy for scans,
  worktree queries, index and revision snapshots. Invalid or unreadable ignore rules exclude their
  affected scope and report a partial scan instead of silently widening discovery.
- Refresh daemon targets beneath ancestors named `target`, `dist`, `node_modules`, or `.git`.
  Reload effective configuration for each scan and watch relevant Git refs, HEAD, index, grafts and
  excludes, including metadata outside linked worktrees. Failed configuration reloads preserve
  the last successful report.
- Keep separate analysis cache files for each profile, preserving hits when alternating commands.
  Repository cache resets remove all profiles and the legacy cache file; writes stay best-effort.
- Validate nested dashboard report and graph payloads, schema compatibility and revision numbers
  before accepting API responses. Malformed refreshes retain the last valid report with an error.

## [0.3.1] - 2026-09-22

### Added

- Added first-class C# analysis with tree-sitter line and marker facts, callable complexity,
  imports, symbol/definition outlines, structured duplication, unique local namespace graph edges,
  and conservative local type relationships.

### Changed

- Bumped the cached analyzer version to 22 for C# parse-derived facts; the additive report schema
  remains 2.0.

### Fixed

- Keep scans, source and snapshot reads, changed-definition queries, and definition plans working
  when the OS analysis cache cannot be written, including in read-only sandboxes. Cache failures
  stay silent in ordinary output; opt-in debug logs include the failed cache path and cause.
- Recognize `.jsonl` files as JSON inventory instead of reporting them as unsupported. Existing
  `.jsonc` recognition remains covered by the same regression test.

### Security

- Updated `rustls` to 0.23.45 and `rustls-webpki` to 0.103.15 to remediate
  RUSTSEC-2026-0285 in the HTTPS update client.

## [0.3.0] - 2026-09-13

### Added

- Added deterministic body-free `find` candidates, bounded definition `plan` with explicit source,
  and conservative Rust/JavaScript/TypeScript/TSX consumer queries with content-checked read targets.
- Added bounded SARIF, Cargo/rustc JSON and text diagnostic input as existing-context seeds,
  preserving independent input/scan coverage and compact agent-summary output.
- Added offline six-feature evaluation fixtures, canonical usage accounting and a separate
  externally attested native Codex window adapter, plus a [38-run observed pilot](docs/agent-evaluation.md).
  All bounded answer checks passed; the pilot does not establish net token savings.

### Changed

- Bumped analyzer version to 21 for shared lexical, definition-planning and call/reference facts,
  including corrected non-function reference extraction;
  schema 2.0 and ordinary body-free scouting defaults remain unchanged.

- Updated the tree-sitter runtime to 0.27.0 and adapted child-count indexing to its API.
  Analyzer version 19 invalidates cached parse-derived facts for the updated parser recovery
  behavior; grammar versions and JSON schema 2.0 remain unchanged.

### Fixed

- Kept explicit plan source requests aligned with the budget-projected selections and file identities.
- Included unknown-format and unreadable files in lexical-search coverage without double-counting
  recognized unsupported formats; exact name/path matches survive bounded lexical term storage.
- Resolved captured non-call value references to supported non-function declarations in consumer
  queries while preserving function-only calls and conservative shadowing/scope checks.

## [0.2.3] - 2026-09-12

### Added

- Added Unix-only `changes` queries for body-free changed-definition selection and explicit
  `--source` delivery across working, staged and direct revision comparisons. Snapshot reads via
  `read --snapshot worktree|index|REF` retain pinned content identity, including deleted source.
  `--changed-definitions` adds separately bounded body-free evidence to change-summary/review;
  capture, mapping/work-limit and output gaps remain distinct.

- Added Unix-only explicit `read` queries for known worktree definitions by file and exact symbol or line,
  batch targets under a shared token/byte output budget, and optional body-free file outlines.
  Content hashes, stale checks, ambiguity and omission states preserve the boundaries of each
  response; ordinary scouting and context defaults stay body-free. Non-Unix builds reject source
  and outline queries before source I/O; capabilities expose platform availability.

### Changed

- Bumped the cached analyzer version to 18 for precise definition facts. The additive machine
  contract retains schema 2.0 and reuses the ordinary analysis/cache pipeline.

### Fixed

- Protected the parent directory of an existing-file `changes` target against output writes,
  preventing an output path from overwriting a sibling source file.

### Documentation

- Updated the bundled skill with direct known-definition and changed-definition routes,
  snapshot selection, explicit source delivery, shared budgets and coverage-aware follow-up.

## [0.2.2] - 2026-09-07

### Added

- Integrated Godot 4 scouting: GDScript and shader AST metrics/duplication; scene, resource, and
  project inventory; signal/property/constant/scene-node lookup; project-scoped resource, UID,
  global-class and autoload dependency context; and GUT/GdUnit4 enabled-plugin test-presence hints.
  Godot data formats remain outside code health by default. The canonical fixture matrix now
  covers 36 formats, and daemon graphs retain project/UID configuration per immutable revision.

### Changed

- Bumped the cached analyzer version to 17 for Godot facts and symbol kinds; the additive machine
  contract retains schema 2.0. Daemon watchers ignore generated `.godot/` events.

## [0.2.1] - 2026-09-04

### Added

- Added `--agent-summary`, a JSON-only scouting projection that defaults to the `agent` profile,
  exposes compact coverage/inventory/assessment and leading health/context evidence, records exact
  projection-local count/token omissions, and guarantees a complete newline-terminated JSON record
  within a hard 16 KiB limit. Context seed/graph coverage and analyzer-specific Type-2/churn
  partiality prevent empty or partial evidence from appearing complete.

### Changed

- Context strategy 3 now records explicit focus paths as structured high-confidence distance-zero
  evidence, allowing compact consumers to distinguish direct reading candidates from later
  expansion without changing the existing ranked context plan. Change-summary strategy 2 carries
  that focus role and confidence through its merged reading order.

### Fixed

- Included context `outline_only` and `unmatched_focus` paths in the central machine-output UTF-8
  validation used by JSON, NDJSON, SARIF, and graph renderers.
- Documented agent-summary context tiers so oversized explicit seeds are inspected before direct
  evidence and unseeded orientation candidates are not mistaken for task-specific evidence.

- Reconciled the dashboard from the canonical snapshot on every SSE open or reconnect, closed
  lagged SSE streams so the browser can recover, and prevented older snapshot requests from
  overwriting newer scan state.
- Made impact-only scans reuse available changed-file graph facts while applying the configured
  graph read limits and shared scan deadline to remaining full-tree topology reads.
- Prevented ordinary cached CLI scans from carrying unrequested graph facts into report assembly
  and rereading resolver configuration when no graph consumer is active.
- Made the dashboard Vite configuration compatible with the native ESM config loader and replaced
  the yanked optional `chacha20` lockfile resolution with the compatible `0.10.2` release.
- Normalized cargo-dist's source and unified SHA-256 files to exactly one trailing newline before
  release verification, eliminating spurious `shasum --check` format warnings without changing
  the recorded archive digests.

### Documentation

- Corrected the daemon graph contract: watched scans intentionally capture revision-scoped source
  facts and resolver configuration for integrity, while topology remains lazy and revision-cached.

## [0.2.0] - 2026-08-18

### Changed

- Test-presence output is now conditional on discovered repository evidence for a supported test
  runner and identifies the detected framework and evidence path; repositories without an established test
  setup omit the metric instead of interpreting test-looking filenames. The output no longer
  publishes inferred source matches, `untested_*` fields, or matching-test risk reasons. Detection
  now includes otherwise unsupported manifest/configuration files from discovery, carries
  fixed-name runner evidence from target ancestors through the Git root into subpath scans without
  widening their analyzed scope, applies repository ignores and path exclusions to that evidence,
  uses bounded reads for content-bearing manifests, scopes runner defaults to the evidence
  directory, parses Python dependency declarations structurally, and interprets package scripts
  by command position so Node application arguments cannot masquerade as runner flags.

### Security

- Updated the transitive `nanoid` lockfile resolution used by the frontend toolchain to patched
  version `3.3.17`, resolving `GHSA-2v37-7h3g-55p8`, and removed obsolete minimum-release-age
  exceptions that had no active policy.

### Documentation

- Expanded the bundled agent skill with shared-budget multi-focus context planning and
  completeness-aware conditional `jq` decision queries that preserve producer failures, choose
  narrow analyzers, cap output, and return at most one actionable result.
- Refactored the oversized root `AGENTS.md` into a compact mandatory router with critical safety
  and architecture rules inline, backed by focused normative references under `docs/agents/` for
  repository ownership, contracts, metrics, reports, graph/context behavior, and validation.
- Corrected the daemon's documented bearer-token, loopback, SSE, and remote TLS-proxy boundaries;
  refreshed the maintainer handoff and manifest-owned toolchain guidance; and reduced delivered
  roadmap history to concise pointers instead of duplicating the changelog.

## [0.1.15] - 2026-08-08

### Changed

- Human terminal tables now share the detected terminal width instead of shrinking to unrelated
  content widths. Each table allocates that width by column role, keeping metrics compact while
  shortening paths from the front to preserve filenames and line numbers on a single row.
- Human terminal reports now place detailed inventory first and health, risk, diagnostic, and
  assessment signals near the prompt, ending with the compact overview and configuration hint.
  Empty per-language duplication rows are omitted, and semantic colors highlight concrete
  outcomes, warnings, and failures without changing machine-readable output.

## [0.1.14] - 2026-08-07

### Security

- Release tags are now validated as semantic versions, transported to shell steps only through
  environment variables, and required to identify commits reachable from `main`; publication also
  verifies that the remote tag already exists and targets the `release` GitHub Environment so
  repository protection rules can gate it.
- File outputs for scans, explanations, and symbol queries are now staged and atomically replaced.
  Existing output symlinks and symlinked parent directories are rejected, and Unix opens parent
  paths component by component before anchoring writes to the resulting directory handle, so a
  concurrent intermediate or final path swap cannot redirect reports into unrelated user files.
- Documented the GitHub CLI release- and provenance-verification path alongside the convenience
  installer, and removed the unused Vercel installer redirect.

## [0.1.13] - 2026-08-04

### Changed

- Duplication now excludes minified files and recognized JavaScript/CSS build chunks from its
  default corpus while retaining them in inventory and navigation. Use
  `--dup-include-artifacts` or `duplication_include_artifacts = true` to opt those files back in;
  the effective artifact policy is recorded in analysis profiles. The more specific `bundled` hint
  wins inside vendored build-output paths, and baselines created before the policy was recorded must
  be regenerated because their duplication corpus may contain artifacts.
- Human table and Markdown scan reports now distinguish missing configuration from an active
  global configuration and suggest the more specific project layer when appropriate.

## [0.1.12] - 2026-08-04

### Changed

- Duplication tokenization now uses the configured worker count in the scan's shared Rayon pool,
  reports bounded per-file progress, and avoids copying the complete source corpus before
  tokenization. Incremental per-file cache entries are persisted before expensive cross-file work
  so an interrupted duplication run does not discard reusable analysis.

## [0.1.11] - 2026-08-02

### Fixed

- Exclude conventional Rust split test modules named `tests.rs` from production-source
  duplication evidence. Compact production duplicate rankings now also require at least
  `min_dup_lines` contiguous non-test lines, preventing whitespace between adjacent inline tests
  from making a test-only family appear production-relevant.

## [0.1.10] - 2026-08-01

### Added

- Added global `--pretty` formatting for explicitly human-inspected JSON output.

### Changed

- JSON output is compact by default. `--summary` context plans now retain ranked files, evidence,
  budget totals, and outline counts while omitting detailed declaration objects; full JSON keeps
  those outlines. The bundled agent skill now demonstrates task-specific `jq -c` projections so
  callers can discard unneeded report sections before they enter model context.

## [0.1.9] - 2026-08-01

### Added

- Added a versioned, bounded `work_scope` block to ordinary, summary, change-summary, and NDJSON
  reports. It exposes raw repository/diff/focus inventory, seeds, context-budget usage and
  omissions, known dependents/tests, observed graph components, and confidence gaps without
  triggering additional analysis or making agent-routing decisions.
- Added repeatable `--health-exclude <GLOB>` and `health_excludes` configuration for retaining
  files in inventory and navigation while excluding repository-relative paths from complexity,
  markers, duplication, risk, test-presence, and cleanup signals. Health selection is now
  explicitly documented and reported as scope, then format includes, then path excludes.
- Added bounded `diagnostics.unsupported_samples` paths and human-readable examples so unsupported
  file counts identify concrete follow-up work.
- Added explicit `production-source` duplication evidence to the assessment and work-scope
  contracts, including duplicated/analyzed line counts and a completeness bit. Added a compact
  `summary.top_production_duplicates` projection that excludes conventional test-only and direct
  Rust-inline-test-only families.
- Added the risk `algorithm_version` to compact rankings and detailed file explanations so machine
  consumers can identify the formula behind each score.

### Changed

- Risk algorithm `5` replaces hard saturation with continuous half-saturation factors at 1,000
  SLOC, cyclomatic 100, and 20 commits. Large files remain ordered above those anchors, raw-input
  ties are deterministic, and the canonical risk threshold remains `0.7`.
- Compact duplicate rankings now suppress a later family unless it contributes at least
  `min_dup_lines` new contiguous lines in two instances. Human reports and the dashboard prefer
  the production-source projection, while full exact/near groups, coverage, pair findings, and
  canonical findings remain unchanged.
- Context-fit assessment now uses readable source/build tokens while preserving complete
  repository token totals. Filename-based test matching remains visible but no longer changes risk
  scores or cleanup assessment.
- Human-readable tables front-truncate paths to table-specific one-line widths so filenames,
  trailing directories, and line numbers remain visible instead of wrapping.
- The bundled RepoScout skill now documents exact zero-argument behavior, configuration creation
  and precedence, health selection, continuous risk evidence, raw versus production duplication,
  and the requirement to obtain user approval before creating or changing configuration.
- Split the bundled RepoScout skill into a concise core workflow and task-specific scouting,
  context-planning, change-analysis, quality, and diagnostics references. A canonical package,
  deterministic repository-owned mirror, and CI drift/ownership check now keep both discovery
  paths aligned without allowing `skills-lock.json` to overwrite the mirror.
- The skill now runs the selected task command directly instead of spending calls on installation,
  version, or capability preflights. A genuine missing-command failure is reported to the user
  without installing software implicitly.

### Fixed

- Keep pre-1.0 duplicate rankings visible in human renderers and label risk rankings with the
  algorithm version recorded by the report instead of the version compiled into the renderer.
- Treat Rust imports that stay within the current source file as resolved graph facts. Inline test
  modules no longer create false unresolved-import diagnostics or fall back to spurious parent
  module edges, while genuinely missing module paths remain visible.
- Treat explicit non-code JS/TS imports such as stylesheets and images as non-graph resources
  instead of unresolved code dependencies.
- Keep complexity-only cache entries isolated by the effective health scope, format includes, and
  path exclusions.
- Preserve baseline compatibility with older focused reports that omitted irrelevant health
  metadata, while still rejecting comparisons whose new path exclusions change analyzed signals.
- Apply the compiled health policy consistently to both deep-review snapshots and their
  duplication corpus.
- Recognize named `Dockerfile.*` variants such as `Dockerfile.nodejs.dev`.
- Avoid double-counting a branch change and the merge commit that carries it in Git churn.

## [0.1.8] - 2026-07-30

### Added

- Added `--change-summary`, a bounded change-focused report for working-tree, staged, or
  reference-based diffs. It defaults to the lightweight agent profile, reuses context and impact
  analysis, separates observed-scope confidence from repository-wide discovery gaps, recommends
  only evidence-backed validation categories, and supports compact JSON/NDJSON plus table and
  Markdown output under capability-advertised path/detail limits.

### Changed

- Production cleanup assessment now excludes separate test files and direct Rust `#[cfg(test)]`
  regions from its duplication signal while retaining them in raw duplication metrics. Rust
  `tests/cli.rs` integration suites also match the package `src/main.rs` entrypoint in test
  presence, focused context, change summaries, and file explanations.
- Graph diagnostics now retain source-path attribution for parser, unresolved-import, unreadable,
  and resolver-configuration gaps so change reports can distinguish relevant evidence gaps from
  distant potential blind spots.
- Updated the bundled RepoScout agent skill to prefer the concise change-report workflow while
  retaining the detailed context/impact command as a compatibility fallback. Existing skill
  installations can be refreshed with `npx skills update reposcout`.

## [0.1.7] - 2026-07-28

### Changed

- Release artifacts and built-in updates now support Apple Silicon macOS and x86-64 GNU/Linux;
  Intel macOS release builds have been retired.
- Installation instructions, the retained landing-page source, and unmanaged-update guidance now
  download the installer directly from GitHub Releases after retiring the hosted landing page.

## [0.1.6] - 2026-07-28

### Fixed

- Fixed `reposcout update` failing on cargo-dist archives whose 64 MiB XZ dictionary exceeded the
  updater's exact 64 MiB decoder-memory limit. Release archives are now recompressed with a
  smaller dictionary and verified against the legacy limit, while the updater retains a bounded
  96 MiB allowance for existing archives.

## [0.1.5] - 2026-07-28

### Security

- Removed the repository-local analysis-cache fallback. When the OS provides no application
  cache directory, caching is disabled instead of writing `<repo>/.reposcout/cache.json`.
  Cache load/save paths reject symlinks, bound file size, and use atomic owner-only writes.
- Graph, context, and impact construction use a shared `ReadBudget` (with `O_NOFOLLOW` on Unix).
  Invalid UTF-8 reads still charge the budget. Scans capture both source facts and resolver
  config contents; the daemon rebuilds `/api/graph` only from those revision-scoped inputs.
- Git churn honors the scan deadline, enforces delta/output/path/cache limits, includes those
  limits in cache identity (`CACHE_VERSION` 2), loads views under the configured cache-byte
  bound, and uses a watchdog to SIGKILL a stuck native `git diff-tree` child.
- Safe profile no longer loads repository-owned ignore files. Snapshot/explain ignore loading
  uses the bounded symlink-safe reader. Discovery still uses the `ignore` crate for hierarchical
  rules when repository ignores are enabled (full profile only).
- The daemon binds before writing a port-scoped owner-only token file (`daemon-<port>.token`),
  draws entropy from the OS CSPRNG (`getrandom`), refuses non-loopback plain HTTP unless
  `--allow-insecure-remote` is set, and refuses unauthenticated non-loopback. Query-string
  tokens authenticate only loopback `/api/events` (SSE). The Vite proxy injects the token from
  that file server-side (no `VITE_*` browser exposure), including Windows `%LOCALAPPDATA%`.
  Windows token replacement removes a stale regular file before rename; Unix cache writes create
  temp files with mode `0600` and fail closed on permission errors. The dashboard migrates
  valid 64-character hexadecimal `?token=` values into a fragment/`sessionStorage` via
  `history.replaceState`; unrelated fragments cannot replace the token. The Vite proxy rejects
  symlinked, non-regular, oversized, and malformed token files.
- Safe-profile churn skips the unbounded libgit2 fallback and rename-similarity path when native
  Git fails or renames need resolution, applies path/per-commit/total delta limits once to the
  final event, and re-checks path limits on cache hits. History fingerprint reads of
  `.git/shallow` and `.git/info/grafts` are size-bounded; oversized metadata disables the churn
  cache for that run.

### Changed

- Safe profile documents `repository-ignores=disabled` instead of requiring gitignore loading.
- Added resource settings for churn delta/output budgets and ignore-file size/line limits.
- Added daemon `--allow-insecure-remote` for explicit non-loopback plain-HTTP operation.

## [0.1.4] - 2026-07-27

### Fixed

- Statically linked liblzma so the released macOS and Linux binaries do not require a separate
  Homebrew or system xz installation. Release builds now reject non-portable macOS dependencies
  and dynamic Linux liblzma linkage.

## [0.1.3] - 2026-07-27

### Fixed

- Corrected the release pipeline so the configured `reposcout.cdx.xml` CycloneDX SBOM is generated
  and published; release packaging now fails if the expected file is missing.

## [0.1.2] - 2026-07-27

### Added

- Added structured bug and feature issue forms plus a concise pull-request template for public
  contributions.
- Added explicit worktree-file, aggregate-byte, file-count, Git-blob, and cooperative scan-time
  limits. Safe scans enforce conservative non-overridable values; every profile is clamped to
  absolute resource, worker, history, context, and duplication-input ceilings; configuration files
  are size-bounded; and JSON, table, and Markdown diagnostics disclose oversized files, omitted
  bytes/files, expired deadlines, and truncated results. Baselines without matching resource
  metadata must be regenerated.
- Added a daemon `safe` profile and `--no-project-config` trust control, non-loopback refusal unless
  `--unsafe-no-auth` is explicit, loopback Host/Origin validation, CSRF-resistant rescans, a rescan
  cooldown, and a concurrent SSE-client cap.
- Added scheduled RustSec dependency audits, auditable dependency metadata, CycloneDX release
  SBOMs, and GitHub build-provenance attestations for release artifacts.

### Changed

- Updated the release checkout action, Rust dependencies, and frontend runtime and tooling,
  including `sha2` 0.11, React 19.2.8, `lucide-react` 1.27, Node.js types 26, TypeScript 7, and
  `jest-dom` 7. The landing page now owns its GitHub mark instead of relying on Lucide's removed
  brand icon export.

### Fixed

- Installed the pinned auditable-metadata and CycloneDX tools on release builders so the enabled
  release hardening steps can run successfully.

### Security

- Restricted the release workflow to read-only permissions by default and granted write,
  attestation, and OIDC permissions only to tag publishing. Release and ordinary CI actions are
  pinned to full commit SHAs, release-build jobs no longer receive GitHub tokens, cargo-dist is
  installed without a downloaded shell pipeline, and PR checks now rerun for synchronized and
  reopened pull requests.
- Replaced the shell-based self-update path with direct platform-archive installation through an
  embedded rustls client. Updates require a stable immutable GitHub Release, an exact release-asset
  URL, a bounded archive, and successful SHA-256 verification against GitHub's asset digest; binary
  and owner-only receipt replacement use same-directory staging and rollback.
- Hardened the generated bootstrap installer to fail closed with `sha256sum`, `shasum`, or
  `openssl`, and to store installer receipts with owner-only permissions.
- Dependabot now reports grouped major dependency updates instead of ignoring them globally.
- Updated `crossbeam-epoch` to 0.9.20 to resolve RUSTSEC-2026-0204.
- Closed follow-up review gaps by rejecting daemon requests without a valid Host or URI authority,
  exposing when an omitted-file diagnostic is only a known lower bound, and limiting actual
  decompressed archive bytes in addition to declared Tar entry sizes.

## [0.1.1] - 2026-07-26

### Fixed

- Updated the web dashboard's `react-router` dependency from 8.2.0 to 8.3.0, incorporating
  upstream routing fixes and dependency hardening.

### Changed

- Reworked the repository documentation around a concise, badge-backed project README and a
  navigable `docs/` reference for installation, CLI usage, agent workflows, metrics,
  configuration, machine formats, the live dashboard, development, contributing, and security.

## [0.1.0] - 2026-07-26

### Fixed

- Prevented pathological Type-2 duplication runs from turning repetitive format pools into
  multi-day, multi-gigabyte candidate searches. Covered diagonal ranges now use merged interval
  lookup instead of scanning every earlier region; candidate buckets are scheduled rare-first
  under deterministic per-pool seed-pair and compact-match bounds; and overlap suppression has
  its own comparison bound. Ordinary repositories below the limits retain complete results. A
  bounded run is never presented as complete: JSON/human reports and live debug events identify
  partial Type-2 analysis, the limit reached, and the omitted seed pairs or matches. Capability
  discovery advertises the installed bounds.

### Added

- Added a GitHub Releases distribution pipeline for checksum-verified macOS and Linux archives, a
  stable landing-page install URL, and `reposcout update` for installer-managed copies. The
  built-in updater follows only the latest stable GitHub release, preserves the recorded install
  location, and refuses source builds or stale/mismatched installer receipts.

- The web dashboard's Files table and the CLI's human file rankings now show file-total and
  per-callable average cyclomatic complexity side by side. Files without callable-level data
  distinguish the unavailable average from a measured zero; dashboard columns remain sortable.

- Made the zero-configuration `reposcout .` health view source-first. Complete repository
  inventory, token/context size, and line facts still include every recognized format, while
  marker and duplication analysis now defaults to programming/build source and excludes HTML,
  CSS/SCSS, JSON, YAML, TOML, Markdown, XML, and text noise. Repeatable
  `--health-include <FORMAT>` / `health_includes` opt in selected formats;
  `--health-scope all` / `health_scope = "all"` restores an explicit all-content corpus.
  Duplication line percentages now use eligible analyzed lines, profiles and caches record the
  policy, capabilities advertise it, and human reports collapse non-source inventory while
  ranking source files. Baselines without compatible health-policy metadata must be regenerated.

- Added opt-in `--debug-log <FILE>` diagnostics for slow, stalled, or crashing runs. The global
  flag writes schema-versioned NDJSON with the invocation, effective runtime configuration,
  discovery totals, top-level and detailed scan stages, per-file start/end timings across worker
  threads, rendering/output timings, runtime errors, and Rust panic locations/backtraces. A
  two-second heartbeat keeps quiet logs growing with last-event and resident-memory context;
  Type-2 duplication reports rate-limited indexing, candidate, verification, sorting, suppression,
  and materialization counters with throughput. Every record is flushed immediately; the fresh log
  path is excluded exactly from scans and daemon watch feedback, and RepoScout refuses to overwrite
  an existing file.

- Added `reposcout cache clear [PATH]` as an idempotent recovery/debugging escape hatch. It resolves
  repository subpaths to the canonical scan root and clears both per-file analysis facts and the
  separate Git-history cache. The explicit `--all` scope removes every OS-managed RepoScout cache,
  and capability discovery advertises the maintenance command.

- Added an agent-efficient CLI contract. `--profile agent` skips whole-corpus duplication and
  churn by default; `--profile safe` also ignores repository configuration and enforces explicit
  worker/history/context/duplication and discovery-policy guardrails; and `--no-project-config` exposes that trust
  boundary independently. `reposcout capabilities -f json` advertises the installed command,
  format, profile, bound, and language surface without scanning. `reposcout locate SYMBOL [PATH]`
  performs bounded case-insensitive ranked or case-sensitive exact declaration lookup across every
  first-class language with kind/language filters and JSON/NDJSON output. `--error-format json`
  makes both usage and runtime failures machine-readable. Scan and query reports now expose
  profile/config provenance, cache hit/miss/lazy-enrichment telemetry, reusable graph-fact
  coverage, and coarse stage timings.

- The public landing page now adds reduced-motion-aware parallax depth without shifting content
  through neighboring sections: the hero retains vertical dimensional movement, in-flow elements
  in selected showcases use bounded horizontal drift, signal-card visuals stay inside their cards,
  and the final orbit grows with scroll progress. Native CSS view timelines drive direct transform
  layers where supported; an animation-frame-coalesced passive scroll fallback covers older
  browsers without changing layout.

- The public landing page now introduces the mixed-language architecture graph as a first-class
  product surface. An interactive PHP, TypeScript, and Go neighborhood previews native package
  scopes, prominent type reach, direct relationship inspection, and the same bounded graph query
  through CLI JSON, DOT, or Mermaid output. The language overview now includes first-class PHP
  and the expanded graph formats.

- The web graph workspace is easier to scan, understand, and navigate. Hovering a node now
  traces its resolved relationships without changing the selection; zooming out swaps node
  cards to large glanceable name labels so wide views read like a map; and an in-canvas legend
  explains the visible languages, edge semantics, boundary styling, and size tiers for the
  current view. Scrolling pans the canvas (pinch or Ctrl/Cmd+scroll zooms), the expanded
  workspace gets a larger minimap, and nodes signal clickability on hover. The top metric strip
  adds hub-file and unresolved-import/parse-error counts alongside sharper cycle and orphan
  details, the details sidebar is wider, scope inspection gains line/comment, test-file, churn,
  and marker rollups, and file inspection gains line/comment and nesting facts.

- The web graph now routes its own navigation state instead of stopping at the top-level `/graph`
  tab. Architecture scopes use `/graph/scope/...`; focused files use `/graph/file/...`; and
  non-default type/full presentation, dependency direction, and hop depth are encoded as canonical
  query parameters. Direct refreshes and bookmarks restore the same graph level and controls,
  double-click navigation and breadcrumbs participate in browser history, and stale or malformed
  graph locations recover safely. Single-click highlights remain transient and do not flood
  history with inspection-only state.

- Double-clicking a file with resolved type relationships now opens a semantic type-structure
  neighborhood instead of mixing inheritance into a noisy multi-hop import graph. The selected
  type stays large and central; explicit extenders, implementors, embedded types, bases, and
  contracts occupy labeled React Flow parent groups on the appropriate side; and direct import
  context remains available in quieter, bounded groups with honest visible/total counts. This
  projection consumes the same syntax-proven symbol topology for every first-class language and
  mixed-language repository. A Full neighborhood action restores direction/depth traversal at any
  time, while files without explicit type relationships retain the normal neighborhood behavior.

- The web graph's architecture view now collapses redundant single-child project/area/package
  chains into selectable React Flow parent groups and shows their useful child scopes and files
  immediately. Groups participate in selection without becoming extra drill-down screens, while
  double-click still opens a child neighborhood. Explicit `extends`, `implements`, and embedding
  relationships are now collected conservatively across PHP, JavaScript/TypeScript, Python, Rust,
  and Go, kept separate from import edges, and surfaced in web traversal and the relationship
  inspector. Base classes, contracts, traits, and interfaces with broad direct reach render at a
  visibly larger measured size; ambiguous type names remain unresolved instead of creating
  invented links. Focused neighborhoods retain path-based groups, stable cross-group layout, and
  the browser's 100-node bound including containers.

- Added bookmarkable web dashboard routes for Overview, Risk, Complexity, Duplication, Files,
  Findings, and Graph. Tab changes now participate in browser history, direct routes restore the
  selected metric on refresh, page titles identify the active view, unknown routes recover to the
  overview, and Graph remains lazy/on-demand when opened directly at `/graph`.

- Replaced every non-Graph dashboard table with reusable Shadcn/TanStack data grids. Language,
  risk, complexity, duplication, file, and finding views now provide global search, sortable
  headers, column visibility, page-size controls, and bounded client-side pagination. Files and
  findings no longer discard everything after the first 100 records; their complete report arrays
  remain queryable while only the current page is rendered.

- Dependency graphs now cover every first-class language, including mixed-language repositories.
  Rust topology resolves external `mod` declarations, `#[path]` modules, `crate` / `self` /
  `super` uses, and local Cargo library names. Go topology resolves module-local package imports
  from `go.mod` plus relative package imports to a deterministic package representative. New
  `rust-*` and `go-*` edge provenance, contributing `Cargo.toml` / `go.mod` files, config
  diagnostics, context neighborhoods, explain output, impact analysis, and DOT/Mermaid exports all
  share the same bounded topology.

- PHP is now a first-class tree-sitter language across scanning and topology. PHP files receive
  syntax-aware line/marker metrics, per-function and closure complexity, symbol/public-API
  outlines, namespace-root imports, structured exact/Type-2 duplication tokens, common extension
  detection, and PHPUnit `*Test.php` matching. Graph, context, explain, impact, DOT/Mermaid, and the
  web explorer now resolve PHP namespace imports through Composer `autoload` / `autoload-dev`
  PSR-4 and PSR-0 maps, conventional source roots, and static include/require paths with resolver
  provenance and config diagnostics.

- Context plans now include compact, body-free symbol outlines for selected Rust, Python,
  JavaScript, TypeScript/TSX, Go, and PHP files. Export/public and representative declarations carry
  signatures plus selection reasons; per-file and total payload bounds, omission counts, serialized
  outline bytes, and incremental planning time keep the structural map measurable and controlled.

- Diff-scoped context plans are now change-aware. With `--since`, `--staged`, or `--working`,
  changed paths automatically seed a separate full-tree planning universe while ordinary report
  metrics remain diff-scoped. Plans rank changed files, direct dependencies, matching tests,
  direct/transitive dependents, and nearby risk under the existing hard budgets; structured
  evidence distinguishes precise direct syntax/config confidence from heuristic/transitive confidence.
  Deleted paths remain usable as virtual seeds, full-tree planning coverage has its own
  diagnostics, and the topology is shared with `--impact` while coexisting with `--review`.

- Graph resolution now understands deterministic local `package.json` `exports`, `imports`,
  package entrypoints and subpaths, including JavaScript-runtime-extension substitution to
  TypeScript sources. Python graphs now resolve unambiguous repository-absolute imports and
  conventional `src/` roots. Every new edge retains resolver provenance, ambiguous workspace
  package names remain unresolved with diagnostics, and zero-index heuristic scanning remains the
  default.

- Added an on-demand repository graph explorer to the live web dashboard. Opening the Graph tab
  requests a revision-keyed daemon analysis without adding graph work to normal watched scans,
  then provides search, dependency/blast-radius/bidirectional neighborhoods, hop controls,
  resolver provenance, node details, cycles, orphans, diagnostics, pan/zoom, and a minimap. The
  browser renders at most 100 graph nodes at once and the daemon reuses the graph until the scan
  revision changes.

- Added a queryable repository graph for agents and humans. Full JSON and NDJSON now expose
  deterministic per-file adjacency plus a stable internal edge list with resolver provenance.
  Repeatable `--graph-focus`, `--graph-depth`, and `--graph-direction` options return bounded
  dependency, dependent, or bidirectional neighborhoods, including unmatched-focus diagnostics.
  `-f dot` / `.dot` and `-f mermaid` / `.mmd` export the selected graph without requiring an
  external renderer.

- Added `tsconfig.json` / `jsconfig.json` `baseUrl` and `paths` resolution for JavaScript and
  TypeScript graphs, including JSON-with-comments, trailing commas, local project `references`,
  and relative `extends` files with cycle protection. Reports identify the resolver used by each
  edge, list contributing config files, count invalid resolver configs, and lower change-impact
  confidence when graph configuration cannot be trusted.

- Added an opt-in, deterministic agent context plan (`--context`, `--context-budget`,
  `--context-max-files`, and repeatable `--focus`) that converts existing scan facts into a
  hard-budgeted reading list. It prioritizes focus paths, supported direct dependencies and
  dependents, same-directory siblings, matching tests, repository instructions, entry points,
  risk, churn, and complexity;
  JSON/NDJSON and human reports include exact token usage, selection reasons, graph diagnostics,
  and bounded omission explanations. Summary JSON deliberately retains a requested plan.

- Added layered configuration with precedence `CLI > nearest project > global > defaults`.
  Project files override only explicitly defined global fields, nested context settings merge
  independently, and committed team configuration can coexist with personal defaults in the OS
  config directory. `reposcout config [PATH]` reports both source paths, loaded keys, precedence,
  and effective settings in table or JSON form; `REPOSCOUT_GLOBAL_CONFIG` supports hermetic
  automation.

- Added a bespoke, responsive RepoScout landing page on the existing React 19 / TypeScript 6 /
  Vite 8 / Tailwind CSS 4 stack. The page uses the supplied transparent artwork as its hero,
  explains the agent-first scouting workflow with representative structured output, and presents
  context fit, risk, duplication, change impact, install, and open-source entry points without
  introducing Shadcn or a second component system.

- Added the supplied RepoScout brand image to the web dashboard header and project README,
  retaining the high-resolution source asset shared by the landing-page hero.

- Added a dedicated web dashboard Duplication tab with exact/Type-2 totals, block size,
  similarity, copy counts, removable lines, locations, and explicit empty/not-run states.

- Added `reposcout daemon`, a localhost HTTP/SSE service with default all-analyzer `full` and opt-in
  fast `lite` analyzer profiles that watches a scan target, coalesces filesystem changes, preserves
  the last successful report during long scans, and supports manual rescans. Added a pnpm frontend
  workspace with a public landing package and a live React 19 /
  TypeScript 6 / Vite 8 dashboard using the unmodified Shadcn neutral component preset, system-aware
  light/dark themes, bounded large-repository tables, and Vitest coverage.

- Added graph and impact `parse_errors` diagnostics. JavaScript, TypeScript, Python, and PHP imports are
  extracted from tree-sitter syntax trees, including re-exports, side-effect imports, dynamic
  imports, bare `require` calls, and Python relative forms, without treating comments, strings,
  or member calls as topology.

- Added changed-line review with `--review` (current findings on changed lines) and
  `--review=deep` (Git base/current snapshot comparison with `new`, `resolved`, `worsened`,
  and `improved` states). It supports `--since`, `--staged`, and `--working`, preserves
  finding identities across detected renames, reads staged content from the index, reports
  through every scan renderer, and can gate CI with `--fail-on-review`.

- Added a complete, versioned canonical finding catalog for complexity violations, precise
  marker occurrences, content-identified duplicate families, and high-risk files. Compact
  `--baseline-ready` JSON retains this catalog while omitting heavy detail arrays, enabling
  finding-level baseline comparison without multi-megabyte artifacts.

- Added `reposcout explain FILE`, which uses a full surrounding-repository scan to explain
  the file's discovery/ignore status, metrics, risk factors, matching tests, direct
  dependencies/dependents, and every related canonical finding. Table, JSON, Markdown, and
  NDJSON outputs are supported.

- Added an ESLint-style per-function cyclomatic complexity rule. Functions and methods
  above `--max-complexity` / `max_complexity` (default `20`) are now counted and exposed
  as precise top-N `complexity_violations` findings in JSON, table, and Markdown; SARIF
  emits every violation for lint/code-scanning workflows.
  Rust closures, Python lambdas, Go function literals, PHP closures/arrows, and existing
  JavaScript anonymous callables are measured as independent scopes with binding-aware names.

- Added this changelog and repository guidance requiring notable changes to be recorded
  newest first as part of the same commit.

### Changed

- Context assessment is now evidence-qualified: reports distinguish a known token fit from an
  unavailable token signal and identify disabled complexity/duplication/churn inputs instead of
  turning their synthetic zeros into confident recommendations. Focus paths resolve against both
  the repository and a nested scan target, with ambiguity and unmatched paths reported explicitly;
  an oversized explicit focus can retain a bounded body-free declaration outline without charging
  its source against the token budget.

- The web graph is now a hierarchical repository explorer. Its architecture view groups mixed
  repositories into deterministic directory/package scopes with breadcrumbs, drill-down, weighted
  aggregate connections, and smooth Bézier routing; file neighborhoods remain bounded to 100
  nodes. Scope, file, and connection inspectors expose factual language mix, topology coverage,
  metrics, risk, churn, symbols, callable complexity, markers, findings, dependencies/dependents,
  cycles, and resolver provenance. Search covers every scanned file, including recognized files
  outside the dependency topology. A single node click selects it and highlights only immediate
  connections; a double-click opens its nested scope or bounded file neighborhood. The explorer
  keeps dense flat-file views readable with left-to-right layout, a legible minimum initial zoom,
  subdued idle edges, selection-driven arrows/labels, and an immediately populated high-contrast
  minimap. It stays local and deterministic without AI, project-tour, or source-opening actions.

- The web dashboard now keeps Graph as its rightmost tab and gives the explorer a larger canvas
  plus an in-app expanded workspace with Escape-to-restore. Curved, selectable import edges
  highlight the active neighborhood and expose resolver provenance, while the inspector now
  combines architecture roles, dependency impact, cycles, scan metrics, churn, risk, markers,
  and canonical findings for files, with dedicated source/target context for connections.

- Rust integration tests are now safe to run with bare `cargo test`: repository Cargo
  configuration serializes the harness, test CLI scans use a hermetic two-worker profile, and the
  former full-repository self-scans use bounded synthetic fixtures instead.

- Git churn now batches cold and unseen non-root commits through one NUL-delimited native
  `git diff-tree` stream, with transparent all-libgit2 fallback. It performs libgit2 rename
  similarity checks only where a tracked path could actually be a rename target, walks children
  before parents when timestamps tie or skew, and persists immutable commit events plus exact
  result views in the OS cache. Repeated scans at an unchanged `HEAD` avoid history traversal
  entirely, while advanced or rewritten histories reuse every still-reachable cached commit,
  analyze unseen commits, and resolve newly relevant rename candidates on demand. `--no-cache`
  disables both the per-file and Git-history caches.

- Replaced the landing page's temporary radar badges with the dedicated RepoScout fox icon,
  including a transparent project asset used consistently in navigation, the footer, the final
  call to action, and the favicon.

- Line and comment metrics now use tree-sitter comment ranges for first-class languages,
  preventing comment delimiters inside strings from corrupting SLOC. The quote-aware generic
  fallback is explicitly exposed through per-file and summary approximation fields.

- Maintainability Index now follows Microsoft's normalized `0..100` formula and interpretation
  bands. Cyclomatic complexity now aggregates independent file scopes, counts Python
  comprehension/guard clauses and modern JavaScript/TypeScript short-circuit paths, and
  cognitive complexity counts direct self-recursion. Type-2 duplication `similarity` is now
  documented as its weighted structured-token score rather than original-text similarity.
  The risk finding-profile version advances because corrected SLOC/complexity inputs can
  change composite risk scores.

- Marker findings for Rust, Python, JavaScript, TypeScript/TSX, Go, and PHP now come only from
  syntax-tree comment nodes, avoiding false positives from identifiers, strings, docstrings,
  templates, and TSX text. Health assessment duplication now considers non-test code only and
  triggers above 15%, while raw duplication metrics remain whole-scan. The test-presence signal
  and risk reasons now explicitly describe filename/inline-test matching rather than coverage,
  with a reduced 1.10 risk multiplier when no match is found; legacy `untested_*` JSON names are
  preserved for compatibility.

- Diff-scoped baseline profiles now record the resolved Git base tree, so ref aliases to the
  same tree compare cleanly while stale or different base trees are rejected. Baseline artifacts
  inside the target are automatically excluded from the comparison scan.

- JSON, NDJSON, and SARIF rendering now returns explicit errors instead of partial output,
  rejects non-UTF-8 report paths, sanitizes repository text in human formats, and percent-encodes
  SARIF artifact URIs. NDJSON summary records now include report identity/profile metadata and
  duplicate records keep `kind: "finding"` while exposing their type as `finding_kind`.

- CLI `--exclude` patterns now extend configuration-file excludes, `--fail-on-regression`
  requires `--baseline`, and bare `--by-dir` no longer consumes the following scan path.

- Rust inline-test detection now uses AST attributes rather than substring matching. Git churn
  follows detected renames, and scoped cache saves preserve entries outside the current subpath
  or diff while complete root scans still prune stale entries.

- Baselines with compatible finding catalogs now report new/resolved/worsened/improved
  findings in addition to aggregate metric deltas. New and worsened findings participate in
  `--fail-on-regression`; older aggregate-only baselines remain usable with an explicit
  unavailable reason for finding comparison.

- SARIF review output now carries deep-review states as SARIF baseline states, while NDJSON
  streams review metadata and one record per review finding. Human reports show the same
  counts and states.

- Baselines now record the effective analyzer/diff/duplication profile, reject incompatible
  comparisons, and include only metrics produced by the active analyzers. Legacy baselines remain
  accepted for default full scans, and compact `--summary` JSON can now be used as a baseline.

- Risk scores now use stable saturation anchors (1,000 SLOC, cyclomatic 100, and 20 commits), so
  tiny subpath/diff scans are no longer labeled large or complex merely for being the largest file
  in scope. Test-presence matching is path/package-aware to avoid cross-package filename collisions.

- Per-file imports now follow the root-dependency contract: Python dotted imports and JavaScript
  package subpaths collapse to their dependency root, while relative/local imports are omitted.

- Complexity presentation is now function-first: human reports lead with the per-function
  rule, analyzed/violation counts, and actionable symbols, while preserving file-level
  aggregates, risk rankings, and Maintainability Index. SARIF warns only on actual
  threshold violations rather than emitting arbitrary top-N functions as notes.

- Interactive scans now continue from the file progress bar into elapsed-time stage
  feedback for git history, tokenization, exact and Type-2 duplication, cache writes,
  aggregation, directory rollups, baselines, dependency graphs, and change impact.

### Fixed

- Compact JSON/NDJSON output no longer erases explicitly requested graph, directory, impact, or
  context query results when `--summary` is used.

- Fixed `reposcout explain` on macOS paths beneath the system `/var` symlink. Explain now
  canonicalizes the Git-root prefix while preserving repository-internal symlinks, preventing a
  harmless system alias from anchoring discovery at `/` and triggering a runaway filesystem scan.

- Fixed landing-page placement across responsive breakpoints: the fox mark now centers by its
  visible alpha bounds, change-impact connectors terminate at their nodes, the mobile duplication
  ring no longer overlaps a statistic, and hero artwork/chips no longer collide with copy or clip
  on common phone, tablet, and laptop widths.

- Fixed duplicate React keys when multiple dashboard finding rows share a canonical fingerprint.

- Replaced the locale-dependent duplicate total on the web dashboard's Tokens card with
  context-budget usage.

- Fixed `Ctrl+C` shutdown hanging while a dashboard SSE connection remained open.

- Removed the web dashboard's tab-height horizontal scrollbar by using the Shadcn tabs list
  directly with a responsive mobile grid.

- Fixed deep review for unborn repositories, rename/deletion line intersections, ignored-parent
  snapshot semantics, and staged/worktree snapshot consistency. Fixed change impact for deleted
  targets whose parent directories no longer exist, and prevented `explain` from following a
  symlink outside repository discovery policy. Explain now locates the repository before checking
  target symlinks, so platform-level ancestors such as macOS `/var` cannot expand a scan to the
  filesystem root.

- Fixed mixed code/block-comment SLOC, Rust/Python catch-all complexity, JavaScript/TypeScript
  re-export imports, grouped Go type symbol counts, strict trailing-newline duplicate coverage,
  and signed decimal/hex exponent tokenization.

- Output files inside the scan target are excluded by exact path, preventing saved JSON/Markdown
  reports from feeding back into later file, token, and duplication metrics. A single-file target
  can no longer be overwritten by using that same path as `--output`.

- CI gates now reject metrics whose analyzer is disabled, `--only` is rejected alongside analyzer
  subcommands instead of being ignored, and early-closing stdout pipelines exit cleanly without a
  broken-pipe error.

- Python dependency/impact analysis now resolves `from . import sibling` forms, including multiple
  and aliased sibling imports.

### Performance

- Declaration outlines no longer change the per-file cache profile when context is toggled.
  Graph-consuming scans cache per-file import, parse, and explicit type-relation source facts and
  reuse them across graph, context, impact, and explain without reopening/reparsing every source.
  Enrichment remains on demand, so ordinary scans and daemon watch refreshes still avoid graph
  extraction.

- Daemon scans are single-flight and run off the async HTTP runtime. Event bursts and repeated
  rescan requests collapse to one pending scan, keeping the API responsive even when duplication
  or Git churn takes substantial time.

- Duplication detection now rejects ineligible format pools before indexing, computes rolling
  powers in logarithmic time, and stores merged line/token intervals instead of expanding every
  covered position. Very large thresholds and coverage ranges therefore remain bounded.

- Type-2 duplication detection now uses rolling rename-invariant fingerprints, borrowed
  identifier mappings, deterministic fast hash maps, and compact token-range overlap
  suppression before report construction. On an uncached 346-file `libc` corpus, this
  reduced runtime from more than 74 seconds to about 6 seconds without lowering the
  candidate budget or similarity threshold.
