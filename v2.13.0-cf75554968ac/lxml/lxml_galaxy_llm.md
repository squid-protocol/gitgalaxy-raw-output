# ARCHITECTURAL_BRIEF: lxml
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
- **Scope:** 345 analyzed artifact(s), 69236 LOC.
- **Load-bearing artifact:** `lxml-6.0.2/doc/html/apidoc/_static/_sphinx_javascript_frameworks_compat.js` -- 32 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `lxml-6.0.2/src/lxml/tests/test_etree.py` -- pulls in 20 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `lxml-6.0.2/src/lxml/tests/test_etree.py` at magnitude 3700.68 (structural weight, not risk).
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
| Total Artifacts | 462 |
| Analyzed Artifacts (Scanned) | 345 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 117 |
| Total LOC | 69236 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 74.7% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5789 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.354 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 6.5% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.4527 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 23 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 145 | 44205 | 42.0% |
| XML | 73 | 0 | 21.2% |
| PLAINTEXT | 66 | 0 | 19.1% |
| HTML | 32 | 20810 | 9.3% |
| CSS | 9 | 1346 | 2.6% |
| JAVASCRIPT | 8 | 1636 | 2.3% |
| C | 7 | 1001 | 2.0% |
| MAKEFILE | 3 | 162 | 0.9% |
| SCHEME | 1 | 8 | 0.3% |
| SHELL | 1 | 68 | 0.3% |

## 4.1 SOURCE ENCODINGS
> 1 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 344 |
| cp1252 | cp1252-fallback | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 54%, Large Core Modules (3) 14%, Parameter Forwarders Files 9%, State Mutators Files 5%, Declarative / Non-Code 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 279 | 80.9% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 66 | 19.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 117*

**Composition by Extension & Reason:**
- `.data`: 43x Excluded (Unsupported Extension: '.data')
- `.html`: 1x Excluded (Lexical Monotony: High structural repetition detected in 4280 LOC), 1x Excluded (Saturation: Line 11 exceeds 500 chars), 1x Packed Payload Guard (Impossible Density: 5.13 hits/line)
- `.png`: 12x Excluded (Explicitly Denied Extension: '.png')
- `.c`: 1x Excluded (Machine-Generated Source Code Signature: 24599 LOC), 1x Excluded (Machine-Generated Source Code Signature: 14345 LOC), 1x Excluded (Monolithic Amalgamation: 308003 LOC exceeds the 150000 LOC backstop)
- `.js`: 3x Excluded (Saturation: Line 1 exceeds 500 chars), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.rng`: 4x Excluded (Unsupported Extension: '.rng')
- `no_extension`: 3x Unsupported Format (.undeterminable)
- `.css`: 2x Excluded (Saturation: Line 1 exceeds 500 chars), 1x Excluded (Machine-Generated Source Code Signature: 10 LOC)
- `.asc`: 2x Excluded (Unsupported Extension: '.asc')
- `.gif`: 2x Excluded (Explicitly Denied Extension: '.gif')
- `.dtd`: 2x Excluded (Unsupported Extension: '.dtd')
- `.rst`: 1x Excluded (Unsupported Extension: '.rst')
- `.inv`: 1x Excluded (Unsupported Extension: '.inv')
- `.mgp`: 1x Excluded (Unsupported Extension: '.mgp')
- `.htc`: 1x Excluded (Unsupported Extension: '.htc')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 98.9 | 20.3 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 88.4 | 36.2 | 48.6 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 19.9 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 18.1 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 97.6 | 11.3 | 2.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 2.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 31.2 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 36.2 | 0.5 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 48.5 | 50.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 660 | 75 | 3 | `lxml-6.0.2/src/lxml/tests/test_etree.py` |
| cleanup | 810 | 77 | 4 | `lxml-6.0.2/src/lxml/tests/test_incremental_xmlfile.py` |
| guards | 2138 | 119 | 21 | `lxml-6.0.2/src/lxml/etree.pyx` |
| danger | 1123 | 102 | 9 | `lxml-6.0.2/src/lxml/etree.pyx` |
| concurrency | 185 | 23 | 0 | `lxml-6.0.2/src/lxml/html/_difflib.py` |
| connectivity | 4291 | 149 | 31 | `lxml-6.0.2/src/lxml/tests/test_etree.py` |
| io | 16375 | 79 | 14 | `lxml-6.0.2/doc/html/apidoc/genindex.html` |
| crypto | 3 | 3 | 0 | `lxml-6.0.2/buildlibxml.py` |
| ipc | 24 | 7 | 0 | `lxml-6.0.2/doc/mkhtml.py` |
| time | 17 | 6 | 0 | `lxml-6.0.2/benchmark/benchbase.py` |
| serialization | 630 | 36 | 1 | `lxml-6.0.2/src/lxml/tests/test_etree.py` |
| regex | 196 | 38 | 1 | `lxml-6.0.2/doc/html/apidoc/_static/language_data.js` |
| events | 58 | 23 | 0 | `lxml-6.0.2/benchmark/run_benchmarks.py` |
| tests | 5632 | 41 | 5 | `lxml-6.0.2/src/lxml/tests/test_etree.py` |
| docs | 942 | 130 | 6 | `lxml-6.0.2/src/lxml/etree.pyx` |
| debt | 429 | 88 | 3 | `lxml-6.0.2/src/lxml/tests/test_etree.py` |
| mutation | 38087 | 175 | 244 | `lxml-6.0.2/doc/html/apidoc/genindex.html` |
| dead_code | 2295 | 111 | 14 | `lxml-6.0.2/src/lxml/tests/test_etree.py` |
| credential | 6 | 4 | 0 | `lxml-6.0.2/src/lxml/tests/selftest.py` |
| threat | 7 | 4 | 0 | `lxml-6.0.2/doc/html/elementsoup.html` |
| ml_ai | 0 | 0 | 0 | - |
| ui | 340 | 40 | 2 | `lxml-6.0.2/doc/html/apidoc/lxml.sax.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `lxml-6.0.2/doc/html/apidoc/genindex.html` (Hits: 7196)
- `lxml-6.0.2/doc/html/apidoc/lxml.html` (Hits: 6820)
- `lxml-6.0.2/doc/html/FAQ.html` (Hits: 277)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **_sphinx_javascript_frameworks_compat.js** (`lxml-6.0.2/doc/html/apidoc/_static/_sphinx_javascript_frameworks_compat.js`) — 32 inbound connections
2. **doctools.js** (`lxml-6.0.2/doc/html/apidoc/_static/doctools.js`) — 32 inbound connections
3. **documentation_options.js** (`lxml-6.0.2/doc/html/apidoc/_static/documentation_options.js`) — 32 inbound connections
4. **sphinx_highlight.js** (`lxml-6.0.2/doc/html/apidoc/_static/sphinx_highlight.js`) — 32 inbound connections
5. **pygments.css** (`lxml-6.0.2/doc/html/apidoc/_static/pygments.css`) — 32 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **test_etree.py** (`lxml-6.0.2/src/lxml/tests/test_etree.py`) — 20 outbound dependencies
2. **buildlibxml.py** (`lxml-6.0.2/buildlibxml.py`) — 17 outbound dependencies
3. **common_imports.py** (`lxml-6.0.2/src/lxml/tests/common_imports.py`) — 16 outbound dependencies
4. **test_elementtree.py** (`lxml-6.0.2/src/lxml/tests/test_elementtree.py`) — 16 outbound dependencies
5. **test_html5parser.py** (`lxml-6.0.2/src/lxml/html/tests/test_html5parser.py`) — 15 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_annotate_element` **(Many-Argument Workhorses)** (@ `lxml-6.0.2/src/lxml/objectify.pyx`) -> Impact: **158.6** | LOC: 120
- `DataElement` **(Many-Argument Workhorses)** (@ `lxml-6.0.2/src/lxml/objectify.pyx`) -> Impact: **126.9** | LOC: 104
- `ext_modules` **(Many-Argument Workhorses)** (@ `lxml-6.0.2/setupinfo.py`) -> Impact: **116.4** | LOC: 136
- `_mdiff` **(Many-Argument Workhorses)** (@ `lxml-6.0.2/src/lxml/html/_difflib.py`) -> Impact: **111.4** | LOC: 268
- `_replaceSlice` **(Many-Argument Workhorses)** (@ `lxml-6.0.2/src/lxml/apihelpers.pxi`) -> Impact: **110.1** | LOC: 138
- `build_libs` **(Many-Argument Workhorses)** (@ `lxml-6.0.2/buildlibxml.py`) -> Impact: **94.3** | LOC: 116
- `index` **(Many-Argument Workhorses)** (@ `lxml-6.0.2/src/lxml/etree.pyx`) -> Impact: **93.7** | LOC: 86
  * *Intent:* """index(self, child, start=None, stop=None) Find the position of the child within the parent. This method is not part of the original ElementTree API...
- `tostring` **(Many-Argument Workhorses)** (@ `lxml-6.0.2/src/lxml/etree.pyx`) -> Impact: **84.8** | LOC: 110
- `write` **(Many-Argument Workhorses)** (@ `lxml-6.0.2/src/lxml/etree.pyx`) -> Impact: **81.5** | LOC: 109
- `__call__` **(Many-Argument Workhorses)** (@ `lxml-6.0.2/src/lxml/xslt.pxi`) -> Impact: **80.6** | LOC: 136
  * *Intent:* """__call__(self, _input, profile_run=False, **kw) Execute the XSL transformation on a tree or Element. Pass the ``profile_run`` option to get profile...

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `lxml-6.0.2/src/lxml` | 47 | 21471.82 | 42.33% | 54.42% |
| `lxml-6.0.2/src/lxml/tests` | 44 | 15548.6 | 20.78% | 0.0% |
| `lxml-6.0.2/src/lxml/html` | 15 | 5535.38 | 34.45% | 22.53% |
| `lxml-6.0.2` | 15 | 2920.1 | 24.84% | 7.84% |
| `lxml-6.0.2/benchmark` | 6 | 1754.74 | 53.92% | 56.29% |
| `lxml-6.0.2/src/lxml/includes` | 19 | 1574.12 | 3.41% | 67.19% |
| `lxml-6.0.2/doc/html/apidoc/_static` | 8 | 1041.18 | 33.27% | 17.37% |
| `lxml-6.0.2/doc` | 32 | 989.34 | 9.89% | 0.96% |
| `lxml-6.0.2/src/lxml/html/tests` | 19 | 693.22 | 19.36% | 0.0% |
| `lxml-6.0.2/doc/s5/ep2008` | 3 | 665.78 | 11.24% | 33.27% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `lxml-6.0.2/benchmark/bench_etree.py` -> **100.0%** Exposure
- `lxml-6.0.2/src/lxml/includes/etreepublic.pxd` -> **100.0%** Exposure
- `lxml-6.0.2/src/lxml/includes/xmlschema.pxd` -> **100.0%** Exposure
- `lxml-6.0.2/src/lxml/includes/xslt.pxd` -> **100.0%** Exposure
- `lxml-6.0.2/src/lxml/public-api.pxi` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `lxml-6.0.2/benchmark/bench_objectify.py` -> **100.0%** Exposure
- `lxml-6.0.2/benchmark/benchbase.py` -> **100.0%** Exposure
- `lxml-6.0.2/benchmark/run_benchmarks.py` -> **100.0%** Exposure
- `lxml-6.0.2/buildlibxml.py` -> **100.0%** Exposure
- `lxml-6.0.2/doc/mkhtml.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `lxml-6.0.2/src/lxml/tests/test_etree.py` -> **359** Orphaned Functions | **37** Duplicates
- `lxml-6.0.2/src/lxml/tests/test_elementtree.py` -> **282** Orphaned Functions | **30** Duplicates
- `lxml-6.0.2/src/lxml/tests/test_objectify.py` -> **206** Orphaned Functions | **0** Duplicates
- `lxml-6.0.2/src/lxml/tests/test_xslt.py` -> **98** Orphaned Functions | **6** Duplicates
- `lxml-6.0.2/src/lxml/tests/test_htmlparser.py` -> **55** Orphaned Functions | **21** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `5` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `655` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `lxml-6.0.2/src/lxml/tests/test_etree.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.63)
- **Top Global Matches:** file_cluster_15: 8.63, file_cluster_12: 8.944, file_cluster_16: 10.156
- **Magnitude:** 3700.68 | **LOC:** 5867 | **CtrlFlow:** 3.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **20**; blast radius 1.799; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (56.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (41.5%), Connectivity (formerly Api Exposure) (13.9%)
- **Documentation Coverage:** 99.5386% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_parse_error_logging` **(Defensive Guards)** (Impact: 16.6)
  * `_test_python_error_logging` **(Stateful Encapsulated Methods)** (Impact: 14.1)
    * *Intent:* """This can't really be tested as long as there isn't a way to reset the logging setup ... """
  * `test_very_large_sourceline_iterparse` **(Defensive Guards)** (Impact: 11.8)
  * `test_attrib_order` **(Defensive Guards)** (Impact: 11.7)
  * `test_html_prefix_nsmap` **(Compute Cores)** (Impact: 11.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 172 instances
* *State Mutation (weighted view):* 2025
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 139`, Structural Keywords (return/def/void/export) `structural_boundaries: 634`, Calls & Signatures With Arguments `args: 426`, Function Declarations `func_start: 425`, Class / Struct Declarations `class_start: 35`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 31`, State Mutation `state_mutation: 1681`, Commented-Out Code `dead_code: 3`, FIXME / HACK Markers `fragile_debt: 4`, Duplicated Logic `duplicate_logic: 37`, Unreferenced Definitions `unreferenced_by_name: 359`
* *Architecture:* File & Network I/O `io: 41`, Public / Exported Surface `api: 453`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 54`, Documentation Blocks `doc: 5`, Test Assertions `test: 1377`, Resource Cleanup (close/free/dispose) `cleanup: 61`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.799
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 9):` .common_imports, .selftest, .selftest2, collections, collections.abc, contextlib, copy, gc...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lxml-6.0.2/src/lxml/tests/test_elementtree.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 11.676)
- **Top Global Matches:** file_cluster_12: 11.676, file_cluster_15: 11.749, file_cluster_16: 12.395
- **Magnitude:** 3508.72 | **LOC:** 5021 | **CtrlFlow:** 4.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 1.799; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (60.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (40.9%), Connectivity (formerly Api Exposure) (13.2%)
- **Documentation Coverage:** 99.3481% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_xml_c14n2` **(Compute Cores)** (Impact: 51.8)
    * *Intent:* # # basic method=c14n tests from the c14n 2.0 specification. uses # test files under xmltestdata/c14...
  * `test_interface` **(Compute Cores)** (Impact: 14.4)
    * *Intent:* # Test element tree interface. def check_string(string): len(string) for char in string: self.assert...
  * `_canonicalize` **(Stateful Encapsulated Methods)** (Impact: 12.7)
  * `_canonicalize` **(Stateful Encapsulated Methods)** (Impact: 12.6)
  * `test_treebuilder_pi` **(Annotated & Test Methods)** (Impact: 11.0)
    * *Intent:* #b = ET.TreeBuilder(comment_factory=len) #self.assertEqual(b.comment('ctext'), len('ctext'))
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 200 instances
* *State Mutation (weighted view):* 1955
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 142`, Structural Keywords (return/def/void/export) `structural_boundaries: 559`, Calls & Signatures With Arguments `args: 397`, Function Declarations `func_start: 395`, Class / Struct Declarations `class_start: 33`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 28`, State Mutation `state_mutation: 1555`, FIXME / HACK Markers `fragile_debt: 6`, Duplicated Logic `duplicate_logic: 30`, Unreferenced Definitions `unreferenced_by_name: 282`
* *Architecture:* File & Network I/O `io: 22`, Public / Exported Surface `api: 399`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 35`, Documentation Blocks `doc: 5`, Test Assertions `test: 1107`, Resource Cleanup (close/free/dispose) `cleanup: 90`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.799
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` .common_imports, array, contextlib, copy, functools, io, itertools, operator...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lxml-6.0.2/src/lxml/etree.pyx` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.755)
- **Top Global Matches:** file_cluster_12: 7.755, file_cluster_15: 8.47, file_cluster_16: 8.817
- **Magnitude:** 2881.78 | **LOC:** 3854 | **CtrlFlow:** 21.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **13**; blast radius 21.619; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.8%), Connectivity (formerly Api Exposure) (60.4%)
- **Documentation Coverage:** 54.6419% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `index` **(Many-Argument Workhorses)** (Impact: 93.7)
    * *Intent:* """index(self, child, start=None, stop=None) Find the position of the child within the parent. This ...
  * `tostring` **(Many-Argument Workhorses)** (Impact: 84.8)
  * `write` **(Many-Argument Workhorses)** (Impact: 81.5)
  * `getelementpath` **(Compute Cores)** (Impact: 36.1)
    * *Intent:* """getelementpath(self, element) Returns a structural, absolute ElementPath expression to find the e...
  * `_storeTags` **(Many-Argument Workhorses)** (Impact: 31.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 389 instances
* *State Mutation (weighted view):* 1230
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 420`, Structural Keywords (return/def/void/export) `structural_boundaries: 593`, Calls & Signatures With Arguments `args: 244`, Function Declarations `func_start: 244`, Class / Struct Declarations `class_start: 27`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, State Mutation `state_mutation: 452`, Commented-Out Code `dead_code: 3`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 7`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 130`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 52`, Documentation Blocks `doc: 128`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 21.619
  * `Betweenness (structural):` 0.000777 | `Closeness (structural):` 0.053464
  * `Imports (Out-Degree: 2):` abc, collections, collections.abc, functools, io, itertools, lxml, lxml.cssselect...
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `lxml-6.0.2/src/lxml/serializer.pxi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.972)
- **Top Global Matches:** file_cluster_4: 5.972, file_cluster_12: 10.298, file_cluster_6: 11.267
- **Magnitude:** 2313.42 | **LOC:** 1850 | **CtrlFlow:** 29.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 2.564; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Concurrency Surface (formerly Concurrency) (97.1%), Complexity Load (formerly Cognitive Load) (80.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 87.6106% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_writeDtdToBuffer` **(Many-Argument Workhorses)** (Impact: 72.1)
  * `_start` **(Many-Argument Workhorses)** (Impact: 71.9)
  * `_writeNodeToBuffer` **(Many-Argument Workhorses)** (Impact: 69.3)
  * `_tostring` **(Many-Argument Workhorses)** (Impact: 60.4)
  * `write` **(Many-Argument Workhorses)** (Impact: 51.6)
    * *Intent:* """write(self, *args, with_tail=True, pretty_print=False, method=None) Write subtrees or strings int...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 16 instances
* *Amplified Cascading Flux:* 303 instances
* *Async & Concurrency (weighted view):* 100
* *State Mutation (weighted view):* 972
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 362`, Structural Keywords (return/def/void/export) `structural_boundaries: 193`, Calls & Signatures With Arguments `args: 92`, Function Declarations `func_start: 91`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 25`, State Mutation `state_mutation: 366`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* File & Network I/O `io: 16`, Public / Exported Surface `api: 22`, Async & Concurrency `concurrency: 20`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 33`, Documentation Blocks `doc: 12`, Resource Cleanup (close/free/dispose) `cleanup: 29`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.564
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.002703
  * `Imports (Out-Degree: 0):` codecs, contextlib, gzip, io
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lxml-6.0.2/src/lxml/objectify.pyx` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.979)
- **Top Global Matches:** file_cluster_4: 6.979, file_cluster_12: 7.559, file_cluster_15: 7.623
- **Magnitude:** 2273.22 | **LOC:** 2150 | **CtrlFlow:** 28.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 2.054; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.9%), Debt Markers (formerly Tech Debt) (79.6%)
- **Documentation Coverage:** 77.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_annotate_element` **(Many-Argument Workhorses)** (Impact: 158.6)
  * `DataElement` **(Many-Argument Workhorses)** (Impact: 126.9)
  * `_checkNumber` **(Compute Cores)** (Impact: 79.9)
  * `__call__` **(Many-Argument Workhorses)** (Impact: 51.4)
  * `_setSlice` **(Many-Argument Workhorses)** (Impact: 45.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 325 instances
* *State Mutation (weighted view):* 1030
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 355`, Structural Keywords (return/def/void/export) `structural_boundaries: 367`, Calls & Signatures With Arguments `args: 161`, Function Declarations `func_start: 161`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 380`, Duplicated Logic `duplicate_logic: 3`, Unreferenced Definitions `unreferenced_by_name: 47`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 37`, Documentation Blocks `doc: 43`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.054
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.002703
  * `Imports (Out-Degree: 2):` copyreg, lxml, math, re
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lxml-6.0.2/src/lxml/apihelpers.pxi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.177)
- **Top Global Matches:** file_cluster_4: 8.177, file_cluster_12: 8.361, file_cluster_15: 10.355
- **Magnitude:** 1856.54 | **LOC:** 1802 | **CtrlFlow:** 33.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (95.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.0%)
- **Documentation Coverage:** 65.9341% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_replaceSlice` **(Many-Argument Workhorses)** (Impact: 110.1)
  * `_makeElement` **(Many-Argument Workhorses)** (Impact: 53.4)
  * `_removeUnusedNamespaceDeclarations` **(Compute Cores)** (Impact: 41.3)
    * *Intent:* """Remove any namespace declarations from a subtree that are not used by any of its elements (or att...
  * `_tagMatches` **(Compute Cores)** (Impact: 36.0)
    * *Intent:* """Tests if the node matches namespace URI and tag name. A node matches if it matches both c_href an...
  * `_mapTagsToQnameMatchArray` **(Many-Argument Workhorses)** (Impact: 28.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 287 instances
* *State Mutation (weighted view):* 876
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 366`, Structural Keywords (return/def/void/export) `structural_boundaries: 237`, Calls & Signatures With Arguments `args: 91`, Function Declarations `func_start: 91`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 34`, State Mutation `state_mutation: 302`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 44`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 52`, Documentation Blocks `doc: 46`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.799
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lxml-6.0.2/src/lxml/html/__init__.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.794)
- **Top Global Matches:** file_cluster_12: 7.794, file_cluster_15: 8.044, file_cluster_16: 8.669
- **Magnitude:** 1782.18 | **LOC:** 1928 | **CtrlFlow:** 31.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **14**; blast radius 24.312; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (86.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.1%)
- **Documentation Coverage:** 55.5066% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fromstring` **(Many-Argument Workhorses)** (Impact: 63.7)
    * *Intent:* """ Parse the html, returning a single element/document. This tries to minimally parse the chunk of ...
  * `iterlinks` **(Compute Cores)** (Impact: 46.9)
    * *Intent:* """ Yield (element, attribute, link, pos), where attribute may be None (indicating the link is in th...
  * `fragments_fromstring` **(Many-Argument Workhorses)** (Impact: 33.7)
  * `rewrite_links` **(Many-Argument Workhorses)** (Impact: 31.5)
  * `fragment_fromstring` **(Many-Argument Workhorses)** (Impact: 29.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 237 instances
* *State Mutation (weighted view):* 751
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 296`, Structural Keywords (return/def/void/export) `structural_boundaries: 340`, Calls & Signatures With Arguments `args: 129`, Function Declarations `func_start: 129`, Class / Struct Declarations `class_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 277`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 11`, Duplicated Logic `duplicate_logic: 6`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 115`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 44`, Documentation Blocks `doc: 73`, Resource Cleanup (close/free/dispose) `cleanup: 24`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 24.312
  * `Betweenness (structural):` 0.002308 | `Closeness (structural):` 0.069407
  * `Imports (Out-Degree: 5):` ..etree, ._setmixin, .defs, collections.abc, copy, functools, lxml.cssselect, os...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `lxml-6.0.2/src/lxml/parser.pxi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.458)
- **Top Global Matches:** file_cluster_12: 7.458, file_cluster_16: 7.735, file_cluster_15: 7.795
- **Magnitude:** 1689.92 | **LOC:** 2072 | **CtrlFlow:** 26.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **13** in-repo importer(s); it depends on **2**; blast radius 13.137; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.5%), Complexity Load (formerly Cognitive Load) (73.6%)
- **Documentation Coverage:** 72.2222% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 69.2)
  * `feed` **(Many-Argument Workhorses)** (Impact: 66.8)
    * *Intent:* """feed(self, data) Feeds data to the parser. The argument should be an 8-bit string buffer containi...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 37.5)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 25.8)
  * `copyToBuffer` **(Stateful Encapsulated Methods)** (Impact: 22.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 320 instances
* *State Mutation (weighted view):* 1043
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 318`, Structural Keywords (return/def/void/export) `structural_boundaries: 185`, Calls & Signatures With Arguments `args: 76`, Function Declarations `func_start: 76`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 403`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 3`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 15`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 55`, Documentation Blocks `doc: 30`, Resource Cleanup (close/free/dispose) `cleanup: 35`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 13.137
  * `Betweenness (structural):` 0.001015 | `Closeness (structural):` 0.059305
  * `Imports (Out-Degree: 2):` types, warnings
  * `Imported By (In-Degree: 13):` (Excluded from Brief to save tokens)

### `lxml-6.0.2/src/lxml/tests/test_objectify.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.907)
- **Top Global Matches:** file_cluster_15: 7.907, file_cluster_12: 9.208, file_cluster_13: 9.487
- **Magnitude:** 1657.56 | **LOC:** 2758 | **CtrlFlow:** 6.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 1.799; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (43.2%), Guard Balance (formerly Safety Score) (42.0%), Connectivity (formerly Api Exposure) (13.5%)
- **Documentation Coverage:** 99.1209% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_standard_lookup_fuzz` **(Defensive Guards)** (Impact: 17.7)
  * `test_schema_types_prefixed` **(I/O & Config Routines)** (Impact: 11.9)
  * `test_schema_types` **(I/O & Config Routines)** (Impact: 11.8)
  * `test_standard_lookup` **(Defensive Guards)** (Impact: 10.8)
  * `test_getslice_partial` **(Compute Cores)** (Impact: 10.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 112 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 796
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 129`, Structural Keywords (return/def/void/export) `structural_boundaries: 267`, Calls & Signatures With Arguments `args: 214`, Function Declarations `func_start: 214`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 572`, Commented-Out Code `dead_code: 2`, Unreferenced Definitions `unreferenced_by_name: 206`
* *Architecture:* Public / Exported Surface `api: 218`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 96`, Documentation Blocks `doc: 5`, Test Assertions `test: 943`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.799
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` .common_imports, datetime, lxml, operator, pickle, random, unittest
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lxml-6.0.2/src/lxml/html/_difflib.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.305)
- **Top Global Matches:** file_cluster_4: 6.305, file_cluster_6: 9.288, file_cluster_12: 12.071
- **Magnitude:** 1268.06 | **LOC:** 2107 | **CtrlFlow:** 29.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 2.582; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (55.3%)
- **Documentation Coverage:** 55.3846% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_mdiff` **(Many-Argument Workhorses)** (Impact: 111.4)
  * `find_longest_match` **(Many-Argument Workhorses)** (Impact: 64.4)
    * *Intent:* """Find longest matching block in a[alo:ahi] and b[blo:bhi]. By default it will find the longest mat...
  * `_fancy_replace` **(Many-Argument Workhorses)** (Impact: 49.8)
  * `context_diff` **(Many-Argument Workhorses)** (Impact: 48.8)
    * *Intent:* # See http://www.unix.org/single_unix_specification/
  * `unified_diff` **(Many-Argument Workhorses)** (Impact: 39.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 190 instances
* *State Mutation (weighted view):* 600
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 175`, Structural Keywords (return/def/void/export) `structural_boundaries: 135`, Calls & Signatures With Arguments `args: 40`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 220`, Commented-Out Code `dead_code: 1`
* *Architecture:* Public / Exported Surface `api: 28`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 18`, Documentation Blocks `doc: 21`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.582
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.004865
  * `Imports (Out-Degree: 0):` collections, cython, heapq, re, types
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lxml-6.0.2/src/lxml/tests/test_xslt.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.33)
- **Top Global Matches:** file_cluster_15: 7.33, file_cluster_12: 8.508, file_cluster_11: 8.911
- **Magnitude:** 996.88 | **LOC:** 2084 | **CtrlFlow:** 2.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 1.799; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (54.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (38.6%), Connectivity (formerly Api Exposure) (12.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `execute` **(Defensive Guards)** (Impact: 12.8)
  * `execute` **(Defensive Guards)** (Impact: 12.7)
  * `test_extension_element_apply_templates_remove_blank_text` **(Defensive Guards)** (Impact: 8.7)
  * `test_extension_element_apply_templates` **(Compute Cores)** (Impact: 8.6)
  * `test_xslt_document_error` **(Defensive Guards)** (Impact: 8.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 23 instances
* *State Mutation (weighted view):* 451
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 28`, Structural Keywords (return/def/void/export) `structural_boundaries: 224`, Calls & Signatures With Arguments `args: 126`, Function Declarations `func_start: 126`, Class / Struct Declarations `class_start: 28`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 405`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 6`, Unreferenced Definitions `unreferenced_by_name: 98`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 149`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Documentation Blocks `doc: 6`, Test Assertions `test: 298`, Resource Cleanup (close/free/dispose) `cleanup: 41`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.799
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` .common_imports, contextlib, copy, gzip, io, os.path, tempfile, textwrap...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lxml-6.0.2/src/lxml/saxparser.pxi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.907)
- **Top Global Matches:** file_cluster_12: 6.907, file_cluster_7: 9.216, file_cluster_5: 9.635
- **Magnitude:** 996.0 | **LOC:** 876 | **CtrlFlow:** 24.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); blast radius 2.989; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (60.0%)
- **Documentation Coverage:** 77.0492% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_handleSaxTargetStart` **(Many-Argument Workhorses)** (Impact: 73.1)
  * `_handleSaxStart` **(Many-Argument Workhorses)** (Impact: 40.2)
  * `_connectEvents` **(Stateful Encapsulated Methods)** (Impact: 24.6)
    * *Intent:* """Wrap original SAX2 callbacks to collect parse events without parser target. """
  * `_connectTarget` **(Stateful Encapsulated Methods)** (Impact: 21.3)
    * *Intent:* """Wrap original SAX2 callbacks to call into parser target. """
  * `_pushSaxStartEvent` **(Many-Argument Workhorses)** (Impact: 20.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 156 instances
* *State Mutation (weighted view):* 502
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 131`, Structural Keywords (return/def/void/export) `structural_boundaries: 101`, Calls & Signatures With Arguments `args: 54`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 26`, State Mutation `state_mutation: 190`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 12`, Resource Cleanup (close/free/dispose) `cleanup: 29`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.989
  * `Betweenness (structural):` 2.3e-05 | `Closeness (structural):` 0.008108
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `lxml-6.0.2/src/lxml/html/diff.py` (PYTHON | Tier 4)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 5.977)
- **Top Global Matches:** file_cluster_12: 5.977, file_cluster_15: 7.598, file_cluster_4: 8.228
- **Magnitude:** 930.02 | **LOC:** 973 | **CtrlFlow:** 25.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **13**; blast radius 5.522; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.5%), Test Surface (formerly Verification) (80.0%), Connectivity (formerly Api Exposure) (54.7%)
- **Documentation Coverage:** 45.7447% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `cleanup_delete` **(Compute Cores)** (Impact: 43.6)
    * *Intent:* """ Cleans up any DEL_START/DEL_END markers in the document, replacing them with <del></del>. To do ...
  * `flatten_el` **(Compute Cores)** (Impact: 31.3)
    * *Intent:* """ Takes an lxml element el, and generates all the text chunks for that tag. Each start tag is a ch...
  * `fixup_chunks` **(Defensive Guards)** (Impact: 20.9)
    * *Intent:* """ This function takes a list of chunks and produces a list of tokens. """
  * `mark_unbalanced` **(Compute Cores)** (Impact: 18.1)
  * `_move_el_inside_block` **(Stateful Encapsulated Methods)** (Impact: 17.2)
    * *Intent:* """ helper for _fixup_ins_del_tags; actually takes the <ins> etc tags and moves them inside any bloc...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 169 instances
* *State Mutation (weighted view):* 535
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 120`, Structural Keywords (return/def/void/export) `structural_boundaries: 160`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 48`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 197`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 49`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 33`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 5.522
  * `Betweenness (structural):` 0.000198 | `Closeness (structural):` 0.005405
  * `Imports (Out-Degree: 6):` ._difflib, .defs, cython, cython.cimports.lxml.html._difflib, difflib, functools, html, inspect...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lxml-6.0.2/src/lxml/extensions.pxi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.84)
- **Top Global Matches:** file_cluster_12: 6.84, file_cluster_7: 9.25, file_cluster_5: 9.597
- **Magnitude:** 891.46 | **LOC:** 831 | **CtrlFlow:** 26.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 9.843; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (98.0%), Guard Balance (formerly Safety Score) (80.3%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 84.4828% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 47.8)
  * `_unpackNodeSetEntry` **(Many-Argument Workhorses)** (Impact: 38.5)
  * `_unwrapXPathObject` **(Compute Cores)** (Impact: 27.4)
  * `match` **(Many-Argument Workhorses)** (Impact: 18.3)
  * `_buildElementStringResult` **(Many-Argument Workhorses)** (Impact: 17.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 142 instances
* *State Mutation (weighted view):* 453
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 154`, Structural Keywords (return/def/void/export) `structural_boundaries: 96`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 46`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 169`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 25`
* *Architecture:* Public / Exported Surface `api: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 9`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 9.843
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.036221
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lxml-6.0.2/src/lxml/includes/xmlerror.pxd` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 5.74)
- **Top Global Matches:** file_cluster_2: 5.74, file_cluster_15: 7.632, file_cluster_17: 7.686
- **Magnitude:** 838.54 | **LOC:** 861 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (9.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `xmlSetGenericErrorFunc` **(State Mutators)** (Impact: 1.8)
  * `xmlSetStructuredErrorFunc` **(State Mutators)** (Impact: 1.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 3`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 2`
* *Risk/State:* State Mutation `state_mutation: 818`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 1.799
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lxml-6.0.2/buildlibxml.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.308)
- **Top Global Matches:** file_cluster_4: 7.308, file_cluster_6: 10.583, file_cluster_12: 11.525
- **Magnitude:** 825.44 | **LOC:** 700 | **CtrlFlow:** 21.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **17**; blast radius 2.781; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.2%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.9%)
- **Documentation Coverage:** 43.2203% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build_libs` **(Many-Argument Workhorses)** (Impact: 94.3)
  * `download_library` **(Many-Argument Workhorses)** (Impact: 31.4)
  * `unpack_tarball` **(Compute Cores)** (Impact: 30.3)
  * `download_and_extract_windows_binaries` **(Compute Cores)** (Impact: 28.7)
  * `read_url` **(Many-Argument Workhorses)** (Impact: 13.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 133 instances
* *Async & Concurrency (weighted view):* 12
* *State Mutation (weighted view):* 442
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 106`, Structural Keywords (return/def/void/export) `structural_boundaries: 111`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 31`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 176`
* *Architecture:* File & Network I/O `io: 18`, Public / Exported Surface `api: 28`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Documentation Blocks `doc: 4`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.781
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.003604
  * `Imports (Out-Degree: 0):` contextlib, email.message, ftplib, hashlib, json, multiprocessing, os, platform...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lxml-6.0.2/src/lxml/xslt.pxi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.258)
- **Top Global Matches:** file_cluster_12: 7.258, file_cluster_4: 7.986, file_cluster_16: 7.996
- **Magnitude:** 805.72 | **LOC:** 958 | **CtrlFlow:** 21.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 2.836; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.8%), Complexity Load (formerly Cognitive Load) (65.3%)
- **Documentation Coverage:** 65.3846% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__call__` **(Many-Argument Workhorses)** (Impact: 80.6)
    * *Intent:* """__call__(self, _input, profile_run=False, **kw) Execute the XSL transformation on a tree or Eleme...
  * `__getbuffer__` **(Stateful Encapsulated Methods)** (Impact: 25.6)
  * `write_output` **(Many-Argument Workhorses)** (Impact: 23.8)
    * *Intent:* """write_output(self, file, *, compression=0) Serialise the XSLT output to a file or file-like objec...
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 22.2)
  * `_convert_xslt_parameters` **(Many-Argument Workhorses)** (Impact: 22.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 128 instances
* *State Mutation (weighted view):* 433
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 124`, Structural Keywords (return/def/void/export) `structural_boundaries: 87`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 41`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 177`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Documentation Blocks `doc: 19`, Resource Cleanup (close/free/dispose) `cleanup: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.836
  * `Betweenness (structural):` 5.6e-05 | `Closeness (structural):` 0.006081
  * `Imports (Out-Degree: 3):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lxml-6.0.2/src/lxml/xmlerror.pxi` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.036)
- **Top Global Matches:** file_cluster_12: 7.036, file_cluster_15: 7.522, file_cluster_16: 7.676
- **Magnitude:** 772.88 | **LOC:** 1663 | **CtrlFlow:** 20.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **1**; blast radius 2.603; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (97.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.7%)
- **Documentation Coverage:** 56.8182% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_receiveGenericError` **(Many-Argument Workhorses)** (Impact: 64.7)
  * `_setError` **(Stateful Encapsulated Methods)** (Impact: 22.3)
  * `_receiveGeneric` **(Many-Argument Workhorses)** (Impact: 15.0)
  * `_buildParseException` **(Compute Cores)** (Impact: 14.9)
  * `_buildExceptionMessage` **(Compute Cores)** (Impact: 14.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 115 instances
* *State Mutation (weighted view):* 388
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 103`, Structural Keywords (return/def/void/export) `structural_boundaries: 116`, Calls & Signatures With Arguments `args: 68`, Function Declarations `func_start: 68`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 158`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 22`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 29`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.603
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.005405
  * `Imports (Out-Degree: 0):` logging
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lxml-6.0.2/setupinfo.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.995)
- **Top Global Matches:** file_cluster_12: 7.995, file_cluster_4: 8.374, file_cluster_15: 10.425
- **Magnitude:** 758.98 | **LOC:** 563 | **CtrlFlow:** 33.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **14**; blast radius 2.309; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (87.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (78.1%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ext_modules` **(Many-Argument Workhorses)** (Impact: 116.4)
  * `find_dependencies` **(Compute Cores)** (Impact: 19.8)
  * `option_value` **(Compute Cores)** (Impact: 18.4)
  * `get_library_versions` **(I/O & Config Routines)** (Impact: 16.1)
  * `cflags` **(Compute Cores)** (Impact: 12.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 137 instances
* *State Mutation (weighted view):* 432
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 127`, Structural Keywords (return/def/void/export) `structural_boundaries: 106`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 158`
* *Architecture:* File & Network I/O `io: 6`, Public / Exported Surface `api: 25`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.309
  * `Betweenness (structural):` 7e-06 | `Closeness (structural):` 0.002703
  * `Imports (Out-Degree: 2):` Cython.Build, Cython.Compiler, Cython.Compiler.Version, buildlibxml, distutils, distutils.core, distutils.errors, io...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lxml-6.0.2/benchmark/benchbase.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.156)
- **Top Global Matches:** file_cluster_12: 7.156, file_cluster_7: 9.529, file_cluster_5: 9.922
- **Magnitude:** 740.72 | **LOC:** 582 | **CtrlFlow:** 19.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **11**; blast radius 6.897; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.3%), Complexity Load (formerly Cognitive Load) (81.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 89.1089% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `runBench` **(Many-Argument Workhorses)** (Impact: 44.1)
  * `benchmarks` **(Defensive Guards)** (Impact: 26.9)
    * *Intent:* """Returns a list of all benchmarks. A benchmark is a tuple containing a method name and a list of t...
  * `buildSuites` **(Compute Cores)** (Impact: 18.8)
    * *Intent:* ############################################################ # Prepare and run benchmark suites ####...
  * `__init__` **(Many-Argument Workhorses)** (Impact: 17.8)
  * `main` **(Defensive Guards)** (Impact: 16.6)
    * *Intent:* ############################################################ # Main program ########################...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 112 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 1
* *State Mutation (weighted view):* 390
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 88`, Structural Keywords (return/def/void/export) `structural_boundaries: 102`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 40`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 166`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 37`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.897
  * `Betweenness (structural):` 2.2e-05 | `Closeness (structural):` 0.010811
  * `Imports (Out-Degree: 1):` contextlib, copy, functools, gc, itertools, lxml, re, string...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `lxml-6.0.2/test.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.734)
- **Top Global Matches:** file_cluster_12: 7.734, file_cluster_4: 7.903, file_cluster_15: 10.056
- **Magnitude:** 729.28 | **LOC:** 622 | **CtrlFlow:** 30.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 2.309; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (53.7%)
- **Documentation Coverage:** 23.5849% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main` **(Compute Cores)** (Impact: 80.4)
    * *Intent:* """Main program."""
  * `get_test_files` **(Compute Cores)** (Impact: 21.4)
    * *Intent:* """Returns a list of test module filenames."""
  * `visit` **(Compute Cores)** (Impact: 20.8)
  * `get_test_cases` **(Many-Argument Workhorses)** (Impact: 19.4)
    * *Intent:* """Returns a list of test cases from a given list of test modules."""
  * `run` **(Compute Cores)** (Impact: 16.9)
    * *Intent:* """Run the given test case or test suite."""
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 121 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 395
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 118`, Structural Keywords (return/def/void/export) `structural_boundaries: 77`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 25`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 153`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* File & Network I/O `io: 13`, Public / Exported Surface `api: 25`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 15`, Test Assertions `test: 10`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.309
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.002703
  * `Imports (Out-Degree: 0):` coverage, curses, getopt, logging, os, re, sys, time...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lxml-6.0.2/src/lxml/doctestcompare.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.962)
- **Top Global Matches:** file_cluster_12: 6.962, file_cluster_4: 7.26, file_cluster_15: 7.732
- **Magnitude:** 704.7 | **LOC:** 489 | **CtrlFlow:** 27.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **6**; blast radius 6.132; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.3%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (71.5%)
- **Documentation Coverage:** 93.8462% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `compare_docs` **(Compute Cores)** (Impact: 35.4)
  * `collect_diff_tag` **(Compute Cores)** (Impact: 31.3)
  * `collect_diff` **(Many-Argument Workhorses)** (Impact: 31.2)
  * `format_doc` **(Many-Argument Workhorses)** (Impact: 23.7)
  * `get_parser` **(Compute Cores)** (Impact: 18.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 115 instances
* *State Mutation (weighted view):* 379
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 82`, Structural Keywords (return/def/void/export) `structural_boundaries: 109`, Calls & Signatures With Arguments `args: 32`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 149`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 33`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 6.132
  * `Betweenness (structural):` 2.2e-05 | `Closeness (structural):` 0.010811
  * `Imports (Out-Degree: 1):` cgi, doctest, html, lxml, re, sys
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `lxml-6.0.2/doc/s5/ep2008/atom.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.481)
- **Top Global Matches:** file_cluster_12: 6.481, file_cluster_15: 6.567, file_cluster_16: 6.763
- **Magnitude:** 627.92 | **LOC:** 627 | **CtrlFlow:** 15.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 1.799; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.6%)
- **Documentation Coverage:** 81.7204% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_html__get` **(Stateful Encapsulated Methods)** (Impact: 12.9)
    * *Intent:* """ Gives the parsed HTML of element's content. May return an HtmlElement (from lxml.html) or an XHT...
  * `_html__set` **(Stateful Encapsulated Methods)** (Impact: 11.8)
  * `rel_links` **(Compute Cores)** (Impact: 11.0)
    * *Intent:* """ Return all the links with the given ``rel`` attribute. The default relation is ``'alternate'``, ...
  * `__get__` **(Compute Cores)** (Impact: 10.5)
  * `lookup` **(Compute Cores)** (Impact: 10.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 81 instances
* *State Mutation (weighted view):* 317
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 67`, Structural Keywords (return/def/void/export) `structural_boundaries: 184`, Calls & Signatures With Arguments `args: 70`, Function Declarations `func_start: 69`, Class / Struct Declarations `class_start: 23`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 155`, Commented-Out Code `dead_code: 2`, FIXME / HACK Markers `fragile_debt: 5`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 39`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 22`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.799
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` cgi, copy, datetime, lxml, lxml.etree, lxml.html, uuid
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lxml-6.0.2/doc/s5/ui/default/slides.js` (JAVASCRIPT | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.994)
- **Top Global Matches:** file_cluster_4: 6.994, file_cluster_15: 10.114, file_cluster_9: 10.852
- **Magnitude:** 598.72 | **LOC:** 552 | **CtrlFlow:** 36.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 2.105; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (89.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `keys` **(Compute Cores)** (Impact: 59.7)
    * *Intent:* // 'keys' code adapted from MozPoint (http://mozpoint.mozdev.org/)
  * `go` **(Compute Cores)** (Impact: 28.9)
  * `getIncrementals` **(Compute Cores)** (Impact: 21.5)
  * `clicker` **(Compute Cores)** (Impact: 19.2)
  * `findSlide` **(Compute Cores)** (Impact: 13.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 93 instances
* *State Mutation (weighted view):* 283
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 152`, Structural Keywords (return/def/void/export) `structural_boundaries: 131`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 30`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 97`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Async & Concurrency `concurrency: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 2.105
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.002703
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lxml-6.0.2/doc/s5/lxml-ep2008.html` (HTML | Tier 2)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 5.447)
- **Top Global Matches:** file_cluster_13: 5.447, file_cluster_2: 8.01, file_cluster_11: 8.468
- **Magnitude:** 593.66 | **LOC:** 1359 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 1.799; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (11.6%), Debt Markers (formerly Tech Debt) (8.9%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 1925`, Calls & Signatures With Arguments `args: 82`, Function Declarations `func_start: 2`, Class / Struct Declarations `class_start: 178`
* *Risk/State:* TODO / Stub Markers `planned_debt: 4`
* *Architecture:* File & Network I/O `io: 19`, Public / Exported Surface `api: 64`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.799
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` opera.css, outline.css, print.css, slides.css, slides.js
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `lxml-6.0.2/doc/html/capi.html` (HTML) | Magnitude: 0.02 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 85), Decorators, Annotations & Attributes (decorators: 79), Variable Declarations (core_var_decl: 58), snake_case Names (design_snake_case: 58)
- `lxml-6.0.2/doc/html/compatibility.html` (HTML) | Magnitude: 0.02 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 146), Decorators, Annotations & Attributes (decorators: 136), Variable Declarations (core_var_decl: 68), snake_case Names (design_snake_case: 68)
- `lxml-6.0.2/doc/html/index.html` (HTML) | Magnitude: 0.03 | Delta: **0.131** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: File & Network I/O (io: 231), Decorators, Annotations & Attributes (decorators: 143), Variable Declarations (core_var_decl: 131), snake_case Names (design_snake_case: 131)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `lxml-6.0.2/doc/s5/ui/default/pretty.css` (CSS) | Magnitude: 0.94 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Class / Struct Declarations (class_start: 297), Space Indentation (indent_spaces: 13), Commented-Out Code (dead_code: 6), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 4)
- `lxml-6.0.2/src/lxml/html/html5parser.py` (PYTHON) | Magnitude: 252.7 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 121), Structural Keywords (return/def/void/export) (structural_boundaries: 50), Variable Declarations (core_var_decl: 46), snake_case Names (design_snake_case: 46)
- `lxml-6.0.2/src/lxml/tests/test_elementtree.py` (PYTHON) | Magnitude: 3508.72 | Delta: **0.073** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 3956), State Mutation (state_mutation: 1555), Variable Declarations (core_var_decl: 1381), Test Assertions (test: 1107)
- `lxml-6.0.2/src/lxml/html/_html5builder.py` (PYTHON) | Magnitude: 113.66 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 63), State Mutation (state_mutation: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Variable Declarations (core_var_decl: 14)
- `lxml-6.0.2/doc/s5/ep2008/atom.py` (PYTHON) | Magnitude: 627.92 | Delta: **0.086** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 404), Structural Keywords (return/def/void/export) (structural_boundaries: 184), State Mutation (state_mutation: 155), Variable Declarations (core_var_decl: 132)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `lxml-6.0.2/src/lxml/html/tests/test_select.py` (PYTHON) | Magnitude: 31.18 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 29), Test Assertions (test: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Calls & Signatures With Arguments (args: 7)
- `lxml-6.0.2/doc/html/FAQ.html` (HTML) | Magnitude: 0.13 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 813), Decorators, Annotations & Attributes (decorators: 713), Variable Declarations (core_var_decl: 317), snake_case Names (design_snake_case: 317)
- `lxml-6.0.2/doc/html/html5parser.html` (HTML) | Magnitude: 0.02 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Decorators, Annotations & Attributes (decorators: 65), Structural Keywords (return/def/void/export) (structural_boundaries: 57), Variable Declarations (core_var_decl: 47), snake_case Names (design_snake_case: 47)
- `lxml-6.0.2/benchmark/bench_xpath.py` (PYTHON) | Magnitude: 81.56 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 73), Decorators, Annotations & Attributes (decorators: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Branches & Conditionals (branch: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `lxml-6.0.2/benchmark/bench_xslt.py` (PYTHON) | Magnitude: 5.7 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 5), Space Indentation (indent_spaces: 5), Public / Exported Surface (api: 2), Imports & Includes (import: 2)
- `lxml-6.0.2/src/lxml/tests/test_external_document.py` (PYTHON) | Magnitude: 59.58 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 71), State Mutation (state_mutation: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 19), Test Assertions (test: 17)
- `lxml-6.0.2/src/lxml/html/builder.py` (PYTHON) | Magnitude: 140.74 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: State Mutation (state_mutation: 133), Variable Declarations (core_var_decl: 133), UPPER_CASE Names (design_upper_case: 133), Short Names (design_short_vars: 30)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `lxml-6.0.2/src/lxml/html/__init__.py` -> **Severity: 0.231** (Bridge: 0.0023 * Flux: 100.0%)
- `lxml-6.0.2/src/lxml/parser.pxi` -> **Severity: 0.102** (Bridge: 0.001 * Flux: 100.0%)
- `lxml-6.0.2/src/lxml/cssselect.py` -> **Severity: 0.081** (Bridge: 0.0008 * Flux: 99.9999%)
- `lxml-6.0.2/src/lxml/etree.pyx` -> **Severity: 0.078** (Bridge: 0.0008 * Flux: 100.0%)
- `lxml-6.0.2/src/lxml/xpath.pxi` -> **Severity: 0.037** (Bridge: 0.0004 * Flux: 99.998%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `lxml-6.0.2/src/lxml/__init__.py` -> **Severity: 6.743** (Embedded: 0.1104 * Error Risk: 61.0979%)
- `lxml-6.0.2/doc/html/apidoc/_static/_sphinx_javascript_frameworks_compat.js` -> **Severity: 6.235** (Embedded: 0.0865 * Error Risk: 72.0932%)
- `lxml-6.0.2/src/lxml/html/__init__.py` -> **Severity: 5.35** (Embedded: 0.0694 * Error Risk: 77.0753%)
- `lxml-6.0.2/doc/html/apidoc/_static/sphinx_highlight.js` -> **Severity: 5.259** (Embedded: 0.0865 * Error Risk: 60.8044%)
- `lxml-6.0.2/doc/html/apidoc/_static/doctools.js` -> **Severity: 4.963** (Embedded: 0.0865 * Error Risk: 57.3874%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `lxml-6.0.2/src/lxml/tests/common_imports.py` -> **Severity: 2187.068** (Blast Radius: 23.379 * Doc Risk: 93.5484%)
- `lxml-6.0.2/src/lxml/cssselect.py` -> **Severity: 1562.9** (Blast Radius: 15.629 * Doc Risk: 100.0%)
- `lxml-6.0.2/src/lxml/html/__init__.py` -> **Severity: 1349.476** (Blast Radius: 24.312 * Doc Risk: 55.5066%)
- `lxml-6.0.2/src/lxml/_elementpath.py` -> **Severity: 1203.742** (Blast Radius: 12.311 * Doc Risk: 97.7778%)
- `lxml-6.0.2/src/lxml/etree.pyx` -> **Severity: 1181.303** (Blast Radius: 21.619 * Doc Risk: 54.6419%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 150 literal sites + 5 sites through wrappers = 155
- **`panics_and_aborts`:** 526 literal sites + 11 sites through wrappers = 537

- `decode` (function, panics_and_aborts, primitive): 7 call sites in 1 files -- `lxml-6.0.2/src/lxml/html/_difflib.py`
- `print_deprecated_option` (function, debug_prints, primitive): 3 call sites in 1 files -- `lxml-6.0.2/setupinfo.py`
- `_raise_serialization_error` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `lxml-6.0.2/src/lxml/serializer.pxi`
- `annotate` (function, debug_prints, primitive): 1 call sites in 1 files -- `lxml-6.0.2/src/lxml/html/_diffcommand.py`
- `annotate` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `lxml-6.0.2/src/lxml/html/_diffcommand.py`
- `remote_listdir` (function, debug_prints, primitive): 1 call sites in 1 files -- `lxml-6.0.2/buildlibxml.py`
- `schematron_schema_valid` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `lxml-6.0.2/src/lxml/isoschematron/__init__.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 15007 call pairs -- scoped 20.7%, unique 0.0%, ambiguous 25.0%, external 54.3%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 14210 | 21.2% | 0.0% | 26.4% | 52.4% |
| javascript | 370 | 23.0% | 0.0% | 1.1% | 75.9% |
| html | 354 | 0.0% | 0.0% | 0.0% | 100.0% |
| c | 54 | 3.7% | 0.0% | 0.0% | 96.3% |
| shell | 18 | 33.3% | 0.0% | 0.0% | 66.7% |
| embedded_python | 1 | 100.0% | 0.0% | 0.0% | 0.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 159 source files by call graph, 7 headers by include count, 179 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `lxml-6.0.2/src/lxml/etree.pyx` | 43 (+16 possible) | 353 | 203 |
| `lxml-6.0.2/src/lxml/apihelpers.pxi` | 23 | 266 | 505 |
| `lxml-6.0.2/src/lxml/parser.pxi` | 16 (+8 possible) | 36 | 132 |
| `lxml-6.0.2/src/lxml/xmlerror.pxi` | 14 | 29 | 46 |
| `lxml-6.0.2/src/lxml/proxy.pxi` | 13 | 36 | 77 |

| Header | Files that include it |
|---|---|
| `lxml-6.0.2/src/lxml/etree.h` | 1 |
| `lxml-6.0.2/src/lxml/lxml.etree.h` | 1 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| docutils | 3 | 9 | 0 |
| html5lib | 3 | 4 | 0 |
| urlparse | 3 | 3 | 0 |
| cython | 2 | 3 | 0 |
| setuptools | 2 | 2 | 0 |
| urllib2 | 2 | 2 | 0 |
| BeautifulSoup | 1 | 1 | 0 |
| Cython | 1 | 3 | 0 |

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
