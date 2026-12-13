# ARCHITECTURAL_BRIEF: pygments
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/pygments/pygments.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 1476 analyzed artifact(s), 106796 LOC.
- **Load-bearing artifact:** `pygments/token.py` -- 296 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `tests/examplefiles/rust/eval.rs` -- pulls in 37 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `tests/examplefiles/asc/id_ecdsa` at magnitude 5000.0 (structural weight, not risk).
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
| Total Artifacts | 2709 |
| Analyzed Artifacts (Scanned) | 1476 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 1233 |
| Total LOC | 106796 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 54.5% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.3971 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.479 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 0.1% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 1.8479 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 31 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PLAINTEXT | 783 | 2 | 53.0% |
| PYTHON | 378 | 77298 | 25.6% |
| HTML | 141 | 1584 | 9.6% |
| SCALA | 26 | 433 | 1.8% |
| JAVASCRIPT | 10 | 452 | 0.7% |
| PERL | 9 | 2095 | 0.6% |
| MAKEFILE | 7 | 1785 | 0.5% |
| RUBY | 7 | 2072 | 0.5% |
| CPP | 6 | 1700 | 0.4% |
| LUA | 6 | 443 | 0.4% |
| SHELL | 5 | 1182 | 0.3% |
| SCHEME | 5 | 1659 | 0.3% |
| C | 5 | 3596 | 0.3% |
| HASKELL | 5 | 1132 | 0.3% |
| JAVA | 5 | 482 | 0.3% |
| YAML | 4 | 352 | 0.3% |
| CSS | 4 | 122 | 0.3% |
| ASSEMBLY | 4 | 249 | 0.3% |
| GROOVY | 4 | 95 | 0.3% |
| JSON | 3 | 58 | 0.2% |
| ADA | 3 | 225 | 0.2% |
| FORTRAN | 3 | 588 | 0.2% |
| GLSL | 3 | 94 | 0.2% |
| PHP | 3 | 294 | 0.2% |
| BATCH | 2 | 347 | 0.1% |
| M4 | 2 | 11 | 0.1% |
| CSHARP | 2 | 249 | 0.1% |
| EASYTRIEVE | 2 | 24 | 0.1% |
| ERLANG | 2 | 117 | 0.1% |
| REXX | 2 | 66 | 0.1% |
| GO | 2 | 25 | 0.1% |
| MATLAB | 2 | 22 | 0.1% |
| NIM | 2 | 802 | 0.1% |
| POWERSHELL | 2 | 98 | 0.1% |
| SQLITE | 2 | 59 | 0.1% |
| TYPESCRIPT | 2 | 38 | 0.1% |
| DOCKERFILE | 1 | 9 | 0.1% |
| COBOL | 1 | 2071 | 0.1% |
| BLP | 1 | 28 | 0.1% |
| CRYSTAL | 1 | 1771 | 0.1% |
| CSD | 1 | 15 | 0.1% |
| DART | 1 | 17 | 0.1% |
| ELIXIR | 1 | 164 | 0.1% |
| FSHARP | 1 | 508 | 0.1% |
| JCL | 1 | 26 | 0.1% |
| JULIA | 1 | 286 | 0.1% |
| KOTLIN | 1 | 40 | 0.1% |
| MARKDOWN | 1 | 0 | 0.1% |
| NIX | 1 | 65 | 0.1% |
| OBJECTIVE-C | 1 | 113 | 0.1% |
| OCAML | 1 | 831 | 0.1% |
| APEX | 1 | 10 | 0.1% |
| PROTO | 1 | 21 | 0.1% |
| RUST | 1 | 487 | 0.1% |
| SOLIDITY | 1 | 88 | 0.1% |
| R | 1 | 135 | 0.1% |
| SWIFT | 1 | 39 | 0.1% |
| XML | 1 | 0 | 0.1% |
| ZIG | 1 | 222 | 0.1% |

## 4.1 SOURCE ENCODINGS
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 1472 |
| unknown | unknown | 2 |
| utf-8 | bom | 2 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 66%, Declarative / Non-Code 16%, Compute Cores Files 4%, Parameter Forwarders Files 4%, Large Core Modules (3) 3%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 691 | 46.8% |
| Unknown | 2 | 0.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 782 | 53.0% |
| Static: Minified & Vendor Opaque Mass | 1 | 0.1% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 1233*

**Composition by Extension & Reason:**
- `.output`: 662x Excluded (Unsupported Extension: '.output'), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `no_extension`: 31x Unsupported Format (.undeterminable), 6x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (Unsupported Extension: '.dylan-console')
- `.rst`: 24x Excluded (ignored directory: docs), 9x Excluded (Unsupported Extension: '.rst')
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 24 LOC), 1x Excluded (Machine-Generated Source Code Signature: 996 LOC), 1x Excluded (Machine-Generated Source Code Signature: 1645 LOC)
- `.graphql`: 14x Excluded (Unsupported Extension: '.graphql')
- `.png`: 7x Excluded (Explicitly Denied Extension: '.png')
- `.conf`: 7x Excluded (Unsupported Extension: '.conf')
- `.pytb`: 7x Excluded (Unsupported Extension: '.pytb')
- `.dtd`: 4x Excluded (Unsupported Extension: '.dtd')
- `.mcschema`: 4x Excluded (Unsupported Extension: '.mcschema')
- `.sed`: 4x Excluded (Unsupported Extension: '.sed')
- `.srcinfo`: 4x Excluded (Unsupported Extension: '.SRCINFO')
- `.ul4`: 4x Excluded (Unsupported Extension: '.ul4')
- `.toc`: 4x Excluded (Unsupported Extension: '.toc')
- `.ent`: 3x Excluded (Unsupported Extension: '.ent')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 99.7 | 8.8 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 92.2 | 37.7 | 52.6 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 3.6 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 4.7 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 93.9 | 8.2 | 4.2 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 1.0 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 40.0 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 34.4 | 0.4 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 3.2 | 0.8 | 1.6 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 54.0 | 8.2 | 13.4 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 35.9 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 530 | 97 | 0 | `tests/examplefiles/cpp/example.cpp` |
| cleanup | 177 | 54 | 0 | `tests/examplefiles/make/Makefile` |
| guards | 1757 | 159 | 1 | `tests/examplefiles/cpp/functions.cpp` |
| danger | 1200 | 172 | 1 | `tests/examplefiles/fish/example.fish` |
| concurrency | 658 | 107 | 0 | `pygments/lexers/webmisc.py` |
| connectivity | 2531 | 419 | 4 | `pygments/lexers/templates.py` |
| io | 929 | 146 | 0 | `tests/examplefiles/html/example.xhtml` |
| crypto | 0 | 0 | 0 | - |
| ipc | 43 | 13 | 0 | `tests/examplefiles/cobol/example.cob` |
| time | 52 | 13 | 0 | `tests/examplefiles/rb/pleac.in.rb` |
| serialization | 43 | 7 | 0 | `tests/examplefiles/cobol/example.cob` |
| regex | 660 | 107 | 0 | `tests/examplefiles/rb/example.rb` |
| events | 46 | 15 | 0 | `doc/_static/demo.js` |
| tests | 422 | 39 | 0 | `tests/test_tnt.py` |
| docs | 1858 | 392 | 3 | `tests/examplefiles/scheme/boot-9.scm` |
| debt | 855 | 129 | 0 | `tests/examplefiles/cr/test.cr` |
| mutation | 27474 | 627 | 38 | `pygments/lexers/templates.py` |
| dead_code | 948 | 179 | 1 | `tests/examplefiles/scheme/boot-9.scm` |
| credential | 8 | 7 | 0 | `pygments/lexers/scripting.py` |
| threat | 27 | 9 | 0 | `tests/examplefiles/php/test.php` |
| ml_ai | 94 | 17 | 0 | `tests/examplefiles/rb/pleac.in.rb` |
| ui | 75 | 18 | 0 | `tests/examplefiles/html/example.xhtml` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `tests/examplefiles/html/example.xhtml` (Hits: 99)
- `pygments/cmdline.py` (Hits: 46)
- `tests/examplefiles/scheme/boot-9.scm` (Hits: 36)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **token.py** (`pygments/token.py`) — 296 inbound connections
2. **lexer.py** (`pygments/lexer.py`) — 233 inbound connections
3. **style.py** (`pygments/style.py`) — 52 inbound connections
4. **util.py** (`pygments/util.py`) — 48 inbound connections
5. **__init__.py** (`pygments/lexers/__init__.py`) — 31 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **eval.rs** (`tests/examplefiles/rust/eval.rs`) — 37 outbound dependencies
2. **other.py** (`pygments/lexers/other.py`) — 23 outbound dependencies
3. **compiled.py** (`pygments/lexers/compiled.py`) — 21 outbound dependencies
4. **AcidStateAdvanced.hs** (`tests/examplefiles/haskell/AcidStateAdvanced.hs`) — 21 outbound dependencies
5. **cmdline.py** (`pygments/cmdline.py`) — 18 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `PyEval_EvalFrameEx` **(Many-Argument Workhorses)** (@ `tests/examplefiles/c/ceval.c`) -> Impact: **871.9** | LOC: 2092
- `ASBeautifier::beautify` **(Many-Argument Workhorses)** (@ `tests/examplefiles/cpp/example.cpp`) -> Impact: **600.8** | LOC: 1155
  * *Intent:* /** * beautify a line of source code. * every line of source code in a source code file should be sent * one after the other to the beautify method. *...
- `psb_zbaseprc_aply` **(Many-Argument Workhorses)** (@ `tests/examplefiles/fortran/zmlrpc.f90`) -> Impact: **380.4** | LOC: 651
- `get_tokens_unprocessed` **(Many-Argument Workhorses)** (@ `pygments/lexers/pascal.py`) -> Impact: **199.9** | LOC: 223
- `main_inner` **(Many-Argument Workhorses)** (@ `pygments/cmdline.py`) -> Impact: **169.1** | LOC: 333
- `mkprintf` **(Many-Argument Workhorses)** (@ `tests/examplefiles/ocaml/format.ml`) -> Impact: **145.6** | LOC: 210
- `factorize` **(Compute Cores)** (@ `tests/examplefiles/rb/pleac.in.rb`) -> Impact: **123.6** | LOC: 577
  * *Intent:* # dunno if an equivalent to Lingua::EN::Inflect exists... # @@PLEAC@@_2.19 #----------------------------- #!/usr/bin/ruby # bigfact - calculating prim...
- `AHCON` **(Many-Argument Workhorses)** (@ `tests/examplefiles/fortranfixed/ahcon.f`) -> Impact: **119.8** | LOC: 340
- `format_pp_token` **(Compute Cores)** (@ `tests/examplefiles/ocaml/format.ml`) -> Impact: **118.2** | LOC: 112
- `get_tokens_unprocessed` **(Many-Argument Workhorses)** (@ `pygments/lexers/data.py`) -> Impact: **112.0** | LOC: 230
  * *Intent:* """Parse JSON data."""

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `pygments/lexers` | 242 | 19079.98 | 8.69% | 5.92% |
| `tests/examplefiles/asc` | 1 | 5000.0 | 0.0% | 0.0% |
| `tests/examplefiles/sml` | 1 | 5000.0 | 0.0% | 0.0% |
| `tests/examplefiles/c` | 4 | 3458.42 | 20.48% | 0.0% |
| `pygments` | 15 | 2798.16 | 37.51% | 2.47% |
| `pygments/formatters` | 12 | 2681.02 | 50.43% | 26.24% |
| `tests/examplefiles/tads3` | 1 | 2318.2 | 3.28% | 0.0% |
| `tests` | 33 | 2294.94 | 14.73% | 0.0% |
| `tests/examplefiles/rb` | 7 | 2134.84 | 14.76% | 0.0% |
| `tests/examplefiles/cpp` | 5 | 1813.5 | 8.28% | 0.0% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `external/moin-parser.py` -> **99.9983%** Exposure
- `.github/workflows/build.yaml` -> **99.9976%** Exposure
- `external/autopygmentize` -> **98.8593%** Exposure
- `pygments/lexers/inferno.py` -> **97.9284%** Exposure
- `scripts/check_sources.py` -> **87.1217%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `doc/_static/demo.js` -> **100.0%** Exposure
- `doc/conf.py` -> **100.0%** Exposure
- `external/moin-parser.py` -> **100.0%** Exposure
- `pygments/cmdline.py` -> **100.0%** Exposure
- `pygments/console.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `tests/examplefiles/scheme/boot-9.scm` -> **84** Orphaned Functions | **0** Duplicates
- `tests/examplefiles/c/example.c` -> **51** Orphaned Functions | **0** Duplicates
- `tests/examplefiles/cr/test.cr` -> **8** Orphaned Functions | **41** Duplicates
- `tests/examplefiles/cobol/example.cob` -> **45** Orphaned Functions | **2** Duplicates
- `tests/examplefiles/cpp/example.cpp` -> **36** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `6` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1467` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `tests/examplefiles/asc/id_ecdsa` (PLAINTEXT | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.597)
- **Top Global Matches:** file_cluster_2: 2.597, file_cluster_17: 5.167, file_cluster_13: 6.436
- **Magnitude:** 5000.0 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.513
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/examplefiles/sml/intsyn.sig` (PLAINTEXT | Tier 0)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.597)
- **Top Global Matches:** file_cluster_2: 2.597, file_cluster_17: 5.167, file_cluster_13: 6.436
- **Magnitude:** 5000.0 | **LOC:** 1 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** None above 0%
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* None
* *Risk/State:* None
* *Architecture:* None
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.513
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/examplefiles/c/ceval.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.696)
- **Top Global Matches:** file_cluster_4: 6.696, file_cluster_15: 8.496, file_cluster_16: 9.018
- **Magnitude:** 2330.14 | **LOC:** 2605 | **CtrlFlow:** 22.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.513; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (78.1%), Complexity Load (formerly Cognitive Load) (49.0%), Connectivity (formerly Api Exposure) (3.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `PyEval_EvalFrameEx` **(Many-Argument Workhorses)** (Impact: 871.9)
  * `Py_MakePendingCalls` **(Stateful Encapsulated Methods)** (Impact: 8.6)
  * `dump_tsc` **(Many-Argument Workhorses)** (Impact: 6.7)
  * `Py_AddPendingCall` **(Stateful Encapsulated Methods)** (Impact: 6.5)
  * `_Py_CheckRecursiveCall` **(Compute Cores)** (Impact: 5.3)
    * *Intent:* Without USE_STACKCHECK, there is no need for this. */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 429 instances
* *State Mutation (weighted view):* 1326
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 423`, Structural Keywords (return/def/void/export) `structural_boundaries: 244`, Calls & Signatures With Arguments `args: 119`, Function Declarations `func_start: 21`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 468`, FIXME / HACK Markers `fragile_debt: 15`, Unreferenced Definitions `unreferenced_by_name: 15`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.513
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` Python.h, code.h, ctype.h, errno.h, eval.h, frameobject.h, opcode.h, pythread.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/examplefiles/tads3/tads3_example.t` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 2.653)
- **Top Global Matches:** file_cluster_2: 2.653, file_cluster_17: 4.959, file_cluster_13: 5.125
- **Magnitude:** 2318.2 | **LOC:** 1249 | **CtrlFlow:** 7.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (49.9%), Complexity Load (formerly Cognitive Load) (3.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 5
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 86`, Structural Keywords (return/def/void/export) `structural_boundaries: 50`, Calls & Signatures With Arguments `args: 3`, Function Declarations `func_start: 1`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 3`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.513
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/examplefiles/cpp/example.cpp` (CPP | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.181)
- **Top Global Matches:** file_cluster_15: 7.181, file_cluster_4: 8.611, file_cluster_16: 8.98
- **Magnitude:** 1725.38 | **LOC:** 2364 | **CtrlFlow:** 28.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 0.513; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (75.8%), Complexity Load (formerly Cognitive Load) (36.9%), Dead Code Surface (formerly Dead Code) (10.3%), Connectivity (formerly Api Exposure) (1.1%)
- **Documentation Coverage:** 30.9524% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ASBeautifier::beautify` **(Many-Argument Workhorses)** (Impact: 600.8)
    * *Intent:* /** * beautify a line of source code. * every line of source code in a source code file should be se...
  * `ASBeautifier::findHeader` **(Many-Argument Workhorses)** (Impact: 36.3)
    * *Intent:* /** * check if a specific line position contains a header, out of several possible headers. * * @ret...
  * `ASBeautifier::getNextProgramCharDistance` **(Compute Cores)** (Impact: 26.1)
    * *Intent:* /** * get distance to the next non-white sspace, non-comment character in the line. * if no such cha...
  * `ASBeautifier::registerInStatementIndent` **(Many-Argument Workhorses)** (Impact: 24.1)
    * *Intent:* /** * register an in-statement indent. */
  * `ASBeautifier::isLegalNameChar` **(Compute Cores)** (Impact: 10.1)
    * *Intent:* /** * check if a specific character can be used in a legal variable/method/class name * * @return le...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 229 instances
* *State Mutation (weighted view):* 904
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 291`, Structural Keywords (return/def/void/export) `structural_boundaries: 94`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 42`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 446`, Commented-Out Code `dead_code: 22`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 36`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 27`
* *Defense:* Documentation Blocks `doc: 36`, Immutability (const/readonly/final) `immutability_locks: 74`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.513
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` ASBeautifier.h, ASFormatter.h, ASResource.h, ASSourceIterator.h, algorithm, ansigenerator.h, cctype, charcodes.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pygments/lexers/templates.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 5.407)
- **Top Global Matches:** file_cluster_15: 5.407, file_cluster_16: 7.815, file_cluster_2: 7.844
- **Magnitude:** 1136.44 | **LOC:** 2356 | **CtrlFlow:** 3.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **14**; blast radius 0.732; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (71.6%), Connectivity (formerly Api Exposure) (68.9%), Debt Markers (formerly Tech Debt) (63.0%)
- **Documentation Coverage:** 96.875% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_tokens_unprocessed` **(Many-Argument Workhorses)** (Impact: 27.6)
    * *Intent:* """ Since ERB doesn't allow "<%" and other tags inside of ruby blocks we have to use a split approac...
  * `analyse_text` **(Compute Cores)** (Impact: 7.7)
  * `analyse_text` **(Compute Cores)** (Impact: 7.6)
  * `analyse_text` **(Compute Cores)** (Impact: 7.5)
  * `get_tokens_unprocessed` **(Compute Cores)** (Impact: 7.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 130 instances
* *State Mutation (weighted view):* 744
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 57`, Structural Keywords (return/def/void/export) `structural_boundaries: 223`, Calls & Signatures With Arguments `args: 89`, Function Declarations `func_start: 89`, Class / Struct Declarations `class_start: 69`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 484`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 12`
* *Architecture:* Public / Exported Surface `api: 109`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 72`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.732
  * `Betweenness (structural):` 1.1e-05 | `Closeness (structural):` 0.000677
  * `Imports (Out-Degree: 13):` pygments.lexer, pygments.lexers.css, pygments.lexers.data, pygments.lexers.html, pygments.lexers.javascript, pygments.lexers.jvm, pygments.lexers.perl, pygments.lexers.php...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tests/examplefiles/c/example.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.709)
- **Top Global Matches:** file_cluster_16: 5.709, file_cluster_12: 7.126, file_cluster_15: 7.145
- **Magnitude:** 1104.16 | **LOC:** 2081 | **CtrlFlow:** 15.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 0.513; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (66.8%), Complexity Load (formerly Cognitive Load) (28.9%), Dead Code Surface (formerly Dead Code) (4.9%), Connectivity (formerly Api Exposure) (3.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `rb_ary_splice` **(Many-Argument Workhorses)** (Impact: 36.7)
  * `rb_ary_initialize` **(Many-Argument Workhorses)** (Impact: 30.8)
    * *Intent:* * a[1]['cat'] = 'Felix' * a * * # here multiple copies are created * a = Array.new(2) { Hash.new } *...
  * `rb_ary_join` **(Compute Cores)** (Impact: 30.0)
  * `rb_get_values_at` **(Many-Argument Workhorses)** (Impact: 21.2)
  * `rb_ary_aref` **(Many-Argument Workhorses)** (Impact: 19.8)
    * *Intent:* * a[2] + a[0] + a[1] #=> "cab" * a[6] #=> nil * a[1, 2] #=> [ "b", "c" ] * a[1..3] #=> [ "b", "c", "...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 140 instances
* *State Mutation (weighted view):* 441
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 196`, Structural Keywords (return/def/void/export) `structural_boundaries: 157`, Calls & Signatures With Arguments `args: 60`, Function Declarations `func_start: 89`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 161`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 51`
* *Architecture:* Public / Exported Surface `api: 43`, Imports & Includes `import: 12`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.513
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` codegen.h, node.h, ruby.h, st.h, stdarg.h, stdio.h, stdlib.h, string.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/examplefiles/rb/example.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.778)
- **Top Global Matches:** file_cluster_4: 6.778, file_cluster_15: 9.928, file_cluster_12: 10.17
- **Magnitude:** 1028.8 | **LOC:** 1853 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.513; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (71.0%), Complexity Load (formerly Cognitive Load) (45.0%), Concurrency Surface (formerly Concurrency) (16.8%), Dead Code Surface (formerly Dead Code) (8.6%)
- **Documentation Coverage:** 32.4324% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `initialize` **(Compute Cores)** (Impact: 63.9)
    * *Intent:* # Creates a new Rweb object. This should only done once. You can set various # options via the setti...
  * `getReasonPhrase` **(Compute Cores)** (Impact: 63.7)
    * *Intent:* # {{{ if status == 100 "Continue" elsif status == 101 "Switching Protocols" elsif status == 200 "OK"...
  * `initialize` **(Many-Argument Workhorses)** (Impact: 52.7)
    * *Intent:* # Sets a cookie. Please see below for details of the attributes. # {{{ # HTTP headers (Cookies are a...
  * `next_token` **(I/O & Config Routines)** (Impact: 39.5)
  * `getHttpHeader` **(I/O & Config Routines)** (Impact: 20.4)
    * *Intent:* # Returns a HTTP header (type String) with all cookies. Rweb does this for # you. # {{{ if defined?(...
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 1 instances
* *Amplified Cascading Flux:* 149 instances
* *Async & Concurrency (weighted view):* 6
* *State Mutation (weighted view):* 493
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 225`, Structural Keywords (return/def/void/export) `structural_boundaries: 188`, Calls & Signatures With Arguments `args: 44`, Function Declarations `func_start: 80`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 195`, Commented-Out Code `dead_code: 13`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 27`
* *Architecture:* File & Network I/O `io: 3`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 3`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.513
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` Enumerable, TSort, rbtree, strscan, tsort
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/examplefiles/rb/pleac.in.rb` (RUBY | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.911)
- **Top Global Matches:** file_cluster_15: 8.911, file_cluster_4: 9.424, file_cluster_10: 9.617
- **Magnitude:** 1023.14 | **LOC:** 1224 | **CtrlFlow:** 15.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.513; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (83.6%), Complexity Load (formerly Cognitive Load) (44.5%), Dead Code Surface (formerly Dead Code) (5.1%)
- **Documentation Coverage:** 84.8485% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `factorize` **(Compute Cores)** (Impact: 123.6)
    * *Intent:* # dunno if an equivalent to Lingua::EN::Inflect exists... # @@PLEAC@@_2.19 #------------------------...
  * `pop2` **(I/O & Config Routines)** (Impact: 34.1)
  * `printfactorhash` **(Many-Argument Workhorses)** (Impact: 33.6)
  * `log_base` **(Many-Argument Workhorses)** (Impact: 19.8)
  * `hop_time` **(I/O & Config Routines)** (Impact: 18.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 120 instances
* *State Mutation (weighted view):* 515
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 101`, Structural Keywords (return/def/void/export) `structural_boundaries: 50`, Calls & Signatures With Arguments `args: 31`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 11`, State Mutation `state_mutation: 275`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 25`
* *Architecture:* File & Network I/O `io: 7`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.513
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` Soundex, complex.rb, matrix.rb, mersenne_twister, online, rational.rb, time
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/examplefiles/cr/test.cr` (CRYSTAL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.414)
- **Top Global Matches:** file_cluster_15: 7.414, file_cluster_11: 7.546, file_cluster_10: 7.807
- **Magnitude:** 981.02 | **LOC:** 2552 | **CtrlFlow:** 6.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **3**; blast radius 0.513; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (61.5%), Complexity Load (formerly Cognitive Load) (41.6%), Concurrency Surface (formerly Concurrency) (24.0%), Dead Code Surface (formerly Dead Code) (5.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `paint` **(Compute Cores)** (Impact: 6.1)
  * `paint` **(Compute Cores)** (Impact: 6.1)
  * `define_method` **(Compute Cores)** (Impact: 5.6)
  * `fresh_vars_sample` **(Compute Cores)** (Impact: 4.8)
  * `elem_type` **(Compute Cores)** (Impact: 4.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 90 instances
* *Async & Concurrency (weighted view):* 19
* *State Mutation (weighted view):* 423
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 106`, Structural Keywords (return/def/void/export) `structural_boundaries: 390`, Calls & Signatures With Arguments `args: 107`, Function Declarations `func_start: 165`, Class / Struct Declarations `class_start: 113`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 243`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`, Duplicated Logic `duplicate_logic: 41`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* File & Network I/O `io: 1`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 13`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.513
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` ItemsSize, Moo, server
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/examplefiles/cobol/example.cob` (COBOL | Tier 2)
- **Global Archetype:** `file_cluster_11` (Centroid distance: 7.453)
- **Top Global Matches:** file_cluster_11: 7.453, file_cluster_15: 8.201, file_cluster_2: 8.325
- **Magnitude:** 979.62 | **LOC:** 2621 | **CtrlFlow:** 8.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.513; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (64.9%), Complexity Load (formerly Cognitive Load) (37.3%), Connectivity (formerly Api Exposure) (2.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `202-Show-And-Change-Switches` **(I/O & Config Routines)** (Impact: 45.9)
  * `032-Process` **(I/O & Config Routines)** (Impact: 33.5)
  * `232-Build-Command` **(I/O & Config Routines)** (Impact: 19.1)
    * *Intent:* ***************************************************************** ** Run the compiled program ** ***...
  * `213-Run-Compiler` **(I/O & Config Routines)** (Impact: 15.6)
  * `030-Scan-Compressed-Src` **(I/O & Config Routines)** (Impact: 11.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 200 instances
* *State Mutation (weighted view):* 645
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 183`, Structural Keywords (return/def/void/export) `structural_boundaries: 137`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 64`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* State Mutation `state_mutation: 245`, FIXME / HACK Markers `fragile_debt: 1`, Duplicated Logic `duplicate_logic: 2`, Unreferenced Definitions `unreferenced_by_name: 45`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.513
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` FileStat-Msgs, screenio
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pygments/lexer.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.261)
- **Top Global Matches:** file_cluster_4: 8.261, file_cluster_12: 9.319, file_cluster_7: 11.116
- **Magnitude:** 912.42 | **LOC:** 964 | **CtrlFlow:** 27.4% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **233** in-repo importer(s); it depends on **9**; blast radius 49.434; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.0%), Connectivity (formerly Api Exposure) (80.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 55.2632% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_tokens_unprocessed` **(Many-Argument Workhorses)** (Impact: 53.2)
    * *Intent:* """ Split ``text`` into (tokentype, text) pairs. If ``context`` is given, use this lexer context ins...
  * `get_tokens_unprocessed` **(Many-Argument Workhorses)** (Impact: 45.0)
    * *Intent:* """ Split ``text`` into (tokentype, text) pairs. ``stack`` is the initial stack (default: ``['root']...
  * `_preprocess_lexer_input` **(Stateful Encapsulated Methods)** (Impact: 31.7)
    * *Intent:* """Apply preprocessing such as decoding the input, removing BOM and normalizing newlines."""
  * `_process_new_state` **(Stateful Encapsulated Methods)** (Impact: 30.8)
    * *Intent:* """Preprocess the state transition action of a token definition."""
  * `using` **(Compute Cores)** (Impact: 23.3)
    * *Intent:* """ Callback that processes the match with a different lexer. The keyword arguments are forwarded to...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 130 instances
* *State Mutation (weighted view):* 445
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 133`, Structural Keywords (return/def/void/export) `structural_boundaries: 158`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 43`, Class / Struct Declarations `class_start: 16`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 22`, State Mutation `state_mutation: 185`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 39`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 45`, Documentation Blocks `doc: 35`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 49.434
  * `Betweenness (structural):` 0.000552 | `Closeness (structural):` 0.159472
  * `Imports (Out-Degree: 5):` chardet, pygments.filter, pygments.filters, pygments.regexopt, pygments.token, pygments.util, re, sys...
  * `Imported By (In-Degree: 233):` (Excluded from Brief to save tokens)

### `tests/examplefiles/ocaml/format.ml` (OCAML | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.514)
- **Top Global Matches:** file_cluster_15: 7.514, file_cluster_12: 7.636, file_cluster_11: 8.639
- **Magnitude:** 700.12 | **LOC:** 1214 | **CtrlFlow:** 25.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (58.9%), Complexity Load (formerly Cognitive Load) (33.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `mkprintf` **(Many-Argument Workhorses)** (Impact: 145.6)
  * `format_pp_token` **(Compute Cores)** (Impact: 118.2)
  * `set_size` **(Compute Cores)** (Impact: 18.5)
  * `pp_force_break_line` **(Compute Cores)** (Impact: 10.2)
  * `advance_left` **(Defensive Guards)** (Impact: 7.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 36 instances
* *State Mutation (weighted view):* 145
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 209`, Structural Keywords (return/def/void/export) `structural_boundaries: 456`, Calls & Signatures With Arguments `args: 76`, Function Declarations `func_start: 106`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 73`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* None
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.513
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `tests/examplefiles/fortran/zmlrpc.f90` (FORTRAN | Tier 0)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.495)
- **Top Global Matches:** file_cluster_8: 6.495, file_cluster_6: 17.415, file_cluster_3: 19.66
- **Magnitude:** 653.3 | **LOC:** 799 | **CtrlFlow:** 25.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **7**; blast radius 0.513; role: Isolated/Orphan
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (70.9%), Complexity Load (formerly Cognitive Load) (37.4%), Concurrency Surface (formerly Concurrency) (15.9%), Connectivity (formerly Api Exposure) (4.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `psb_zbaseprc_aply` **(Many-Argument Workhorses)** (Impact: 380.4)
  * `mlprec_wrk_free` **(Defensive Guards)** (Impact: 12.3)
  * `psb_zmlprc_aply` **(Many-Argument Workhorses)** (Impact: 7.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 7 instances
* *Amplified Cascading Flux:* 73 instances
* *Manual Memory Allocation (weighted view):* 9
* *State Mutation (weighted view):* 239
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 116`, Structural Keywords (return/def/void/export) `structural_boundaries: 39`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 93`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 3`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Immutability (const/readonly/final) `immutability_locks: 7`, Resource Cleanup (close/free/dispose) `cleanup: 7`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.513
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` psb_const_mod, psb_descriptor_type, psb_error_mod, psb_penv_mod, psb_prec_type, psb_psblas_mod, psb_serial_mod
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pygments/lexers/robotframework.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.436)
- **Top Global Matches:** file_cluster_16: 5.436, file_cluster_12: 7.083, file_cluster_15: 7.245
- **Magnitude:** 639.2 | **LOC:** 552 | **CtrlFlow:** 21.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 0.533; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (80.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (66.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_tokenize` **(Stateful Encapsulated Methods)** (Impact: 22.8)
  * `_tokenize` **(Stateful Encapsulated Methods)** (Impact: 16.7)
  * `_tokenize` **(Stateful Encapsulated Methods)** (Impact: 13.7)
  * `_variable_state` **(Stateful Encapsulated Methods)** (Impact: 12.5)
  * `tokenize` **(Compute Cores)** (Impact: 10.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 77 instances
* *State Mutation (weighted view):* 301
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 63`, Structural Keywords (return/def/void/export) `structural_boundaries: 148`, Calls & Signatures With Arguments `args: 60`, Function Declarations `func_start: 60`, Class / Struct Declarations `class_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 147`
* *Architecture:* Public / Exported Surface `api: 35`, Imports & Includes `import: 3`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.533
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000677
  * `Imports (Out-Degree: 2):` pygments.lexer, pygments.token, re
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `tests/examplefiles/scheme/boot-9.scm` (SCHEME | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.95)
- **Top Global Matches:** file_cluster_15: 7.95, file_cluster_10: 8.416, file_cluster_12: 9.318
- **Magnitude:** 609.2 | **LOC:** 1558 | **CtrlFlow:** 19.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (49.7%), Dead Code Surface (formerly Dead Code) (5.0%), Complexity Load (formerly Cognitive Load) (3.0%)
- **Documentation Coverage:** 79.8742% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get-option` **(Many-Argument Workhorses)** (Impact: 31.5)
  * `transform-usage-lambda` **(Callbacks & Closures)** (Impact: 21.4)
  * `make-module` **(Compute Cores)** (Impact: 15.7)
  * `make-record-type` **(Many-Argument Workhorses)** (Impact: 12.6)
    * *Intent:* ;; 0: type-name, 1: fields
  * `display-usage-report` **(I/O & Config Routines)** (Impact: 9.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 25
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 102`, Structural Keywords (return/def/void/export) `structural_boundaries: 87`, Calls & Signatures With Arguments `args: 157`, Function Declarations `func_start: 159`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 19`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 84`
* *Architecture:* File & Network I/O `io: 36`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 252`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.513
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pygments/cmdline.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.096)
- **Top Global Matches:** file_cluster_4: 9.096, file_cluster_6: 10.074, file_cluster_12: 13.655
- **Magnitude:** 607.68 | **LOC:** 669 | **CtrlFlow:** 22.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **18**; blast radius 1.168; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.2%), Complexity Load (formerly Cognitive Load) (70.1%)
- **Documentation Coverage:** 87.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `main_inner` **(Many-Argument Workhorses)** (Impact: 169.1)
  * `_print_list` **(Stateful Encapsulated Methods)** (Impact: 23.7)
  * `_print_list_as_json` **(Stateful Encapsulated Methods)** (Impact: 14.9)
  * `_parse_options` **(Stateful Encapsulated Methods)** (Impact: 9.4)
  * `main` **(I/O & Config Routines)** (Impact: 8.7)
    * *Intent:* """ Main command line entry point. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 110 instances
* *State Mutation (weighted view):* 341
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 108`, Structural Keywords (return/def/void/export) `structural_boundaries: 96`, Calls & Signatures With Arguments `args: 9`, Function Declarations `func_start: 9`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 121`
* *Architecture:* File & Network I/O `io: 46`, Public / Exported Surface `api: 5`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 41`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.168
  * `Betweenness (structural):` 1.9e-05 | `Closeness (structural):` 0.002031
  * `Imports (Out-Degree: 11):` argparse, colorama.initialise, json, os, pygments, pygments.filters, pygments.formatters, pygments.formatters.latex...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pygments/lexers/data.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.45)
- **Top Global Matches:** file_cluster_4: 6.45, file_cluster_12: 8.278, file_cluster_15: 8.452
- **Magnitude:** 594.16 | **LOC:** 764 | **CtrlFlow:** 18.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **2**; blast radius 0.881; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.2%), Connectivity (formerly Api Exposure) (67.4%)
- **Documentation Coverage:** 55.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_tokens_unprocessed` **(Many-Argument Workhorses)** (Impact: 112.0)
    * *Intent:* """Parse JSON data."""
  * `callback` **(Compute Cores)** (Impact: 16.9)
  * `save_indent` **(Compute Cores)** (Impact: 14.9)
    * *Intent:* """Save a possible indentation level."""
  * `callback` **(Compute Cores)** (Impact: 12.8)
  * `callback` **(Compute Cores)** (Impact: 10.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 85 instances
* *State Mutation (weighted view):* 306
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 85`, Structural Keywords (return/def/void/export) `structural_boundaries: 59`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 136`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 15`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.881
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.004551
  * `Imports (Out-Degree: 2):` pygments.lexer, pygments.token
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `pygments/lexers/pascal.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.314)
- **Top Global Matches:** file_cluster_8: 8.314, file_cluster_6: 10.153, file_cluster_4: 18.269
- **Magnitude:** 549.78 | **LOC:** 645 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **6**; blast radius 0.534; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (85.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_tokens_unprocessed` **(Many-Argument Workhorses)** (Impact: 199.9)
  * `__init__` **(Type Conversions)** (Impact: 13.1)
  * `__init__` **(Parameter Forwarders)** (Impact: 1.9)
  * `get_tokens_unprocessed` **(Parameter Forwarders)** (Impact: 1.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 94 instances
* *State Mutation (weighted view):* 317
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 86`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 129`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.534
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.000677
  * `Imports (Out-Degree: 5):` pygments.lexer, pygments.lexers.modula2, pygments.scanner, pygments.token, pygments.util, re
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pygments/formatters/img.py` (PYTHON | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.47)
- **Top Global Matches:** file_cluster_12: 6.47, file_cluster_16: 7.319, file_cluster_15: 8.766
- **Magnitude:** 547.16 | **LOC:** 687 | **CtrlFlow:** 22.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **8**; blast radius 0.557; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.9%), Complexity Load (formerly Cognitive Load) (35.6%)
- **Documentation Coverage:** 25.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Many-Argument Workhorses)** (Impact: 21.3)
  * `_create_mac` **(Stateful Encapsulated Methods)** (Impact: 21.2)
  * `get_font` **(Compute Cores)** (Impact: 21.2)
    * *Intent:* """ Get the font based on bold and italic flags. """
  * `__init__` **(Many-Argument Workhorses)** (Impact: 16.6)
    * *Intent:* """ See the class docstring for explanation of options. """
  * `format` **(Many-Argument Workhorses)** (Impact: 15.8)
    * *Intent:* """ Format ``tokensource``, an iterable of ``(tokentype, tokenstring)`` tuples and write it into ``o...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 83 instances
* *State Mutation (weighted view):* 298
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 84`, Structural Keywords (return/def/void/export) `structural_boundaries: 93`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 132`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 15`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 20`, Documentation Blocks `doc: 29`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.557
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000677
  * `Imports (Out-Degree: 2):` PIL, _winreg, os, pygments.formatter, pygments.util, subprocess, sys, winreg
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pygments/lexers/lisp.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.525)
- **Top Global Matches:** file_cluster_4: 6.525, file_cluster_16: 10.411, file_cluster_9: 10.621
- **Magnitude:** 538.32 | **LOC:** 3153 | **CtrlFlow:** 3.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **6**; blast radius 0.808; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (93.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (56.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (41.3%)
- **Documentation Coverage:** 90.9091% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_process_declaration` **(Stateful Encapsulated Methods)** (Impact: 45.9)
  * `get_tokens_unprocessed` **(Compute Cores)** (Impact: 18.6)
  * `get_tokens_unprocessed` **(Compute Cores)** (Impact: 16.7)
  * `get_tokens_unprocessed` **(Compute Cores)** (Impact: 14.4)
    * *Intent:* # Recognizing builtins.
  * `_process_declarations` **(Stateful Encapsulated Methods)** (Impact: 12.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 53 instances
* *State Mutation (weighted view):* 315
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 65`, Structural Keywords (return/def/void/export) `structural_boundaries: 60`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 14`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 209`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* Public / Exported Surface `api: 20`, Imports & Includes `import: 6`
* *Defense:* Documentation Blocks `doc: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.808
  * `Betweenness (structural):` 7e-06 | `Closeness (structural):` 0.002216
  * `Imports (Out-Degree: 4):` pygments.lexer, pygments.lexers._cl_builtins, pygments.lexers._scheme_builtins, pygments.lexers.python, pygments.token, re
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pygments/lexers/scripting.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.78)
- **Top Global Matches:** file_cluster_4: 5.78, file_cluster_15: 9.219, file_cluster_16: 9.316
- **Magnitude:** 493.06 | **LOC:** 1639 | **CtrlFlow:** 4.9% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **6**; blast radius 0.65; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.1%), Connectivity (formerly Api Exposure) (45.0%)
- **Documentation Coverage:** 68.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `analyse_text` **(Compute Cores)** (Impact: 46.4)
    * *Intent:* """ Perform a structural analysis for basic Easytrieve constructs. """
  * `get_tokens_unprocessed` **(Compute Cores)** (Impact: 19.0)
  * `get_tokens_unprocessed` **(Compute Cores)** (Impact: 11.0)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 7.9)
  * `analyse_text` **(Compute Cores)** (Impact: 7.9)
    * *Intent:* """ Check for initial comment and patterns that distinguish Rexx from other C-like languages. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 51 instances
* *State Mutation (weighted view):* 309
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 59`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 15`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 207`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 17`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.65
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.002031
  * `Imports (Out-Degree: 4):` pygments.lexer, pygments.lexers._lua_builtins, pygments.lexers._luau_builtins, pygments.token, pygments.util, re
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pygments/formatters/latex.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.063)
- **Top Global Matches:** file_cluster_4: 7.063, file_cluster_6: 11.039, file_cluster_12: 11.223
- **Magnitude:** 468.22 | **LOC:** 519 | **CtrlFlow:** 29.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **5**; blast radius 0.677; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (88.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (58.7%)
- **Documentation Coverage:** 70.5882% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `format_unencoded` **(Many-Argument Workhorses)** (Impact: 79.1)
    * *Intent:* # TODO: add support for background colors t2n = self.ttype2name cp = self.commandprefix if self.full...
  * `_create_stylesheet` **(Stateful Encapsulated Methods)** (Impact: 23.3)
  * `_filter_to` **(Stateful Encapsulated Methods)** (Impact: 14.8)
    * *Intent:* """ Keep only the tokens that match `pred`, merge the others together """
  * `get_tokens_unprocessed` **(Compute Cores)** (Impact: 11.3)
    * *Intent:* # find and remove all the escape tokens (replace with an empty string) # this is very similar to Del...
  * `_find_escape_tokens` **(Stateful Encapsulated Methods)** (Impact: 11.2)
    * *Intent:* """ Find escape tokens within text, give token=None otherwise """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 86 instances
* *State Mutation (weighted view):* 278
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 68`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 106`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 8`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.677
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.002116
  * `Imports (Out-Degree: 4):` io, pygments.formatter, pygments.lexer, pygments.token, pygments.util
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pygments/lexers/modula2.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 9.02)
- **Top Global Matches:** file_cluster_6: 9.02, file_cluster_8: 12.816, file_cluster_4: 15.427
- **Magnitude:** 452.54 | **LOC:** 1580 | **CtrlFlow:** 9.2% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 0.604; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (65.4%), Complexity Load (formerly Cognitive Load) (47.9%)
- **Documentation Coverage:** 80.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_tokens_unprocessed` **(Many-Argument Workhorses)** (Impact: 88.6)
    * *Intent:* # intercept the token stream, modify token attributes and return them
  * `set_dialect` **(Many-Argument Workhorses)** (Impact: 26.7)
    * *Intent:* # Set lexer to a specified dialect # # if __debug__: # print 'entered set_dialect with arg: ', diale...
  * `get_dialect_from_dialect_tag` **(Compute Cores)** (Impact: 16.2)
    * *Intent:* # print ' self.reserved_words: ', self.reserved_words # print ' self.builtins: ', self.builtins # pr...
  * `__init__` **(Compute Cores)** (Impact: 13.9)
    * *Intent:* # M e t h o d s # initialise a lexer instance # # check dialect options # dialects = get_list_opt(op...
  * `analyse_text` **(Compute Cores)** (Impact: 9.4)
    * *Intent:* """It's Pascal-like, but does not use FUNCTION -- uses PROCEDURE instead."""
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 64 instances
* *State Mutation (weighted view):* 274
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 65`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 5`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 146`, Commented-Out Code `dead_code: 8`
* *Architecture:* Public / Exported Surface `api: 7`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.604
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000903
  * `Imports (Out-Degree: 3):` pygments.lexer, pygments.token, pygments.util, re
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pygments/lexers/sql.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.647)
- **Top Global Matches:** file_cluster_4: 5.647, file_cluster_16: 10.287, file_cluster_15: 10.531
- **Magnitude:** 452.54 | **LOC:** 1112 | **CtrlFlow:** 7.9% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **5**; blast radius 1.072; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.6%), Complexity Load (formerly Cognitive Load) (45.8%)
- **Documentation Coverage:** 90.9091% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `get_tokens_unprocessed` **(Compute Cores)** (Impact: 30.7)
  * `language_callback` **(Compute Cores)** (Impact: 15.6)
    * *Intent:* """Parse the content of a $-string using a lexer The lexer is chosen looking for a nearby LANGUAGE o...
  * `get_tokens_unprocessed` **(Compute Cores)** (Impact: 15.2)
  * `_get_lexer` **(Stateful Encapsulated Methods)** (Impact: 14.9)
  * `analyse_text` **(Compute Cores)** (Impact: 14.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 72 instances
* *State Mutation (weighted view):* 300
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 51`, Structural Keywords (return/def/void/export) `structural_boundaries: 69`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 13`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 156`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 23`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 15`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.072
  * `Betweenness (structural):` 1.9e-05 | `Closeness (structural):` 0.003482
  * `Imports (Out-Degree: 6):` collections, pygments.lexer, pygments.lexers, pygments.token, re
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `tests/examplefiles/haskell/AcidStateAdvanced.hs` (HASKELL) | Magnitude: 23.04 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 105), Structural Keywords (return/def/void/export) (structural_boundaries: 43), Calls & Signatures With Arguments (args: 42), Variable Declarations (core_var_decl: 31)
- `pygments/lexers/bqn.py` (PYTHON) | Magnitude: 26.72 | Delta: **0.099** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 32), State Mutation (state_mutation: 9), Variable Declarations (core_var_decl: 9), snake_case Names (design_snake_case: 9)
- `pygments/console.py` (PYTHON) | Magnitude: 65.8 | Delta: **0.105** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: State Mutation (state_mutation: 25), Space Indentation (indent_spaces: 21), Variable Declarations (core_var_decl: 9), snake_case Names (design_snake_case: 9)
- `tests/test_util.py` (PYTHON) | Magnitude: 78.56 | Delta: **0.143** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 92), Structural Keywords (return/def/void/export) (structural_boundaries: 90), Defensive Checks (assert/try/guards) (safety: 58), Public / Exported Surface (api: 26)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `tests/examplefiles/cplint/indian_gpadc.pl` (PERL) | Magnitude: 15.82 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Bitwise Operations (bitwise_ops: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 8), Decorators, Annotations & Attributes (decorators: 6), Branches & Conditionals (branch: 5)
- `doc/_themes/pygments14/relations.html` (HTML) | Magnitude: 15.44 | Delta: **0.103** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Server Response Boundaries (ssr_boundaries: 12), Space Indentation (indent_spaces: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 6), File & Network I/O (io: 4)
- `tests/examplefiles/html/example.xhtml` (HTML) | Magnitude: 26.58 | Delta: **0.137** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 315), File & Network I/O (io: 99), Variable Declarations (core_var_decl: 92), snake_case Names (design_snake_case: 92)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `pygments/lexers/csound.py` (PYTHON) | Magnitude: 66.44 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 334), Variable Declarations (core_var_decl: 28), snake_case Names (design_snake_case: 28), State Mutation (state_mutation: 26)
- `pygments/lexers/jsonnet.py` (PYTHON) | Magnitude: 19.3 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 137), Variable Declarations (core_var_decl: 10), snake_case Names (design_snake_case: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 9)
- `pygments/lexers/asn1.py` (PYTHON) | Magnitude: 31.62 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 116), Variable Declarations (core_var_decl: 19), State Mutation (state_mutation: 15), snake_case Names (design_snake_case: 12)
- `pygments/lexers/oberon.py` (PYTHON) | Magnitude: 36.56 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 83), State Mutation (state_mutation: 14), Variable Declarations (core_var_decl: 12), snake_case Names (design_snake_case: 12)
- `pygments/lexers/tcl.py` (PYTHON) | Magnitude: 19.42 | Delta: **0.053** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 121), Variable Declarations (core_var_decl: 13), snake_case Names (design_snake_case: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `pygments/lexers/usd.py` (PYTHON) | Magnitude: 15.06 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Variable Declarations (core_var_decl: 11), State Mutation (state_mutation: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `doc/_themes/pygments14/layout.html` (HTML) | Magnitude: 92.28 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 39), Server Response Boundaries (ssr_boundaries: 36), File & Network I/O (io: 25), Variable Declarations (core_var_decl: 19)
- `doc/_templates/styles.html` (HTML) | Magnitude: 61.6 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Server Response Boundaries (ssr_boundaries: 18), Space Indentation (indent_spaces: 16), Calls & Signatures With Arguments (args: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 10)
- `pygments/lexers/vip.py` (PYTHON) | Magnitude: 43.7 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 108), Variable Declarations (core_var_decl: 30), snake_case Names (design_snake_case: 30), State Mutation (state_mutation: 22)
- `tests/test_modeline.py` (PYTHON) | Magnitude: 3.7 | Delta: **0.04** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Variable Declarations (core_var_decl: 3), snake_case Names (design_snake_case: 3)
- `pygments/lexers/diff.py` (PYTHON) | Magnitude: 47.38 | Delta: **0.074** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 112), State Mutation (state_mutation: 28), Variable Declarations (core_var_decl: 28), snake_case Names (design_snake_case: 27)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `pygments/lexers/other.py` (PYTHON) | Magnitude: 17.58 | Delta: **0.243** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 46), Imports & Includes (import: 23), Space Indentation (indent_spaces: 5), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 2)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `pygments/lexers/templates.py` -> **Georg Brandl** (100.0% isolated ownership) | Magnitude: 1136.44
- `pygments/lexers/robotframework.py` -> **Georg Brandl** (100.0% isolated ownership) | Magnitude: 639.2
- `pygments/cmdline.py` -> **Georg Brandl** (100.0% isolated ownership) | Magnitude: 607.68
- `pygments/lexers/pascal.py` -> **Georg Brandl** (100.0% isolated ownership) | Magnitude: 549.78
- `pygments/formatters/img.py` -> **Georg Brandl** (100.0% isolated ownership) | Magnitude: 547.16

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `pygments/lexer.py` -> **Severity: 0.055** (Bridge: 0.0006 * Flux: 100.0%)
- `pygments/filters/__init__.py` -> **Severity: 0.01** (Bridge: 0.0001 * Flux: 98.0088%)
- `pygments/__init__.py` -> **Severity: 0.004** (Bridge: 0.0 * Flux: 91.6827%)
- `pygments/lexers/__init__.py` -> **Severity: 0.004** (Bridge: 0.0 * Flux: 100.0%)
- `pygments/formatter.py` -> **Severity: 0.003** (Bridge: 0.0 * Flux: 100.0%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `pygments/lexer.py` -> **Severity: 13.077** (Embedded: 0.1595 * Error Risk: 82.002%)
- `pygments/token.py` -> **Severity: 12.863** (Embedded: 0.1985 * Error Risk: 64.7913%)
- `pygments/util.py` -> **Severity: 7.305** (Embedded: 0.1059 * Error Risk: 68.9974%)
- `pygments/regexopt.py` -> **Severity: 6.624** (Embedded: 0.0847 * Error Risk: 78.245%)
- `pygments/filters/__init__.py` -> **Severity: 4.837** (Embedded: 0.0849 * Error Risk: 56.9521%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `pygments/token.py` -> **Severity: 6238.707** (Blast Radius: 81.883 * Doc Risk: 76.1905%)
- `pygments/lexer.py` -> **Severity: 2731.881** (Blast Radius: 49.434 * Doc Risk: 55.2632%)
- `pygments/style.py` -> **Severity: 1118.9** (Blast Radius: 11.189 * Doc Risk: 100.0%)
- `pygments/filters/__init__.py` -> **Severity: 768.337** (Blast Radius: 9.124 * Doc Risk: 84.2105%)
- `pygments/plugin.py` -> **Severity: 625.9** (Blast Radius: 6.259 * Doc Risk: 100.0%)

## 13. MAINFRAME SYSTEM FACTS (Named Relations & Record Layouts)
> **AI CONTEXT:** Named mainframe relations the structural signal counts flatten -- the call graph (`CALL`/CICS `LINK`·`XCTL`/JCL `EXEC PGM=`), the dataset boundary (`SELECT…ASSIGN` + `OPEN` modes, JCL `DD`→dataset), and record layouts (COBOL DATA DIVISION items, PL/I `DECLARE`d structures). BMS screen maps (every field's position, length and attributes, `screen_field_data`) are the 3270 UI surface. These are the schema of the system: use them to trace which program runs which, which dataset a job binds, and the shape of the records that flow between them. Extracted by the engine (`core/mainframe_boundary.py`) and carried in the master DB (`call_site_data`/`dataset_data`/`record_data`); resolution to files is redone per scan.

- **Coverage:** `2` files carry mainframe facts -- `15` call sites, `8` dataset bindings, `1001` record items.

### `tests/examplefiles/cobol/example.cob` (COBOL)
- **Calls:** `CALL CHECKSOURCE`, `CALL GETOSTYPE`, `CALL CBL_CHANGE_DIR`, `CALL SYSTEM`, `CALL C$SLEEP`, `CALL CBL_DELETE_FILE`, `CALL LISTING`
- **Datasets:** `BAT-FILE-NAME(declared)`, `COBC-OUTPUT-FILE(INPUT)`, `FILE-NAME(INPUT)`, `EXPANDED-SRC-FILENAME(declared)`, `REPORT-FILENAME(OUTPUT)`, `DISK(OUTPUT)`
- **Record layouts (1001 items):** `RESERVED-WORDS (592)`, `SWITCHES-SCREEN (139)`, `SYNTAX-PARSING-ITEMS (35)`, `FLAGS (27)`, `SWITCHES (21)`, `DETAIL-LINE-X (13)`, `SWITCH-KEYWORD (10)`, `FLAGS (10)`, `TALLY (9)`, `SORT-REC⟵SORT-FILE (9)`, `CONFIG-KEYS (8)`, `SOURCE-CODE-REC⟵SOURCE-CODE (7)` … (+81 more)
- **Data moves:** 251 (ACCEPT 6, ADD 2, MOVE 181, STRING 48, SUBTRACT 1, UNSTRING 13); most-fed items `CMD`, `SWITCH-VALUE`, `CK-S-F1`, `CK-S-F2`, `CK-S-F3`, `CK-S-F4`

### `tests/examplefiles/jcl/example.jcl` (JCL)
- **Calls:** `EXEC PGM IEBGENER`, `EXEC PGM IEFBR14`
- **Datasets:** `SYSUT1→OLDFILE`, `SYSUT2→NEWFILE`
- **Job flow:** `COPY01=IEBGENER` -> `CONT01=IEFBR14` -> `SORT01=IEFBR14` -> `STP4=PROC BILLING`; creates `NEWFILE`

- **Mainframe skeleton completeness:** 51% (mean channel ratio; channel table in the audit report, section 7). Top missing inputs: application programs (source or load-module list) (8 gaps).

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 632 literal sites + 4 sites through wrappers = 636
- **`panics_and_aborts`:** 262 literal sites + 1 sites through wrappers = 263

- `println` (function, debug_prints, primitive): 4 call sites in 2 files -- `tests/examplefiles/cr/test.cr`
- `format_invalid_arg` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `tests/examplefiles/ocaml/format.ml`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 8150 call pairs -- scoped 34.1%, unique 0.2%, ambiguous 6.0%, external 59.7%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 4377 | 42.0% | 0.0% | 9.0% | 48.9% |
| ruby | 737 | 13.8% | 0.1% | 11.4% | 74.6% |
| scheme | 591 | 17.1% | 0.0% | 0.3% | 82.6% |
| c | 501 | 15.8% | 0.0% | 0.0% | 84.2% |
| ocaml | 261 | 66.3% | 0.0% | 0.0% | 33.7% |
| crystal | 257 | 37.7% | 0.0% | 1.6% | 60.7% |
| haskell | 251 | 35.1% | 6.0% | 0.0% | 59.0% |
| java | 133 | 11.3% | 0.0% | 0.0% | 88.7% |
| shell | 133 | 18.0% | 0.0% | 0.0% | 82.0% |
| fsharp | 116 | 56.0% | 0.0% | 0.0% | 44.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 292 source files by call graph, 0 headers by include count, 1184 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `pygments/lexer.py` | 221 (+10 possible) | 157 | 18 |
| `pygments/util.py` | 48 (+2 possible) | 96 | 76 |
| `scripts/vim2pygments.py` | 23 (+2 possible) | 22 | 12 |
| `pygments/lexers/__init__.py` | 16 | 45 | 51 |
| `pygments/formatters/terminal256.py` | 13 | 10 | 8 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 22 | 22 | 0 |
| PIL | 1 | 1 | 0 |
| _winreg | 1 | 1 | 0 |
| ast | 1 | 8 | 0 |
| chardet | 1 | 1 | 0 |
| colorama | 1 | 1 | 0 |
| ctags | 1 | 1 | 0 |
| docutils | 1 | 3 | 0 |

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
