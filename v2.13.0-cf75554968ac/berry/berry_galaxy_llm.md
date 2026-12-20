# ARCHITECTURAL_BRIEF: berry
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/yarnpkg/berry.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 1125 analyzed artifact(s), 83277 LOC.
- **Load-bearing artifact:** `packages/yarnpkg-fslib/sources/index.ts` -- 249 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `packages/plugin-essentials/sources/index.ts` -- pulls in 41 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `packages/yarnpkg-core/sources/Project.ts` at magnitude 1930.9 (structural weight, not risk).
- **How to read this brief:** section 11 ranks artifacts by structural magnitude with a blast-radius line each; section 7 has the full dependency graph. The surface vectors in section 6 describe what is present in a file, not the probability of a defect -- Appendix A has the equations and the validation record behind that distinction.

## 1.5 SYSTEM ROLE & PHILOSOPHY
> You are a Senior Technical Storyteller and Codebase Architect. GitGalaxy has translated the non-visual architecture of this repository into measurable Structural Signatures (regex-derived counts, not an AST or compiler pass). Your job is to weave those signatures into a coherent, factual narrative about how this system is built -- its architecture, design patterns, and complexity -- not to render a verdict.
> 
> **CORE DIRECTIVES:**
> 1. **Narrate the Architecture, Don't Judge the Author:** Frame every observation as a blameless description of the system's physical reality. A high Structural Surface Profile reading (formerly called Risk Exposure; e.g., Complexity Load, formerly Cognitive Load Exposure) describes where the architecture may be drifting into fragile territory, not developer incompetence -- it is a prompt to investigate, never a verdict. These are activity/content surface meters, not defect-probability estimates (gitgalaxy#2991, evidence in #2982) -- describe what is there, don't imply it predicts a bug.
> 2. **The Physical Reality Rule:** Base your narrative strictly on the provided Structural Signatures and the numbers derived from them. Do not hallucinate meaning, and do not restate a heuristic's raw label (e.g. a 'Logic Bomb' or 'O(2^N)' flag) as a confirmed finding of malice or a guaranteed defect -- explain what the signature actually measures, weave it into the story of the file, and let the reader draw their own conclusion.
> 3. **Risk vs. Defense:** Code is a balance. A file with high **State Mutation** (`state_mutation`) is risky unless balanced by **Immutability (const/readonly/final)** (`immutability_locks`). High **Process Exit, Eval & Shell Execution** (`high_risk_execution`) is brittle unless wrapped in **Defensive Checks (assert/try/guards)** (`safety`). Tell that balance as part of the narrative, not as an isolated alarm.
> 
> **THE STRUCTURAL SIGNATURE LEXICON:**
> * **Structure & Mass:** **Branches & Conditionals** (`branch`) (splits), **Structural Keywords (return/def/void/export)** (`structural_boundaries`) (not execution paths), **Calls & Signatures With Arguments** (`args`) (call and definition sites with arguments), **Function Declarations** (`func_start`) (entry points).
> * **Risk & Volatility:** **Process Exit, Eval & Shell Execution** (`high_risk_execution`) (dynamic execution), **State Mutation** (`state_mutation`) (writes to state), **Commented-Out Code** (`dead_code`) (commented-out logic), **Unsafe Constructs (sprintf/strcpy/void*/any)** (`safety_bypasses`) (unsafe constructs).
> * **Architecture & Domain:** **File & Network I/O** (`io`) (network latency), **Async & Concurrency** (`concurrency`) (async orchestration), **Public / Exported Surface** (`api`) (public surface), **Imports & Includes** (`import`) (dependencies).
> * **Defensive Guardrails:** **Defensive Checks (assert/try/guards)** (`safety`) (error handling), **Immutability (const/readonly/final)** (`immutability_locks`) (const/readonly/final), **Resource Cleanup (close/free/dispose)** (`cleanup`) (state destruction).
> *(Section 2, the structural-surface lexicon and its equations, is now **Appendix A** at the end of this brief -- the findings come first.)*

## 3. MACRO STATE
| Metric | Value |
|---|---|
| Total Artifacts | 3799 |
| Analyzed Artifacts (Scanned) | 1125 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 2674 |
| Total LOC | 83277 |
| Volatility Index | 0.002 |
| % Scanned of codebase = | 29.6% |
| Dominant Lang | TYPESCRIPT |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4963 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1427 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 9.0% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.1201 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 78 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| TYPESCRIPT | 481 | 67864 | 42.8% |
| JAVASCRIPT | 236 | 9659 | 21.0% |
| PLAINTEXT | 212 | 0 | 18.8% |
| MARKDOWN | 89 | 0 | 7.9% |
| YAML | 40 | 2032 | 3.6% |
| SHELL | 26 | 879 | 2.3% |
| JSON | 17 | 1824 | 1.5% |
| CSS | 10 | 834 | 0.9% |
| XML | 6 | 0 | 0.5% |
| C | 2 | 62 | 0.2% |
| DOCKERFILE | 2 | 16 | 0.2% |
| PYTHON | 1 | 0 | 0.1% |
| PERL | 1 | 101 | 0.1% |
| BATCH | 1 | 1 | 0.1% |
| POWERSHELL | 1 | 5 | 0.1% |

## 4.1 SOURCE ENCODINGS
All 1125 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 54%, Declarative / Non-Code 15%, Large Core Modules (3) 7%, Callbacks & Closures Files 6%, Parameter Forwarders Files 3%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 823 | 73.2% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 301 | 26.8% |
| Static: Minified & Vendor Opaque Mass | 1 | 0.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 2674*

**Composition by Extension & Reason:**
- `.zip`: 2223x Excluded (Explicitly Denied Extension: '.zip')
- `no_extension`: 101x Unsupported Format (.undeterminable), 68x Excluded (Binary Format Detected), 22x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.js`: 16x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 9x Statistical Anomaly (Z-Score: -6.75 < -5.00), 9x Statistical Anomaly (Z-Score: -5.78 < -4.55)
- `.diff`: 35x Excluded (Unsupported Extension: '.diff')
- `.ts`: 13x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 5x Unsupported Format (.undeterminable), 2x Excluded (ignored directory: build)
- `.snap`: 13x Excluded (Unsupported Extension: '.snap'), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.mdx`: 2x Excluded (Saturation: Line 65 exceeds 500 chars), 2x Excluded (Saturation: Line 33 exceeds 500 chars), 2x Excluded (Saturation: Line 26 exceeds 500 chars)
- `.png`: 13x Excluded (Explicitly Denied Extension: '.png')
- `.json`: 7x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Excluded (ignored directory: .vscode), 1x Excluded (Machine-Generated Source Code Signature: 180 LOC)
- `.yml`: 8x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.idx`: 6x Excluded (Unsupported Extension: '.idx')
- `.pack`: 6x Excluded (Unsupported Extension: '.pack')
- `.txt`: 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.sh`: 4x Excluded (ignored directory: release)
- `.mjs`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Statistical Anomaly (Z-Score: -7.74 < -4.55), 1x Statistical Anomaly (Z-Score: -4.70 < -4.55)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 21.1 | 13.4 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 82.7 | 33.5 | 50.7 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 4.0 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 6.8 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 26.2 | 24.5 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 37.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 40.2 | 16.8 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 64.6 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 3.1 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 2.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 46.3 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1023 | 140 | 1 | `packages/yarnpkg-libzip/tests/ZipFS.test.ts` |
| cleanup | 78 | 30 | 0 | `packages/yarnpkg-fslib/tests/patchedFs.test.ts` |
| guards | 1653 | 235 | 4 | `packages/yarnpkg-libzip/sources/ZipFS.ts` |
| danger | 1630 | 269 | 4 | `packages/yarnpkg-libzip/sources/ZipFS.ts` |
| concurrency | 9594 | 358 | 19 | `packages/yarnpkg-shell/tests/shell.test.ts` |
| connectivity | 3237 | 562 | 6 | `packages/plugin-constraints/sources/tauProlog.d.ts` |
| io | 619 | 127 | 1 | `packages/yarnpkg-libzip/tests/ZipFS.test.ts` |
| crypto | 9 | 9 | 0 | `packages/plugin-compat/extra/typescript/gen-typescript-patch.js` |
| ipc | 16 | 8 | 0 | `packages/yarnpkg-core/sources/TaskPool.ts` |
| time | 103 | 22 | 0 | `packages/acceptance-tests/pkg-tests-core/sources/utils/tests.ts` |
| serialization | 215 | 83 | 0 | `packages/acceptance-tests/pkg-tests-specs/sources/pnp.test.js` |
| regex | 670 | 168 | 2 | `packages/acceptance-tests/pkg-tests-specs/sources/features/logFilter.test.ts` |
| events | 305 | 76 | 0 | `packages/acceptance-tests/pkg-tests-core/sources/utils/tests.ts` |
| tests | 3942 | 140 | 6 | `packages/yarnpkg-shell/tests/shell.test.ts` |
| docs | 636 | 135 | 1 | `packages/acceptance-tests/pkg-tests-specs/sources/plugins/plugin-typescript.test.ts` |
| debt | 388 | 108 | 0 | `packages/plugin-constraints/sources/tauProlog.d.ts` |
| mutation | 13605 | 684 | 30 | `packages/yarnpkg-core/sources/Project.ts` |
| dead_code | 86 | 50 | 0 | `packages/yarnpkg-libzip/artifacts/lib/zipstruct.c` |
| credential | 3 | 3 | 0 | `packages/yarnpkg-libzip/sources/libzipAsync.js` |
| threat | 9 | 6 | 0 | `packages/yarnpkg-libzip/sources/libzipAsync.js` |
| ml_ai | 98 | 29 | 0 | `packages/docusaurus/src/components/StarrySky.tsx` |
| ui | 558 | 35 | 0 | `packages/plugin-interactive-tools/sources/commands/search.tsx` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `packages/yarnpkg-libzip/tests/ZipFS.test.ts` (Hits: 73)
- `packages/yarnpkg-libzip/tests/ZipOpenFS.test.ts` (Hits: 55)
- `packages/yarnpkg-fslib/tests/patchedFs.test.ts` (Hits: 44)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **index.ts** (`packages/yarnpkg-fslib/sources/index.ts`) — 249 inbound connections
2. **index.ts** (`packages/yarnpkg-core/sources/index.ts`) — 174 inbound connections
3. **FakeFS.ts** (`packages/yarnpkg-fslib/sources/FakeFS.ts`) — 111 inbound connections
4. **structUtils.ts** (`packages/yarnpkg-core/sources/structUtils.ts`) — 108 inbound connections
5. **Configuration.ts** (`packages/yarnpkg-core/sources/Configuration.ts`) — 103 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **index.ts** (`packages/plugin-essentials/sources/index.ts`) — 41 outbound dependencies
2. **Project.ts** (`packages/yarnpkg-core/sources/Project.ts`) — 38 outbound dependencies
3. **index.ts** (`packages/yarnpkg-core/sources/index.ts`) — 36 outbound dependencies
4. **README.md** (`README.md`) — 34 outbound dependencies
5. **Configuration.ts** (`packages/yarnpkg-core/sources/Configuration.ts`) — 32 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `makeApi` **(Many-Argument Workhorses)** (@ `packages/yarnpkg-pnp/sources/loader/makeApi.ts`) -> Impact: **388.1** | LOC: 1007
- `load` **(Many-Argument Workhorses)** (@ `packages/yarnpkg-core/sources/Manifest.ts`) -> Impact: **272.7** | LOC: 465
- `addPackageToTree` **(Many-Argument Workhorses)** (@ `packages/yarnpkg-nm/sources/buildNodeModulesTree.ts`) -> Impact: **187.6** | LOC: 152
- `linkEverything` **(Compute Cores)** (@ `packages/yarnpkg-core/sources/Project.ts`) -> Impact: **180.4** | LOC: 526
- `persistNodeModules` **(Many-Argument Workhorses)** (@ `packages/plugin-nm/sources/NodeModulesLinker.ts`) -> Impact: **164.1** | LOC: 282
- `startPackageServer` **(Compute Cores)** (@ `packages/acceptance-tests/pkg-tests-core/sources/utils/tests.ts`) -> Impact: **156.9** | LOC: 479
- `exportTo` **(Many-Argument Workhorses)** (@ `packages/yarnpkg-core/sources/Manifest.ts`) -> Impact: **152.9** | LOC: 217
- `fetchPackageFromCache` **(Many-Argument Workhorses)** (@ `packages/yarnpkg-core/sources/Cache.ts`) -> Impact: **149.8** | LOC: 277
- `resolveToUnqualified` **(Many-Argument Workhorses)** (@ `packages/yarnpkg-pnp/sources/loader/makeApi.ts`) -> Impact: **142.8** | LOC: 257
  * *Intent:* /** * Transforms a request (what's typically passed as argument to the require function) into an unqualified path. * This path is called "unqualified"...
- `applyPatch` **(Many-Argument Workhorses)** (@ `packages/yarnpkg-pnp/sources/loader/applyPatch.ts`) -> Impact: **140.3** | LOC: 312

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `packages/yarnpkg-core/sources` | 44 | 9370.11 | 42.28% | 7.14% |
| `packages/acceptance-tests/pkg-tests-specs/sources` | 11 | 5372.98 | 8.57% | 0.0% |
| `packages/yarnpkg-fslib/sources` | 18 | 4553.54 | 41.03% | 7.56% |
| `packages/acceptance-tests/pkg-tests-specs/sources/features` | 34 | 4458.9 | 19.08% | 0.0% |
| `packages/acceptance-tests/pkg-tests-specs/sources/commands` | 23 | 4263.8 | 10.88% | 0.0% |
| `packages/yarnpkg-libzip/sources` | 15 | 3231.08 | 30.1% | 8.64% |
| `packages/yarnpkg-fslib/tests` | 8 | 1990.81 | 13.99% | 0.0% |
| `packages/plugin-nm/sources` | 3 | 1617.56 | 42.71% | 0.0% |
| `packages/yarnpkg-pnp/sources/loader` | 9 | 1603.8 | 33.97% | 23.18% |
| `packages/plugin-essentials/sources/commands` | 18 | 1496.92 | 49.53% | 4.96% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `packages/plugin-constraints/sources/tauProlog.d.ts` -> **100.0%** Exposure
- `packages/yarnpkg-fslib/sources/statUtils.ts` -> **100.0%** Exposure
- `packages/yarnpkg-libzip/artifacts/lib/zipstruct.c` -> **99.9999%** Exposure
- `.github/ISSUE_TEMPLATE/bug-report.yml` -> **99.9996%** Exposure
- `packages/yarnpkg-core/sources/RefCountedCache.ts` -> **99.9447%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `packages/acceptance-tests/pkg-tests-core/sources/utils/exec.ts` -> **100.0%** Exposure
- `packages/acceptance-tests/pkg-tests-core/sources/utils/fs.ts` -> **100.0%** Exposure
- `packages/acceptance-tests/pkg-tests-core/sources/utils/makeTemporaryMonorepoEnv.ts` -> **100.0%** Exposure
- `packages/acceptance-tests/pkg-tests-core/sources/utils/tests.ts` -> **100.0%** Exposure
- `packages/acceptance-tests/pkg-tests-core/sources/utils/yarn.ts` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `packages/plugin-constraints/sources/tauProlog.d.ts` -> **0** Orphaned Functions | **45** Duplicates
- `packages/yarnpkg-fslib/sources/statUtils.ts` -> **0** Orphaned Functions | **18** Duplicates
- `packages/yarnpkg-libzip/artifacts/lib/zipstruct.c` -> **8** Orphaned Functions | **0** Duplicates
- `packages/acceptance-tests/pkg-tests-specs/sources/commands/config.test.ts` -> **6** Orphaned Functions | **0** Duplicates
- `packages/yarnpkg-core/tests/TestPlugin.ts` -> **0** Orphaned Functions | **6** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `18` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1443` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `packages/yarnpkg-core/sources/Project.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.236)
- **Top Global Matches:** file_cluster_4: 7.236, file_cluster_6: 9.834, file_cluster_15: 13.722
- **Magnitude:** 1930.9 | **LOC:** 2771 | **CtrlFlow:** 21.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **57** in-repo importer(s); it depends on **38**; blast radius 5.928; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.9%), Complexity Load (formerly Cognitive Load) (88.7%), Connectivity (formerly Api Exposure) (63.8%)
- **Documentation Coverage:** 97.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `linkEverything` **(Compute Cores)** (Impact: 180.4)
  * `applyVirtualResolutionMutations` **(Compute Cores)** (Impact: 139.8)
    * *Intent:* /** * This function is worth some documentation. It takes a set of packages, * traverses them all, a...
  * `resolvePeerDependenciesImpl` **(Many-Argument Workhorses)** (Impact: 126.4)
  * `resolveEverything` **(Compute Cores)** (Impact: 64.1)
  * `install` **(Compute Cores)** (Impact: 64.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 42 instances
* *Amplified Cascading Flux:* 134 instances
* *Async & Concurrency (weighted view):* 356
* *State Mutation (weighted view):* 485
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 386`, Structural Keywords (return/def/void/export) `structural_boundaries: 401`, Calls & Signatures With Arguments `args: 138`, Function Declarations `func_start: 72`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 217`, TODO / Stub Markers `planned_debt: 4`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 44`, Async & Concurrency `concurrency: 146`, Imports & Includes `import: 41`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 46`, Documentation Blocks `doc: 19`, Immutability (const/readonly/final) `immutability_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.928
  * `Betweenness (structural):` 0.003102 | `Closeness (structural):` 0.121179
  * `Imports (Out-Degree: 31):` Cache, Configuration, Fetcher, Installer, LegacyMigrationResolver, Linker, LockfileResolver, Manifest...
  * `Imported By (In-Degree: 57):` (Excluded from Brief to save tokens)

### `packages/acceptance-tests/pkg-tests-specs/sources/node-modules.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.985)
- **Top Global Matches:** file_cluster_10: 4.985, file_cluster_2: 5.986, file_cluster_13: 6.957
- **Magnitude:** 1630.37 | **LOC:** 2105 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.386; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (50.0%), Guard Balance (formerly Safety Score) (44.7%), Complexity Load (formerly Cognitive Load) (20.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 410
* *State Mutation (weighted view):* 5
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 410`, Calls & Signatures With Arguments `args: 82`, Function Declarations `func_start: 64`
* *Risk/State:* State Mutation `state_mutation: 3`
* *Architecture:* File & Network I/O `io: 11`, Async & Concurrency `concurrency: 400`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 6`, Test Assertions `test: 192`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.386
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` core, fslib, pkg-tests-core
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/yarnpkg-fslib/tests/patchedFs.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.615)
- **Top Global Matches:** file_cluster_10: 5.615, file_cluster_2: 8.29, file_cluster_13: 8.487
- **Magnitude:** 1603.1 | **LOC:** 728 | **CtrlFlow:** 2.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 0.386; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (43.3%), Guard Balance (formerly Safety Score) (39.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 9 instances
* *Amplified Race Conditions:* 5 instances
* *Amplified Cascading Flux:* 1 instances
* *Async & Concurrency (weighted view):* 219
* *Manual Memory Allocation (weighted view):* 3
* *State Mutation (weighted view):* 4
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 230`, Calls & Signatures With Arguments `args: 83`, Function Declarations `func_start: 30`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 2`
* *Architecture:* File & Network I/O `io: 44`, Async & Concurrency `concurrency: 194`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 1`, Test Assertions `test: 114`, Resource Cleanup (close/free/dispose) `cleanup: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.386
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 11):` sources, NodeFS, PosixFS, patchFs, path, xfs, libzip, fs...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/plugin-nm/sources/NodeModulesLinker.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.073)
- **Top Global Matches:** file_cluster_6: 8.073, file_cluster_8: 12.235, file_cluster_4: 14.669
- **Magnitude:** 1563.58 | **LOC:** 1399 | **CtrlFlow:** 26.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **11**; blast radius 0.883; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 95.4545% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `persistNodeModules` **(Many-Argument Workhorses)** (Impact: 164.1)
  * `copyPromise` **(Many-Argument Workhorses)** (Impact: 57.6)
  * `syncPreinstallStateWithDisk` **(Many-Argument Workhorses)** (Impact: 56.1)
    * *Intent:* /** * Synchronizes previous install state with the actual directories available on disk * * @param l...
  * `syncNodeWithDisk` **(Many-Argument Workhorses)** (Impact: 52.5)
  * `createBinSymlinkMap` **(Many-Argument Workhorses)** (Impact: 45.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 37 instances
* *Amplified Cascading Flux:* 101 instances
* *Async & Concurrency (weighted view):* 322
* *State Mutation (weighted view):* 318
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 242`, Structural Keywords (return/def/void/export) `structural_boundaries: 234`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 50`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 116`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 20`, Async & Concurrency `concurrency: 137`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.883
  * `Betweenness (structural):` 0.016566 | `Closeness (structural):` 0.097593
  * `Imports (Out-Degree: 21):` core, fslib, libzip, nm, parsers, plugin-pnp, pnp, cmd-shim...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `packages/acceptance-tests/pkg-tests-specs/sources/pnp-esm.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.485)
- **Top Global Matches:** file_cluster_10: 4.485, file_cluster_2: 5.519, file_cluster_17: 6.601
- **Magnitude:** 1538.17 | **LOC:** 1164 | **CtrlFlow:** 1.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.386; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (18.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 240`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 47`
* *Risk/State:* None
* *Architecture:* Async & Concurrency `concurrency: 205`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 83`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.386
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` fslib, loaderFlags, url
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/yarnpkg-libzip/sources/ZipFS.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.253)
- **Top Global Matches:** file_cluster_0: 8.253, file_cluster_12: 8.711, file_cluster_15: 8.912
- **Magnitude:** 1416.42 | **LOC:** 1527 | **CtrlFlow:** 29.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **6**; blast radius 1.699; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (98.1%), Complexity Load (formerly Cognitive Load) (91.7%), Guard Balance (formerly Safety Score) (57.3%)
- **Documentation Coverage:** 99.1736% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `resolveFilename` **(Many-Argument Workhorses)** (Impact: 45.1)
  * `constructor` **(Many-Argument Workhorses)** (Impact: 41.8)
  * `readdirSync` **(Defensive Guards)** (Impact: 37.8)
  * `getFileSource` **(Stateful Encapsulated Methods)** (Impact: 24.2)
  * `statImpl` **(Many-Argument Workhorses)** (Impact: 21.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 59 instances
* *Async & Concurrency (weighted view):* 149
* *State Mutation (weighted view):* 187
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 303`, Structural Keywords (return/def/void/export) `structural_boundaries: 196`, Calls & Signatures With Arguments `args: 206`, Function Declarations `func_start: 199`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 69`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 49`, Async & Concurrency `concurrency: 104`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 9`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.699
  * `Betweenness (structural):` 0.000339 | `Closeness (structural):` 0.088938
  * `Imports (Out-Degree: 8):` libzipImpl, fslib, fs, stream, util, zlib
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `packages/yarnpkg-core/sources/Configuration.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.471)
- **Top Global Matches:** file_cluster_4: 7.471, file_cluster_6: 9.646, file_cluster_12: 12.89
- **Magnitude:** 1233.62 | **LOC:** 2084 | **CtrlFlow:** 25.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **103** in-repo importer(s); it depends on **32**; blast radius 13.229; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (98.2%), Mutation Surface (formerly State Flux) (98.1%), Connectivity (formerly Api Exposure) (77.2%), Guard Balance (formerly Safety Score) (58.6%)
- **Documentation Coverage:** 89.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `find` **(Many-Argument Workhorses)** (Impact: 106.2)
    * *Intent:* * * Note that some extra plugins will be automatically added based on the * content of the rc files ...
  * `use` **(Many-Argument Workhorses)** (Impact: 73.4)
  * `parseSingleValue` **(Many-Argument Workhorses)** (Impact: 71.7)
  * `getDefaultValue` **(Compute Cores)** (Impact: 70.5)
  * `normalizePackage` **(Compute Cores)** (Impact: 48.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 77 instances
* *Async & Concurrency (weighted view):* 121
* *State Mutation (weighted view):* 251
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 354`, Structural Keywords (return/def/void/export) `structural_boundaries: 434`, Calls & Signatures With Arguments `args: 82`, Function Declarations `func_start: 56`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 28`, State Mutation `state_mutation: 97`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 57`, Async & Concurrency `concurrency: 61`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 27`, Documentation Blocks `doc: 9`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 13.229
  * `Betweenness (structural):` 0.003527 | `Closeness (structural):` 0.128374
  * `Imports (Out-Degree: 25):` CorePlugin, Manifest, MultiFetcher, MultiResolver, Plugin, Report, TelemetryManager, VirtualFetcher...
  * `Imported By (In-Degree: 103):` (Excluded from Brief to save tokens)

### `packages/yarnpkg-fslib/sources/MountFS.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 9.007)
- **Top Global Matches:** file_cluster_0: 9.007, file_cluster_10: 9.803, file_cluster_12: 10.554
- **Magnitude:** 1173.58 | **LOC:** 1143 | **CtrlFlow:** 22.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **6**; blast radius 3.12; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (92.6%), Mutation Surface (formerly State Flux) (87.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `limitOpenFiles` **(Stateful Encapsulated Methods)** (Impact: 28.5)
  * `writePromise` **(Many-Argument Workhorses)** (Impact: 25.5)
  * `writeSync` **(Many-Argument Workhorses)** (Impact: 25.5)
  * `findMount` **(Stateful Encapsulated Methods)** (Impact: 14.6)
  * `makeCallPromise` **(Stateful Encapsulated Methods)** (Impact: 14.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 12 instances
* *Amplified Cascading Flux:* 30 instances
* *Async & Concurrency (weighted view):* 314
* *State Mutation (weighted view):* 107
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 192`, Structural Keywords (return/def/void/export) `structural_boundaries: 516`, Calls & Signatures With Arguments `args: 276`, Function Declarations `func_start: 204`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 47`, TODO / Stub Markers `planned_debt: 3`
* *Architecture:* File & Network I/O `io: 19`, Public / Exported Surface `api: 57`, Async & Concurrency `concurrency: 254`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 3.12
  * `Betweenness (structural):` 0.016748 | `Closeness (structural):` 0.136342
  * `Imports (Out-Degree: 6):` FakeFS, NodeFS, watchFile, errors, path, fs
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `packages/yarnpkg-core/sources/Manifest.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.84)
- **Top Global Matches:** file_cluster_4: 5.84, file_cluster_6: 10.397, file_cluster_12: 11.359
- **Magnitude:** 1130.92 | **LOC:** 1024 | **CtrlFlow:** 36.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **33** in-repo importer(s); it depends on **8**; blast radius 8.383; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (97.6%), Concurrency Surface (formerly Concurrency) (84.3%), Guard Balance (formerly Safety Score) (75.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `load` **(Many-Argument Workhorses)** (Impact: 272.7)
  * `exportTo` **(Many-Argument Workhorses)** (Impact: 152.9)
  * `setRawField` **(Many-Argument Workhorses)** (Impact: 17.4)
  * `getForScope` **(Compute Cores)** (Impact: 9.3)
  * `ensureDependencyMeta` **(Compute Cores)** (Impact: 9.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 157 instances
* *Async & Concurrency (weighted view):* 38
* *State Mutation (weighted view):* 485
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 253`, Structural Keywords (return/def/void/export) `structural_boundaries: 137`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 171`
* *Architecture:* Public / Exported Surface `api: 44`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.383
  * `Betweenness (structural):` 0.000865 | `Closeness (structural):` 0.118787
  * `Imports (Out-Degree: 9):` WorkspaceResolver, miscUtils, semverUtils, structUtils, types, fslib, parsers, semver
  * `Imported By (In-Degree: 33):` (Excluded from Brief to save tokens)

### `packages/yarnpkg-fslib/sources/FakeFS.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.141)
- **Top Global Matches:** file_cluster_0: 8.141, file_cluster_5: 9.345, file_cluster_12: 9.462
- **Magnitude:** 1107.18 | **LOC:** 813 | **CtrlFlow:** 32.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **111** in-repo importer(s); it depends on **6**; blast radius 37.237; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (95.2%), Connectivity (formerly Api Exposure) (94.7%), Complexity Load (formerly Cognitive Load) (92.3%)
- **Documentation Coverage:** 96.2085% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `copySync` **(Many-Argument Workhorses)** (Impact: 33.6)
  * `removePromise` **(Defensive Guards)** (Impact: 24.4)
  * `mkdirpPromise` **(Defensive Guards)** (Impact: 22.7)
  * `mkdirpSync` **(Defensive Guards)** (Impact: 22.7)
  * `lockPromise` **(Defensive Guards)** (Impact: 15.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 26 instances
* *Amplified Cascading Flux:* 27 instances
* *Async & Concurrency (weighted view):* 253
* *State Mutation (weighted view):* 85
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 199`, Structural Keywords (return/def/void/export) `structural_boundaries: 216`, Calls & Signatures With Arguments `args: 174`, Function Declarations `func_start: 165`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 31`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 74`, Async & Concurrency `concurrency: 123`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 42`, Documentation Blocks `doc: 4`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 37.237
  * `Betweenness (structural):` 0.000119 | `Closeness (structural):` 0.176495
  * `Imports (Out-Degree: 2):` copyPromise, path, crypto, events, fs, os
  * `Imported By (In-Degree: 111):` (Excluded from Brief to save tokens)

### `packages/yarnpkg-pnp/sources/loader/makeApi.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.935)
- **Top Global Matches:** file_cluster_4: 6.935, file_cluster_6: 9.345, file_cluster_12: 13.077
- **Magnitude:** 959.18 | **LOC:** 1028 | **CtrlFlow:** 29.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **9**; blast radius 0.695; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (57.5%), Complexity Load (formerly Cognitive Load) (56.2%)
- **Documentation Coverage:** 52.2727% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `makeApi` **(Many-Argument Workhorses)** (Impact: 388.1)
  * `resolveToUnqualified` **(Many-Argument Workhorses)** (Impact: 142.8)
    * *Intent:* /** * Transforms a request (what's typically passed as argument to the require function) into an unq...
  * `applyNodeExtensionResolution` **(Many-Argument Workhorses)** (Impact: 35.2)
    * *Intent:* /** * Implements the node resolution for folder access and extension selection */
  * `resolveUnqualified` **(Defensive Guards)** (Impact: 23.2)
    * *Intent:* /** * Transforms an unqualified path into a qualified path by using the Node resolution algorithm (w...
  * `findPackageLocator` **(Compute Cores)** (Impact: 22.0)
    * *Intent:* /** * Finds the package locator that owns the specified path. If none is found, returns null instead...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 139
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 171`, Structural Keywords (return/def/void/export) `structural_boundaries: 106`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 30`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 49`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 4`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 28`, Documentation Blocks `doc: 18`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.695
  * `Betweenness (structural):` 0.002541 | `Closeness (structural):` 0.054227
  * `Imports (Out-Degree: 7):` resolve.js, types, internalTools, node-options.js, nodeUtils, fslib, module, url...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `packages/acceptance-tests/pkg-tests-core/sources/utils/tests.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.417)
- **Top Global Matches:** file_cluster_4: 9.417, file_cluster_12: 9.759, file_cluster_5: 10.528
- **Magnitude:** 955.0 | **LOC:** 1159 | **CtrlFlow:** 16.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **24**; blast radius 0.808; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (83.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `startPackageServer` **(Compute Cores)** (Impact: 156.9)
  * `parseRequest` **(Compute Cores)** (Impact: 40.5)
  * `makeTemporaryEnv` **(Many-Argument Workhorses)** (Impact: 32.0)
  * `[RequestType.PackageInfo]` **(Many-Argument Workhorses)** (Impact: 27.4)
  * `generatePkgDriver` **(Defensive Guards)** (Impact: 25.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 23 instances
* *Amplified Cascading Flux:* 32 instances
* *Async & Concurrency (weighted view):* 211
* *State Mutation (weighted view):* 106
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 136`, Structural Keywords (return/def/void/export) `structural_boundaries: 306`, Calls & Signatures With Arguments `args: 88`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 42`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 38`, Async & Concurrency `concurrency: 96`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 22`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.808
  * `Betweenness (structural):` 0.000309 | `Closeness (structural):` 0.003342
  * `Imports (Out-Degree: 9):` exec, fs, core, fslib, plugin-npm-cli, assert, crypto, finalhandler...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `packages/yarnpkg-shell/sources/index.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.878)
- **Top Global Matches:** file_cluster_4: 6.878, file_cluster_6: 11.406, file_cluster_15: 11.594
- **Magnitude:** 887.38 | **LOC:** 1090 | **CtrlFlow:** 23.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **10**; blast radius 1.431; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Mutation Surface (formerly State Flux) (99.9%), Complexity Load (formerly Cognitive Load) (91.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 92.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `evaluateVariable` **(Many-Argument Workhorses)** (Impact: 95.4)
  * `interpolateArguments` **(Many-Argument Workhorses)** (Impact: 55.7)
  * `executeCommandChainImpl` **(Many-Argument Workhorses)** (Impact: 42.5)
  * `executeCommandLine` **(Many-Argument Workhorses)** (Impact: 29.7)
    * *Intent:* /** * Execute a command line. A command line is a list of command shells linked * together thanks to...
  * `getFileDescriptorStream` **(Many-Argument Workhorses)** (Impact: 27.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 25 instances
* *Amplified Cascading Flux:* 62 instances
* *Async & Concurrency (weighted view):* 196
* *State Mutation (weighted view):* 204
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 182`, Structural Keywords (return/def/void/export) `structural_boundaries: 259`, Calls & Signatures With Arguments `args: 81`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 80`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 13`, Async & Concurrency `concurrency: 71`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.431
  * `Betweenness (structural):` 0.00125 | `Closeness (structural):` 0.079214
  * `Imports (Out-Degree: 8):` entry, errors, globUtils, pipe, fslib, parsers, chalk, os...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `packages/acceptance-tests/pkg-tests-specs/sources/features/prunedNativeDeps.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.243)
- **Top Global Matches:** file_cluster_10: 4.243, file_cluster_2: 6.3, file_cluster_13: 7.034
- **Magnitude:** 841.85 | **LOC:** 375 | **CtrlFlow:** 3.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.386; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (48.2%), Complexity Load (formerly Cognitive Load) (47.6%), Mutation Surface (formerly State Flux) (29.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 104`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 10`
* *Risk/State:* State Mutation `state_mutation: 4`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 61`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 24`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.386
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` fslib, parsers, pkg-tests-core
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/yarnpkg-pnpify/sources/NodeModulesFS.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.066)
- **Top Global Matches:** file_cluster_0: 8.066, file_cluster_5: 8.66, file_cluster_12: 8.961
- **Magnitude:** 799.12 | **LOC:** 649 | **CtrlFlow:** 27.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **7**; blast radius 0.547; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (85.9%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (73.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `readdirPromise` **(Defensive Guards)** (Impact: 18.6)
  * `readdirSync` **(Defensive Guards)** (Impact: 18.6)
  * `watch` **(Compute Cores)** (Impact: 16.8)
  * `writePromise` **(Compute Cores)** (Impact: 15.0)
  * `writeSync` **(Compute Cores)** (Impact: 15.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 14 instances
* *Async & Concurrency (weighted view):* 129
* *State Mutation (weighted view):* 48
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 135`, Structural Keywords (return/def/void/export) `structural_boundaries: 176`, Calls & Signatures With Arguments `args: 158`, Function Declarations `func_start: 153`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 20`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* File & Network I/O `io: 15`, Public / Exported Surface `api: 65`, Async & Concurrency `concurrency: 114`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.547
  * `Betweenness (structural):` 3e-05 | `Closeness (structural):` 0.001671
  * `Imports (Out-Degree: 8):` WatchManager, dynamicRequire, resolveNodeModulesPath, fslib, nm, pnp, fs
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `packages/acceptance-tests/pkg-tests-specs/sources/features/cache.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.936)
- **Top Global Matches:** file_cluster_12: 6.936, file_cluster_7: 6.979, file_cluster_10: 8.455
- **Magnitude:** 764.83 | **LOC:** 449 | **CtrlFlow:** 2.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.386; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Complexity Load (formerly Cognitive Load) (64.2%), Guard Balance (formerly Safety Score) (50.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 110`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`
* *Architecture:* Async & Concurrency `concurrency: 93`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 31`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.386
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` core, fslib, pkg-tests-core
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/yarnpkg-fslib/sources/NodeFS.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_5` (Centroid distance: 8.447)
- **Top Global Matches:** file_cluster_5: 8.447, file_cluster_12: 10.046, file_cluster_0: 11.019
- **Magnitude:** 747.56 | **LOC:** 606 | **CtrlFlow:** 29.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **3**; blast radius 10.057; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Connectivity (formerly Api Exposure) (88.9%), Complexity Load (formerly Cognitive Load) (86.9%), Guard Balance (formerly Safety Score) (55.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `readdirPromise` **(Generic / Templated Code)** (Impact: 16.4)
  * `readdirSync` **(Type Conversions)** (Impact: 16.3)
  * `writePromise` **(Compute Cores)** (Impact: 15.1)
  * `writeSync` **(Compute Cores)** (Impact: 15.0)
  * `appendFilePromise` **(Generic / Templated Code)** (Impact: 10.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 4
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 142`, Structural Keywords (return/def/void/export) `structural_boundaries: 194`, Calls & Signatures With Arguments `args: 172`, Function Declarations `func_start: 133`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 2`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 19`, Public / Exported Surface `api: 59`, Async & Concurrency `concurrency: 147`, Imports & Includes `import: 6`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 10.057
  * `Betweenness (structural):` 1e-05 | `Closeness (structural):` 0.145146
  * `Imports (Out-Degree: 2):` FakeFS, path, fs
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `packages/yarnpkg-nm/sources/buildNodeModulesTree.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.935)
- **Top Global Matches:** file_cluster_6: 7.935, file_cluster_8: 11.506, file_cluster_4: 15.028
- **Magnitude:** 711.22 | **LOC:** 736 | **CtrlFlow:** 32.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 1.185; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.2%), Complexity Load (formerly Cognitive Load) (48.3%)
- **Documentation Coverage:** 48.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `addPackageToTree` **(Many-Argument Workhorses)** (Impact: 187.6)
  * `populateNodeModulesTree` **(Many-Argument Workhorses)** (Impact: 57.6)
    * *Intent:* /** * Converts hoisted tree to node modules map * * @param pnp PnP API * @param hoistedTree hoisted ...
  * `buildTree` **(Many-Argument Workhorses)** (Impact: 53.8)
  * `buildWorkspaceMap` **(Compute Cores)** (Impact: 38.3)
    * *Intent:* /** * Builds a map representing layout of nested workspaces and internal portals on the file system....
  * `visit` **(Compute Cores)** (Impact: 24.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 55 instances
* *State Mutation (weighted view):* 171
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 129`, Structural Keywords (return/def/void/export) `structural_boundaries: 83`, Calls & Signatures With Arguments `args: 23`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 61`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 17`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.185
  * `Betweenness (structural):` 0.000196 | `Closeness (structural):` 0.076541
  * `Imports (Out-Degree: 5):` hoist, core, fslib, pnp
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `packages/yarnpkg-libzip/sources/libzipAsync.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.707)
- **Top Global Matches:** file_cluster_15: 6.707, file_cluster_10: 7.43, file_cluster_11: 8.651
- **Magnitude:** 695.76 | **LOC:** 987 | **CtrlFlow:** 16.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 0.736; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (81.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `stringToUTF8Array` **(Many-Argument Workhorses)** (Impact: 35.2)
  * `ccall` **(Many-Argument Workhorses)** (Impact: 31.4)
  * `getValue` **(Compute Cores)** (Impact: 25.1)
  * `lengthBytesUTF8` **(Compute Cores)** (Impact: 14.8)
  * `run` **(Compute Cores)** (Impact: 14.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 96 instances
* *Async & Concurrency (weighted view):* 17
* *State Mutation (weighted view):* 319
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 133`, Structural Keywords (return/def/void/export) `structural_boundaries: 295`, Calls & Signatures With Arguments `args: 126`, Function Declarations `func_start: 64`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 127`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 12`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.736
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.077475
  * `Imports (Out-Degree: 0):` fs, path
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/yarnpkg-shell/tests/shell.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.466)
- **Top Global Matches:** file_cluster_10: 6.466, file_cluster_0: 9.455, file_cluster_2: 9.596
- **Magnitude:** 686.06 | **LOC:** 2119 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.386; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Guard Balance (formerly Safety Score) (44.5%), Complexity Load (formerly Cognitive Load) (38.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bufferResult` **(Generic / Templated Code)** (Impact: 11.6)
  * `[                ]` **(Callbacks & Closures)** (Impact: 4.4)
  * `getNumbers` **(Callbacks & Closures)** (Impact: 3.2)
  * `[              ]` **(Callbacks & Closures)** (Impact: 2.8)
  * `[            ]` **(Callbacks & Closures)** (Impact: 2.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 13 instances
* *Async & Concurrency (weighted view):* 615
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 590`, Calls & Signatures With Arguments `args: 236`, Function Declarations `func_start: 138`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 7`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Async & Concurrency `concurrency: 550`, Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 217`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.386
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` fslib, shell, stream, strip-ansi, promises
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/yarnpkg-libzip/sources/libzipSync.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.491)
- **Top Global Matches:** file_cluster_15: 5.491, file_cluster_11: 7.752, file_cluster_10: 7.807
- **Magnitude:** 667.36 | **LOC:** 772 | **CtrlFlow:** 19.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 0.452; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (72.9%), Guard Balance (formerly Safety Score) (68.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `stringToUTF8Array` **(Many-Argument Workhorses)** (Impact: 35.2)
  * `ccall` **(Many-Argument Workhorses)** (Impact: 31.4)
  * `getValue` **(Compute Cores)** (Impact: 25.1)
  * `lengthBytesUTF8` **(Compute Cores)** (Impact: 14.8)
  * `run` **(Compute Cores)** (Impact: 14.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 96 instances
* *Async & Concurrency (weighted view):* 8
* *State Mutation (weighted view):* 322
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 129`, Structural Keywords (return/def/void/export) `structural_boundaries: 238`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 61`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 130`
* *Architecture:* Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.452
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001114
  * `Imports (Out-Degree: 0):` fs, path
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `packages/acceptance-tests/pkg-tests-specs/sources/protocols/git.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.009)
- **Top Global Matches:** file_cluster_10: 4.009, file_cluster_2: 6.268, file_cluster_13: 7.016
- **Magnitude:** 617.37 | **LOC:** 366 | **CtrlFlow:** 1.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.386; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (50.0%), Complexity Load (formerly Cognitive Load) (28.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 70`, Calls & Signatures With Arguments `args: 33`, Function Declarations `func_start: 14`
* *Risk/State:* None
* *Architecture:* Async & Concurrency `concurrency: 48`, Imports & Includes `import: 3`
* *Defense:* Test Assertions `test: 39`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.386
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` core, fslib, pkg-tests-core
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/acceptance-tests/pkg-tests-specs/sources/commands/install.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.59)
- **Top Global Matches:** file_cluster_10: 4.59, file_cluster_2: 5.888, file_cluster_13: 6.889
- **Magnitude:** 606.38 | **LOC:** 999 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.386; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (79.2%), Guard Balance (formerly Safety Score) (44.8%), Complexity Load (formerly Cognitive Load) (41.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Async & Concurrency (weighted view):* 177
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 187`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 40`
* *Risk/State:* State Mutation `state_mutation: 3`
* *Architecture:* Async & Concurrency `concurrency: 167`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Test Assertions `test: 91`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.386
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` fslib, pkg-tests-core
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `packages/yarnpkg-fslib/sources/ProxiedFS.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.312)
- **Top Global Matches:** file_cluster_0: 7.312, file_cluster_15: 9.846, file_cluster_5: 9.955
- **Magnitude:** 582.04 | **LOC:** 413 | **CtrlFlow:** 31.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **3**; blast radius 8.347; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Connectivity (formerly Api Exposure) (92.9%), Complexity Load (formerly Cognitive Load) (74.6%), Guard Balance (formerly Safety Score) (50.8%)
- **Documentation Coverage:** 97.9275% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `writePromise` **(Compute Cores)** (Impact: 15.0)
  * `writeSync` **(Compute Cores)** (Impact: 15.0)
  * `readPromise` **(Compute Cores)** (Impact: 9.9)
  * `writePromise` **(Compute Cores)** (Impact: 9.8)
  * `writeSync` **(Compute Cores)** (Impact: 9.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 99`, Structural Keywords (return/def/void/export) `structural_boundaries: 105`, Calls & Signatures With Arguments `args: 133`, Function Declarations `func_start: 133`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 59`, Async & Concurrency `concurrency: 79`, Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 8.347
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.141314
  * `Imports (Out-Degree: 2):` FakeFS, path, fs
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `packages/acceptance-tests/pkg-tests-specs/sources/script.test.ts` (TYPESCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 4.407)
- **Top Global Matches:** file_cluster_10: 4.407, file_cluster_2: 5.857, file_cluster_13: 6.743
- **Magnitude:** 571.32 | **LOC:** 687 | **CtrlFlow:** 0.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.386; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (100.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (50.0%), Complexity Load (formerly Cognitive Load) (21.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (0.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 140`, Calls & Signatures With Arguments `args: 34`, Function Declarations `func_start: 32`
* *Risk/State:* None
* *Architecture:* File & Network I/O `io: 2`, Async & Concurrency `concurrency: 133`, Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 68`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.386
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` fslib, child_process, path, pkg-tests-core, util
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `packages/plugin-exec/sources/execUtils.ts` (TYPESCRIPT) | Magnitude: 33.38 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 34), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Variable Declarations (core_var_decl: 8), Branches & Conditionals (branch: 7)
- `packages/plugin-http/sources/TarballHttpResolver.ts` (TYPESCRIPT) | Magnitude: 39.84 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Calls & Signatures With Arguments (args: 10), Function Declarations (func_start: 8)
- `packages/yarnpkg-pnpify/tests/WatchManager.test.ts` (TYPESCRIPT) | Magnitude: 16.2 | Delta: **0.137** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 56), Test Assertions (test: 18), Variable Declarations (core_var_decl: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `packages/yarnpkg-libzip/sources/instance.ts` (TYPESCRIPT) | Magnitude: 14.42 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Space Indentation (indent_spaces: 6), Calls & Signatures With Arguments (args: 5), Function Declarations (func_start: 4)
- `packages/plugin-pnp/sources/jsInstallUtils.ts` (TYPESCRIPT) | Magnitude: 50.88 | Delta: **0.097** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Branches & Conditionals (branch: 8), Calls & Signatures With Arguments (args: 8)
- `packages/plugin-essentials/sources/commands/plugin/import/sources.ts` (TYPESCRIPT) | Magnitude: 34.86 | Delta: **0.098** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 71), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Variable Declarations (core_var_decl: 21), Async & Concurrency (concurrency: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `packages/docusaurus/config/docusaurus/plugins/webpack-config.ts` (TYPESCRIPT) | Magnitude: 16.28 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 59), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Dependency Injection (dependency_injection: 11), Imports & Includes (import: 4)
- `packages/plugin-git/sources/GitFetcher.ts` (TYPESCRIPT) | Magnitude: 45.4 | Delta: **0.064** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 29), Async & Concurrency (concurrency: 11), Calls & Signatures With Arguments (args: 10)
- `packages/plugin-file/sources/FileFetcher.ts` (TYPESCRIPT) | Magnitude: 28.92 | Delta: **0.129** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Calls & Signatures With Arguments (args: 7), Function Declarations (func_start: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `packages/acceptance-tests/pkg-tests-specs/sources/features/cache.test.ts` (TYPESCRIPT) | Magnitude: 764.83 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 339), Structural Keywords (return/def/void/export) (structural_boundaries: 110), Async & Concurrency (concurrency: 93), Variable Declarations (core_var_decl: 32)
- `packages/yarnpkg-core/sources/StreamReport.ts` (TYPESCRIPT) | Magnitude: 548.16 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 517), Branches & Conditionals (branch: 129), Structural Keywords (return/def/void/export) (structural_boundaries: 106), Variable Declarations (core_var_decl: 99)
- `packages/yarnpkg-core/tests/Configuration.test.ts` (TYPESCRIPT) | Magnitude: 159.64 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 930), Test Assertions (test: 95), Structural Keywords (return/def/void/export) (structural_boundaries: 92), Async & Concurrency (concurrency: 73)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `packages/yarnpkg-pnp/sources/esm-loader/built-loader.d.ts` (TYPESCRIPT) | Magnitude: 0.11 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Branches & Conditionals (branch: 1), Structural Keywords (return/def/void/export) (structural_boundaries: 1), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `packages/yarnpkg-cli/sources/tools/WorkspaceRequiredError.ts` (TYPESCRIPT) | Magnitude: 0.0 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 6), Space Indentation (indent_spaces: 5), Imports & Includes (import: 3), Public / Exported Surface (api: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `packages/plugin-link/sources/LinkResolver.ts` (TYPESCRIPT) | Magnitude: 34.18 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 46), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Calls & Signatures With Arguments (args: 9), Function Declarations (func_start: 8)
- `packages/yarnpkg-core/sources/structUtils.ts` (TYPESCRIPT) | Magnitude: 353.58 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 300), Structural Keywords (return/def/void/export) (structural_boundaries: 167), Branches & Conditionals (branch: 97), Calls & Signatures With Arguments (args: 60)
- `packages/plugin-github/sources/GithubFetcher.ts` (TYPESCRIPT) | Magnitude: 38.5 | Delta: **0.032** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 27), Async & Concurrency (concurrency: 10), Calls & Signatures With Arguments (args: 9)
- `packages/yarnpkg-fslib/sources/errors.ts` (TYPESCRIPT) | Magnitude: 33.68 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 25), Calls & Signatures With Arguments (args: 13), Function Declarations (func_start: 13), Space Indentation (indent_spaces: 13)
- `packages/plugin-http/sources/urlUtils.ts` (TYPESCRIPT) | Magnitude: 10.76 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Branches & Conditionals (branch: 2), Defensive Checks (assert/try/guards) (safety: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `packages/plugin-npm-cli/sources/index.ts` (TYPESCRIPT) | Magnitude: 28.38 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 41), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Public / Exported Surface (api: 12), Imports & Includes (import: 12)
- `packages/yarnpkg-core/sources/index.ts` (TYPESCRIPT) | Magnitude: 61.14 | Delta: **0.091** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 69), Public / Exported Surface (api: 45), Imports & Includes (import: 45)
- `packages/yarnpkg-cli/sources/index.ts` (TYPESCRIPT) | Magnitude: 22.16 | Delta: **0.116** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Public / Exported Surface (api: 8), Imports & Includes (import: 8)
- `packages/yarnpkg-fslib/sources/index.ts` (TYPESCRIPT) | Magnitude: 60.96 | Delta: **0.135** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 71), Public / Exported Surface (api: 45), Imports & Includes (import: 45)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `packages/acceptance-tests/pkg-tests-core/sources/index.ts` (TYPESCRIPT) | Magnitude: 15.16 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Imports & Includes (import: 7), Public / Exported Surface (api: 1)
- `packages/yarnpkg-libui/sources/libuiUtils.ts` (TYPESCRIPT) | Magnitude: 5.8 | Delta: **0.076** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Imports & Includes (import: 3), Branches & Conditionals (branch: 2)
- `packages/yarnpkg-pnp/sources/index.ts` (TYPESCRIPT) | Magnitude: 19.64 | Delta: **0.084** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 6), Imports & Includes (import: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `packages/plugin-constraints/sources/Constraints.ts` (TYPESCRIPT) | Magnitude: 186.54 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 237), Structural Keywords (return/def/void/export) (structural_boundaries: 69), Branches & Conditionals (branch: 49), Variable Declarations (core_var_decl: 36)
- `packages/plugin-interactive-tools/sources/commands/search.tsx` (TYPESCRIPT) | Magnitude: 100.68 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 230), UI Components (ui_framework: 91), Variable Declarations (core_var_decl: 67), Structural Keywords (return/def/void/export) (structural_boundaries: 64)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `packages/plugin-essentials/sources/commands/entries/clipanion.ts` (TYPESCRIPT) | Magnitude: 16.44 | Delta: **0.056** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Variable Declarations (core_var_decl: 7), Branches & Conditionals (branch: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `packages/plugin-essentials/sources/commands/plugin/remove.ts` (TYPESCRIPT) | Magnitude: 25.9 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 54), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Variable Declarations (core_var_decl: 12), Async & Concurrency (concurrency: 7)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `packages/plugin-essentials/sources/commands/install.ts` -> Churn: **100.0%** | Cog Load: 93.3143% | Debt: 89.3524%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `packages/yarnpkg-core/sources/Project.ts` -> **Maël Nison** (100.0% isolated ownership) | Magnitude: 1930.9
- `packages/acceptance-tests/pkg-tests-specs/sources/node-modules.test.ts` -> **Maël Nison** (100.0% isolated ownership) | Magnitude: 1630.37
- `packages/yarnpkg-core/sources/Configuration.ts` -> **Maël Nison** (100.0% isolated ownership) | Magnitude: 1233.62
- `packages/yarnpkg-pnp/sources/loader/makeApi.ts` -> **Clement Yan** (100.0% isolated ownership) | Magnitude: 959.18
- `packages/acceptance-tests/pkg-tests-specs/sources/protocols/git.test.ts` -> **Maël Nison** (100.0% isolated ownership) | Magnitude: 617.37

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `packages/plugin-nm/sources/NodeModulesLinker.ts` -> **Severity: 1.656** (Bridge: 0.0166 * Flux: 99.9896%)
- `packages/yarnpkg-fslib/sources/MountFS.ts` -> **Severity: 1.466** (Bridge: 0.0167 * Flux: 87.5108%)
- `packages/yarnpkg-core/sources/Configuration.ts` -> **Severity: 0.346** (Bridge: 0.0035 * Flux: 98.0503%)
- `packages/yarnpkg-core/sources/Project.ts` -> **Severity: 0.31** (Bridge: 0.0031 * Flux: 99.9476%)
- `packages/yarnpkg-pnp/sources/loader/makeApi.ts` -> **Severity: 0.253** (Bridge: 0.0025 * Flux: 99.7461%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `packages/yarnpkg-fslib/sources/path.ts` -> **Severity: 9.831** (Embedded: 0.1484 * Error Risk: 66.2446%)
- `packages/yarnpkg-fslib/sources/algorithms/watchFile.ts` -> **Severity: 9.146** (Embedded: 0.1366 * Error Risk: 66.9491%)
- `packages/yarnpkg-fslib/sources/FakeFS.ts` -> **Severity: 9.074** (Embedded: 0.1765 * Error Risk: 51.4127%)
- `packages/yarnpkg-core/sources/Manifest.ts` -> **Severity: 9.015** (Embedded: 0.1188 * Error Risk: 75.8943%)
- `packages/yarnpkg-fslib/sources/patchFs/patchFs.ts` -> **Severity: 9.0** (Embedded: 0.1369 * Error Risk: 65.7521%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `packages/yarnpkg-fslib/sources/path.ts` -> **Severity: 4731.2** (Blast Radius: 47.312 * Doc Risk: 100.0%)
- `packages/yarnpkg-fslib/sources/FakeFS.ts` -> **Severity: 3582.516** (Blast Radius: 37.237 * Doc Risk: 96.2085%)
- `packages/yarnpkg-fslib/sources/algorithms/copyPromise.ts` -> **Severity: 1868.8** (Blast Radius: 18.688 * Doc Risk: 100.0%)
- `packages/yarnpkg-core/sources/Configuration.ts` -> **Severity: 1181.79** (Blast Radius: 13.229 * Doc Risk: 89.3333%)
- `packages/yarnpkg-fslib/sources/NodeFS.ts` -> **Severity: 1005.7** (Blast Radius: 10.057 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 198 literal sites + 1 sites through wrappers = 199
- **`panics_and_aborts`:** 966 literal sites + 1 sites through wrappers = 967

- `makeCommandOrRawLine` (function, debug_prints, primitive): 1 call sites in 1 files -- `packages/docusaurus/config/remark/commandLineHighlight.ts`
- `registeredFactory` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `packages/yarnpkg-libzip/sources/instance.ts`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 13903 call pairs -- scoped 31.6%, unique 0.0%, ambiguous 16.8%, external 51.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| typescript | 11935 | 34.2% | 0.0% | 16.8% | 48.9% |
| javascript | 1803 | 16.3% | 0.0% | 18.4% | 65.4% |
| shell | 134 | 11.9% | 0.0% | 0.0% | 88.1% |
| perl | 26 | 23.1% | 0.0% | 0.0% | 76.9% |
| c | 3 | 0.0% | 0.0% | 0.0% | 100.0% |
| powershell | 2 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 402 source files by call graph, 0 headers by include count, 723 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `packages/yarnpkg-core/sources/structUtils.ts` | 104 (+3 possible) | 259 | 297 |
| `packages/acceptance-tests/pkg-tests-core/sources/utils/tests.ts` | 99 | 4 | 16 |
| `packages/yarnpkg-fslib/sources/FakeFS.ts` | 90 (+1 possible) | 62 | 139 |
| `packages/yarnpkg-core/sources/miscUtils.ts` | 62 (+7 possible) | 109 | 112 |
| `packages/yarnpkg-core/sources/formatUtils.ts` | 49 | 90 | 188 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| @yarnpkg/fslib | 236 | 236 | 0 |
| @yarnpkg/core | 174 | 174 | 0 |
| @yarnpkg/cli | 70 | 71 | 0 |
| semver | 31 | 31 | 0 |
| @yarnpkg/parsers | 23 | 23 | 0 |
| @yarnpkg/libzip | 16 | 16 | 0 |
| es-toolkit | 15 | 15 | 0 |
| micromatch | 15 | 15 | 0 |

## APPENDIX A. STRUCTURAL SURFACE LEXICON (EQUATIONS & CONTEXT)
> **How the SAST Engine Calculates the Structural Surface Profile (Lower 0 - Higher Surface Presence 100%):**
> Most scores use a Sigmoid curve based on density (Hits / LOC) to prevent massive files from mathematically hiding their flaws. These 13 vectors are activity/content surface meters -- they describe what is present in a file, not the probability of a defect. The temporal-crucible validation record (gitgalaxy#2982, ~3,550 scanned snapshots, two repositories, pre-registered) tested the per-file-standing-risk claim to exhaustion and found it does not hold; see docs/vectors.md for the full record and gitgalaxy#2991 for the rename this drove. `risk_*` names remain the underlying column/key names for schema compatibility -- see the 'formerly' aliases below.
> 
> 1. **Complexity Load** (formerly Cognitive Load Exposure)**:** Measures the mental effort required for a developer to read and understand the file. `Density(Branches + (Flux * 2) + Async/Danger)` mitigated by `Doc Coverage`.
> 2. **Guard Balance** (formerly Error & Exception Risk Exposure)**:** Measures structural integrity and resilience against runtime errors. `Net Exposure = (Danger + Safety_Neg + Flux) - (Safety + Tests + Docs)`.
> 3. **Debt Markers** (formerly Tech Debt Exposure)**:** Measures the density of developer-annotated structural stress. `Density(TODOs [1x] + FIXMEs/Hacks [3x] + Empty Stubs [0.5x])`.
> 4. **Test Surface** (formerly Verification Risk Exposure)**:** Evaluates test coverage by comparing a function's structural complexity against the scope of the tests validating it.
> 5. **Connectivity** (formerly API Risk Exposure)**:** Measures the public surface area of a module. `Ratio(API Hits / Total Functions & Classes)`.
> 6. **Concurrency Surface** (formerly Concurrency Risk Exposure)**:** Measures the density of asynchronous operations, threading, and parallel execution logic.
> 7. **Mutation Surface** (formerly State Flux Risk Exposure)**:** Measures the frequency of data mutation and variable reassignment.
> 8. **Dead Code Surface** (formerly Commented Logic (dead code))**:** Measures the presence of abandoned, commented-out logic blocks.
> 9. **Spec Alignment** (formerly Spec Match Risk Exposure)**:** Measures how closely code aligns with formal specifications or architectural requirements.
> 10. **Historical Stability** (formerly Stability; predictive layer, promotion pending #2987)**:** Measures the recency of edits relative to the repository's entire lifespan. Part of the family the validation record actually supports as predictive -- currently ablated to zero in every scan (`GITGALAXY_DISABLE_GIT_HISTORY`, temporal-crucible#29).
> 11. **Historical Churn** (formerly Deep Churn; predictive layer, promotion pending #2987)**:** Measures the historical volatility and frequency of modification. Same predictive-layer status and ablation caveat as Historical Stability above.
> 12. **Documentation Surface** (formerly Documentation Risk Exposure)**:** Of the units extracted from a file, the weight-share a reader cannot recover from documentation -- public units count double, runtime-dynamic units count more, and a folder-level documentation umbrella shields the whole file. A ratio over units, not a density over lines; files with no extracted units have no value.
> 13. **Indentation Consistency:** Measures formatting alignment (Tabs vs. Spaces). Provided for codebase standardization context, not a functional risk.
> 
> **--- THE SECURITY & VULNERABILITY LENS ---**
> 14. **Obfuscation & Evasion Risk:** Measures the density of obfuscated logic, packed strings, and non-standard encoding.
> 15. **Logic Bomb / Sabotage Risk:** Measures condition-heavy execution leading to destructive OS, memory, or process commands.
> 16. **Injection Surface Risk Exposure:** Measures external network/I/O input flowing directly into dynamic execution contexts (XSS, SQLi, RCE).
> 17. **Memory Corruption Risk Exposure:** Measures the density of raw pointer math and manual memory allocations (Buffer Overflows, UAF).
> 18. **Credential Material** (formerly Secrets Risk Exposure)**:** Measures the presence of hardcoded credentials exposed to logs or globals.
> 
> **--- STRUCTURAL MAGNITUDE (NOT RISK) ---**
> **19. Function Magnitude (Impact Score):** Measures the physical footprint and 'heaviness' of a specific function. `((BranchHits + 1) * (Args + 1) + (0.05 * LOC)) * 10`. This is NOT a risk score.
> **20. File Magnitude (Total Impact):** Measures the total structural impact of a file. `Sum(Function Impacts) + API + Concurrency + Flux + (LOC / 50)`. This is NOT a risk score.

## AI SYSTEM INSTRUCTIONS (OUTPUT FORMAT)
> **CRITICAL TONE DIRECTIVE:** Stay in the Senior Technical Storyteller persona from Section 1. Use grounded, professional software engineering terminology (e.g., coupling, cohesion, technical debt, single responsibility) woven into a cohesive narrative -- not a dry, disconnected bullet-point audit. DO NOT use sci-fi, dramatic, or sensational jargon (e.g., 'Trojan', 'violently violates', 'parasitic', 'chimeric'). Be objective and factual, but write like you're explaining the codebase to a colleague, not filing a verdict.
> **When the user asks for an architectural review, structure your response using these directives:**
> 1. **Information Flow & Purpose (The Executive Summary):** Synthesize the overarching purpose of the codebase. Trace the information flow by analyzing the Top Dependencies ('Imports' and 'Imported By') and the Language Composition. Explain how the system's archetype drives its design, but only mention Z-Score deviations if they are highly abnormal.
> 2. **Notable Structures & Architecture:** Discuss the architecture based on the Dependency Graph. Identify the foundational load-bearers (highest inbound connections) versus the fragile orchestrators (highest outbound imports).
> 3. **Security & Vulnerabilities:** Immediately surface any critical threats flagged in the `WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)` section. If none exist, briefly confirm the repository is secure from recognized structural threats.
> 4. **Outliers & Extremes:** Focus strictly on statistical anomalies. Highlight files or directory groups with high Structural Magnitude combined with a wide Blast Radius, severe Z-Scores (Architectural Drift), or extreme spikes in individual surface vectors (like Mutation Surface or Complexity Load). Do NOT sum the surface vectors together or treat any total of them as a score -- they are independently scaled meters in different units (#3112). Ignore normal, healthy code.
> 5. **Recommended Next Steps (Refactoring for Stability):** Provide 2-3 highly specific, pragmatic suggestions focused strictly on reducing outliers. Instruct the user on how to refactor high Z-score files, decouple massive central nodes, or mitigate extreme risk exposures to stabilize the system's architecture.
