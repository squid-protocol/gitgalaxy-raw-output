# ARCHITECTURAL_BRIEF: sympy
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `N/A` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 1625 analyzed artifact(s), 401726 LOC.
- **Load-bearing artifact:** `sympy-1.14.0/sympy/core/symbol.py` -- 616 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `sympy-1.14.0/sympy/core/tests/test_args.py` -- pulls in 219 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `sympy-1.14.0/sympy/tensor/tensor.py` at magnitude 5574.36 (structural weight, not risk).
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
| Total Artifacts | 1977 |
| Analyzed Artifacts (Scanned) | 1625 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 352 |
| Total LOC | 401726 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 82.2% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3525 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1156 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 34.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.8548 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 44 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 1517 | 400446 | 93.4% |
| XML | 49 | 544 | 3.0% |
| MARKDOWN | 25 | 0 | 1.5% |
| PERL | 16 | 383 | 1.0% |
| PLAINTEXT | 12 | 0 | 0.7% |
| SCHEME | 1 | 4 | 0.1% |
| MAKEFILE | 1 | 139 | 0.1% |
| SHELL | 1 | 16 | 0.1% |
| BATCH | 1 | 58 | 0.1% |
| CSS | 1 | 90 | 0.1% |
| HTML | 1 | 46 | 0.1% |

## 4.1 SOURCE ENCODINGS
All 1625 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Large Core Modules (2) 35%, Data / Markup / Trivial 15%, Large Core Modules (3) 13%, Many-Argument Workhorses Files 8%, Encapsulated Accessors Files 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 1575 | 96.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 37 | 2.3% |
| Static: Minified & Vendor Opaque Mass | 13 | 0.8% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 352*

**Composition by Extension & Reason:**
- `.rst`: 294x Excluded (Unsupported Extension: '.rst')
- `.py`: 1x Excluded (Embedded Array/Matrix Payload: 1806 commas in 546 LOC), 1x Excluded (Lexical Monotony: High structural repetition detected in 2542 LOC), 1x Excluded (Machine-Generated Source Code Signature: 5460 LOC)
- `.png`: 13x Excluded (Explicitly Denied Extension: '.png')
- `no_extension`: 3x Unsupported Format (.undeterminable), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.tex`: 3x Excluded (Unsupported Extension: '.tex')
- `.g4`: 2x Excluded (Unsupported Extension: '.g4')
- `.lark`: 2x Excluded (Unsupported Extension: '.lark')
- `.htmldoc`: 1x Excluded (Unsupported Extension: '.htmldoc')
- `.conf`: 1x Excluded (Unsupported Extension: '.conf')
- `.xml`: 1x Excluded (Saturation: Line 82 exceeds 500 chars)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 29.2 | 28.3 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 99.6 | 49.1 | 51.6 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 9.6 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 23.6 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 23.7 | 11.3 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 98.8 | 0.1 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 44.4 | 13.5 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 37.5 | 0.4 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 50.0 | 49.6 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 62.5 | 84.8 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 8068 | 743 | 12 | `sympy-1.14.0/sympy/printing/tests/test_str.py` |
| cleanup | 1318 | 308 | 2 | `sympy-1.14.0/sympy/plotting/tests/test_plot.py` |
| guards | 84619 | 1203 | 135 | `sympy-1.14.0/sympy/polys/tests/test_polytools.py` |
| danger | 9761 | 799 | 18 | `sympy-1.14.0/sympy/polys/polytools.py` |
| concurrency | 475 | 98 | 0 | `sympy-1.14.0/sympy/utilities/iterables.py` |
| connectivity | 29121 | 1376 | 45 | `sympy-1.14.0/sympy/core/tests/test_args.py` |
| io | 465 | 61 | 0 | `sympy-1.14.0/sympy/parsing/autolev/_listener_autolev_antlr.py` |
| crypto | 1 | 1 | 0 | `sympy-1.14.0/sympy/utilities/_compilation/util.py` |
| ipc | 64 | 14 | 0 | `sympy-1.14.0/doc/generate_logos.py` |
| time | 19 | 7 | 0 | `sympy-1.14.0/sympy/polys/numberfields/galois_resolvents.py` |
| serialization | 31 | 9 | 0 | `sympy-1.14.0/sympy/utilities/tests/test_matchpy_connector.py` |
| regex | 152 | 33 | 0 | `sympy-1.14.0/sympy/testing/tests/test_code_quality.py` |
| events | 34 | 10 | 0 | `sympy-1.14.0/doc/generate_logos.py` |
| tests | 13044 | 615 | 18 | `sympy-1.14.0/sympy/core/tests/test_args.py` |
| docs | 10554 | 880 | 17 | `sympy-1.14.0/sympy/printing/pretty/tests/test_pretty.py` |
| debt | 2563 | 478 | 4 | `sympy-1.14.0/sympy/core/numbers.py` |
| mutation | 218362 | 1420 | 355 | `sympy-1.14.0/sympy/printing/pretty/tests/test_pretty.py` |
| dead_code | 11981 | 707 | 18 | `sympy-1.14.0/sympy/core/tests/test_args.py` |
| credential | 9 | 4 | 0 | `sympy-1.14.0/doc/src/logo/sympy-use-text.svg` |
| threat | 3 | 2 | 0 | `sympy-1.14.0/sympy/utilities/tests/test_pickling.py` |
| ml_ai | 464 | 118 | 0 | `sympy-1.14.0/sympy/polys/matrices/tests/test_xxm.py` |
| ui | 3 | 3 | 0 | `sympy-1.14.0/sympy/physics/vector/dyadic.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **2.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `sympy-1.14.0/sympy/parsing/autolev/_listener_autolev_antlr.py` (Hits: 86)
- `sympy-1.14.0/sympy/testing/runtests.py` (Hits: 73)
- `sympy-1.14.0/sympy/sets/tests/test_setexpr.py` (Hits: 38)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **symbol.py** (`sympy-1.14.0/sympy/core/symbol.py`) — 616 inbound connections
2. **numbers.py** (`sympy-1.14.0/sympy/core/numbers.py`) — 540 inbound connections
3. **pytest.py** (`sympy-1.14.0/sympy/testing/pytest.py`) — 418 inbound connections
4. **singleton.py** (`sympy-1.14.0/sympy/core/singleton.py`) — 407 inbound connections
5. **function.py** (`sympy-1.14.0/sympy/core/function.py`) — 358 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **test_args.py** (`sympy-1.14.0/sympy/core/tests/test_args.py`) — 219 outbound dependencies
2. **test_latex.py** (`sympy-1.14.0/sympy/printing/tests/test_latex.py`) — 98 outbound dependencies
3. **test_pretty.py** (`sympy-1.14.0/sympy/printing/pretty/tests/test_pretty.py`) — 77 outbound dependencies
4. **test_wester.py** (`sympy-1.14.0/sympy/utilities/tests/test_wester.py`) — 75 outbound dependencies
5. **test_pickling.py** (`sympy-1.14.0/sympy/utilities/tests/test_pickling.py`) — 70 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `heurisch` **(Many-Argument Workhorses)** (@ `sympy-1.14.0/sympy/integrals/heurisch.py`) -> Impact: **448.0** | LOC: 486
- `solve` **(Many-Argument Workhorses)** (@ `sympy-1.14.0/sympy/solvers/solvers.py`) -> Impact: **432.4** | LOC: 929
  * *Intent:* # returns None if it can't conclude # TODO: improve solution testing
- `powsimp` **(Many-Argument Workhorses)** (@ `sympy-1.14.0/sympy/simplify/powsimp.py`) -> Impact: **406.0** | LOC: 477
  * *Intent:* """ Reduce expression by combining powers with similar bases and exponents. Explanation =========== If ``deep`` is ``True`` then powsimp() will also s...
- `roots` **(Many-Argument Workhorses)** (@ `sympy-1.14.0/sympy/polys/polyroots.py`) -> Impact: **367.7** | LOC: 360
- `factorint` **(Many-Argument Workhorses)** (@ `sympy-1.14.0/sympy/ntheory/factor_.py`) -> Impact: **356.8** | LOC: 431
- `exitFunction` **(Many-Argument Workhorses)** (@ `sympy-1.14.0/sympy/parsing/autolev/_listener_autolev_antlr.py`) -> Impact: **344.4** | LOC: 548
  * *Intent:* # Tree annotation for function which is a labeled subrule of the parser rule expr. # The difference between this and FunctionCall is that this is used...
- `substitution` **(Many-Argument Workhorses)** (@ `sympy-1.14.0/sympy/solvers/solveset.py`) -> Impact: **339.5** | LOC: 546
- `_inverse_laplace_irrational` **(Many-Argument Workhorses)** (@ `sympy-1.14.0/sympy/integrals/laplace.py`) -> Impact: **324.2** | LOC: 312
  * *Intent:* """ Helper function for the class InverseLaplaceTransform. """
- `collect` **(Many-Argument Workhorses)** (@ `sympy-1.14.0/sympy/simplify/radsimp.py`) -> Impact: **324.0** | LOC: 447
  * *Intent:* """ Collect additive terms of an expression. Explanation =========== This function collects additive terms of an expression with respect to a list of ...
- `_solve` **(Many-Argument Workhorses)** (@ `sympy-1.14.0/sympy/solvers/solvers.py`) -> Impact: **277.9** | LOC: 437
  * *Intent:* """Return a checked solution for *f* in terms of one or more of the symbols in the form of a list of dictionaries. If no method is implemented to solv...

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `sympy-1.14.0/sympy/polys` | 42 | 43222.0 | 44.07% | 10.8% |
| `sympy-1.14.0/sympy/core` | 38 | 27990.06 | 41.32% | 29.65% |
| `sympy-1.14.0/sympy/printing` | 36 | 18650.06 | 59.4% | 11.89% |
| `sympy-1.14.0/sympy/integrals` | 17 | 17911.2 | 54.65% | 24.26% |
| `sympy-1.14.0/sympy/simplify` | 16 | 16317.0 | 49.28% | 8.71% |
| `sympy-1.14.0/sympy/solvers` | 11 | 13871.28 | 56.42% | 6.96% |
| `sympy-1.14.0/sympy/functions/elementary` | 9 | 12240.46 | 68.25% | 36.94% |
| `sympy-1.14.0/sympy/matrices` | 21 | 11858.08 | 40.76% | 16.1% |
| `sympy-1.14.0/sympy/combinatorics` | 23 | 11846.6 | 41.05% | 1.98% |
| `sympy-1.14.0/sympy/solvers/ode` | 9 | 11627.28 | 64.55% | 10.27% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `sympy-1.14.0/sympy/assumptions/handlers/matrices.py` -> **100.0%** Exposure
- `sympy-1.14.0/sympy/core/benchmarks/bench_arit.py` -> **100.0%** Exposure
- `sympy-1.14.0/sympy/core/benchmarks/bench_numbers.py` -> **100.0%** Exposure
- `sympy-1.14.0/sympy/matrices/expressions/factorizations.py` -> **100.0%** Exposure
- `sympy-1.14.0/sympy/physics/quantum/cartesian.py` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `sympy-1.14.0/data/TeXmacs/bin/tm_sympy` -> **100.0%** Exposure
- `sympy-1.14.0/doc/ext/docscrape.py` -> **100.0%** Exposure
- `sympy-1.14.0/doc/ext/docscrape_sphinx.py` -> **100.0%** Exposure
- `sympy-1.14.0/doc/ext/numpydoc.py` -> **100.0%** Exposure
- `sympy-1.14.0/doc/generate_logos.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `sympy-1.14.0/sympy/core/tests/test_args.py` -> **1007** Orphaned Functions | **2** Duplicates
- `sympy-1.14.0/sympy/utilities/tests/test_wester.py` -> **397** Orphaned Functions | **0** Duplicates
- `sympy-1.14.0/sympy/matrices/tests/test_matrixbase.py` -> **225** Orphaned Functions | **0** Duplicates
- `sympy-1.14.0/sympy/integrals/tests/test_integrals.py` -> **205** Orphaned Functions | **0** Duplicates
- `sympy-1.14.0/sympy/solvers/tests/test_solveset.py` -> **198** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `6` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `13922` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `sympy-1.14.0/sympy/tensor/tensor.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.285)
- **Top Global Matches:** file_cluster_12: 8.285, file_cluster_4: 9.158, file_cluster_5: 10.372
- **Magnitude:** 5574.36 | **LOC:** 5266 | **CtrlFlow:** 30.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **31**; blast radius 0.658; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (93.7%), Guard Balance (formerly Safety Score) (85.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 78.9381% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_matches_commutative` **(Many-Argument Workhorses)** (Impact: 135.1)
    * *Intent:* """ Match assuming all tensors commute. But note that we are not assuming anything about their symme...
  * `contract_metric` **(Many-Argument Workhorses)** (Impact: 105.1)
    * *Intent:* """ Raise or lower indices with the metric ``g``. Parameters ========== g : metric Notes
  * `matches` **(Many-Argument Workhorses)** (Impact: 89.2)
  * `_match_indices_ignoring_order` **(Many-Argument Workhorses)** (Impact: 70.6)
    * *Intent:* """ Helper method for matches. Checks if the indices of self and expr match disregarding index order...
  * `get_lines` **(Many-Argument Workhorses)** (Impact: 68.3)
    * *Intent:* """ Returns ``(lines, traces, rest)`` for an index type, where ``lines`` is the list of list of posi...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 890 instances
* *State Mutation (weighted view):* 2788
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 892`, Structural Keywords (return/def/void/export) `structural_boundaries: 969`, Calls & Signatures With Arguments `args: 357`, Function Declarations `func_start: 336`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 67`, State Mutation `state_mutation: 1008`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 14`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 38`
* *Architecture:* Public / Exported Surface `api: 209`, Imports & Includes `import: 46`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 158`, Documentation Blocks `doc: 93`, Resource Cleanup (close/free/dispose) `cleanup: 34`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.658
  * `Betweenness (structural):` 0.002841 | `Closeness (structural):` 0.263413
  * `Imports (Out-Degree: 31):` .array, .array.arrayop, __future__, abc, collections, functools, itertools, math...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `sympy-1.14.0/sympy/polys/polytools.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.733)
- **Top Global Matches:** file_cluster_4: 7.733, file_cluster_12: 8.245, file_cluster_15: 9.085
- **Magnitude:** 5138.14 | **LOC:** 7961 | **CtrlFlow:** 30.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **170** in-repo importer(s); it depends on **45**; blast radius 5.134; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (74.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 20.3237% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cancel` **(Many-Argument Workhorses)** (Impact: 74.2)
    * *Intent:* """ Cancel common factors in a rational function ``f``. Examples ======== >>> from sympy import canc...
  * `_symbolic_factor_list` **(Many-Argument Workhorses)** (Impact: 65.0)
    * *Intent:* """Helper function for :func:`_symbolic_factor`. """
  * `gcd_list` **(Many-Argument Workhorses)** (Impact: 54.1)
    * *Intent:* """ Compute GCD of a list of polynomials. Examples ======== >>> from sympy import gcd_list >>> from ...
  * `poly` **(Many-Argument Workhorses)** (Impact: 50.0)
    * *Intent:* """ Efficiently transform an expression into a polynomial. Examples ======== >>> from sympy import p...
  * `lcm_list` **(Many-Argument Workhorses)** (Impact: 49.8)
    * *Intent:* """ Compute LCM of a list of polynomials. Examples ======== >>> from sympy import lcm_list >>> from ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 6 instances
* *Amplified Cascading Flux:* 669 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 2105
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 775`, Structural Keywords (return/def/void/export) `structural_boundaries: 919`, Calls & Signatures With Arguments `args: 300`, Function Declarations `func_start: 295`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 29`, Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 767`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 255`, Imports & Includes `import: 55`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 295`, Documentation Blocks `doc: 234`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.134
  * `Betweenness (structural):` 0.015386 | `Closeness (structural):` 0.361935
  * `Imports (Out-Degree: 46):` __future__, collections, functools, mpmath, mpmath.libmp.libhyper, operator, sympy.combinatorics.galois, sympy.core...
  * `Imported By (In-Degree: 170):` (Excluded from Brief to save tokens)

### `sympy-1.14.0/sympy/solvers/solvers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.667)
- **Top Global Matches:** file_cluster_8: 7.667, file_cluster_6: 13.005, file_cluster_4: 21.423
- **Magnitude:** 4363.64 | **LOC:** 3675 | **CtrlFlow:** 47.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **53** in-repo importer(s); it depends on **45**; blast radius 1.337; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (91.9%), Complexity Load (formerly Cognitive Load) (87.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 52.5424% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `solve` **(Many-Argument Workhorses)** (Impact: 432.4)
    * *Intent:* # returns None if it can't conclude # TODO: improve solution testing
  * `_solve` **(Many-Argument Workhorses)** (Impact: 277.9)
    * *Intent:* """Return a checked solution for *f* in terms of one or more of the symbols in the form of a list of...
  * `_solve_system` **(Many-Argument Workhorses)** (Impact: 205.3)
    * *Intent:* """return ``(linear, solution)`` where ``linear`` is True if the system was linear, else False; ``so...
  * `unrad` **(Many-Argument Workhorses)** (Impact: 196.6)
    * *Intent:* """ Remove radicals with symbolic arguments and return (eq, cov), None, or raise an error. Explanati...
  * `_tsolve` **(Many-Argument Workhorses)** (Impact: 188.9)
    * *Intent:* """ Helper for ``_solve`` that solves a transcendental equation with respect to the given symbol. Va...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 755 instances
* *State Mutation (weighted view):* 2276
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 751`, Structural Keywords (return/def/void/export) `structural_boundaries: 315`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 39`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 46`, State Mutation `state_mutation: 766`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 9`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 46`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 92`, Documentation Blocks `doc: 19`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.337
  * `Betweenness (structural):` 0.004986 | `Closeness (structural):` 0.304077
  * `Imports (Out-Degree: 52):` .inequalities, __future__, builtins, collections, itertools, mpmath, sympy.core, sympy.core.assumptions...
  * `Imported By (In-Degree: 53):` (Excluded from Brief to save tokens)

### `sympy-1.14.0/sympy/printing/pretty/pretty.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.386)
- **Top Global Matches:** file_cluster_16: 6.386, file_cluster_12: 7.709, file_cluster_4: 8.568
- **Magnitude:** 4334.7 | **LOC:** 2938 | **CtrlFlow:** 25.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **43**; blast radius 0.725; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (71.9%)
- **Documentation Coverage:** 98.0088% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_print_BasisDependent` **(Many-Argument Workhorses)** (Impact: 63.9)
  * `_print_Add` **(Many-Argument Workhorses)** (Impact: 61.5)
  * `_print_Mul` **(Many-Argument Workhorses)** (Impact: 49.7)
  * `_print_Sum` **(Many-Argument Workhorses)** (Impact: 36.0)
  * `_print_Feedback` **(Defensive Guards)** (Impact: 32.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 721 instances
* *State Mutation (weighted view):* 2432
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 493`, Structural Keywords (return/def/void/export) `structural_boundaries: 687`, Calls & Signatures With Arguments `args: 251`, Function Declarations `func_start: 240`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 990`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 6`, FIXME / HACK Markers `fragile_debt: 22`
* *Architecture:* Public / Exported Surface `api: 211`, Imports & Includes `import: 56`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 43`, Documentation Blocks `doc: 6`, Test Assertions `test: 2`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.725
  * `Betweenness (structural):` 0.003061 | `Closeness (structural):` 0.194624
  * `Imports (Out-Degree: 43):` itertools, locale, pydoc, sympy.categories, sympy.combinatorics.permutations, sympy.core, sympy.core.add, sympy.core.containers...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `sympy-1.14.0/sympy/printing/latex.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.103)
- **Top Global Matches:** file_cluster_16: 7.103, file_cluster_4: 8.876, file_cluster_12: 8.989
- **Magnitude:** 4241.42 | **LOC:** 3319 | **CtrlFlow:** 28.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **24** in-repo importer(s); it depends on **38**; blast radius 1.793; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (90.2%), Guard Balance (formerly Safety Score) (82.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 98.2935% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_print_Mul` **(Many-Argument Workhorses)** (Impact: 83.6)
  * `_print_Function` **(Many-Argument Workhorses)** (Impact: 51.8)
  * `multiline_latex` **(Many-Argument Workhorses)** (Impact: 51.3)
  * `_print_Range` **(Stateful Encapsulated Methods)** (Impact: 41.9)
  * `_print_Pow` **(Stateful Encapsulated Methods)** (Impact: 40.3)
    * *Intent:* # Treat x**Rational(1,n) as special case if expr.exp.is_Rational: p: int = expr.exp.p # type: ignore...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 604 instances
* *State Mutation (weighted view):* 1897
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 618`, Structural Keywords (return/def/void/export) `structural_boundaries: 859`, Calls & Signatures With Arguments `args: 348`, Function Declarations `func_start: 315`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 689`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 271`, Imports & Includes `import: 44`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 46`, Documentation Blocks `doc: 8`, Test Assertions `test: 4`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.793
  * `Betweenness (structural):` 0.007447 | `Closeness (structural):` 0.227434
  * `Imports (Out-Degree: 40):` __future__, itertools, mpmath.libmp.libmpf, re, sympy, sympy.categories, sympy.combinatorics.permutations, sympy.concrete.products...
  * `Imported By (In-Degree: 24):` (Excluded from Brief to save tokens)

### `sympy-1.14.0/sympy/solvers/ode/ode.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.697)
- **Top Global Matches:** file_cluster_8: 6.697, file_cluster_6: 16.728, file_cluster_3: 20.615
- **Magnitude:** 4204.32 | **LOC:** 3573 | **CtrlFlow:** 35.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **27**; blast radius 0.282; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (93.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (79.3%)
- **Documentation Coverage:** 92.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `classify_ode` **(Many-Argument Workhorses)** (Impact: 234.2)
  * `classify_sysode` **(Many-Argument Workhorses)** (Impact: 124.5)
  * `dsolve` **(Many-Argument Workhorses)** (Impact: 100.5)
  * `check_nonlinear_3eq_order1` **(Many-Argument Workhorses)** (Impact: 76.0)
  * `_helper_simplify` **(Many-Argument Workhorses)** (Impact: 75.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 696 instances
* *State Mutation (weighted view):* 2325
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 517`, Structural Keywords (return/def/void/export) `structural_boundaries: 238`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 55`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, State Mutation `state_mutation: 933`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 75`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.282
  * `Betweenness (structural):` 0.002231 | `Closeness (structural):` 0.16456
  * `Imports (Out-Degree: 40):` .single, sympy.core, sympy.core.containers, sympy.core.expr, sympy.core.function, sympy.core.multidimensional, sympy.core.numbers, sympy.core.relational...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `sympy-1.14.0/sympy/solvers/solveset.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.195)
- **Top Global Matches:** file_cluster_8: 8.195, file_cluster_6: 11.27, file_cluster_4: 19.559
- **Magnitude:** 3944.86 | **LOC:** 4132 | **CtrlFlow:** 39.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **38** in-repo importer(s); it depends on **40**; blast radius 1.757; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (67.2%)
- **Documentation Coverage:** 60.4396% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `substitution` **(Many-Argument Workhorses)** (Impact: 339.5)
  * `_solveset` **(Many-Argument Workhorses)** (Impact: 128.6)
    * *Intent:* """Helper for solveset to return a result from an expression that has already been sympify'ed and is...
  * `_invert_real` **(Many-Argument Workhorses)** (Impact: 75.5)
    * *Intent:* """Helper function for _invert."""
  * `_solve_using_known_values` **(Many-Argument Workhorses)** (Impact: 73.1)
    * *Intent:* """Solves the system using already known solution (result contains the dict <symbol: value>). solver...
  * `linsolve` **(Many-Argument Workhorses)** (Impact: 72.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 621 instances
* *State Mutation (weighted view):* 1898
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 606`, Structural Keywords (return/def/void/export) `structural_boundaries: 391`, Calls & Signatures With Arguments `args: 85`, Function Declarations `func_start: 65`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 40`, State Mutation `state_mutation: 656`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 4`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 26`, Imports & Includes `import: 45`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 180`, Documentation Blocks `doc: 33`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.757
  * `Betweenness (structural):` 0.006237 | `Closeness (structural):` 0.301678
  * `Imports (Out-Degree: 57):` .inequalities, sympy.calculus.util, sympy.core, sympy.core.containers, sympy.core.function, sympy.core.intfunc, sympy.core.mod, sympy.core.numbers...
  * `Imported By (In-Degree: 38):` (Excluded from Brief to save tokens)

### `sympy-1.14.0/sympy/matrices/matrixbase.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.822)
- **Top Global Matches:** file_cluster_12: 9.822, file_cluster_4: 10.404, file_cluster_16: 10.725
- **Magnitude:** 3726.06 | **LOC:** 5429 | **CtrlFlow:** 29.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **132** in-repo importer(s); it depends on **58**; blast radius 4.761; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (79.8%), Guard Balance (formerly Safety Score) (76.4%)
- **Documentation Coverage:** 61.1785% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_handle_creation_inputs` **(Many-Argument Workhorses)** (Impact: 193.3)
    * *Intent:* """Return the number of rows, cols and flat matrix elements. Examples ======== >>> from sympy import...
  * `pow` **(Many-Argument Workhorses)** (Impact: 76.7)
  * `_normalize_op_args` **(Many-Argument Workhorses)** (Impact: 67.8)
    * *Intent:* """Validate the arguments for a row/column operation. ``error_str`` can be one of "row" or "col" dep...
  * `diag` **(Many-Argument Workhorses)** (Impact: 63.6)
    * *Intent:* """Returns a matrix with the specified diagonal. If matrices are passed, a block-diagonal matrix is ...
  * `dot` **(Many-Argument Workhorses)** (Impact: 47.5)
    * *Intent:* """Return the dot or inner product of two vectors of equal length. Here ``self`` must be a ``Matrix`...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 413 instances
* *State Mutation (weighted view):* 1347
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 550`, Structural Keywords (return/def/void/export) `structural_boundaries: 919`, Calls & Signatures With Arguments `args: 361`, Function Declarations `func_start: 324`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 521`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 5`
* *Architecture:* Public / Exported Surface `api: 230`, Imports & Includes `import: 76`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 69`, Documentation Blocks `doc: 120`, Test Assertions `test: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.761
  * `Betweenness (structural):` 0.039626 | `Closeness (structural):` 0.35105
  * `Imports (Out-Degree: 60):` .decompositions, .dense, .determinant, .eigen, .exceptions, .graph, .inverse, .kind...
  * `Imported By (In-Degree: 132):` (Excluded from Brief to save tokens)

### `sympy-1.14.0/sympy/holonomic/holonomic.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.26)
- **Top Global Matches:** file_cluster_6: 7.26, file_cluster_4: 8.816, file_cluster_12: 15.496
- **Magnitude:** 3633.12 | **LOC:** 2766 | **CtrlFlow:** 37.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **34**; blast radius 0.286; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (94.2%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (66.5%)
- **Documentation Coverage:** 52.809% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_frobenius` **(Many-Argument Workhorses)** (Impact: 136.6)
    * *Intent:* # compute the roots of indicial equation indicialroots = self._indicial() reals = [] compl = [] for ...
  * `expr_to_holonomic` **(Many-Argument Workhorses)** (Impact: 126.8)
    * *Intent:* """ Converts a function or an expression to a holonomic function. Parameters ========== func: The ex...
  * `_convert_poly_rat_alg` **(Many-Argument Workhorses)** (Impact: 121.2)
    * *Intent:* """ Converts polynomials, rationals and algebraic functions to holonomic. """
  * `__mul__` **(Many-Argument Workhorses)** (Impact: 118.9)
  * `to_hyper` **(Many-Argument Workhorses)** (Impact: 96.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 702 instances
* *State Mutation (weighted view):* 2157
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 507`, Structural Keywords (return/def/void/export) `structural_boundaries: 315`, Calls & Signatures With Arguments `args: 69`, Function Declarations `func_start: 65`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 39`, State Mutation `state_mutation: 753`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 57`, Documentation Blocks `doc: 29`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.286
  * `Betweenness (structural):` 0.000398 | `Closeness (structural):` 0.001847
  * `Imports (Out-Degree: 41):` .holonomicerrors, .recurrence, mpmath, sympy.core, sympy.core.numbers, sympy.core.singleton, sympy.core.sorting, sympy.core.symbol...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `sympy-1.14.0/sympy/functions/elementary/trigonometric.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.542)
- **Top Global Matches:** file_cluster_4: 6.542, file_cluster_16: 7.436, file_cluster_15: 8.797
- **Magnitude:** 3595.9 | **LOC:** 3628 | **CtrlFlow:** 32.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **302** in-repo importer(s); it depends on **32**; blast radius 5.644; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (97.5%), Complexity Load (formerly Cognitive Load) (88.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 94.8795% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `eval` **(Many-Argument Workhorses)** (Impact: 80.9)
  * `eval` **(Many-Argument Workhorses)** (Impact: 72.7)
  * `eval` **(Many-Argument Workhorses)** (Impact: 71.6)
  * `eval` **(Defensive Guards)** (Impact: 69.2)
  * `eval` **(Compute Cores)** (Impact: 47.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Cascading Flux:* 457 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 10
* *State Mutation (weighted view):* 1420
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 680`, Structural Keywords (return/def/void/export) `structural_boundaries: 1071`, Calls & Signatures With Arguments `args: 265`, Function Declarations `func_start: 265`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 14`, State Mutation `state_mutation: 506`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 36`
* *Architecture:* Public / Exported Surface `api: 83`, Imports & Includes `import: 74`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 69`, Documentation Blocks `doc: 17`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 5.644
  * `Betweenness (structural):` 0.006949 | `Closeness (structural):` 0.367208
  * `Imports (Out-Degree: 32):` __future__, sympy.calculus.accumulationbounds, sympy.core.add, sympy.core.cache, sympy.core.expr, sympy.core.function, sympy.core.logic, sympy.core.mod...
  * `Imported By (In-Degree: 302):` (Excluded from Brief to save tokens)

### `sympy-1.14.0/sympy/core/expr.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.309)
- **Top Global Matches:** file_cluster_4: 7.309, file_cluster_12: 10.621, file_cluster_5: 11.665
- **Magnitude:** 3491.24 | **LOC:** 4195 | **CtrlFlow:** 36.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **343** in-repo importer(s); it depends on **65**; blast radius 16.0; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (88.7%), Guard Balance (formerly Safety Score) (80.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 50.8475% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `coeff` **(Many-Argument Workhorses)** (Impact: 222.4)
    * *Intent:* """ Returns the coefficient from the term(s) containing ``x**n``. If ``n`` is zero then all terms in...
  * `series` **(Many-Argument Workhorses)** (Impact: 185.9)
    * *Intent:* ################################################################################### ################...
  * `extract_multiplicatively` **(Compute Cores)** (Impact: 119.6)
    * *Intent:* """Return None if it's not possible to make self in the form c * something in a nice way, i.e. prese...
  * `equals` **(Many-Argument Workhorses)** (Impact: 83.2)
    * *Intent:* """Return True if self == other, False if it does not, or None. If failing_expression is True then t...
  * `is_constant` **(Many-Argument Workhorses)** (Impact: 69.7)
    * *Intent:* """Return True if self is constant, False if not, or None if the constancy could not be determined c...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 447 instances
* *State Mutation (weighted view):* 1359
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 587`, Structural Keywords (return/def/void/export) `structural_boundaries: 810`, Calls & Signatures With Arguments `args: 169`, Function Declarations `func_start: 165`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 39`, State Mutation `state_mutation: 465`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 6`
* *Architecture:* Public / Exported Surface `api: 126`, Imports & Includes `import: 120`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 61`, Documentation Blocks `doc: 78`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 16.0
  * `Betweenness (structural):` 0.033015 | `Closeness (structural):` 0.422625
  * `Imports (Out-Degree: 54):` .add, .basic, .cache, .containers, .decorators, .evalf, .exprtools, .function...
  * `Imported By (In-Degree: 343):` (Excluded from Brief to save tokens)

### `sympy-1.14.0/sympy/core/numbers.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.879)
- **Top Global Matches:** file_cluster_4: 8.879, file_cluster_16: 9.075, file_cluster_15: 9.255
- **Magnitude:** 3399.84 | **LOC:** 4483 | **CtrlFlow:** 28.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **540** in-repo importer(s); it depends on **47**; blast radius 24.375; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.6%)
- **Documentation Coverage:** 88.5417% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__new__` **(Many-Argument Workhorses)** (Impact: 147.9)
  * `all_close` **(Many-Argument Workhorses)** (Impact: 98.4)
    * *Intent:* """Return True if expr1 and expr2 are numerically close. The expressions must have the same structur...
  * `_eval_power_exp_is_pow` **(Many-Argument Workhorses)** (Impact: 64.6)
  * `_eval_power` **(Many-Argument Workhorses)** (Impact: 62.6)
    * *Intent:* """ Tries to do some simplifications on self**expt Returns None if no further simplifications can be...
  * `comp` **(Many-Argument Workhorses)** (Impact: 61.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 323 instances
* *State Mutation (weighted view):* 1158
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 596`, Structural Keywords (return/def/void/export) `structural_boundaries: 1196`, Calls & Signatures With Arguments `args: 340`, Function Declarations `func_start: 340`, Class / Struct Declarations `class_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 512`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 8`, Duplicated Logic `duplicate_logic: 58`
* *Architecture:* Public / Exported Surface `api: 134`, Imports & Includes `import: 63`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 211`, Documentation Blocks `doc: 44`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 24.375
  * `Betweenness (structural):` 0.030448 | `Closeness (structural):` 0.464781
  * `Imports (Out-Degree: 39):` .add, .basic, .cache, .containers, .decorators, .evalf, .expr, .intfunc...
  * `Imported By (In-Degree: 540):` (Excluded from Brief to save tokens)

### `sympy-1.14.0/sympy/polys/rings.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.23)
- **Top Global Matches:** file_cluster_15: 7.23, file_cluster_16: 7.894, file_cluster_12: 8.077
- **Magnitude:** 3271.58 | **LOC:** 3097 | **CtrlFlow:** 30.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **34** in-repo importer(s); it depends on **27**; blast radius 0.965; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Connectivity (formerly Api Exposure) (93.5%), Guard Balance (formerly Safety Score) (84.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 68.8385% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `str` **(Many-Argument Workhorses)** (Impact: 53.8)
  * `div` **(Many-Argument Workhorses)** (Impact: 40.1)
    * *Intent:* """Division algorithm, see [CLO] p64. fv array of polynomials return qv, r such that self = sum(fv[i...
  * `__add__` **(Defensive Guards)** (Impact: 33.8)
    * *Intent:* """Add two polynomials. Examples ======== >>> from sympy.polys.domains import ZZ >>> from sympy.poly...
  * `__sub__` **(Defensive Guards)** (Impact: 32.1)
    * *Intent:* """Subtract polynomial p2 from p1. Examples ======== >>> from sympy.polys.domains import ZZ >>> from...
  * `evaluate` **(Many-Argument Workhorses)** (Impact: 32.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 532 instances
* *State Mutation (weighted view):* 1657
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 485`, Structural Keywords (return/def/void/export) `structural_boundaries: 613`, Calls & Signatures With Arguments `args: 198`, Function Declarations `func_start: 192`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 593`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* Public / Exported Surface `api: 158`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 94`, Documentation Blocks `doc: 61`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 19`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.965
  * `Betweenness (structural):` 0.003026 | `Closeness (structural):` 0.261118
  * `Imports (Out-Degree: 24):` __future__, functools, operator, sympy.core.cache, sympy.core.expr, sympy.core.intfunc, sympy.core.symbol, sympy.core.sympify...
  * `Imported By (In-Degree: 34):` (Excluded from Brief to save tokens)

### `sympy-1.14.0/sympy/solvers/diophantine/diophantine.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.17)
- **Top Global Matches:** file_cluster_4: 5.17, file_cluster_6: 10.634, file_cluster_12: 10.991
- **Magnitude:** 3169.12 | **LOC:** 3981 | **CtrlFlow:** 34.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **32**; blast radius 0.415; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.1%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (59.2%)
- **Documentation Coverage:** 65.4321% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `diophantine` **(Many-Argument Workhorses)** (Impact: 133.4)
  * `solve` **(Many-Argument Workhorses)** (Impact: 117.2)
  * `power_representation` **(Many-Argument Workhorses)** (Impact: 102.4)
  * `diop_DN` **(Many-Argument Workhorses)** (Impact: 66.8)
    * *Intent:* """ Solves the equation `x^2 - Dy^2 = N`. Explanation =========== Mainly concerned with the case `D ...
  * `solve` **(Many-Argument Workhorses)** (Impact: 45.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 522 instances
* *State Mutation (weighted view):* 1657
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 496`, Structural Keywords (return/def/void/export) `structural_boundaries: 412`, Calls & Signatures With Arguments `args: 93`, Function Declarations `func_start: 89`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 613`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 87`, Imports & Includes `import: 33`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 37`, Documentation Blocks `doc: 46`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.415
  * `Betweenness (structural):` 0.000382 | `Closeness (structural):` 0.21269
  * `Imports (Out-Degree: 31):` __future__, sympy.core.add, sympy.core.assumptions, sympy.core.containers, sympy.core.exprtools, sympy.core.function, sympy.core.intfunc, sympy.core.mul...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `sympy-1.14.0/sympy/simplify/fu.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.886)
- **Top Global Matches:** file_cluster_8: 5.886, file_cluster_6: 12.244, file_cluster_4: 20.987
- **Magnitude:** 3030.86 | **LOC:** 2113 | **CtrlFlow:** 43.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **24**; blast radius 0.415; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.0%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (58.2%)
- **Documentation Coverage:** 38.7387% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `trig_split` **(Many-Argument Workhorses)** (Impact: 146.8)
    * *Intent:* """Return the gcd, s1, s2, a1, a2, bool where If two is False (default) then:: a + b = gcd*(s1*f(a1)...
  * `TR2i` **(Compute Cores)** (Impact: 101.0)
    * *Intent:* """Converts ratios involving sin and cos as follows:: sin(x)/cos(x) -> tan(x) sin(x)/(cos(x) + 1) ->...
  * `f` **(Compute Cores)** (Impact: 82.0)
  * `TR12i` **(Compute Cores)** (Impact: 76.8)
    * *Intent:* """Combine tan arguments as (tan(y) + tan(x))/(tan(x)*tan(y) - 1) -> -tan(x + y). Examples ======== ...
  * `f` **(Compute Cores)** (Impact: 75.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 408 instances
* *State Mutation (weighted view):* 1235
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 370`, Structural Keywords (return/def/void/export) `structural_boundaries: 319`, Calls & Signatures With Arguments `args: 85`, Function Declarations `func_start: 71`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 419`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* Public / Exported Surface `api: 40`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 61`, Documentation Blocks `doc: 36`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.415
  * `Betweenness (structural):` 0.000275 | `Closeness (structural):` 0.251638
  * `Imports (Out-Degree: 22):` collections, sympy, sympy.core.add, sympy.core.cache, sympy.core.expr, sympy.core.exprtools, sympy.core.function, sympy.core.mul...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `sympy-1.14.0/sympy/parsing/autolev/_listener_autolev_antlr.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 10.479)
- **Top Global Matches:** file_cluster_6: 10.479, file_cluster_8: 13.959, file_cluster_4: 16.292
- **Magnitude:** 2985.56 | **LOC:** 2084 | **CtrlFlow:** 36.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 0.191; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.1%), Guard Balance (formerly Safety Score) (90.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `exitFunction` **(Many-Argument Workhorses)** (Impact: 344.4)
    * *Intent:* # Tree annotation for function which is a labeled subrule of the parser rule expr. # The difference ...
  * `exitFunctionCall` **(Many-Argument Workhorses)** (Impact: 179.7)
    * *Intent:* # Standalone function calls (used for dual functions) # Basically deals with standalone function cal...
  * `exitCodegen` **(Many-Argument Workhorses)** (Impact: 89.6)
    * *Intent:* # Code commands # Handles the CODE() command ie the solvers and the codgen part. # Uses linsolve for...
  * `exitVecAssign` **(Many-Argument Workhorses)** (Impact: 66.9)
    * *Intent:* # Handle assignments of the type vec = expr ch = ctx.vec() vec_text = ch.getText().lower() if "_" in...
  * `processVariables` **(Type Conversions)** (Impact: 51.4)
    * *Intent:* # Specified F = x*N1> + y*N2> name = ctx.ID().getText().lower() if "=" in ctx.getText(): text = name...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 514 instances
* *State Mutation (weighted view):* 1664
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 532`, Structural Keywords (return/def/void/export) `structural_boundaries: 131`, Calls & Signatures With Arguments `args: 55`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 93`, State Mutation `state_mutation: 636`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 86`, Public / Exported Surface `api: 49`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 36`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.191
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000616
  * `Imports (Out-Degree: 2):` collections, sympy.external, warnings
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `sympy-1.14.0/sympy/simplify/hyperexpand.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.714)
- **Top Global Matches:** file_cluster_4: 6.714, file_cluster_12: 10.094, file_cluster_16: 11.372
- **Magnitude:** 2941.98 | **LOC:** 2495 | **CtrlFlow:** 24.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **18** in-repo importer(s); it depends on **18**; blast radius 0.514; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (90.6%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (52.9%)
- **Documentation Coverage:** 55.2147% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_meijergexpand` **(Many-Argument Workhorses)** (Impact: 203.8)
  * `do_slater` **(Many-Argument Workhorses)** (Impact: 89.8)
    * *Intent:* # zfinal is the value that will eventually be substituted for z. # We pass it to _hyperexpand to imp...
  * `find_instantiations` **(Compute Cores)** (Impact: 54.9)
    * *Intent:* """ Find substitutions of the free symbols that match ``func``. Return the substitution dictionaries...
  * `devise_plan` **(Many-Argument Workhorses)** (Impact: 52.8)
    * *Intent:* """ Devise a plan (consisting of shift and un-shift operators) to be applied to the hypergeometric f...
  * `try_lerchphi` **(Compute Cores)** (Impact: 51.7)
    * *Intent:* """ Try to find an expression for Hyper_Function ``func`` in terms of Lerch Transcendents. Return No...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 523 instances
* *State Mutation (weighted view):* 1663
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 316`, Structural Keywords (return/def/void/export) `structural_boundaries: 293`, Calls & Signatures With Arguments `args: 127`, Function Declarations `func_start: 99`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 617`, TODO / Stub Markers `planned_debt: 11`, FIXME / HACK Markers `fragile_debt: 5`, Duplicated Logic `duplicate_logic: 2`
* *Architecture:* Public / Exported Surface `api: 76`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 65`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.514
  * `Betweenness (structural):` 0.001668 | `Closeness (structural):` 0.268191
  * `Imports (Out-Degree: 41):` collections, functools, itertools, math, sympy, sympy.core, sympy.core.mod, sympy.core.sorting...
  * `Imported By (In-Degree: 18):` (Excluded from Brief to save tokens)

### `sympy-1.14.0/sympy/logic/boolalg.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.109)
- **Top Global Matches:** file_cluster_4: 8.109, file_cluster_12: 9.369, file_cluster_5: 10.825
- **Magnitude:** 2855.16 | **LOC:** 3588 | **CtrlFlow:** 34.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **119** in-repo importer(s); it depends on **31**; blast radius 11.42; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.5%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (74.5%)
- **Documentation Coverage:** 64.0167% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_rem_redundancy` **(Many-Argument Workhorses)** (Impact: 88.1)
    * *Intent:* """ After the truth table has been sufficiently simplified, use the prime implicant table method to ...
  * `simplify_logic` **(Many-Argument Workhorses)** (Impact: 77.5)
    * *Intent:* """ This function simplifies a boolean function to its simplified version in SOP or POS form. The re...
  * `_apply_patternbased_twoterm_simplification` **(Many-Argument Workhorses)** (Impact: 66.8)
  * `_apply_patternbased_threeterm_simplification` **(Many-Argument Workhorses)** (Impact: 66.8)
  * `__new__` **(Many-Argument Workhorses)** (Impact: 60.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Amplified Cascading Flux:* 424 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 4
* *State Mutation (weighted view):* 1315
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 486`, Structural Keywords (return/def/void/export) `structural_boundaries: 533`, Calls & Signatures With Arguments `args: 154`, Function Declarations `func_start: 144`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 47`, Process Exit, Eval & Shell Execution `high_risk_execution: 8`, State Mutation `state_mutation: 467`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* Public / Exported Surface `api: 101`, Imports & Includes `import: 62`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 70`, Documentation Blocks `doc: 71`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 11.42
  * `Betweenness (structural):` 0.008852 | `Closeness (structural):` 0.352053
  * `Imports (Out-Degree: 29):` __future__, collections, collections.abc, itertools, sympy.assumptions, sympy.calculus.util, sympy.core, sympy.core.add...
  * `Imported By (In-Degree: 119):` (Excluded from Brief to save tokens)

### `sympy-1.14.0/sympy/integrals/laplace.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.061)
- **Top Global Matches:** file_cluster_6: 7.061, file_cluster_4: 7.771, file_cluster_12: 15.327
- **Magnitude:** 2854.02 | **LOC:** 2378 | **CtrlFlow:** 30.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **37**; blast radius 0.182; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (55.7%)
- **Documentation Coverage:** 50.9615% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_inverse_laplace_irrational` **(Many-Argument Workhorses)** (Impact: 324.2)
    * *Intent:* """ Helper function for the class InverseLaplaceTransform. """
  * `_laplace_transform_integration` **(Many-Argument Workhorses)** (Impact: 99.4)
    * *Intent:* """ The backend function for doing Laplace transforms by integration. This backend assumes that the ...
  * `_laplace_trig_ltex` **(Stateful Encapsulated Methods)** (Impact: 70.9)
    * *Intent:* """ Helper function for `_laplace_rule_trig`. This function takes the list of exponentials `xm` from...
  * `_laplace_transform` **(Many-Argument Workhorses)** (Impact: 50.2)
    * *Intent:* """ Front-end function of the Laplace transform. It tries to apply all known rules recursively, and ...
  * `_simplifyconds` **(Many-Argument Workhorses)** (Impact: 46.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 441 instances
* *State Mutation (weighted view):* 1396
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 330`, Structural Keywords (return/def/void/export) `structural_boundaries: 342`, Calls & Signatures With Arguments `args: 82`, Function Declarations `func_start: 75`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 514`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 29`, Imports & Includes `import: 42`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 26`, Documentation Blocks `doc: 44`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.182
  * `Betweenness (structural):` 5.1e-05 | `Closeness (structural):` 0.162964
  * `Imports (Out-Degree: 38):` sympy, sympy.core, sympy.core.add, sympy.core.cache, sympy.core.expr, sympy.core.function, sympy.core.mul, sympy.core.relational...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `sympy-1.14.0/sympy/core/mul.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.003)
- **Top Global Matches:** file_cluster_4: 9.003, file_cluster_6: 9.093, file_cluster_12: 14.698
- **Magnitude:** 2849.86 | **LOC:** 2215 | **CtrlFlow:** 45.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **213** in-repo importer(s); it depends on **41**; blast radius 9.076; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.6%), Complexity Load (formerly Cognitive Load) (82.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 77.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `flatten` **(Many-Argument Workhorses)** (Impact: 263.8)
    * *Intent:* """Return commutative, noncommutative and order arguments by combining related terms. Notes ===== * ...
  * `_eval_subs` **(Many-Argument Workhorses)** (Impact: 159.2)
  * `_eval_nseries` **(Many-Argument Workhorses)** (Impact: 90.2)
  * `_eval_is_integer` **(Compute Cores)** (Impact: 67.5)
    * *Intent:* # without involving odd/even checks this code would suffice: #_eval_is_integer = lambda self: _fuzzy...
  * `_keep_coeff` **(Many-Argument Workhorses)** (Impact: 58.9)
    * *Intent:* """Return ``coeff*factors`` unevaluated if necessary. If ``clear`` is False, do not keep the coeffic...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 453 instances
* *State Mutation (weighted view):* 1390
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 527`, Structural Keywords (return/def/void/export) `structural_boundaries: 423`, Calls & Signatures With Arguments `args: 87`, Function Declarations `func_start: 80`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 43`, State Mutation `state_mutation: 484`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 4`
* *Architecture:* Public / Exported Surface `api: 61`, Imports & Includes `import: 52`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 20`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 9.076
  * `Betweenness (structural):` 0.006958 | `Closeness (structural):` 0.3864
  * `Imports (Out-Degree: 35):` .add, .basic, .cache, .expr, .function, .intfunc, .kind, .logic...
  * `Imported By (In-Degree: 213):` (Excluded from Brief to save tokens)

### `sympy-1.14.0/sympy/polys/rootisolation.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.346)
- **Top Global Matches:** file_cluster_4: 6.346, file_cluster_6: 7.525, file_cluster_16: 14.021
- **Magnitude:** 2809.38 | **LOC:** 2191 | **CtrlFlow:** 32.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **7**; blast radius 0.4; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.6%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (50.1%)
- **Documentation Coverage:** 9.6% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_intervals_to_quadrants` **(Many-Argument Workhorses)** (Impact: 142.4)
    * *Intent:* """Generate a sequence of extended quadrants from a list of critical points. """
  * `dup_isolate_complex_roots_sqf` **(Many-Argument Workhorses)** (Impact: 101.4)
    * *Intent:* """Isolate complex roots of a square-free polynomial using Collins-Krandick algorithm. """
  * `_vertical_bisection` **(Many-Argument Workhorses)** (Impact: 81.5)
    * *Intent:* """Vertical bisection step in Collins-Krandick root isolation algorithm. """
  * `_horizontal_bisection` **(Many-Argument Workhorses)** (Impact: 81.5)
    * *Intent:* """Horizontal bisection step in Collins-Krandick root isolation algorithm. """
  * `_real_isolate_and_disjoin` **(Many-Argument Workhorses)** (Impact: 72.0)
    * *Intent:* """Isolate real roots of a list of polynomials and disjoin intervals. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 411 instances
* *State Mutation (weighted view):* 1368
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 390`, Structural Keywords (return/def/void/export) `structural_boundaries: 234`, Calls & Signatures With Arguments `args: 77`, Function Declarations `func_start: 76`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, State Mutation `state_mutation: 546`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* Public / Exported Surface `api: 51`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 71`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.4
  * `Betweenness (structural):` 0.000192 | `Closeness (structural):` 0.257122
  * `Imports (Out-Degree: 7):` sympy.polys.densearith, sympy.polys.densebasic, sympy.polys.densetools, sympy.polys.euclidtools, sympy.polys.factortools, sympy.polys.polyerrors, sympy.polys.sqfreetools
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `sympy-1.14.0/sympy/physics/continuum_mechanics/beam.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.613)
- **Top Global Matches:** file_cluster_12: 7.613, file_cluster_7: 9.663, file_cluster_5: 9.703
- **Magnitude:** 2793.6 | **LOC:** 3904 | **CtrlFlow:** 23.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **22**; blast radius 0.187; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (92.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 23.301% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_draw_load` **(Many-Argument Workhorses)** (Impact: 84.1)
  * `deflection` **(Compute Cores)** (Impact: 43.2)
    * *Intent:* """ Returns a Singularity Function expression which represents the elastic curve or deflection of th...
  * `draw` **(Many-Argument Workhorses)** (Impact: 32.5)
    * *Intent:* """ Returns a plot object representing the beam diagram of the beam. In particular, the diagram migh...
  * `solve_for_ild_reactions` **(Many-Argument Workhorses)** (Impact: 27.2)
    * *Intent:* """ Determines the Influence Line Diagram equations for reaction forces under the effect of a moving...
  * `apply_moment_load` **(Many-Argument Workhorses)** (Impact: 26.5)
    * *Intent:* """ This method adds up the moment loads to a particular beam object. Parameters ========== value : ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 477 instances
* *State Mutation (weighted view):* 1666
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 316`, Structural Keywords (return/def/void/export) `structural_boundaries: 291`, Calls & Signatures With Arguments `args: 111`, Function Declarations `func_start: 111`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 56`, State Mutation `state_mutation: 712`, Duplicated Logic `duplicate_logic: 8`
* *Architecture:* Public / Exported Surface `api: 97`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`, Documentation Blocks `doc: 87`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.187
  * `Betweenness (structural):` 0.000164 | `Closeness (structural):` 0.001232
  * `Imports (Out-Degree: 32):` sympy.core, sympy.core.add, sympy.core.expr, sympy.core.function, sympy.core.mul, sympy.core.relational, sympy.core.sympify, sympy.external...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `sympy-1.14.0/sympy/tensor/array/expressions/array_expressions.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 9.047)
- **Top Global Matches:** file_cluster_12: 9.047, file_cluster_4: 9.483, file_cluster_5: 9.717
- **Magnitude:** 2764.34 | **LOC:** 1970 | **CtrlFlow:** 38.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **33** in-repo importer(s); it depends on **32**; blast radius 0.918; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (89.7%), Complexity Load (formerly Cognitive Load) (83.0%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 92.511% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_canonicalize` **(Defensive Guards)** (Impact: 56.5)
  * `_check_permutation_mapping` **(Many-Argument Workhorses)** (Impact: 53.4)
  * `_PermuteDims_denestarg_ArrayContraction` **(Many-Argument Workhorses)** (Impact: 48.4)
  * `_lower_contraction_to_addends` **(Stateful Encapsulated Methods)** (Impact: 35.5)
  * `to_array_contraction` **(Compute Cores)** (Impact: 33.0)
    * *Intent:* # Count the ranks of the arguments: counter = 0 # Create a collector for the new diagonal indices: d...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 476 instances
* *State Mutation (weighted view):* 1468
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 484`, Structural Keywords (return/def/void/export) `structural_boundaries: 418`, Calls & Signatures With Arguments `args: 141`, Function Declarations `func_start: 135`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 40`, State Mutation `state_mutation: 516`, TODO / Stub Markers `planned_debt: 6`, Duplicated Logic `duplicate_logic: 9`
* *Architecture:* Public / Exported Surface `api: 81`, Imports & Includes `import: 35`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 79`, Documentation Blocks `doc: 17`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.918
  * `Betweenness (structural):` 0.001329 | `Closeness (structural):` 0.241553
  * `Imports (Out-Degree: 24):` __future__, collections, collections.abc, functools, itertools, operator, sympy, sympy.combinatorics...
  * `Imported By (In-Degree: 33):` (Excluded from Brief to save tokens)

### `sympy-1.14.0/sympy/simplify/simplify.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.301)
- **Top Global Matches:** file_cluster_6: 7.301, file_cluster_8: 12.533, file_cluster_4: 13.94
- **Magnitude:** 2699.12 | **LOC:** 2165 | **CtrlFlow:** 40.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **160** in-repo importer(s); it depends on **45**; blast radius 7.431; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (91.5%), Connectivity (formerly Api Exposure) (81.3%), Complexity Load (formerly Cognitive Load) (63.9%)
- **Documentation Coverage:** 50.495% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `nc_simplify` **(Many-Argument Workhorses)** (Impact: 167.0)
    * *Intent:* ''' Simplify a non-commutative expression composed of multiplication and raising to a power by group...
  * `simplify` **(Many-Argument Workhorses)** (Impact: 158.4)
    * *Intent:* """Simplifies the given expression. Explanation =========== Simplification is not a well defined ter...
  * `dotprodsimp` **(Many-Argument Workhorses)** (Impact: 91.3)
    * *Intent:* """Simplification for a sum of products targeted at the kind of blowup that occurs during summation ...
  * `logcombine` **(Many-Argument Workhorses)** (Impact: 76.4)
    * *Intent:* """ Takes logarithms and combines them using the following rules: - log(x) + log(y) == log(x*y) if b...
  * `nsimplify` **(Many-Argument Workhorses)** (Impact: 73.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 448 instances
* *State Mutation (weighted view):* 1365
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 349`, Structural Keywords (return/def/void/export) `structural_boundaries: 281`, Calls & Signatures With Arguments `args: 69`, Function Declarations `func_start: 55`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, State Mutation `state_mutation: 469`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 7`
* *Architecture:* Public / Exported Surface `api: 44`, Imports & Includes `import: 45`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 57`, Documentation Blocks `doc: 26`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.431
  * `Betweenness (structural):` 0.022081 | `Closeness (structural):` 0.368306
  * `Imports (Out-Degree: 50):` __future__, collections, mpmath, sympy.concrete.products, sympy.concrete.summations, sympy.core, sympy.core.exprtools, sympy.core.function...
  * `Imported By (In-Degree: 160):` (Excluded from Brief to save tokens)

### `sympy-1.14.0/sympy/plotting/series.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.921)
- **Top Global Matches:** file_cluster_4: 7.921, file_cluster_12: 8.235, file_cluster_16: 9.92
- **Magnitude:** 2691.94 | **LOC:** 2592 | **CtrlFlow:** 25.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **24**; blast radius 0.434; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (52.3%)
- **Documentation Coverage:** 66.3755% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sample` **(Many-Argument Workhorses)** (Impact: 59.1)
    * *Intent:* """ Samples recursively if three points are almost collinear. For depth < 6, points are added irresp...
  * `_adaptive_sampling_helper` **(Many-Argument Workhorses)** (Impact: 50.1)
    * *Intent:* """The adaptive sampling is done by recursively checking if three points are almost collinear. If th...
  * `sample` **(Many-Argument Workhorses)** (Impact: 40.5)
    * *Intent:* """ Samples recursively if three points are almost collinear. For depth < 6, points are added irresp...
  * `_get_raster_interval` **(Many-Argument Workhorses)** (Impact: 37.0)
    * *Intent:* """Uses interval math to adaptively mesh and obtain the plot"""
  * `_adaptive_sampling_helper` **(Many-Argument Workhorses)** (Impact: 36.7)
    * *Intent:* """The adaptive sampling is done by recursively checking if three points are almost collinear. If th...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 408 instances
* *State Mutation (weighted view):* 1404
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 329`, Structural Keywords (return/def/void/export) `structural_boundaries: 385`, Calls & Signatures With Arguments `args: 152`, Function Declarations `func_start: 144`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, State Mutation `state_mutation: 588`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 9`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 96`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 72`, Documentation Blocks `doc: 67`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.434
  * `Betweenness (structural):` 0.00293 | `Closeness (structural):` 0.155557
  * `Imports (Out-Degree: 26):` .intervalmath, collections.abc, sympy.calculus.util, sympy.concrete, sympy.core.containers, sympy.core.expr, sympy.core.function, sympy.core.relational...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `sympy-1.14.0/sympy/tensor/tests/test_index_methods.py` (PYTHON) | Magnitude: 112.28 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 168), Structural Keywords (return/def/void/export) (structural_boundaries: 77), State Mutation (state_mutation: 69), Variable Declarations (core_var_decl: 69)
- `sympy-1.14.0/sympy/physics/quantum/tests/test_qubit.py` (PYTHON) | Magnitude: 112.02 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 168), Structural Keywords (return/def/void/export) (structural_boundaries: 101), Variable Declarations (core_var_decl: 69), snake_case Names (design_snake_case: 69)
- `sympy-1.14.0/sympy/parsing/autolev/test-examples/pydy-example-repo/mass_spring_damper.py` (PYTHON) | Magnitude: 33.58 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Variable Declarations (core_var_decl: 20), snake_case Names (design_snake_case: 19), State Mutation (state_mutation: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 10)
- `sympy-1.14.0/sympy/polys/agca/tests/test_modules.py` (PYTHON) | Magnitude: 176.4 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 299), Structural Keywords (return/def/void/export) (structural_boundaries: 207), Defensive Checks (assert/try/guards) (safety: 177), State Mutation (state_mutation: 83)
- `sympy-1.14.0/sympy/functions/special/tests/test_zeta_functions.py` (PYTHON) | Magnitude: 83.14 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 195), Space Indentation (indent_spaces: 182), Defensive Checks (assert/try/guards) (safety: 144), Variable Declarations (core_var_decl: 25)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `sympy-1.14.0/sympy/assumptions/tests/test_matrices.py` (PYTHON) | Magnitude: 82.02 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 207), Structural Keywords (return/def/void/export) (structural_boundaries: 206), Defensive Checks (assert/try/guards) (safety: 166), Bitwise Operations (bitwise_ops: 26)
- `sympy-1.14.0/sympy/printing/tests/test_jscode.py` (PYTHON) | Magnitude: 166.76 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 279), Variable Declarations (core_var_decl: 120), Structural Keywords (return/def/void/export) (structural_boundaries: 111), snake_case Names (design_snake_case: 109)
- `sympy-1.14.0/sympy/printing/tests/test_codeprinter.py` (PYTHON) | Magnitude: 35.44 | Delta: **0.064** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 38), State Mutation (state_mutation: 17), Variable Declarations (core_var_decl: 12)
- `sympy-1.14.0/sympy/polys/tests/test_ring_series.py` (PYTHON) | Magnitude: 420.64 | Delta: **0.065** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 604), Structural Keywords (return/def/void/export) (structural_boundaries: 247), State Mutation (state_mutation: 233), Variable Declarations (core_var_decl: 230)
- `sympy-1.14.0/sympy/printing/tests/test_maple.py` (PYTHON) | Magnitude: 131.14 | Delta: **0.076** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 228), Structural Keywords (return/def/void/export) (structural_boundaries: 203), Defensive Checks (assert/try/guards) (safety: 151), Variable Declarations (core_var_decl: 55)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `sympy-1.14.0/sympy/printing/codeprinter.py` (PYTHON) | Magnitude: 737.8 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 460), Structural Keywords (return/def/void/export) (structural_boundaries: 191), State Mutation (state_mutation: 129), Variable Declarations (core_var_decl: 112)
- `sympy-1.14.0/sympy/assumptions/sathandlers.py` (PYTHON) | Magnitude: 148.64 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 100), Structural Keywords (return/def/void/export) (structural_boundaries: 57), Bitwise Operations (bitwise_ops: 38), State Mutation (state_mutation: 34)
- `sympy-1.14.0/sympy/printing/tests/test_smtlib.py` (PYTHON) | Magnitude: 163.7 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 401), Structural Keywords (return/def/void/export) (structural_boundaries: 222), Variable Declarations (core_var_decl: 136), snake_case Names (design_snake_case: 133)
- `sympy-1.14.0/sympy/stats/symbolic_probability.py` (PYTHON) | Magnitude: 569.66 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 319), Structural Keywords (return/def/void/export) (structural_boundaries: 172), Variable Declarations (core_var_decl: 112), snake_case Names (design_snake_case: 106)
- `sympy-1.14.0/sympy/simplify/tests/test_cse.py` (PYTHON) | Magnitude: 524.36 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 456), Structural Keywords (return/def/void/export) (structural_boundaries: 283), State Mutation (state_mutation: 207), Variable Declarations (core_var_decl: 204)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `sympy-1.14.0/sympy/physics/biomechanics/tests/test_activation.py` (PYTHON) | Magnitude: 161.66 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 290), Structural Keywords (return/def/void/export) (structural_boundaries: 203), Defensive Checks (assert/try/guards) (safety: 190), Test Assertions (test: 52)
- `sympy-1.14.0/sympy/stats/compound_rv.py` (PYTHON) | Magnitude: 212.54 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 138), Structural Keywords (return/def/void/export) (structural_boundaries: 85), Variable Declarations (core_var_decl: 41), snake_case Names (design_snake_case: 41)
- `sympy-1.14.0/sympy/physics/quantum/tests/test_represent.py` (PYTHON) | Magnitude: 94.36 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 84), Space Indentation (indent_spaces: 83), Variable Declarations (core_var_decl: 27), snake_case Names (design_snake_case: 22)
- `sympy-1.14.0/sympy/codegen/tests/test_applications.py` (PYTHON) | Magnitude: 26.36 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 25), Variable Declarations (core_var_decl: 15), snake_case Names (design_snake_case: 15)
- `sympy-1.14.0/sympy/combinatorics/tests/test_fp_groups.py` (PYTHON) | Magnitude: 116.9 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 182), Variable Declarations (core_var_decl: 67), Short Names (design_short_vars: 65), State Mutation (state_mutation: 64)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `sympy-1.14.0/sympy/printing/tests/test_rcode.py` (PYTHON) | Magnitude: 222.12 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 335), Structural Keywords (return/def/void/export) (structural_boundaries: 153), Variable Declarations (core_var_decl: 134), snake_case Names (design_snake_case: 122)
- `sympy-1.14.0/sympy/plotting/pygletplot/plot_object.py` (PYTHON) | Magnitude: 10.84 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Public / Exported Surface (api: 3), Calls & Signatures With Arguments (args: 2)
- `sympy-1.14.0/sympy/polys/tests/test_rootoftools.py` (PYTHON) | Magnitude: 258.3 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 446), Structural Keywords (return/def/void/export) (structural_boundaries: 309), Defensive Checks (assert/try/guards) (safety: 242), Variable Declarations (core_var_decl: 106)
- `sympy-1.14.0/sympy/physics/optics/tests/test_waves.py` (PYTHON) | Magnitude: 19.78 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 62), Space Indentation (indent_spaces: 61), Defensive Checks (assert/try/guards) (safety: 39), State Mutation (state_mutation: 13)
- `sympy-1.14.0/sympy/polys/domains/tests/test_domains.py` (PYTHON) | Magnitude: 534.36 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1075), Structural Keywords (return/def/void/export) (structural_boundaries: 894), Defensive Checks (assert/try/guards) (safety: 795), State Mutation (state_mutation: 159)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `sympy-1.14.0/sympy/physics/quantum/tests/test_density.py` (PYTHON) | Magnitude: 141.36 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 169), Structural Keywords (return/def/void/export) (structural_boundaries: 102), Variable Declarations (core_var_decl: 86), snake_case Names (design_snake_case: 85)
- `sympy-1.14.0/sympy/physics/mechanics/lagrange.py` (PYTHON) | Magnitude: 358.38 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 195), State Mutation (state_mutation: 88), Variable Declarations (core_var_decl: 61), snake_case Names (design_snake_case: 60)
- `sympy-1.14.0/sympy/codegen/rewriting.py` (PYTHON) | Magnitude: 169.68 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 97), Structural Keywords (return/def/void/export) (structural_boundaries: 61), State Mutation (state_mutation: 54), Variable Declarations (core_var_decl: 52)
- `sympy-1.14.0/sympy/vector/point.py` (PYTHON) | Magnitude: 95.58 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 28), State Mutation (state_mutation: 15), Branches & Conditionals (branch: 13)
- `sympy-1.14.0/sympy/physics/units/quantities.py` (PYTHON) | Magnitude: 114.08 | Delta: **0.058** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 82), Structural Keywords (return/def/void/export) (structural_boundaries: 49), State Mutation (state_mutation: 28), Variable Declarations (core_var_decl: 21)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `sympy-1.14.0/sympy/geometry/__init__.py` (PYTHON) | Magnitude: 17.48 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 18), Space Indentation (indent_spaces: 13), Imports & Includes (import: 9), Public / Exported Surface (api: 1)
- `sympy-1.14.0/sympy/ntheory/__init__.py` (PYTHON) | Magnitude: 18.02 | Delta: **0.062** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Imports & Includes (import: 11), Public / Exported Surface (api: 1)
- `sympy-1.14.0/sympy/combinatorics/__init__.py` (PYTHON) | Magnitude: 17.62 | Delta: **0.131** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 24), Space Indentation (indent_spaces: 17), Imports & Includes (import: 12), Public / Exported Surface (api: 1)
- `sympy-1.14.0/sympy/simplify/__init__.py` (PYTHON) | Magnitude: 17.62 | Delta: **0.131** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 24), Space Indentation (indent_spaces: 17), Imports & Includes (import: 12), Public / Exported Surface (api: 1)
- `sympy-1.14.0/sympy/series/__init__.py` (PYTHON) | Magnitude: 18.36 | Delta: **0.154** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 22), Imports & Includes (import: 11), Space Indentation (indent_spaces: 4), Variable Declarations (core_var_decl: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `sympy-1.14.0/sympy/liealgebras/tests/test_type_A.py` (PYTHON) | Magnitude: 6.02 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Space Indentation (indent_spaces: 13), Defensive Checks (assert/try/guards) (safety: 9), State Mutation (state_mutation: 3)
- `sympy-1.14.0/sympy/interactive/tests/test_interactive.py` (PYTHON) | Magnitude: 2.56 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 8), Space Indentation (indent_spaces: 6), Defensive Checks (assert/try/guards) (safety: 5), Calls & Signatures With Arguments (args: 1)
- `sympy-1.14.0/sympy/tensor/tests/test_printing.py` (PYTHON) | Magnitude: 5.72 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Space Indentation (indent_spaces: 8), Defensive Checks (assert/try/guards) (safety: 5), State Mutation (state_mutation: 3)
- `sympy-1.14.0/sympy/polys/__init__.py` (PYTHON) | Magnitude: 18.86 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 73), Structural Keywords (return/def/void/export) (structural_boundaries: 36), Imports & Includes (import: 18), Public / Exported Surface (api: 1)
- `sympy-1.14.0/sympy/liealgebras/tests/test_type_B.py` (PYTHON) | Magnitude: 6.02 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 13), Space Indentation (indent_spaces: 13), Defensive Checks (assert/try/guards) (safety: 8), State Mutation (state_mutation: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `sympy-1.14.0/sympy/functions/special/elliptic_integrals.py` (PYTHON) | Magnitude: 325.88 | Delta: **0.055** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 231), Structural Keywords (return/def/void/export) (structural_boundaries: 128), Branches & Conditionals (branch: 75), Variable Declarations (core_var_decl: 43)
- `sympy-1.14.0/sympy/matrices/expressions/matmul.py` (PYTHON) | Magnitude: 630.74 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 278), Structural Keywords (return/def/void/export) (structural_boundaries: 121), State Mutation (state_mutation: 118), Branches & Conditionals (branch: 100)
- `sympy-1.14.0/sympy/core/mul.py` (PYTHON) | Magnitude: 2849.86 | Delta: **0.09** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1329), Branches & Conditionals (branch: 527), State Mutation (state_mutation: 484), Structural Keywords (return/def/void/export) (structural_boundaries: 423)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `sympy-1.14.0/sympy/integrals/tests/test_quadrature.py` (PYTHON) | Magnitude: 360.74 | Delta: **0.078** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 509), Structural Keywords (return/def/void/export) (structural_boundaries: 136), Branches & Conditionals (branch: 116), Defensive Checks (assert/try/guards) (safety: 116)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `sympy-1.14.0/sympy/utilities/pkgdata.py` (PYTHON) | Magnitude: 24.18 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Variable Declarations (core_var_decl: 8), snake_case Names (design_snake_case: 8)
- `sympy-1.14.0/sympy/vector/tests/test_operators.py` (PYTHON) | Magnitude: 17.86 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 26), Space Indentation (indent_spaces: 20), Defensive Checks (assert/try/guards) (safety: 18), State Mutation (state_mutation: 8)
- `sympy-1.14.0/sympy/assumptions/handlers/sets.py` (PYTHON) | Magnitude: 658.68 | Delta: **0.092** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 418), Structural Keywords (return/def/void/export) (structural_boundaries: 248), Branches & Conditionals (branch: 163), Calls & Signatures With Arguments (args: 73)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `sympy-1.14.0/sympy/matrices/matrixbase.py` -> **Severity: 3.963** (Bridge: 0.0396 * Flux: 100.0%)
- `sympy-1.14.0/sympy/core/expr.py` -> **Severity: 3.302** (Bridge: 0.033 * Flux: 100.0%)
- `sympy-1.14.0/sympy/core/numbers.py` -> **Severity: 3.045** (Bridge: 0.0304 * Flux: 100.0%)
- `sympy-1.14.0/sympy/integrals/integrals.py` -> **Severity: 2.593** (Bridge: 0.0259 * Flux: 100.0%)
- `sympy-1.14.0/sympy/core/function.py` -> **Severity: 2.545** (Bridge: 0.0255 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `sympy-1.14.0/sympy/core/symbol.py` -> **Severity: 39.576** (Embedded: 0.4847 * Error Risk: 81.6515%)
- `sympy-1.14.0/sympy/core/function.py` -> **Severity: 35.669** (Embedded: 0.421 * Error Risk: 84.7216%)
- `sympy-1.14.0/sympy/utilities/iterables.py` -> **Severity: 35.403** (Embedded: 0.4136 * Error Risk: 85.5889%)
- `sympy-1.14.0/sympy/core/mul.py` -> **Severity: 34.607** (Embedded: 0.3864 * Error Risk: 89.5621%)
- `sympy-1.14.0/sympy/utilities/misc.py` -> **Severity: 34.117** (Embedded: 0.39 * Error Risk: 87.4887%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `sympy-1.14.0/sympy/core/sympify.py` -> **Severity: 2245.335** (Blast Radius: 28.577 * Doc Risk: 78.5714%)
- `sympy-1.14.0/sympy/core/numbers.py` -> **Severity: 2158.204** (Blast Radius: 24.375 * Doc Risk: 88.5417%)
- `sympy-1.14.0/sympy/utilities/exceptions.py` -> **Severity: 2155.661** (Blast Radius: 24.873 * Doc Risk: 86.6667%)
- `sympy-1.14.0/sympy/core/symbol.py` -> **Severity: 1595.078** (Blast Radius: 20.591 * Doc Risk: 77.4648%)
- `sympy-1.14.0/sympy/core/basic.py` -> **Severity: 1243.327** (Blast Radius: 27.251 * Doc Risk: 45.625%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 217 literal sites + 9 sites through wrappers = 226
- **`panics_and_aborts`:** 4750 literal sites + 38 sites through wrappers = 4788

- `array_derive` (function, panics_and_aborts, primitive): 22 call sites in 3 files -- `sympy-1.14.0/sympy/tensor/array/expressions/arrayexpr_derivatives.py`
- `cprint` (function, debug_prints, primitive): 9 call sites in 1 files -- `sympy-1.14.0/sympy/interactive/traversal.py`
- `_reduce_inequalities` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `sympy-1.14.0/sympy/stats/crv.py`
- `testf` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `sympy-1.14.0/sympy/core/tests/test_cache.py`
- `testf2` (function, panics_and_aborts, primitive): 3 call sites in 1 files -- `sympy-1.14.0/sympy/core/tests/test_cache.py`
- `gff` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `sympy-1.14.0/sympy/polys/polytools.py`
- `skip` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `sympy-1.14.0/sympy/testing/pytest.py`
- `dmp_gf_factor` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `sympy-1.14.0/sympy/polys/factortools.py`
- `dmp_gf_sqf_list` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `sympy-1.14.0/sympy/polys/sqfreetools.py`
- `dmp_gf_sqf_part` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `sympy-1.14.0/sympy/polys/sqfreetools.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 133272 call pairs -- scoped 60.4%, unique 0.0%, ambiguous 15.4%, external 24.2%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 133257 | 60.4% | 0.0% | 15.4% | 24.2% |
| html | 13 | 7.7% | 0.0% | 0.0% | 92.3% |
| shell | 2 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 1303 source files by call graph, 0 headers by include count, 322 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `sympy-1.14.0/sympy/core/containers.py` | 408 (+38 possible) | 1227 | 3376 |
| `sympy-1.14.0/sympy/core/numbers.py` | 389 (+28 possible) | 1567 | 1748 |
| `sympy-1.14.0/sympy/testing/pytest.py` | 370 (+14 possible) | 1659 | 1709 |
| `sympy-1.14.0/sympy/core/symbol.py` | 366 (+227 possible) | 1788 | 2841 |
| `sympy-1.14.0/sympy/core/function.py` | 255 (+74 possible) | 931 | 940 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| mpmath | 66 | 90 | 0 |
| pyglet | 13 | 18 | 0 |
| flint | 9 | 9 | 0 |
| scipy | 8 | 9 | 0 |
| gmpy2 | 5 | 5 | 0 |
| pymc | 4 | 4 | 0 |
| IPython | 3 | 9 | 0 |
| hypothesis | 3 | 3 | 0 |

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
