# ARCHITECTURAL_BRIEF: perl5
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/Perl/perl5.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 4846 analyzed artifact(s), 1049241 LOC.
- **Load-bearing artifact:** `lib/strict.pm` -- 2866 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `perl.h` -- pulls in 110 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `pod/perlsub.pod` at magnitude 28144.36 (structural weight, not risk).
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
| Total Artifacts | 6946 |
| Analyzed Artifacts (Scanned) | 4846 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 2100 |
| Total LOC | 1049241 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 69.8% |
| Dominant Lang | PERL |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5346 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2976 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 2.9% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 4.7438 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 100 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PERL | 4166 | 787286 | 86.0% |
| C | 232 | 213281 | 4.8% |
| PLAINTEXT | 199 | 0 | 4.1% |
| SHELL | 110 | 35978 | 2.3% |
| YAML | 47 | 2049 | 1.0% |
| XML | 33 | 0 | 0.7% |
| JSON | 20 | 1308 | 0.4% |
| MARKDOWN | 17 | 0 | 0.4% |
| MAKEFILE | 5 | 3088 | 0.1% |
| CPP | 5 | 3921 | 0.1% |
| BATCH | 3 | 53 | 0.1% |
| LIVECODE | 3 | 398 | 0.1% |
| M4 | 2 | 10 | 0.0% |
| REXX | 1 | 50 | 0.0% |
| YACC | 1 | 1616 | 0.0% |
| OBJECTIVE-C | 1 | 87 | 0.0% |
| POWERSHELL | 1 | 116 | 0.0% |

## 4.1 SOURCE ENCODINGS
> 39 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 4798 |
| cp1252 | cp1252-fallback | 36 |
| utf-8 | bom | 4 |
| latin-1 | latin-1-fallback | 3 |
| utf-16-le | bom | 3 |
| utf-16-be | bom | 2 |

> 2 guessed file(s) read as double-byte text that decodes strictly as gbk: if that is the estate's code page, rescan with `--source-encoding gbk` (or the right one of those). E.g. `cpan/Encode/t/at-cn.t`, `t/op/utfhash.t`.

> 1 guessed file(s) read as double-byte text that decodes strictly as euc_jp / gbk / big5: if that is the estate's code page, rescan with `--source-encoding euc_jp` (or the right one of those). E.g. `cpan/Encode/t/enc_data.t`.

> 1 guessed file(s) read as double-byte text that decodes strictly as euc_jp / gbk / big5 / euc_kr: if that is the estate's code page, rescan with `--source-encoding euc_jp` (or the right one of those). E.g. `cpan/Encode/t/enc_module.t`.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 44%, Data / Markup / Trivial 14%, Interface Declarations Files 13%, Large Core Modules (3) 9%, Parameter Forwarders Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 4628 | 95.5% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 216 | 4.5% |
| Static: Minified & Vendor Opaque Mass | 2 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 2100*

**Composition by Extension & Reason:**
- `no_extension`: 591x Excluded (ignored directory: dist), 286x Unsupported Format (.undeterminable), 55x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.t`: 420x Excluded (ignored directory: dist), 2x Excluded (Binary Format Detected)
- `.pm`: 121x Excluded (ignored directory: dist), 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Machine-Generated Source Code Signature: 1004 LOC)
- `.pl`: 81x Excluded (ignored directory: dist), 3x Zero-Density Threshold (LOC: 51, Signals: 0), 2x Zero-Density Threshold (LOC: 62, Signals: 0)
- `.ucm`: 103x Excluded (Unsupported Extension: '.ucm')
- `.xs`: 65x Excluded (Unsupported Extension: '.xs'), 12x Excluded (ignored directory: dist)
- `.tml`: 28x Excluded (Unsupported Extension: '.tml')
- `.pod`: 8x Excluded (ignored directory: dist), 1x Excluded (ignored directory: pods), 1x Excluded (Lexical Monotony: High structural repetition detected in 3811 LOC)
- `.txt`: 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Lexical Monotony: High structural repetition detected in 33097 LOC), 1x Excluded (Machine-Generated Source Code Signature: 865 LOC)
- `.c`: 7x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Excluded (ignored directory: dist), 1x Excluded (Machine-Generated Source Code Signature: 3595 LOC)
- `.h`: 2x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 2x Excluded (ignored directory: dist), 1x Excluded (Embedded Hex Payload: 37664 hex tokens in 9447 LOC)
- `.yml`: 5x Zero-Density Threshold (LOC: 132, Signals: 0), 3x Excluded (ignored directory: dist), 2x Zero-Density Threshold (LOC: 128, Signals: 0)
- `.enc`: 8x Excluded (Unsupported Extension: '.enc')
- `.typemap`: 8x Excluded (ignored directory: dist)
- `.utf`: 7x Excluded (Unsupported Extension: '.utf')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 22.0 | 11.5 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 99.7 | 38.4 | 48.6 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 12.3 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 7.7 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 6.5 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 1.9 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 47.0 | 43.6 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.8 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 4.8 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 1.6 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 41.9 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 16991 | 1787 | 8 | `cpan/Math-BigInt/lib/Math/BigInt.pm` |
| cleanup | 3622 | 958 | 2 | `Configure` |
| guards | 25270 | 3401 | 7 | `sv.c` |
| danger | 23700 | 2198 | 9 | `Configure` |
| concurrency | 984 | 249 | 0 | `t/op/fork.t` |
| connectivity | 19578 | 2190 | 9 | `lib/B/Deparse.pm` |
| io | 7938 | 1224 | 3 | `Configure` |
| crypto | 0 | 0 | 0 | - |
| ipc | 1843 | 472 | 0 | `cpan/perlfaq/lib/perlfaq8.pod` |
| time | 1501 | 396 | 0 | `cpan/Time-Piece/Piece.pm` |
| serialization | 11 | 7 | 0 | `cpan/CPAN-Meta-YAML/t/21_yamlpm_compat.t` |
| regex | 30076 | 1997 | 12 | `t/re/pat_advanced.t` |
| events | 997 | 237 | 0 | `cpan/CPAN/lib/CPAN/Distribution.pm` |
| tests | 53380 | 2460 | 23 | `cpan/Unicode-Collate/t/loc_cjkc.t` |
| docs | 2526 | 1140 | 1 | `lib/perl5db.pl` |
| debt | 17973 | 1993 | 8 | `Configure` |
| mutation | 155854 | 3696 | 52 | `Configure` |
| dead_code | 5728 | 1012 | 2 | `lib/B/Deparse.pm` |
| credential | 40 | 17 | 0 | `cpan/ExtUtils-MakeMaker/lib/ExtUtils/MM_Unix.pm` |
| threat | 847 | 64 | 0 | `ext/XS-APItest/t/utf8.t` |
| ml_ai | 3381 | 406 | 0 | `cpan/Math-BigInt/lib/Math/BigInt.pm` |
| ui | 167 | 67 | 0 | `t/lib/croak/class` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.8333**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `Configure` (Hits: 592)
- `cpan/Win32API-File/File.pm` (Hits: 308)
- `ext/Fcntl/Fcntl.pm` (Hits: 211)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **strict.pm** (`lib/strict.pm`) — 2866 inbound connections
2. **More.pm** (`cpan/Test-Simple/lib/Test/More.pm`) — 1287 inbound connections
3. **utf8.pm** (`lib/utf8.pm`) — 151 inbound connections
4. **overload.pm** (`lib/overload.pm`) — 140 inbound connections
5. **Basename.pm** (`lib/File/Basename.pm`) — 137 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **perl.h** (`perl.h`) — 110 outbound dependencies
2. **CPAN.pm** (`cpan/CPAN/lib/CPAN.pm`) — 67 outbound dependencies
3. **vms.c** (`vms/vms.c`) — 42 outbound dependencies
4. **Compare.pm** (`cpan/Test-Simple/lib/Test2/Tools/Compare.pm`) — 31 outbound dependencies
5. **Configure** (`Configure`) — 31 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `Perl_study_chunk` **(Many-Argument Workhorses)** (@ `regcomp_study.c`) -> Impact: **2125.3** | LOC: 2269
  * *Intent:* /* REx optimizer. Converts nodes into quicker variants "in place". Finds fixed substrings. */ /* Stops at toplevel WHILEM as well as at "last". At end...
- `ok` **(Many-Argument Workhorses)** (@ `cpan/Test-Simple/lib/Test/Builder.pm`) -> Impact: **2088.3** | LOC: 1069
- `S_regmatch` **(Many-Argument Workhorses)** (@ `regexec.c`) -> Impact: **1630.0** | LOC: 3560
  * *Intent:* */ /* returns -1 on failure, $+[0] on success */
- `Perl_sv_vcatpvfn_flags` **(Many-Argument Workhorses)** (@ `sv.c`) -> Impact: **1369.1** | LOC: 1642
- `S_regclass` **(Many-Argument Workhorses)** (@ `regcomp.c`) -> Impact: **1334.0** | LOC: 1887
- `S_unpack_rec` **(Many-Argument Workhorses)** (@ `pp_pack.c`) -> Impact: **1051.5** | LOC: 993
- `Perl_sv_setsv_flags` **(Many-Argument Workhorses)** (@ `sv.c`) -> Impact: **960.3** | LOC: 2646
- `S_regatom` **(Many-Argument Workhorses)** (@ `regcomp.c`) -> Impact: **958.1** | LOC: 2002
  * *Intent:* */
- `Perl_find_script` **(Many-Argument Workhorses)** (@ `util.c`) -> Impact: **916.5** | LOC: 2365
- `S_reg` **(Many-Argument Workhorses)** (@ `regcomp.c`) -> Impact: **908.4** | LOC: 1443
  * *Intent:* * has to add them to its *flagp. This means that it takes extra steps to keep * passing a flag upwards, and otherwise the flag bit is cleared for high...

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `pod` | 180 | 237437.19 | 9.31% | 3.09% |
| `__monolith__` | 153 | 173008.94 | 34.96% | 16.84% |
| `cpan/perlfaq/lib` | 11 | 24461.39 | 8.81% | 5.33% |
| `t/op` | 231 | 21293.92 | 41.04% | 19.49% |
| `vms` | 5 | 15654.32 | 66.56% | 14.36% |
| `lib` | 81 | 13851.93 | 34.79% | 9.01% |
| `cpan/Math-BigInt/lib/Math` | 3 | 12551.14 | 70.81% | 19.71% |
| `Porting` | 73 | 12436.64 | 31.68% | 9.81% |
| `lib/unicore` | 31 | 11872.36 | 2.97% | 0.47% |
| `regen` | 27 | 10937.22 | 49.15% | 6.74% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `cpan/Math-BigInt/t/Math/BigInt/Scalar.pm` -> **100.0%** Exposure
- `cpan/Math-BigInt/t/rt-16221.t` -> **100.0%** Exposure
- `cpan/NEXT/t/next.t` -> **100.0%** Exposure
- `cpan/Pod-Perldoc/lib/Pod/Perldoc/ToPod.pm` -> **100.0%** Exposure
- `cpan/Pod-Simple/lib/Pod/Simple/Checker.pm` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `Porting/config_h.pl` -> **100.0%** Exposure
- `Porting/findrfuncs` -> **100.0%** Exposure
- `Porting/harness-timer-report.pl` -> **100.0%** Exposure
- `TestInit.pm` -> **100.0%** Exposure
- `cpan/CPAN/lib/CPAN/Complete.pm` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `lib/B/Deparse.pm` -> **361** Orphaned Functions | **0** Duplicates
- `op.c` -> **240** Orphaned Functions | **0** Duplicates
- `sv.c` -> **220** Orphaned Functions | **0** Duplicates
- `win32/win32.c` -> **118** Orphaned Functions | **0** Duplicates
- `util.c` -> **110** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `36` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `18087` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `pod/perlsub.pod` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.705)
- **Top Global Matches:** file_cluster_2: 4.705, file_cluster_13: 4.718, file_cluster_17: 5.519
- **Magnitude:** 28144.36 | **LOC:** 2210 | **CtrlFlow:** 16.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (55.3%), Guard Balance (formerly Safety Score) (53.4%), Complexity Load (formerly Cognitive Load) (17.1%), Connectivity (formerly Api Exposure) (10.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 31 instances
* *State Mutation (weighted view):* 111
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 273`, Structural Keywords (return/def/void/export) `structural_boundaries: 348`, Calls & Signatures With Arguments `args: 96`, Function Declarations `func_start: 113`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 49`
* *Architecture:* File & Network I/O `io: 31`, Public / Exported Surface `api: 65`, Imports & Includes `import: 43`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 14`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.093
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pod/perlop.pod` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.038)
- **Top Global Matches:** file_cluster_2: 4.038, file_cluster_17: 5.759, file_cluster_13: 6.072
- **Magnitude:** 22103.38 | **LOC:** 4374 | **CtrlFlow:** 11.1% | **Authorship Centralization:** 66.7%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (54.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (21.6%), Mutation Surface (formerly State Flux) (13.1%), Complexity Load (formerly Cognitive Load) (8.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 44
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 365`, Structural Keywords (return/def/void/export) `structural_boundaries: 99`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, Process Exit, Eval & Shell Execution `high_risk_execution: 33`, State Mutation `state_mutation: 38`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 50`, Public / Exported Surface `api: 1`, Imports & Includes `import: 55`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.093
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pod/perlfunc.pod` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.582)
- **Top Global Matches:** file_cluster_2: 3.582, file_cluster_17: 5.668, file_cluster_13: 6.508
- **Magnitude:** 17657.75 | **LOC:** 11179 | **CtrlFlow:** 3.2% | **Authorship Centralization:** 20.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (53.8%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (36.1%), Complexity Load (formerly Cognitive Load) (5.3%), Dead Code Surface (formerly Dead Code) (4.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 262`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 79`, Commented-Out Code `dead_code: 2`
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.093
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `Configure` (SHELL | Tier 2)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 12.577)
- **Top Global Matches:** file_cluster_14: 12.577, file_cluster_7: 13.756, file_cluster_12: 15.614
- **Magnitude:** 16279.72 | **LOC:** 26272 | **CtrlFlow:** 14.7% | **Authorship Centralization:** 60.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **31**; blast radius 0.093; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (86.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (71.7%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `and` **(I/O & Config Routines)** (Impact: 17.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Race Conditions:* 13 instances
* *Amplified Cascading Flux:* 1963 instances
* *Async & Concurrency (weighted view):* 83
* *State Mutation (weighted view):* 7442
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3267`, Structural Keywords (return/def/void/export) `structural_boundaries: 4154`, Calls & Signatures With Arguments `args: 394`, Function Declarations `func_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4975`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 3516`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 149`
* *Architecture:* File & Network I/O `io: 592`, Public / Exported Surface `api: 2`, Async & Concurrency `concurrency: 18`, Imports & Includes `import: 192`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Test Assertions `test: 10`, Locks & Synchronization `sync_locks: 17`, Resource Cleanup (close/free/dispose) `cleanup: 83`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.093
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` $config_sh, config_h.SH, $file.sh, myread, $file, $file), checkcc, extract...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `vms/vms.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.051)
- **Top Global Matches:** file_cluster_8: 8.051, file_cluster_6: 10.875, file_cluster_4: 19.113
- **Magnitude:** 14801.94 | **LOC:** 14086 | **CtrlFlow:** 28.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **24** in-repo importer(s); it depends on **42**; blast radius 0.705; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.8%), Guard Balance (formerly Safety Score) (81.8%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 99.4413% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `store_pipelocs` **(Many-Argument Workhorses)** (Impact: 534.7)
  * `int_tovmsspec` **(Many-Argument Workhorses)** (Impact: 474.2)
    * *Intent:* /*{{{ char *tovmsspec[_ts](char *path, char *buf, int * utf8_flag)*/
  * `posix_to_vmsspec_hardway` **(Many-Argument Workhorses)** (Impact: 443.5)
    * *Intent:* */
  * `int_fileify_dirspec` **(Many-Argument Workhorses)** (Impact: 335.0)
    * *Intent:* ** tounixpath() - convert a directory spec into a Unix-style path. ** tovmspath() - convert a direct...
  * `int_rmsexpand` **(Many-Argument Workhorses)** (Impact: 322.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2337 instances
* *State Mutation (weighted view):* 7263
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2426`, Structural Keywords (return/def/void/export) `structural_boundaries: 1022`, Calls & Signatures With Arguments `args: 754`, Function Declarations `func_start: 188`, Class / Struct Declarations `class_start: 140`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 168`, Process Exit, Eval & Shell Execution `high_risk_execution: 14`, State Mutation `state_mutation: 2589`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 9`, FIXME / HACK Markers `fragile_debt: 16`, Unreferenced Definitions `unreferenced_by_name: 95`
* *Architecture:* File & Network I/O `io: 31`, Public / Exported Surface `api: 150`, Imports & Includes `import: 42`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 197`, Resource Cleanup (close/free/dispose) `cleanup: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.705
  * `Betweenness (structural):` 2.2e-05 | `Closeness (structural):` 0.012179
  * `Imports (Out-Degree: 20):` EXTERN.h, XSUB.h, acedef.h, acldef.h, armdef.h, chpdef.h, clidef.h, climsgdef.h...
  * `Imported By (In-Degree: 24):` (Excluded from Brief to save tokens)

### `cpan/perlfaq/lib/perlfaq4.pod` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.069)
- **Top Global Matches:** file_cluster_2: 4.069, file_cluster_13: 5.769, file_cluster_17: 6.003
- **Magnitude:** 14519.85 | **LOC:** 2771 | **CtrlFlow:** 15.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.4%), Complexity Load (formerly Cognitive Load) (8.4%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 301`, Calls & Signatures With Arguments `args: 19`, Function Declarations `func_start: 18`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.093
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `sv.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.388)
- **Top Global Matches:** file_cluster_6: 7.388, file_cluster_4: 13.228, file_cluster_8: 13.591
- **Magnitude:** 14516.86 | **LOC:** 18761 | **CtrlFlow:** 27.5% | **Authorship Centralization:** 48.0%
- **Blast Radius:** changing it is visible to **57** in-repo importer(s); it depends on **5**; blast radius 1.321; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.7%), Debt Markers (formerly Tech Debt) (81.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Perl_sv_vcatpvfn_flags` **(Many-Argument Workhorses)** (Impact: 1369.1)
  * `Perl_sv_setsv_flags` **(Many-Argument Workhorses)** (Impact: 960.3)
  * `S_find_uninit_var` **(Many-Argument Workhorses)** (Impact: 781.0)
    * *Intent:* */
  * `Perl_sv_clear` **(Many-Argument Workhorses)** (Impact: 767.9)
    * *Intent:* */
  * `S_format_hexfp` **(Many-Argument Workhorses)** (Impact: 238.6)
    * *Intent:* * built-in snprintf()s which are used for most of the f/p formats, don't * universally handle %a/%A....
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1471 instances
* *State Mutation (weighted view):* 4864
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2660`, Structural Keywords (return/def/void/export) `structural_boundaries: 1115`, Calls & Signatures With Arguments `args: 904`, Function Declarations `func_start: 254`, Class / Struct Declarations `class_start: 24`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 244`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 1922`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 10`, FIXME / HACK Markers `fragile_debt: 59`, Unreferenced Definitions `unreferenced_by_name: 220`
* *Architecture:* Public / Exported Surface `api: 207`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 218`, Documentation Blocks `doc: 3`, Immutability (const/readonly/final) `immutability_locks: 930`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.321
  * `Betweenness (structural):` 7e-05 | `Closeness (structural):` 0.014365
  * `Imports (Out-Degree: 35):` EXTERN.h, perl.h, regcomp.h, rms.h, mman.h
  * `Imported By (In-Degree: 57):` (Excluded from Brief to save tokens)

### `pod/perlre.pod` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.441)
- **Top Global Matches:** file_cluster_2: 4.441, file_cluster_13: 5.863, file_cluster_17: 6.144
- **Magnitude:** 14110.37 | **LOC:** 3524 | **CtrlFlow:** 27.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.7%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (28.5%), Complexity Load (formerly Cognitive Load) (14.5%), Mutation Surface (formerly State Flux) (13.9%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 12 instances
* *State Mutation (weighted view):* 38
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 728`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 3`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 14`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 23`, Imports & Includes `import: 34`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.093
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `op.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.108)
- **Top Global Matches:** file_cluster_6: 7.108, file_cluster_8: 11.764, file_cluster_4: 14.19
- **Magnitude:** 13934.94 | **LOC:** 17650 | **CtrlFlow:** 33.3% | **Authorship Centralization:** 34.6%
- **Blast Radius:** changing it is visible to **34** in-repo importer(s); it depends on **8**; blast radius 0.884; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (82.5%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (73.6%)
- **Documentation Coverage:** 49.8469% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `Perl_newATTRSUB_x` **(Many-Argument Workhorses)** (Impact: 480.2)
    * *Intent:* */ /* _x = extended */
  * `Perl_op_lvalue_flags` **(Many-Argument Workhorses)** (Impact: 454.2)
    * *Intent:* */
  * `S_pmtrans` **(Many-Argument Workhorses)** (Impact: 365.8)
    * *Intent:* * a translation table attached as o->op_pv. * Free expr and repl. * It expects the toker to have alr...
  * `Perl_scalarvoid` **(Compute Cores)** (Impact: 308.3)
    * *Intent:* /* apply void context to the optree arg */
  * `Perl_newMYSUB` **(Many-Argument Workhorses)** (Impact: 236.0)
    * *Intent:* */
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Amplified Cascading Flux:* 1629 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 0
* *State Mutation (weighted view):* 5142
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2827`, Structural Keywords (return/def/void/export) `structural_boundaries: 985`, Calls & Signatures With Arguments `args: 1066`, Function Declarations `func_start: 288`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 203`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 1884`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 11`, FIXME / HACK Markers `fragile_debt: 18`, Unreferenced Definitions `unreferenced_by_name: 240`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 215`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 224`, Documentation Blocks `doc: 16`, Immutability (const/readonly/final) `immutability_locks: 405`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.884
  * `Betweenness (structural):` 4.8e-05 | `Closeness (structural):` 0.012849
  * `Imports (Out-Degree: 40):` EXTERN.h, XSUB.h, feature.h, invlist_inline.h, keywords.h, perl.h, regcomp.h, mman.h
  * `Imported By (In-Degree: 34):` (Excluded from Brief to save tokens)

### `regcomp.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.608)
- **Top Global Matches:** file_cluster_8: 5.608, file_cluster_6: 15.104, file_cluster_3: 21.765
- **Magnitude:** 13205.66 | **LOC:** 16628 | **CtrlFlow:** 27.7% | **Authorship Centralization:** 93.8%
- **Blast Radius:** changing it is visible to **18** in-repo importer(s); it depends on **10**; blast radius 0.437; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (96.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.2%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `S_regclass` **(Many-Argument Workhorses)** (Impact: 1334.0)
  * `S_regatom` **(Many-Argument Workhorses)** (Impact: 958.1)
    * *Intent:* */
  * `S_reg` **(Many-Argument Workhorses)** (Impact: 908.4)
    * *Intent:* * has to add them to its *flagp. This means that it takes extra steps to keep * passing a flag upwar...
  * `S_parse_uniprop_string` **(Many-Argument Workhorses)** (Impact: 807.7)
  * `Perl_re_op_compile` **(Many-Argument Workhorses)** (Impact: 709.5)
    * *Intent:* * by node. This design is to minimize, to the extent possible, memory churn * when doing the realloc...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1494 instances
* *State Mutation (weighted view):* 4816
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2240`, Structural Keywords (return/def/void/export) `structural_boundaries: 875`, Calls & Signatures With Arguments `args: 607`, Function Declarations `func_start: 88`, Class / Struct Declarations `class_start: 25`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 118`, State Mutation `state_mutation: 1828`, Commented-Out Code `dead_code: 7`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 32`, Unreferenced Definitions `unreferenced_by_name: 70`
* *Architecture:* Public / Exported Surface `api: 37`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 106`, Immutability (const/readonly/final) `immutability_locks: 302`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.437
  * `Betweenness (structural):` 4e-05 | `Closeness (structural):` 0.01061
  * `Imports (Out-Degree: 33):` EXTERN.h, feature.h, invlist_inline.h, perl.h, re_comp.h, re_top.h, regcomp.h, regcomp_internal.h...
  * `Imported By (In-Degree: 18):` (Excluded from Brief to save tokens)

### `toke.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.648)
- **Top Global Matches:** file_cluster_8: 6.648, file_cluster_6: 16.273, file_cluster_3: 21.119
- **Magnitude:** 13053.98 | **LOC:** 14900 | **CtrlFlow:** 35.5% | **Authorship Centralization:** 88.1%
- **Blast Radius:** changing it is visible to **11** in-repo importer(s); it depends on **5**; blast radius 0.286; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (83.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (80.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 49.6711% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `yyl_word_or_keyword` **(Many-Argument Workhorses)** (Impact: 861.0)
  * `S_scan_const` **(Many-Argument Workhorses)** (Impact: 450.1)
    * *Intent:* */
  * `yyl_try` **(Compute Cores)** (Impact: 385.7)
  * `S_intuit_more` **(Many-Argument Workhorses)** (Impact: 282.8)
    * *Intent:* * { and [ outside a pattern are always subscripts, so return TRUE * if we're outside a pattern and i...
  * `yyl_just_a_word` **(Many-Argument Workhorses)** (Impact: 209.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1842 instances
* *State Mutation (weighted view):* 5777
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2620`, Structural Keywords (return/def/void/export) `structural_boundaries: 744`, Calls & Signatures With Arguments `args: 1436`, Function Declarations `func_start: 164`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 114`, State Mutation `state_mutation: 2093`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 26`, Unreferenced Definitions `unreferenced_by_name: 97`
* *Architecture:* Public / Exported Surface `api: 63`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 51`, Documentation Blocks `doc: 15`, Immutability (const/readonly/final) `immutability_locks: 348`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.286
  * `Betweenness (structural):` 9e-06 | `Closeness (structural):` 0.00956
  * `Imports (Out-Degree: 30):` EXTERN.h, feature.h, invlist_inline.h, keywords.h, perl.h
  * `Imported By (In-Degree: 11):` (Excluded from Brief to save tokens)

### `pod/perlsyn.pod` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.584)
- **Top Global Matches:** file_cluster_2: 4.584, file_cluster_13: 6.207, file_cluster_17: 6.401
- **Magnitude:** 12787.69 | **LOC:** 1507 | **CtrlFlow:** 47.1% | **Authorship Centralization:** 50.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.3%), Complexity Load (formerly Cognitive Load) (24.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (19.7%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 544`, Calls & Signatures With Arguments `args: 4`, Function Declarations `func_start: 6`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.093
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pod/perl5160delta.pod` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.359)
- **Top Global Matches:** file_cluster_2: 3.359, file_cluster_17: 5.567, file_cluster_13: 6.042
- **Magnitude:** 11417.2 | **LOC:** 4315 | **CtrlFlow:** 11.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.6%), Complexity Load (formerly Cognitive Load) (7.3%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 330`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 6`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 4`
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.093
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `regexec.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.5)
- **Top Global Matches:** file_cluster_8: 8.5, file_cluster_6: 16.697, file_cluster_3: 22.316
- **Magnitude:** 10383.0 | **LOC:** 12653 | **CtrlFlow:** 28.6% | **Authorship Centralization:** 69.2%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 0.101; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (97.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.8%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `S_regmatch` **(Many-Argument Workhorses)** (Impact: 1630.0)
    * *Intent:* */ /* returns -1 on failure, $+[0] on success */
  * `S_find_byclass` **(Many-Argument Workhorses)** (Impact: 876.0)
    * *Intent:* /* We know what class REx starts with. Try to find this position... */ /* if reginfo->intuit, its a ...
  * `S_regrepeat` **(Many-Argument Workhorses)** (Impact: 594.0)
    * *Intent:* * * What 'simple' means is a node which can be the operand of a quantifier like * '+', or {1,3} * * ...
  * `Perl_regexec_flags` **(Many-Argument Workhorses)** (Impact: 505.5)
    * *Intent:* */
  * `Perl_re_intuit_start` **(Many-Argument Workhorses)** (Impact: 427.1)
    * *Intent:* * stclass = [ax] * * Be aware that during the course of this function, sometimes 'anchored' * refers...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1244 instances
* *State Mutation (weighted view):* 3953
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1874`, Structural Keywords (return/def/void/export) `structural_boundaries: 672`, Calls & Signatures With Arguments `args: 458`, Function Declarations `func_start: 60`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 295`, State Mutation `state_mutation: 1465`, Commented-Out Code `dead_code: 7`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 18`, Unreferenced Definitions `unreferenced_by_name: 49`
* *Architecture:* Public / Exported Surface `api: 22`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 80`, Documentation Blocks `doc: 2`, Immutability (const/readonly/final) `immutability_locks: 270`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.101
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.006865
  * `Imports (Out-Degree: 26):` EXTERN.h, invlist_inline.h, perl.h, re_comp.h, re_top.h, regcomp.h, unicode_constants.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pod/perl5140delta.pod` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.673)
- **Top Global Matches:** file_cluster_2: 3.673, file_cluster_17: 5.791, file_cluster_13: 6.194
- **Magnitude:** 10341.14 | **LOC:** 4591 | **CtrlFlow:** 17.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.8%), Complexity Load (formerly Cognitive Load) (8.9%), Debt Markers (formerly Tech Debt) (8.7%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 507`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 6`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* None
* *Defense:* Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.093
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/unicore/mktables` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.373)
- **Top Global Matches:** file_cluster_6: 6.373, file_cluster_4: 11.089, file_cluster_8: 14.669
- **Magnitude:** 10163.92 | **LOC:** 20935 | **CtrlFlow:** 22.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **25**; blast radius 0.093; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_add_delete` **(Many-Argument Workhorses)** (Impact: 482.8)
  * `write` **(Many-Argument Workhorses)** (Impact: 309.2)
  * `compile_perl` **(I/O & Config Routines)** (Impact: 254.4)
  * `new` **(Many-Argument Workhorses)** (Impact: 191.9)
  * `process_generic_property_file` **(Many-Argument Workhorses)** (Impact: 149.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Mitigated Memory Allocs:* 19 instances
* *Amplified Cascading Flux:* 1325 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *Manual Memory Allocation (weighted view):* 26
* *State Mutation (weighted view):* 4371
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2216`, Structural Keywords (return/def/void/export) `structural_boundaries: 3014`, Calls & Signatures With Arguments `args: 308`, Function Declarations `func_start: 261`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 1721`, Commented-Out Code `dead_code: 9`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 17`, Duplicated Logic `duplicate_logic: 11`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 238`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 74`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 39`, Documentation Blocks `doc: 1`, Test Assertions `test: 1`, Locks & Synchronization `sync_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 23`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.093
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 12):` Carp, Config, File::Find, File::Path, File::Spec, Text::Tabs, builtin, by...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pod/perl5004delta.pod` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.895)
- **Top Global Matches:** file_cluster_2: 3.895, file_cluster_13: 5.162, file_cluster_17: 5.448
- **Magnitude:** 9750.19 | **LOC:** 1613 | **CtrlFlow:** 23.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (53.3%), Debt Markers (formerly Tech Debt) (15.5%), Complexity Load (formerly Cognitive Load) (14.1%), Mutation Surface (formerly State Flux) (13.8%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 5 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 16
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 263`, Structural Keywords (return/def/void/export) `structural_boundaries: 85`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 8`, State Mutation `state_mutation: 6`, FIXME / HACK Markers `fragile_debt: 6`
* *Architecture:* File & Network I/O `io: 17`, Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.093
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pod/perltie.pod` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.253)
- **Top Global Matches:** file_cluster_2: 4.253, file_cluster_13: 4.934, file_cluster_17: 5.244
- **Magnitude:** 9464.19 | **LOC:** 1258 | **CtrlFlow:** 10.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (52.1%), Mutation Surface (formerly State Flux) (24.9%), Complexity Load (formerly Cognitive Load) (14.2%), Connectivity (formerly Api Exposure) (9.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 8 instances
* *Manual Memory Allocation (weighted view):* 7
* *State Mutation (weighted view):* 31
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 97`, Structural Keywords (return/def/void/export) `structural_boundaries: 180`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 5`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 15`, TODO / Stub Markers `planned_debt: 4`
* *Architecture:* File & Network I/O `io: 43`, Public / Exported Surface `api: 26`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.093
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/B/Deparse.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.57)
- **Top Global Matches:** file_cluster_4: 6.57, file_cluster_15: 9.354, file_cluster_11: 9.964
- **Magnitude:** 7625.8 | **LOC:** 7691 | **CtrlFlow:** 28.8% | **Authorship Centralization:** 87.5%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **12**; blast radius 0.162; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.9%), Complexity Load (formerly Cognitive Load) (95.2%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pp_entersub` **(Many-Argument Workhorses)** (Impact: 113.8)
  * `deparse_multiparam` **(Many-Argument Workhorses)** (Impact: 109.0)
    * *Intent:* # subroutine signature. If possible, returns either: # minus the surrounding parentheses. # the beha...
  * `pp_list` **(Many-Argument Workhorses)** (Impact: 109.0)
  * `loop_common` **(Many-Argument Workhorses)** (Impact: 102.0)
  * `deparse_argops` **(Many-Argument Workhorses)** (Impact: 97.8)
    * *Intent:* # following the signature ops plus the signature string; else return the # empty list. # # Normally ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 857 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *State Mutation (weighted view):* 2624
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1450`, Structural Keywords (return/def/void/export) `structural_boundaries: 2359`, Calls & Signatures With Arguments `args: 323`, Function Declarations `func_start: 539`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 910`, Commented-Out Code `dead_code: 12`, TODO / Stub Markers `planned_debt: 23`, FIXME / HACK Markers `fragile_debt: 15`, Unreferenced Definitions `unreferenced_by_name: 361`
* *Architecture:* File & Network I/O `io: 22`, Public / Exported Surface `api: 534`, Imports & Includes `import: 58`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 40`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.162
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.000818
  * `Imports (Out-Degree: 5):` B, B::Op_private, Carp, Config, Data::Dumper, builtin, feature, if...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `pod/perlobj.pod` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.708)
- **Top Global Matches:** file_cluster_2: 4.708, file_cluster_13: 4.766, file_cluster_17: 5.482
- **Magnitude:** 6441.11 | **LOC:** 1091 | **CtrlFlow:** 13.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (48.9%), Complexity Load (formerly Cognitive Load) (16.2%), Debt Markers (formerly Tech Debt) (11.4%), Connectivity (formerly Api Exposure) (9.4%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 107`, Structural Keywords (return/def/void/export) `structural_boundaries: 262`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 23`, Class / Struct Declarations `class_start: 12`
* *Risk/State:* State Mutation `state_mutation: 1`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 33`, Public / Exported Surface `api: 26`, Imports & Includes `import: 25`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 6`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.093
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pod/perlipc.pod` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.509)
- **Top Global Matches:** file_cluster_2: 4.509, file_cluster_13: 5.985, file_cluster_17: 6.031
- **Magnitude:** 6151.88 | **LOC:** 1841 | **CtrlFlow:** 12.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Concurrency Surface (formerly Concurrency) (67.9%), Guard Balance (formerly Safety Score) (60.9%), Mutation Surface (formerly State Flux) (19.3%), Complexity Load (formerly Cognitive Load) (13.1%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 8 instances
* *Amplified Race Conditions:* 6 instances
* *Amplified Cascading Flux:* 9 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 39
* *Async & Concurrency (weighted view):* 52
* *State Mutation (weighted view):* 35
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 147`, Structural Keywords (return/def/void/export) `structural_boundaries: 103`, Calls & Signatures With Arguments `args: 8`, Function Declarations `func_start: 11`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 47`, State Mutation `state_mutation: 17`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* File & Network I/O `io: 31`, Public / Exported Surface `api: 4`, Async & Concurrency `concurrency: 22`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 11`, Documentation Blocks `doc: 1`, Locks & Synchronization `sync_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 26`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.093
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pod/perlcall.pod` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.116)
- **Top Global Matches:** file_cluster_2: 3.116, file_cluster_17: 5.114, file_cluster_13: 5.181
- **Magnitude:** 6065.75 | **LOC:** 2001 | **CtrlFlow:** 11.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.1%), Mutation Surface (formerly State Flux) (18.1%), Complexity Load (formerly Cognitive Load) (8.5%), Connectivity (formerly Api Exposure) (6.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 6 instances
* *State Mutation (weighted view):* 32
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 158`, Structural Keywords (return/def/void/export) `structural_boundaries: 83`, Calls & Signatures With Arguments `args: 10`, Function Declarations `func_start: 19`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 20`
* *Architecture:* File & Network I/O `io: 19`, Public / Exported Surface `api: 11`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.093
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pod/perlebcdic.pod` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.441)
- **Top Global Matches:** file_cluster_2: 3.441, file_cluster_17: 5.469, file_cluster_13: 5.93
- **Magnitude:** 5863.52 | **LOC:** 2021 | **CtrlFlow:** 6.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (51.8%), Mutation Surface (formerly State Flux) (11.3%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (10.2%), Debt Markers (formerly Tech Debt) (9.7%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 14
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 105`, Structural Keywords (return/def/void/export) `structural_boundaries: 18`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 20`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 8`, FIXME / HACK Markers `fragile_debt: 3`
* *Architecture:* File & Network I/O `io: 47`, Public / Exported Surface `api: 2`, Imports & Includes `import: 10`
* *Defense:* Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.093
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `ext/Pod-Html/corpus/perlvar-copy.pod` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.539)
- **Top Global Matches:** file_cluster_2: 4.539, file_cluster_13: 5.584, file_cluster_17: 5.972
- **Magnitude:** 5198.37 | **LOC:** 1743 | **CtrlFlow:** 21.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (55.8%), Complexity Load (formerly Cognitive Load) (11.8%), Mutation Surface (formerly State Flux) (11.8%), Test Surface (formerly Verification) (2.3%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 4 instances
* *Manual Memory Allocation (weighted view):* 4
* *State Mutation (weighted view):* 12
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 261`, Structural Keywords (return/def/void/export) `structural_boundaries: 78`, Calls & Signatures With Arguments `args: 2`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, Process Exit, Eval & Shell Execution `high_risk_execution: 16`, State Mutation `state_mutation: 4`
* *Architecture:* File & Network I/O `io: 15`, Public / Exported Surface `api: 1`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.093
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cpan/Math-BigInt/lib/Math/BigFloat.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.061)
- **Top Global Matches:** file_cluster_8: 8.061, file_cluster_6: 17.64, file_cluster_3: 20.769
- **Magnitude:** 5168.26 | **LOC:** 8580 | **CtrlFlow:** 35.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **33** in-repo importer(s); it depends on **10**; blast radius 1.459; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (82.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `from_ieee754` **(Many-Argument Workhorses)** (Impact: 109.0)
  * `import` **(Many-Argument Workhorses)** (Impact: 88.2)
    * *Intent:* ############################################################################### # Private methods an...
  * `new` **(Many-Argument Workhorses)** (Impact: 76.5)
    * *Intent:* ############################################################################### # Constructor method...
  * `_log_10` **(Many-Argument Workhorses)** (Impact: 72.9)
  * `bmuladd` **(I/O & Config Routines)** (Impact: 70.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 738 instances
* *Manual Memory Allocation (weighted view):* 146
* *State Mutation (weighted view):* 2356
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1407`, Structural Keywords (return/def/void/export) `structural_boundaries: 2031`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 116`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 880`, Commented-Out Code `dead_code: 19`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 28`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 112`, Imports & Includes `import: 39`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 65`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.459
  * `Betweenness (structural):` 7.4e-05 | `Closeness (structural):` 0.071899
  * `Imports (Out-Degree: 5):` Carp, Exporter, Math::BigFloat, Math::BigInt, Math::BigRat, Math::Complex, Scalar::Util, overload...
  * `Imported By (In-Degree: 33):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `cpan/bignum/t/import-bigfloat.t` (PERL) | Magnitude: 31.88 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: State Mutation (state_mutation: 14), Test Assertions (test: 14), Space Indentation (indent_spaces: 10), Defensive Checks (assert/try/guards) (safety: 9)
- `cpan/bignum/t/import-bigint.t` (PERL) | Magnitude: 33.88 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: State Mutation (state_mutation: 14), Test Assertions (test: 14), Space Indentation (indent_spaces: 10), Defensive Checks (assert/try/guards) (safety: 9)
- `cpan/bignum/t/import-bignum.t` (PERL) | Magnitude: 33.88 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: State Mutation (state_mutation: 14), Test Assertions (test: 14), Space Indentation (indent_spaces: 10), Defensive Checks (assert/try/guards) (safety: 9)
- `cpan/bignum/t/import-bigrat.t` (PERL) | Magnitude: 33.88 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: State Mutation (state_mutation: 14), Test Assertions (test: 14), Space Indentation (indent_spaces: 10), Defensive Checks (assert/try/guards) (safety: 9)
- `cpan/Encode/t/rt113164.t` (PERL) | Magnitude: 20.6 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Imports & Includes (import: 5), Branches & Conditionals (branch: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `cpan/Test-Simple/lib/Test/Tester/Capture.pm` (PERL) | Magnitude: 141.48 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 110), Structural Keywords (return/def/void/export) (structural_boundaries: 53), State Mutation (state_mutation: 29), Branches & Conditionals (branch: 19)
- `ext/mro/mro.pm` (PERL) | Magnitude: 19.08 | Delta: **0.028** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 120), Branches & Conditionals (branch: 69), Space Indentation (indent_spaces: 25), File & Network I/O (io: 23)
- `cpan/CPAN-Meta-YAML/t/lib/TestUtils.pm` (PERL) | Magnitude: 23.36 | Delta: **0.033** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 27), Space Indentation (indent_spaces: 23), Public / Exported Surface (api: 8), Imports & Includes (import: 7)
- `cpan/Filter-Util-Call/filter-util.pl` (PERL) | Magnitude: 56.98 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Branches & Conditionals (branch: 11), State Mutation (state_mutation: 10)
- `ext/B/t/terse.t` (PERL) | Magnitude: 35.62 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Global State (globals: 14), Branches & Conditionals (branch: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `t/uni/bless.t` (PERL) | Magnitude: 28.84 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Explicit Casts & Conversions (explicit_casts: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 21)
- `t/op/substr_left.t` (PERL) | Magnitude: 44.26 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Test Assertions (test: 31), State Mutation (state_mutation: 28), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Space Indentation (indent_spaces: 13)
- `ext/XS-APItest/t/delimcpy.t` (PERL) | Magnitude: 38.72 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 134), Test Assertions (test: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 32), State Mutation (state_mutation: 30)
- `t/op/symbolcache.t` (PERL) | Magnitude: 21.4 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Test Assertions (test: 9), Function Declarations (func_start: 8), Public / Exported Surface (api: 8)
- `t/mro/next_edgecases.t` (PERL) | Magnitude: 10.62 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 62), Structural Keywords (return/def/void/export) (structural_boundaries: 32), Imports & Includes (import: 15), Defensive Checks (assert/try/guards) (safety: 11)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `t/lib/universal.t` (PERL) | Magnitude: 14.72 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 13), Manual Memory Allocation (memory_alloc: 12), Immutability (const/readonly/final) (immutability_locks: 12), State Mutation (state_mutation: 10)
- `t/mro/dbic_c3_utf8.t` (PERL) | Magnitude: 39.02 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 86), Structural Keywords (return/def/void/export) (structural_boundaries: 71), Imports & Includes (import: 27), Class / Struct Declarations (class_start: 22)
- `cpan/IO-Compress/t/105oneshot-zip-only.t` (PERL) | Magnitude: 55.88 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 201), Structural Keywords (return/def/void/export) (structural_boundaries: 81), Decorators, Annotations & Attributes (decorators: 34), State Mutation (state_mutation: 27)
- `cpan/Test-Simple/lib/Test/Simple.pm` (PERL) | Magnitude: 6.82 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Branches & Conditionals (branch: 16), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Process Exit, Eval & Shell Execution (high_risk_execution: 8)
- `cpan/Config-Perl-V/t/27_plv5202.t` (PERL) | Magnitude: 23.32 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 79), Variable Declarations (core_var_decl: 44), snake_case Names (design_snake_case: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 26)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `t/comp/term.t` (PERL) | Magnitude: 50.0 | Delta: **0.117** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Print / Console Output (debug_prints: 49), Global State (globals: 36), Branches & Conditionals (branch: 26), State Mutation (state_mutation: 22)
- `t/mro/method_caching_utf8.t` (PERL) | Magnitude: 4.16 | Delta: **0.176** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 56), Space Indentation (indent_spaces: 38), Closures & Lambdas (closures: 34), Test Assertions (test: 29)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `cpan/Unicode-Collate/t/index.t` (PERL) | Magnitude: 321.16 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: State Mutation (state_mutation: 129), Structural Keywords (return/def/void/export) (structural_boundaries: 127), Test Assertions (test: 94), Space Indentation (indent_spaces: 55)
- `cpan/Test-Simple/lib/Test2/Workflow.pm` (PERL) | Magnitude: 106.24 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 90), Structural Keywords (return/def/void/export) (structural_boundaries: 50), Branches & Conditionals (branch: 24), State Mutation (state_mutation: 19)
- `cpan/Test-Harness/lib/App/Prove/State/Result/Test.pm` (PERL) | Magnitude: 15.52 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 37), Space Indentation (indent_spaces: 32), Branches & Conditionals (branch: 28), Variable Declarations (core_var_decl: 13)
- `t/op/threads.t` (PERL) | Magnitude: 92.64 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 140), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Branches & Conditionals (branch: 30), Tab Indentation (indent_tabs: 27)
- `cpan/CPAN/lib/CPAN/Distrostatus.pm` (PERL) | Magnitude: 30.48 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Calls & Signatures With Arguments (args: 6), Function Declarations (func_start: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `win32/fcrypt.c` (C) | Magnitude: 244.16 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 182), Bitwise Operations (bitwise_ops: 144), State Mutation (state_mutation: 92), Variable Declarations (core_var_decl: 44)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `cpan/version/t/06noop.t` (PERL) | Magnitude: 24.48 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Defensive Checks (assert/try/guards) (safety: 9), State Mutation (state_mutation: 9), Global State (globals: 9), Regex & String Matching (regex_execution: 9)
- `cpan/HTTP-Tiny/t/160_cookies.t` (PERL) | Magnitude: 40.32 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 45), Branches & Conditionals (branch: 10), State Mutation (state_mutation: 8)
- `t/bigmem/pos.t` (PERL) | Magnitude: 20.36 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 5), Structural Keywords (return/def/void/export) (structural_boundaries: 3), State Mutation (state_mutation: 3), Global State (globals: 2)
- `cpan/Test-Harness/t/parser-subclass.t` (PERL) | Magnitude: 28.0 | Delta: **0.02** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 36), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Test Assertions (test: 13), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 9)
- `cpan/HTTP-Tiny/t/130_redirect.t` (PERL) | Magnitude: 31.22 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 40), Branches & Conditionals (branch: 13), Imports & Includes (import: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `cpan/Win32/t/GetShortPathName.t` (PERL) | Magnitude: 15.48 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Test Assertions (test: 5), Imports & Includes (import: 3)
- `t/op/yadayada.t` (PERL) | Magnitude: 29.48 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 15), Global State (globals: 14), Space Indentation (indent_spaces: 14), State Mutation (state_mutation: 11)
- `t/mro/dbic_dfs_utf8.t` (PERL) | Magnitude: 39.04 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 86), Structural Keywords (return/def/void/export) (structural_boundaries: 71), Imports & Includes (import: 27), Class / Struct Declarations (class_start: 22)
- `cpan/Encode/t/at-cn.t` (PERL) | Magnitude: 13.9 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 11), Test Assertions (test: 5), Imports & Includes (import: 5)
- `cpan/JSON-PP/t/004_dwiw_encode.t` (PERL) | Magnitude: 27.76 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 31), Structural Keywords (return/def/void/export) (structural_boundaries: 12), State Mutation (state_mutation: 12), Test Assertions (test: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `cpan/libnet/lib/Net/FTP.pm` (PERL) | Magnitude: 1022.96 | Delta: **0.038** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 800), Structural Keywords (return/def/void/export) (structural_boundaries: 417), Branches & Conditionals (branch: 251), Calls & Signatures With Arguments (args: 112)
- `cpan/CPAN-Meta-Requirements/lib/CPAN/Meta/Requirements/Range.pm` (PERL) | Magnitude: 377.38 | Delta: **0.046** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 266), Structural Keywords (return/def/void/export) (structural_boundaries: 145), Branches & Conditionals (branch: 78), State Mutation (state_mutation: 49)
- `regen/charset_translations.pl` (PERL) | Magnitude: 158.24 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 164), Structural Keywords (return/def/void/export) (structural_boundaries: 61), Branches & Conditionals (branch: 41), State Mutation (state_mutation: 20)
- `cpan/Test-Simple/lib/Test2/Util/Stash.pm` (PERL) | Magnitude: 118.32 | Delta: **0.079** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 92), Space Indentation (indent_spaces: 88), Branches & Conditionals (branch: 28), State Mutation (state_mutation: 16)
- `win32/FindExt.pm` (PERL) | Magnitude: 148.4 | Delta: **0.142** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 67), Structural Keywords (return/def/void/export) (structural_boundaries: 36), Branches & Conditionals (branch: 32), State Mutation (state_mutation: 23)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `ext/Pod-Html/t/lib/Testing.pm` (PERL) | Magnitude: 162.28 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 292), Structural Keywords (return/def/void/export) (structural_boundaries: 93), Branches & Conditionals (branch: 74), Variable Declarations (core_var_decl: 62)
- `install_lib.pl` (PERL) | Magnitude: 193.34 | Delta: **0.088** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 61), Space Indentation (indent_spaces: 57), Branches & Conditionals (branch: 49), Structural Keywords (return/def/void/export) (structural_boundaries: 47)
- `cpan/Text-Balanced/lib/Text/Balanced.pm` (PERL) | Magnitude: 1027.64 | Delta: **0.166** (centroid distance) | Secondary Pull: `file_cluster_8`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1003), Structural Keywords (return/def/void/export) (structural_boundaries: 333), Branches & Conditionals (branch: 290), Regex & String Matching (regex_execution: 230)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `lib/builtin-taint.t` (PERL) | Magnitude: 9.6 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Test Assertions (test: 6), Calls & Signatures With Arguments (args: 3)
- `t/op/hashassign.t` (PERL) | Magnitude: 156.52 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 243), Test Assertions (test: 175), Structural Keywords (return/def/void/export) (structural_boundaries: 92), State Mutation (state_mutation: 88)
- `cpan/Pod-Simple/t/00about.t` (PERL) | Magnitude: 51.04 | Delta: **0.023** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 60), Branches & Conditionals (branch: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 18), State Mutation (state_mutation: 12)
- `hints/netbsd.sh` (SHELL) | Magnitude: 198.48 | Delta: **0.027** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 135), Variable Declarations (core_var_decl: 89), snake_case Names (design_snake_case: 89), State Mutation (state_mutation: 65)
- `t/mro/pkg_gen.t` (PERL) | Magnitude: 21.62 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 10), Test Assertions (test: 8), State Mutation (state_mutation: 5), Imports & Includes (import: 5)

### Mixed-Responsibility Refactoring Targets for: file_cluster_8
- `pp.c` (C) | Magnitude: 3786.16 | Delta: **0.123** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 5799), Branches & Conditionals (branch: 1633), Pointers & Addressing (pointers: 1220), State Mutation (state_mutation: 1052)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `cpan/Digest/lib/Digest.pm` (PERL) | Magnitude: 53.46 | Delta: **0.022** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 63), Structural Keywords (return/def/void/export) (structural_boundaries: 60), Branches & Conditionals (branch: 36), State Mutation (state_mutation: 14)
- `ext/B/t/invlist.t` (PERL) | Magnitude: 19.88 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Branches & Conditionals (branch: 6), Imports & Includes (import: 4)
- `lib/User/pwent.pm` (PERL) | Magnitude: 101.3 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 94), Structural Keywords (return/def/void/export) (structural_boundaries: 67), Branches & Conditionals (branch: 34), State Mutation (state_mutation: 17)
- `cpan/experimental/lib/experimental.pm` (PERL) | Magnitude: 56.4 | Delta: **0.117** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 92), Structural Keywords (return/def/void/export) (structural_boundaries: 57), Variable Declarations (core_var_decl: 39), snake_case Names (design_snake_case: 39)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `toke.c` -> Churn: **80.08%** | Cog Load: 83.3631% | Debt: 38.4339%
- `numeric.c` -> Churn: **78.04%** | Cog Load: 96.9342% | Debt: 75.8141%
- `op.c` -> Churn: **65.82%** | Cog Load: 82.4554% | Debt: 73.5576%
- `sv.c` -> Churn: **62.91%** | Cog Load: 95.6614% | Debt: 81.647%
- `regcomp.c` -> Churn: **58.4%** | Cog Load: 96.2338% | Debt: 31.8713%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `vms/vms.c` -> **Karl Williamson** (100.0% isolated ownership) | Magnitude: 14801.94
- `pod/perlre.pod` -> **Karl Williamson** (100.0% isolated ownership) | Magnitude: 14110.37
- `regcomp.c` -> **Karl Williamson** (93.8% isolated ownership) | Magnitude: 13205.66
- `toke.c` -> **Karl Williamson** (88.1% isolated ownership) | Magnitude: 13053.98
- `lib/unicore/mktables` -> **Karl Williamson** (100.0% isolated ownership) | Magnitude: 10163.92

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `cpan/Test-Simple/lib/Test2/API.pm` -> **Severity: 0.255** (Bridge: 0.0026 * Flux: 96.6312%)
- `cpan/Test-Simple/lib/Test2/IPC/Driver/Files.pm` -> **Severity: 0.158** (Bridge: 0.0016 * Flux: 98.1542%)
- `cpan/Test-Simple/lib/Test2/Event.pm` -> **Severity: 0.086** (Bridge: 0.0009 * Flux: 99.9964%)
- `cpan/Test-Simple/lib/Test2/V0.pm` -> **Severity: 0.074** (Bridge: 0.0007 * Flux: 99.9575%)
- `cpan/JSON-PP/lib/JSON/PP.pm` -> **Severity: 0.062** (Bridge: 0.0006 * Flux: 99.9743%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `lib/strict.pm` -> **Severity: 32.19** (Embedded: 0.5799 * Error Risk: 55.5055%)
- `cpan/Scalar-List-Utils/lib/Scalar/Util.pm` -> **Severity: 13.013** (Embedded: 0.1938 * Error Risk: 67.1518%)
- `cpan/Test-Simple/lib/Test/More.pm` -> **Severity: 10.421** (Embedded: 0.1878 * Error Risk: 55.4883%)
- `lib/overload.pm` -> **Severity: 7.739** (Embedded: 0.1315 * Error Risk: 58.8408%)
- `cpan/Test-Simple/lib/Test/Builder/Module.pm` -> **Severity: 6.975** (Embedded: 0.1287 * Error Risk: 54.2006%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `lib/strict.pm` -> **Severity: 20589.3** (Blast Radius: 205.893 * Doc Risk: 100.0%)
- `cpan/Scalar-List-Utils/lib/Scalar/Util.pm` -> **Severity: 1866.1** (Blast Radius: 18.661 * Doc Risk: 100.0%)
- `cpan/Test-Simple/lib/Test/More.pm` -> **Severity: 1478.053** (Blast Radius: 43.699 * Doc Risk: 33.8235%)
- `cpan/Scalar-List-Utils/lib/List/Util.pm` -> **Severity: 942.3** (Blast Radius: 9.423 * Doc Risk: 100.0%)
- `lib/warnings/register.pm` -> **Severity: 706.4** (Blast Radius: 7.064 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 14133 literal sites + 229 sites through wrappers = 14362
- **`memory_alloc`:** 7303 literal sites + 158 sites through wrappers = 7461
- **`panics_and_aborts`:** 7407 literal sites + 487 sites through wrappers = 7894

- `open` (function, panics_and_aborts, primitive): 263 call sites in 129 files -- `lib/DirHandle.pm`
- `shift` (function, debug_prints, primitive): 177 call sites in 75 files -- `t/japh/abigail.t`
- `PerlMem_malloc` (macro, memory_alloc, primitive): 99 call sites in 3 files -- `iperlsys.h`
- `_new` (function, panics_and_aborts, primitive): 54 call sites in 1 files -- `cpan/Math-BigInt/lib/Math/BigInt/Lib.pm`
- `_str` (function, panics_and_aborts, primitive): 33 call sites in 1 files -- `cpan/Math-BigInt/lib/Math/BigInt/Lib.pm`
- `_add` (function, panics_and_aborts, primitive): 29 call sites in 1 files -- `cpan/Math-BigInt/lib/Math/BigInt/Lib.pm`
- `PerlMemShared_malloc` (macro, memory_alloc, primitive): 16 call sites in 7 files -- `iperlsys.h`
- `PerlMemShared_calloc` (macro, memory_alloc, primitive): 15 call sites in 2 files -- `iperlsys.h`
- `_sub` (function, panics_and_aborts, primitive): 15 call sites in 1 files -- `cpan/Math-BigInt/lib/Math/BigInt/Lib.pm`
- `_croak` (function, panics_and_aborts, primitive): 14 call sites in 1 files -- `cpan/HTTP-Tiny/lib/HTTP/Tiny.pm`
- `encode_error` (function, panics_and_aborts, primitive): 9 call sites in 1 files -- `cpan/JSON-PP/lib/JSON/PP.pm`
- `Croaker` (function, panics_and_aborts, primitive): 7 call sites in 1 files -- `regen/warnings.pl`
*(+65 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 90943 call pairs -- scoped 19.6%, unique 1.5%, ambiguous 5.4%, external 73.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| perl | 49093 | 13.6% | 0.0% | 9.8% | 76.6% |
| c | 39201 | 27.3% | 3.0% | 0.1% | 69.6% |
| shell | 1226 | 0.2% | 0.0% | 0.0% | 99.8% |
| cpp | 1088 | 37.1% | 20.8% | 2.8% | 39.3% |
| yacc | 252 | 4.4% | 0.0% | 0.0% | 95.6% |
| livecode | 75 | 0.0% | 0.0% | 0.0% | 100.0% |
| powershell | 5 | 0.0% | 0.0% | 0.0% | 100.0% |
| rexx | 3 | 33.3% | 0.0% | 0.0% | 66.7% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 2032 source files by call graph, 122 headers by include count, 2692 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `win32/win32.c` | 72 | 574 | 1063 |
| `util.c` | 64 (+9 possible) | 676 | 1505 |
| `perlio.c` | 58 | 370 | 878 |
| `sv.c` | 57 | 532 | 1228 |
| `scope.c` | 40 | 193 | 504 |

| Header | Files that include it |
|---|---|
| `EXTERN.h` | 70 |
| `perl.h` | 66 |
| `XSUB.h` | 20 |
| `regcomp.h` | 12 |
| `invlist_inline.h` | 11 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| zlib | 3 | 5 | 2 |
| openssl | 2 | 3 | 2 |
| charclass_invlists.inc | 1 | 1 | 0 |
| glib | 1 | 1 | 1 |
| perly.act | 1 | 1 | 0 |
| perly.tab | 1 | 1 | 0 |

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
