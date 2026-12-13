# ARCHITECTURAL_BRIEF: xmonad
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/xmonad/xmonad` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 54 analyzed artifact(s), 4127 LOC.
- **Load-bearing artifact:** `src/XMonad/StackSet.hs` -- 25 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/XMonad/Core.hs` -- pulls in 34 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/XMonad/Operations.hs` at magnitude 254.5 (structural weight, not risk).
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
| Total Artifacts | 63 |
| Analyzed Artifacts (Scanned) | 54 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 9 |
| Total LOC | 4127 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 85.7% |
| Dominant Lang | HASKELL |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3384 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.4741 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 7.4% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.5 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 2 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| HASKELL | 31 | 2999 | 57.4% |
| MARKDOWN | 10 | 0 | 18.5% |
| YAML | 8 | 516 | 14.8% |
| NIX | 1 | 91 | 1.9% |
| MAKEFILE | 1 | 8 | 1.9% |
| PLAINTEXT | 1 | 0 | 1.9% |
| HTML | 1 | 492 | 1.9% |
| SHELL | 1 | 21 | 1.9% |

## 4.1 SOURCE ENCODINGS
All 54 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 41%, Declarative / Non-Code 28%, State Mutators Files 15%, Large Core Modules (3) 9%, Callbacks & Closures Files 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 43 | 79.6% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 11 | 20.4% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 9*

**Composition by Extension & Reason:**
- `no_extension`: 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.patch`: 1x Excluded (Unsupported Extension: '.patch')
- `.yaml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.haskell-ci`: 1x Excluded (Unsupported Extension: '.haskell-ci')
- `.project`: 1x Excluded (Unsupported Extension: '.project')
- `.tex`: 1x Excluded (Unsupported Extension: '.tex')
- `.cabal`: 1x Excluded (Unsupported Extension: '.cabal')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 11.9 | 2.9 | 2.8 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 70.0 | 23.8 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 99.3 | 5.6 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 12.2 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 74.4 | 16.7 | 15.9 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 14.6 | 0.3 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 89.6 | 5.8 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 8.8 | 0.4 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 43.0 | 14.3 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 53 | 9 | 2 | `src/XMonad/Operations.hs` |
| cleanup | 4 | 2 | 0 | `src/XMonad/Core.hs` |
| guards | 64 | 15 | 3 | `src/XMonad/Core.hs` |
| danger | 40 | 19 | 3 | `src/XMonad/Core.hs` |
| concurrency | 1 | 1 | 0 | `.github/workflows/haskell-ci.yml` |
| connectivity | 120 | 32 | 3 | `man/xmonad.1.html` |
| io | 56 | 9 | 2 | `man/xmonad.1.html` |
| crypto | 0 | 0 | 0 | - |
| ipc | 1 | 1 | 0 | `src/XMonad/Core.hs` |
| time | 0 | 0 | 0 | - |
| serialization | 0 | 0 | 0 | - |
| regex | 1 | 1 | 0 | `util/hpcReport.sh` |
| events | 11 | 6 | 1 | `src/XMonad/Core.hs` |
| tests | 270 | 19 | 11 | `tests/Properties.hs` |
| docs | 314 | 20 | 19 | `src/XMonad/Core.hs` |
| debt | 45 | 14 | 1 | `.github/workflows/haskell-ci.yml` |
| mutation | 859 | 36 | 39 | `src/XMonad/Operations.hs` |
| dead_code | 5 | 5 | 0 | `Main.hs` |
| credential | 4 | 1 | 0 | `.github/workflows/haskell-ci.yml` |
| threat | 0 | 0 | 0 | - |
| ml_ai | 2 | 2 | 0 | `tests/Properties.hs` |
| ui | 25 | 1 | 0 | `man/xmonad.1.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `man/xmonad.1.html` (Hits: 26)
- `.github/workflows/haskell-ci.yml` (Hits: 11)
- `src/XMonad/Core.hs` (Hits: 7)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **StackSet.hs** (`src/XMonad/StackSet.hs`) — 25 inbound connections
2. **Instances.hs** (`tests/Instances.hs`) — 15 inbound connections
3. **Utils.hs** (`tests/Utils.hs`) — 12 inbound connections
4. **Core.hs** (`src/XMonad/Core.hs`) — 8 inbound connections
5. **Layout.hs** (`src/XMonad/Layout.hs`) — 7 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **Core.hs** (`src/XMonad/Core.hs`) — 34 outbound dependencies
2. **Main.hs** (`src/XMonad/Main.hs`) — 29 outbound dependencies
3. **Operations.hs** (`src/XMonad/Operations.hs`) — 23 outbound dependencies
4. **Properties.hs** (`tests/Properties.hs`) — 21 outbound dependencies
5. **Config.hs** (`src/XMonad/Config.hs`) — 12 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `handle` **(Compute Cores)** (@ `src/XMonad/Main.hs`) -> Impact: **40.7** | LOC: 136
  * *Intent:* -- --------------------------------------------------------------------- -- | Event handler. Map X events onto calls into Operations.hs, which -- modi...
- `compile` **(Defensive Guards)** (@ `src/XMonad/Core.hs`) -> Impact: **25.2** | LOC: 88
  * *Intent:* -- | Compile the configuration.
- `Unknown_Block` **(Callbacks & Closures)** (@ `src/XMonad/ManageHook.hs`) -> Impact: **15.9** | LOC: 76
  * *Intent:* -- | @p --> x@. If @p@ returns 'True', execute the 'ManageHook'. -- -- > (-->) :: Monoid m => Query Bool -> Query m -> Query m -- a simpler type
- `recompile` **(Compute Cores)** (@ `src/XMonad/Core.hs`) -> Impact: **12.9** | LOC: 15
  * *Intent:* -- * the xmonad executable is older than @xmonad.hs@ or any file in -- the @lib@ directory (under the configuration directory) -- -- * custom @build@ ...
- `handleMessage` **(Defensive Guards)** (@ `src/XMonad/Layout.hs`) -> Impact: **11.8** | LOC: 39
- `floatLocation` **(Type Conversions)** (@ `src/XMonad/Operations.hs`) -> Impact: **11.8** | LOC: 38
  * *Intent:* ------------------------------------------------------------------------ -- Floating layer support -- | Given a window, find the screen it is located ...
- `allBindings` **(Compute Cores)** (@ `util/GenerateManpage.hs`) -> Impact: **11.1** | LOC: 24
- `launch` **(Many-Argument Workhorses)** (@ `src/XMonad/Main.hs`) -> Impact: **10.7** | LOC: 111
  * *Intent:* -- -- * Therefore doesn't know how to restart a running xmonad. -- -- * Does not compile your configuration file since it assumes it's -- actually run...
- `shouldCompile` **(Defensive Guards)** (@ `src/XMonad/Core.hs`) -> Impact: **10.0** | LOC: 26
  * *Intent:* -- | Should we recompile xmonad configuration? Is it newer than the compiled -- binary?
- `view` **(Compute Cores)** (@ `src/XMonad/StackSet.hs`) -> Impact: **9.5** | LOC: 16
  * *Intent:* -- | -- /O(w)/. Set focus to the workspace with index \'i\'. -- If the index is out of range, return the original 'StackSet'. -- -- Xinerama: If the w...

*Function archetypes referenced above:*
  * **Callbacks & Closures**: built around closures/callbacks (handlers, async continuations)
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting
  * **Type Conversions**: cast- and conversion-heavy function

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src/XMonad` | 7 | 872.34 | 5.51% | 12.07% |
| `man` | 6 | 258.29 | 2.24% | 1.67% |
| `tests/Properties` | 13 | 161.54 | 1.73% | 0.0% |
| `.github/workflows` | 6 | 106.68 | 2.43% | 1.68% |
| `__monolith__` | 10 | 94.86 | 0.0% | 3.78% |
| `util` | 2 | 50.38 | 9.25% | 49.67% |
| `tests` | 4 | 48.98 | 1.82% | 0.0% |
| `tests/Properties/Layout` | 2 | 34.2 | 5.3% | 0.0% |
| `.github` | 3 | 17.2 | 0.0% | 0.0% |
| `src` | 1 | 16.5 | 0.0% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `util/GenerateManpage.hs` -> **99.3307%** Exposure
- `src/XMonad/ManageHook.hs` -> **47.985%** Exposure
- `Main.hs` -> **37.7541%** Exposure
- `src/XMonad/Main.hs` -> **14.267%** Exposure
- `src/XMonad/Core.hs` -> **11.6726%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `src/XMonad/StackSet.hs` -> **89.6084%** Exposure
- `util/hpcReport.sh` -> **79.3471%** Exposure
- `src/XMonad/Main.hs` -> **27.159%** Exposure
- `src/XMonad.hs` -> **16.7982%** Exposure
- `src/XMonad/Operations.hs` -> **14.7149%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `Main.hs` -> **1** Orphaned Functions | **0** Duplicates
- `tests/Properties.hs` -> **1** Orphaned Functions | **0** Duplicates
- `util/GenerateManpage.hs` -> **1** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `1` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `279` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/XMonad/Operations.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.056)
- **Top Global Matches:** file_cluster_10: 7.056, file_cluster_15: 7.879, file_cluster_0: 8.794
- **Magnitude:** 254.5 | **LOC:** 900 | **CtrlFlow:** 9.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **23**; blast radius 258.718; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (58.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.1%)
- **Documentation Coverage:** 11.7647% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `floatLocation` **(Type Conversions)** (Impact: 11.8)
    * *Intent:* ------------------------------------------------------------------------ -- Floating layer support -...
  * `setButtonGrab` **(Callbacks & Closures)** (Impact: 9.2)
    * *Intent:* -- --------------------------------------------------------------------- -- | Tell whether or not to...
  * `focus` **(Callbacks & Closures)** (Impact: 9.1)
    * *Intent:* -- | Set focus explicitly to window 'w' if it is managed by us, or root. -- This happens if X notice...
  * `applyAspectHint` **(Compute Cores)** (Impact: 9.0)
    * *Intent:* -- | Reduce the dimensions so their aspect ratio falls between the two given aspect ratios.
  * `setFocusX` **(Callbacks & Closures)** (Impact: 8.7)
    * *Intent:* -- | Call X to set the keyboard focus details.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 9
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 36`, Structural Keywords (return/def/void/export) `structural_boundaries: 116`, Calls & Signatures With Arguments `args: 135`, Function Declarations `func_start: 80`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 7`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 18`, Imports & Includes `import: 23`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 65`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 258.718
  * `Betweenness (structural):` 0.005322 | `Closeness (structural):` 0.292654
  * `Imports (Out-Degree: 3):` Control.Arrow, Control.Exception, Control.Monad, Control.Monad.Fix, Control.Monad.Reader, Control.Monad.State, Data.Bits, Data.Function...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `src/XMonad/Core.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.331)
- **Top Global Matches:** file_cluster_0: 7.331, file_cluster_10: 8.717, file_cluster_15: 8.87
- **Magnitude:** 219.2 | **LOC:** 897 | **CtrlFlow:** 8.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **34**; blast radius 124.31; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (58.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.5%)
- **Documentation Coverage:** 38.0435% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compile` **(Defensive Guards)** (Impact: 25.2)
    * *Intent:* -- | Compile the configuration.
  * `recompile` **(Compute Cores)** (Impact: 12.9)
    * *Intent:* -- * the xmonad executable is older than @xmonad.hs@ or any file in -- the @lib@ directory (under th...
  * `shouldCompile` **(Defensive Guards)** (Impact: 10.0)
    * *Intent:* -- | Should we recompile xmonad configuration? Is it newer than the compiled -- binary?
  * `detectCompile` **(Compute Cores)** (Impact: 8.6)
    * *Intent:* -- | Detect compilation method by looking for known file names in xmonad -- configuration directory.
  * `ifM` **(Generic / Templated Code)** (Impact: 6.1)
    * *Intent:* -- --------------------------------------------------------------------- -- General utilities -- | I...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 111`, Calls & Signatures With Arguments `args: 94`, Function Declarations `func_start: 84`, Class / Struct Declarations `class_start: 21`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 3`, TODO / Stub Markers `planned_debt: 5`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 15`, Imports & Includes `import: 35`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Documentation Blocks `doc: 104`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 124.31
  * `Betweenness (structural):` 0.000605 | `Closeness (structural):` 0.233131
  * `Imports (Out-Degree: 2):` Control.Applicative, Control.Exception, Control.Monad, Control.Monad.Fail, Control.Monad.Fix, Control.Monad.Reader, Control.Monad.State, Data.Char...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `man/xmonad.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.04)
- **Top Global Matches:** file_cluster_2: 3.04, file_cluster_10: 4.896, file_cluster_17: 5.058
- **Magnitude:** 190.01 | **LOC:** 335 | **CtrlFlow:** 2.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 4.661; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (4.9%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2`, Structural Keywords (return/def/void/export) `structural_boundaries: 1`, Calls & Signatures With Arguments `args: 6`, Function Declarations `func_start: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`
* *Architecture:* Imports & Includes `import: 5`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.661
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` Data.Map, Data.Monoid, System.Exit, XMonad, XMonad.StackSet
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/XMonad/StackSet.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.057)
- **Top Global Matches:** file_cluster_0: 6.057, file_cluster_15: 8.653, file_cluster_12: 8.893
- **Magnitude:** 182.24 | **LOC:** 590 | **CtrlFlow:** 9.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **25** in-repo importer(s); it depends on **7**; blast radius 228.458; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (89.6%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (74.4%), Guard Balance (formerly Safety Score) (52.5%)
- **Documentation Coverage:** 27.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `view` **(Compute Cores)** (Impact: 9.5)
    * *Intent:* -- | -- /O(w)/. Set focus to the workspace with index \'i\'. -- If the index is out of range, return...
  * `greedyView` **(Generic / Templated Code)** (Impact: 7.4)
    * *Intent:* -- 'Catch'ing this might be hard. Relies on monotonically increasing -- workspace tags defined in 'n...
  * `renameTag` **(Generic / Templated Code)** (Impact: 6.2)
    * *Intent:* -- | Rename a given tag if present in the 'StackSet'.
  * `shiftWin` **(Generic / Templated Code)** (Impact: 6.2)
    * *Intent:* -- | /O(n)/. shiftWin. Searches for the specified window 'w' on all workspaces -- of the stackSet an...
  * `filter` **(Compute Cores)** (Impact: 5.5)
    * *Intent:* -- | -- /O(n)/. 'filter p s' returns the elements of 's' such that 'p' evaluates to -- 'True'. Order...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 23
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 62`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 15`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 54`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 228.458
  * `Betweenness (structural):` 0.009434 | `Closeness (structural):` 0.474301
  * `Imports (Out-Degree: 1):` Control.Applicative.Backwards, Data.Foldable, Data.List, Data.List.NonEmpty, Data.Map, Data.Maybe, Prelude
  * `Imported By (In-Degree: 25):` (Excluded from Brief to save tokens)

### `src/XMonad/Main.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.308)
- **Top Global Matches:** file_cluster_4: 7.308, file_cluster_15: 9.09, file_cluster_10: 10.387
- **Magnitude:** 102.86 | **LOC:** 465 | **CtrlFlow:** 10.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **29**; blast radius 7.864; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.7%), Mutation Surface (formerly State Flux) (27.2%)
- **Documentation Coverage:** 72.2222% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handle` **(Compute Cores)** (Impact: 40.7)
    * *Intent:* -- --------------------------------------------------------------------- -- | Event handler. Map X e...
  * `launch` **(Many-Argument Workhorses)** (Impact: 10.7)
    * *Intent:* -- -- * Therefore doesn't know how to restart a running xmonad. -- -- * Does not compile your config...
  * `scan` **(Defensive Guards)** (Impact: 7.8)
    * *Intent:* -- --------------------------------------------------------------------- -- IO stuff. Doesn't requir...
  * `ok` **(Compute Cores)** (Impact: 6.1)
    * *Intent:* -- TODO: scan for windows that are either 'IsViewable' or where WM_STATE == -- Iconic
  * `xmonad` **(Parameter Forwarders)** (Impact: 4.1)
    * *Intent:* ------------------------------------------------------------------------ -- | -- | The entry point i...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 3 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 10
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 65`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 19`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 4`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 1`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.864
  * `Betweenness (structural):` 0.000968 | `Closeness (structural):` 0.042453
  * `Imports (Out-Degree: 4):` Control.Exception, Control.Monad, Control.Monad.Reader, Control.Monad.State, Data.Bits, Data.Foldable, Data.List, Data.Map...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `.github/workflows/haskell-ci.yml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.326)
- **Top Global Matches:** file_cluster_2: 6.326, file_cluster_15: 7.629, file_cluster_17: 7.798
- **Magnitude:** 65.86 | **LOC:** 342 | **CtrlFlow:** 6.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 4.661; role: Isolated/Orphan
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Concurrency Surface (formerly Concurrency) (14.6%)
- **Documentation Coverage:** 96.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `hackage upload (candidate)` **(I/O & Config Routines)** (Impact: 5.5)
  * `Install GHC (GHCup)` **(I/O & Config Routines)** (Impact: 4.7)
  * `hackage upload (release)` **(I/O & Config Routines)** (Impact: 4.5)
  * `versions` **(I/O & Config Routines)** (Impact: 4.2)
  * `haddock for hackage` **(I/O & Config Routines)** (Impact: 4.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 4`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 5`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 4.661
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` restore@v6, save@v6, checkout@v7, upload-artifact@v7, buildpack-deps:noble
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/XMonad/Layout.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 6.528)
- **Top Global Matches:** file_cluster_15: 6.528, file_cluster_0: 7.303, file_cluster_13: 7.852
- **Magnitude:** 63.54 | **LOC:** 259 | **CtrlFlow:** 12.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **7**; blast radius 90.042; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (34.6%), Debt Markers (formerly Tech Debt) (10.6%)
- **Documentation Coverage:** 69.2308% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handleMessage` **(Defensive Guards)** (Impact: 11.8)
  * `tile` **(Compute Cores)** (Impact: 9.4)
    * *Intent:* -- | Compute the positions for windows using the default two-pane tiling -- algorithm. -- -- The scr...
  * `pureLayout` **(Compute Cores)** (Impact: 8.3)
  * `choose` **(Defensive Guards)** (Impact: 5.1)
    * *Intent:* -- | A smart constructor that takes some potential modifications, returns a -- new structure if any ...
  * `Unknown_Block` **(State Mutators)** (Impact: 3.5)
    * *Intent:* -- | The layout choice combinator
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 12`, Structural Keywords (return/def/void/export) `structural_boundaries: 48`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 22`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 90.042
  * `Betweenness (structural):` 0.0026 | `Closeness (structural):` 0.280709
  * `Imports (Out-Degree: 2):` Control.Arrow, Control.Monad, Data.Maybe, Graphics.X11, Graphics.X11.Xlib.Extras, XMonad.Core, XMonad.StackSet
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `man/xmonad.1.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.961)
- **Top Global Matches:** file_cluster_2: 5.961, file_cluster_13: 6.36, file_cluster_17: 7.244
- **Magnitude:** 49.64 | **LOC:** 496 | **CtrlFlow:** 1.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (10.8%), Debt Markers (formerly Tech Debt) (10.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `media` **(I/O & Config Routines)** (Impact: 2.9)
  * `media` **(I/O & Config Routines)** (Impact: 2.5)
  * `media` **(I/O & Config Routines)** (Impact: 2.2)
  * `media` **(I/O & Config Routines)** (Impact: 2.1)
  * `media` **(I/O & Config Routines)** (Impact: 2.1)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 6`, Structural Keywords (return/def/void/export) `structural_boundaries: 131`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 58`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 26`, Public / Exported Surface `api: 28`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 4.661
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `util/GenerateManpage.hs` (HASKELL | Tier 0)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.183)
- **Top Global Matches:** file_cluster_0: 7.183, file_cluster_11: 7.523, file_cluster_15: 7.639
- **Magnitude:** 38.36 | **LOC:** 74 | **CtrlFlow:** 21.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 4.661; role: Isolated/Orphan
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (99.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (7.2%), Test Surface (formerly Verification) (2.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `allBindings` **(Compute Cores)** (Impact: 11.1)
  * `replace` **(Generic / Templated Code)** (Impact: 6.1)
  * `parseKeys` **(Compute Cores)** (Impact: 4.6)
  * `parseLine` **(State Mutators)** (Impact: 4.5)
  * `parseKey` **(State Mutators)** (Impact: 4.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 8`, Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 13`
* *Risk/State:* FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 2`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 4.661
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` Data.Char, Data.List
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/XMonad/ManageHook.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.805)
- **Top Global Matches:** file_cluster_0: 8.805, file_cluster_10: 9.716, file_cluster_15: 11.509
- **Magnitude:** 36.14 | **LOC:** 126 | **CtrlFlow:** 9.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **9**; blast radius 7.167; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (49.0%), Debt Markers (formerly Tech Debt) (48.0%), Complexity Load (formerly Cognitive Load) (4.0%)
- **Documentation Coverage:** 14.2857% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Unknown_Block` **(Callbacks & Closures)** (Impact: 15.9)
    * *Intent:* -- | @p --> x@. If @p@ returns 'True', execute the 'ManageHook'. -- -- > (-->) :: Monoid m => Query ...
  * `getStringProperty` **(Type Conversions)** (Impact: 2.2)
  * `Unknown_Block` **(Generic / Templated Code)** (Impact: 1.8)
    * *Intent:* -- | Infix 'mappend'. Compose two 'ManageHook' from right to left.
  * `liftX` **(State Mutators)** (Impact: 1.5)
    * *Intent:* -- | Lift an 'X' action to a 'Query'.
  * `composeAll` **(Generic / Templated Code)** (Impact: 1.5)
    * *Intent:* -- | Compose the list of 'ManageHook's.
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 6`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 19`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 7.167
  * `Betweenness (structural):` 6e-05 | `Closeness (structural):` 0.058962
  * `Imports (Out-Degree: 3):` Control.Exception, Control.Monad.Reader, Data.Maybe, Data.Monoid, Graphics.X11.Xlib, Graphics.X11.Xlib.Extras, XMonad.Core, XMonad.Operations...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `TUTORIAL.md` (MARKDOWN | Tier 1)
- **Global Archetype:** `Static: Literature & Documentation` (Centroid distance: N/A)
- **Magnitude:** 26.62 | **LOC:** 1331 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 9.465; role: Pure Producer (Foundation)
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 9.465
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.025157
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tests/Properties/Layout/Tall.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.129)
- **Top Global Matches:** file_cluster_12: 6.129, file_cluster_2: 6.301, file_cluster_10: 6.506
- **Magnitude:** 17.76 | **LOC:** 141 | **CtrlFlow:** 33.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 4.894; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.4%), Connectivity (formerly Api Exposure) (15.9%), Complexity Load (formerly Cognitive Load) (7.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 10`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 11`
* *Defense:* Test Assertions `test: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.894
  * `Betweenness (structural):` 0.000302 | `Closeness (structural):` 0.018868
  * `Imports (Out-Degree: 5):` Control.Applicative, Data.List, Data.Maybe, Data.Ratio, Graphics.X11.Xlib.Types, Instances, Test.QuickCheck, Utils...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tests/Properties/StackSet.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.308)
- **Top Global Matches:** file_cluster_12: 6.308, file_cluster_7: 6.687, file_cluster_5: 8.718
- **Magnitude:** 17.34 | **LOC:** 136 | **CtrlFlow:** 7.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 4.894; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (38.7%), Connectivity (formerly Api Exposure) (16.0%), Dead Code Surface (formerly Dead Code) (8.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 6`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Test Assertions `test: 20`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.894
  * `Betweenness (structural):` 3e-05 | `Closeness (structural):` 0.018868
  * `Imports (Out-Degree: 3):` Data.List, Data.Maybe, Instances, Test.QuickCheck, Utils, XMonad.StackSet
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tests/Properties/Screen.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 6.273)
- **Top Global Matches:** file_cluster_10: 6.273, file_cluster_13: 7.328, file_cluster_17: 7.77
- **Magnitude:** 16.98 | **LOC:** 73 | **CtrlFlow:** 10.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 4.894; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (18.3%), Complexity Load (formerly Cognitive Load) (3.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1`, Structural Keywords (return/def/void/export) `structural_boundaries: 11`, Calls & Signatures With Arguments `args: 8`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 9`
* *Defense:* Test Assertions `test: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 4.894
  * `Betweenness (structural):` 0.000302 | `Closeness (structural):` 0.018868
  * `Imports (Out-Degree: 5):` Control.Applicative, Graphics.X11, Graphics.X11.Xlib.Types, Instances, Test.QuickCheck, Utils, XMonad.Layout, XMonad.Operations...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tests/Properties/Focus.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 6.0)
- **Top Global Matches:** file_cluster_7: 6.0, file_cluster_12: 6.934, file_cluster_5: 8.471
- **Magnitude:** 16.88 | **LOC:** 75 | **CtrlFlow:** 6.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 4.894; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (38.8%), Connectivity (formerly Api Exposure) (18.2%), Complexity Load (formerly Cognitive Load) (3.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Test Assertions `test: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.894
  * `Betweenness (structural):` 3e-05 | `Closeness (structural):` 0.018868
  * `Imports (Out-Degree: 3):` Data.Maybe, Instances, Test.QuickCheck, Utils, XMonad.StackSet
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `flake.nix` (NIX | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.118)
- **Top Global Matches:** file_cluster_2: 2.118, file_cluster_17: 5.013, file_cluster_13: 6.259
- **Magnitude:** 16.82 | **LOC:** 94 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 4.661
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/Properties/Shift.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 5.462)
- **Top Global Matches:** file_cluster_10: 5.462, file_cluster_13: 5.694, file_cluster_17: 5.93
- **Magnitude:** 16.78 | **LOC:** 71 | **CtrlFlow:** 10.3% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 4.894; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (18.5%), Complexity Load (formerly Cognitive Load) (3.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 9`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Test Assertions `test: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.894
  * `Betweenness (structural):` 3e-05 | `Closeness (structural):` 0.018868
  * `Imports (Out-Degree: 3):` Data.List, Instances, Test.QuickCheck, Utils, XMonad.StackSet
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tests/Properties/Delete.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 5.817)
- **Top Global Matches:** file_cluster_7: 5.817, file_cluster_12: 7.294, file_cluster_5: 8.538
- **Magnitude:** 16.76 | **LOC:** 71 | **CtrlFlow:** 10.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 4.894; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.0%), Connectivity (formerly Api Exposure) (18.5%), Complexity Load (formerly Cognitive Load) (3.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Test Assertions `test: 7`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.894
  * `Betweenness (structural):` 3e-05 | `Closeness (structural):` 0.018868
  * `Imports (Out-Degree: 3):` Instances, Test.QuickCheck, Utils, XMonad.StackSet
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tests/Properties/Insert.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 6.608)
- **Top Global Matches:** file_cluster_7: 6.608, file_cluster_12: 7.013, file_cluster_5: 8.753
- **Magnitude:** 16.56 | **LOC:** 53 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 4.894; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.4%), Connectivity (formerly Api Exposure) (19.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 5`
* *Defense:* Test Assertions `test: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.894
  * `Betweenness (structural):` 3e-05 | `Closeness (structural):` 0.018868
  * `Imports (Out-Degree: 3):` Data.List, Instances, Test.QuickCheck, Utils, XMonad.StackSet
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tests/Properties/Floating.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 4.689)
- **Top Global Matches:** file_cluster_13: 4.689, file_cluster_17: 5.112, file_cluster_2: 5.271
- **Magnitude:** 16.54 | **LOC:** 37 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 4.894; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (20.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 13`, Calls & Signatures With Arguments `args: 3`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 4`
* *Defense:* Test Assertions `test: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.894
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.018868
  * `Imports (Out-Degree: 2):` Data.Map, Instances, Test.QuickCheck, XMonad.StackSet
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/XMonad.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 6.24)
- **Top Global Matches:** file_cluster_2: 6.24, file_cluster_17: 6.622, file_cluster_13: 7.129
- **Magnitude:** 16.5 | **LOC:** 48 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **11**; blast radius 8.623; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (16.8%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 10`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Imports & Includes `import: 11`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.623
  * `Betweenness (structural):` 0.003266 | `Closeness (structural):` 0.037736
  * `Imports (Out-Degree: 6):` Control.Monad.Reader, Control.Monad.State, Data.Bits, Graphics.X11, Graphics.X11.Xlib.Extras, XMonad.Config, XMonad.Core, XMonad.Layout...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `tests/Properties/Layout/Full.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 6.74)
- **Top Global Matches:** file_cluster_7: 6.74, file_cluster_14: 7.476, file_cluster_5: 10.396
- **Magnitude:** 16.44 | **LOC:** 35 | **CtrlFlow:** 9.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 4.894; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (70.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (20.1%), Complexity Load (formerly Cognitive Load) (2.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 4`, Calls & Signatures With Arguments `args: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 6`
* *Defense:* Test Assertions `test: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.894
  * `Betweenness (structural):` 0.000272 | `Closeness (structural):` 0.018868
  * `Imports (Out-Degree: 4):` Data.Maybe, Instances, Test.QuickCheck, XMonad.Core, XMonad.Layout, XMonad.StackSet
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tests/Properties/Swap.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.209)
- **Top Global Matches:** file_cluster_13: 6.209, file_cluster_17: 6.424, file_cluster_2: 7.105
- **Magnitude:** 16.38 | **LOC:** 48 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 4.894; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (20.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 4`, Calls & Signatures With Arguments `args: 11`
* *Risk/State:* TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 4`
* *Defense:* Test Assertions `test: 12`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.894
  * `Betweenness (structural):` 3e-05 | `Closeness (structural):` 0.018868
  * `Imports (Out-Degree: 3):` Instances, Test.QuickCheck, Utils, XMonad.StackSet
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `.github/workflows/hlint.yaml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.822)
- **Top Global Matches:** file_cluster_2: 2.822, file_cluster_17: 4.052, file_cluster_13: 5.08
- **Magnitude:** 16.36 | **LOC:** 23 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 4.661; role: Isolated/Orphan
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (3.5%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 3`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 4.661
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` checkout@v7, hlint-run@v2, hlint-setup@v2
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `stack.yaml` (YAML | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.101)
- **Top Global Matches:** file_cluster_2: 2.101, file_cluster_17: 4.93, file_cluster_13: 6.263
- **Magnitude:** 15.24 | **LOC:** 16 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 4.661
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

*No file sits within 2% of a second archetype -- no mixed-responsibility candidates.*

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `src/XMonad/Operations.hs` -> **github-actions[bot]** (100.0% isolated ownership) | Magnitude: 254.5
- `src/XMonad/Core.hs` -> **github-actions[bot]** (100.0% isolated ownership) | Magnitude: 219.2
- `man/xmonad.hs` -> **github-actions[bot]** (100.0% isolated ownership) | Magnitude: 190.01
- `src/XMonad/StackSet.hs` -> **github-actions[bot]** (100.0% isolated ownership) | Magnitude: 182.24
- `src/XMonad/Main.hs` -> **github-actions[bot]** (100.0% isolated ownership) | Magnitude: 102.86

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/XMonad/StackSet.hs` -> **Severity: 0.845** (Bridge: 0.0094 * Flux: 89.6084%)
- `src/XMonad/Operations.hs` -> **Severity: 0.078** (Bridge: 0.0053 * Flux: 14.7149%)
- `src/XMonad.hs` -> **Severity: 0.055** (Bridge: 0.0033 * Flux: 16.7982%)
- `src/XMonad/Main.hs` -> **Severity: 0.026** (Bridge: 0.001 * Flux: 27.159%)
- `src/XMonad/Core.hs` -> **Severity: 0.006** (Bridge: 0.0006 * Flux: 10.2346%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/XMonad/StackSet.hs` -> **Severity: 24.91** (Embedded: 0.4743 * Error Risk: 52.5204%)
- `src/XMonad/Operations.hs` -> **Severity: 14.078** (Embedded: 0.2927 * Error Risk: 48.1044%)
- `src/XMonad/Core.hs` -> **Severity: 10.849** (Embedded: 0.2331 * Error Risk: 46.5377%)
- `src/XMonad/Config.hs` -> **Severity: 2.568** (Embedded: 0.0503 * Error Risk: 51.0343%)
- `src/XMonad/Main.hs` -> **Severity: 2.109** (Embedded: 0.0425 * Error Risk: 49.67%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/XMonad/Layout.hs` -> **Severity: 6233.68** (Blast Radius: 90.042 * Doc Risk: 69.2308%)
- `src/XMonad/StackSet.hs` -> **Severity: 6168.366** (Blast Radius: 228.458 * Doc Risk: 27.0%)
- `src/XMonad/Core.hs` -> **Severity: 4729.187** (Blast Radius: 124.31 * Doc Risk: 38.0435%)
- `src/XMonad/Operations.hs` -> **Severity: 3043.74** (Blast Radius: 258.718 * Doc Risk: 11.7647%)
- `tests/Instances.hs` -> **Severity: 2423.9** (Blast Radius: 24.239 * Doc Risk: 100.0%)

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 1157 call pairs -- scoped 34.3%, unique 0.5%, ambiguous 0.3%, external 64.8%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| haskell | 1153 | 34.4% | 0.5% | 0.3% | 64.7% |
| shell | 4 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 24 source files by call graph, 0 headers by include count, 30 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/XMonad/StackSet.hs` | 8 (+1 possible) | 30 | 62 |
| `src/XMonad/Core.hs` | 5 | 45 | 45 |
| `src/XMonad/Operations.hs` | 5 | 7 | 22 |
| `src/XMonad/Config.hs` | 1 | 1 | 1 |
| `src/XMonad/Layout.hs` | 1 (+2 possible) | 2 | 0 |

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
