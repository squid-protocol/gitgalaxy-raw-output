# ARCHITECTURAL_BRIEF: go
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/golang/go` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 12251 analyzed artifact(s), 1396756 LOC.
- **Load-bearing artifact:** `test/fixedbugs/bug148.go` -- 204 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `src/cmd/go/internal/load/pkg.go` -- pulls in 43 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `src/cmd/compile/internal/ssagen/ssa.go` at magnitude 5899.22 (structural weight, not risk).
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
| Total Artifacts | 15154 |
| Analyzed Artifacts (Scanned) | 12251 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 2903 |
| Total LOC | 1396756 |
| Volatility Index | 0.001 |
| % Scanned of codebase = | 80.8% |
| Dominant Lang | GO |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.8968 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | 0.0538 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 5.9% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.8813 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 606 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| GO | 9753 | 1281383 | 79.6% |
| PLAINTEXT | 1613 | 6 | 13.2% |
| ASSEMBLY | 565 | 88788 | 4.6% |
| C | 127 | 6138 | 1.0% |
| MARKDOWN | 76 | 0 | 0.6% |
| JSON | 29 | 3215 | 0.2% |
| YAML | 25 | 2314 | 0.2% |
| SHELL | 20 | 1198 | 0.2% |
| PERL | 9 | 1062 | 0.1% |
| HTML | 7 | 9328 | 0.1% |
| JAVASCRIPT | 5 | 581 | 0.0% |
| BATCH | 5 | 120 | 0.0% |
| M4 | 4 | 26 | 0.0% |
| MAKEFILE | 3 | 16 | 0.0% |
| PYTHON | 2 | 425 | 0.0% |
| FORTRAN | 2 | 8 | 0.0% |
| OBJECTIVE-C | 2 | 15 | 0.0% |
| CPP | 1 | 7 | 0.0% |
| CSV | 1 | 2119 | 0.0% |
| DOCKERFILE | 1 | 6 | 0.0% |
| CSS | 1 | 1 | 0.0% |

## 4.1 SOURCE ENCODINGS
> 3 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 12246 |
| latin-1 | latin-1-fallback | 2 |
| unknown | unknown | 2 |
| cp1252 | cp1252-fallback | 1 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 32%, State Mutators Files 12%, Large Core Modules (3) 11%, Large Core Modules 6%, Type Conversions Files 6%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 10562 | 86.2% |
| Unknown | 2 | 0.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 1685 | 13.8% |
| Static: Minified & Vendor Opaque Mass | 2 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 2903*

**Composition by Extension & Reason:**
- `.go`: 869x Excluded (ignored directory: vendor), 112x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 104x Excluded (ignored directory: obj)
- `.crt`: 405x Excluded (Binary Format Detected), 2x Unsupported Format (.crt)
- `no_extension`: 167x Unsupported Format (.undeterminable), 44x Excluded (ignored directory: vendor), 37x Excluded (Binary Format Detected)
- `.s`: 53x Excluded (ignored directory: vendor), 3x Excluded (ignored directory: obj), 3x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)
- `.png`: 56x Excluded (Explicitly Denied Extension: '.png')
- `.input`: 51x Unsupported Format (.input)
- `.test`: 42x Unsupported Format (.test)
- `.tar`: 38x Excluded (Explicitly Denied Extension: '.tar')
- `.sng`: 34x Unsupported Format (.sng), 1x Excluded (Saturation: Line 9 exceeds 500 chars)
- `.zip`: 34x Excluded (Explicitly Denied Extension: '.zip')
- `.jpeg`: 30x Excluded (Explicitly Denied Extension: '.jpeg')
- `.out`: 30x Excluded: Neighborhood Micro-Mass Limit Exceeded
- `.pem`: 29x Unsupported Format (.pem)
- `.rules`: 24x Unsupported Format (.rules), 1x Excluded (Machine-Generated Source Code Signature: 3114 LOC)
- `.base64`: 12x Excluded (ignored directory: debug), 5x Unsupported Format (.base64), 5x Excluded (Saturation: Line 1 exceeds 500 chars)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 15.3 | 4.6 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 100.0 | 35.3 | 50.7 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 26.9 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 10.7 | 0.0 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 6.4 | 0.6 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 4.2 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 32.0 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.7 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 5.2 | 0.0 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 2.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 60.8 | 87.8 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 0.1 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 62937 | 4658 | 10 | `src/reflect/all_test.go` |
| cleanup | 8946 | 1691 | 1 | `src/net/http/transport_test.go` |
| guards | 67005 | 5846 | 15 | `src/cmd/cgo/internal/test/callback.go` |
| danger | 35698 | 3938 | 6 | `test/return.go` |
| concurrency | 8634 | 1069 | 0 | `src/net/http/transport_test.go` |
| connectivity | 82202 | 5481 | 12 | `src/syscall/types_windows.go` |
| io | 5838 | 996 | 0 | `doc/go_spec.html` |
| crypto | 2 | 2 | 0 | `lib/hg/goreposum.py` |
| ipc | 5515 | 922 | 0 | `src/internal/syscall/windows/zsyscall_windows.go` |
| time | 2084 | 351 | 0 | `src/time/example_test.go` |
| serialization | 185 | 82 | 0 | `src/encoding/json/v2_diff_test.go` |
| regex | 883 | 183 | 0 | `src/regexp/example_test.go` |
| events | 527 | 165 | 0 | `src/runtime/sys_linux_arm64.s` |
| tests | 44185 | 1488 | 3 | `src/net/http/serve_test.go` |
| docs | 28382 | 3780 | 6 | `src/runtime/proc.go` |
| debt | 11996 | 2577 | 2 | `test/return.go` |
| mutation | 235468 | 6958 | 44 | `src/cmd/compile/internal/ssagen/ssa.go` |
| dead_code | 34112 | 5864 | 6 | `test/escape2.go` |
| credential | 222 | 36 | 0 | `src/crypto/x509/x509_test.go` |
| threat | 2423 | 103 | 0 | `src/math/rand/v2/chacha8_test.go` |
| ml_ai | 3622 | 483 | 0 | `src/cmd/asm/internal/asm/testdata/amd64enc_extra.s` |
| ui | 494 | 54 | 0 | `doc/go_spec.html` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `doc/go_spec.html` (Hits: 1452)
- `src/net/http/serve_test.go` (Hits: 155)
- `src/net/http/transport_test.go` (Hits: 107)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **bug148.go** (`test/fixedbugs/bug148.go`) — 204 inbound connections
2. **alg.go** (`src/cmd/compile/internal/types/alg.go`) — 161 inbound connections
3. **base.go** (`src/cmd/compile/internal/base/base.go`) — 148 inbound connections
4. **stubs.go** (`src/runtime/stubs.go`) — 134 inbound connections
5. **ir.go** (`src/cmd/compile/internal/ir/ir.go`) — 125 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **pkg.go** (`src/cmd/go/internal/load/pkg.go`) — 43 outbound dependencies
2. **acvp_test.go** (`src/crypto/internal/fips140test/acvp_test.go`) — 40 outbound dependencies
3. **main.go** (`src/cmd/vet/main.go`) — 39 outbound dependencies
4. **go_test.go** (`src/cmd/go/go_test.go`) — 38 outbound dependencies
5. **serve_test.go** (`src/net/http/serve_test.go`) — 38 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `f` **(Many-Argument Workhorses)** (@ `test/fixedbugs/issue60982.go`) -> Impact: **1839.7** | LOC: 2015
- `test` **(Compute Cores)** (@ `test/fixedbugs/issue2615.go`) -> Impact: **749.9** | LOC: 516
  * *Intent:* // test returns the index of the lowest set bit in a 256-bit vector.
- `main` **(Many-Argument Workhorses)** (@ `src/regexp/testdata/testregex.c`) -> Impact: **710.0** | LOC: 1071
- `ssaGenValue` **(Many-Argument Workhorses)** (@ `src/cmd/compile/internal/amd64/ssa.go`) -> Impact: **577.3** | LOC: 1674
- `Load` **(Many-Argument Workhorses)** (@ `src/cmd/link/internal/loadelf/ldelf.go`) -> Impact: **552.0** | LOC: 600
  * *Intent:* // Load loads the ELF file pn from f. // Symbols are installed into the loader, and a slice of the text symbols is returned. // // On ARM systems, Loa...
- `builtin` **(Many-Argument Workhorses)** (@ `src/cmd/compile/internal/types2/builtins.go`) -> Impact: **546.1** | LOC: 962
  * *Intent:* // builtin type-checks a call to the built-in specified by id and // reports whether the call is valid, with *x holding the result; // but x.expr is n...
- `regalloc` **(Many-Argument Workhorses)** (@ `src/cmd/compile/internal/ssa/regalloc.go`) -> Impact: **510.4** | LOC: 1242
- `ssaGenValue` **(Many-Argument Workhorses)** (@ `src/cmd/compile/internal/ppc64/ssa.go`) -> Impact: **417.7** | LOC: 1957
- `update` **(Many-Argument Workhorses)** (@ `src/cmd/compile/internal/ssa/prove.go`) -> Impact: **399.0** | LOC: 387
  * *Intent:* // update updates the set of relations between v and w in domain d // restricting it to r.
- `ssaGenValue` **(Many-Argument Workhorses)** (@ `src/cmd/compile/internal/arm64/ssa.go`) -> Impact: **398.9** | LOC: 1361

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `src/runtime` | 769 | 81924.01 | 19.91% | 48.54% |
| `src/cmd/compile/internal/ssa` | 116 | 27350.37 | 40.58% | 46.12% |
| `test` | 360 | 25398.04 | 9.88% | 0.0% |
| `src/net/http` | 70 | 24851.62 | 24.11% | 52.67% |
| `src/net` | 229 | 23804.62 | 24.26% | 56.65% |
| `test/fixedbugs` | 1830 | 23131.28 | 3.99% | 0.0% |
| `src/syscall` | 274 | 20499.24 | 19.27% | 33.08% |
| `src/cmd/link/internal/ld` | 54 | 18244.3 | 34.7% | 42.15% |
| `src/go/types` | 109 | 17374.54 | 26.23% | 56.57% |
| `src/cmd/compile/internal/types2` | 97 | 17118.16 | 30.17% | 58.98% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `misc/cgo/gmp/gmp.go` -> **100.0%** Exposure
- `src/builtin/builtin.go` -> **100.0%** Exposure
- `src/cmd/asm/internal/lex/slice.go` -> **100.0%** Exposure
- `src/cmd/cgo/doc.go` -> **100.0%** Exposure
- `src/cmd/cgo/internal/testout/testdata/aligned.go` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `lib/hg/goreposum.py` -> **100.0%** Exposure
- `src/runtime/runtime-gdb.py` -> **100.0%** Exposure
- `misc/cgo/gmp/pi.go` -> **100.0%** Exposure
- `src/archive/tar/common.go` -> **100.0%** Exposure
- `src/archive/tar/reader.go` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `test/escape2.go` -> **220** Orphaned Functions | **0** Duplicates
- `test/escape2n.go` -> **220** Orphaned Functions | **0** Duplicates
- `test/prove.go` -> **203** Orphaned Functions | **0** Duplicates
- `src/reflect/all_test.go` -> **191** Orphaned Functions | **0** Duplicates
- `src/net/http/serve_test.go` -> **185** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `src/crypto/tls/example_test.go` -> **100.0%** Exposure
- `src/crypto/x509/example_test.go` -> **100.0%** Exposure
- `src/crypto/x509/verify_test.go` -> **100.0%** Exposure
- `src/crypto/x509/x509_test.go` -> **100.0%** Exposure
- `src/encoding/pem/example_test.go` -> **100.0%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `136` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `25557` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `src/cmd/compile/internal/ssagen/ssa.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 5.935)
- **Top Global Matches:** file_cluster_4: 5.935, file_cluster_6: 8.942, file_cluster_15: 12.782
- **Magnitude:** 5899.22 | **LOC:** 8115 | **CtrlFlow:** 24.8% | **Authorship Centralization:** 18.2%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **29**; blast radius 0.113; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (81.2%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (71.9%)
- **Documentation Coverage:** 37.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `exprCheckPtr` **(Many-Argument Workhorses)** (Impact: 339.5)
  * `genssa` **(Many-Argument Workhorses)** (Impact: 271.5)
    * *Intent:* // genssa appends entries to pp for each instruction in f.
  * `stmt` **(Many-Argument Workhorses)** (Impact: 252.5)
    * *Intent:* // stmt converts the statement n to SSA and adds it to s.
  * `conv` **(Many-Argument Workhorses)** (Impact: 222.4)
  * `buildssa` **(Many-Argument Workhorses)** (Impact: 162.3)
    * *Intent:* // buildssa builds an SSA function for fn. // worker indicates which of the backend workers is doing...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Cascading Flux:* 700 instances
* *Manual Memory Allocation (weighted view):* 11
* *State Mutation (weighted view):* 2342
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1206`, Structural Keywords (return/def/void/export) `structural_boundaries: 628`, Calls & Signatures With Arguments `args: 197`, Function Declarations `func_start: 197`, Class / Struct Declarations `class_start: 19`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, Process Exit, Eval & Shell Execution `high_risk_execution: 14`, State Mutation `state_mutation: 942`, Commented-Out Code `dead_code: 24`, TODO / Stub Markers `planned_debt: 53`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 61`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 125`, Immutability (const/readonly/final) `immutability_locks: 7`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.113
  * `Betweenness (structural):` 2.4e-05 | `Closeness (structural):` 0.001822
  * `Imports (Out-Degree: 56):` bufio, bytes, abi, base, ir, liveness, objw, reflectdata...
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `src/crypto/tls/testdata/example-key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.05
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/crypto/x509/platform_root_key.pem` (PLAINTEXT | Tier 0)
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
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.05
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/net/http/serve_test.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.408)
- **Top Global Matches:** file_cluster_15: 8.408, file_cluster_12: 8.488, file_cluster_10: 8.749
- **Magnitude:** 3988.76 | **LOC:** 7665 | **CtrlFlow:** 13.9% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **38**; blast radius 0.19; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (94.2%), Concurrency Surface (formerly Concurrency) (92.8%), Debt Markers (formerly Tech Debt) (86.6%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (51.4%)
- **Documentation Coverage:** 56.3604% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testServerConnState` **(Many-Argument Workhorses)** (Impact: 44.4)
  * `TestHeaderToWire` **(Compute Cores)** (Impact: 36.7)
    * *Intent:* // Tests regarding the ordering of Write, WriteHeader, Header, and // Flush calls. In Go 1.0, rw.Wri...
  * `testServerExpect` **(Many-Argument Workhorses)** (Impact: 34.1)
  * `testServerTimeoutsWithTimeout` **(Many-Argument Workhorses)** (Impact: 33.6)
  * `testIdentityResponse` **(Many-Argument Workhorses)** (Impact: 33.4)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 14 instances
* *Mitigated Memory Allocs:* 90 instances
* *Amplified Race Conditions:* 66 instances
* *Amplified Cascading Flux:* 268 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *Async & Concurrency (weighted view):* 412
* *Manual Memory Allocation (weighted view):* 24
* *State Mutation (weighted view):* 851
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 859`, Structural Keywords (return/def/void/export) `structural_boundaries: 691`, Calls & Signatures With Arguments `args: 341`, Function Declarations `func_start: 341`, Class / Struct Declarations `class_start: 29`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, Process Exit, Eval & Shell Execution `high_risk_execution: 17`, State Mutation `state_mutation: 315`, TODO / Stub Markers `planned_debt: 6`, Unreferenced Definitions `unreferenced_by_name: 185`
* *Architecture:* File & Network I/O `io: 155`, Public / Exported Surface `api: 225`, Async & Concurrency `concurrency: 82`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 285`, Documentation Blocks `doc: 106`, Test Assertions `test: 797`, Locks & Synchronization `sync_locks: 29`, Immutability (const/readonly/final) `immutability_locks: 26`, Resource Cleanup (close/free/dispose) `cleanup: 237`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.19
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.001846
  * `Imports (Out-Degree: 20):` bufio, bytes, gzip, zlib, context, rand, tls, x509...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `src/net/http/transport_test.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.529)
- **Top Global Matches:** file_cluster_15: 8.529, file_cluster_4: 8.862, file_cluster_10: 8.941
- **Magnitude:** 3890.9 | **LOC:** 7769 | **CtrlFlow:** 13.0% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **36**; blast radius 0.332; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (97.1%), Debt Markers (formerly Tech Debt) (73.8%), Concurrency Surface (formerly Concurrency) (70.3%), Guard Balance (formerly Safety Score) (48.7%)
- **Documentation Coverage:** 57.0842% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testTransportEventTrace` **(Many-Argument Workhorses)** (Impact: 57.0)
  * `testTransportGzip` **(Many-Argument Workhorses)** (Impact: 44.5)
  * `testSOCKS5Proxy` **(Defensive Guards)** (Impact: 39.8)
  * `testTransportRequestWriteRoundTrip` **(Many-Argument Workhorses)** (Impact: 34.3)
  * `TestOnProxyConnectResponse` **(Defensive Guards)** (Impact: 33.0)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 7 instances
* *Mitigated Memory Allocs:* 95 instances
* *Amplified Race Conditions:* 57 instances
* *Amplified Cascading Flux:* 299 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 8
* *Async & Concurrency (weighted view):* 371
* *Manual Memory Allocation (weighted view):* 19
* *State Mutation (weighted view):* 982
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 820`, Structural Keywords (return/def/void/export) `structural_boundaries: 715`, Calls & Signatures With Arguments `args: 299`, Function Declarations `func_start: 299`, Class / Struct Declarations `class_start: 22`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 21`, Process Exit, Eval & Shell Execution `high_risk_execution: 15`, State Mutation `state_mutation: 384`, TODO / Stub Markers `planned_debt: 7`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 146`
* *Architecture:* File & Network I/O `io: 107`, Public / Exported Surface `api: 180`, Async & Concurrency `concurrency: 86`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 250`, Documentation Blocks `doc: 95`, Test Assertions `test: 762`, Locks & Synchronization `sync_locks: 91`, Immutability (const/readonly/final) `immutability_locks: 31`, Resource Cleanup (close/free/dispose) `cleanup: 272`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.332
  * `Betweenness (structural):` 2e-06 | `Closeness (structural):` 0.001864
  * `Imports (Out-Degree: 16):` bufio, bytes, gzip, context, rand, tls, x509, binary...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `src/reflect/all_test.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 9.434)
- **Top Global Matches:** file_cluster_4: 9.434, file_cluster_15: 9.649, file_cluster_12: 10.416
- **Magnitude:** 3685.36 | **LOC:** 8840 | **CtrlFlow:** 11.6% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **28**; blast radius 0.099; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (96.9%), Debt Markers (formerly Tech Debt) (81.1%), Guard Balance (formerly Safety Score) (53.2%), Complexity Load (formerly Cognitive Load) (22.6%)
- **Documentation Coverage:** 87.2897% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TestSelect` **(Compute Cores)** (Impact: 92.0)
  * `TestChan` **(Compute Cores)** (Impact: 49.0)
  * `TestMethod` **(I/O & Config Routines)** (Impact: 41.6)
  * `TestConvert` **(Compute Cores)** (Impact: 39.7)
  * `TestMethodValue` **(I/O & Config Routines)** (Impact: 33.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Mitigated Memory Allocs:* 8 instances
* *Amplified Race Conditions:* 8 instances
* *Amplified Cascading Flux:* 335 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 10
* *Async & Concurrency (weighted view):* 48
* *Manual Memory Allocation (weighted view):* 160
* *State Mutation (weighted view):* 1096
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 769`, Structural Keywords (return/def/void/export) `structural_boundaries: 997`, Calls & Signatures With Arguments `args: 276`, Function Declarations `func_start: 276`, Class / Struct Declarations `class_start: 145`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, Process Exit, Eval & Shell Execution `high_risk_execution: 14`, State Mutation `state_mutation: 426`, Commented-Out Code `dead_code: 5`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 191`
* *Architecture:* Public / Exported Surface `api: 437`, Async & Concurrency `concurrency: 8`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 29`, Documentation Blocks `doc: 36`, Test Assertions `test: 693`, Locks & Synchronization `sync_locks: 8`, Immutability (const/readonly/final) `immutability_locks: 18`, Resource Cleanup (close/free/dispose) `cleanup: 85`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.099
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000245
  * `Imports (Out-Degree: 8):` bytes, base64, flag, fmt, token, asan, goarch, msan...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/runtime/proc.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.88)
- **Top Global Matches:** file_cluster_4: 7.88, file_cluster_15: 10.609, file_cluster_16: 11.064
- **Magnitude:** 3678.46 | **LOC:** 8177 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 40.0%
- **Blast Radius:** changing it is visible to **66** in-repo importer(s); it depends on **11**; blast radius 1.629; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.1%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (48.8%)
- **Documentation Coverage:** 11.3115% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sigprof` **(Many-Argument Workhorses)** (Impact: 113.6)
    * *Intent:* // Called if we receive a SIGPROF signal. // Called by the signal handler, may run during STW. // //...
  * `findRunnable` **(I/O & Config Routines)** (Impact: 101.5)
    * *Intent:* // Finds a runnable goroutine to execute. // Tries to steal from other P's, get g from local or glob...
  * `casgstatus` **(Many-Argument Workhorses)** (Impact: 63.4)
    * *Intent:* // If asked to move to or from a Gscanstatus this will throw. Use the castogscanstatus // and casfro...
  * `procresize` **(Many-Argument Workhorses)** (Impact: 52.1)
    * *Intent:* // Change number of processors. // // sched.lock must be held, and the world must be stopped. // // ...
  * `newproc1` **(Many-Argument Workhorses)** (Impact: 47.4)
    * *Intent:* // Create a new g in state _Grunnable (or _Gwaiting if parked is true), starting at fn. // callerpc ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 486 instances
* *Manual Memory Allocation (weighted view):* 12
* *State Mutation (weighted view):* 1554
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 799`, Structural Keywords (return/def/void/export) `structural_boundaries: 292`, Calls & Signatures With Arguments `args: 245`, Function Declarations `func_start: 245`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 582`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 11`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 58`
* *Architecture:* Public / Exported Surface `api: 6`, Async & Concurrency `concurrency: 2`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 219`, Locks & Synchronization `sync_locks: 68`, Immutability (const/readonly/final) `immutability_locks: 15`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.629
  * `Betweenness (structural):` 4.7e-05 | `Closeness (structural):` 0.008726
  * `Imports (Out-Degree: 37):` abi, cpu, goarch, goexperiment, goos, atomic, exithook, sys...
  * `Imported By (In-Degree: 66):` (Excluded from Brief to save tokens)

### `src/cmd/go/internal/load/pkg.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.123)
- **Top Global Matches:** file_cluster_6: 6.123, file_cluster_4: 8.284, file_cluster_15: 16.263
- **Magnitude:** 3035.38 | **LOC:** 3619 | **CtrlFlow:** 28.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **20** in-repo importer(s); it depends on **43**; blast radius 0.204; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (70.9%), Guard Balance (formerly Safety Score) (68.1%)
- **Documentation Coverage:** 30.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `load` **(Many-Argument Workhorses)** (Impact: 303.8)
    * *Intent:* // load populates p using information from bp, err, which should // be the result of calling build.C...
  * `setBuildInfo` **(Many-Argument Workhorses)** (Impact: 172.7)
    * *Intent:* // setBuildInfo gathers build information and sets it into // p.Internal.BuildInfo, which will later...
  * `loadPackageData` **(Many-Argument Workhorses)** (Impact: 155.2)
    * *Intent:* // loadPackageData loads information needed to construct a *Package. The result // is cached, and la...
  * `loadImport` **(Many-Argument Workhorses)** (Impact: 92.1)
    * *Intent:* // loadImport scans the directory named by path, which must be an import path, // but possibly a loc...
  * `resolveEmbed` **(Many-Argument Workhorses)** (Impact: 87.8)
    * *Intent:* // resolveEmbed resolves //go:embed patterns to precise file lists. // It sets files to the list of ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 4 instances
* *Mitigated Memory Allocs:* 6 instances
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 316 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 7
* *Async & Concurrency (weighted view):* 24
* *Manual Memory Allocation (weighted view):* 23
* *State Mutation (weighted view):* 982
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 525`, Structural Keywords (return/def/void/export) `structural_boundaries: 392`, Calls & Signatures With Arguments `args: 89`, Function Declarations `func_start: 89`, Class / Struct Declarations `class_start: 15`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 11`, State Mutation `state_mutation: 350`, TODO / Stub Markers `planned_debt: 20`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* File & Network I/O `io: 4`, Public / Exported Surface `api: 172`, Async & Concurrency `concurrency: 4`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 44`, Documentation Blocks `doc: 78`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.204
  * `Betweenness (structural):` 1.1e-05 | `Closeness (structural):` 0.002212
  * `Imports (Out-Degree: 37):` bytes, base, cfg, fips140, fsys, gover, imports, modfetch...
  * `Imported By (In-Degree: 20):` (Excluded from Brief to save tokens)

### `src/database/sql/sql_test.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.779)
- **Top Global Matches:** file_cluster_12: 7.779, file_cluster_15: 8.117, file_cluster_10: 9.153
- **Magnitude:** 2944.62 | **LOC:** 5413 | **CtrlFlow:** 15.4% | **Authorship Centralization:** 75.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 0.05; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (84.6%), Debt Markers (formerly Tech Debt) (84.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (59.6%), Complexity Load (formerly Cognitive Load) (57.3%)
- **Documentation Coverage:** 70.3786% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testManyErrBadConn` **(Defensive Guards)** (Impact: 42.1)
  * `testContextCancelDuringRawBytesScan` **(Many-Argument Workhorses)** (Impact: 41.8)
    * *Intent:* // From go.dev/issue/60304
  * `testMaxOpenConns` **(I/O & Config Routines)** (Impact: 31.1)
  * `TestConnRequestSet` **(Compute Cores)** (Impact: 29.8)
  * `testStmtCloseDeps` **(I/O & Config Routines)** (Impact: 25.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 2 instances
* *Mitigated Memory Allocs:* 16 instances
* *Amplified Race Conditions:* 24 instances
* *Amplified Cascading Flux:* 285 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *Async & Concurrency (weighted view):* 166
* *Manual Memory Allocation (weighted view):* 31
* *State Mutation (weighted view):* 868
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 672`, Structural Keywords (return/def/void/export) `structural_boundaries: 445`, Calls & Signatures With Arguments `args: 285`, Function Declarations `func_start: 285`, Class / Struct Declarations `class_start: 39`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 32`, Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 298`, TODO / Stub Markers `planned_debt: 4`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 121`
* *Architecture:* Public / Exported Surface `api: 155`, Async & Concurrency `concurrency: 46`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 282`, Documentation Blocks `doc: 50`, Test Assertions `test: 733`, Locks & Synchronization `sync_locks: 45`, Immutability (const/readonly/final) `immutability_locks: 11`, Resource Cleanup (close/free/dispose) `cleanup: 236`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.05
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` bytes, context, driver, errors, fmt, race, testenv, rand...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/cmd/cgo/gcc.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.604)
- **Top Global Matches:** file_cluster_6: 5.604, file_cluster_4: 12.258, file_cluster_8: 12.518
- **Magnitude:** 2814.78 | **LOC:** 3581 | **CtrlFlow:** 30.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **24**; blast radius 0.076; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.1%), Complexity Load (formerly Cognitive Load) (57.8%)
- **Documentation Coverage:** 8.642% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `loadType` **(Many-Argument Workhorses)** (Impact: 273.4)
    * *Intent:* // loadType recursively loads the requested dtype and its dependency graph.
  * `gccDebug` **(Many-Argument Workhorses)** (Impact: 254.3)
    * *Intent:* // gccDebug runs gcc -gdwarf-2 over the C program stdin and // returns the corresponding DWARF data ...
  * `guessKinds` **(Compute Cores)** (Impact: 85.5)
    * *Intent:* // guessKinds tricks gcc into revealing the kind of each // name xxx for the references C.xxx in the...
  * `rewriteCall` **(Many-Argument Workhorses)** (Impact: 73.9)
    * *Intent:* // rewriteCall rewrites one call to add pointer checks. // If any pointer checks are required, we re...
  * `hasPointer` **(Many-Argument Workhorses)** (Impact: 66.2)
    * *Intent:* // hasPointer is used by needsPointerCheck. If top is true it returns // whether t is or contains a ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 6 instances
* *Amplified Cascading Flux:* 369 instances
* *Manual Memory Allocation (weighted view):* 32
* *State Mutation (weighted view):* 1142
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 688`, Structural Keywords (return/def/void/export) `structural_boundaries: 381`, Calls & Signatures With Arguments `args: 68`, Function Declarations `func_start: 68`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 404`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 8`, FIXME / HACK Markers `fragile_debt: 18`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 65`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.076
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000163
  * `Imports (Out-Degree: 5):` bytes, quoted, dwarf, elf, macho, pe, binary, errors...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/cmd/compile/internal/amd64/ssa.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.764)
- **Top Global Matches:** file_cluster_4: 6.764, file_cluster_15: 9.192, file_cluster_16: 10.511
- **Magnitude:** 2711.12 | **LOC:** 2582 | **CtrlFlow:** 17.4% | **Authorship Centralization:** 25.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 0.05; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (84.7%), Debt Markers (formerly Tech Debt) (80.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 20.9677% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ssaGenValue` **(Many-Argument Workhorses)** (Impact: 577.3)
  * `moveByRegsWidth` **(Compute Cores)** (Impact: 46.4)
    * *Intent:* // moveByRegsWidth returns the reg->reg move instruction of the given dest/src registers of a given ...
  * `ssaGenBlock` **(Many-Argument Workhorses)** (Impact: 36.7)
  * `storeByRegWidth` **(Compute Cores)** (Impact: 29.5)
    * *Intent:* // storeByRegWidth returns the store instruction of the given register of a given width. // It's als...
  * `ssaMarkMoves` **(Compute Cores)** (Impact: 18.4)
    * *Intent:* // ssaMarkMoves marks any MOVXconst ops that need to avoid clobbering flags.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 521 instances
* *State Mutation (weighted view):* 1793
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 324`, Structural Keywords (return/def/void/export) `structural_boundaries: 102`, Calls & Signatures With Arguments `args: 62`, Function Declarations `func_start: 62`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 6`, State Mutation `state_mutation: 751`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 11`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 44`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 49`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.05
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 17):` base, ir, logopt, objw, ssa, ssagen, types, obj...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/cmd/link/internal/ld/data.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.407)
- **Top Global Matches:** file_cluster_6: 6.407, file_cluster_4: 11.941, file_cluster_8: 13.732
- **Magnitude:** 2646.92 | **LOC:** 3437 | **CtrlFlow:** 29.2% | **Authorship Centralization:** 76.9%
- **Blast Radius:** changing it is visible to **23** in-repo importer(s); it depends on **20**; blast radius 0.175; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (84.5%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (82.5%), Guard Balance (formerly Safety Score) (71.9%)
- **Documentation Coverage:** 36.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `relocsym` **(Many-Argument Workhorses)** (Impact: 351.4)
    * *Intent:* // The main loop walks through the list of relocations attached to "s" // and resolves them where ap...
  * `dodataSect` **(Many-Argument Workhorses)** (Impact: 143.2)
  * `allocateDataSections` **(Many-Argument Workhorses)** (Impact: 93.2)
    * *Intent:* // allocateDataSections allocates sym.Section objects for data/rodata // (and related) symbols, and ...
  * `address` **(I/O & Config Routines)** (Impact: 77.8)
    * *Intent:* // address assigns virtual addresses to all segments and sections and // returns all segments in fil...
  * `extreloc` **(Many-Argument Workhorses)** (Impact: 70.0)
    * *Intent:* // Convert a Go relocation to an external relocation.
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 5 instances
* *Amplified Race Conditions:* 4 instances
* *Amplified Cascading Flux:* 351 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 8
* *Async & Concurrency (weighted view):* 25
* *State Mutation (weighted view):* 1094
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 554`, Structural Keywords (return/def/void/export) `structural_boundaries: 224`, Calls & Signatures With Arguments `args: 65`, Function Declarations `func_start: 65`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 13`, State Mutation `state_mutation: 392`, TODO / Stub Markers `planned_debt: 11`, FIXME / HACK Markers `fragile_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 20`
* *Architecture:* Public / Exported Surface `api: 12`, Async & Concurrency `concurrency: 5`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 7`, Documentation Blocks `doc: 46`, Locks & Synchronization `sync_locks: 1`, Immutability (const/readonly/final) `immutability_locks: 7`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.175
  * `Betweenness (structural):` 4e-06 | `Closeness (structural):` 0.002502
  * `Imports (Out-Degree: 25):` bytes, gcprog, objabi, sys, loader, loadpe, sym, zlib...
  * `Imported By (In-Degree: 23):` (Excluded from Brief to save tokens)

### `test/prove.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.392)
- **Top Global Matches:** file_cluster_12: 8.392, file_cluster_15: 8.623, file_cluster_4: 9.953
- **Magnitude:** 2621.68 | **LOC:** 2901 | **CtrlFlow:** 29.2% | **Authorship Centralization:** 55.6%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **2**; blast radius 0.05; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (82.7%), Guard Balance (formerly Safety Score) (66.5%), Complexity Load (formerly Cognitive Load) (29.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (0.0%)
- **Documentation Coverage:** 79.1437% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `rightShiftBounds` **(Compute Cores)** (Impact: 87.6)
  * `unsignedRightShiftBounds` **(Compute Cores)** (Impact: 30.3)
  * `transitiveProofsThroughNonOverflowingSignedAddNegative` **(Compute Cores)** (Impact: 29.8)
  * `f13a` **(Many-Argument Workhorses)** (Impact: 28.4)
  * `issue75144if2` **(Many-Argument Workhorses)** (Impact: 23.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 246 instances
* *State Mutation (weighted view):* 769
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 545`, Structural Keywords (return/def/void/export) `structural_boundaries: 513`, Calls & Signatures With Arguments `args: 213`, Function Declarations `func_start: 213`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 30`, Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 277`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 203`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 21`, Immutability (const/readonly/final) `immutability_locks: 45`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.05
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 1):` math, bits
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/sync/atomic/atomic_test.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 8.392)
- **Top Global Matches:** file_cluster_9: 8.392, file_cluster_15: 8.899, file_cluster_16: 9.439
- **Magnitude:** 2603.76 | **LOC:** 3001 | **CtrlFlow:** 20.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.05; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (83.3%), Guard Balance (formerly Safety Score) (66.8%), Debt Markers (formerly Tech Debt) (66.4%)
- **Documentation Coverage:** 97.5% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TestStoreLoadSeqCst32` **(Compute Cores)** (Impact: 20.4)
  * `TestStoreLoadSeqCst64` **(Compute Cores)** (Impact: 20.4)
  * `TestStoreLoadRelAcq32` **(Type Conversions)** (Impact: 17.8)
  * `TestStoreLoadRelAcq64` **(Type Conversions)** (Impact: 17.8)
  * `testCompareAndSwapUint64` **(Compute Cores)** (Impact: 15.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 7 instances
* *Amplified Race Conditions:* 7 instances
* *Amplified Cascading Flux:* 403 instances
* *Async & Concurrency (weighted view):* 42
* *Manual Memory Allocation (weighted view):* 4
* *State Mutation (weighted view):* 1218
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 439`, Structural Keywords (return/def/void/export) `structural_boundaries: 147`, Calls & Signatures With Arguments `args: 141`, Function Declarations `func_start: 141`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 12`, State Mutation `state_mutation: 412`, Unreferenced Definitions `unreferenced_by_name: 88`
* *Architecture:* Public / Exported Surface `api: 94`, Async & Concurrency `concurrency: 7`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 3`, Test Assertions `test: 326`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 12`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.05
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 2):` fmt, reflect, runtime, debug, strings, atomic, testing, unsafe
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/cmd/go/internal/work/exec.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.718)
- **Top Global Matches:** file_cluster_6: 5.718, file_cluster_4: 11.985, file_cluster_8: 12.902
- **Magnitude:** 2583.16 | **LOC:** 3703 | **CtrlFlow:** 26.0% | **Authorship Centralization:** 28.6%
- **Blast Radius:** changing it is visible to **17** in-repo importer(s); it depends on **37**; blast radius 0.15; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.7%), Guard Balance (formerly Safety Score) (62.7%)
- **Documentation Coverage:** 41.5842% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build` **(Many-Argument Workhorses)** (Impact: 149.3)
    * *Intent:* // build is the action for building a single package. // Note that any new influence on this logic m...
  * `Do` **(Many-Argument Workhorses)** (Impact: 83.8)
    * *Intent:* // Do runs the action graph rooted at root.
  * `processCgoOutputs` **(Many-Argument Workhorses)** (Impact: 74.0)
  * `checkCacheForBuild` **(Many-Argument Workhorses)** (Impact: 70.0)
    * *Intent:* // checkCacheForBuild checks the cache for the outputs of the buildAction to determine // what work ...
  * `runCgo` **(Many-Argument Workhorses)** (Impact: 68.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 6 instances
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Race Conditions:* 3 instances
* *Amplified Cascading Flux:* 303 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *Async & Concurrency (weighted view):* 18
* *Manual Memory Allocation (weighted view):* 17
* *State Mutation (weighted view):* 917
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 605`, Structural Keywords (return/def/void/export) `structural_boundaries: 423`, Calls & Signatures With Arguments `args: 95`, Function Declarations `func_start: 95`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, Process Exit, Eval & Shell Execution `high_risk_execution: 9`, State Mutation `state_mutation: 311`, TODO / Stub Markers `planned_debt: 18`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* File & Network I/O `io: 18`, Public / Exported Surface `api: 34`, Async & Concurrency `concurrency: 3`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 123`, Documentation Blocks `doc: 61`, Locks & Synchronization `sync_locks: 10`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 23`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.15
  * `Betweenness (structural):` 5e-06 | `Closeness (structural):` 0.001684
  * `Imports (Out-Degree: 29):` bytes, base, cache, cfg, fsys, gover, load, modload...
  * `Imported By (In-Degree: 17):` (Excluded from Brief to save tokens)

### `src/cmd/compile/internal/ssa/regalloc.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.369)
- **Top Global Matches:** file_cluster_6: 6.369, file_cluster_4: 9.711, file_cluster_8: 16.091
- **Magnitude:** 2515.16 | **LOC:** 3520 | **CtrlFlow:** 29.7% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **12**; blast radius 0.064; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (84.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.9%)
- **Documentation Coverage:** 9.2593% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `regalloc` **(Many-Argument Workhorses)** (Impact: 510.4)
  * `processDest` **(Many-Argument Workhorses)** (Impact: 87.8)
    * *Intent:* // processDest generates code to put value vid into location loc. Returns true // if progress was ma...
  * `init` **(Compute Cores)** (Impact: 84.7)
  * `computeLive` **(I/O & Config Routines)** (Impact: 84.7)
    * *Intent:* // computeLive computes a map from block ID to a list of value IDs live at the end // of that block....
  * `allocValToReg` **(Many-Argument Workhorses)** (Impact: 63.7)
    * *Intent:* // allocValToReg allocates v to a register selected from regMask and // returns the register copy of...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 14 instances
* *Amplified Cascading Flux:* 379 instances
* *Manual Memory Allocation (weighted view):* 8
* *State Mutation (weighted view):* 1152
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 622`, Structural Keywords (return/def/void/export) `structural_boundaries: 364`, Calls & Signatures With Arguments `args: 51`, Function Declarations `func_start: 51`, Class / Struct Declarations `class_start: 13`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 5`, State Mutation `state_mutation: 394`, TODO / Stub Markers `planned_debt: 26`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 45`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.064
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.001102
  * `Imports (Out-Degree: 20):` base, ir, types, src, sys, cmp, fmt, buildcfg...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/cmd/compile/internal/ssa/prove.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.559)
- **Top Global Matches:** file_cluster_6: 6.559, file_cluster_4: 9.205, file_cluster_8: 16.641
- **Magnitude:** 2503.34 | **LOC:** 3186 | **CtrlFlow:** 33.5% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **8**; blast radius 0.184; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.0%)
- **Documentation Coverage:** 19.8795% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `update` **(Many-Argument Workhorses)** (Impact: 399.0)
    * *Intent:* // update updates the set of relations between v and w in domain d // restricting it to r.
  * `simplifyBlock` **(Many-Argument Workhorses)** (Impact: 244.8)
    * *Intent:* // simplifyBlock simplifies some constant values in b and evaluates // branches to non-uniquely domi...
  * `newLimit` **(Many-Argument Workhorses)** (Impact: 127.6)
    * *Intent:* // newLimit adds new limiting information for v.
  * `addLocalFacts` **(Many-Argument Workhorses)** (Impact: 107.5)
  * `checkForChunkedIndexBounds` **(Many-Argument Workhorses)** (Impact: 64.5)
    * *Intent:* // checkForChunkedIndexBounds looks for index expressions of the form // A[i+delta] where delta < K ...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 237 instances
* *State Mutation (weighted view):* 728
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 630`, Structural Keywords (return/def/void/export) `structural_boundaries: 237`, Calls & Signatures With Arguments `args: 79`, Function Declarations `func_start: 79`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 10`, State Mutation `state_mutation: 254`, Commented-Out Code `dead_code: 10`, TODO / Stub Markers `planned_debt: 18`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 54`, Immutability (const/readonly/final) `immutability_locks: 5`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.184
  * `Betweenness (structural):` 4e-06 | `Closeness (structural):` 0.003323
  * `Imports (Out-Degree: 14):` types, src, cmp, fmt, math, bits, slices, strings
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/cmd/compile/internal/syntax/parser.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.31)
- **Top Global Matches:** file_cluster_6: 6.31, file_cluster_4: 7.944, file_cluster_15: 15.739
- **Magnitude:** 2416.18 | **LOC:** 2901 | **CtrlFlow:** 27.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **22** in-repo importer(s); it depends on **5**; blast radius 0.971; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (77.8%), Complexity Load (formerly Cognitive Load) (60.5%)
- **Documentation Coverage:** 33.3333% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `paramList` **(Many-Argument Workhorses)** (Impact: 114.4)
    * *Intent:* // Parameters = "(" [ ParameterList [ "," ] ] ")" . // ParameterList = ParameterDecl { "," Parameter...
  * `pexpr` **(Many-Argument Workhorses)** (Impact: 71.7)
    * *Intent:* // Conversion | // PrimaryExpr Selector | // PrimaryExpr Index | // PrimaryExpr Slice | // PrimaryEx...
  * `paramDeclOrNil` **(Many-Argument Workhorses)** (Impact: 65.4)
    * *Intent:* // ParameterDecl = [ IdentifierList ] [ "..." ] Type .
  * `simpleStmt` **(Many-Argument Workhorses)** (Impact: 49.8)
    * *Intent:* // ---------------------------------------------------------------------------- // Statements // Sim...
  * `header` **(Compute Cores)** (Impact: 47.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Mitigated Memory Allocs:* 50 instances
* *Amplified Cascading Flux:* 413 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 7
* *Manual Memory Allocation (weighted view):* 27
* *State Mutation (weighted view):* 1274
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 467`, Structural Keywords (return/def/void/export) `structural_boundaries: 262`, Calls & Signatures With Arguments `args: 85`, Function Declarations `func_start: 85`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, Process Exit, Eval & Shell Execution `high_risk_execution: 8`, State Mutation `state_mutation: 448`, Commented-Out Code `dead_code: 3`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 55`, Immutability (const/readonly/final) `immutability_locks: 7`, Resource Cleanup (close/free/dispose) `cleanup: 46`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.971
  * `Betweenness (structural):` 4e-06 | `Closeness (structural):` 0.004703
  * `Imports (Out-Degree: 8):` fmt, constraint, io, strconv, strings
  * `Imported By (In-Degree: 22):` (Excluded from Brief to save tokens)

### `src/math/all_test.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.297)
- **Top Global Matches:** file_cluster_15: 7.297, file_cluster_16: 8.329, file_cluster_2: 8.401
- **Magnitude:** 2411.48 | **LOC:** 4021 | **CtrlFlow:** 11.4% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 0.082; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Debt Markers (formerly Tech Debt) (82.5%), Guard Balance (formerly Safety Score) (61.5%), Complexity Load (formerly Cognitive Load) (49.6%)
- **Documentation Coverage:** 98.0583% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `TestGamma` **(Compute Cores)** (Impact: 19.4)
  * `TestLdexp` **(Compute Cores)** (Impact: 16.9)
  * `TestRemainder` **(I/O & Config Routines)** (Impact: 15.6)
  * `TestFrexp` **(Compute Cores)** (Impact: 15.0)
  * `testExp2` **(Many-Argument Workhorses)** (Impact: 14.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 394 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 1184
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 405`, Structural Keywords (return/def/void/export) `structural_boundaries: 28`, Calls & Signatures With Arguments `args: 160`, Function Declarations `func_start: 160`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* State Mutation `state_mutation: 396`, Unreferenced Definitions `unreferenced_by_name: 149`
* *Architecture:* Public / Exported Surface `api: 234`, Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 11`, Test Assertions `test: 318`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 29`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.082
  * `Betweenness (structural):` 1e-06 | `Closeness (structural):` 0.000163
  * `Imports (Out-Degree: 43):` fmt, math, testing, unsafe
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `src/cmd/compile/internal/ppc64/ssa.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 10.969)
- **Top Global Matches:** file_cluster_3: 10.969, file_cluster_8: 13.664, file_cluster_6: 26.334
- **Magnitude:** 2404.02 | **LOC:** 2152 | **CtrlFlow:** 15.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **13**; blast radius 0.05; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.6%), Guard Balance (formerly Safety Score) (92.1%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 57.1429% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ssaGenValue` **(Many-Argument Workhorses)** (Impact: 417.7)
  * `ssaGenBlock` **(Many-Argument Workhorses)** (Impact: 38.5)
  * `loadByType` **(Compute Cores)** (Impact: 25.7)
    * *Intent:* // loadByType returns the load instruction of the given type.
  * `storeByType` **(Compute Cores)** (Impact: 16.7)
    * *Intent:* // storeByType returns the store instruction of the given type.
  * `spillArgReg` **(Many-Argument Workhorses)** (Impact: 3.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 525 instances
* *State Mutation (weighted view):* 1866
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 218`, Structural Keywords (return/def/void/export) `structural_boundaries: 23`, Calls & Signatures With Arguments `args: 7`, Function Declarations `func_start: 7`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 2`, State Mutation `state_mutation: 816`, Commented-Out Code `dead_code: 6`, TODO / Stub Markers `planned_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Imports & Includes `import: 1`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.05
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 17):` base, ir, logopt, objw, ssa, ssagen, types, obj...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/os/os_test.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.219)
- **Top Global Matches:** file_cluster_4: 7.219, file_cluster_6: 10.431, file_cluster_9: 12.613
- **Magnitude:** 2371.56 | **LOC:** 4083 | **CtrlFlow:** 22.2% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **21**; blast radius 0.081; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (98.1%), Debt Markers (formerly Tech Debt) (89.0%), Guard Balance (formerly Safety Score) (40.6%), Concurrency Surface (formerly Concurrency) (36.7%)
- **Documentation Coverage:** 83.8843% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testChtimesOmit` **(Many-Argument Workhorses)** (Impact: 60.8)
  * `TestCopyFSWithSymlinks` **(Defensive Guards)** (Impact: 50.6)
  * `verifyCopyFS` **(Many-Argument Workhorses)** (Impact: 40.5)
    * *Intent:* // verifyCopyFS checks the content and permission of each file inside copied FS to ensure // the cop...
  * `testOpenError` **(Many-Argument Workhorses)** (Impact: 37.8)
  * `testHardLink` **(Many-Argument Workhorses)** (Impact: 34.6)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 15 instances
* *Amplified Race Conditions:* 9 instances
* *Amplified Cascading Flux:* 185 instances
* *Async & Concurrency (weighted view):* 64
* *Manual Memory Allocation (weighted view):* 10
* *State Mutation (weighted view):* 559
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 727`, Structural Keywords (return/def/void/export) `structural_boundaries: 209`, Calls & Signatures With Arguments `args: 138`, Function Declarations `func_start: 138`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 189`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 104`
* *Architecture:* File & Network I/O `io: 18`, Public / Exported Surface `api: 104`, Async & Concurrency `concurrency: 19`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 298`, Documentation Blocks `doc: 21`, Test Assertions `test: 677`, Immutability (const/readonly/final) `immutability_locks: 14`, Resource Cleanup (close/free/dispose) `cleanup: 93`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.081
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000326
  * `Imports (Out-Degree: 18):` bytes, errors, flag, fmt, testenv, io, fs, log...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `src/cmd/compile/internal/noder/reader.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.015)
- **Top Global Matches:** file_cluster_4: 7.015, file_cluster_15: 9.466, file_cluster_16: 10.447
- **Magnitude:** 2263.26 | **LOC:** 4149 | **CtrlFlow:** 21.7% | **Authorship Centralization:** 28.6%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **21**; blast radius 0.059; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (77.0%), Complexity Load (formerly Cognitive Load) (69.8%)
- **Documentation Coverage:** 50.3759% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `expr` **(I/O & Config Routines)** (Impact: 126.0)
    * *Intent:* // @@@ Expressions // expr reads and returns a typechecked expression.
  * `objIdxMayFail` **(Many-Argument Workhorses)** (Impact: 93.9)
    * *Intent:* // objIdxMayFail is equivalent to objIdx, but returns an error rather than // failing the build if t...
  * `stmt1` **(Many-Argument Workhorses)** (Impact: 48.6)
  * `unifiedInlineCall` **(Many-Argument Workhorses)** (Impact: 48.0)
    * *Intent:* // unifiedInlineCall implements inline.NewInline by re-reading the function // body from its Unified...
  * `objDictIdx` **(Many-Argument Workhorses)** (Impact: 38.3)
    * *Intent:* // objDictIdx reads and returns the specified object dictionary.
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 314 instances
* *State Mutation (weighted view):* 972
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 496`, Structural Keywords (return/def/void/export) `structural_boundaries: 337`, Calls & Signatures With Arguments `args: 132`, Function Declarations `func_start: 132`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 7`, State Mutation `state_mutation: 344`, Commented-Out Code `dead_code: 7`, TODO / Stub Markers `planned_debt: 42`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 77`, Immutability (const/readonly/final) `immutability_locks: 2`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.059
  * `Betweenness (structural):` 9e-06 | `Closeness (structural):` 0.000535
  * `Imports (Out-Degree: 43):` base, dwarfgen, inline, interleaved, ir, objw, reflectdata, staticinit...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `src/net/http/internal/http2/transport_test.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.348)
- **Top Global Matches:** file_cluster_15: 7.348, file_cluster_10: 7.608, file_cluster_12: 8.227
- **Magnitude:** 2195.62 | **LOC:** 5517 | **CtrlFlow:** 10.0% | **Authorship Centralization:** 90.9%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **32**; blast radius 0.05; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (95.7%), Mutation Surface (formerly State Flux) (87.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (79.4%), Guard Balance (formerly Safety Score) (48.2%)
- **Documentation Coverage:** 65.9142% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `testTransportResPatternBubble` **(Many-Argument Workhorses)** (Impact: 28.4)
  * `testTransportReturnsUnusedFlowControl` **(Many-Argument Workhorses)** (Impact: 22.6)
  * `testTransportGetGotConnHooks` **(Many-Argument Workhorses)** (Impact: 21.7)
  * `TestTransport` **(Defensive Guards)** (Impact: 21.3)
  * `TestDialRaceResumesDial` **(Defensive Guards)** (Impact: 21.1)
    * *Intent:* // TestDialRaceResumesDial tests that, given two concurrent requests // to the same address, when th...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Mitigated Memory Allocs:* 32 instances
* *Amplified Race Conditions:* 17 instances
* *Amplified Cascading Flux:* 150 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *Async & Concurrency (weighted view):* 117
* *Manual Memory Allocation (weighted view):* 16
* *State Mutation (weighted view):* 507
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 426`, Structural Keywords (return/def/void/export) `structural_boundaries: 286`, Calls & Signatures With Arguments `args: 263`, Function Declarations `func_start: 263`, Class / Struct Declarations `class_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 207`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 163`
* *Architecture:* File & Network I/O `io: 40`, Public / Exported Surface `api: 181`, Async & Concurrency `concurrency: 32`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 108`, Documentation Blocks `doc: 61`, Test Assertions `test: 498`, Locks & Synchronization `sync_locks: 15`, Immutability (const/readonly/final) `immutability_locks: 36`, Resource Cleanup (close/free/dispose) `cleanup: 94`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.05
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 12):` bufio, bytes, gzip, context, rand, tls, hex, errors...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `src/net/http/internal/http2/transport.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.084)
- **Top Global Matches:** file_cluster_4: 6.084, file_cluster_15: 10.074, file_cluster_16: 11.067
- **Magnitude:** 2122.84 | **LOC:** 3353 | **CtrlFlow:** 22.1% | **Authorship Centralization:** 75.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **29**; blast radius 0.18; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.5%), Guard Balance (formerly Safety Score) (63.9%)
- **Documentation Coverage:** 60.3448% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `writeRequest` **(Many-Argument Workhorses)** (Impact: 83.4)
    * *Intent:* // writeRequest sends a request. // // It returns nil after the request is written, the response rea...
  * `handleResponse` **(Many-Argument Workhorses)** (Impact: 76.1)
    * *Intent:* // may return error types nil, or ConnectionError. Any other error value // is a StreamError of type...
  * `writeRequestBody` **(Compute Cores)** (Impact: 47.6)
  * `cleanupWriteRequest` **(Compute Cores)** (Impact: 44.7)
    * *Intent:* // cleanupWriteRequest performs post-request tasks. // // If err (the result of writeRequest) is non...
  * `roundTrip` **(Many-Argument Workhorses)** (Impact: 38.3)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 8 instances
* *Amplified Race Conditions:* 22 instances
* *Amplified Cascading Flux:* 251 instances
* *Async & Concurrency (weighted view):* 135
* *Manual Memory Allocation (weighted view):* 18
* *State Mutation (weighted view):* 781
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 449`, Structural Keywords (return/def/void/export) `structural_boundaries: 431`, Calls & Signatures With Arguments `args: 137`, Function Declarations `func_start: 137`, Class / Struct Declarations `class_start: 18`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 3`, State Mutation `state_mutation: 279`, TODO / Stub Markers `planned_debt: 16`, Unreferenced Definitions `unreferenced_by_name: 19`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 72`, Async & Concurrency `concurrency: 25`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 51`, Documentation Blocks `doc: 61`, Locks & Synchronization `sync_locks: 132`, Immutability (const/readonly/final) `immutability_locks: 3`, Resource Cleanup (close/free/dispose) `cleanup: 43`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.18
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.00072
  * `Imports (Out-Degree: 12):` bufio, bytes, flate, gzip, context, rand, tls, errors...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `src/regexp/syntax/parse.go` (GO | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.425)
- **Top Global Matches:** file_cluster_6: 6.425, file_cluster_4: 7.672, file_cluster_15: 15.542
- **Magnitude:** 2118.86 | **LOC:** 2228 | **CtrlFlow:** 31.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **5**; blast radius 0.525; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.6%), Complexity Load (formerly Cognitive Load) (51.7%)
- **Documentation Coverage:** 29.1667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse` **(Many-Argument Workhorses)** (Impact: 124.7)
  * `factor` **(Compute Cores)** (Impact: 71.5)
    * *Intent:* // It returns a replacement list that reuses the same storage and // frees (passes to p.reuse) any r...
  * `parseEscape` **(Compute Cores)** (Impact: 56.6)
    * *Intent:* // parseEscape parses an escape sequence at the beginning of s // and returns the rune.
  * `parseClass` **(Compute Cores)** (Impact: 47.1)
    * *Intent:* // parseClass parses a character class at the beginning of s // and pushes it onto the parse stack.
  * `parseUnicodeClass` **(Many-Argument Workhorses)** (Impact: 45.2)
    * *Intent:* // parseUnicodeClass parses a leading Unicode character class like \p{Han} // from the beginning of ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Danger:* 1 instances
* *Amplified Cascading Flux:* 340 instances
* *Process Exit, Eval & Shell Execution (weighted view):* 3
* *State Mutation (weighted view):* 1037
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 398`, Structural Keywords (return/def/void/export) `structural_boundaries: 256`, Calls & Signatures With Arguments `args: 66`, Function Declarations `func_start: 66`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, Process Exit, Eval & Shell Execution `high_risk_execution: 4`, State Mutation `state_mutation: 357`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 40`, Imports & Includes `import: 1`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 25`, Documentation Blocks `doc: 56`, Immutability (const/readonly/final) `immutability_locks: 7`, Resource Cleanup (close/free/dispose) `cleanup: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.525
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.000326
  * `Imports (Out-Degree: 1):` sort, strings, sync, unicode, utf8
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `src/simd/archsimd/_gen/unify/value_test.go` (GO) | Magnitude: 12.1 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 14), Pointers & Addressing (pointers: 4), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3)
- `src/iter/pull_test.go` (GO) | Magnitude: 260.58 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 370), Branches & Conditionals (branch: 68), Test Assertions (test: 59), Structural Keywords (return/def/void/export) (structural_boundaries: 40)
- `src/crypto/internal/fips140/ssh/kdf.go` (GO) | Magnitude: 0.32 | Delta: **0.036** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 6), State Mutation (state_mutation: 6), Variable Declarations (core_var_decl: 6)
- `src/crypto/internal/fips140/ecdsa/hmacdrbg.go` (GO) | Magnitude: 0.87 | Delta: **0.103** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 90), State Mutation (state_mutation: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Branches & Conditionals (branch: 12)
- `src/internal/bytealg/bytealg.go` (GO) | Magnitude: 120.46 | Delta: **0.161** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 72), State Mutation (state_mutation: 30), Explicit Casts & Conversions (explicit_casts: 18), Variable Declarations (core_var_decl: 15)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `src/runtime/secret/alloc_test.go` (GO) | Magnitude: 11.42 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 21), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Branches & Conditionals (branch: 3), Pointers & Addressing (pointers: 3)
- `src/math/big/escape_test.go` (GO) | Magnitude: 22.66 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 34), Branches & Conditionals (branch: 7), Test Assertions (test: 7), Explicit Casts & Conversions (explicit_casts: 6)
- `src/internal/poll/read_test.go` (GO) | Magnitude: 39.38 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 47), Branches & Conditionals (branch: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 9), State Mutation (state_mutation: 5)
- `src/time/sleep_test.go` (GO) | Magnitude: 881.5 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 772), Branches & Conditionals (branch: 155), Structural Keywords (return/def/void/export) (structural_boundaries: 99), State Mutation (state_mutation: 93)
- `src/internal/runtime/cgroup/cgroup_test.go` (GO) | Magnitude: 123.16 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 543), Branches & Conditionals (branch: 33), Test Assertions (test: 33), Structural Keywords (return/def/void/export) (structural_boundaries: 23)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `src/crypto/internal/fips140/fips140.go` (GO) | Magnitude: 0.35 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 33), Branches & Conditionals (branch: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 9), Public / Exported Surface (api: 7)
- `src/runtime/runtime2.go` (GO) | Magnitude: 90.38 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 560), Global State (globals: 110), Pointers & Addressing (pointers: 94), Structural Keywords (return/def/void/export) (structural_boundaries: 80)
- `src/net/nss.go` (GO) | Magnitude: 160.38 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 168), Structural Keywords (return/def/void/export) (structural_boundaries: 46), Branches & Conditionals (branch: 32), State Mutation (state_mutation: 31)
- `src/cmd/compile/internal/ssa/biasedsparsemap.go` (GO) | Magnitude: 44.84 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 54), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Explicit Casts & Conversions (explicit_casts: 14), Branches & Conditionals (branch: 13)
- `src/os/exec.go` (GO) | Magnitude: 115.76 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 131), Structural Keywords (return/def/void/export) (structural_boundaries: 40), Pointers & Addressing (pointers: 32), Public / Exported Surface (api: 31)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `test/literal.go` (GO) | Magnitude: 17.2 | Delta: **0.008** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 177), Variable Declarations (core_var_decl: 97), snake_case Names (design_snake_case: 95), Branches & Conditionals (branch: 3)
- `src/runtime/race/testdata/io_test.go` (GO) | Magnitude: 0.05 | Delta: **0.009** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 58), Structural Keywords (return/def/void/export) (structural_boundaries: 8), State Mutation (state_mutation: 8), Branches & Conditionals (branch: 6)
- `src/os/signal/signal_plan9_test.go` (GO) | Magnitude: 131.06 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 110), Branches & Conditionals (branch: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Processes, IPC & RPC (ipc_rpc_bridges: 17)
- `src/crypto/internal/entropy/v1.0.0/sha384.go` (GO) | Magnitude: 0.72 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 176), Bitwise Operations (bitwise_ops: 39), State Mutation (state_mutation: 30), Explicit Casts & Conversions (explicit_casts: 27)
- `src/text/template/multi_test.go` (GO) | Magnitude: 237.7 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 350), Test Assertions (test: 75), Branches & Conditionals (branch: 71), Defensive Checks (assert/try/guards) (safety: 33)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `src/plugin/plugin_test.go` (GO) | Magnitude: 2.74 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Tab Indentation (indent_tabs: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `test/fixedbugs/issue60945.dir/a.go` (GO) | Magnitude: 6.64 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 4), Function Declarations (func_start: 4), Tab Indentation (indent_tabs: 4)
- `src/cmd/compile/internal/typecheck/export.go` (GO) | Magnitude: 11.56 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 14), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3), Private Scope (private/static/_name) (encapsulation: 3)
- `src/internal/syscall/unix/faccessat_bsd.go` (GO) | Magnitude: 7.62 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Pointers & Addressing (pointers: 5), Explicit Casts & Conversions (explicit_casts: 5)
- `src/runtime/valgrind.go` (GO) | Magnitude: 35.42 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 41), Tab Indentation (indent_tabs: 24), Global State (globals: 14), Explicit Casts & Conversions (explicit_casts: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `test/unsafebuiltins.go` (GO) | Magnitude: 7.58 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 54), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 28), Pointers & Addressing (pointers: 19), Variable Declarations (core_var_decl: 19)
- `test/fixedbugs/bug462.go` (GO) | Magnitude: 2.42 | Delta: **0.094** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Tab Indentation (indent_tabs: 4), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 2), Variable Declarations (core_var_decl: 2)
- `src/internal/types/testdata/spec/range.go` (GO) | Magnitude: 0.11 | Delta: **0.132** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 133), Structural Keywords (return/def/void/export) (structural_boundaries: 64), Branches & Conditionals (branch: 54), Variable Declarations (core_var_decl: 44)
- `src/internal/types/testdata/fixedbugs/issue51525.go` (GO) | Magnitude: 0.0 | Delta: **0.17** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 3), Variable Declarations (core_var_decl: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `src/internal/syscall/windows/nonblocking_windows.go` (GO) | Magnitude: 4.44 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Pointers & Addressing (pointers: 3), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 2)
- `src/io/fs/stat.go` (GO) | Magnitude: 9.12 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 11), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Public / Exported Surface (api: 3), Branches & Conditionals (branch: 2)
- `src/internal/poll/sockopt.go` (GO) | Magnitude: 21.3 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Processes, IPC & RPC (ipc_rpc_bridges: 5), Branches & Conditionals (branch: 4)
- `src/crypto/internal/fips140/tls13/tls13.go` (GO) | Magnitude: 0.85 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 73), Structural Keywords (return/def/void/export) (structural_boundaries: 28), Pointers & Addressing (pointers: 23), Public / Exported Surface (api: 19)
- `src/math/exp_s390x.s` (ASSEMBLY) | Magnitude: 26.42 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 129), Tab Indentation (indent_tabs: 111), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Function Declarations (func_start: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `src/runtime/cgocheck.go` (GO) | Magnitude: 106.12 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 85), Branches & Conditionals (branch: 23), Pointers & Addressing (pointers: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 16)
- `src/cmd/cgo/internal/test/issue4339.c` (C) | Magnitude: 4.24 | Delta: **0.034** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Commented-Out Code (dead_code: 3), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2)
- `src/cmd/cgo/internal/test/callback.go` (GO) | Magnitude: 1567.96 | Delta: **0.12** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Private Scope (private/static/_name) (encapsulation: 1276), Calls & Signatures With Arguments (args: 1271), Function Declarations (func_start: 1271), Tab Indentation (indent_tabs: 396)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `src/syscall/export_bsd_test.go` (GO) | Magnitude: 7.26 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Pointers & Addressing (pointers: 4), Calls & Signatures With Arguments (args: 2)
- `test/fixedbugs/issue26153.go` (GO) | Magnitude: 11.92 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 10), Pointers & Addressing (pointers: 3), Branches & Conditionals (branch: 2), Calls & Signatures With Arguments (args: 2)
- `src/sync/runtime.go` (GO) | Magnitude: 33.66 | Delta: **0.006** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 13), Function Declarations (func_start: 13), Private Scope (private/static/_name) (encapsulation: 13), Public / Exported Surface (api: 12)
- `src/cmd/cgo/internal/testgodefs/testdata/issue37479.go` (GO) | Magnitude: 0.01 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 5), Decorators, Annotations & Attributes (decorators: 1), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 1), Imports & Includes (import: 1)
- `src/cmd/cgo/internal/test/issue30527/b.go` (GO) | Magnitude: 17.12 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Public / Exported Surface (api: 3), Global State (globals: 3), Tab Indentation (indent_tabs: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `src/crypto/sha256/example_test.go` (GO) | Magnitude: 0.1 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Calls & Signatures With Arguments (args: 3), Function Declarations (func_start: 3)
- `test/fixedbugs/bug417.go` (GO) | Magnitude: 19.4 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 21), Tab Indentation (indent_tabs: 13), Public / Exported Surface (api: 4), Class / Struct Declarations (class_start: 3)
- `src/html/example_test.go` (GO) | Magnitude: 4.66 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2)
- `test/fixedbugs/issue18419.dir/test.go` (GO) | Magnitude: 3.82 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2), Public / Exported Surface (api: 1)
- `test/fixedbugs/issue9036.go` (GO) | Magnitude: 4.76 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 9), Global State (globals: 6), Print / Console Output (debug_prints: 6), Variable Declarations (core_var_decl: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `src/runtime/netpoll.go` (GO) | Magnitude: 481.36 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 415), Branches & Conditionals (branch: 88), State Mutation (state_mutation: 73), Pointers & Addressing (pointers: 67)
- `src/runtime/proc_test.go` (GO) | Magnitude: 1315.9 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1023), Branches & Conditionals (branch: 234), Structural Keywords (return/def/void/export) (structural_boundaries: 159), State Mutation (state_mutation: 140)
- `src/crypto/x509/oid_test.go` (GO) | Magnitude: 1.54 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 296), Branches & Conditionals (branch: 45), Test Assertions (test: 38), Structural Keywords (return/def/void/export) (structural_boundaries: 31)
- `src/cmd/compile/internal/rttype/rttype.go` (GO) | Magnitude: 214.44 | Delta: **0.025** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 207), Branches & Conditionals (branch: 54), Public / Exported Surface (api: 54), Structural Keywords (return/def/void/export) (structural_boundaries: 37)
- `test/devirtualization.go` (GO) | Magnitude: 532.52 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1055), Variable Declarations (core_var_decl: 269), Short Names (design_short_vars: 244), Pointers & Addressing (pointers: 242)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `test/typeparam/issue45722.go` (GO) | Magnitude: 12.98 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 15), Branches & Conditionals (branch: 4), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Calls & Signatures With Arguments (args: 3)
- `test/fixedbugs/issue71184.go` (GO) | Magnitude: 2.36 | Delta: **0.127** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Generics & Type Parameters (generics: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2), Calls & Signatures With Arguments (args: 2), Function Declarations (func_start: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `src/crypto/x509/x509.go` (GO) | Magnitude: 14.87 | Delta: **0.084** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1471), Structural Keywords (return/def/void/export) (structural_boundaries: 325), Branches & Conditionals (branch: 277), Public / Exported Surface (api: 234)
- `src/cmd/compile/internal/types2/decl.go` (GO) | Magnitude: 510.74 | Delta: **0.129** (centroid distance) | Secondary Pull: `file_cluster_8`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 499), Branches & Conditionals (branch: 126), State Mutation (state_mutation: 64), Structural Keywords (return/def/void/export) (structural_boundaries: 56)
- `src/internal/types/testdata/spec/range_int.go` (GO) | Magnitude: 0.09 | Delta: **0.152** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 140), Structural Keywords (return/def/void/export) (structural_boundaries: 56), Branches & Conditionals (branch: 54), Variable Declarations (core_var_decl: 44)
- `src/syscall/syscall_unix_test.go` (GO) | Magnitude: 147.86 | Delta: **0.166** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 254), Branches & Conditionals (branch: 44), Processes, IPC & RPC (ipc_rpc_bridges: 40), Test Assertions (test: 33)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `test/typeparam/issue48185a.dir/p_test.go` (GO) | Magnitude: 1.2 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1)
- `test/fixedbugs/issue11945.go` (GO) | Magnitude: 8.44 | Delta: **0.042** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 43), Global State (globals: 29), Variable Declarations (core_var_decl: 29), snake_case Names (design_snake_case: 25)
- `src/internal/types/testdata/check/decls2/decls2b.go` (GO) | Magnitude: 0.02 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 18), Function Declarations (func_start: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Tab Indentation (indent_tabs: 11)
- `test/fixedbugs/issue5244.go` (GO) | Magnitude: 1.2 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 3), Global State (globals: 3), Variable Declarations (core_var_decl: 3), Short Names (design_short_vars: 3)
- `test/blank1.go` (GO) | Magnitude: 2.86 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 4), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 3), Space Indentation (indent_spaces: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_8
- `src/crypto/tls/handshake_server_tls13.go` (GO) | Magnitude: 5.78 | Delta: **0.158** (centroid distance) | Secondary Pull: `file_cluster_3`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 858), Branches & Conditionals (branch: 189), Structural Keywords (return/def/void/export) (structural_boundaries: 182), State Mutation (state_mutation: 78)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `src/net/pipe_test.go` (GO) | Magnitude: 17.7 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 33), Test Assertions (test: 8), Branches & Conditionals (branch: 6), Structural Keywords (return/def/void/export) (structural_boundaries: 3)
- `src/cmd/compile/internal/x86/ggen.go` (GO) | Magnitude: 56.6 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 33), State Mutation (state_mutation: 15), Variable Declarations (core_var_decl: 8), snake_case Names (design_snake_case: 8)
- `src/cmd/compile/internal/walk/closure.go` (GO) | Magnitude: 103.74 | Delta: **0.016** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 114), State Mutation (state_mutation: 24), Branches & Conditionals (branch: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 11)
- `src/net/port_unix.go` (GO) | Magnitude: 31.44 | Delta: **0.017** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 34), Branches & Conditionals (branch: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 8), State Mutation (state_mutation: 5)
- `src/internal/goexperiment/mkconsts.go` (GO) | Magnitude: 20.7 | Delta: **0.018** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 43), Branches & Conditionals (branch: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 7), Process Exit, Eval & Shell Execution (high_risk_execution: 5)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `src/cmd/compile/internal/ssa/prove.go` -> Churn: **100.0%** | Cog Load: 77.0016% | Debt: 12.005%
- `src/cmd/link/link_test.go` -> Churn: **85.31%** | Cog Load: 46.3215% | Debt: 60.4219%
- `src/cmd/link/internal/ld/data.go` -> Churn: **82.48%** | Cog Load: 84.4627% | Debt: 34.7584%
- `src/net/http/internal/http2/server_test.go` -> Churn: **82.29%** | Cog Load: 24.2774% | Debt: 93.1008%
- `src/net/http/internal/http2/transport_test.go` -> Churn: **79.42%** | Cog Load: 29.9194% | Debt: 95.7015%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `src/reflect/all_test.go` -> **Keith Randall** (100.0% isolated ownership) | Magnitude: 3685.36
- `src/cmd/cgo/gcc.go` -> **Ian Lance Taylor** (100.0% isolated ownership) | Magnitude: 2814.78
- `src/cmd/compile/internal/syntax/parser.go` -> **Robert Griesemer** (100.0% isolated ownership) | Magnitude: 2416.18
- `src/math/all_test.go` -> **Meng Zhuo** (100.0% isolated ownership) | Magnitude: 2411.48
- `src/cmd/compile/internal/ppc64/ssa.go` -> **Keith Randall** (100.0% isolated ownership) | Magnitude: 2404.02

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `src/runtime/proc.go` -> **Severity: 0.005** (Bridge: 0.0 * Flux: 99.9984%)
- `src/cmd/compile/internal/ssa/func.go` -> **Severity: 0.003** (Bridge: 0.0 * Flux: 100.0%)
- `src/cmd/compile/internal/ssa/rewrite.go` -> **Severity: 0.002** (Bridge: 0.0 * Flux: 99.0164%)
- `src/cmd/compile/internal/ssagen/abi.go` -> **Severity: 0.002** (Bridge: 0.0 * Flux: 100.0%)
- `src/cmd/compile/internal/ssagen/ssa.go` -> **Severity: 0.002** (Bridge: 0.0 * Flux: 99.9998%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `src/cmd/internal/src/pos.go` -> **Severity: 0.931** (Embedded: 0.0158 * Error Risk: 58.8184%)
- `src/cmd/compile/internal/base/base.go` -> **Severity: 0.891** (Embedded: 0.0148 * Error Risk: 60.4167%)
- `src/cmd/internal/objabi/autotype.go` -> **Severity: 0.834** (Embedded: 0.0165 * Error Risk: 50.5714%)
- `src/cmd/compile/internal/base/print.go` -> **Severity: 0.822** (Embedded: 0.0138 * Error Risk: 59.5844%)
- `src/cmd/compile/internal/types/size.go` -> **Severity: 0.816** (Embedded: 0.0106 * Error Risk: 76.8384%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `test/fixedbugs/bug148.go` -> **Severity: 944.3** (Blast Radius: 9.443 * Doc Risk: 100.0%)
- `src/runtime/testdata/testprogcgo/main.go` -> **Severity: 565.2** (Blast Radius: 5.652 * Doc Risk: 100.0%)
- `src/runtime/testdata/testprogcgo/sigfwd.go` -> **Severity: 431.4** (Blast Radius: 4.314 * Doc Risk: 100.0%)
- `src/net/parse.go` -> **Severity: 253.0** (Blast Radius: 7.59 * Doc Risk: 33.3333%)
- `src/cmd/compile/internal/base/base.go` -> **Severity: 219.3** (Blast Radius: 2.193 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 7440 literal sites + 217 sites through wrappers = 7657
- **`panics_and_aborts`:** 19573 literal sites + 295 sites through wrappers = 19868

- `Printf` (function, debug_prints, primitive): 43 call sites in 1 files -- `src/cmd/vet/testdata/print/print.go`
- `ppanic` (function, panics_and_aborts, primitive): 28 call sites in 1 files -- `test/closure3.dir/main.go`
- `trace` (function, debug_prints, primitive): 21 call sites in 1 files -- `src/math/big/natmul.go`
- `bad` (function, debug_prints, primitive): 16 call sites in 1 files -- `src/regexp/testdata/testregex.c`
- `bad` (function, panics_and_aborts, primitive): 16 call sites in 1 files -- `src/regexp/testdata/testregex.c`
- `main` (function, debug_prints, primitive): 14 call sites in 1 files -- `src/cmd/go/go_test.go`
- `alarm` (function, panics_and_aborts, primitive): 13 call sites in 1 files -- `src/go/doc/testdata/testing.go`
- `min` (function, panics_and_aborts, primitive): 11 call sites in 1 files -- `src/internal/types/testdata/examples/inference.go`
- `unreachable` (function, panics_and_aborts, primitive): 11 call sites in 1 files -- `test/chan/select3.go`
- `noCompiler` (function, panics_and_aborts, primitive): 10 call sites in 1 files -- `src/cmd/go/internal/work/exec.go`
- `die` (function, debug_prints, primitive): 9 call sites in 1 files -- `src/cmd/cgo/internal/testcarchive/testdata/main2.c`
- `die` (function, panics_and_aborts, primitive): 9 call sites in 1 files -- `src/cmd/cgo/internal/testcarchive/testdata/main2.c`
*(+187 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 260122 call pairs -- scoped 38.4%, unique 0.0%, ambiguous 22.9%, external 38.6%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| go | 258647 | 38.6% | 0.0% | 23.0% | 38.4% |
| c | 698 | 11.9% | 1.1% | 3.4% | 83.5% |
| assembly | 283 | 0.0% | 0.0% | 1.1% | 98.9% |
| javascript | 177 | 24.3% | 0.0% | 1.1% | 74.6% |
| python | 166 | 19.9% | 0.0% | 3.6% | 76.5% |
| shell | 118 | 7.6% | 0.0% | 0.0% | 92.4% |
| perl | 17 | 11.8% | 0.0% | 0.0% | 88.2% |
| html | 13 | 0.0% | 0.0% | 0.0% | 100.0% |
| objective-c | 2 | 0.0% | 0.0% | 0.0% | 100.0% |
| cpp | 1 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 8765 source files by call graph, 25 headers by include count, 3461 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `src/os/exec/exec.go` | 226 (+25 possible) | 447 | 208 |
| `src/testing/testing.go` | 186 (+795 possible) | 467 | 647 |
| `src/testing/benchmark.go` | 142 (+91 possible) | 413 | 126 |
| `src/cmd/compile/internal/types/type.go` | 124 (+25 possible) | 524 | 653 |
| `src/time/time.go` | 107 (+48 possible) | 205 | 322 |

| Header | Files that include it |
|---|---|
| `src/runtime/cgo/libcgo.h` | 17 |
| `src/runtime/cgo/libcgo_unix.h` | 4 |
| `src/cmd/cgo/internal/swig/testdata/callback/main.h` | 1 |
| `src/cmd/cgo/internal/testlife/testdata/life.h` | 1 |
| `src/cmd/cgo/internal/testplugin/testdata/issue25756/plugin/life.h` | 1 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| golang.org/x/net | 32 | 40 | 0 |
| golang.org/x/crypto | 14 | 18 | 0 |
| gopkg.in/yaml.v3 | 6 | 6 | 0 |
| golang.org/x/arch | 2 | 8 | 0 |
| golang.org/x/sync | 2 | 2 | 0 |
| golang.org/x/term | 2 | 2 | 0 |
| golang.org/x/time | 2 | 2 | 0 |
| issue44732.dir/foo | 2 | 2 | 0 |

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
