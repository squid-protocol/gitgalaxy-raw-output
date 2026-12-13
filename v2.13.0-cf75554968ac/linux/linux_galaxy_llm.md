# ARCHITECTURAL_BRIEF: linux
> INSTRUCTION: Deterministic Syntactic Analysis. Base architectural insights on Structural Magnitude, Extracted Signatures, and Risk overlays.

## 0. FORENSIC TRACEABILITY
| Metadata | Value |
|---|---|
| **Engine** | `GitGalaxy Scope vlatest (Delta Mode)` |
| **Git Remote** | `https://github.com/torvalds/linux.git` |
| **Zero-Dependency Mode** | `Inactive (Full Precision)` |
| **File Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `92c0b8a801d69bb0` · trained `2026-09-19T12:02:33+00:00` |
| **Repo Archetype Brain** | corpus `master_db_v2.9.0.db` @ `71f3d405a2d8` · trainer `2b0cd20` · engine `unknown` · contract `7f4885b42206d553` · trained `2026-09-19T12:02:41+00:00` |
| **Archetype Brains** | trained against engine v2.9.1 (44ffeb1e, 2026-09-19); last measured at engine 49cba5db on language-crucible@v1.7.0 |
| **Function archetypes** | **VALIDATED**, 98.4% agreement with trained state |
| **File archetypes** | **VALIDATED**, 98.7% agreement with trained state |
| **Composition (file)** | **DEGRADED**, 97.4% agreement with trained state -- engine changes since training relabelled 2.6% of crucible files (agreement 97.4%); composition_file inputs disagree with the function model's labels: never read ['Annotated & Test Methods', 'Stateful Encapsulated Methods'], never emitted ['Annotated Framework Methods', 'Tests & Verification'] -- those units drop out and those input columns are always 0.0 (retrain tracked in #4111) |
| **Composition (repo)** | **INVALID**, labels withheld -- not measurable on one corpus; inherits composition_file's measured state; composition_repo reads the composition_file brain labels by name, but none of its 20 inputs (e.g. 'Static: Literature & Documentation') is a label the composition_file brain emits (e.g. 'Annotated Framework Methods Files') -- every input column is 0.0 (retrain tracked in #4111) |

## 1. EXECUTIVE SUMMARY
- **Scope:** 72691 analyzed artifact(s), 21413980 LOC.
- **Load-bearing artifact:** `tools/testing/selftests/bpf/progs/lru_bug.c` -- 17477 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `rust/syn/lib.rs` -- pulls in 255 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `kernel/bpf/verifier.c` at magnitude 23744.46 (structural weight, not risk).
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
| Total Artifacts | 93011 |
| Analyzed Artifacts (Scanned) | 72691 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 20320 |
| Total LOC | 21413980 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 78.2% |
| Dominant Lang | C |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5651 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.0857 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 13.8% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | n/a (not computed) | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 3567 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| C | 58763 | 20012509 | 80.8% |
| YAML | 4722 | 406803 | 6.5% |
| MAKEFILE | 2966 | 58903 | 4.1% |
| ASSEMBLY | 1341 | 240440 | 1.8% |
| SHELL | 1325 | 153407 | 1.8% |
| PLAINTEXT | 1148 | 3 | 1.6% |
| JSON | 963 | 298036 | 1.3% |
| CPP | 373 | 33033 | 0.5% |
| PYTHON | 368 | 76597 | 0.5% |
| RUST | 342 | 90514 | 0.5% |
| XML | 203 | 6 | 0.3% |
| PERL | 67 | 35248 | 0.1% |
| MARKDOWN | 65 | 0 | 0.1% |
| YACC | 20 | 7106 | 0.0% |
| CSV | 10 | 286 | 0.0% |
| BMS | 4 | 657 | 0.0% |
| CSS | 3 | 193 | 0.0% |
| HTML | 2 | 29 | 0.0% |
| M4 | 2 | 20 | 0.0% |
| PHP | 2 | 130 | 0.0% |
| RUBY | 1 | 25 | 0.0% |
| MATLAB | 1 | 35 | 0.0% |

## 4.1 SOURCE ENCODINGS
> 2 file(s) had no BOM, were not UTF-8 and matched no declared code page: decoded by a legacy guess (`--source-encoding` declares the real one).
| Encoding | Decode | Files |
|---|---|---|
| utf-8 | utf-8 | 72686 |
| unknown | unknown | 3 |
| cp1252 | cp1252-fallback | 2 |

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 30%, Large Core Modules (3) 27%, Data / Markup / Trivial 17%, Encapsulated Accessors Files 12%, Compute Cores Files 3%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 71475 | 98.3% |
| Unknown | 3 | 0.0% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 1210 | 1.7% |
| Static: Minified & Vendor Opaque Mass | 3 | 0.0% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 20320*

**Composition by Extension & Reason:**
- `.h`: 5437x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 39x Excluded (ignored directory: target), 32x Excluded (Machine-Generated Source Code Signature: 62 LOC)
- `no_extension`: 2749x Unsupported Format (.undeterminable), 1163x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 219x Unresolved Ambiguity (No Retainable Structure)
- `.rst`: 3674x Excluded (Unsupported Extension: '.rst'), 190x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 14x Excluded (ignored directory: docs)
- `.c`: 3630x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 73x Excluded (ignored directory: build), 69x Excluded (ignored directory: target)
- `.yaml`: 39x Zero-Density Threshold (LOC: 51, Signals: 0), 35x Zero-Density Threshold (LOC: 52, Signals: 0), 32x Zero-Density Threshold (LOC: 56, Signals: 0)
- `.dtso`: 268x Excluded (Unsupported Extension: '.dtso')
- `.pkt`: 158x Unsupported Format (.pkt)
- `.j2`: 149x Unsupported Format (.j2)
- `.cocci`: 76x Unsupported Format (.cocci)
- `.bconf`: 44x Unsupported Format (.bconf), 5x Excluded: Neighborhood Micro-Mass Limit Exceeded
- `.json`: 2x Excluded (Massive Static Asset Blob: 3447 LOC), 2x Excluded (Massive Static Asset Blob: 4954 LOC), 2x Excluded (Massive Static Asset Blob: 7627 LOC)
- `.litmus`: 35x Unsupported Format (.litmus), 12x Excluded (Unsupported Extension: '.litmus')
- `.s`: 29x Excluded (ignored directory: debug), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Excluded (Lexical Monotony: High structural repetition detected in 2063 LOC)
- `.boot`: 34x Unsupported Format (.boot)
- `.dot`: 22x Excluded (Unsupported Extension: '.dot'), 10x Unsupported Format (.dot), 1x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir)

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 26.0 | 5.6 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 99.8 | 38.7 | 53.6 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 9.2 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 22.4 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 12.0 | 0.4 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 0.4 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 47.3 | 22.3 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 100.0 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 16.8 | 0.1 | 0.0 | 0.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 100.0 | 0.9 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 51.7 | 75.9 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 41.4 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 80574 | 17528 | 3 | `drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_dcn4_calcs.c` |
| cleanup | 51143 | 11520 | 2 | `tools/testing/selftests/namespaces/ns_active_ref_test.c` |
| guards | 1128834 | 41200 | 40 | `drivers/pinctrl/pinctrl-ingenic.c` |
| danger | 99990 | 11581 | 2 | `tools/perf/arch/x86/tests/insn-x86-dat-src.c` |
| concurrency | 130573 | 10873 | 4 | `drivers/scsi/lpfc/lpfc_sli.c` |
| connectivity | 393855 | 43431 | 13 | `drivers/gpu/drm/amd/include/vega10_enum.h` |
| io | 84041 | 8315 | 1 | `drivers/scsi/arcmsr/arcmsr_hba.c` |
| crypto | 8 | 6 | 0 | `scripts/crypto/gen-fips-testvecs.py` |
| ipc | 27520 | 3317 | 0 | `drivers/staging/media/atomisp/pci/sh_css.c` |
| time | 928 | 342 | 0 | `tools/power/pm-graph/sleepgraph.py` |
| serialization | 486 | 140 | 0 | `tools/testing/selftests/net/forwarding/devlink_lib.sh` |
| regex | 7870 | 987 | 0 | `scripts/checkpatch.pl` |
| events | 5597 | 1829 | 0 | `tools/testing/selftests/filesystems/epoll/epoll_wakeup_test.c` |
| tests | 26143 | 1010 | 0 | `tools/testing/selftests/landlock/fs_test.c` |
| docs | 120835 | 12425 | 2 | `drivers/gpu/drm/amd/display/dmub/inc/dmub_cmd.h` |
| debt | 45275 | 10729 | 1 | `arch/powerpc/xmon/xmon.c` |
| mutation | 4806876 | 51137 | 173 | `drivers/gpu/drm/amd/include/navi10_enum.h` |
| dead_code | 88491 | 17914 | 3 | `arch/m68k/ifpsp060/src/fpsp.S` |
| credential | 155 | 52 | 0 | `Documentation/RCU/Design/Data-Structures/BigTreePreemptRCUBHdyntickCB.svg` |
| threat | 354 | 65 | 0 | `crypto/hkdf.c` |
| ml_ai | 16750 | 1447 | 0 | `drivers/comedi/drivers/ni_routing/ni_route_values/ni_mseries.c` |
| ui | 249 | 30 | 0 | `tools/net/sunrpc/xdrgen/generators/union.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **1.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `drivers/scsi/arcmsr/arcmsr_hba.c` (Hits: 305)
- `drivers/media/platform/samsung/s5p-mfc/s5p_mfc_opr_v6.c` (Hits: 262)
- `drivers/usb/gadget/udc/net2280.c` (Hits: 257)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **lru_bug.c** (`tools/testing/selftests/bpf/progs/lru_bug.c`) — 17477 inbound connections
2. **nonstdio.c** (`arch/powerpc/xmon/nonstdio.c`) — 17447 inbound connections
3. **stdlib.h** (`tools/include/nolibc/stdlib.h`) — 10309 inbound connections
4. **slub.c** (`mm/slub.c`) — 8522 inbound connections
5. **utprint.c** (`drivers/acpi/acpica/utprint.c`) — 7978 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **lib.rs** (`rust/syn/lib.rs`) — 255 outbound dependencies
2. **gaudi2_regs.h** (`drivers/accel/habanalabs/include/gaudi2/asic_reg/gaudi2_regs.h`) — 158 outbound dependencies
3. **verifier.c** (`tools/testing/selftests/bpf/prog_tests/verifier.c`) — 113 outbound dependencies
4. **intel_display.c** (`drivers/gpu/drm/i915/display/intel_display.c`) — 108 outbound dependencies
5. **fork.c** (`kernel/fork.c`) — 105 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `process` **(Many-Argument Workhorses)** (@ `scripts/checkpatch.pl`) -> Impact: **3163.4** | LOC: 5279
- `CalculatePrefetchSchedule` **(Many-Argument Workhorses)** (@ `drivers/gpu/drm/amd/display/dc/dml/dcn314/display_mode_vba_314.c`) -> Impact: **2460.4** | LOC: 1335
- `CalculatePrefetchSchedule` **(Many-Argument Workhorses)** (@ `drivers/gpu/drm/amd/display/dc/dml/dcn31/display_mode_vba_31.c`) -> Impact: **2460.3** | LOC: 1332
- `wm5110_readable_register` **(Many-Argument Workhorses)** (@ `drivers/mfd/wm5110-tables.c`) -> Impact: **2026.4** | LOC: 1142
- `cs47l85_16bit_readable_register` **(Many-Argument Workhorses)** (@ `drivers/mfd/cs47l85-tables.c`) -> Impact: **1796.6** | LOC: 1014
- `cs47l90_16bit_readable_register` **(Many-Argument Workhorses)** (@ `drivers/mfd/cs47l90-tables.c`) -> Impact: **1787.7** | LOC: 1009
- `calculate_bandwidth` **(Many-Argument Workhorses)** (@ `drivers/gpu/drm/amd/display/dc/basics/dce_calcs.c`) -> Impact: **1580.2** | LOC: 1964
- `wm5102_readable_register` **(Many-Argument Workhorses)** (@ `drivers/mfd/wm5102-tables.c`) -> Impact: **1479.2** | LOC: 832
- `wm5100_readable_register` **(Many-Argument Workhorses)** (@ `sound/soc/codecs/wm5100-tables.c`) -> Impact: **1372.0** | LOC: 767
- `cs47l92_16bit_readable_register` **(Many-Argument Workhorses)** (@ `drivers/mfd/cs47l92-tables.c`) -> Impact: **1283.4** | LOC: 726

*Function archetypes referenced above:*
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `sound/soc/codecs` | 698 | 219242.04 | 22.73% | 0.87% |
| `drivers/gpu/drm/amd/amdgpu` | 617 | 204489.06 | 29.28% | 12.34% |
| `drivers/scsi` | 172 | 141970.26 | 44.31% | 9.69% |
| `drivers/gpu/drm/radeon` | 197 | 120071.38 | 32.46% | 25.2% |
| `mm` | 147 | 112935.86 | 53.82% | 25.87% |
| `fs/btrfs` | 129 | 107756.24 | 37.35% | 16.76% |
| `drivers/hwmon` | 241 | 105255.44 | 57.6% | 14.96% |
| `drivers/gpu/drm/i915/display` | 343 | 103186.08 | 22.86% | 21.0% |
| `drivers/media/dvb-frontends` | 286 | 100508.26 | 31.65% | 4.24% |
| `drivers/media/i2c` | 185 | 89279.06 | 44.23% | 2.98% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `scripts/gdb/linux/mm.py` -> **100.0%** Exposure
- `tools/perf/scripts/python/stat-cpi.py` -> **100.0%** Exposure
- `arch/arm/kernel/reboot.c` -> **100.0%** Exposure
- `arch/arm/mach-omap2/prm2xxx_3xxx.c` -> **100.0%** Exposure
- `arch/m68k/mac/baboon.c` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `arch/arc/Makefile` -> **100.0%** Exposure
- `arch/arm/boot/compressed/Makefile` -> **100.0%** Exposure
- `arch/arm/boot/dts/Makefile` -> **100.0%** Exposure
- `arch/arm64/Makefile` -> **100.0%** Exposure
- `arch/arm64/boot/dts/Makefile` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `arch/m68k/ifpsp060/src/fpsp.S` -> **228** Orphaned Functions | **0** Duplicates
- `arch/m68k/ifpsp060/src/itest.S` -> **227** Orphaned Functions | **0** Duplicates
- `arch/sparc/kernel/ttable_64.S` -> **218** Orphaned Functions | **2** Duplicates
- `sound/pci/asihpi/hpifunc.c` -> **194** Orphaned Functions | **0** Duplicates
- `tools/testing/selftests/landlock/fs_test.c` -> **139** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `tools/testing/selftests/net/mptcp/diag.sh` -> **41.3994%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `310` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `376317` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `kernel/bpf/verifier.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.73)
- **Top Global Matches:** file_cluster_4: 7.73, file_cluster_6: 9.141, file_cluster_16: 13.795
- **Magnitude:** 23744.46 | **LOC:** 26244 | **CtrlFlow:** 28.4% | **Authorship Centralization:** 18.2%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **29**; blast radius 0.061; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.2%), Test Surface (formerly Verification) (80.0%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (75.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `check_mem_access` **(Many-Argument Workhorses)** (Impact: 392.8)
    * *Intent:* /* check whether memory at (regno + off) is accessible for t = (read | write) * if t==write, value_r...
  * `check_kfunc_args` **(Many-Argument Workhorses)** (Impact: 385.3)
  * `do_misc_fixups` **(Many-Argument Workhorses)** (Impact: 332.3)
    * *Intent:* /* Do various post-verification rewrites in a single program pass. * These rewrites simplify JIT and...
  * `check_map_func_compatibility` **(Many-Argument Workhorses)** (Impact: 316.6)
  * `check_helper_call` **(Many-Argument Workhorses)** (Impact: 292.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 3246 instances
* *Manual Memory Allocation (weighted view):* 2
* *State Mutation (weighted view):* 10205
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 4166`, Structural Keywords (return/def/void/export) `structural_boundaries: 5555`, Calls & Signatures With Arguments `args: 938`, Function Declarations `func_start: 670`, Class / Struct Declarations `class_start: 927`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 3713`, Commented-Out Code `dead_code: 4`, TODO / Stub Markers `planned_debt: 12`, FIXME / HACK Markers `fragile_debt: 4`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 35`, Imports & Includes `import: 29`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Locks & Synchronization `sync_locks: 8`, Immutability (const/readonly/final) `immutability_locks: 364`, Resource Cleanup (close/free/dispose) `cleanup: 20`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.061
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 49):` disasm.h, bpf-cgroup.h, bpf.h, bpf_lsm.h, bpf_mem_alloc.h, bpf_types.h, bpf_verifier.h, bsearch.h...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `net/wireless/nl80211.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.989)
- **Top Global Matches:** file_cluster_8: 8.989, file_cluster_6: 11.824, file_cluster_4: 19.683
- **Magnitude:** 18356.9 | **LOC:** 22051 | **CtrlFlow:** 25.4% | **Authorship Centralization:** 66.7%
- **Blast Radius:** changing it is visible to **23** in-repo importer(s); it depends on **22**; blast radius 0.02; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (85.5%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (69.0%)
- **Documentation Coverage:** 99.9103% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `nl80211_send_wiphy` **(Many-Argument Workhorses)** (Impact: 644.1)
  * `nl80211_send_station` **(Many-Argument Workhorses)** (Impact: 209.1)
  * `nl80211_parse_sched_scan` **(Many-Argument Workhorses)** (Impact: 184.7)
  * `nl80211_set_wiphy` **(Many-Argument Workhorses)** (Impact: 165.2)
  * `nl80211_msg_put_channel` **(Many-Argument Workhorses)** (Impact: 163.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 2292 instances
* *Manual Memory Allocation (weighted view):* 6
* *State Mutation (weighted view):* 7069
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3355`, Structural Keywords (return/def/void/export) `structural_boundaries: 4175`, Calls & Signatures With Arguments `args: 907`, Function Declarations `func_start: 363`, Class / Struct Declarations `class_start: 1091`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 20`, State Mutation `state_mutation: 2485`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 23`
* *Architecture:* Public / Exported Surface `api: 85`, Imports & Includes `import: 22`
* *Defense:* Documentation Blocks `doc: 1`, Test Assertions `test: 2`, Locks & Synchronization `sync_locks: 28`, Immutability (const/readonly/final) `immutability_locks: 202`, Resource Cleanup (close/free/dispose) `cleanup: 53`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.02
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 45):` core.h, err.h, etherdevice.h, ieee80211.h, if.h, if_ether.h, if_vlan.h, list.h...
  * `Imported By (In-Degree: 23):` (Excluded from Brief to save tokens)

### `drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_dcn4_calcs.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.047)
- **Top Global Matches:** file_cluster_8: 7.047, file_cluster_6: 15.101, file_cluster_3: 22.863
- **Magnitude:** 15336.44 | **LOC:** 13360 | **CtrlFlow:** 19.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **5**; blast radius 0.006; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (98.2%), Guard Balance (formerly Safety Score) (81.5%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dml_core_mode_support` **(Many-Argument Workhorses)** (Impact: 617.1)
  * `CalculateOutputLink` **(Many-Argument Workhorses)** (Impact: 464.1)
  * `CalculateDCCConfiguration` **(Many-Argument Workhorses)** (Impact: 428.6)
  * `CalculateBytePerPixelAndBlockSizes` **(Many-Argument Workhorses)** (Impact: 292.8)
  * `CalculateDETBufferSize` **(Many-Argument Workhorses)** (Impact: 264.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2089 instances
* *State Mutation (weighted view):* 8464
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1698`, Structural Keywords (return/def/void/export) `structural_boundaries: 926`, Calls & Signatures With Arguments `args: 237`, Function Declarations `func_start: 117`, Class / Struct Declarations `class_start: 137`
* *Risk/State:* State Mutation `state_mutation: 4286`, Commented-Out Code `dead_code: 32`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* Public / Exported Surface `api: 19`, Imports & Includes `import: 5`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 86`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.006
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 7):` dml2_core_dcn4_calcs.h, dml2_debug.h, dml2_internal_shared_types.h, dml_top_types.h, lib_float_math.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `drivers/video/fbdev/sis/init301.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.53)
- **Top Global Matches:** file_cluster_8: 7.53, file_cluster_6: 10.297, file_cluster_4: 18.663
- **Magnitude:** 15302.6 | **LOC:** 11380 | **CtrlFlow:** 36.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **3**; blast radius 0.007; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (95.5%), Guard Balance (formerly Safety Score) (83.6%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `SiS_GetLCDResInfo` **(Many-Argument Workhorses)** (Impact: 483.9)
  * `SiS_SetGroup1_LVDS` **(Many-Argument Workhorses)** (Impact: 452.6)
    * *Intent:* /* Setup panel link * This is used for LVDS, LCDA and Chrontel TV output * 300/LVDS+TV, 300/301B-DH,...
  * `SiS_SetGroup2` **(Many-Argument Workhorses)** (Impact: 452.5)
  * `SiS_GetCRT2Data301` **(Many-Argument Workhorses)** (Impact: 329.1)
  * `SiS_SetGroup1` **(Many-Argument Workhorses)** (Impact: 271.3)
    * *Intent:* /* Set Part 1 */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2466 instances
* *State Mutation (weighted view):* 7565
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3012`, Structural Keywords (return/def/void/export) `structural_boundaries: 932`, Calls & Signatures With Arguments `args: 1701`, Function Declarations `func_start: 163`
* *Risk/State:* State Mutation `state_mutation: 2633`, Commented-Out Code `dead_code: 20`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 7`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* Public / Exported Surface `api: 33`, Imports & Includes `import: 3`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 65`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.007
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 4):` init301.h, oem300.h, oem310.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `drivers/scsi/lpfc/lpfc_sli.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.995)
- **Top Global Matches:** file_cluster_6: 5.995, file_cluster_4: 9.718, file_cluster_8: 15.834
- **Magnitude:** 14750.74 | **LOC:** 22850 | **CtrlFlow:** 18.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **31**; blast radius 0.007; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.8%), Complexity Load (formerly Cognitive Load) (58.6%)
- **Documentation Coverage:** 10.4418% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `lpfc_sli_issue_mbox_s3` **(Many-Argument Workhorses)** (Impact: 167.5)
    * *Intent:* * If the mailbox is submitted in no_wait mode (not polling) the * function will submit the command a...
  * `lpfc_sli4_hba_setup` **(Many-Argument Workhorses)** (Impact: 167.2)
    * *Intent:* /** * lpfc_sli4_hba_setup - SLI4 device initialization PCI function * @phba: Pointer to HBA context ...
  * `lpfc_rq_create` **(Many-Argument Workhorses)** (Impact: 125.9)
    * *Intent:* * to the HBA. * * The @phba struct is used to send mailbox command to HBA. The @drq and @hrq * struc...
  * `lpfc_sli_iocb_cmd_type` **(Compute Cores)** (Impact: 115.3)
    * *Intent:* * lpfc_sli_iocb_cmd_type - Get the iocb type * @iocb_cmnd: iocb command code. * * This function is c...
  * `lpfc_cq_create_set` **(Many-Argument Workhorses)** (Impact: 114.3)
    * *Intent:* * described by @phba by sending a CREATE_CQ_SET mailbox command to the HBA. * * The @phba struct is ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 14 instances
* *Amplified Cascading Flux:* 2339 instances
* *Manual Memory Allocation (weighted view):* 7
* *State Mutation (weighted view):* 7683
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2341`, Structural Keywords (return/def/void/export) `structural_boundaries: 2602`, Calls & Signatures With Arguments `args: 495`, Function Declarations `func_start: 351`, Class / Struct Declarations `class_start: 688`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 65`, State Mutation `state_mutation: 3005`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 105`
* *Architecture:* File & Network I/O `io: 94`, Public / Exported Surface `api: 181`, Imports & Includes `import: 31`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 302`, Locks & Synchronization `sync_locks: 442`, Immutability (const/readonly/final) `immutability_locks: 1`, Resource Cleanup (close/free/dispose) `cleanup: 64`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.007
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 72):` set_memory.h, blkdev.h, crash_dump.h, delay.h, dmi.h, interrupt.h, lockdep.h, of.h...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `drivers/gpu/drm/amd/display/dc/dml2_0/display_mode_core.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 8.726)
- **Top Global Matches:** file_cluster_8: 8.726, file_cluster_3: 17.523, file_cluster_6: 20.031
- **Magnitude:** 12264.18 | **LOC:** 10346 | **CtrlFlow:** 20.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 0.007; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (93.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.5%)
- **Documentation Coverage:** 67.0886% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dml_core_mode_support` **(Many-Argument Workhorses)** (Impact: 753.0)
    * *Intent:* /// @brief The Mode Support function.
  * `CalculateDCCConfiguration` **(Many-Argument Workhorses)** (Impact: 416.7)
  * `CalculateOutputLink` **(Many-Argument Workhorses)** (Impact: 351.1)
  * `CalculateVMAndRowBytes` **(Many-Argument Workhorses)** (Impact: 315.7)
  * `dml_core_mode_programming` **(Many-Argument Workhorses)** (Impact: 313.2)
    * *Intent:* /// @brief This is the mode programming function. It is assumed the display cfg is support at the gi...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1679 instances
* *State Mutation (weighted view):* 6205
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1245`, Structural Keywords (return/def/void/export) `structural_boundaries: 710`, Calls & Signatures With Arguments `args: 299`, Function Declarations `func_start: 69`, Class / Struct Declarations `class_start: 157`
* *Risk/State:* State Mutation `state_mutation: 2847`, Commented-Out Code `dead_code: 13`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 4`
* *Defense:* Documentation Blocks `doc: 48`, Immutability (const/readonly/final) `immutability_locks: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.007
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 6):` display_mode_core.h, display_mode_lib_defines.h, display_mode_util.h, dml_assert.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `drivers/gpu/drm/amd/display/dc/dml/dcn314/display_mode_vba_314.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 9.069)
- **Top Global Matches:** file_cluster_3: 9.069, file_cluster_8: 16.736, file_cluster_6: 29.407
- **Magnitude:** 11690.56 | **LOC:** 7344 | **CtrlFlow:** 21.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **4**; blast radius 0.006; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (100.0%), Guard Balance (formerly Safety Score) (80.4%), Test Surface (formerly Verification) (80.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CalculatePrefetchSchedule` **(Many-Argument Workhorses)** (Impact: 2460.4)
  * `dml314_ModeSupportAndSystemConfigurationFull` **(Many-Argument Workhorses)** (Impact: 836.0)
  * `CalculateDCCConfiguration` **(Many-Argument Workhorses)** (Impact: 545.4)
  * `CalculateStutterEfficiency` **(Many-Argument Workhorses)** (Impact: 381.4)
  * `CalculateSwathAndDETConfiguration` **(Many-Argument Workhorses)** (Impact: 308.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1488 instances
* *State Mutation (weighted view):* 4725
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1018`, Structural Keywords (return/def/void/export) `structural_boundaries: 622`, Calls & Signatures With Arguments `args: 151`, Function Declarations `func_start: 37`, Class / Struct Declarations `class_start: 89`
* *Risk/State:* State Mutation `state_mutation: 1749`, Commented-Out Code `dead_code: 2`, TODO / Stub Markers `planned_debt: 7`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.006
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 6):` display_mode_lib.h, dml_inline_defs.h, dc.h, display_mode_vba_314.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `drivers/gpu/drm/amd/display/dc/dml/dcn31/display_mode_vba_31.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 10.096)
- **Top Global Matches:** file_cluster_3: 10.096, file_cluster_8: 15.239, file_cluster_6: 27.855
- **Magnitude:** 11346.92 | **LOC:** 7229 | **CtrlFlow:** 20.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **5**; blast radius 0.006; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (99.9%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `CalculatePrefetchSchedule` **(Many-Argument Workhorses)** (Impact: 2460.3)
  * `dml31_ModeSupportAndSystemConfigurationFull` **(Many-Argument Workhorses)** (Impact: 820.4)
  * `CalculateDCCConfiguration` **(Many-Argument Workhorses)** (Impact: 545.4)
  * `CalculateStutterEfficiency` **(Many-Argument Workhorses)** (Impact: 381.4)
  * `CalculateSwathAndDETConfiguration` **(Many-Argument Workhorses)** (Impact: 325.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1419 instances
* *State Mutation (weighted view):* 4514
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 968`, Structural Keywords (return/def/void/export) `structural_boundaries: 637`, Calls & Signatures With Arguments `args: 146`, Function Declarations `func_start: 36`, Class / Struct Declarations `class_start: 84`
* *Risk/State:* State Mutation `state_mutation: 1676`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 7`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 5`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.006
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 8):` display_mode_vba_30.h, display_mode_lib.h, dml_inline_defs.h, dc.h, display_mode_vba_31.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `arch/x86/kvm/x86.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.799)
- **Top Global Matches:** file_cluster_4: 6.799, file_cluster_16: 9.331, file_cluster_15: 10.622
- **Magnitude:** 10720.16 | **LOC:** 14497 | **CtrlFlow:** 23.6% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **25** in-repo importer(s); it depends on **66**; blast radius 0.021; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (94.7%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (70.7%)
- **Documentation Coverage:** 99.1982% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `kvm_set_msr_common` **(Many-Argument Workhorses)** (Impact: 272.8)
  * `kvm_arch_vcpu_ioctl` **(Many-Argument Workhorses)** (Impact: 243.9)
  * `kvm_get_msr_common` **(Many-Argument Workhorses)** (Impact: 217.7)
  * `kvm_vm_ioctl_check_extension` **(Compute Cores)** (Impact: 209.8)
  * `kvm_arch_vm_ioctl` **(Many-Argument Workhorses)** (Impact: 188.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1410 instances
* *State Mutation (weighted view):* 4496
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2042`, Structural Keywords (return/def/void/export) `structural_boundaries: 2799`, Calls & Signatures With Arguments `args: 845`, Function Declarations `func_start: 511`, Class / Struct Declarations `class_start: 302`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 9`, State Mutation `state_mutation: 1676`, TODO / Stub Markers `planned_debt: 5`, FIXME / HACK Markers `fragile_debt: 11`, Unreferenced Definitions `unreferenced_by_name: 61`
* *Architecture:* File & Network I/O `io: 64`, Public / Exported Surface `api: 191`, Imports & Includes `import: 67`
* *Defense:* Documentation Blocks `doc: 3`, Locks & Synchronization `sync_locks: 62`, Immutability (const/readonly/final) `immutability_locks: 30`, Resource Cleanup (close/free/dispose) `cleanup: 17`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.021
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 95):` debugreg.h, desc.h, div64.h, emulate_prefix.h, api.h, xcr.h, xstate.h, hypervisor.h...
  * `Imported By (In-Degree: 25):` (Excluded from Brief to save tokens)

### `drivers/accel/habanalabs/gaudi/gaudi_security.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.304)
- **Top Global Matches:** file_cluster_15: 7.304, file_cluster_2: 7.475, file_cluster_16: 8.139
- **Magnitude:** 10607.86 | **LOC:** 13080 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **2**; blast radius 0.006; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.2%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (50.0%)
- **Documentation Coverage:** 66.6667% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `gaudi_init_range_registers_hbw` **(Compute Cores)** (Impact: 10.2)
  * `gaudi_init_range_registers_lbw` **(I/O & Config Routines)** (Impact: 8.6)
  * `gaudi_init_dma_protection_bits` **(I/O & Config Routines)** (Impact: 5.3)
  * `gaudi_init_tpc_protection_bits` **(I/O & Config Routines)** (Impact: 5.3)
  * `gaudi_init_protection_bits` **(Stateful Encapsulated Methods)** (Impact: 5.1)
    * *Intent:* /** * gaudi_init_protection_bits - Initialize protection bits of specific registers * * @hdev: point...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 13 instances
* *State Mutation (weighted view):* 10319
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 20`, Function Declarations `func_start: 10`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 10293`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 2`
* *Defense:* Documentation Blocks `doc: 3`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.006
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 2):` gaudi_regs.h, gaudiP.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.551)
- **Top Global Matches:** file_cluster_6: 6.551, file_cluster_4: 12.427, file_cluster_8: 13.436
- **Magnitude:** 10347.08 | **LOC:** 13613 | **CtrlFlow:** 24.0% | **Authorship Centralization:** 28.6%
- **Blast Radius:** changing it is visible to **33** in-repo importer(s); it depends on **66**; blast radius 0.025; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (81.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (73.0%)
- **Documentation Coverage:** 84.949% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `amdgpu_dm_commit_planes` **(Many-Argument Workhorses)** (Impact: 186.1)
  * `amdgpu_dm_initialize_drm_device` **(Compute Cores)** (Impact: 183.2)
    * *Intent:* /* * In this architecture, the association * connector -> encoder -> crtc * id not really requried. ...
  * `amdgpu_dm_atomic_check` **(Many-Argument Workhorses)** (Impact: 157.2)
    * *Intent:* * * When validating the DC state, it's important that the right locks are * acquired. For full updat...
  * `dm_update_crtc_state` **(Many-Argument Workhorses)** (Impact: 146.6)
  * `amdgpu_dm_init` **(Compute Cores)** (Impact: 132.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 1498 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 4843
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1899`, Structural Keywords (return/def/void/export) `structural_boundaries: 2624`, Calls & Signatures With Arguments `args: 331`, Function Declarations `func_start: 250`, Class / Struct Declarations `class_start: 803`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 1847`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 46`, FIXME / HACK Markers `fragile_debt: 9`, Unreferenced Definitions `unreferenced_by_name: 10`
* *Architecture:* Public / Exported Surface `api: 29`, Imports & Includes `import: 66`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 6`, Documentation Blocks `doc: 38`, Locks & Synchronization `sync_locks: 101`, Immutability (const/readonly/final) `immutability_locks: 126`, Resource Cleanup (close/free/dispose) `cleanup: 42`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.025
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 166):` video.h, amd_shared.h, amdgpu.h, amdgpu_atombios.h, amdgpu_display.h, amdgpu_dm.h, amdgpu_dm_crtc.h, amdgpu_dm_debugfs.h...
  * `Imported By (In-Degree: 33):` (Excluded from Brief to save tokens)

### `drivers/scsi/lpfc/lpfc_init.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.003)
- **Top Global Matches:** file_cluster_4: 7.003, file_cluster_6: 7.427, file_cluster_16: 14.457
- **Magnitude:** 9785.68 | **LOC:** 15836 | **CtrlFlow:** 16.5% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **40**; blast radius 0.007; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (74.7%), Complexity Load (formerly Cognitive Load) (57.8%)
- **Documentation Coverage:** 10.3718% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `lpfc_get_hba_model_desc` **(Many-Argument Workhorses)** (Impact: 187.8)
    * *Intent:* /** * lpfc_get_hba_model_desc - Retrieve HBA device model name and description * @phba: pointer to l...
  * `lpfc_sli4_driver_resource_setup` **(Many-Argument Workhorses)** (Impact: 102.6)
    * *Intent:* /** * lpfc_sli4_driver_resource_setup - Setup drvr internal resources for SLI4 dev * @phba: pointer ...
  * `lpfc_sli4_read_config` **(Compute Cores)** (Impact: 91.3)
    * *Intent:* /** * lpfc_sli4_read_config - Get the config parameters. * @phba: pointer to lpfc hba data structure...
  * `lpfc_sli4_async_sli_evt` **(Many-Argument Workhorses)** (Impact: 86.9)
    * *Intent:* /** * lpfc_sli4_async_sli_evt - Process the asynchronous SLI link event * @phba: pointer to lpfc hba...
  * `lpfc_sli4_queue_setup` **(Many-Argument Workhorses)** (Impact: 83.7)
    * *Intent:* /** * lpfc_sli4_queue_setup - Set up all the SLI4 queues * @phba: pointer to lpfc hba data structure...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 1714 instances
* *Manual Memory Allocation (weighted view):* 4
* *State Mutation (weighted view):* 5631
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1544`, Structural Keywords (return/def/void/export) `structural_boundaries: 1631`, Calls & Signatures With Arguments `args: 446`, Function Declarations `func_start: 254`, Class / Struct Declarations `class_start: 309`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, State Mutation `state_mutation: 2203`, Unreferenced Definitions `unreferenced_by_name: 27`
* *Architecture:* File & Network I/O `io: 34`, Public / Exported Surface `api: 88`, Imports & Includes `import: 40`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Documentation Blocks `doc: 217`, Locks & Synchronization `sync_locks: 224`, Immutability (const/readonly/final) `immutability_locks: 17`, Resource Cleanup (close/free/dispose) `cleanup: 80`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.007
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 88):` bitops.h, blkdev.h, cpu.h, cpuhotplug.h, crash_dump.h, ctype.h, delay.h, dma-mapping.h...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `drivers/scsi/mpt3sas/mpt3sas_scsih.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.615)
- **Top Global Matches:** file_cluster_6: 5.615, file_cluster_4: 11.714, file_cluster_8: 13.405
- **Magnitude:** 9703.72 | **LOC:** 14171 | **CtrlFlow:** 20.4% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **13**; blast radius 0.007; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (71.2%), Complexity Load (formerly Cognitive Load) (58.6%)
- **Documentation Coverage:** 7.4627% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_scsih_io_done` **(Many-Argument Workhorses)** (Impact: 197.4)
    * *Intent:* /** * _scsih_io_done - scsi request callback * @ioc: per adapter object * @smid: system request mess...
  * `_scsih_probe` **(Many-Argument Workhorses)** (Impact: 152.7)
    * *Intent:* /** * _scsih_probe - attach and add scsi host * @pdev: PCI device struct * @id: pci device id * * Re...
  * `_scsih_scsi_ioc_info` **(Many-Argument Workhorses)** (Impact: 130.7)
    * *Intent:* /** * _scsih_scsi_ioc_info - translated non-successful SCSI_IO request * @ioc: per adapter object * ...
  * `_scsih_determine_disposition` **(Many-Argument Workhorses)** (Impact: 106.0)
    * *Intent:* /** * _scsih_determine_disposition - * @ioc: per adapter object * @transfer_packet: packet describin...
  * `mpt3sas_scsih_issue_tm` **(Many-Argument Workhorses)** (Impact: 103.5)
    * *Intent:* * @type: MPI2_SCSITASKMGMT_TASKTYPE__XXX (defined in mpi2_init.h) * @smid_task: smid assigned to the...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 4 instances
* *Amplified Cascading Flux:* 1463 instances
* *Manual Memory Allocation (weighted view):* 6
* *State Mutation (weighted view):* 4617
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1869`, Structural Keywords (return/def/void/export) `structural_boundaries: 1778`, Calls & Signatures With Arguments `args: 351`, Function Declarations `func_start: 239`, Class / Struct Declarations `class_start: 415`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 39`, State Mutation `state_mutation: 1691`, TODO / Stub Markers `planned_debt: 8`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 6`
* *Architecture:* Public / Exported Surface `api: 31`, Imports & Includes `import: 13`
* *Defense:* Documentation Blocks `doc: 222`, Locks & Synchronization `sync_locks: 222`, Immutability (const/readonly/final) `immutability_locks: 8`, Resource Cleanup (close/free/dispose) `cleanup: 36`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.007
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 50):` blkdev.h, delay.h, errno.h, init.h, interrupt.h, kernel.h, module.h, pci.h...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `drivers/media/dvb-frontends/drx39xyj/drxj.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.729)
- **Top Global Matches:** file_cluster_8: 7.729, file_cluster_3: 18.075, file_cluster_6: 19.058
- **Magnitude:** 9682.1 | **LOC:** 12392 | **CtrlFlow:** 18.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **12**; blast radius 0.006; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.7%), Complexity Load (formerly Cognitive Load) (66.2%)
- **Documentation Coverage:** 27.131% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `set_qam` **(Many-Argument Workhorses)** (Impact: 374.0)
    * *Intent:* /* * \fn int set_qam () * \brief Set QAM demod. * \param demod: instance of demod. * \param channel:...
  * `ctrl_set_cfg_mpeg_output` **(Many-Argument Workhorses)** (Impact: 285.8)
    * *Intent:* /*----------------------------------------------------------------------------*/ /* MPEG Output Conf...
  * `ctrl_set_oob` **(Many-Argument Workhorses)** (Impact: 168.7)
  * `ctrl_set_channel` **(Many-Argument Workhorses)** (Impact: 161.5)
    * *Intent:* ===========================================================================*/ /* * \fn int ctrl_set_...
  * `set_vsb` **(Many-Argument Workhorses)** (Impact: 133.8)
    * *Intent:* /* * \fn int set_vsb() * \brief Set 8VSB demod. * \param demod instance of demodulator. * \return in...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1818 instances
* *State Mutation (weighted view):* 5637
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1691`, Structural Keywords (return/def/void/export) `structural_boundaries: 1113`, Calls & Signatures With Arguments `args: 127`, Function Declarations `func_start: 99`, Class / Struct Declarations `class_start: 188`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 27`, State Mutation `state_mutation: 2001`, Commented-Out Code `dead_code: 16`, TODO / Stub Markers `planned_debt: 35`, FIXME / HACK Markers `fragile_debt: 2`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 12`
* *Defense:* Documentation Blocks `doc: 273`, Immutability (const/readonly/final) `immutability_locks: 31`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.006
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 17):` div64.h, drx39xxj.h, drx_driver_version.h, drxj.h, drxj_map.h, firmware.h, init.h, module.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `drivers/gpu/drm/amd/display/dc/dml/dcn30/display_mode_vba_30.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_3` (Centroid distance: 6.386)
- **Top Global Matches:** file_cluster_3: 6.386, file_cluster_8: 21.997, file_cluster_6: 34.879
- **Magnitude:** 9388.06 | **LOC:** 6360 | **CtrlFlow:** 22.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **4**; blast radius 0.008; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (82.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.9%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dml30_ModeSupportAndSystemConfigurationFull` **(Many-Argument Workhorses)** (Impact: 705.6)
  * `CalculatePrefetchSchedule` **(Many-Argument Workhorses)** (Impact: 625.1)
  * `CalculateDCCConfiguration` **(Many-Argument Workhorses)** (Impact: 542.5)
  * `CalculateSwathAndDETConfiguration` **(Many-Argument Workhorses)** (Impact: 309.3)
  * `CalculateVMAndRowBytes` **(Many-Argument Workhorses)** (Impact: 273.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1444 instances
* *State Mutation (weighted view):* 4556
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 936`, Structural Keywords (return/def/void/export) `structural_boundaries: 517`, Calls & Signatures With Arguments `args: 126`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 77`
* *Risk/State:* State Mutation `state_mutation: 1668`, Commented-Out Code `dead_code: 1`, TODO / Stub Markers `planned_debt: 3`, Unreferenced Definitions `unreferenced_by_name: 2`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 4`
* *Defense:* None
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.008
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 6):` display_mode_lib.h, dml_inline_defs.h, dc.h, display_mode_vba_30.h
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `net/mac80211/mlme.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 5.571)
- **Top Global Matches:** file_cluster_6: 5.571, file_cluster_4: 11.825, file_cluster_8: 13.201
- **Magnitude:** 9180.66 | **LOC:** 11229 | **CtrlFlow:** 21.1% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **14** in-repo importer(s); it depends on **19**; blast radius 0.01; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (76.7%), Guard Balance (formerly Safety Score) (74.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ieee80211_assoc_config_link` **(Many-Argument Workhorses)** (Impact: 310.4)
  * `ieee80211_determine_chan_mode` **(Many-Argument Workhorses)** (Impact: 157.0)
  * `ieee80211_determine_ap_chan` **(Many-Argument Workhorses)** (Impact: 154.0)
  * `ieee80211_mgd_assoc` **(Many-Argument Workhorses)** (Impact: 151.1)
  * `ieee80211_rx_mgmt_beacon` **(Many-Argument Workhorses)** (Impact: 146.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1375 instances
* *State Mutation (weighted view):* 4302
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1362`, Structural Keywords (return/def/void/export) `structural_boundaries: 2025`, Calls & Signatures With Arguments `args: 330`, Function Declarations `func_start: 182`, Class / Struct Declarations `class_start: 541`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 51`, State Mutation `state_mutation: 1552`, TODO / Stub Markers `planned_debt: 9`, FIXME / HACK Markers `fragile_debt: 5`, Unreferenced Definitions `unreferenced_by_name: 27`
* *Architecture:* Public / Exported Surface `api: 57`, Imports & Includes `import: 19`
* *Defense:* Locks & Synchronization `sync_locks: 64`, Immutability (const/readonly/final) `immutability_locks: 156`, Resource Cleanup (close/free/dispose) `cleanup: 25`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.01
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 58):` driver-ops.h, fils_aead.h, ieee80211_i.h, static_stub.h, led.h, crc32.h, delay.h, etherdevice.h...
  * `Imported By (In-Degree: 14):` (Excluded from Brief to save tokens)

### `drivers/gpu/drm/amd/display/dc/dml/dcn32/display_mode_vba_util_32.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 10.286)
- **Top Global Matches:** file_cluster_8: 10.286, file_cluster_3: 14.069, file_cluster_6: 22.755
- **Magnitude:** 9067.74 | **LOC:** 6351 | **CtrlFlow:** 19.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **4**; blast radius 0.006; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.1%), Complexity Load (formerly Cognitive Load) (75.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `dml32_CalculatePrefetchSchedule` **(Many-Argument Workhorses)** (Impact: 861.8)
  * `dml32_CalculateWatermarksMALLUseAndDRAMSpeedChangeSupport` **(Many-Argument Workhorses)** (Impact: 490.2)
  * `dml32_CalculateDCCConfiguration` **(Many-Argument Workhorses)** (Impact: 417.2)
  * `dml32_CalculateVMAndRowBytes` **(Many-Argument Workhorses)** (Impact: 376.5)
  * `dml32_CalculateOutputLink` **(Many-Argument Workhorses)** (Impact: 353.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1141 instances
* *State Mutation (weighted view):* 3615
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 848`, Structural Keywords (return/def/void/export) `structural_boundaries: 453`, Calls & Signatures With Arguments `args: 269`, Function Declarations `func_start: 50`, Class / Struct Declarations `class_start: 71`
* *Risk/State:* State Mutation `state_mutation: 1333`, Commented-Out Code `dead_code: 9`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 30`
* *Architecture:* Public / Exported Surface `api: 50`, Imports & Includes `import: 4`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 11`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.006
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 4):` display_mode_lib.h, dml_inline_defs.h, display_mode_vba_32.h, display_mode_vba_util_32.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `fs/smb/server/smb2pdu.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.838)
- **Top Global Matches:** file_cluster_6: 6.838, file_cluster_4: 12.607, file_cluster_8: 13.66
- **Magnitude:** 8867.36 | **LOC:** 9271 | **CtrlFlow:** 21.4% | **Authorship Centralization:** 33.3%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **35**; blast radius 0.006; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.4%)
- **Documentation Coverage:** 41.8259% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `smb2_open` **(Many-Argument Workhorses)** (Impact: 384.2)
    * *Intent:* /** * smb2_open() - handler for smb file open request * @work: smb work containing request buffer * ...
  * `smb2_lock` **(Compute Cores)** (Impact: 127.1)
    * *Intent:* /** * smb2_lock() - handler for smb2 file lock command * @work: smb work containing lock command buf...
  * `smb2_sess_setup` **(Compute Cores)** (Impact: 118.5)
  * `smb2_ioctl` **(Compute Cores)** (Impact: 116.3)
    * *Intent:* /** * smb2_ioctl() - handler for smb2 ioctl command * @work: smb work containing ioctl command buffe...
  * `smb2_populate_readdir_entry` **(Many-Argument Workhorses)** (Impact: 102.3)
    * *Intent:* /** * smb2_populate_readdir_entry() - encode directory entry in smb2 response * buffer * @conn: conn...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 1618 instances
* *Manual Memory Allocation (weighted view):* 4
* *State Mutation (weighted view):* 5251
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1382`, Structural Keywords (return/def/void/export) `structural_boundaries: 1544`, Calls & Signatures With Arguments `args: 413`, Function Declarations `func_start: 149`, Class / Struct Declarations `class_start: 406`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 59`, State Mutation `state_mutation: 2015`, TODO / Stub Markers `planned_debt: 8`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 39`
* *Architecture:* Public / Exported Surface `api: 49`, Imports & Includes `import: 35`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 52`, Locks & Synchronization `sync_locks: 50`, Immutability (const/readonly/final) `immutability_locks: 16`, Resource Cleanup (close/free/dispose) `cleanup: 42`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.006
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 82):` smb2status.h, smbdirect.h, asn1.h, auth.h, connection.h, utils.h, glob.h, ksmbd_work.h...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `drivers/md/md.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.258)
- **Top Global Matches:** file_cluster_4: 6.258, file_cluster_6: 8.647, file_cluster_16: 12.984
- **Magnitude:** 8807.16 | **LOC:** 10871 | **CtrlFlow:** 26.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **15** in-repo importer(s); it depends on **30**; blast radius 0.065; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (80.0%), Guard Balance (formerly Safety Score) (72.8%)
- **Documentation Coverage:** 99.4163% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `state_store` **(Many-Argument Workhorses)** (Impact: 156.4)
  * `md_ioctl` **(Many-Argument Workhorses)** (Impact: 143.9)
  * `super_1_load` **(Many-Argument Workhorses)** (Impact: 125.1)
  * `array_state_store` **(Many-Argument Workhorses)** (Impact: 120.5)
  * `super_1_validate` **(Many-Argument Workhorses)** (Impact: 120.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1181 instances
* *State Mutation (weighted view):* 3731
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1730`, Structural Keywords (return/def/void/export) `structural_boundaries: 1704`, Calls & Signatures With Arguments `args: 834`, Function Declarations `func_start: 314`, Class / Struct Declarations `class_start: 207`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 92`, State Mutation `state_mutation: 1369`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 11`
* *Architecture:* File & Network I/O `io: 8`, Public / Exported Surface `api: 73`, Imports & Includes `import: 30`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 2`, Locks & Synchronization `sync_locks: 140`, Immutability (const/readonly/final) `immutability_locks: 74`, Resource Cleanup (close/free/dispose) `cleanup: 14`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.065
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 79):` badblocks.h, blk-integrity.h, blkdev.h, compat.h, ctype.h, delay.h, file.h, fs.h...
  * `Imported By (In-Degree: 15):` (Excluded from Brief to save tokens)

### `net/netfilter/nf_tables_api.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 7.435)
- **Top Global Matches:** file_cluster_4: 7.435, file_cluster_16: 10.129, file_cluster_15: 11.458
- **Magnitude:** 8738.06 | **LOC:** 12192 | **CtrlFlow:** 19.1% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **61** in-repo importer(s); it depends on **18**; blast radius 0.033; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (73.4%), Historical Churn (predictive layer, promotion pending #2987) (formerly Churn) (72.8%)
- **Documentation Coverage:** 97.358% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `nft_add_set_elem` **(Many-Argument Workhorses)** (Impact: 297.9)
  * `nf_tables_newset` **(Many-Argument Workhorses)** (Impact: 183.2)
  * `nf_tables_commit` **(Many-Argument Workhorses)** (Impact: 131.7)
  * `nf_tables_newrule` **(Many-Argument Workhorses)** (Impact: 125.8)
  * `nf_tables_updchain` **(Many-Argument Workhorses)** (Impact: 120.9)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 1073 instances
* *Manual Memory Allocation (weighted view):* 4
* *State Mutation (weighted view):* 3309
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1601`, Structural Keywords (return/def/void/export) `structural_boundaries: 3019`, Calls & Signatures With Arguments `args: 495`, Function Declarations `func_start: 390`, Class / Struct Declarations `class_start: 748`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 17`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 1163`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 8`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 80`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 10`, Locks & Synchronization `sync_locks: 64`, Immutability (const/readonly/final) `immutability_locks: 551`, Resource Cleanup (close/free/dispose) `cleanup: 85`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.033
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 50):` audit.h, init.h, list.h, module.h, netfilter.h, nf_tables.h, nfnetlink.h, netfilter_ipv4.h...
  * `Imported By (In-Degree: 61):` (Excluded from Brief to save tokens)

### `net/core/filter.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.649)
- **Top Global Matches:** file_cluster_6: 6.649, file_cluster_4: 8.619, file_cluster_16: 16.225
- **Magnitude:** 8609.42 | **LOC:** 12589 | **CtrlFlow:** 22.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **115** in-repo importer(s); it depends on **69**; blast radius 0.157; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (69.8%), Guard Balance (formerly Safety Score) (66.8%)
- **Documentation Coverage:** 93.6842% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `bpf_convert_filter` **(Many-Argument Workhorses)** (Impact: 242.5)
    * *Intent:* * @new_len: pointer to store length of converted program * @seen_ld_abs: bool whether we've seen ld_...
  * `bpf_convert_ctx_access` **(Many-Argument Workhorses)** (Impact: 150.5)
  * `sock_addr_is_valid_access` **(Many-Argument Workhorses)** (Impact: 140.7)
  * `sock_ops_convert_ctx_access` **(Many-Argument Workhorses)** (Impact: 132.4)
  * `tc_cls_act_func_proto` **(Compute Cores)** (Impact: 114.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1091 instances
* *State Mutation (weighted view):* 3486
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 2043`, Structural Keywords (return/def/void/export) `structural_boundaries: 3849`, Calls & Signatures With Arguments `args: 1145`, Function Declarations `func_start: 266`, Class / Struct Declarations `class_start: 362`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 1304`, Commented-Out Code `dead_code: 4`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 23`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 50`, Imports & Includes `import: 69`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Documentation Blocks `doc: 12`, Locks & Synchronization `sync_locks: 14`, Immutability (const/readonly/final) `immutability_locks: 355`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.157
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 109):` dev.h, atomic.h, bpf.h, bpf_trace.h, bpf_verifier.h, btf.h, btf_ids.h, errno.h...
  * `Imported By (In-Degree: 115):` (Excluded from Brief to save tokens)

### `drivers/scsi/lpfc/lpfc_els.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.335)
- **Top Global Matches:** file_cluster_6: 6.335, file_cluster_4: 10.433, file_cluster_8: 15.633
- **Magnitude:** 8545.86 | **LOC:** 12562 | **CtrlFlow:** 17.8% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **10** in-repo importer(s); it depends on **23**; blast radius 0.007; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (76.0%), Complexity Load (formerly Cognitive Load) (64.9%)
- **Documentation Coverage:** 20.9845% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `lpfc_els_retry` **(Many-Argument Workhorses)** (Impact: 308.6)
    * *Intent:* * failed. The following ELS IOCBs use this function for retrying the command * when previously issue...
  * `lpfc_els_unsol_buffer` **(Many-Argument Workhorses)** (Impact: 213.1)
    * *Intent:* /** * lpfc_els_unsol_buffer - Process an unsolicited event data buffer * @phba: pointer to lpfc hba ...
  * `lpfc_cmpl_els_flogi` **(Many-Argument Workhorses)** (Impact: 125.0)
    * *Intent:* * retry has been made (either immediately or delayed with lpfc_els_retry() * returning 1), the comma...
  * `lpfc_prep_els_iocb` **(Many-Argument Workhorses)** (Impact: 110.0)
    * *Intent:* * and preparation routine that is used by all the discovery state machine * routines and the ELS com...
  * `lpfc_plogi_confirm_nport` **(Many-Argument Workhorses)** (Impact: 93.3)
    * *Intent:* * into, a new node shall be allocated (or activated). In either case, the * parameters of the @ndlp ...
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 1417 instances
* *Manual Memory Allocation (weighted view):* 0
* *State Mutation (weighted view):* 4653
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1247`, Structural Keywords (return/def/void/export) `structural_boundaries: 1438`, Calls & Signatures With Arguments `args: 466`, Function Declarations `func_start: 154`, Class / Struct Declarations `class_start: 407`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 64`, State Mutation `state_mutation: 1819`, TODO / Stub Markers `planned_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 24`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 58`, Imports & Includes `import: 23`
* *Defense:* Documentation Blocks `doc: 118`, Locks & Synchronization `sync_locks: 100`, Immutability (const/readonly/final) `immutability_locks: 8`, Resource Cleanup (close/free/dispose) `cleanup: 19`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.007
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 47):` blkdev.h, delay.h, interrupt.h, pci.h, slab.h, lpfc.h, lpfc_crtn.h, lpfc_debugfs.h...
  * `Imported By (In-Degree: 10):` (Excluded from Brief to save tokens)

### `kernel/events/core.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.981)
- **Top Global Matches:** file_cluster_16: 6.981, file_cluster_4: 8.211, file_cluster_15: 8.909
- **Magnitude:** 8276.86 | **LOC:** 15373 | **CtrlFlow:** 17.7% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **143** in-repo importer(s); it depends on **52**; blast radius 0.119; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (67.9%), Guard Balance (formerly Safety Score) (66.5%)
- **Documentation Coverage:** 98.7212% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `perf_event_alloc` **(Many-Argument Workhorses)** (Impact: 155.9)
    * *Intent:* /* * Allocate and initialize an event structure */
  * `perf_output_sample` **(Many-Argument Workhorses)** (Impact: 108.0)
  * `perf_event_parse_addr_filter` **(Many-Argument Workhorses)** (Impact: 77.8)
    * *Intent:* /* * Address filter string parser */
  * `perf_copy_attr` **(Many-Argument Workhorses)** (Impact: 73.8)
  * `_perf_ioctl` **(Many-Argument Workhorses)** (Impact: 59.5)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 3 instances
* *Amplified Cascading Flux:* 1067 instances
* *Manual Memory Allocation (weighted view):* 2
* *State Mutation (weighted view):* 3367
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1495`, Structural Keywords (return/def/void/export) `structural_boundaries: 2999`, Calls & Signatures With Arguments `args: 652`, Function Declarations `func_start: 559`, Class / Struct Declarations `class_start: 766`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 1233`, TODO / Stub Markers `planned_debt: 2`, FIXME / HACK Markers `fragile_debt: 9`, Unreferenced Definitions `unreferenced_by_name: 40`
* *Architecture:* File & Network I/O `io: 7`, Public / Exported Surface `api: 115`, Imports & Includes `import: 52`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 4`, Locks & Synchronization `sync_locks: 246`, Immutability (const/readonly/final) `immutability_locks: 57`, Resource Cleanup (close/free/dispose) `cleanup: 28`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 0.119
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 87):` irq_regs.h, internal.h, anon_inodes.h, bpf.h, buildid.h, cgroup.h, compat.h, cpu.h...
  * `Imported By (In-Degree: 143):` (Excluded from Brief to save tokens)

### `drivers/accel/habanalabs/gaudi2/gaudi2.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.895)
- **Top Global Matches:** file_cluster_4: 8.895, file_cluster_16: 9.774, file_cluster_15: 11.633
- **Magnitude:** 8260.48 | **LOC:** 12009 | **CtrlFlow:** 14.0% | **Authorship Centralization:** 50.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **13**; blast radius 0.006; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (72.7%), Complexity Load (formerly Cognitive Load) (66.7%)
- **Documentation Coverage:** 98.9189% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `gaudi2_handle_eqe` **(Many-Argument Workhorses)** (Impact: 343.0)
  * `event_id_to_engine_id` **(Compute Cores)** (Impact: 169.3)
  * `gaudi2_ack_module_razwi_event_handler` **(Many-Argument Workhorses)** (Impact: 83.6)
    * *Intent:* /* * This function handles RR(Range register) hit events. * raised be initiators not PSOC RAZWI. */
  * `gaudi2_handle_qman_err` **(Many-Argument Workhorses)** (Impact: 58.0)
  * `get_hmmu_base` **(Compute Cores)** (Impact: 54.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1374 instances
* *State Mutation (weighted view):* 4652
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1272`, Structural Keywords (return/def/void/export) `structural_boundaries: 1675`, Calls & Signatures With Arguments `args: 853`, Function Declarations `func_start: 306`, Class / Struct Declarations `class_start: 244`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 12`, State Mutation `state_mutation: 1904`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 4`
* *Architecture:* File & Network I/O `io: 2`, Public / Exported Surface `api: 19`, Imports & Includes `import: 13`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Documentation Blocks `doc: 4`, Locks & Synchronization `sync_locks: 14`, Immutability (const/readonly/final) `immutability_locks: 90`, Resource Cleanup (close/free/dispose) `cleanup: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.006
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 47):` gaudi2_arc_common_packets.h, gaudi2_async_ids_map_extended.h, gaudi2_packets.h, gaudi2_reg_map.h, gaudi2_special_blocks.h, mmu_general.h, mmu_v2_0.h, gaudi2P.h...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `drivers/md/raid5.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.289)
- **Top Global Matches:** file_cluster_6: 7.289, file_cluster_8: 11.794, file_cluster_4: 14.135
- **Magnitude:** 8113.54 | **LOC:** 9162 | **CtrlFlow:** 27.0% | **Authorship Centralization:** 100.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **18**; blast radius 0.006; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (77.8%), Guard Balance (formerly Safety Score) (75.1%)
- **Documentation Coverage:** 99.6063% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `handle_stripe` **(Compute Cores)** (Impact: 220.6)
  * `handle_stripe_dirtying` **(Many-Argument Workhorses)** (Impact: 178.4)
  * `analyse_stripe` **(Many-Argument Workhorses)** (Impact: 139.9)
    * *Intent:* /* * handle_stripe - do things to a stripe. * * We lock the stripe by setting STRIPE_ACTIVE and then...
  * `raid5_compute_sector` **(Many-Argument Workhorses)** (Impact: 130.1)
    * *Intent:* /* * Input: a 'big' sector number, * Output: index of the data and parity disk, and the sector # in ...
  * `reshape_request` **(Many-Argument Workhorses)** (Impact: 129.8)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 1 instances
* *Amplified Cascading Flux:* 1227 instances
* *Manual Memory Allocation (weighted view):* 2
* *State Mutation (weighted view):* 3799
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 1389`, Structural Keywords (return/def/void/export) `structural_boundaries: 1345`, Calls & Signatures With Arguments `args: 834`, Function Declarations `func_start: 187`, Class / Struct Declarations `class_start: 351`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 1345`, FIXME / HACK Markers `fragile_debt: 11`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 3`, Documentation Blocks `doc: 1`, Locks & Synchronization `sync_locks: 139`, Immutability (const/readonly/final) `immutability_locks: 14`, Resource Cleanup (close/free/dispose) `cleanup: 15`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.006
  * `Betweenness (structural):` n/a | `Closeness (structural):` n/a
  * `Imports (Out-Degree: 55):` async.h, async_tx.h, blkdev.h, cpu.h, kthread.h, list_sort.h, module.h, nodemask.h...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `rust/syn/lib.rs` (RUST) | Magnitude: 81.92 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Documentation Blocks (doc: 619), Space Indentation (indent_spaces: 130), Decorators, Annotations & Attributes (decorators: 121), Structural Keywords (return/def/void/export) (structural_boundaries: 87)
- `rust/proc-macro2/detection.rs` (RUST) | Magnitude: 19.7 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Variable Declarations (core_var_decl: 9), Calls & Signatures With Arguments (args: 6)
- `drivers/android/binder/process.rs` (RUST) | Magnitude: 907.1 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1262), Structural Keywords (return/def/void/export) (structural_boundaries: 394), Branches & Conditionals (branch: 234), Variable Declarations (core_var_decl: 179)
- `rust/kernel/alloc/layout.rs` (RUST) | Magnitude: 27.16 | Delta: **0.083** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Documentation Blocks (doc: 42), Space Indentation (indent_spaces: 41), Generics & Type Parameters (generics: 14), Public / Exported Surface (api: 10)
- `drivers/scsi/aic7xxx/aicasm/aicasm_macro_scan.l` (YACC) | Magnitude: 67.8 | Delta: **0.089** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 50), State Mutation (state_mutation: 17), Imports & Includes (import: 11), Branches & Conditionals (branch: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `tools/testing/selftests/bpf/prog_tests/uretprobe_stack.c` (C) | Magnitude: 0.1 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 85), Tab Indentation (indent_tabs: 69), Structural Keywords (return/def/void/export) (structural_boundaries: 31), Branches & Conditionals (branch: 16)
- `arch/powerpc/kernel/setup_32.c` (C) | Magnitude: 57.54 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 55), Imports & Includes (import: 43), Calls & Signatures With Arguments (args: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 21)
- `arch/x86/kernel/apic/init.c` (C) | Magnitude: 27.94 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 46), Pointers & Addressing (pointers: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Calls & Signatures With Arguments (args: 5)
- `tools/testing/memblock/tests/common.c` (C) | Magnitude: 0.11 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 91), Structural Keywords (return/def/void/export) (structural_boundaries: 37), State Mutation (state_mutation: 26), Calls & Signatures With Arguments (args: 19)
- `tools/testing/selftests/kvm/arm64/host_sve.c` (C) | Magnitude: 0.04 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 60), Structural Keywords (return/def/void/export) (structural_boundaries: 23), Branches & Conditionals (branch: 10), Pointers & Addressing (pointers: 9)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `drivers/acpi/acpica/dbhistry.c` (C) | Magnitude: 110.14 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 67), State Mutation (state_mutation: 23), Branches & Conditionals (branch: 16), Variable Declarations (core_var_decl: 14)
- `drivers/ata/pata_gayle.c` (C) | Magnitude: 99.5 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 99), Pointers & Addressing (pointers: 68), Structural Keywords (return/def/void/export) (structural_boundaries: 34), State Mutation (state_mutation: 31)
- `arch/s390/include/asm/cmpxchg.h` (C) | Magnitude: 167.02 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 151), Bitwise Operations (bitwise_ops: 38), State Mutation (state_mutation: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 30)
- `arch/xtensa/include/asm/pgalloc.h` (C) | Magnitude: 27.36 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Preprocessor Directives & Macros (macros: 7), Pointers & Addressing (pointers: 7)
- `arch/m68k/mac/psc.c` (C) | Magnitude: 70.14 | Delta: **0.005** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 61), Structural Keywords (return/def/void/export) (structural_boundaries: 20), Calls & Signatures With Arguments (args: 16), Variable Declarations (core_var_decl: 16)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `drivers/gpu/nova-core/nova_core.rs` (RUST) | Magnitude: 16.48 | Delta: **0.045** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 14), Space Indentation (indent_spaces: 6), Public / Exported Surface (api: 1), Documentation Blocks (doc: 1)
- `rust/kernel/jump_label.rs` (RUST) | Magnitude: 14.46 | Delta: **0.068** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 26), Documentation Blocks (doc: 21), Decorators, Annotations & Attributes (decorators: 9), Structural Keywords (return/def/void/export) (structural_boundaries: 5)
- `rust/syn/custom_keyword.rs` (RUST) | Magnitude: 34.12 | Delta: **0.07** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 103), Documentation Blocks (doc: 97), Decorators, Annotations & Attributes (decorators: 30), Structural Keywords (return/def/void/export) (structural_boundaries: 18)
- `Documentation/sphinx/templates/translations.html` (HTML) | Magnitude: 15.26 | Delta: **0.107** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Server Response Boundaries (ssr_boundaries: 7), Structural Keywords (return/def/void/export) (structural_boundaries: 3), Branches & Conditionals (branch: 2), Calls & Signatures With Arguments (args: 2)
- `rust/kernel/print.rs` (RUST) | Magnitude: 46.82 | Delta: **0.13** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Documentation Blocks (doc: 253), Space Indentation (indent_spaces: 160), Decorators, Annotations & Attributes (decorators: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 20)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `arch/alpha/kernel/bugs.c` (C) | Magnitude: 28.44 | Delta: **0.019** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 16), Tab Indentation (indent_tabs: 13), Pointers & Addressing (pointers: 12), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 7)
- `arch/um/Makefile` (MAKEFILE) | Magnitude: 37.92 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 27), Tab Indentation (indent_tabs: 20), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 14), State Mutation (state_mutation: 14)
- `scripts/kconfig/qconf-cfg.sh` (SHELL) | Magnitude: 2.97 | Delta: **0.026** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Print / Console Output (debug_prints: 9), File & Network I/O (io: 7)
- `tools/perf/tests/shell/common/init.sh` (SHELL) | Magnitude: 0.08 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 35), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 15), Variable Declarations (core_var_decl: 15)
- `tools/testing/selftests/ftrace/test.d/kprobe/busy_check.tc` (SHELL) | Magnitude: 0.0 | Delta: **0.03** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: File & Network I/O (io: 5), Short-Circuit Boolean Operators (short_circuit: 1), Unsafe Constructs (sprintf/strcpy/void*/any) (safety_bypasses: 1), Documentation Blocks (doc: 1)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `arch/sparc/kernel/windows.c` (C) | Magnitude: 48.22 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 44), Pointers & Addressing (pointers: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 16), State Mutation (state_mutation: 10)
- `drivers/gpu/drm/nouveau/nvkm/subdev/i2c/bus.c` (C) | Magnitude: 168.58 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 133), Tab Indentation (indent_tabs: 115), Structural Keywords (return/def/void/export) (structural_boundaries: 69), State Mutation (state_mutation: 33)
- `fs/xfs/xfs_dquot_item.c` (C) | Magnitude: 90.9 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 118), Pointers & Addressing (pointers: 105), Structural Keywords (return/def/void/export) (structural_boundaries: 55), Class / Struct Declarations (class_start: 29)
- `net/openvswitch/dp_notify.c` (C) | Magnitude: 40.16 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 43), Pointers & Addressing (pointers: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 21), Class / Struct Declarations (class_start: 10)
- `tools/testing/selftests/kvm/s390/irq_routing.c` (C) | Magnitude: 0.03 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 34), State Mutation (state_mutation: 15), Pointers & Addressing (pointers: 15), Imports & Includes (import: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `tools/testing/radix-tree/regression2.c` (C) | Magnitude: 0.04 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 32), Pointers & Addressing (pointers: 14), State Mutation (state_mutation: 13), Structural Keywords (return/def/void/export) (structural_boundaries: 11)
- `arch/sparc/include/asm/uaccess_64.h` (C) | Magnitude: 33.48 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 128), Structural Keywords (return/def/void/export) (structural_boundaries: 40), Preprocessor Directives & Macros (macros: 19), Metaprogramming (Macros, Reflection, goto) (reflection_metaprogramming: 16)
- `arch/powerpc/include/asm/archrandom.h` (C) | Magnitude: 5.12 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 7), Calls & Signatures With Arguments (args: 3), Public / Exported Surface (api: 3), Preprocessor Directives & Macros (macros: 3)
- `arch/powerpc/include/asm/mediabay.h` (C) | Magnitude: 8.1 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Preprocessor Directives & Macros (macros: 12), Calls & Signatures With Arguments (args: 6), Pointers & Addressing (pointers: 6)
- `arch/arm64/include/asm/xen/events.h` (C) | Magnitude: 6.16 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 7), Tab Indentation (indent_tabs: 4), Public / Exported Surface (api: 3), Preprocessor Directives & Macros (macros: 3)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `arch/alpha/include/asm/core_cia.h` (C) | Magnitude: 139.66 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Preprocessor Directives & Macros (macros: 184), Calls & Signatures With Arguments (args: 99), Tab Indentation (indent_tabs: 73), Bitwise Operations (bitwise_ops: 70)
- `drivers/gpu/drm/xe/xe_guc_buf.h` (C) | Magnitude: 14.2 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 26), Pointers & Addressing (pointers: 15), Calls & Signatures With Arguments (args: 14), Public / Exported Surface (api: 12)
- `arch/powerpc/include/asm/machdep.h` (C) | Magnitude: 17.08 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 111), Pointers & Addressing (pointers: 101), Tab Indentation (indent_tabs: 86), Preprocessor Directives & Macros (macros: 31)
- `samples/kmemleak/kmemleak-test.c` (C) | Magnitude: 18.54 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 41), Manual Memory Allocation (memory_alloc: 17), Pointers & Addressing (pointers: 12), Structural Keywords (return/def/void/export) (structural_boundaries: 10)
- `fs/nfsd/idmap.h` (C) | Magnitude: 9.64 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 13), Calls & Signatures With Arguments (args: 8), Public / Exported Surface (api: 6), Preprocessor Directives & Macros (macros: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `arch/x86/include/asm/trap_pf.h` (C) | Magnitude: 25.3 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: State Mutation (state_mutation: 9), Tab Indentation (indent_tabs: 9), Variable Declarations (core_var_decl: 9), UPPER_CASE Names (design_upper_case: 9)
- `drivers/block/drbd/drbd_protocol.h` (C) | Magnitude: 49.6 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 150), Variable Declarations (core_var_decl: 57), UPPER_CASE Names (design_upper_case: 56), Structural Keywords (return/def/void/export) (structural_boundaries: 32)
- `drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_3_0_msm8998.h` (C) | Magnitude: 20.88 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 267), Pointers & Addressing (pointers: 23), Calls & Signatures With Arguments (args: 18), Structural Keywords (return/def/void/export) (structural_boundaries: 16)
- `include/uapi/linux/am437x-vpfe.h` (C) | Magnitude: 24.26 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 42), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Class / Struct Declarations (class_start: 15), Public / Exported Surface (api: 8)
- `sound/soc/intel/common/soc-acpi-intel-cnl-match.c` (C) | Magnitude: 16.38 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 52), Structural Keywords (return/def/void/export) (structural_boundaries: 6), Global State (globals: 6), Bitwise Operations (bitwise_ops: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_4
- `drivers/media/i2c/vpx3220.c` (C) | Magnitude: 268.02 | Delta: **0.0** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 314), Pointers & Addressing (pointers: 104), Structural Keywords (return/def/void/export) (structural_boundaries: 88), Branches & Conditionals (branch: 58)
- `arch/x86/pci/common.c` (C) | Magnitude: 401.12 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 468), Structural Keywords (return/def/void/export) (structural_boundaries: 117), Pointers & Addressing (pointers: 102), Calls & Signatures With Arguments (args: 100)
- `drivers/phy/broadcom/phy-brcm-usb.c` (C) | Magnitude: 384.38 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 437), Pointers & Addressing (pointers: 306), Structural Keywords (return/def/void/export) (structural_boundaries: 137), Branches & Conditionals (branch: 87)
- `net/sunrpc/sysfs.c` (C) | Magnitude: 570.18 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 432), Pointers & Addressing (pointers: 352), Structural Keywords (return/def/void/export) (structural_boundaries: 209), State Mutation (state_mutation: 103)
- `drivers/media/pci/cx23885/cx23885-video.c` (C) | Magnitude: 943.48 | Delta: **0.003** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 887), Pointers & Addressing (pointers: 672), Structural Keywords (return/def/void/export) (structural_boundaries: 271), Branches & Conditionals (branch: 170)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `tools/testing/kunit/run_checks.py` (PYTHON) | Magnitude: 0.05 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 40), Structural Keywords (return/def/void/export) (structural_boundaries: 15), Branches & Conditionals (branch: 11), State Mutation (state_mutation: 10)
- `tools/testing/kunit/kunit_json.py` (PYTHON) | Magnitude: 0.04 | Delta: **0.069** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 44), State Mutation (state_mutation: 14), Variable Declarations (core_var_decl: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 13)

### Mixed-Responsibility Refactoring Targets for: file_cluster_6
- `sound/soc/codecs/arizona.c` (C) | Magnitude: 1833.2 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1782), Pointers & Addressing (pointers: 654), Structural Keywords (return/def/void/export) (structural_boundaries: 425), Branches & Conditionals (branch: 369)
- `drivers/usb/dwc2/drd.c` (C) | Magnitude: 221.86 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 141), Pointers & Addressing (pointers: 59), Branches & Conditionals (branch: 45), Structural Keywords (return/def/void/export) (structural_boundaries: 37)
- `drivers/pwm/pwm-stm32-lp.c` (C) | Magnitude: 389.52 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 253), Pointers & Addressing (pointers: 118), Structural Keywords (return/def/void/export) (structural_boundaries: 70), State Mutation (state_mutation: 70)
- `sound/soc/bcm/cygnus-ssp.c` (C) | Magnitude: 901.74 | Delta: **0.004** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 825), Pointers & Addressing (pointers: 550), State Mutation (state_mutation: 229), Structural Keywords (return/def/void/export) (structural_boundaries: 182)
- `drivers/parport/parport_pc.c` (C) | Magnitude: 2386.42 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 1936), Pointers & Addressing (pointers: 573), Branches & Conditionals (branch: 415), State Mutation (state_mutation: 412)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `tools/testing/selftests/bpf/benchs/run_bench_trigger.sh` (SHELL) | Magnitude: 0.02 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_14`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 9), Tab Indentation (indent_tabs: 8), State Mutation (state_mutation: 5), Variable Declarations (core_var_decl: 5)
- `rust/Makefile` (MAKEFILE) | Magnitude: 178.96 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 185), Structural Keywords (return/def/void/export) (structural_boundaries: 125), Variable Declarations (core_var_decl: 112), snake_case Names (design_snake_case: 105)
- `drivers/accel/habanalabs/common/sysfs.c` (C) | Magnitude: 262.52 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 293), Pointers & Addressing (pointers: 231), Structural Keywords (return/def/void/export) (structural_boundaries: 159), Private Scope (private/static/_name) (encapsulation: 63)
- `include/scsi/scsi_transport.h` (C) | Magnitude: 18.84 | Delta: **0.013** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 24), Tab Indentation (indent_tabs: 24), Class / Struct Declarations (class_start: 6)
- `tools/testing/selftests/sched_ext/select_cpu_dfl_nodispatch.bpf.c` (C) | Magnitude: 0.04 | Delta: **0.015** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 35), Structural Keywords (return/def/void/export) (structural_boundaries: 26), Pointers & Addressing (pointers: 15), Variable Declarations (core_var_decl: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_8
- `fs/hpfs/dnode.c` (C) | Magnitude: 1273.36 | Delta: **0.169** (centroid distance) | Secondary Pull: `file_cluster_6`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 895), Pointers & Addressing (pointers: 589), State Mutation (state_mutation: 231), Structural Keywords (return/def/void/export) (structural_boundaries: 221)

### Mixed-Responsibility Refactoring Targets for: file_cluster_9
- `drivers/usb/serial/usb_wwan.c` (C) | Magnitude: 583.4 | Delta: **0.002** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 410), Pointers & Addressing (pointers: 281), State Mutation (state_mutation: 126), Structural Keywords (return/def/void/export) (structural_boundaries: 116)
- `tools/testing/selftests/bpf/prog_tests/perf_link.c` (C) | Magnitude: 0.06 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 57), State Mutation (state_mutation: 18), Pointers & Addressing (pointers: 16), Variable Declarations (core_var_decl: 12)
- `arch/arm64/kernel/kexec_image.c` (C) | Magnitude: 107.94 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 65), Pointers & Addressing (pointers: 34), State Mutation (state_mutation: 27), Structural Keywords (return/def/void/export) (structural_boundaries: 20)
- `drivers/usb/misc/appledisplay.c` (C) | Magnitude: 167.22 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 217), Pointers & Addressing (pointers: 123), Structural Keywords (return/def/void/export) (structural_boundaries: 44), Branches & Conditionals (branch: 35)
- `drivers/spi/spi-fsl-lib.c` (C) | Magnitude: 99.54 | Delta: **0.01** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Tab Indentation (indent_tabs: 72), Pointers & Addressing (pointers: 63), Structural Keywords (return/def/void/export) (structural_boundaries: 30), State Mutation (state_mutation: 30)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

### 🔥 The Hotspot Matrix (High Volatility + High Risk)
These files are messy, complex, and modified frequently. They are the primary source of developer friction.

- `net/bluetooth/l2cap_core.c` -> Churn: **76.75%** | Cog Load: 76.7343% | Debt: 11.0092%
- `kernel/bpf/verifier.c` -> Churn: **75.4%** | Cog Load: 95.1797% | Debt: 8.5337%
- `kernel/cgroup/cpuset.c` -> Churn: **75.4%** | Cog Load: 72.5732% | Debt: 33.2978%
- `Makefile` -> Churn: **72.76%** | Cog Load: 56.2781% | Debt: 21.7835%
- `net/netfilter/nf_tables_api.c` -> Churn: **72.76%** | Cog Load: 73.3547% | Debt: 8.6611%

### 👤 Key Person Dependencies (High Impact + Siloed Knowledge)
These are massive, load-bearing files written almost entirely by a single developer. They represent severe 'Bus Factor' risk.

- `drivers/scsi/lpfc/lpfc_sli.c` -> **Linus Torvalds** (100.0% isolated ownership) | Magnitude: 14750.74
- `net/mac80211/mlme.c` -> **Ariel Silver** (100.0% isolated ownership) | Magnitude: 9180.66
- `drivers/scsi/lpfc/lpfc_els.c` -> **Linus Torvalds** (100.0% isolated ownership) | Magnitude: 8545.86
- `drivers/md/raid5.c` -> **Linus Torvalds** (100.0% isolated ownership) | Magnitude: 8113.54
- `drivers/scsi/scsi_debug.c` -> **Linus Torvalds** (100.0% isolated ownership) | Magnitude: 7895.52

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `tools/testing/selftests/bpf/progs/lru_bug.c` -> **Severity: 1251.6** (Blast Radius: 12.516 * Doc Risk: 100.0%)
- `arch/powerpc/xmon/nonstdio.c` -> **Severity: 1115.7** (Blast Radius: 11.157 * Doc Risk: 100.0%)
- `tools/include/nolibc/stdlib.h` -> **Severity: 949.5** (Blast Radius: 9.495 * Doc Risk: 100.0%)
- `tools/include/nolibc/string.h` -> **Severity: 708.0** (Blast Radius: 7.08 * Doc Risk: 100.0%)
- `tools/include/nolibc/stdio.h` -> **Severity: 644.3** (Blast Radius: 6.443 * Doc Risk: 100.0%)

- **Mainframe skeleton completeness:** n/a (no channel has facts) (mean channel ratio; channel table in the audit report, section 7). Top missing inputs: none.

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 24373 literal sites + 910 sites through wrappers = 25283
- **`memory_alloc`:** 18100 literal sites + 9231 sites through wrappers = 27331
- **`panics_and_aborts`:** 7381 literal sites + 621 sites through wrappers = 8002

- `kmalloc_obj` (macro, memory_alloc, primitive): 1850 call sites in 1187 files -- `lib/decompress_unxz.c`
- `dma_alloc_coherent` (macro, memory_alloc, primitive): 1148 call sites in 500 files -- `tools/virtio/linux/dma-mapping.h`
- `malloc` (macro, memory_alloc, primitive): 927 call sites in 411 files -- `lib/inflate.c`
- `kcalloc` (function, memory_alloc, via kmalloc_array): 681 call sites in 438 files -- `tools/virtio/ringtest/ptr_ring.c`
- `strdup` (function, memory_alloc, primitive): 639 call sites in 190 files -- `tools/include/nolibc/string.h`
- `sock_put` (function, memory_alloc, via sk_free): 392 call sites in 118 files -- `include/net/sock.h`
- `vmalloc` (macro, memory_alloc, primitive): 297 call sites in 197 files -- `arch/um/include/shared/um_malloc.h`
- `kzalloc_node` (macro, memory_alloc, primitive): 204 call sites in 129 files -- `tools/include/linux/slab.h`
- `btrfs_alloc_path` (function, memory_alloc, primitive): 193 call sites in 37 files -- `fs/btrfs/ctree.c`
- `krealloc` (function, memory_alloc, primitive): 155 call sites in 119 files -- `tools/virtio/linux/kernel.h`
- `ksft_set_plan` (function, debug_prints, primitive): 154 call sites in 147 files -- `tools/testing/selftests/kselftest.h`
- `cg_name` (function, memory_alloc, primitive): 137 call sites in 11 files -- `tools/testing/selftests/cgroup/lib/cgroup_util.c`
*(+821 more in `wrapper_data`.)*

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 3260506 call pairs -- scoped 30.1%, unique 25.6%, ambiguous 2.8%, external 41.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| c | 3187653 | 29.9% | 26.0% | 2.6% | 41.5% |
| shell | 29083 | 43.4% | 15.0% | 7.3% | 34.3% |
| python | 20698 | 34.2% | 0.0% | 17.8% | 47.9% |
| rust | 19439 | 41.1% | 0.1% | 16.5% | 42.4% |
| perl | 1764 | 41.0% | 0.0% | 0.0% | 59.0% |
| cpp | 666 | 23.7% | 9.9% | 2.3% | 64.1% |
| yacc | 526 | 1.5% | 30.6% | 20.7% | 47.1% |
| makefile | 361 | 0.0% | 0.0% | 0.0% | 100.0% |
| assembly | 307 | 2.9% | 54.1% | 22.5% | 20.5% |
| ruby | 5 | 0.0% | 0.0% | 0.0% | 100.0% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 34177 source files by call graph, 20313 headers by include count, 18201 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `tools/testing/selftests/bpf/progs/lru_bug.c` | 17477 | 78776 | 133399 |
| `arch/powerpc/xmon/nonstdio.c` | 17447 | 78222 | 133240 |
| `drivers/base/platform.c` | 3703 | 4933 | 5024 |
| `drivers/base/core.c` | 3664 (+49 possible) | 7556 | 17115 |
| `tools/testing/selftests/bpf/progs/verifier_bswap.c` | 3417 | 15806 | 20389 |

| Header | Files that include it |
|---|---|
| `include/uapi/linux/module.h` | 13315 |
| `tools/include/linux/module.h` | 13314 |
| `tools/virtio/linux/module.h` | 13314 |
| `tools/include/linux/slab.h` | 8452 |
| `tools/virtio/linux/slab.h` | 8452 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| openssl | 3438 | 7601 | 70 |
| dt-bindings | 532 | 582 | 0 |
| coretext | 108 | 435 | 104 |
| generated | 69 | 85 | 0 |
| trace | 19 | 28 | 0 |
| perf_trace_context | 15 | 15 | 0 |
| drgn | 14 | 36 | 0 |
| hidtools | 11 | 17 | 0 |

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
