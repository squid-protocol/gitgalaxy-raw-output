# ARCHITECTURAL_BRIEF: aeson
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/haskell/aeson` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 159 analyzed artifact(s), 17473 LOC.
- **Load-bearing artifact:** `src/Data/Aeson.hs` -- 53 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/Data/Aeson/Types/FromJSON.hs` -- pulls in 74 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/Data/Aeson/Internal/Unescape.hs` at magnitude 882.78 (structural weight, not risk).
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
| Total Artifacts | 1205 |
| Analyzed Artifacts (Scanned) | 159 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 1046 |
| Total LOC | 17473 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 13.2% |
| Dominant Lang | HASKELL |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3369 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2457 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 20.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.9519 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 3 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| HASKELL | 130 | 16967 | 81.8% |
| JSON | 14 | 109 | 8.8% |
| MARKDOWN | 6 | 0 | 3.8% |
| YAML | 5 | 356 | 3.1% |
| SHELL | 3 | 39 | 1.9% |
| MAKEFILE | 1 | 2 | 0.6% |

## 4.1 SOURCE ENCODINGS
All 159 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** State Mutators Files 35%, Data / Markup / Trivial 18%, Declarative / Non-Code 18%, Large Core Modules (3) 6%, Large Core Modules (2) 5%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 143 | 89.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Minified & Vendor Opaque Mass | 10 | 6.3% |
| Static: Literature & Documentation | 6 | 3.8% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 1046*

**Composition by Extension & Reason:**
- `.json`: 340x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Massive Static Asset Blob: 4322 LOC), 1x Excluded (Static Asset Blob without Intent: 1541 LOC)
- `.tok`: 340x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.ttok`: 219x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.txt`: 122x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `no_extension`: 11x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.cabal`: 6x Excluded (Unsupported Extension: '.cabal')
- `.expected`: 3x Excluded (Unsupported Extension: '.expected')
- `.yaml`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.haskell-ci`: 1x Excluded (Unsupported Extension: '.haskell-ci')
- `.project`: 1x Excluded (Unsupported Extension: '.project')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 43.2 | 3.4 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 80.0 | 8.3 | 0.0 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 92.0 | 4.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 12.5 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 15.0 | 9.6 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 14.6 | 0.1 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 76.9 | 1.5 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 98.4 | 1.5 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 50.0 | 46.7 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 58.3 | 86.2 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 284 | 25 | 1 | `src/Data/Aeson/Internal/Unescape.hs` |
| cleanup | 0 | 0 | 0 | - |
| guards | 232 | 103 | 3 | `src/Data/Aeson/Decoding/ByteString.hs` |
| danger | 152 | 24 | 2 | `benchmarks/bench/CompareWithJSON.hs` |
| concurrency | 6 | 2 | 0 | `src/Data/Aeson/Internal/TH.hs` |
| connectivity | 1807 | 125 | 13 | `src/Data/Aeson/Types/FromJSON.hs` |
| io | 36 | 12 | 0 | `tests/JSONTestSuite.hs` |
| crypto | 0 | 0 | 0 | - |
| ipc | 1 | 1 | 0 | `src/Data/Aeson/Internal/TH.hs` |
| time | 3 | 1 | 0 | `benchmarks/bench/ReadFile.hs` |
| serialization | 437 | 103 | 6 | `benchmarks/bench/CompareWithJSON.hs` |
| regex | 14 | 4 | 0 | `tests/Instances.hs` |
| events | 0 | 0 | 0 | - |
| tests | 462 | 41 | 7 | `tests/UnitTests.hs` |
| docs | 718 | 47 | 4 | `src/Data/Aeson/TH.hs` |
| debt | 155 | 18 | 1 | `.github/workflows/haskell-ci.yml` |
| mutation | 3587 | 127 | 48 | `src/Data/Aeson/Types/ToJSON.hs` |
| dead_code | 59 | 18 | 1 | `src/Data/Aeson/Types/ToJSON.hs` |
| credential | 0 | 0 | 0 | - |
| threat | 1 | 1 | 0 | `benchmarks/json-data/twitter1.json` |
| ml_ai | 81 | 19 | 1 | `src/Data/Aeson/Types/ToJSON.hs` |
| ui | 2 | 1 | 0 | `benchmarks/bench/CompareWithJSON.hs` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `tests/JSONTestSuite.hs` (Hits: 10)
- `.github/workflows/haskell-ci.yml` (Hits: 7)
- `benchmarks/bench/Utils.hs` (Hits: 4)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **Aeson.hs** (`src/Data/Aeson.hs`) — 53 inbound connections
2. **Internal.hs** (`src/Data/Aeson/Types/Internal.hs`) — 31 inbound connections
3. **KeyMap.hs** (`src/Data/Aeson/KeyMap.hs`) — 30 inbound connections
4. **Lazy.hs** (`src/Data/Aeson/Decoding/ByteString/Lazy.hs`) — 29 inbound connections
5. **Types.hs** (`src/Data/Aeson/Types.hs`) — 23 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **FromJSON.hs** (`src/Data/Aeson/Types/FromJSON.hs`) — 74 outbound dependencies
2. **ToJSON.hs** (`src/Data/Aeson/Types/ToJSON.hs`) — 74 outbound dependencies
3. **SerializationFormatSpec.hs** (`tests/SerializationFormatSpec.hs`) — 47 outbound dependencies
4. **UnitTests.hs** (`tests/UnitTests.hs`) — 43 outbound dependencies
5. **PropertyRoundTrip.hs** (`tests/PropertyRoundTrip.hs`) — 37 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `unescapeTextIO` **(Compute Cores)** (@ `src/Data/Aeson/Internal/Unescape.hs`) -> Impact: **331.9** | LOC: 671
  * *Intent:* ------------------------------------------------------------------------------- -- unescapeTextIO ----------------------------------------------------...
- `unescapeFromTextIO` **(Compute Cores)** (@ `src/Data/Aeson/Internal/UnescapeFromText.hs`) -> Impact: **226.8** | LOC: 491
- `scanNumberLiteral` **(Defensive Guards)** (@ `src/Data/Aeson/Decoding/ByteString.hs`) -> Impact: **84.7** | LOC: 94
  * *Intent:* ------------------------------------------------------------------------------- -- Number ------------------------------------------------------------...
- `scanNumberLiteral` **(Defensive Guards)** (@ `src/Data/Aeson/Decoding/ByteString/Lazy.hs`) -> Impact: **84.7** | LOC: 94
  * *Intent:* ------------------------------------------------------------------------------- -- Number ------------------------------------------------------------...
- `scanNumberLiteral` **(Defensive Guards)** (@ `src/Data/Aeson/Decoding/Text.hs`) -> Impact: **84.7** | LOC: 94
  * *Intent:* ------------------------------------------------------------------------------- -- Number ------------------------------------------------------------...
- `scanScientific'` **(Defensive Guards)** (@ `src/Data/Aeson/Internal/Scientific.hs`) -> Impact: **74.1** | LOC: 82
- `decode` **(Compute Cores)** (@ `benchmarks/bench/UnescapePureText1.hs`) -> Impact: **44.0** | LOC: 40
- `decode` **(Compute Cores)** (@ `benchmarks/bench/UnescapePureText2.hs`) -> Impact: **44.0** | LOC: 40
- `consFromJSON` **(Many-Argument Workhorses)** (@ `src/Data/Aeson/TH.hs`) -> Impact: **36.2** | LOC: 234
  * *Intent:* -- | Helper function used by both 'deriveFromJSON' and 'mkParseJSON'. Generates -- code to parse the JSON encoding of a number of constructors. All co...
- `f` **(Many-Argument Workhorses)** (@ `benchmarks/bench/UnescapePureText2.hs`) -> Impact: **34.1** | LOC: 83
  * *Intent:* -- No pending state.

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src/Data/Aeson/Internal` | 8 | 1754.32 | 11.32% | 19.92% |
| `src/Data/Aeson/Types` | 5 | 1724.48 | 2.81% | 27.67% |
| `tests` | 21 | 1278.18 | 3.03% | 0.0% |
| `src/Data/Aeson` | 8 | 1017.3 | 3.89% | 11.16% |
| `src/Data/Aeson/Decoding` | 5 | 678.5 | 6.49% | 0.0% |
| `benchmarks/bench` | 18 | 585.9 | 5.64% | 5.02% |
| `text-iso8601/src/Data/Time` | 2 | 371.88 | 6.82% | 0.0% |
| `src/Data/Aeson/Decoding/ByteString` | 1 | 310.96 | 12.96% | 0.0% |
| `src/Data/Aeson/Encoding` | 2 | 268.88 | 3.43% | 4.52% |
| `tests/UnitTests/OptionalFields` | 4 | 210.9 | 2.12% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `src/Data/Aeson/Types/ToJSON.hs` -> **91.9608%** Exposure
- `src/Data/Aeson/Internal/UnescapeFromText.hs` -> **88.9649%** Exposure
- `attoparsec-iso8601/src/Data/Attoparsec/Time/Internal.hs` -> **81.7574%** Exposure
- `src/Data/Aeson/KeyMap.hs` -> **80.1565%** Exposure
- `src/Data/Aeson/Internal/Unescape.hs` -> **70.4122%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `benchmarks/bench/UnescapePureText2.hs` -> **76.8862%** Exposure
- `src/Data/Aeson/Types/ToJSON.hs` -> **60.8057%** Exposure
- `src/Data/Aeson/Internal/TH.hs` -> **58.8707%** Exposure
- `.github/workflows/haskell-ci.yml` -> **10.4627%** Exposure
- `benchmarks/bench/UnescapePureText1.hs` -> **10.07%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `src/Data/Aeson/Types/ToJSON.hs` -> **0** Orphaned Functions | **22** Duplicates
- `src/Data/Aeson/Types/FromJSON.hs` -> **0** Orphaned Functions | **9** Duplicates
- `src/Data/Aeson/Internal/Unescape.hs` -> **0** Orphaned Functions | **8** Duplicates
- `src/Data/Aeson/Internal/UnescapeFromText.hs` -> **0** Orphaned Functions | **8** Duplicates
- `src/Data/Aeson/KeyMap.hs` -> **0** Orphaned Functions | **6** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1318` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/Data/Aeson/Internal/Unescape.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.825)
- **Top Global Matches:** file_cluster_15: 8.825, file_cluster_9: 8.973, file_cluster_4: 9.452
- **Magnitude:** 882.78 | **LOC:** 722 | **CtrlFlow:** 35.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **14**; blast radius 8.841; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (70.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (16.6%)
- **Documentation Coverage:** 95.9184% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `unescapeTextIO` **(Compute Cores)** (Impact: 331.9)
    * *Intent:* ------------------------------------------------------------------------------- -- unescapeTextIO --...
  * `state_start` **(Compute Cores)** (Impact: 22.0)
  * `state_start` **(Type Conversions)** (Impact: 20.3)
  * `state_input3b` **(Type Conversions)** (Impact: 19.0)
  * `state_input4c` **(Type Conversions)** (Impact: 16.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 204`, Structural Keywords (return/def/void/export) `structural_boundaries: 114`, Calls & Signatures With Arguments `args: 76`, Function Declarations `func_start: 90`
* *Risk/State:* Duplicated Logic `duplicate_logic: 8`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 8.841
  * `Betweenness (structural):` 0.002429 | `Closeness (structural):` 0.246227
  * `Imports (Out-Degree: 2):` Control.Exception, Data.Aeson.Internal.ByteString, Data.Bits, Data.ByteString, Data.Primitive, Data.Text, Data.Text.Array, Data.Text.Encoding.Error...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/Data/Aeson/Types/ToJSON.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.746)
- **Top Global Matches:** file_cluster_0: 8.746, file_cluster_15: 10.335, file_cluster_13: 10.549
- **Magnitude:** 770.14 | **LOC:** 2829 | **CtrlFlow:** 2.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **74**; blast radius 5.545; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (92.0%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (60.8%), Guard Balance (formerly Safety Score) (53.1%)
- **Documentation Coverage:** 72.5424% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `realFloatToJSON` **(Generic / Templated Code)** (Impact: 8.7)
  * `explicitToFieldOmit` **(Compute Cores)** (Impact: 6.8)
  * `explicitToFieldOmit` **(Compute Cores)** (Impact: 6.8)
  * `recordToPairs` **(Compute Cores)** (Impact: 6.5)
  * `gToJSON` **(State Mutators)** (Impact: 5.4)
    * *Intent:* -- The option 'tagSingleConstructors' determines whether to wrap -- a single-constructor type.
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 695`, Calls & Signatures With Arguments `args: 106`, Function Declarations `func_start: 302`, Class / Struct Declarations `class_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 124`, Commented-Out Code `dead_code: 16`, TODO / Stub Markers `planned_debt: 5`, Duplicated Logic `duplicate_logic: 22`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 78`
* *Defense:* Documentation Blocks `doc: 81`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.545
  * `Betweenness (structural):` 0.005653 | `Closeness (structural):` 0.19917
  * `Imports (Out-Degree: 13):` Control.Monad.ST, Data.Aeson.Encoding, Data.Aeson.Encoding.Builder, Data.Aeson.Encoding.Internal, Data.Aeson.Internal.Functions, Data.Aeson.Internal.Prelude, Data.Aeson.Key, Data.Aeson.KeyMap...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `src/Data/Aeson/Types/FromJSON.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.643)
- **Top Global Matches:** file_cluster_0: 8.643, file_cluster_12: 9.741, file_cluster_5: 9.874
- **Magnitude:** 712.48 | **LOC:** 2880 | **CtrlFlow:** 6.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **74**; blast radius 22.137; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.7%), Connectivity (formerly Api Exposure) (44.3%)
- **Documentation Coverage:** 66.7883% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `liftParseJSON` **(Defensive Guards)** (Impact: 12.5)
  * `liftParseJSON` **(Defensive Guards)** (Impact: 12.5)
  * `withBoundedScientific_` **(Compute Cores)** (Impact: 10.6)
    * *Intent:* -- | A variant of 'withBoundedScientific_' parameterized by a function to apply -- to the 'Parser' i...
  * `parseVersionText` **(Compute Cores)** (Impact: 10.5)
    * *Intent:* -- | Accepts the same strings as 'Data.Version.parseVersion', which takes -- quadratic time in the l...
  * `liftParseJSON2` **(Many-Argument Workhorses)** (Impact: 8.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 111`, Structural Keywords (return/def/void/export) `structural_boundaries: 752`, Calls & Signatures With Arguments `args: 212`, Function Declarations `func_start: 281`, Class / Struct Declarations `class_start: 28`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, Commented-Out Code `dead_code: 12`, TODO / Stub Markers `planned_debt: 2`, Duplicated Logic `duplicate_logic: 9`
* *Architecture:* Public / Exported Surface `api: 17`, Imports & Includes `import: 77`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 127`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 22.137
  * `Betweenness (structural):` 0.03134 | `Closeness (structural):` 0.324734
  * `Imports (Out-Degree: 14):` Control.Monad, Data.Aeson.Decoding.ByteString.Lazy, Data.Aeson.Decoding.Conversion, Data.Aeson.Internal.Functions, Data.Aeson.Internal.Prelude, Data.Aeson.Internal.Scientific, Data.Aeson.Key, Data.Aeson.KeyMap...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `src/Data/Aeson/TH.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.858)
- **Top Global Matches:** file_cluster_15: 5.858, file_cluster_12: 7.324, file_cluster_10: 7.576
- **Magnitude:** 610.38 | **LOC:** 2013 | **CtrlFlow:** 6.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **25**; blast radius 13.775; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (54.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.4%)
- **Documentation Coverage:** 47.619% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `consFromJSON` **(Many-Argument Workhorses)** (Impact: 36.2)
    * *Intent:* -- | Helper function used by both 'deriveFromJSON' and 'mkParseJSON'. Generates -- code to parse the...
  * `dispatchFunByType` **(Many-Argument Workhorses)** (Impact: 28.8)
  * `parseRecord` **(Many-Argument Workhorses)** (Impact: 27.7)
  * `argsToValue` **(Many-Argument Workhorses)** (Impact: 23.5)
    * *Intent:* -- | Generates code to generate the JSON encoding of a single constructor.
  * `sumToValue` **(Many-Argument Workhorses)** (Impact: 20.1)
    * *Intent:* -- | Wrap fields of a constructor.
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 1 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 2
* *State Mutation (weighted view):* 4
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 68`, Structural Keywords (return/def/void/export) `structural_boundaries: 124`, Calls & Signatures With Arguments `args: 178`, Function Declarations `func_start: 188`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 2`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 170`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 13.775
  * `Betweenness (structural):` 0.016666 | `Closeness (structural):` 0.187896
  * `Imports (Out-Degree: 10):` Data.Aeson, Data.Aeson.Encoding.Internal, Data.Aeson.Internal.ByteString, Data.Aeson.Internal.Prelude, Data.Aeson.Internal.TH, Data.Aeson.Key, Data.Aeson.KeyMap, Data.Aeson.Types...
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `src/Data/Aeson/Internal/UnescapeFromText.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 8.621)
- **Top Global Matches:** file_cluster_9: 8.621, file_cluster_15: 9.069, file_cluster_4: 9.11
- **Magnitude:** 601.52 | **LOC:** 533 | **CtrlFlow:** 33.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 1.624; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (89.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (15.4%)
- **Documentation Coverage:** 94.4444% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `unescapeFromTextIO` **(Compute Cores)** (Impact: 226.8)
  * `state_su4` **(Type Conversions)** (Impact: 16.3)
  * `state_su3` **(Type Conversions)** (Impact: 16.3)
  * `state_su2` **(Type Conversions)** (Impact: 16.3)
  * `state_su1` **(Type Conversions)** (Impact: 14.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 142`, Structural Keywords (return/def/void/export) `structural_boundaries: 106`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 64`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Duplicated Logic `duplicate_logic: 8`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.624
  * `Betweenness (structural):` 0.000191 | `Closeness (structural):` 0.159195
  * `Imports (Out-Degree: 2):` Control.Exception, Data.Aeson.Internal.Prelude, Data.Bits, Data.Primitive, Data.Text.Array, Data.Text.Encoding.Error, Data.Text.Internal, Data.Text.Unsafe...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `text-iso8601/src/Data/Time/FromText.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 7.296)
- **Top Global Matches:** file_cluster_10: 7.296, file_cluster_13: 8.713, file_cluster_0: 8.791
- **Magnitude:** 313.88 | **LOC:** 562 | **CtrlFlow:** 17.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **14**; blast radius 2.94; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (45.9%), Complexity Load (formerly Cognitive Load) (5.9%)
- **Documentation Coverage:** 75.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parseYear_` **(Compute Cores)** (Impact: 26.4)
    * *Intent:* ------------------------------------------------------------------------------- -- Implementation: D...
  * `parseTimeZone__` **(Callbacks & Closures)** (Impact: 22.0)
  * `makeTimeOfDay` **(Compute Cores)** (Impact: 20.5)
  * `twoDigits` **(Callbacks & Closures)** (Impact: 12.6)
  * `munchDigits_` **(Many-Argument Workhorses)** (Impact: 11.2)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 56`, Structural Keywords (return/def/void/export) `structural_boundaries: 29`, Calls & Signatures With Arguments `args: 104`, Function Declarations `func_start: 57`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 11`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.94
  * `Betweenness (structural):` 0.00048 | `Closeness (structural):` 0.179612
  * `Imports (Out-Degree: 1):` Data.Bits, Data.Char, Data.Fixed, Data.Integer.Conversion, Data.Text, Data.Text.Array, Data.Text.Internal, Data.Time.Calendar...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/Data/Aeson/Decoding/ByteString/Lazy.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.952)
- **Top Global Matches:** file_cluster_15: 8.952, file_cluster_4: 9.376, file_cluster_0: 9.401
- **Magnitude:** 310.96 | **LOC:** 282 | **CtrlFlow:** 28.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **29** in-repo importer(s); it depends on **13**; blast radius 48.228; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (17.1%), Complexity Load (formerly Cognitive Load) (13.0%)
- **Documentation Coverage:** 87.0968% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `scanNumberLiteral` **(Defensive Guards)** (Impact: 84.7)
    * *Intent:* ------------------------------------------------------------------------------- -- Number ----------...
  * `go_sci` **(Defensive Guards)** (Impact: 24.8)
  * `scanStringLiteral` **(Defensive Guards)** (Impact: 21.8)
    * *Intent:* ------------------------------------------------------------------------------- -- Text ------------...
  * `lbsToTokens` **(Defensive Guards)** (Impact: 20.5)
    * *Intent:* -- | Lex (and parse) lazy 'ByteString' into 'Tokens' stream. -- -- @since 2.1.2.0 --
  * `go_dec` **(Defensive Guards)** (Impact: 16.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 57`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 57`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 48.228
  * `Betweenness (structural):` 0.020215 | `Closeness (structural):` 0.348742
  * `Imports (Out-Degree: 7):` Data.Aeson.Decoding.Internal, Data.Aeson.Decoding.Tokens, Data.Aeson.Internal.Text, Data.Aeson.Internal.Unescape, Data.Aeson.Key, Data.ByteString, Data.ByteString.Lazy, Data.Char...
  * `Imported By (In-Degree: 29):` (Excluded from Brief to save tokens)

### `src/Data/Aeson/Decoding/Text.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.988)
- **Top Global Matches:** file_cluster_15: 8.988, file_cluster_0: 9.347, file_cluster_10: 9.439
- **Magnitude:** 309.86 | **LOC:** 308 | **CtrlFlow:** 28.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **13**; blast radius 2.788; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (15.6%), Complexity Load (formerly Cognitive Load) (11.8%)
- **Documentation Coverage:** 87.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `scanNumberLiteral` **(Defensive Guards)** (Impact: 84.7)
    * *Intent:* ------------------------------------------------------------------------------- -- Number ----------...
  * `go_sci` **(Defensive Guards)** (Impact: 24.8)
  * `textToTokens` **(Defensive Guards)** (Impact: 20.4)
    * *Intent:* #endif -- | Lex (and parse) strict 'Text' into 'Tokens' stream. -- -- @since 2.2.1.0 --
  * `scanStringLiteral` **(Defensive Guards)** (Impact: 19.8)
    * *Intent:* ------------------------------------------------------------------------------- -- Text ------------...
  * `go_dec` **(Defensive Guards)** (Impact: 16.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 61`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 39`, Function Declarations `func_start: 58`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.788
  * `Betweenness (structural):` 0.004996 | `Closeness (structural):` 0.199614
  * `Imports (Out-Degree: 7):` Data.Aeson.Decoding.Internal, Data.Aeson.Decoding.Tokens, Data.Aeson.Internal.Prelude, Data.Aeson.Internal.UnescapeFromText, Data.Aeson.Key, Data.Char, Data.Integer.Conversion, Data.Scientific...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/Data/Aeson/Decoding/ByteString.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 9.0)
- **Top Global Matches:** file_cluster_15: 9.0, file_cluster_4: 9.187, file_cluster_0: 9.38
- **Magnitude:** 307.28 | **LOC:** 276 | **CtrlFlow:** 29.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **13**; blast radius 2.788; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (15.9%), Complexity Load (formerly Cognitive Load) (12.0%)
- **Documentation Coverage:** 86.2069% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `scanNumberLiteral` **(Defensive Guards)** (Impact: 84.7)
    * *Intent:* ------------------------------------------------------------------------------- -- Number ----------...
  * `go_sci` **(Defensive Guards)** (Impact: 24.8)
  * `scanStringLiteral` **(Defensive Guards)** (Impact: 21.8)
    * *Intent:* ------------------------------------------------------------------------------- -- Text ------------...
  * `bsToTokens` **(Defensive Guards)** (Impact: 20.5)
    * *Intent:* -- | Lex (and parse) strict 'ByteString' into 'Tokens' stream. -- -- @since 2.1.2.0 --
  * `go_dec` **(Defensive Guards)** (Impact: 16.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 57`, Structural Keywords (return/def/void/export) `structural_boundaries: 32`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 55`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.788
  * `Betweenness (structural):` 0.000281 | `Closeness (structural):` 0.199614
  * `Imports (Out-Degree: 7):` Data.Aeson.Decoding.Internal, Data.Aeson.Decoding.Tokens, Data.Aeson.Internal.Text, Data.Aeson.Internal.Unescape, Data.Aeson.Key, Data.ByteString, Data.ByteString.Unsafe, Data.Char...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `tests/Encoders.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_17` (Centroid distance: 7.155)
- **Top Global Matches:** file_cluster_17: 7.155, file_cluster_13: 7.37, file_cluster_15: 7.42
- **Magnitude:** 269.02 | **LOC:** 461 | **CtrlFlow:** 1.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 1.285; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (2.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `gFooParseJSONRejectUnknownFieldsTagged` **(State Mutators)** (Impact: 3.3)
  * `gNullaryToJSONKey` **(Parameter Forwarders)** (Impact: 3.0)
  * `gNullaryFromJSONKey` **(Parameter Forwarders)** (Impact: 3.0)
  * `thNullaryToJSONObjectWithSingleField` **(State Mutators)** (Impact: 1.6)
  * `thNullaryToEncodingObjectWithSingleField` **(State Mutators)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 8`, Calls & Signatures With Arguments `args: 122`, Function Declarations `func_start: 122`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 104`, Imports & Includes `import: 6`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.285
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` Data.Aeson.Key, Data.Aeson.TH, Data.Aeson.Types, Options, Prelude.Compat, Types
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/Data/Aeson/KeyMap.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.279)
- **Top Global Matches:** file_cluster_0: 6.279, file_cluster_13: 7.516, file_cluster_10: 8.064
- **Magnitude:** 194.8 | **LOC:** 750 | **CtrlFlow:** 0.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **30** in-repo importer(s); it depends on **29**; blast radius 35.283; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (80.2%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (53.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 16.4021% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `hashWithSalt` **(State Mutators)** (Impact: 3.8)
    * *Intent:* #ifdef USE_ORDEREDMAP
  * `mapMaybeWithKey` **(State Mutators)** (Impact: 3.7)
    * *Intent:* -- | Map values and collect the Just results.
  * `lift` **(Compute Cores)** (Impact: 3.0)
  * `insertWith` **(State Mutators)** (Impact: 2.3)
    * *Intent:* -- | Insert with a function combining new and old values, taken in that order. -- -- @since 2.1.1.0
  * `insertWith` **(State Mutators)** (Impact: 2.3)
    * *Intent:* -- | Insert with a function combining new and old values, taken in that order. -- -- @since 2.1.1.0
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 101`, Function Declarations `func_start: 103`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Duplicated Logic `duplicate_logic: 6`
* *Architecture:* Public / Exported Surface `api: 9`, Imports & Includes `import: 36`
* *Defense:* Documentation Blocks `doc: 90`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 35.283
  * `Betweenness (structural):` 0.006938 | `Closeness (structural):` 0.357078
  * `Imports (Out-Degree: 3):` Control.Applicative, Control.DeepSeq, Data.Aeson.Key, Data.Bifunctor, Data.Data, Data.Foldable, Data.Foldable.WithIndex, Data.Functor.WithIndex...
  * `Imported By (In-Degree: 30):` (Excluded from Brief to save tokens)

### `src/Data/Aeson/Internal/Scientific.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.127)
- **Top Global Matches:** file_cluster_4: 8.127, file_cluster_6: 10.458, file_cluster_9: 12.402
- **Magnitude:** 180.48 | **LOC:** 114 | **CtrlFlow:** 38.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **19** in-repo importer(s); it depends on **3**; blast radius 60.614; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (16.9%), Connectivity (formerly Api Exposure) (8.3%)
- **Documentation Coverage:** 81.8182% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `scanScientific'` **(Defensive Guards)** (Impact: 74.1)
  * `go_sci` **(Defensive Guards)** (Impact: 24.8)
  * `go_dec` **(Defensive Guards)** (Impact: 16.5)
  * `state_i` **(Defensive Guards)** (Impact: 12.6)
  * `state_dec` **(Defensive Guards)** (Impact: 10.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 36`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 17`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 60.614
  * `Betweenness (structural):` 0.002536 | `Closeness (structural):` 0.328302
  * `Imports (Out-Degree: 1):` Data.Integer.Conversion, Data.Scientific, Data.Text
  * `Imported By (In-Degree: 19):` (Excluded from Brief to save tokens)

### `benchmarks/bench/UnescapePureText2.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.703)
- **Top Global Matches:** file_cluster_6: 7.703, file_cluster_4: 9.359, file_cluster_12: 16.253
- **Magnitude:** 176.92 | **LOC:** 281 | **CtrlFlow:** 31.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **13**; blast radius 1.34; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (76.9%), Guard Balance (formerly Safety Score) (54.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `decode` **(Compute Cores)** (Impact: 44.0)
  * `f` **(Many-Argument Workhorses)** (Impact: 34.1)
    * *Intent:* -- No pending state.
  * `unescapeText'` **(Compute Cores)** (Impact: 33.0)
  * `decodeHex` **(Type Conversions)** (Impact: 11.6)
  * `runUtf` **(Many-Argument Workhorses)** (Impact: 10.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 19
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 48`, Structural Keywords (return/def/void/export) `structural_boundaries: 49`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 7`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.34
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.006329
  * `Imports (Out-Degree: 0):` Control.Exception, Control.Monad, Data.Bits, Data.ByteString, Data.Text, Data.Text.Array, Data.Text.Encoding.Error, Data.Text.Internal.Encoding.Utf16...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `src/Data/Aeson/Encoding/Internal.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.079)
- **Top Global Matches:** file_cluster_13: 6.079, file_cluster_15: 7.321, file_cluster_10: 7.548
- **Magnitude:** 174.02 | **LOC:** 441 | **CtrlFlow:** 5.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **12**; blast radius 37.005; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (84.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (9.0%)
- **Documentation Coverage:** 90.4% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `realFloatToEncoding` **(Generic / Templated Code)** (Impact: 10.6)
  * `floatText` **(Compute Cores)** (Impact: 7.3)
  * `doubleText` **(Compute Cores)** (Impact: 7.3)
    * *Intent:* -- | -- -- >>> doubleText 42 -- "\"42.0\"" -- -- >>> doubleText (0/0) -- "\"NaN\"" -- -- >>> doubleT...
  * `dict` **(Generic / Templated Code)** (Impact: 2.7)
    * *Intent:* -- | Encode as JSON object
  * `list` **(Callbacks & Closures)** (Impact: 2.0)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 15`, Structural Keywords (return/def/void/export) `structural_boundaries: 24`, Calls & Signatures With Arguments `args: 68`, Function Declarations `func_start: 69`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 47`, Imports & Includes `import: 13`
* *Defense:* Documentation Blocks `doc: 19`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 37.005
  * `Betweenness (structural):` 0.014396 | `Closeness (structural):` 0.297763
  * `Imports (Out-Degree: 7):` Data.Aeson.Encoding.Builder, Data.Aeson.Internal.Prelude, Data.Aeson.Key, Data.Aeson.Types.Internal, Data.ByteString.Builder, Data.ByteString.Lazy, Data.ByteString.Short, Data.Text.Lazy...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `src/Data/Aeson/Types/Internal.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.04)
- **Top Global Matches:** file_cluster_13: 7.04, file_cluster_10: 7.491, file_cluster_15: 7.741
- **Magnitude:** 162.4 | **LOC:** 934 | **CtrlFlow:** 5.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **31** in-repo importer(s); it depends on **17**; blast radius 43.807; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (51.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.0%)
- **Documentation Coverage:** 55.1724% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `lastWasCap` **(Compute Cores)** (Impact: 9.1)
  * `formatRelativePath` **(Parameter Forwarders)** (Impact: 6.9)
    * *Intent:* -- | Format a <http://goessner.net/articles/JsonPath/ JSONPath> as a 'String' -- which represents th...
  * `camelTo2` **(Parameter Forwarders)** (Impact: 5.6)
    * *Intent:* -- | Better version of 'camelTo'. Example where it works better: -- -- > camelTo '_' "CamelAPICase" ...
  * `arbValue` **(State Mutators)** (Impact: 5.0)
  * `formatKey` **(Compute Cores)** (Impact: 4.5)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 25`, Structural Keywords (return/def/void/export) `structural_boundaries: 138`, Calls & Signatures With Arguments `args: 84`, Function Declarations `func_start: 140`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 21`
* *Defense:* Documentation Blocks `doc: 65`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 43.807
  * `Betweenness (structural):` 0.022876 | `Closeness (structural):` 0.355661
  * `Imports (Out-Degree: 8):` Control.DeepSeq, Control.Exception, Control.Monad, Control.Monad.Fail, Data.Aeson.Internal.Prelude, Data.Aeson.Key, Data.Aeson.KeyMap, Data.Char...
  * `Imported By (In-Degree: 31):` (Excluded from Brief to save tokens)

### `tests/DataFamilies/Encoders.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_17` (Centroid distance: 6.28)
- **Top Global Matches:** file_cluster_17: 6.28, file_cluster_13: 6.687, file_cluster_2: 7.048
- **Magnitude:** 154.2 | **LOC:** 240 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 1.753; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (100.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `thNullaryToJSONObjectWithSingleField` **(State Mutators)** (Impact: 1.6)
  * `thNullaryToEncodingObjectWithSingleField` **(State Mutators)** (Impact: 1.6)
  * `thSomeTypeToJSONObjectWithSingleField` **(State Mutators)** (Impact: 1.6)
  * `thSomeTypeToEncodingObjectWithSingleField` **(State Mutators)** (Impact: 1.6)
  * `thSomeTypeParseJSONObjectWithSingleField` **(State Mutators)** (Impact: 1.6)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 3`, Calls & Signatures With Arguments `args: 60`, Function Declarations `func_start: 60`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 61`, Imports & Includes `import: 5`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.753
  * `Betweenness (structural):` 0.000393 | `Closeness (structural):` 0.008439
  * `Imports (Out-Degree: 5):` Data.Aeson.TH, Data.Aeson.Types, DataFamilies.Types, Options, Prelude.Compat
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `benchmarks/bench/UnescapePureText1.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.455)
- **Top Global Matches:** file_cluster_4: 7.455, file_cluster_12: 10.164, file_cluster_15: 10.758
- **Magnitude:** 128.4 | **LOC:** 257 | **CtrlFlow:** 29.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 1.34; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (21.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `decode` **(Compute Cores)** (Impact: 44.0)
  * `f` **(Many-Argument Workhorses)** (Impact: 21.6)
    * *Intent:* -- No pending state.
  * `unescapeText'` **(Compute Cores)** (Impact: 20.9)
  * `decodeHex` **(Type Conversions)** (Impact: 11.6)
  * `runUtf` **(Type Conversions)** (Impact: 5.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 46`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 1`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.34
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.006329
  * `Imports (Out-Degree: 0):` Control.Exception, Control.Monad, Data.Bits, Data.ByteString, Data.Text, Data.Text.Array, Data.Text.Encoding.Error, Data.Text.Internal.Private...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tests/PropertyTH.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.009)
- **Top Global Matches:** file_cluster_2: 4.009, file_cluster_17: 4.462, file_cluster_13: 5.446
- **Magnitude:** 125.1 | **LOC:** 140 | **CtrlFlow:** 3.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 1.468; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (8.0%), Complexity Load (formerly Cognitive Load) (2.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 1`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 9`
* *Defense:* Test Assertions `test: 18`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.468
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.006329
  * `Imports (Out-Degree: 1):` Data.Semigroup, Encoders, Instances, Prelude.Compat, PropUtils, Test.QuickCheck, Test.Tasty, Test.Tasty.QuickCheck...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tests/PropertyGeneric.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.08)
- **Top Global Matches:** file_cluster_2: 4.08, file_cluster_17: 4.402, file_cluster_13: 5.362
- **Magnitude:** 124.78 | **LOC:** 125 | **CtrlFlow:** 3.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 1.468; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (8.2%), Complexity Load (formerly Cognitive Load) (2.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4`, Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 1`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 9`
* *Defense:* Test Assertions `test: 14`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.468
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.006329
  * `Imports (Out-Degree: 1):` Data.Semigroup, Encoders, Instances, Prelude.Compat, PropUtils, Test.QuickCheck, Test.Tasty, Test.Tasty.QuickCheck...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `attoparsec-aeson/src/Data/Aeson/Parser/Internal.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.003)
- **Top Global Matches:** file_cluster_15: 7.003, file_cluster_10: 7.369, file_cluster_13: 7.448
- **Magnitude:** 114.8 | **LOC:** 482 | **CtrlFlow:** 16.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **23**; blast radius 2.878; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (7.2%), Complexity Load (formerly Cognitive Load) (4.8%)
- **Documentation Coverage:** 77.4194% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `objectValues` **(Compute Cores)** (Impact: 15.2)
  * `arrayValues` **(Callbacks & Closures)** (Impact: 9.2)
  * `jsonWith'` **(Callbacks & Closures)** (Impact: 8.0)
    * *Intent:* -- | Strict version of 'jsonWith'.
  * `jsonWith` **(Callbacks & Closures)** (Impact: 7.8)
    * *Intent:* -- @ -- -- 'jsonAccum' keeps wraps all values in arrays to keep duplicates, using -- 'fromListAccum'...
  * `loop` **(Callbacks & Closures)** (Impact: 7.6)
    * *Intent:* -- Why use acc pattern here, you may ask? because then the underlying 'KM.fromList' -- implementatio...
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 32`, Structural Keywords (return/def/void/export) `structural_boundaries: 49`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 23`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.878
  * `Betweenness (structural):` 0.001849 | `Closeness (structural):` 0.022604
  * `Imports (Out-Degree: 11):` Control.Applicative, Control.Monad, Data.Aeson.Decoding, Data.Aeson.Internal.Text, Data.Aeson.Key, Data.Aeson.KeyMap, Data.Aeson.Types, Data.Attoparsec.ByteString...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `tests/PropertyRoundTrip.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.238)
- **Top Global Matches:** file_cluster_2: 4.238, file_cluster_17: 4.641, file_cluster_13: 5.053
- **Magnitude:** 114.09 | **LOC:** 113 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **37**; blast radius 1.468; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (8.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 2`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 1`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 37`
* *Defense:* Test Assertions `test: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.468
  * `Betweenness (structural):` 0.000187 | `Closeness (structural):` 0.006329
  * `Imports (Out-Degree: 4):` Control.Applicative, Data.Aeson.Types, Data.Complex, Data.DList, Data.Fix, Data.Int, Data.List.NonEmpty, Data.Map...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tests/PropUtils.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.57)
- **Top Global Matches:** file_cluster_0: 6.57, file_cluster_15: 8.343, file_cluster_12: 8.871
- **Magnitude:** 105.6 | **LOC:** 246 | **CtrlFlow:** 11.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **17**; blast radius 6.723; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (68.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.8%), Complexity Load (formerly Cognitive Load) (3.3%)
- **Documentation Coverage:** 81.6327% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `encodeDouble` **(Compute Cores)** (Impact: 10.7)
  * `roundTripOmit` **(Defensive Guards)** (Impact: 7.4)
  * `roundTripEq` **(Generic / Templated Code)** (Impact: 6.0)
  * `toParseJSON` **(Generic / Templated Code)** (Impact: 4.3)
  * `roundTripEnc` **(Generic / Templated Code)** (Impact: 3.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`
* *Architecture:* Public / Exported Surface `api: 16`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 4`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.723
  * `Betweenness (structural):` 0.008295 | `Closeness (structural):` 0.045007
  * `Imports (Out-Degree: 12):` Data.Aeson, Data.Aeson.Decoding, Data.Aeson.Encoding, Data.Aeson.Key, Data.Aeson.KeyMap, Data.Aeson.Types, Data.ByteString.Lazy.Char8, Data.HashMap.Strict...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `src/Data/Aeson/Encoding/Builder.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 6.442)
- **Top Global Matches:** file_cluster_13: 6.442, file_cluster_15: 7.026, file_cluster_10: 8.342
- **Magnitude:** 94.86 | **LOC:** 319 | **CtrlFlow:** 7.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **19**; blast radius 16.911; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (22.0%), Complexity Load (formerly Cognitive Load) (3.6%)
- **Documentation Coverage:** 65.4545% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `encodeYear` **(Type Conversions)** (Impact: 7.6)
    * *Intent:* -- | Used in encoding day, month, quarter
  * `timeZone` **(Compute Cores)** (Impact: 7.5)
  * `scientific` **(Compute Cores)** (Impact: 6.0)
    * *Intent:* -- | Encode a JSON number.
  * `timeOfDay64` **(Type Conversions)** (Impact: 5.6)
  * `array` **(Compute Cores)** (Impact: 4.6)
    * *Intent:* -- | Encode a JSON array.
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 21`
* *Defense:* Documentation Blocks `doc: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 16.911
  * `Betweenness (structural):` 0.004694 | `Closeness (structural):` 0.237736
  * `Imports (Out-Degree: 7):` Data.Aeson.Internal.Prelude, Data.Aeson.Key, Data.Aeson.KeyMap, Data.Aeson.Types.Internal, Data.ByteString.Builder, Data.ByteString.Builder.Prim, Data.ByteString.Builder.Scientific, Data.Char...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `tests/UnitTests/OptionalFields/Generics.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.315)
- **Top Global Matches:** file_cluster_0: 6.315, file_cluster_13: 6.886, file_cluster_2: 7.282
- **Magnitude:** 84.7 | **LOC:** 140 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **18** in-repo importer(s); it depends on **1**; blast radius 41.329; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (8.0%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 38`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 1`
* *Risk/State:* None
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Test Assertions `test: 45`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 41.329
  * `Betweenness (structural):` 0.018629 | `Closeness (structural):` 0.294824
  * `Imports (Out-Degree: 1):` UnitTests.OptionalFields.Common
  * `Imported By (In-Degree: 18):` (Excluded from Brief to save tokens)

### `tests/DoubleToScientific.hs` (HASKELL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.944)
- **Top Global Matches:** file_cluster_15: 5.944, file_cluster_10: 7.237, file_cluster_16: 8.054
- **Magnitude:** 82.24 | **LOC:** 224 | **CtrlFlow:** 17.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **9**; blast radius 1.395; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Dead Code Surface (formerly Dead Code) (10.0%), Connectivity (formerly Api Exposure) (7.3%), Complexity Load (formerly Cognitive Load) (4.2%)
- **Documentation Coverage:** 92.8571% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `generateShortestDigits` **(Compute Cores)** (Impact: 21.6)
  * `go` **(Compute Cores)** (Impact: 21.5)
  * `go` **(Compute Cores)** (Impact: 5.5)
  * `decodeFloat'` **(Type Conversions)** (Impact: 5.2)
    * *Intent:* -- | return significand, exponent and whether lower boundary is closer. -- -- GHC's decodeFloat does...
  * `initialStartValues` **(Compute Cores)** (Impact: 4.8)
    * *Intent:* -- error $ show (s1, s2, pow10, fromRational (num s2 % den s2), ds)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 22`, Structural Keywords (return/def/void/export) `structural_boundaries: 21`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 10`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.395
  * `Betweenness (structural):` 5e-05 | `Closeness (structural):` 0.006329
  * `Imports (Out-Degree: 5):` CastFloat, Data.Bits, Data.Foldable, Data.Scientific, Data.Word, GHC.Integer, Test.Tasty, Test.Tasty.QuickCheck...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `benchmarks/bench/ReadFile.hs` (HASKELL) | Magnitude: 9.16 | Delta: **0.054** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Imports & Includes (import: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Branches & Conditionals (branch: 4)
- `examples/src/GitHub.hs` (HASKELL) | Magnitude: 20.86 | Delta: **0.057** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 101), Structural Keywords (return/def/void/export) (structural_boundaries: 66), Comprehensions & Collection Pipelines (comprehensions: 28), Variable Declarations (core_var_decl: 24)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `benchmarks/bench/AutoCompare.hs` (HASKELL) | Magnitude: 14.76 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 33), Imports & Includes (import: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Calls & Signatures With Arguments (args: 7)
- `benchmarks/bench/AesonMap.hs` (HASKELL) | Magnitude: 33.38 | Delta: **0.061** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 86), Structural Keywords (return/def/void/export) (structural_boundaries: 38), Variable Declarations (core_var_decl: 32), Function Declarations (func_start: 26)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `tests/Regression/Issue571.hs` (HASKELL) | Magnitude: 56.37 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Calls & Signatures With Arguments (args: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Serialization & Parsing (JSON etc.) (serialization_parsing: 8)
- `tests/DataFamilies/Instances.hs` (HASKELL) | Magnitude: 16.62 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Comprehensions & Collection Pipelines (comprehensions: 10), Space Indentation (indent_spaces: 10), Decorators, Annotations & Attributes (decorators: 6)
- `tests/PropertyKeys.hs` (HASKELL) | Magnitude: 71.79 | Delta: **0.075** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Calls & Signatures With Arguments (args: 20), Imports & Includes (import: 17), Test Assertions (test: 3)
- `src/Data/Aeson/Decoding/Internal.hs` (HASKELL) | Magnitude: 3.8 | Delta: **0.112** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Variable Declarations (core_var_decl: 3), camelCase Names (design_camel_case: 3), Calls & Signatures With Arguments (args: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `tests/Regression/Issue1198.hs` (HASKELL) | Magnitude: 4.52 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Imports & Includes (import: 9), Space Indentation (indent_spaces: 9), Test Assertions (test: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 5)
- `src/Data/Aeson/Internal/Unescape.hs` (HASKELL) | Magnitude: 882.78 | Delta: **0.148** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 563), Branches & Conditionals (branch: 204), Pointers & Addressing (pointers: 180), Bitwise Operations (bitwise_ops: 157)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `tests/UnitTests/NullaryConstructors.hs` (HASKELL) | Magnitude: 6.94 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 41), Imports & Includes (import: 10), Calls & Signatures With Arguments (args: 5), Function Declarations (func_start: 5)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `src/Data/Aeson/Internal/Unescape.hs` -> **Li-yao Xia** (100.0% isolated ownership) | Magnitude: 882.78
- `src/Data/Aeson/Types/ToJSON.hs` -> **Li-yao Xia** (100.0% isolated ownership) | Magnitude: 770.14
- `src/Data/Aeson/Types/FromJSON.hs` -> **Li-yao Xia** (100.0% isolated ownership) | Magnitude: 712.48
- `src/Data/Aeson/TH.hs` -> **Li-yao Xia** (100.0% isolated ownership) | Magnitude: 610.38
- `src/Data/Aeson/Internal/UnescapeFromText.hs` -> **Li-yao Xia** (100.0% isolated ownership) | Magnitude: 601.52

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/Data/Aeson/Types/ToJSON.hs` -> **Severity: 0.344** (Bridge: 0.0057 * Flux: 60.8057%)
- `src/Data/Aeson/TH.hs` -> **Severity: 0.156** (Bridge: 0.0167 * Flux: 9.3306%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/Data/Aeson/Types/Internal.hs` -> **Severity: 17.423** (Embedded: 0.3557 * Error Risk: 48.9869%)
- `src/Data/Aeson/Types/FromJSON.hs` -> **Severity: 16.126** (Embedded: 0.3247 * Error Risk: 49.6594%)
- `src/Data/Aeson/Types/ToJSON.hs` -> **Severity: 10.585** (Embedded: 0.1992 * Error Risk: 53.1452%)
- `src/Data/Aeson/TH.hs` -> **Severity: 9.291** (Embedded: 0.1879 * Error Risk: 49.4473%)
- `src/Data/Aeson/Internal/TH.hs` -> **Severity: 7.66** (Embedded: 0.1517 * Error Risk: 50.5128%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `src/Data/Aeson/Internal/Scientific.hs` -> **Severity: 4959.328** (Blast Radius: 60.614 * Doc Risk: 81.8182%)
- `src/Data/Aeson/Decoding/Conversion.hs` -> **Severity: 4478.229** (Blast Radius: 65.451 * Doc Risk: 68.4211%)
- `src/Data/Aeson.hs` -> **Severity: 4315.202** (Blast Radius: 64.728 * Doc Risk: 66.6667%)
- `src/Data/Aeson/Decoding/ByteString/Lazy.hs` -> **Severity: 4200.504** (Blast Radius: 48.228 * Doc Risk: 87.0968%)
- `tests/UnitTests/OptionalFields/Common.hs` -> **Severity: 3812.1** (Blast Radius: 38.121 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`panics_and_aborts`:** 44 literal sites + 2 sites through wrappers = 46

- `fromISuccess` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `src/Data/Aeson/Types/Internal.hs`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 4475 call pairs -- scoped 42.5%, unique 5.5%, ambiguous 4.7%, external 47.2%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| haskell | 4464 | 42.5% | 5.6% | 4.7% | 47.2% |
| shell | 11 | 54.5% | 0.0% | 0.0% | 45.5% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 103 source files by call graph, 0 headers by include count, 56 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/Data/Aeson/KeyMap.hs` | 27 | 109 | 81 |
| `src/Data/Aeson/Types/Internal.hs` | 22 (+2 possible) | 126 | 103 |
| `src/Data/Aeson/Types/FromJSON.hs` | 12 (+1 possible) | 59 | 143 |
| `src/Data/Aeson.hs` | 10 | 17 | 3 |
| `src/Data/Aeson/Key.hs` | 10 (+1 possible) | 26 | 21 |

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
