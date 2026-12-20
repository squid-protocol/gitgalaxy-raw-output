# ARCHITECTURAL_BRIEF: spamassassin
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/apache/spamassassin` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 681 analyzed artifact(s), 107369 LOC.
- **Load-bearing artifact:** `t/SATest.pm` -- 228 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `lib/Mail/SpamAssassin/Util.pm` -- pulls in 46 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `lib/Mail/SpamAssassin/Conf.pm` at magnitude 15338.56 (structural weight, not risk).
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
| Total Artifacts | 1881 |
| Analyzed Artifacts (Scanned) | 681 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 1200 |
| Total LOC | 107369 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 36.2% |
| Dominant Lang | PERL |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.4726 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.493 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 2.6% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 3.16 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 14 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PERL | 486 | 97982 | 71.4% |
| SHELL | 63 | 2417 | 9.3% |
| PLAINTEXT | 44 | 2 | 6.5% |
| MARKDOWN | 28 | 0 | 4.1% |
| POSTGRESQL | 18 | 335 | 2.6% |
| C | 15 | 5255 | 2.2% |
| YAML | 9 | 376 | 1.3% |
| MAKEFILE | 5 | 210 | 0.7% |
| SQLITE | 4 | 19 | 0.6% |
| PHP | 2 | 5 | 0.3% |
| M4 | 2 | 144 | 0.3% |
| CSS | 1 | 123 | 0.1% |
| JAVASCRIPT | 1 | 339 | 0.1% |
| XML | 1 | 0 | 0.1% |
| CSV | 1 | 3 | 0.1% |
| LIVECODE | 1 | 159 | 0.1% |

## 4.1 SOURCE ENCODINGS
> 10 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 669 |
| cp1252 | cp1252-fallback | 10 |
| unknown | unknown | 2 |

> 1 guessed file(s) read as double-byte text that decodes strictly as euc_jp / gbk / big5 / euc_kr: if that is the estate's code page, rescan with `--source-encoding euc_jp` (or the right one of those). E.g. `t/data/nice/cjk/iso-2022-jp.2`.

> 1 guessed file(s) read as double-byte text that decodes strictly as gbk: if that is the estate's code page, rescan with `--source-encoding gbk` (or the right one of those). E.g. `t/data/nice/cjk/gb2312.2`.

> 1 guessed file(s) read as double-byte text that decodes strictly as shift_jis / euc_jp / gbk / big5 / euc_kr: if that is the estate's code page, rescan with `--source-encoding shift_jis` (or the right one of those). E.g. `t/data/welcomelists/linuxplanet`.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 40%, Data / Markup / Trivial 17%, Large Core Modules (3) 17%, Compute Cores Files 9%, Many-Argument Workhorses Files 4%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 609 | 89.4% |
| Unknown | 2 | 0.3% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 70 | 10.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 1200*

**Composition by Extension & Reason:**
- `no_extension`: 248x Unsupported Format (.undeterminable), 54x Excluded (ignored directory: build), 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.cf`: 239x Excluded (Unsupported Extension: '.cf'), 5x Excluded (ignored directory: site)
- `.lm`: 172x Excluded (Unsupported Extension: '.lm')
- `.eml`: 44x Excluded (Unsupported Extension: '.eml')
- `.msg`: 44x Excluded (Unsupported Extension: '.msg')
- `.8`: 38x Excluded (ignored directory: build)
- `.1`: 32x Excluded (ignored directory: build)
- `.3`: 31x Excluded (ignored directory: build)
- `.c`: 28x Excluded (ignored directory: build)
- `.txt`: 24x Excluded (ignored directory: build)
- `.pre`: 16x Excluded (Unsupported Extension: '.pre'), 5x Excluded (ignored directory: site)
- `.2`: 15x Excluded (ignored directory: build)
- `.5`: 14x Excluded (ignored directory: build)
- `.4`: 8x Excluded (ignored directory: build)
- `.7`: 8x Excluded (ignored directory: build)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 94.9 | 29.7 | 18.6 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 100.0 | 52.4 | 54.3 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 16.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 18.0 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 4.5 | 0.0 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 97.0 | 1.1 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 67.7 | 91.7 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 72.0 | 1.9 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 1.0 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 1.8 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 43.9 | 0.0 | 0.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 1454 | 207 | 6 | `lib/Mail/SpamAssassin/Plugin/NeuralNetwork.pm` |
| cleanup | 876 | 233 | 4 | `masses/mass-check` |
| guards | 1302 | 347 | 4 | `spamc/libspamc.c` |
| danger | 2718 | 284 | 9 | `masses/bayes-testing/bayes-10pcv-driver` |
| concurrency | 140 | 60 | 0 | `lib/Mail/SpamAssassin/Dns.pm` |
| connectivity | 2510 | 293 | 10 | `lib/Mail/SpamAssassin/PerMsgStatus.pm` |
| io | 1277 | 257 | 5 | `masses/mass-check` |
| crypto | 0 | 0 | 0 | - |
| ipc | 104 | 48 | 0 | `masses/mass-check` |
| time | 380 | 102 | 2 | `masses/mass-check` |
| serialization | 6 | 4 | 0 | `tools/github/apply_pr.sh` |
| regex | 5131 | 313 | 21 | `lib/Mail/SpamAssassin/Util.pm` |
| events | 24 | 13 | 0 | `masses/bayes-testing/benchmark/helper/pgsql/analyze.sql` |
| tests | 1491 | 238 | 5 | `t/uri.t` |
| docs | 989 | 136 | 2 | `lib/Mail/SpamAssassin/Conf.pm` |
| debt | 2719 | 375 | 12 | `t/SATest.pm` |
| mutation | 18361 | 560 | 69 | `lib/Mail/SpamAssassin/Conf.pm` |
| dead_code | 659 | 184 | 3 | `lib/Mail/SpamAssassin/BayesStore/DBM.pm` |
| credential | 9 | 3 | 0 | `t/uri.t` |
| threat | 34 | 13 | 0 | `lib/Mail/SpamAssassin/Plugin/OLEVBMacro.pm` |
| ml_ai | 258 | 72 | 1 | `lib/Mail/SpamAssassin/BayesStore/Redis.pm` |
| ui | 12 | 4 | 0 | `masses/rule-qa/automc/sorttable.js` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.04**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `masses/mass-check` (Hits: 69)
- `masses/rule-update-score-gen/generate-new-scores.sh` (Hits: 45)
- `rulesrc/sandbox/dos/new-rule-score-gen/generate-new-scores` (Hits: 45)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **SATest.pm** (`t/SATest.pm`) — 228 inbound connections
2. **Logger.pm** (`lib/Mail/SpamAssassin/Logger.pm`) — 97 inbound connections
3. **Util.pm** (`lib/Mail/SpamAssassin/Util.pm`) — 74 inbound connections
4. **Plugin.pm** (`lib/Mail/SpamAssassin/Plugin.pm`) — 71 inbound connections
5. **SpamAssassin.pm** (`lib/Mail/SpamAssassin.pm`) — 70 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **Util.pm** (`lib/Mail/SpamAssassin/Util.pm`) — 46 outbound dependencies
2. **SpamAssassin.pm** (`lib/Mail/SpamAssassin.pm`) — 36 outbound dependencies
3. **spamc.c** (`spamc/spamc.c`) — 28 outbound dependencies
4. **mass-check** (`masses/mass-check`) — 26 outbound dependencies
5. **Apache2.pm** (`spamd-apache2/lib/Mail/SpamAssassin/Spamd/Apache2.pm`) — 24 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `set_default_commands` **(Many-Argument Workhorses)** (@ `lib/Mail/SpamAssassin/Conf.pm`) -> Impact: **14080.3** | LOC: 4896
  * *Intent:* # set to "1" by the test suite code, to record regression tests # $Mail::SpamAssassin::Conf::COLLECT_REGRESSION_TESTS = 1; # search for "sub new {" to...
- `taint_var` **(Many-Argument Workhorses)** (@ `lib/Mail/SpamAssassin/Util.pm`) -> Impact: **2400.1** | LOC: 1600
  * *Intent:* ###########################################################################
- `set_config` **(Many-Argument Workhorses)** (@ `lib/Mail/SpamAssassin/Plugin/TxRep.pm`) -> Impact: **1825.1** | LOC: 972
  * *Intent:* ###########################################################################
- `_opensocket` **(Many-Argument Workhorses)** (@ `spamc/libspamc.c`) -> Impact: **878.1** | LOC: 2243
- `parse_received_line` **(Many-Argument Workhorses)** (@ `lib/Mail/SpamAssassin/Message/Metadata/Received.pm`) -> Impact: **389.9** | LOC: 1112
  * *Intent:* # returns undef if the header just couldn't be parsed # returns 0 if the header was specifically skipped # returns a hash of information if the header...
- `set_config` **(Many-Argument Workhorses)** (@ `lib/Mail/SpamAssassin/Plugin/AWL.pm`) -> Impact: **339.1** | LOC: 343
- `set_config` **(Many-Argument Workhorses)** (@ `lib/Mail/SpamAssassin/Plugin/OLEVBMacro.pm`) -> Impact: **331.3** | LOC: 287
- `set_config` **(Many-Argument Workhorses)** (@ `lib/Mail/SpamAssassin/Plugin/DKIM.pm`) -> Impact: **327.0** | LOC: 351
  * *Intent:* ###########################################################################
- `set_config` **(Many-Argument Workhorses)** (@ `lib/Mail/SpamAssassin/Plugin/DCC.pm`) -> Impact: **283.4** | LOC: 296
- `set_config` **(Many-Argument Workhorses)** (@ `lib/Mail/SpamAssassin/Plugin/Redirectors.pm`) -> Impact: **271.9** | LOC: 382

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `lib/Mail/SpamAssassin` | 34 | 29849.0 | 43.65% | 51.17% |
| `lib/Mail/SpamAssassin/Plugin` | 56 | 27735.6 | 53.99% | 41.09% |
| `t` | 232 | 7412.18 | 16.14% | 8.35% |
| `masses` | 36 | 7169.98 | 52.07% | 4.99% |
| `lib/Mail/SpamAssassin/BayesStore` | 7 | 5320.68 | 40.17% | 39.06% |
| `spamd-apache2/t/certs` | 2 | 5012.22 | 0.0% | 0.0% |
| `t/data/etc` | 2 | 5001.0 | 0.0% | 0.0% |
| `spamc` | 17 | 4807.28 | 29.49% | 21.6% |
| `masses/rule-qa` | 14 | 1658.56 | 42.82% | 5.91% |
| `lib/Mail/SpamAssassin/Conf` | 3 | 1568.4 | 38.58% | 51.16% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `lib/Mail/SpamAssassin/Logger/Stderr.pm` -> **100.0%** Exposure
- `lib/Mail/SpamAssassin/Reporter.pm` -> **100.0%** Exposure
- `lib/Mail/SpamAssassin/Logger/Syslog.pm` -> **99.999%** Exposure
- `lib/Mail/SpamAssassin/PerMsgLearner.pm` -> **99.9977%** Exposure
- `lib/Mail/SpamAssassin/Locales.pm` -> **99.9905%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `contrib/mbox-to-check` -> **100.0%** Exposure
- `lib/Mail/SpamAssassin/AICache.pm` -> **100.0%** Exposure
- `lib/Mail/SpamAssassin/AsyncLoop.pm` -> **100.0%** Exposure
- `lib/Mail/SpamAssassin/Bayes/CombineChi.pm` -> **100.0%** Exposure
- `lib/Mail/SpamAssassin/HTML.pm` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `lib/Mail/SpamAssassin/BayesStore/DBM.pm` -> **27** Orphaned Functions | **0** Duplicates
- `lib/Mail/SpamAssassin/Plugin/PDFInfo.pm` -> **18** Orphaned Functions | **0** Duplicates
- `lib/Mail/SpamAssassin/Dns.pm` -> **17** Orphaned Functions | **0** Duplicates
- `lib/Mail/SpamAssassin/Plugin/HashBL.pm` -> **17** Orphaned Functions | **0** Duplicates
- `lib/Mail/SpamAssassin/Conf/Parser.pm` -> **14** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `73` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `2763` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `lib/Mail/SpamAssassin/Conf.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.404)
- **Top Global Matches:** file_cluster_15: 8.404, file_cluster_4: 8.745, file_cluster_11: 9.333
- **Magnitude:** 15338.56 | **LOC:** 5717 | **CtrlFlow:** 21.5% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **10**; blast radius 4.211; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.4%), Connectivity (formerly Api Exposure) (54.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `set_default_commands` **(Many-Argument Workhorses)** (Impact: 14080.3)
    * *Intent:* # set to "1" by the test suite code, to record regression tests # $Mail::SpamAssassin::Conf::COLLECT...
  * `clone` **(Many-Argument Workhorses)** (Impact: 55.9)
    * *Intent:* ###########################################################################
  * `is_rule_active` **(Many-Argument Workhorses)** (Impact: 23.8)
  * `set_ports_range` **(Type Conversions)** (Impact: 18.6)
    * *Intent:* ########################################################################### # treats a bitset argume...
  * `trim_rules` **(Compute Cores)** (Impact: 17.5)
    * *Intent:* # trim_rules ($regexp) # # Remove all rules that don't match the given regexp (or are sub-rules of #...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 8 instances
* *Amplified Cascading Flux:* 247 instances
* *Manual Memory Allocation (weighted view):* 18
* *State Mutation (weighted view):* 840
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 867`, Structural Keywords (return/def/void/export) `structural_boundaries: 583`, Calls & Signatures With Arguments `args: 101`, Function Declarations `func_start: 62`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 346`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 9`
* *Architecture:* Public / Exported Surface `api: 63`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 136`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.211
  * `Betweenness (structural):` 0.001421 | `Closeness (structural):` 0.178321
  * `Imports (Out-Degree: 5):` File::Spec, HTML::Parser, Mail::SpamAssassin::Conf::Parser, Mail::SpamAssassin::Constants, Mail::SpamAssassin::Logger, Mail::SpamAssassin::NetSet, Mail::SpamAssassin::Util, re...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `spamd-apache2/t/certs/server.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.444
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `t/data/etc/testhost.key` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.444
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Mail/SpamAssassin/Plugin/TxRep.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.886)
- **Top Global Matches:** file_cluster_6: 6.886, file_cluster_8: 11.505, file_cluster_4: 13.888
- **Magnitude:** 2957.28 | **LOC:** 2193 | **CtrlFlow:** 32.9% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.444; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (70.1%), Guard Balance (formerly Safety Score) (64.2%)
- **Documentation Coverage:** 85.7143% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `set_config` **(Many-Argument Workhorses)** (Impact: 1825.1)
    * *Intent:* ###########################################################################
  * `check_reputation` **(Many-Argument Workhorses)** (Impact: 175.2)
    * *Intent:* ###########################################################################
  * `check_senders_reputation` **(Many-Argument Workhorses)** (Impact: 161.1)
    * *Intent:* ###########################################################################
  * `_fn_envelope` **(Many-Argument Workhorses)** (Impact: 42.3)
    * *Intent:* ###########################################################################
  * `open_storages` **(Compute Cores)** (Impact: 38.0)
    * *Intent:* # connecting the primary and the secondary storage; needed only on the first run # (this can't be in...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 11 instances
* *Amplified Cascading Flux:* 152 instances
* *Manual Memory Allocation (weighted view):* 21
* *State Mutation (weighted view):* 475
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 402`, Structural Keywords (return/def/void/export) `structural_boundaries: 282`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 171`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 13`, Unreferenced Definitions `unreferenced_by_name: 7`
* *Architecture:* Public / Exported Surface `api: 27`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 36`, Resource Cleanup (close/free/dispose) `cleanup: 11`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.444
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` Mail::SpamAssassin::Logger, Mail::SpamAssassin::Plugin, Mail::SpamAssassin::Plugin::Bayes, Mail::SpamAssassin::Util, NetAddr::IP, message, more, re...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `spamc/libspamc.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.992)
- **Top Global Matches:** file_cluster_8: 8.992, file_cluster_6: 9.295, file_cluster_4: 17.367
- **Magnitude:** 2954.04 | **LOC:** 2465 | **CtrlFlow:** 21.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **24**; blast radius 0.491; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_opensocket` **(Many-Argument Workhorses)** (Impact: 878.1)
  * `message_filter` **(Many-Argument Workhorses)** (Impact: 177.5)
  * `message_tell` **(Many-Argument Workhorses)** (Impact: 133.8)
  * `transport_setup` **(Many-Argument Workhorses)** (Impact: 102.6)
    * *Intent:* * transport_setup() * * Given a "transport" object that says how we're to connect to the * spam daem...
  * `_opensocket` **(Many-Argument Workhorses)** (Impact: 79.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Cascading Flux:* 331 instances
* *Manual Memory Allocation (weighted view):* 3
* *State Mutation (weighted view):* 1030
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 352`, Structural Keywords (return/def/void/export) `structural_boundaries: 205`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 39`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 368`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 7`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* File & Network I/O `io: 9`, Public / Exported Surface `api: 18`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 33`, Immutability (const/readonly/final) `immutability_locks: 18`, Resource Cleanup (close/free/dispose) `cleanup: 19`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.491
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001471
  * `Imports (Out-Degree: 4):` inet.h, assert.h, config.h, errno.h, io.h, libspamc.h, in.h, tcp.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/Mail/SpamAssassin/Util.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 12.405)
- **Top Global Matches:** file_cluster_3: 12.405, file_cluster_8: 13.202, file_cluster_6: 25.555
- **Magnitude:** 2800.34 | **LOC:** 2832 | **CtrlFlow:** 28.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **74** in-repo importer(s); it depends on **46**; blast radius 37.363; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (56.4%), Guard Balance (formerly Safety Score) (54.6%), Complexity Load (formerly Cognitive Load) (31.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `taint_var` **(Many-Argument Workhorses)** (Impact: 2400.1)
    * *Intent:* ###########################################################################
  * `_parse_header_addresses` **(Compute Cores)** (Impact: 55.0)
    * *Intent:* # # v0.1, improved internal parser, no support for comments in strange # places or nested comments, ...
  * `_parse_header_addresses_xs` **(Compute Cores)** (Impact: 30.6)
  * `clean_path_in_taint_mode` **(I/O & Config Routines)** (Impact: 21.6)
  * `untaint_var` **(I/O & Config Routines)** (Impact: 21.4)
    * *Intent:* # This sub takes a scalar or a reference to an array, hash, scalar or another # reference and recurs...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 49 instances
* *State Mutation (weighted view):* 149
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 598`, Structural Keywords (return/def/void/export) `structural_boundaries: 145`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 64`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 9`, State Mutation `state_mutation: 51`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 10`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 12`, Async & Concurrency `concurrency: 1`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Documentation Blocks `doc: 18`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 37.363
  * `Betweenness (structural):` 0.001141 | `Closeness (structural):` 0.214771
  * `Imports (Out-Degree: 2):` Config, Email::Address::XS, Encode, Errno, Exporter, Fcntl, File::Basename, File::Spec...
  * `Imported By (In-Degree: 74):` (Excluded from Brief to save tokens)

### `lib/Mail/SpamAssassin/PerMsgStatus.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.11)
- **Top Global Matches:** file_cluster_6: 7.11, file_cluster_4: 8.15, file_cluster_15: 15.524
- **Magnitude:** 2300.8 | **LOC:** 3742 | **CtrlFlow:** 27.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **17**; blast radius 4.445; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (80.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.5%)
- **Documentation Coverage:** 45.8904% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_get` **(Many-Argument Workhorses)** (Impact: 148.4)
    * *Intent:* # only uses two arguments, ignores $defval
  * `add_uri_detail_list` **(Many-Argument Workhorses)** (Impact: 73.7)
  * `get_all_hdrs_in_rcvd_index_range` **(Many-Argument Workhorses)** (Impact: 73.6)
    * *Intent:* ########################################################################### # helper for get(ALL-*)....
  * `got_hit` **(Many-Argument Workhorses)** (Impact: 64.3)
  * `_process_text_uri_list` **(Compute Cores)** (Impact: 60.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 299 instances
* *Manual Memory Allocation (weighted view):* 24
* *State Mutation (weighted view):* 933
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 585`, Structural Keywords (return/def/void/export) `structural_boundaries: 681`, Calls & Signatures With Arguments `args: 116`, Function Declarations `func_start: 80`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 335`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 8`, FIXME / HACK Markers `fragile_debt: 32`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 65`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 42`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.445
  * `Betweenness (structural):` 0.001475 | `Closeness (structural):` 0.175211
  * `Imports (Out-Degree: 6):` Encode, Errno, Mail::SpamAssassin::AsyncLoop, Mail::SpamAssassin::Conf, Mail::SpamAssassin::Constants, Mail::SpamAssassin::Logger, Mail::SpamAssassin::Timeout, Mail::SpamAssassin::Util...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `masses/mass-check` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.626)
- **Top Global Matches:** file_cluster_6: 7.626, file_cluster_8: 11.423, file_cluster_4: 14.622
- **Magnitude:** 1945.6 | **LOC:** 2679 | **CtrlFlow:** 30.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **26**; blast radius 0.444; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (80.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `generate_messages` **(Many-Argument Workhorses)** (Impact: 175.0)
    * *Intent:* # Input: # - Number of messages to generate (scalar) # - Hash of Arrays of outstanding requests (ref...
  * `wanted` **(Many-Argument Workhorses)** (Impact: 149.2)
  * `client_mode` **(I/O & Config Routines)** (Impact: 128.8)
    * *Intent:* # this is the function that implements client mode. generally, in a loop: # make a request of the se...
  * `usage` **(Compute Cores)** (Impact: 54.2)
  * `http_make_request` **(Many-Argument Workhorses)** (Impact: 44.9)
    * *Intent:* # the client needs to make a request to the server on a given socket.
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 21 instances
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 274 instances
* *Async & Concurrency (weighted view):* 24
* *Manual Memory Allocation (weighted view):* 5
* *State Mutation (weighted view):* 875
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 448`, Structural Keywords (return/def/void/export) `structural_boundaries: 416`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 38`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 15`, State Mutation `state_mutation: 327`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 69`, Public / Exported Surface `api: 39`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 32`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Resource Cleanup (close/free/dispose) `cleanup: 61`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.444
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` Config, Fcntl, File::Copy, File::Spec, FindBin, Getopt::Long, IO::Select, IO::Socket...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `masses/garescorer.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 5.463)
- **Top Global Matches:** file_cluster_8: 5.463, file_cluster_6: 13.275, file_cluster_4: 22.047
- **Magnitude:** 1574.16 | **LOC:** 1314 | **CtrlFlow:** 25.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **6**; blast radius 0.444; role: Isolated/Orphan
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (92.3%), Guard Balance (formerly Safety Score) (83.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `adapt` **(Many-Argument Workhorses)** (Impact: 237.4)
  * `myMutation` **(Many-Argument Workhorses)** (Impact: 174.7)
  * `Crossover` **(Many-Argument Workhorses)** (Impact: 110.9)
    * *Intent:* /***************************************************************************** * Crossover implement...
  * `main` **(Many-Argument Workhorses)** (Impact: 47.1)
  * `showSummary` **(Compute Cores)** (Impact: 40.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 266 instances
* *State Mutation (weighted view):* 819
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 226`, Structural Keywords (return/def/void/export) `structural_boundaries: 63`, Calls & Signatures With Arguments `args: 42`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 8`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 287`, Commented-Out Code `dead_code: 2`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 34`, Imports & Includes `import: 6`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 8`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.444
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` math.h, pgapack.h, time.h, scores.h, tests.h, unistd.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Mail/SpamAssassin/Message/Metadata/Received.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.608)
- **Top Global Matches:** file_cluster_3: 6.608, file_cluster_8: 20.469, file_cluster_6: 33.345
- **Magnitude:** 1551.74 | **LOC:** 1466 | **CtrlFlow:** 33.7% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **7**; blast radius 0.586; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (99.9%), Guard Balance (formerly Safety Score) (93.8%), Complexity Load (formerly Cognitive Load) (87.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_received_line` **(Many-Argument Workhorses)** (Impact: 389.9)
    * *Intent:* # returns undef if the header just couldn't be parsed # returns 0 if the header was specifically ski...
  * `parse_received_headers` **(Many-Argument Workhorses)** (Impact: 114.2)
    * *Intent:* # ---------------------------------------------------------------------------
  * `found_pop_fetcher_sig` **(Compute Cores)** (Impact: 4.8)
    * *Intent:* # restart the parse if we find a fetchmail marker or similar. # spamcop does this, and it's a great ...
  * `make_relay_as_string` **(Parameter Forwarders)** (Impact: 4.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 332 instances
* *State Mutation (weighted view):* 1020
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 214`, Structural Keywords (return/def/void/export) `structural_boundaries: 176`, Calls & Signatures With Arguments `args: 5`, Function Declarations `func_start: 4`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 356`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 29`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.586
  * `Betweenness (structural):` 0.000707 | `Closeness (structural):` 0.100831
  * `Imports (Out-Degree: 3):` Mail::SpamAssassin::Constants, Mail::SpamAssassin::Dns, Mail::SpamAssassin::PerMsgStatus, longer, re, strict, warnings
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/Mail/SpamAssassin/Plugin/NeuralNetwork.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.186)
- **Top Global Matches:** file_cluster_8: 6.186, file_cluster_6: 12.932, file_cluster_4: 21.529
- **Magnitude:** 1494.6 | **LOC:** 1586 | **CtrlFlow:** 31.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 0.444; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_text_to_features` **(Many-Argument Workhorses)** (Impact: 262.8)
    * *Intent:* # Converts a list of raw text strings into a list of # numerical feature vectors (dense arrays), sui...
  * `set_config` **(Many-Argument Workhorses)** (Impact: 171.7)
  * `learn_message` **(Many-Argument Workhorses)** (Impact: 144.1)
  * `_retrain_from_vocabulary` **(Many-Argument Workhorses)** (Impact: 68.6)
    * *Intent:* # Create a baseline model from vocabulary statistics when vocab size has changed.
  * `_check_neuralnetwork` **(Many-Argument Workhorses)** (Impact: 52.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Cascading Flux:* 144 instances
* *Manual Memory Allocation (weighted view):* 18
* *State Mutation (weighted view):* 452
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 253`, Structural Keywords (return/def/void/export) `structural_boundaries: 409`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 164`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 12`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 31`, Documentation Blocks `doc: 2`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.444
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` AI::FANN, DBI, File::Spec, Mail::SpamAssassin, Mail::SpamAssassin::Plugin, Mail::SpamAssassin::Util, Storable, re...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Mail/SpamAssassin/Conf/Parser.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.352)
- **Top Global Matches:** file_cluster_4: 6.352, file_cluster_6: 9.281, file_cluster_12: 12.669
- **Magnitude:** 1418.46 | **LOC:** 1704 | **CtrlFlow:** 29.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **13**; blast radius 2.163; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (83.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Many-Argument Workhorses)** (Impact: 176.8)
    * *Intent:* ###########################################################################
  * `add_test` **(Many-Argument Workhorses)** (Impact: 81.4)
    * *Intent:* ###########################################################################
  * `finish_parsing` **(Many-Argument Workhorses)** (Impact: 72.1)
    * *Intent:* ###########################################################################
  * `handle_conditional` **(Many-Argument Workhorses)** (Impact: 61.6)
  * `compile_meta_rules` **(Compute Cores)** (Impact: 47.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 169 instances
* *State Mutation (weighted view):* 520
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 315`, Structural Keywords (return/def/void/export) `structural_boundaries: 338`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 49`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 182`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 13`, Unreferenced Definitions `unreferenced_by_name: 14`
* *Architecture:* Public / Exported Surface `api: 50`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.163
  * `Betweenness (structural):` 5.2e-05 | `Closeness (structural):` 0.131357
  * `Imports (Out-Degree: 5):` Mail::SpamAssassin::Conf, Mail::SpamAssassin::Constants, Mail::SpamAssassin::Logger, Mail::SpamAssassin::NetSet, Mail::SpamAssassin::Util, argument, compile_regexp, description...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lib/Mail/SpamAssassin/Plugin/DKIM.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.473)
- **Top Global Matches:** file_cluster_8: 6.473, file_cluster_6: 11.119, file_cluster_4: 19.627
- **Magnitude:** 1324.28 | **LOC:** 1448 | **CtrlFlow:** 32.5% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 0.444; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (65.9%), Guard Balance (formerly Safety Score) (63.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `set_config` **(Many-Argument Workhorses)** (Impact: 327.0)
    * *Intent:* ###########################################################################
  * `_check_valid_signature` **(Many-Argument Workhorses)** (Impact: 107.3)
  * `_wlcheck_list` **(Many-Argument Workhorses)** (Impact: 89.1)
  * `_check_dkim_signed_by` **(Many-Argument Workhorses)** (Impact: 82.7)
    * *Intent:* # ---------------------------------------------------------------------------
  * `_check_dkim_adsp` **(Many-Argument Workhorses)** (Impact: 71.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 101 instances
* *Manual Memory Allocation (weighted view):* 2
* *State Mutation (weighted view):* 322
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 302`, Structural Keywords (return/def/void/export) `structural_boundaries: 245`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 26`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 120`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 3`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.444
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` Mail::DKIM::AuthorDomainPolicy, Mail::DKIM::DkimPolicy, Mail::DKIM::Verifier, Mail::SpamAssassin::Logger, Mail::SpamAssassin::Plugin, Mail::SpamAssassin::Timeout, Mail::SpamAssassin::Util, author...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Mail/SpamAssassin.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.498)
- **Top Global Matches:** file_cluster_4: 5.498, file_cluster_15: 10.576, file_cluster_6: 10.647
- **Magnitude:** 1268.58 | **LOC:** 2563 | **CtrlFlow:** 25.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **70** in-repo importer(s); it depends on **36**; blast radius 43.244; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (62.0%), Connectivity (formerly Api Exposure) (59.4%)
- **Documentation Coverage:** 50.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `init` **(Many-Argument Workhorses)** (Impact: 100.9)
    * *Intent:* ########################################################################### # non-public methods.
  * `remove_spamassassin_markup` **(Many-Argument Workhorses)** (Impact: 62.2)
  * `create_default_prefs` **(Many-Argument Workhorses)** (Impact: 36.6)
  * `compile_now` **(Many-Argument Workhorses)** (Impact: 34.2)
  * `new` **(Compute Cores)** (Impact: 34.1)
    * *Intent:* # undocumented ctor settings: #
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 10 instances
* *Amplified Cascading Flux:* 134 instances
* *Manual Memory Allocation (weighted view):* 2
* *State Mutation (weighted view):* 424
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 356`, Structural Keywords (return/def/void/export) `structural_boundaries: 399`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 61`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 156`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 10`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 59`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 33`, Resource Cleanup (close/free/dispose) `cleanup: 23`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 43.244
  * `Betweenness (structural):` 0.020726 | `Closeness (structural):` 0.268076
  * `Imports (Out-Degree: 18):` Config, Cwd, Errno, File::Basename, File::Find, File::Path, File::Spec, Mail::SpamAssassin::Bayes...
  * `Imported By (In-Degree: 70):` (Excluded from Brief to save tokens)

### `lib/Mail/SpamAssassin/BayesStore/DBM.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.116)
- **Top Global Matches:** file_cluster_4: 6.116, file_cluster_6: 8.295, file_cluster_15: 12.693
- **Magnitude:** 1262.88 | **LOC:** 1979 | **CtrlFlow:** 23.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **19**; blast radius 0.632; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (88.4%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `restore_database` **(Many-Argument Workhorses)** (Impact: 100.7)
  * `token_expiration` **(Many-Argument Workhorses)** (Impact: 60.4)
    * *Intent:* ###########################################################################
  * `_sync_journal_trapped` **(Many-Argument Workhorses)** (Impact: 59.6)
  * `_upgrade_db` **(Compute Cores)** (Impact: 59.1)
    * *Intent:* # Check to see if we need to upgrade the DB, and do so if necessary
  * `tie_db_writable` **(Compute Cores)** (Impact: 36.9)
    * *Intent:* # tie() to the databases, read-write and locked. Any callers of # this should ensure they call untie...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Cascading Flux:* 131 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 457
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 260`, Structural Keywords (return/def/void/export) `structural_boundaries: 465`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 54`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 195`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 8`, Unreferenced Definitions `unreferenced_by_name: 27`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 46`, Imports & Includes `import: 21`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Resource Cleanup (close/free/dispose) `cleanup: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.632
  * `Betweenness (structural):` 6.9e-05 | `Closeness (structural):` 0.001471
  * `Imports (Out-Degree: 4):` DB_File, Digest::SHA, Errno, Fcntl, File::Basename, File::Copy, File::Path, File::Spec...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/Mail/SpamAssassin/Plugin/HashBL.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.809)
- **Top Global Matches:** file_cluster_6: 7.809, file_cluster_8: 10.611, file_cluster_4: 15.141
- **Magnitude:** 1232.46 | **LOC:** 1163 | **CtrlFlow:** 38.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 0.444; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (89.6%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (66.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `set_config` **(Many-Argument Workhorses)** (Impact: 166.2)
  * `check_hashbl_bodyre` **(Many-Argument Workhorses)** (Impact: 127.8)
  * `check_hashbl_emails` **(Many-Argument Workhorses)** (Impact: 121.4)
  * `_check_hashbl_tag` **(Many-Argument Workhorses)** (Impact: 109.1)
  * `check_hashbl_attachments` **(Many-Argument Workhorses)** (Impact: 91.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 84 instances
* *State Mutation (weighted view):* 254
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 295`, Structural Keywords (return/def/void/export) `structural_boundaries: 254`, Calls & Signatures With Arguments `args: 21`, Function Declarations `func_start: 32`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 86`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 17`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 1`, Test Assertions `test: 28`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.444
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 3):` Digest::MD5, Digest::SHA, Mail::SpamAssassin::Constants, Mail::SpamAssassin::Plugin, Mail::SpamAssassin::Util, consecutive, dot, emails...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Mail/SpamAssassin/Plugin/DCC.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.398)
- **Top Global Matches:** file_cluster_8: 6.398, file_cluster_6: 11.833, file_cluster_4: 20.436
- **Magnitude:** 1189.22 | **LOC:** 1326 | **CtrlFlow:** 27.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 0.444; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (67.7%), Complexity Load (formerly Cognitive Load) (67.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `set_config` **(Many-Argument Workhorses)** (Impact: 283.4)
  * `ask_dcc` **(Many-Argument Workhorses)** (Impact: 109.7)
  * `check_dcc_reputation_range` **(Many-Argument Workhorses)** (Impact: 52.7)
  * `_check_async` **(Many-Argument Workhorses)** (Impact: 47.6)
  * `dccsight_learn` **(Many-Argument Workhorses)** (Impact: 38.1)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 9 instances
* *Amplified Cascading Flux:* 121 instances
* *Manual Memory Allocation (weighted view):* 15
* *State Mutation (weighted view):* 371
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 233`, Structural Keywords (return/def/void/export) `structural_boundaries: 295`, Calls & Signatures With Arguments `args: 28`, Function Declarations `func_start: 22`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 129`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 21`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 11`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.444
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 4):` Errno, IO::Select, IO::Socket, IO::Socket::INET, IO::Socket::INET6, IO::Socket::IP, Mail::SpamAssassin::Logger, Mail::SpamAssassin::Plugin...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Mail/SpamAssassin/HTML.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.419)
- **Top Global Matches:** file_cluster_6: 7.419, file_cluster_8: 10.589, file_cluster_4: 14.954
- **Magnitude:** 1163.96 | **LOC:** 1193 | **CtrlFlow:** 35.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **9**; blast radius 1.093; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (80.3%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `text_style` **(Many-Argument Workhorses)** (Impact: 97.1)
  * `html_tests` **(Many-Argument Workhorses)** (Impact: 86.6)
  * `html_uri` **(Many-Argument Workhorses)** (Impact: 62.1)
  * `html_tag` **(Many-Argument Workhorses)** (Impact: 46.7)
  * `target_uri` **(Many-Argument Workhorses)** (Impact: 38.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 149 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 478
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 257`, Structural Keywords (return/def/void/export) `structural_boundaries: 201`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 180`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 26`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 8`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.093
  * `Betweenness (structural):` 0.000737 | `Closeness (structural):` 0.101779
  * `Imports (Out-Degree: 4):` HTML::Parser, Mail::SpamAssassin::Constants, Mail::SpamAssassin::HTML::Color, Mail::SpamAssassin::Logger, Mail::SpamAssassin::Util, constant, re, strict...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `lib/Mail/SpamAssassin/Plugin/Check.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.036)
- **Top Global Matches:** file_cluster_6: 6.036, file_cluster_4: 8.047, file_cluster_15: 15.763
- **Magnitude:** 1162.54 | **LOC:** 1444 | **CtrlFlow:** 22.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 0.444; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (84.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_main` **(Many-Argument Workhorses)** (Impact: 159.9)
    * *Intent:* ###########################################################################
  * `run_eval_tests` **(Many-Argument Workhorses)** (Impact: 123.8)
  * `do_head_tests` **(Many-Argument Workhorses)** (Impact: 99.1)
    * *Intent:* ###########################################################################
  * `do_meta_tests` **(Many-Argument Workhorses)** (Impact: 56.8)
    * *Intent:* ###########################################################################
  * `run_generic_tests` **(Many-Argument Workhorses)** (Impact: 44.7)
    * *Intent:* ###########################################################################
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Race Conditions:* 2 instances
* *Amplified Cascading Flux:* 101 instances
* *Async & Concurrency (weighted view):* 12
* *Manual Memory Allocation (weighted view):* 5
* *State Mutation (weighted view):* 337
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 206`, Structural Keywords (return/def/void/export) `structural_boundaries: 302`, Calls & Signatures With Arguments `args: 47`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 135`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 36`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 12`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.444
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` Mail::SpamAssassin::Constants, Mail::SpamAssassin::Logger, Mail::SpamAssassin::Plugin, Mail::SpamAssassin::Timeout, Mail::SpamAssassin::Util, Time::HiRes, eval, hit...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Mail/SpamAssassin/BayesStore/SQL.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.734)
- **Top Global Matches:** file_cluster_4: 5.734, file_cluster_15: 9.468, file_cluster_16: 10.657
- **Magnitude:** 1132.86 | **LOC:** 2370 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **10**; blast radius 0.821; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (61.6%), Complexity Load (formerly Cognitive Load) (32.1%)
- **Documentation Coverage:** 2.5974% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `restore_database` **(Many-Argument Workhorses)** (Impact: 104.2)
  * `_put_tokens` **(Many-Argument Workhorses)** (Impact: 92.4)
  * `_put_token` **(Many-Argument Workhorses)** (Impact: 82.6)
  * `token_expiration` **(Many-Argument Workhorses)** (Impact: 35.1)
  * `tok_get_all` **(Compute Cores)** (Impact: 29.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 6 instances
* *Amplified Cascading Flux:* 129 instances
* *Manual Memory Allocation (weighted view):* 29
* *State Mutation (weighted view):* 395
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 270`, Structural Keywords (return/def/void/export) `structural_boundaries: 519`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 43`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 137`, Commented-Out Code `dead_code: 1`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 35`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 43`, Resource Cleanup (close/free/dispose) `cleanup: 19`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.821
  * `Betweenness (structural):` 4e-06 | `Closeness (structural):` 0.002941
  * `Imports (Out-Degree: 2):` DBI, Digest::SHA, Errno, Mail::SpamAssassin::BayesStore, Mail::SpamAssassin::Logger, constant, delta, re...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `lib/Mail/SpamAssassin/Message.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.317)
- **Top Global Matches:** file_cluster_6: 7.317, file_cluster_4: 7.431, file_cluster_15: 14.399
- **Magnitude:** 1013.56 | **LOC:** 1504 | **CtrlFlow:** 30.6% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **10**; blast radius 2.789; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (87.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.2%)
- **Documentation Coverage:** 40.9836% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `new` **(Many-Argument Workhorses)** (Impact: 144.9)
  * `_parse_multipart` **(Many-Argument Workhorses)** (Impact: 109.9)
  * `get_body_text_array_common` **(Compute Cores)** (Impact: 55.3)
    * *Intent:* # common code for get_rendered_body_text_array, # get_visible_rendered_body_text_array, get_invisibl...
  * `get_decoded_body_text_array` **(Compute Cores)** (Impact: 29.7)
    * *Intent:* # ---------------------------------------------------------------------------
  * `_parse_normal` **(Many-Argument Workhorses)** (Impact: 25.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 6 instances
* *Amplified Cascading Flux:* 141 instances
* *Manual Memory Allocation (weighted view):* 3
* *State Mutation (weighted view):* 454
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 223`, Structural Keywords (return/def/void/export) `structural_boundaries: 218`, Calls & Signatures With Arguments `args: 29`, Function Declarations `func_start: 31`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 172`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 26`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 29`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 23`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.789
  * `Betweenness (structural):` 0.004681 | `Closeness (structural):` 0.172694
  * `Imports (Out-Degree: 6):` Digest::SHA, Mail::SpamAssassin, Mail::SpamAssassin::Constants, Mail::SpamAssassin::Logger, Mail::SpamAssassin::Message::Metadata, Mail::SpamAssassin::Message::Node, Scalar::Util, re...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `lib/Mail/SpamAssassin/ArchiveIterator.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 6.302)
- **Top Global Matches:** file_cluster_8: 6.302, file_cluster_6: 14.749, file_cluster_3: 22.772
- **Magnitude:** 977.48 | **LOC:** 1297 | **CtrlFlow:** 34.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **11**; blast radius 1.512; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (63.3%), Complexity Load (formerly Cognitive Load) (62.7%)
- **Documentation Coverage:** 74.0741% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_scan_mbx` **(Many-Argument Workhorses)** (Impact: 123.0)
  * `_scan_mailbox` **(Many-Argument Workhorses)** (Impact: 111.4)
  * `_mail_open` **(Many-Argument Workhorses)** (Impact: 63.9)
  * `_scan_targets` **(Many-Argument Workhorses)** (Impact: 63.1)
    * *Intent:* ############################################################################ ## FUNCTIONS BELOW THIS...
  * `_scan_directory` **(Many-Argument Workhorses)** (Impact: 55.2)
    * *Intent:* ############################################################################
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 5 instances
* *Amplified Cascading Flux:* 87 instances
* *Manual Memory Allocation (weighted view):* 2
* *State Mutation (weighted view):* 266
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 268`, Structural Keywords (return/def/void/export) `structural_boundaries: 245`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 24`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 92`, FIXME / HACK Markers `fragile_debt: 10`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 4`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 5`, Resource Cleanup (close/free/dispose) `cleanup: 29`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.512
  * `Betweenness (structural):` 4.4e-05 | `Closeness (structural):` 0.005882
  * `Imports (Out-Degree: 4):` Errno, IO::Zlib, Mail::SpamAssassin::AICache, Mail::SpamAssassin::Constants, Mail::SpamAssassin::Logger, Mail::SpamAssassin::Util, access, constant...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `lib/Mail/SpamAssassin/Plugin/Bayes.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.527)
- **Top Global Matches:** file_cluster_4: 6.527, file_cluster_6: 8.501, file_cluster_9: 12.985
- **Magnitude:** 932.86 | **LOC:** 1853 | **CtrlFlow:** 24.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **14**; blast radius 0.538; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.6%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (59.5%), Connectivity (formerly Api Exposure) (52.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `scan` **(Many-Argument Workhorses)** (Impact: 98.3)
    * *Intent:* ###########################################################################
  * `tokenize` **(Many-Argument Workhorses)** (Impact: 54.2)
    * *Intent:* ########################################################################### # The calling functions ...
  * `_learn_trapped` **(Many-Argument Workhorses)** (Impact: 50.9)
    * *Intent:* # this function is trapped by the wrapper above
  * `_compute_declassification_distance` **(Many-Argument Workhorses)** (Impact: 38.5)
    * *Intent:* ########################################################################### # If a token is neither ...
  * `_forget_trapped` **(Many-Argument Workhorses)** (Impact: 34.4)
    * *Intent:* # this function is trapped by the wrapper above
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 64 instances
* *Manual Memory Allocation (weighted view):* 1
* *State Mutation (weighted view):* 237
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 250`, Structural Keywords (return/def/void/export) `structural_boundaries: 365`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 109`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 6`
* *Architecture:* Public / Exported Surface `api: 25`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Documentation Blocks `doc: 1`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.538
  * `Betweenness (structural):` 1.3e-05 | `Closeness (structural):` 0.001471
  * `Imports (Out-Degree: 5):` Digest::SHA, Mail::SpamAssassin::Bayes::CombineChi, Mail::SpamAssassin::Logger, Mail::SpamAssassin::PerMsgStatus, Mail::SpamAssassin::Plugin, Mail::SpamAssassin::Util, bayes, constant...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `lib/Mail/SpamAssassin/Plugin/OLEVBMacro.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.467)
- **Top Global Matches:** file_cluster_4: 6.467, file_cluster_6: 8.464, file_cluster_15: 12.827
- **Magnitude:** 932.64 | **LOC:** 1089 | **CtrlFlow:** 28.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.444; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (63.3%), Guard Balance (formerly Safety Score) (60.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `set_config` **(Many-Argument Workhorses)** (Impact: 331.3)
  * `_check_zip` **(Many-Argument Workhorses)** (Impact: 102.3)
  * `_check_macrotype_doc` **(Many-Argument Workhorses)** (Impact: 63.1)
  * `_check_attachments` **(Compute Cores)** (Impact: 40.7)
  * `_check_markers` **(Compute Cores)** (Impact: 18.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 60 instances
* *State Mutation (weighted view):* 184
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 200`, Structural Keywords (return/def/void/export) `structural_boundaries: 247`, Calls & Signatures With Arguments `args: 38`, Function Declarations `func_start: 35`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 64`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 13`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.444
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` Archive::Zip, IO::String, Mail::SpamAssassin::Plugin, Mail::SpamAssassin::Util, constant, re, strict, vars...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `lib/Mail/SpamAssassin/BayesStore/Redis.pm` (PERL | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.361)
- **Top Global Matches:** file_cluster_6: 7.361, file_cluster_4: 8.198, file_cluster_15: 15.153
- **Magnitude:** 932.4 | **LOC:** 1838 | **CtrlFlow:** 25.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **14**; blast radius 0.569; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.1%), Connectivity (formerly Api Exposure) (54.7%)
- **Documentation Coverage:** 4.9383% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `restore_database` **(Many-Argument Workhorses)** (Impact: 97.8)
  * `dump_db_toks` **(Many-Argument Workhorses)** (Impact: 62.4)
  * `multi_tok_count_change` **(Many-Argument Workhorses)** (Impact: 53.9)
  * `new` **(Compute Cores)** (Impact: 52.5)
  * `backup_database` **(Compute Cores)** (Impact: 42.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 15 instances
* *Amplified Cascading Flux:* 91 instances
* *Manual Memory Allocation (weighted view):* 5
* *State Mutation (weighted view):* 293
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 277`, Structural Keywords (return/def/void/export) `structural_boundaries: 339`, Calls & Signatures With Arguments `args: 36`, Function Declarations `func_start: 44`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 111`, Commented-Out Code `dead_code: 1`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 36`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 44`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.569
  * `Betweenness (structural):` 1.1e-05 | `Closeness (structural):` 0.001471
  * `Imports (Out-Degree: 5):` Digest::SHA, Errno, Mail::SpamAssassin::BayesStore, Mail::SpamAssassin::Logger, Mail::SpamAssassin::Timeout, Mail::SpamAssassin::Util, Mail::SpamAssassin::Util::TinyRedis, constant...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `sql/bayes_pg.sql` (POSTGRESQL) | Magnitude: 24.4 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 74), Defensive Checks (assert/try/guards) (safety: 27), Calls & Signatures With Arguments (args: 16), Variable Declarations (core_var_decl: 14)
- `lib/Mail/SpamAssassin/Conf/SQL.pm` (PERL) | Magnitude: 78.78 | Delta: **0.067** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 84), Structural Keywords (return/def/void/export) (structural_boundaries: 53), Branches & Conditionals (branch: 17), Regex & String Matching (regex_execution: 10)
- `t/bayesbdb.t` (PERL) | Magnitude: 67.1 | Delta: **0.091** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 44), Test Assertions (test: 42), Space Indentation (indent_spaces: 41), State Mutation (state_mutation: 26)
- `t/bayesdbm.t` (PERL) | Magnitude: 68.22 | Delta: **0.132** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Test Assertions (test: 48), Structural Keywords (return/def/void/export) (structural_boundaries: 43), Space Indentation (indent_spaces: 40), State Mutation (state_mutation: 27)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `t/util_wrap.t` (PERL) | Magnitude: 25.36 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 58), Regex & String Matching (regex_execution: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Variable Declarations (core_var_decl: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `t/spamd_allow_user_rules.t` (PERL) | Magnitude: 21.88 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Test Assertions (test: 4), Decorators, Annotations & Attributes (decorators: 4)
- `t/sha1.t` (PERL) | Magnitude: 20.0 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Defensive Checks (assert/try/guards) (safety: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Test Assertions (test: 16), Space Indentation (indent_spaces: 14)
- `t/header.t` (PERL) | Magnitude: 27.46 | Delta: **0.095** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 83), Decorators, Annotations & Attributes (decorators: 23), Regex & String Matching (regex_execution: 23), State Mutation (state_mutation: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `masses/rule-qa/corpus-nightly` (SHELL) | Magnitude: 50.0 | Delta: **0.035** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 45), Space Indentation (indent_spaces: 18), Tab Indentation (indent_tabs: 13), Branches & Conditionals (branch: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `masses/model-statistics` (PERL) | Magnitude: 34.52 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 14), State Mutation (state_mutation: 7), Branches & Conditionals (branch: 6)
- `masses/corpora/fuzzy-hash-maildir` (PERL) | Magnitude: 75.88 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 58), Structural Keywords (return/def/void/export) (structural_boundaries: 24), State Mutation (state_mutation: 21), Regex & String Matching (regex_execution: 18)
- `lib/Mail/SpamAssassin/MailingList.pm` (PERL) | Magnitude: 47.42 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 45), Space Indentation (indent_spaces: 34), Branches & Conditionals (branch: 22), Regex & String Matching (regex_execution: 15)
- `Makefile.PL` (PERL) | Magnitude: 366.4 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 482), Structural Keywords (return/def/void/export) (structural_boundaries: 159), Branches & Conditionals (branch: 90), State Mutation (state_mutation: 69)
- `textcat/lm_to_languages.pl` (PERL) | Magnitude: 11.94 | Delta: **0.128** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Error Exits (raise/throw/abort) (panics_and_aborts: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Regex & String Matching (regex_execution: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `t/check_implemented.t` (PERL) | Magnitude: 21.8 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 17), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Imports & Includes (import: 7), File & Network I/O (io: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `lib/Mail/SpamAssassin/Plugin/Reuse.pm` (PERL) | Magnitude: 161.78 | Delta: **0.101** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 167), Structural Keywords (return/def/void/export) (structural_boundaries: 80), Branches & Conditionals (branch: 41), State Mutation (state_mutation: 15)
- `lib/Mail/SpamAssassin/Message.pm` (PERL) | Magnitude: 1013.56 | Delta: **0.114** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 639), Branches & Conditionals (branch: 223), Structural Keywords (return/def/void/export) (structural_boundaries: 218), State Mutation (state_mutation: 172)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `lib/Mail/SpamAssassin/Plugin/URIEval.pm` (PERL) | Magnitude: 52.68 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 33), Branches & Conditionals (branch: 17), Calls & Signatures With Arguments (args: 5)
- `lib/Mail/SpamAssassin/Logger.pm` (PERL) | Magnitude: 214.44 | Delta: **0.116** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 175), Structural Keywords (return/def/void/export) (structural_boundaries: 93), Branches & Conditionals (branch: 73), State Mutation (state_mutation: 28)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `lib/Mail/SpamAssassin/Plugin/NeuralNetwork.pm` -> Churn: **100.0%** | Cog Load: 74.9021% | Debt: 13.6433%
- `lib/Mail/SpamAssassin/Plugin/DMARC.pm` -> Churn: **63.99%** | Cog Load: 79.2986% | Debt: 19.3921%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `lib/Mail/SpamAssassin/Plugin/TxRep.pm` -> **Giovanni Bechis** (100.0% isolated ownership) | Magnitude: 2957.28
- `lib/Mail/SpamAssassin/PerMsgStatus.pm` -> **Giovanni Bechis** (100.0% isolated ownership) | Magnitude: 2300.8
- `lib/Mail/SpamAssassin/Message/Metadata/Received.pm` -> **Giovanni Bechis** (100.0% isolated ownership) | Magnitude: 1551.74
- `lib/Mail/SpamAssassin/Plugin/NeuralNetwork.pm` -> **Giovanni Bechis** (100.0% isolated ownership) | Magnitude: 1494.6
- `lib/Mail/SpamAssassin/Plugin/DKIM.pm` -> **Kent Oyer** (100.0% isolated ownership) | Magnitude: 1324.28

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `lib/Mail/SpamAssassin.pm` -> **Severity: 2.071** (Bridge: 0.0207 * Flux: 99.946%)
- `t/SATest.pm` -> **Severity: 1.432** (Bridge: 0.0143 * Flux: 99.9998%)
- `lib/Mail/SpamAssassin/Message.pm` -> **Severity: 0.468** (Bridge: 0.0047 * Flux: 100.0%)
- `lib/Mail/SpamAssassin/PerMsgStatus.pm` -> **Severity: 0.147** (Bridge: 0.0015 * Flux: 99.9996%)
- `lib/Mail/SpamAssassin/Conf.pm` -> **Severity: 0.141** (Bridge: 0.0014 * Flux: 99.5661%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `t/SATest.pm` -> **Severity: 22.979** (Embedded: 0.3353 * Error Risk: 68.5347%)
- `lib/Mail/SpamAssassin.pm` -> **Severity: 16.629** (Embedded: 0.2681 * Error Risk: 62.0323%)
- `lib/Mail/SpamAssassin/Logger.pm` -> **Severity: 15.101** (Embedded: 0.244 * Error Risk: 61.8803%)
- `lib/Mail/SpamAssassin/Message.pm` -> **Severity: 12.473** (Embedded: 0.1727 * Error Risk: 72.2241%)
- `lib/Mail/SpamAssassin/PerMsgStatus.pm` -> **Severity: 11.823** (Embedded: 0.1752 * Error Risk: 67.477%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `lib/Mail/SpamAssassin/Logger/Stderr.pm` -> **Severity: 18448.7** (Blast Radius: 184.487 * Doc Risk: 100.0%)
- `t/SATest.pm` -> **Severity: 7600.0** (Blast Radius: 76.0 * Doc Risk: 100.0%)
- `lib/Mail/SpamAssassin/Logger.pm` -> **Severity: 4337.22** (Blast Radius: 216.861 * Doc Risk: 20.0%)
- `lib/Mail/SpamAssassin/Util.pm` -> **Severity: 3736.3** (Blast Radius: 37.363 * Doc Risk: 100.0%)
- `lib/Mail/SpamAssassin.pm` -> **Severity: 2162.2** (Blast Radius: 43.244 * Doc Risk: 50.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 2073 literal sites + 109 sites through wrappers = 2182
- **`memory_alloc`:** 787 literal sites + 1 sites through wrappers = 788
- **`panics_and_aborts`:** 1277 literal sites + 25 sites through wrappers = 1302

- `usg` (function, debug_prints, primitive): 43 call sites in 1 files -- `spamc/spamc.c`
- `status` (function, debug_prints, primitive): 24 call sites in 1 files -- `masses/mass-check`
- `tstprefs` (function, debug_prints, primitive): 12 call sites in 2 files -- `t/SATest.pm`
- `tstprefs` (function, panics_and_aborts, primitive): 12 call sites in 2 files -- `t/SATest.pm`
- `die` (function, debug_prints, primitive): 9 call sites in 5 files -- `backend/root/backup/backup_zone`
- `die` (function, panics_and_aborts, primitive): 9 call sites in 5 files -- `backend/root/backup/backup_zone`
- `runcmd` (function, debug_prints, primitive): 8 call sites in 1 files -- `masses/rule-qa/reports-from-logs`
- `sockwrite` (function, debug_prints, primitive): 5 call sites in 1 files -- `t/spamd_protocol_10.t`
- `dbgprint` (function, debug_prints, primitive): 2 call sites in 1 files -- `t/SATest.pm`
- `get_cmd_output` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `spamd-apache2/bin/apache-spamd.pl`
- `mbox_count` (function, debug_prints, primitive): 2 call sites in 1 files -- `masses/corpora/mk-corpus-link-farm`
- `print_version` (function, debug_prints, primitive): 2 call sites in 1 files -- `spamc/spamc.c`
*(+5 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 12446 call pairs -- scoped 13.8%, unique 0.0%, ambiguous 3.3%, external 82.9%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| perl | 11367 | 13.5% | 0.0% | 3.6% | 82.9% |
| c | 509 | 26.7% | 0.0% | 0.4% | 72.9% |
| shell | 383 | 8.4% | 0.0% | 0.0% | 91.6% |
| livecode | 123 | 0.0% | 0.0% | 0.0% | 100.0% |
| javascript | 53 | 7.5% | 0.0% | 0.0% | 92.5% |
| postgresql | 11 | 72.7% | 0.0% | 0.0% | 27.3% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 299 source files by call graph, 4 headers by include count, 378 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `t/SATest.pm` | 23 (+1 possible) | 31 | 17 |
| `lib/Mail/SpamAssassin/Logger.pm` | 22 (+66 possible) | 33 | 9 |
| `lib/Mail/SpamAssassin/GeoDB.pm` | 18 (+1 possible) | 28 | 7 |
| `lib/Mail/SpamAssassin/Util.pm` | 17 (+20 possible) | 45 | 19 |
| `lib/Mail/SpamAssassin/Conf.pm` | 9 (+69 possible) | 15 | 7 |

| Header | Files that include it |
|---|---|
| `spamc/utils.h` | 3 |
| `spamc/getopt.h` | 2 |
| `spamc/libspamc.h` | 2 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| openssl | 4 | 34 | 23 |
| zlib | 1 | 3 | 2 |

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
