# ARCHITECTURAL_BRIEF: pynacl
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
- **Scope:** 533 analyzed artifact(s), 81535 LOC.
- **Load-bearing artifact:** `pynacl-1.6.2/src/libsodium/src/libsodium/sodium/utils.c` -- 96 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `pynacl-1.6.2/src/libsodium/src/libsodium/include/sodium.h` -- pulls in 63 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_core/ed25519/ref10/ed25519_ref10.c` at magnitude 1725.68 (structural weight, not risk).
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
| Total Artifacts | 754 |
| Analyzed Artifacts (Scanned) | 533 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 221 |
| Total LOC | 81535 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 70.7% |
| Dominant Lang | C |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5125 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.1976 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 3.2% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.9504 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 18 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| C | 358 | 45618 | 67.2% |
| PYTHON | 54 | 8054 | 10.1% |
| M4 | 20 | 8695 | 3.8% |
| PLAINTEXT | 19 | 0 | 3.6% |
| SHELL | 19 | 1633 | 3.6% |
| XML | 17 | 0 | 3.2% |
| MAKEFILE | 10 | 10792 | 1.9% |
| CPP | 10 | 2192 | 1.9% |
| YAML | 8 | 759 | 1.5% |
| ASSEMBLY | 7 | 2923 | 1.3% |
| JSON | 5 | 462 | 0.9% |
| BATCH | 3 | 73 | 0.6% |
| MARKDOWN | 1 | 0 | 0.2% |
| ZIG | 1 | 299 | 0.2% |
| CSHARP | 1 | 35 | 0.2% |

## 4.1 SOURCE ENCODINGS
All 533 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Declarative / Non-Code 29%, Data / Markup / Trivial 15%, Many-Argument Workhorses Files 11%, Large Core Modules 10%, Interface Declarations Files 8%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 512 | 96.1% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 20 | 3.8% |
| Static: Minified & Vendor Opaque Mass | 1 | 0.2% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 221*

**Composition by Extension & Reason:**
- `.exp`: 80x Excluded (Unsupported Extension: '.exp')
- `.props`: 42x Excluded (Unsupported Extension: '.props')
- `.rst`: 25x Excluded (Unsupported Extension: '.rst')
- `no_extension`: 8x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 3x Unsupported Format (.undeterminable), 1x Excluded (Machine-Generated Source Code Signature: 25053 LOC)
- `.vcxproj`: 10x Excluded (Unsupported Extension: '.vcxproj')
- `.filters`: 10x Excluded (Unsupported Extension: '.filters')
- `.am`: 9x Excluded (Unsupported Extension: '.am')
- `.sln`: 9x Excluded (Unsupported Extension: '.sln')
- `.tpl`: 5x Excluded (Unsupported Extension: '.tpl')
- `.png`: 2x Excluded (Explicitly Denied Extension: '.png')
- `.h`: 1x Excluded (Embedded Array/Matrix Payload: 7679 commas in 1345 LOC), 1x Zero-Density Threshold (LOC: 1344, Signals: 0)
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 189 LOC)
- `.toml`: 1x Excluded (Unsupported Extension: '.toml')
- `.cfg`: 1x Excluded (Unsupported Extension: '.cfg')
- `.cff`: 1x Excluded (Unsupported Extension: '.cff')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 100.0 | 18.5 | 0.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 91.2 | 34.9 | 50.2 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 15.5 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 10.7 | 2.3 | 2.3 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 19.9 | 6.9 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 100.0 | 1.6 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 28.3 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 29.4 | 0.2 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 0.0 | 50.0 | 49.9 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 57.1 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 2296 | 182 | 9 | `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_core/ed25519/ref10/ed25519_ref10.c` |
| cleanup | 1025 | 45 | 0 | `pynacl-1.6.2/src/libsodium/src/libsodium/Makefile.in` |
| guards | 5458 | 387 | 27 | `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_aead/aes256gcm/armcrypto/aead_aes256gcm_armcrypto.c` |
| danger | 1646 | 113 | 3 | `pynacl-1.6.2/src/libsodium/src/libsodium/Makefile.in` |
| concurrency | 74 | 17 | 0 | `pynacl-1.6.2/src/libsodium/dist-build/apple-xcframework.sh` |
| connectivity | 2976 | 433 | 15 | `pynacl-1.6.2/src/libsodium/dist-build/apple-xcframework.sh` |
| io | 504 | 40 | 0 | `pynacl-1.6.2/src/libsodium/src/libsodium/Makefile.in` |
| crypto | 1 | 1 | 0 | `pynacl-1.6.2/tests/test_bindings.py` |
| ipc | 15 | 6 | 0 | `pynacl-1.6.2/setup.py` |
| time | 3 | 2 | 0 | `pynacl-1.6.2/src/libsodium/test/default/cmptest.h` |
| serialization | 42 | 13 | 0 | `pynacl-1.6.2/src/libsodium/Makefile.in` |
| regex | 51 | 18 | 0 | `pynacl-1.6.2/src/libsodium/src/libsodium/Makefile.in` |
| events | 250 | 18 | 0 | `pynacl-1.6.2/src/libsodium/configure.ac` |
| tests | 486 | 19 | 0 | `pynacl-1.6.2/tests/test_bindings.py` |
| docs | 259 | 43 | 0 | `pynacl-1.6.2/src/libsodium/.github/workflows/dotnet-core.yml` |
| debt | 1172 | 121 | 5 | `pynacl-1.6.2/src/libsodium/test/default/core_ed25519.c` |
| mutation | 22194 | 315 | 93 | `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_core/ed25519/ref10/ed25519_ref10.c` |
| dead_code | 1002 | 218 | 5 | `pynacl-1.6.2/src/libsodium/test/default/Makefile.in` |
| credential | 41 | 7 | 0 | `pynacl-1.6.2/tests/data/modular_crypt_argon2i_hashes.json` |
| threat | 95 | 5 | 0 | `pynacl-1.6.2/tests/test_shorthash.py` |
| ml_ai | 42 | 5 | 0 | `pynacl-1.6.2/src/libsodium/m4/libtool.m4` |
| ui | 0 | 0 | 0 | - |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **3.0**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `pynacl-1.6.2/src/libsodium/src/libsodium/Makefile.in` (Hits: 227)
- `pynacl-1.6.2/src/libsodium/Makefile.in` (Hits: 42)
- `pynacl-1.6.2/src/libsodium/dist-build/apple-xcframework.sh` (Hits: 32)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **utils.c** (`pynacl-1.6.2/src/libsodium/src/libsodium/sodium/utils.c`) — 96 inbound connections
2. **common.h** (`pynacl-1.6.2/src/libsodium/src/libsodium/include/sodium/private/common.h`) — 80 inbound connections
3. **cmptest.h** (`pynacl-1.6.2/src/libsodium/test/default/cmptest.h`) — 80 inbound connections
4. **randombytes.c** (`pynacl-1.6.2/src/libsodium/src/libsodium/randombytes/randombytes.c`) — 79 inbound connections
5. **export.h** (`pynacl-1.6.2/src/libsodium/src/libsodium/include/sodium/export.h`) — 76 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **sodium.h** (`pynacl-1.6.2/src/libsodium/src/libsodium/include/sodium.h`) — 63 outbound dependencies
2. **randombytes_internal_random.c** (`pynacl-1.6.2/src/libsodium/src/libsodium/randombytes/internal/randombytes_internal_random.c`) — 27 outbound dependencies
3. **randombytes_sysrandom.c** (`pynacl-1.6.2/src/libsodium/src/libsodium/randombytes/sysrandom/randombytes_sysrandom.c`) — 21 outbound dependencies
4. **chacha20_dolbeau-avx2.c** (`pynacl-1.6.2/src/libsodium/src/libsodium/crypto_stream/chacha20/dolbeau/chacha20_dolbeau-avx2.c`) — 18 outbound dependencies
5. **utils.c** (`pynacl-1.6.2/src/libsodium/src/libsodium/sodium/utils.c`) — 18 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `_LT_FORMAT_COMMENT` **(Many-Argument Workhorses)** (@ `pynacl-1.6.2/src/libsodium/m4/libtool.m4`) -> Impact: **170.5** | LOC: 8146
  * *Intent:* # _LT_FORMAT_COMMENT([COMMENT]) # ----------------------------- # Add leading comment marks to the start of each line, and a trailing # full-stop to t...
- `_lt_decl_filter` **(Many-Argument Workhorses)** (@ `pynacl-1.6.2/src/libsodium/m4/libtool.m4`) -> Impact: **157.9** | LOC: 8102
  * *Intent:* # _lt_decl_filter(SUBKEY, VALUE, [SEPARATOR], [VARNAME1..]) # ---------------------------------------------------------
- `lt_decl_varnames_tagged` **(Many-Argument Workhorses)** (@ `pynacl-1.6.2/src/libsodium/m4/libtool.m4`) -> Impact: **154.7** | LOC: 8078
  * *Intent:* # lt_decl_varnames_tagged([SEPARATOR], [VARNAME1...]) # ---------------------------------------------------
- `LT_OUTPUT` **(Many-Argument Workhorses)** (@ `pynacl-1.6.2/src/libsodium/m4/libtool.m4`) -> Impact: **135.4** | LOC: 7868
  * *Intent:* # LT_OUTPUT # --------- # This macro allows early generation of the libtool script (before # AC_OUTPUT is called), in case it is used in configure for...
- `build` **(Defensive Guards)** (@ `pynacl-1.6.2/src/libsodium/build.zig`) -> Impact: **88.5** | LOC: 187
- `aes_gcm_encrypt_generic` **(Many-Argument Workhorses)** (@ `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_aead/aes256gcm/aesni/aead_aes256gcm_aesni.c`) -> Impact: **87.8** | LOC: 174
  * *Intent:* /* Generic AES-GCM encryption. "Generic" as it can handle arbitrary input sizes, unlike a length-limited version that would precompute all the require...
- `aes_gcm_encrypt_generic` **(Many-Argument Workhorses)** (@ `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_aead/aes256gcm/armcrypto/aead_aes256gcm_armcrypto.c`) -> Impact: **87.3** | LOC: 165
  * *Intent:* /* Generic AES-GCM encryption. "Generic" as it can handle arbitrary input sizes, unlike a length-limited version that would precompute all the require...
- `aes_gcm_decrypt_generic` **(Many-Argument Workhorses)** (@ `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_aead/aes256gcm/aesni/aead_aes256gcm_aesni.c`) -> Impact: **73.5** | LOC: 141
  * *Intent:* /* Generic AES-GCM decryption. "Generic" as it can handle arbitrary input sizes, unlike a length-limited version that would precompute all the require...
- `aes_gcm_decrypt_generic` **(Many-Argument Workhorses)** (@ `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_aead/aes256gcm/armcrypto/aead_aes256gcm_armcrypto.c`) -> Impact: **73.5** | LOC: 141
  * *Intent:* /* Generic AES-GCM decryption. "Generic" as it can handle arbitrary input sizes, unlike a length-limited version that would precompute all the require...
- `sodium_base642bin` **(Many-Argument Workhorses)** (@ `pynacl-1.6.2/src/libsodium/src/libsodium/sodium/codecs.c`) -> Impact: **72.5** | LOC: 69

*Function archetypes referenced above:*
  * **Defensive Guards**: validation and error handling (null checks, guards, early bailouts)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `pynacl-1.6.2/src/libsodium/test/default` | 86 | 4393.3 | 29.93% | 0.0% |
| `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_pwhash/argon2` | 18 | 2268.48 | 37.71% | 20.74% |
| `pynacl-1.6.2/src/libsodium/src/libsodium/include/sodium` | 66 | 1799.36 | 0.0% | 0.0% |
| `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_core/ed25519/ref10` | 1 | 1725.68 | 88.44% | 14.6% |
| `pynacl-1.6.2/tests` | 19 | 1662.6 | 13.32% | 0.0% |
| `pynacl-1.6.2/src/nacl/bindings` | 16 | 1595.7 | 16.61% | 0.0% |
| `pynacl-1.6.2/src/libsodium/m4` | 16 | 1474.58 | 3.91% | 8.53% |
| `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_stream/salsa20/xmm6int` | 8 | 1143.36 | 26.61% | 0.0% |
| `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_generichash/blake2b/ref` | 13 | 1120.82 | 11.28% | 16.46% |
| `pynacl-1.6.2/src/libsodium/src/libsodium/sodium` | 5 | 1082.6 | 49.4% | 61.34% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_generichash/blake2b/generichash_blake2.c` -> **100.0%** Exposure
- `pynacl-1.6.2/src/libsodium/.github/workflows/ci.yml` -> **100.0%** Exposure
- `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_box/crypto_box.c` -> **99.9999%** Exposure
- `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_secretbox/crypto_secretbox.c` -> **99.9999%** Exposure
- `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_sign/crypto_sign.c` -> **99.9999%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_aead/aegis128l/aegis128l_common.h` -> **100.0%** Exposure
- `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_aead/aegis256/aegis256_common.h` -> **100.0%** Exposure
- `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_aead/aes256gcm/aesni/aead_aes256gcm_aesni.c` -> **100.0%** Exposure
- `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_aead/aes256gcm/armcrypto/aead_aes256gcm_armcrypto.c` -> **100.0%** Exposure
- `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_core/ed25519/ref10/ed25519_ref10.c` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `pynacl-1.6.2/src/libsodium/test/default/Makefile.in` -> **87** Orphaned Functions | **0** Duplicates
- `pynacl-1.6.2/tests/test_pwhash.py` -> **33** Orphaned Functions | **0** Duplicates
- `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_pwhash/crypto_pwhash.c` -> **25** Orphaned Functions | **0** Duplicates
- `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_pwhash/argon2/pwhash_argon2i.c` -> **22** Orphaned Functions | **0** Duplicates
- `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_pwhash/argon2/pwhash_argon2id.c` -> **20** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

*No critical vulnerabilities or security lens thresholds breached.*

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `4` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `1681` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_core/ed25519/ref10/ed25519_ref10.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 6.204)
- **Top Global Matches:** file_cluster_16: 6.204, file_cluster_15: 7.129, file_cluster_2: 8.75
- **Magnitude:** 1725.68 | **LOC:** 2877 | **CtrlFlow:** 2.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **16**; blast radius 1.887; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (88.4%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (75.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `ge25519_double_scalarmult_vartime` **(Many-Argument Workhorses)** (Impact: 28.8)
    * *Intent:* */
  * `slide_vartime` **(Stateful Encapsulated Methods)** (Impact: 22.9)
  * `fe25519_invert` **(Many-Argument Workhorses)** (Impact: 18.3)
  * `fe25519_pow22523` **(Many-Argument Workhorses)** (Impact: 16.5)
  * `ge25519_scalarmult` **(Many-Argument Workhorses)** (Impact: 12.0)
    * *Intent:* */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 126 instances
* *State Mutation (weighted view):* 1355
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Structural Keywords (return/def/void/export) `structural_boundaries: 72`, Calls & Signatures With Arguments `args: 64`, Function Declarations `func_start: 60`
* *Risk/State:* Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 1103`, Unreferenced Definitions `unreferenced_by_name: 18`
* *Architecture:* Public / Exported Surface `api: 27`, Imports & Includes `import: 16`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 80`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.887
  * `Betweenness (structural):` 0.000461 | `Closeness (structural):` 0.020844
  * `Imports (Out-Degree: 12):` crypto_verify_32.h, base.h, base2.h, constants.h, fe.h, base.h, base2.h, constants.h...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `pynacl-1.6.2/src/libsodium/m4/libtool.m4` (M4 | Tier 2)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 8.229)
- **Top Global Matches:** file_cluster_15: 8.229, file_cluster_2: 8.796, file_cluster_11: 8.874
- **Magnitude:** 1086.44 | **LOC:** 8489 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); blast radius 4.315; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.8%), Connectivity (formerly Api Exposure) (41.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_LT_FORMAT_COMMENT` **(Many-Argument Workhorses)** (Impact: 170.5)
    * *Intent:* # _LT_FORMAT_COMMENT([COMMENT]) # ----------------------------- # Add leading comment marks to the s...
  * `_lt_decl_filter` **(Many-Argument Workhorses)** (Impact: 157.9)
    * *Intent:* # _lt_decl_filter(SUBKEY, VALUE, [SEPARATOR], [VARNAME1..]) # --------------------------------------...
  * `lt_decl_varnames_tagged` **(Many-Argument Workhorses)** (Impact: 154.7)
    * *Intent:* # lt_decl_varnames_tagged([SEPARATOR], [VARNAME1...]) # --------------------------------------------...
  * `LT_OUTPUT` **(Many-Argument Workhorses)** (Impact: 135.4)
    * *Intent:* # LT_OUTPUT # --------- # This macro allows early generation of the libtool script (before # AC_OUTP...
  * `_LT_COMPILER_PIC` **(I/O & Config Routines)** (Impact: 20.1)
    * *Intent:* # _LT_COMPILER_PIC([TAGNAME]) # ---------------------------
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 11
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 43`, Structural Keywords (return/def/void/export) `structural_boundaries: 108`, Calls & Signatures With Arguments `args: 1188`, Function Declarations `func_start: 112`
* *Risk/State:* State Mutation `state_mutation: 5`, Commented-Out Code `dead_code: 31`, TODO / Stub Markers `planned_debt: 3`, FIXME / HACK Markers `fragile_debt: 50`
* *Architecture:* Public / Exported Surface `api: 26`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 4.315
  * `Betweenness (structural):` 1.1e-05 | `Closeness (structural):` 0.006688
  * `Imports (Out-Degree: 2):` None
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_aead/aes256gcm/armcrypto/aead_aes256gcm_armcrypto.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.617)
- **Top Global Matches:** file_cluster_4: 6.617, file_cluster_16: 9.16, file_cluster_15: 10.877
- **Magnitude:** 964.8 | **LOC:** 1034 | **CtrlFlow:** 11.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 0.874; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `aes_gcm_encrypt_generic` **(Many-Argument Workhorses)** (Impact: 87.3)
    * *Intent:* /* Generic AES-GCM encryption. "Generic" as it can handle arbitrary input sizes, unlike a length-lim...
  * `aes_gcm_decrypt_generic` **(Many-Argument Workhorses)** (Impact: 73.5)
    * *Intent:* /* Generic AES-GCM decryption. "Generic" as it can handle arbitrary input sizes, unlike a length-lim...
  * `gh_ad_blocks` **(Many-Argument Workhorses)** (Impact: 24.7)
    * *Intent:* /* Absorb ad_len bytes of associated data. There has to be no partial block. */
  * `crypto_aead_aes256gcm_encrypt_detached_afternm` **(Many-Argument Workhorses)** (Impact: 21.9)
  * `crypto_aead_aes256gcm_verify_mac` **(Many-Argument Workhorses)** (Impact: 21.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 178 instances
* *State Mutation (weighted view):* 562
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 82`, Structural Keywords (return/def/void/export) `structural_boundaries: 54`, Calls & Signatures With Arguments `args: 58`, Function Declarations `func_start: 29`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 206`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 14`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 131`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.874
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 12):` arm_neon.h, core.h, crypto_aead_aes256gcm.h, crypto_verify_16.h, errno.h, export.h, limits.h, common.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_aead/aes256gcm/aesni/aead_aes256gcm_aesni.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.558)
- **Top Global Matches:** file_cluster_4: 6.558, file_cluster_16: 9.376, file_cluster_15: 11.037
- **Magnitude:** 959.68 | **LOC:** 1016 | **CtrlFlow:** 11.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 0.874; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Complexity Load (formerly Cognitive Load) (100.0%), Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `aes_gcm_encrypt_generic` **(Many-Argument Workhorses)** (Impact: 87.8)
    * *Intent:* /* Generic AES-GCM encryption. "Generic" as it can handle arbitrary input sizes, unlike a length-lim...
  * `aes_gcm_decrypt_generic` **(Many-Argument Workhorses)** (Impact: 73.5)
    * *Intent:* /* Generic AES-GCM decryption. "Generic" as it can handle arbitrary input sizes, unlike a length-lim...
  * `gh_ad_blocks` **(Many-Argument Workhorses)** (Impact: 24.7)
    * *Intent:* /* Absorb ad_len bytes of associated data. There has to be no partial block. */
  * `crypto_aead_aes256gcm_encrypt_detached_afternm` **(Many-Argument Workhorses)** (Impact: 21.9)
  * `crypto_aead_aes256gcm_verify_mac` **(Many-Argument Workhorses)** (Impact: 21.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 177 instances
* *State Mutation (weighted view):* 559
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 82`, Structural Keywords (return/def/void/export) `structural_boundaries: 51`, Calls & Signatures With Arguments `args: 57`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 205`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 15`, Imports & Includes `import: 16`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 127`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.874
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 13):` core.h, crypto_aead_aes256gcm.h, crypto_verify_16.h, errno.h, export.h, limits.h, common.h, sse2_64_32.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_onetimeauth/poly1305/sse2/poly1305_sse2.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.565)
- **Top Global Matches:** file_cluster_16: 7.565, file_cluster_12: 8.096, file_cluster_9: 9.467
- **Magnitude:** 901.98 | **LOC:** 958 | **CtrlFlow:** 4.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.874; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.8%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (61.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `poly1305_blocks` **(Many-Argument Workhorses)** (Impact: 51.0)
  * `poly1305_finish_ext` **(Many-Argument Workhorses)** (Impact: 21.2)
  * `poly1305_init_ext` **(Many-Argument Workhorses)** (Impact: 20.6)
  * `poly1305_update` **(Many-Argument Workhorses)** (Impact: 18.1)
  * `poly1305_block_copy31` **(Stateful Encapsulated Methods)** (Impact: 13.4)
    * *Intent:* /* copy 0-31 bytes */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 99 instances
* *State Mutation (weighted view):* 739
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 40`, Structural Keywords (return/def/void/export) `structural_boundaries: 62`, Calls & Signatures With Arguments `args: 229`, Function Declarations `func_start: 12`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 13`, State Mutation `state_mutation: 541`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 9`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 57`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.874
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 8):` onetimeauth_poly1305.h, crypto_verify_16.h, emmintrin.h, poly1305_sse2.h, common.h, sse2_64_32.h, stdint.h, string.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pynacl-1.6.2/src/libsodium/src/libsodium/Makefile.in` (MAKEFILE | Tier 1)
- **Global Archetype:** `file_cluster_14` (Centroid distance: 9.811)
- **Top Global Matches:** file_cluster_14: 9.811, file_cluster_7: 10.167, file_cluster_12: 12.549
- **Magnitude:** 841.12 | **LOC:** 4083 | **CtrlFlow:** 9.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (80.0%), Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (9.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `distdir-am` **(I/O & Config Routines)** (Impact: 23.8)
  * `uninstall-defexecDATA` **(I/O & Config Routines)** (Impact: 13.9)
  * `tags-am` **(I/O & Config Routines)** (Impact: 11.4)
  * `install-defexecDATA` **(I/O & Config Routines)** (Impact: 8.8)
  * `Makefile` **(I/O & Config Routines)** (Impact: 7.8)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 62`, Structural Keywords (return/def/void/export) `structural_boundaries: 404`, Function Declarations `func_start: 339`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 643`, Unreferenced Definitions `unreferenced_by_name: 9`
* *Architecture:* File & Network I/O `io: 227`, Public / Exported Surface `api: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 485`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.874
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pynacl-1.6.2/src/nacl/bindings/crypto_aead.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_9` (Centroid distance: 5.919)
- **Top Global Matches:** file_cluster_9: 5.919, file_cluster_16: 12.126, file_cluster_15: 12.306
- **Magnitude:** 515.74 | **LOC:** 1070 | **CtrlFlow:** 8.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **4**; blast radius 1.44; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (62.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (47.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `crypto_aead_aes256gcm_encrypt` **(Many-Argument Workhorses)** (Impact: 17.6)
  * `crypto_aead_aes256gcm_decrypt` **(Many-Argument Workhorses)** (Impact: 17.5)
  * `crypto_aead_chacha20poly1305_ietf_encrypt` **(Many-Argument Workhorses)** (Impact: 17.3)
  * `crypto_aead_chacha20poly1305_ietf_decrypt` **(Many-Argument Workhorses)** (Impact: 17.3)
  * `crypto_aead_chacha20poly1305_encrypt` **(Many-Argument Workhorses)** (Impact: 17.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 84 instances
* *State Mutation (weighted view):* 282
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 24`, Structural Keywords (return/def/void/export) `structural_boundaries: 33`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 12`
* *Risk/State:* State Mutation `state_mutation: 114`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 48`, Documentation Blocks `doc: 13`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.44
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.024068
  * `Imports (Out-Degree: 1):` nacl, nacl._sodium, nacl.exceptions, typing
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pynacl-1.6.2/src/libsodium/src/libsodium/sodium/codecs.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 6.548)
- **Top Global Matches:** file_cluster_6: 6.548, file_cluster_4: 11.861, file_cluster_8: 14.036
- **Magnitude:** 421.76 | **LOC:** 336 | **CtrlFlow:** 20.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **30** in-repo importer(s); it depends on **10**; blast radius 5.508; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Complexity Load (formerly Cognitive Load) (83.2%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (78.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sodium_base642bin` **(Many-Argument Workhorses)** (Impact: 72.5)
  * `sodium_hex2bin` **(Many-Argument Workhorses)** (Impact: 45.5)
  * `sodium_bin2base64` **(Many-Argument Workhorses)** (Impact: 42.3)
  * `_sodium_base642bin_skip_padding` **(Stateful Encapsulated Methods)** (Impact: 18.3)
  * `sodium_bin2hex` **(Many-Argument Workhorses)** (Impact: 10.2)
    * *Intent:* /* Derived from original code by CodesInChaos */
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 68 instances
* *State Mutation (weighted view):* 209
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 53`, Structural Keywords (return/def/void/export) `structural_boundaries: 19`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 11`
* *Risk/State:* State Mutation `state_mutation: 73`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Immutability (const/readonly/final) `immutability_locks: 43`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 5.508
  * `Betweenness (structural):` 0.001344 | `Closeness (structural):` 0.05412
  * `Imports (Out-Degree: 4):` assert.h, core.h, errno.h, limits.h, common.h, stddef.h, stdint.h, stdlib.h...
  * `Imported By (In-Degree: 30):` (Excluded from Brief to save tokens)

### `pynacl-1.6.2/src/libsodium/src/libsodium/sodium/utils.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.393)
- **Top Global Matches:** file_cluster_16: 7.393, file_cluster_12: 7.595, file_cluster_15: 7.642
- **Magnitude:** 394.0 | **LOC:** 810 | **CtrlFlow:** 6.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **96** in-repo importer(s); it depends on **18**; blast radius 19.344; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (99.9%), Test Surface (formerly Verification) (80.0%), Debt Markers (formerly Tech Debt) (68.3%), Guard Balance (formerly Safety Score) (64.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sodium_pad` **(Many-Argument Workhorses)** (Impact: 21.6)
  * `sodium_add` **(Many-Argument Workhorses)** (Impact: 16.4)
  * `sodium_increment` **(Many-Argument Workhorses)** (Impact: 14.4)
  * `sodium_unpad` **(Many-Argument Workhorses)** (Impact: 10.4)
  * `sodium_memzero` **(Compute Cores)** (Impact: 10.3)
    * *Intent:* /* LCOV_EXCL_STOP */
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 61 instances
* *Manual Memory Allocation (weighted view):* 2
* *State Mutation (weighted view):* 200
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 43`, Structural Keywords (return/def/void/export) `structural_boundaries: 108`, Calls & Signatures With Arguments `args: 96`, Function Declarations `func_start: 32`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, Process Exit, Eval & Shell Execution `high_risk_execution: 1`, State Mutation `state_mutation: 78`, FIXME / HACK Markers `fragile_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 13`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 20`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Immutability (const/readonly/final) `immutability_locks: 61`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 19.344
  * `Betweenness (structural):` 0.008642 | `Closeness (structural):` 0.212263
  * `Imports (Out-Degree: 5):` alloca.h, assert.h, core.h, errno.h, limits.h, malloc.h, randombytes.h, signal.h...
  * `Imported By (In-Degree: 96):` (Excluded from Brief to save tokens)

### `pynacl-1.6.2/src/libsodium/test/default/Makefile.in` (MAKEFILE | Tier 1)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 9.626)
- **Top Global Matches:** file_cluster_7: 9.626, file_cluster_12: 9.942, file_cluster_5: 11.38
- **Magnitude:** 359.24 | **LOC:** 2895 | **CtrlFlow:** 5.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (63.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (4.4%), Connectivity (formerly Api Exposure) (4.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `am--force-recheck` **(I/O & Config Routines)** (Impact: 44.7)
  * `distdir-am` **(I/O & Config Routines)** (Impact: 15.5)
  * `Makefile` **(I/O & Config Routines)** (Impact: 7.8)
  * `tags-am` **(I/O & Config Routines)** (Impact: 5.8)
  * `cscopelist-am` **(I/O & Config Routines)** (Impact: 5.7)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 86`, Structural Keywords (return/def/void/export) `structural_boundaries: 853`, Function Declarations `func_start: 165`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 180`, Unreferenced Definitions `unreferenced_by_name: 87`
* *Architecture:* File & Network I/O `io: 14`, Public / Exported Surface `api: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 252`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.874
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_stream/salsa20/xmm6int/u4.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 4.202)
- **Top Global Matches:** file_cluster_2: 4.202, file_cluster_17: 5.132, file_cluster_15: 6.689
- **Magnitude:** 357.64 | **LOC:** 548 | **CtrlFlow:** 0.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); blast radius 1.016; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (79.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (46.5%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 333
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Calls & Signatures With Arguments `args: 5`
* *Risk/State:* State Mutation `state_mutation: 301`
* *Architecture:* None
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 10`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 1.016
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.003745
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pynacl-1.6.2/tests/test_bindings.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_13` (Centroid distance: 7.993)
- **Top Global Matches:** file_cluster_13: 7.993, file_cluster_12: 8.276, file_cluster_15: 8.417
- **Magnitude:** 356.7 | **LOC:** 1023 | **CtrlFlow:** 0.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **11**; blast radius 0.998; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (60.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.8%), Complexity Load (formerly Cognitive Load) (26.3%)
- **Documentation Coverage:** 90.5882% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_scalarmult_ed25519` **(I/O & Config Routines)** (Impact: 6.2)
  * `test_ed25519_from_uniform` **(Defensive Guards)** (Impact: 4.4)
    * *Intent:* """ Verify crypto_core_ed25519_from_uniform maps 32 byte inputs to valid points" """
  * `test_scalarmult_ed25519_noclamp` **(I/O & Config Routines)** (Impact: 3.5)
    * *Intent:* # An arbitrary scalar which is known to differ once clamped scalar = 32 * b"\x01" BASEPOINT = bytes(...
  * `test_ed25519_scalar_add_and_sub` **(I/O & Config Routines)** (Impact: 3.5)
  * `test_sign_ed25519ph_libsodium` **(I/O & Config Routines)** (Impact: 3.1)
    * *Intent:* # _hsk, _hpk, hmsg, _hsig, _hsigmsg = ed25519_known_answers()[-1] msg = unhexlify(hmsg) seed = unhex...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 207
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 234`, Calls & Signatures With Arguments `args: 43`, Function Declarations `func_start: 43`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 4`, State Mutation `state_mutation: 185`
* *Architecture:* Public / Exported Surface `api: 42`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 95`, Documentation Blocks `doc: 4`, Test Assertions `test: 126`, Resource Cleanup (close/free/dispose) `cleanup: 72`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.998
  * `Betweenness (structural):` 3.7e-05 | `Closeness (structural):` 0.001873
  * `Imports (Out-Degree: 13):` .test_signing, .utils, binascii, hashlib, hypothesis, hypothesis.strategies, nacl, nacl.exceptions...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pynacl-1.6.2/src/libsodium/src/libsodium/include/sodium/private/ed25519_ref10_fe_25_5.h` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.203)
- **Top Global Matches:** file_cluster_16: 7.203, file_cluster_2: 8.392, file_cluster_15: 8.618
- **Magnitude:** 344.16 | **LOC:** 1031 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **3**; blast radius 2.03; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (65.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (22.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fe25519_cmov` **(Many-Argument Workhorses)** (Impact: 4.5)
    * *Intent:* */
  * `fe25519_cswap` **(Many-Argument Workhorses)** (Impact: 4.5)
  * `fe25519_mul` **(Type Conversions)** (Impact: 4.5)
    * *Intent:* */
  * `fe25519_mul32` **(Type Conversions)** (Impact: 4.5)
  * `fe25519_sq` **(Type Conversions)** (Impact: 3.7)
    * *Intent:* */
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 224`, Function Declarations `func_start: 14`
* *Risk/State:* State Mutation `state_mutation: 270`
* *Architecture:* Public / Exported Surface `api: 14`, Imports & Includes `import: 3`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 16`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.03
  * `Betweenness (structural):` 0.000314 | `Closeness (structural):` 0.016398
  * `Imports (Out-Degree: 3):` common.h, string.h, utils.h
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `pynacl-1.6.2/src/libsodium/dist-build/apple-xcframework.sh` (SHELL | Tier 0)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 9.589)
- **Top Global Matches:** file_cluster_7: 9.589, file_cluster_12: 10.317, file_cluster_5: 11.697
- **Magnitude:** 341.78 | **LOC:** 604 | **CtrlFlow:** 22.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (69.9%), Guard Balance (formerly Safety Score) (69.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `build_ios_simulator` **(I/O & Config Routines)** (Impact: 11.2)
  * `build_watchos` **(I/O & Config Routines)** (Impact: 11.1)
  * `build_watchos_simulator` **(I/O & Config Routines)** (Impact: 11.1)
  * `build_macos` **(I/O & Config Routines)** (Impact: 8.6)
  * `build_catalyst` **(I/O & Config Routines)** (Impact: 8.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 38
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 321`, Function Declarations `func_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 37`, State Mutation `state_mutation: 16`
* *Architecture:* File & Network I/O `io: 32`, Public / Exported Surface `api: 128`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Locks & Synchronization `sync_locks: 11`, Resource Cleanup (close/free/dispose) `cleanup: 2`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.874
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_generichash/blake2b/ref/blake2b-ref.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.634)
- **Top Global Matches:** file_cluster_16: 5.634, file_cluster_15: 7.513, file_cluster_17: 8.849
- **Magnitude:** 336.8 | **LOC:** 439 | **CtrlFlow:** 16.5% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **10**; blast radius 1.307; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (64.7%), Complexity Load (formerly Cognitive Load) (63.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `blake2b_salt_personal` **(Many-Argument Workhorses)** (Impact: 40.9)
  * `blake2b` **(Many-Argument Workhorses)** (Impact: 36.2)
    * *Intent:* /* inlen, at least, should be uint64_t. Others can be size_t. */
  * `blake2b_init_key_salt_personal` **(Many-Argument Workhorses)** (Impact: 31.4)
  * `blake2b_init_key` **(Many-Argument Workhorses)** (Impact: 17.5)
  * `blake2b_init_salt_personal` **(Many-Argument Workhorses)** (Impact: 17.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 36 instances
* *State Mutation (weighted view):* 122
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 46`, Structural Keywords (return/def/void/export) `structural_boundaries: 35`, Calls & Signatures With Arguments `args: 85`, Function Declarations `func_start: 17`
* *Risk/State:* State Mutation `state_mutation: 50`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 10`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 2`, Immutability (const/readonly/final) `immutability_locks: 37`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.307
  * `Betweenness (structural):` 0.000393 | `Closeness (structural):` 0.085627
  * `Imports (Out-Degree: 8):` assert.h, blake2.h, core.h, common.h, runtime.h, stddef.h, stdint.h, stdlib.h...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_stream/salsa20/xmm6int/u8.h` (CPP | Tier 1.5)
- **Global Archetype:** `file_cluster_2` (Centroid distance: 3.856)
- **Top Global Matches:** file_cluster_2: 3.856, file_cluster_17: 4.445, file_cluster_15: 6.377
- **Magnitude:** 313.26 | **LOC:** 478 | **CtrlFlow:** 0.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); blast radius 0.941; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (79.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (47.2%)
- **Documentation Coverage:** 0.0% of unit weight undocumented
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 8 instances
* *State Mutation (weighted view):* 290
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 3`, Calls & Signatures With Arguments `args: 7`
* *Risk/State:* State Mutation `state_mutation: 274`
* *Architecture:* None
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 19`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 0.941
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.001873
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pynacl-1.6.2/src/libsodium/src/libsodium/include/sodium/private/ed25519_ref10_fe_51.h` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.827)
- **Top Global Matches:** file_cluster_16: 5.827, file_cluster_2: 7.668, file_cluster_15: 8.011
- **Magnitude:** 308.26 | **LOC:** 509 | **CtrlFlow:** 0.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **3**; blast radius 1.728; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (77.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (21.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `fe25519_mul` **(Many-Argument Workhorses)** (Impact: 4.5)
    * *Intent:* */
  * `fe25519_cswap` **(Stateful Encapsulated Methods)** (Impact: 4.1)
    * *Intent:* */
  * `fe25519_sub` **(Stateful Encapsulated Methods)** (Impact: 3.8)
    * *Intent:* */
  * `fe25519_sq` **(Many-Argument Workhorses)** (Impact: 3.7)
    * *Intent:* */
  * `fe25519_sq2` **(Many-Argument Workhorses)** (Impact: 3.7)
    * *Intent:* */
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Structural Keywords (return/def/void/export) `structural_boundaries: 14`, Calls & Signatures With Arguments `args: 14`, Function Declarations `func_start: 14`
* *Risk/State:* State Mutation `state_mutation: 248`
* *Architecture:* Public / Exported Surface `api: 12`, Imports & Includes `import: 3`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 21`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.728
  * `Betweenness (structural):` 0.000107 | `Closeness (structural):` 0.014446
  * `Imports (Out-Degree: 3):` common.h, string.h, utils.h
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_pwhash/argon2/argon2-core.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 6.068)
- **Top Global Matches:** file_cluster_4: 6.068, file_cluster_12: 9.696, file_cluster_16: 10.012
- **Magnitude:** 295.14 | **LOC:** 557 | **CtrlFlow:** 17.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **14**; blast radius 1.691; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (66.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 84.2105% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `argon2_validate_inputs` **(Compute Cores)** (Impact: 51.5)
  * `argon2_initial_hash` **(Many-Argument Workhorses)** (Impact: 22.1)
  * `allocate_memory` **(Many-Argument Workhorses)** (Impact: 21.9)
  * `argon2_initialize` **(Compute Cores)** (Impact: 10.7)
  * `argon2_fill_memory_blocks` **(Compute Cores)** (Impact: 9.7)
**Contextual Mitigations & Amplifications:**
* *Mitigated Memory Allocs:* 2 instances
* *Amplified Cascading Flux:* 40 instances
* *Manual Memory Allocation (weighted view):* 2
* *State Mutation (weighted view):* 122
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 66`, Structural Keywords (return/def/void/export) `structural_boundaries: 60`, Calls & Signatures With Arguments `args: 35`, Function Declarations `func_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 42`, Unreferenced Definitions `unreferenced_by_name: 5`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 5`, Imports & Includes `import: 14`
* *Defense:* Documentation Blocks `doc: 6`, Immutability (const/readonly/final) `immutability_locks: 10`, Resource Cleanup (close/free/dispose) `cleanup: 5`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.691
  * `Betweenness (structural):` 0.002526 | `Closeness (structural):` 0.112832
  * `Imports (Out-Degree: 11):` argon2-core.h, blake2b-long.h, crypto_generichash_blake2b.h, errno.h, common.h, implementations.h, runtime.h, stdint.h...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_pwhash/scryptsalsa208sha256/crypto_scrypt-common.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 7.331)
- **Top Global Matches:** file_cluster_16: 7.331, file_cluster_9: 7.374, file_cluster_15: 8.592
- **Magnitude:** 295.02 | **LOC:** 269 | **CtrlFlow:** 17.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **8**; blast radius 1.342; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.5%), Complexity Load (formerly Cognitive Load) (73.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `escrypt_r` **(Many-Argument Workhorses)** (Impact: 32.3)
  * `escrypt_gensalt_r` **(Many-Argument Workhorses)** (Impact: 30.3)
  * `escrypt_parse_setting` **(Many-Argument Workhorses)** (Impact: 17.0)
  * `encode64` **(Stateful Encapsulated Methods)** (Impact: 14.6)
  * `crypto_pwhash_scryptsalsa208sha256_ll` **(Many-Argument Workhorses)** (Impact: 13.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 53 instances
* *State Mutation (weighted view):* 160
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 29`, Structural Keywords (return/def/void/export) `structural_boundaries: 27`, Calls & Signatures With Arguments `args: 11`, Function Declarations `func_start: 8`
* *Risk/State:* State Mutation `state_mutation: 54`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 8`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 19`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.342
  * `Betweenness (structural):` 5.2e-05 | `Closeness (structural):` 0.004213
  * `Imports (Out-Degree: 10):` crypto_pwhash_scryptsalsa208sha256.h, crypto_scrypt.h, common.h, randombytes.h, runtime.h, stdint.h, string.h, utils.h
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `pynacl-1.6.2/src/libsodium/src/libsodium/randombytes/internal/randombytes_internal_random.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.442)
- **Top Global Matches:** file_cluster_16: 5.442, file_cluster_17: 8.01, file_cluster_15: 8.184
- **Magnitude:** 281.52 | **LOC:** 649 | **CtrlFlow:** 11.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **27**; blast radius 0.874; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (60.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `safe_read` **(Stateful Encapsulated Methods)** (Impact: 17.1)
    * *Intent:* /* LCOV_EXCL_STOP */
  * `randombytes_internal_random_random_dev_open` **(Stateful Encapsulated Methods)** (Impact: 11.8)
    * *Intent:* /* LCOV_EXCL_START */
  * `randombytes_internal_random_stir` **(I/O & Config Routines)** (Impact: 11.4)
    * *Intent:* /* * (Re)seed the generator using the entropy source */
  * `randombytes_getentropy` **(Stateful Encapsulated Methods)** (Impact: 9.7)
  * `randombytes_linux_getrandom` **(Stateful Encapsulated Methods)** (Impact: 9.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 44 instances
* *State Mutation (weighted view):* 144
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 50`, Structural Keywords (return/def/void/export) `structural_boundaries: 68`, Calls & Signatures With Arguments `args: 59`, Function Declarations `func_start: 20`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* State Mutation `state_mutation: 56`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 4`, Imports & Includes `import: 27`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 12`, Immutability (const/readonly/final) `immutability_locks: 18`, Resource Cleanup (close/free/dispose) `cleanup: 4`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.874
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 12):` assert.h, core.h, crypto_core_hchacha20.h, crypto_stream_chacha20.h, errno.h, fcntl.h, immintrin.h, limits.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pynacl-1.6.2/src/libsodium/Makefile.in` (MAKEFILE | Tier 1)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.722)
- **Top Global Matches:** file_cluster_12: 7.722, file_cluster_7: 9.696, file_cluster_11: 10.136
- **Magnitude:** 275.94 | **LOC:** 970 | **CtrlFlow:** 17.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.1%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Debt Markers (formerly Tech Debt) (10.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `distcheck` **(I/O & Config Routines)** (Impact: 33.0)
    * *Intent:* # This target untars the dist file and tries a VPATH configuration. Then # it guarantees that the di...
  * `distdir-am` **(I/O & Config Routines)** (Impact: 26.2)
  * `else` **(I/O & Config Routines)** (Impact: 18.5)
  * `uninstall-pkgconfigDATA` **(I/O & Config Routines)** (Impact: 13.9)
  * `tags-am` **(I/O & Config Routines)** (Impact: 11.4)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 64`, Structural Keywords (return/def/void/export) `structural_boundaries: 327`, Function Declarations `func_start: 97`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, Unreferenced Definitions `unreferenced_by_name: 3`
* *Architecture:* File & Network I/O `io: 42`, Public / Exported Surface `api: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 1`, Resource Cleanup (close/free/dispose) `cleanup: 19`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.874
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_stream/chacha20/ref/chacha20_ref.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_16` (Centroid distance: 5.592)
- **Top Global Matches:** file_cluster_16: 5.592, file_cluster_15: 7.565, file_cluster_17: 7.64
- **Magnitude:** 272.72 | **LOC:** 313 | **CtrlFlow:** 5.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **9**; blast radius 0.874; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (79.7%), Complexity Load (formerly Cognitive Load) (74.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `chacha20_encrypt_bytes` **(Many-Argument Workhorses)** (Impact: 29.5)
  * `stream_ref_xor_ic` **(C Struct Operations)** (Impact: 6.5)
  * `chacha_ivsetup` **(Stateful Encapsulated Methods)** (Impact: 6.4)
  * `stream_ietf_ext_ref_xor_ic` **(C Struct Operations)** (Impact: 6.2)
  * `stream_ref` **(C Struct Operations)** (Impact: 5.4)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 43 instances
* *State Mutation (weighted view):* 199
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 16`, Structural Keywords (return/def/void/export) `structural_boundaries: 22`, Calls & Signatures With Arguments `args: 12`, Function Declarations `func_start: 8`, Class / Struct Declarations `class_start: 7`
* *Risk/State:* State Mutation `state_mutation: 113`
* *Architecture:* Public / Exported Surface `api: 2`, Imports & Includes `import: 9`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 16`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.874
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` stream_chacha20.h, chacha20_ref.h, core.h, crypto_stream_chacha20.h, common.h, stdint.h, stdlib.h, string.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_pwhash/scryptsalsa208sha256/sse/pwhash_scryptsalsa208sha256_sse.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.356)
- **Top Global Matches:** file_cluster_6: 8.356, file_cluster_8: 13.289, file_cluster_4: 14.445
- **Magnitude:** 264.86 | **LOC:** 407 | **CtrlFlow:** 10.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **10**; blast radius 0.874; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (81.1%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (74.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `escrypt_kdf_sse` **(Many-Argument Workhorses)** (Impact: 61.0)
    * *Intent:* /* * escrypt_kdf(local, passwd, passwdlen, salt, saltlen, * N, r, p, buf, buflen): * Compute scrypt(...
  * `smix` **(Many-Argument Workhorses)** (Impact: 20.5)
    * *Intent:* /* * smix(B, r, N, V, XY): * Compute B = SMix_r(B, N). The input B must be 128r bytes in length; * t...
  * `blockmix_salsa8_xor` **(Many-Argument Workhorses)** (Impact: 6.6)
  * `blockmix_salsa8` **(Stateful Encapsulated Methods)** (Impact: 5.9)
    * *Intent:* /* * blockmix_salsa8(Bin, Bout, r): * Compute Bout = BlockMix_{salsa20/8, r}(Bin). * The input Bin m...
  * `integerify` **(Encapsulated Accessors)** (Impact: 2.2)
    * *Intent:* /* * integerify(B, r): * Return the result of parsing B_{2r-1} as a little-endian integer. * Note th...
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 47 instances
* *State Mutation (weighted view):* 163
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 5`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 7`, State Mutation `state_mutation: 69`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 10`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 9`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.874
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 6):` crypto_scrypt.h, pbkdf2-sha256.h, emmintrin.h, errno.h, limits.h, common.h, sse2_64_32.h, stdint.h...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_pwhash/scryptsalsa208sha256/nosse/pwhash_scryptsalsa208sha256_nosse.c` (C | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 7.836)
- **Top Global Matches:** file_cluster_6: 7.836, file_cluster_4: 9.25, file_cluster_16: 15.692
- **Magnitude:** 263.38 | **LOC:** 319 | **CtrlFlow:** 12.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **8**; blast radius 0.874; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (83.7%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (71.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `escrypt_kdf_nosse` **(Many-Argument Workhorses)** (Impact: 60.6)
    * *Intent:* /* * escrypt_kdf(local, passwd, passwdlen, salt, saltlen, * N, r, p, buf, buflen): * Compute scrypt(...
  * `smix` **(Many-Argument Workhorses)** (Impact: 14.7)
    * *Intent:* /* * smix(B, r, N, V, XY): * Compute B = SMix_r(B, N). The input B must be 128r bytes in length; * t...
  * `salsa20_8` **(I/O & Config Routines)** (Impact: 6.7)
    * *Intent:* /* * salsa20_8(B): * Apply the salsa20/8 core to the provided block. */
  * `blockmix_salsa8` **(Stateful Encapsulated Methods)** (Impact: 5.8)
    * *Intent:* /* * blockmix_salsa8(Bin, Bout, X, r): * Compute Bout = BlockMix_{salsa20/8, r}(Bin). * The input Bi...
  * `blkxor` **(Stateful Encapsulated Methods)** (Impact: 4.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 45 instances
* *State Mutation (weighted view):* 162
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 17`, Calls & Signatures With Arguments `args: 22`, Function Declarations `func_start: 7`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 3`, State Mutation `state_mutation: 72`, Unreferenced Definitions `unreferenced_by_name: 1`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 8`
* *Defense:* Immutability (const/readonly/final) `immutability_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 0.874
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 5):` crypto_scrypt.h, pbkdf2-sha256.h, errno.h, limits.h, common.h, stdint.h, stdlib.h, string.h
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `pynacl-1.6.2/src/libsodium/build-aux/compile` (SHELL | Tier 2)
- **Global Archetype:** `file_cluster_7` (Centroid distance: 10.663)
- **Top Global Matches:** file_cluster_7: 10.663, file_cluster_14: 11.458, file_cluster_12: 11.889
- **Magnitude:** 258.48 | **LOC:** 365 | **CtrlFlow:** 14.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** isolated in the scanned graph -- no in-repo artifact imports it and it imports none
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (85.5%), Test Surface (formerly Verification) (80.0%), Complexity Load (formerly Cognitive Load) (65.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `func_file_conv` **(Compute Cores)** (Impact: 19.7)
    * *Intent:* # func_file_conv build_file unneeded_conversions # Convert a $build file to $host form and store it ...
  * `func_cl_wrapper` **(Many-Argument Workhorses)** (Impact: 18.9)
    * *Intent:* # func_cl_wrapper cl arg... # Adjust compile command to suit cl
  * `func_cl_dashl` **(Compute Cores)** (Impact: 11.4)
    * *Intent:* # func_cl_dashl library # Do a library search-path lookup for cl
  * `func_cl_dashL` **(Compute Cores)** (Impact: 4.7)
    * *Intent:* # func_cl_dashL linkdir # Make cl look for libraries in LINKDIR
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 52 instances
* *State Mutation (weighted view):* 160
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 89`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 32`, State Mutation `state_mutation: 56`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* File & Network I/O `io: 3`
* *Defense:* Locks & Synchronization `sync_locks: 1`
* *Network Topology:*
  * `Ecosystem Role:` Isolated/Orphan | `Blast Radius (PageRank, structural):` 0.874
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 0):` None
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `pynacl-1.6.2/src/nacl/secret.py` (PYTHON) | Magnitude: 105.28 | Delta: **0.121** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 122), Structural Keywords (return/def/void/export) (structural_boundaries: 26), State Mutation (state_mutation: 24), Variable Declarations (core_var_decl: 24)
- `pynacl-1.6.2/src/nacl/bindings/crypto_secretstream.py` (PYTHON) | Magnitude: 108.94 | Delta: **0.125** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 193), Variable Declarations (core_var_decl: 46), snake_case Names (design_snake_case: 44), Structural Keywords (return/def/void/export) (structural_boundaries: 21)

### Mixed-Responsibility Refactoring Targets for: file_cluster_11
- `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_stream/xsalsa20/stream_xsalsa20.c` (C) | Magnitude: 24.4 | Delta: **0.001** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 22), Pointers & Addressing (pointers: 14), Structural Keywords (return/def/void/export) (structural_boundaries: 10), Immutability (const/readonly/final) (immutability_locks: 8)
- `pynacl-1.6.2/src/libsodium/test/default/aead_aes256gcm2.c` (C) | Magnitude: 40.9 | Delta: **0.011** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 247), Pointers & Addressing (pointers: 15), State Mutation (state_mutation: 13), Variable Declarations (core_var_decl: 10)
- `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_stream/salsa20/stream_salsa20.c` (C) | Magnitude: 35.58 | Delta: **0.024** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 28), Pointers & Addressing (pointers: 25), Calls & Signatures With Arguments (args: 20), Preprocessor Directives & Macros (macros: 15)
- `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_aead/chacha20poly1305/aead_chacha20poly1305.c` (C) | Magnitude: 190.08 | Delta: **0.037** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 250), Pointers & Addressing (pointers: 106), Immutability (const/readonly/final) (immutability_locks: 39), Structural Keywords (return/def/void/export) (structural_boundaries: 38)
- `pynacl-1.6.2/src/libsodium/test/default/aead_chacha20poly13052.c` (C) | Magnitude: 55.5 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1017), Pointers & Addressing (pointers: 15), State Mutation (state_mutation: 13), Variable Declarations (core_var_decl: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `pynacl-1.6.2/tests/test_secretstream.py` (PYTHON) | Magnitude: 92.54 | Delta: **0.074** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 168), Structural Keywords (return/def/void/export) (structural_boundaries: 73), Variable Declarations (core_var_decl: 57), State Mutation (state_mutation: 54)
- `pynacl-1.6.2/src/libsodium/test/default/kdf_hkdf.c` (C) | Magnitude: 73.54 | Delta: **0.138** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 77), State Mutation (state_mutation: 21), Pointers & Addressing (pointers: 13), Variable Declarations (core_var_decl: 12)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `pynacl-1.6.2/tests/test_public.py` (PYTHON) | Magnitude: 78.54 | Delta: **0.123** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 98), Structural Keywords (return/def/void/export) (structural_boundaries: 42), State Mutation (state_mutation: 40), Variable Declarations (core_var_decl: 34)

### Mixed-Responsibility Refactoring Targets for: file_cluster_14
- `pynacl-1.6.2/src/libsodium/test/default/wasi-test-wrapper.sh` (SHELL) | Magnitude: 95.5 | Delta: **0.128** (centroid distance) | Secondary Pull: `file_cluster_7`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 96), Space Indentation (indent_spaces: 61), Short-Circuit Boolean Operators (short_circuit: 26), Calls & Signatures With Arguments (args: 25)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `pynacl-1.6.2/src/nacl/bindings/crypto_kx.py` (PYTHON) | Magnitude: 48.26 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 112), Variable Declarations (core_var_decl: 26), snake_case Names (design_snake_case: 26), Structural Keywords (return/def/void/export) (structural_boundaries: 17)
- `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_aead/aegis128l/aead_aegis128l.c` (C) | Magnitude: 102.16 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 74), Pointers & Addressing (pointers: 50), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Immutability (const/readonly/final) (immutability_locks: 22)
- `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_aead/aegis256/aead_aegis256.c` (C) | Magnitude: 104.14 | Delta: **0.041** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 73), Pointers & Addressing (pointers: 50), Structural Keywords (return/def/void/export) (structural_boundaries: 22), Immutability (const/readonly/final) (immutability_locks: 22)
- `pynacl-1.6.2/src/libsodium/test/default/core1.c` (C) | Magnitude: 13.86 | Delta: **0.048** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Branches & Conditionals (branch: 4), Defensive Checks (assert/try/guards) (safety: 4), Print / Console Output (debug_prints: 4)
- `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_onetimeauth/poly1305/donna/poly1305_donna32.h` (CPP) | Magnitude: 180.96 | Delta: **0.052** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 165), State Mutation (state_mutation: 126), Variable Declarations (core_var_decl: 75), snake_case Names (design_snake_case: 75)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_pwhash/scryptsalsa208sha256/crypto_scrypt-common.c` (C) | Magnitude: 295.02 | Delta: **0.043** (centroid distance) | Secondary Pull: `file_cluster_9`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 169), Pointers & Addressing (pointers: 65), State Mutation (state_mutation: 54), Variable Declarations (core_var_decl: 30)
- `pynacl-1.6.2/src/libsodium/test/quirks/quirks.h` (C) | Magnitude: 13.44 | Delta: **0.118** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 8), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Pointers & Addressing (pointers: 5), Preprocessor Directives & Macros (macros: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `pynacl-1.6.2/src/libsodium/test/default/sodium_core.c` (C) | Magnitude: 5.62 | Delta: **0.05** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 23), Structural Keywords (return/def/void/export) (structural_boundaries: 16), Explicit Casts & Conversions (explicit_casts: 12), Calls & Signatures With Arguments (args: 6)
- `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_core/softaes/softaes.c` (C) | Magnitude: 137.92 | Delta: **0.059** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 268), State Mutation (state_mutation: 87), Bitwise Operations (bitwise_ops: 60), Explicit Casts & Conversions (explicit_casts: 32)
- `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_generichash/blake2b/ref/blake2b-load-avx2.h` (C) | Magnitude: 164.82 | Delta: **0.072** (centroid distance) | Secondary Pull: `file_cluster_2`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 240), State Mutation (state_mutation: 144), Variable Declarations (core_var_decl: 144), snake_case Names (design_snake_case: 144)
- `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_pwhash/argon2/blamka-round-avx512f.h` (C) | Magnitude: 48.7 | Delta: **0.102** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 110), Calls & Signatures With Arguments (args: 75), Variable Declarations (core_var_decl: 45), Short Names (design_short_vars: 45)
- `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_generichash/blake2b/ref/blake2b-compress-avx2.c` (C) | Magnitude: 5.1 | Delta: **0.113** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Pointers & Addressing (pointers: 13), Preprocessor Directives & Macros (macros: 11), Imports & Includes (import: 10), Space Indentation (indent_spaces: 10)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `pynacl-1.6.2/src/libsodium/test/default/scalarmult.c` (C) | Magnitude: 12.72 | Delta: **0.007** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 48), Defensive Checks (assert/try/guards) (safety: 11), State Mutation (state_mutation: 5), Print / Console Output (debug_prints: 5)
- `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_core/hsalsa20/ref2/core_hsalsa20_ref2.c` (C) | Magnitude: 109.54 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 72), State Mutation (state_mutation: 54), Bitwise Operations (bitwise_ops: 32), Variable Declarations (core_var_decl: 20)
- `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_scalarmult/curve25519/sandy2x/fe51_mul.S` (ASSEMBLY) | Magnitude: 18.3 | Delta: **0.071** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Calls & Signatures With Arguments (args: 146), Structural Keywords (return/def/void/export) (structural_boundaries: 101), Bitwise Operations (bitwise_ops: 16), Function Declarations (func_start: 2)
- `pynacl-1.6.2/src/libsodium/test/default/scalarmult7.c` (C) | Magnitude: 6.24 | Delta: **0.087** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 14), Private Scope (private/static/_name) (encapsulation: 5), State Mutation (state_mutation: 3), Structural Keywords (return/def/void/export) (structural_boundaries: 2)
- `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_core/ed25519/ref10/fe_25_5/constants.h` (C) | Magnitude: 15.46 | Delta: **0.093** (centroid distance) | Secondary Pull: `file_cluster_17`
  * Top Architectural Signatures: Global State (globals: 8), Immutability (const/readonly/final) (immutability_locks: 8), Private Scope (private/static/_name) (encapsulation: 8), Space Indentation (indent_spaces: 8)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_onetimeauth/crypto_onetimeauth.c` (C) | Magnitude: 29.2 | Delta: **0.051** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Pointers & Addressing (pointers: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Calls & Signatures With Arguments (args: 10)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `pynacl-1.6.2/src/libsodium/src/libsodium/sodium/core.c` -> **Severity: 2.435** (Bridge: 0.0245 * Flux: 99.2254%)
- `pynacl-1.6.2/src/libsodium/src/libsodium/sodium/utils.c` -> **Severity: 0.863** (Bridge: 0.0086 * Flux: 99.8914%)
- `pynacl-1.6.2/src/libsodium/src/libsodium/randombytes/randombytes.c` -> **Severity: 0.749** (Bridge: 0.0088 * Flux: 85.0424%)
- `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_aead/aegis256/aead_aegis256.c` -> **Severity: 0.266** (Bridge: 0.0028 * Flux: 95.8808%)
- `pynacl-1.6.2/src/libsodium/src/libsodium/crypto_aead/aegis128l/aead_aegis128l.c` -> **Severity: 0.257** (Bridge: 0.0028 * Flux: 92.605%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `pynacl-1.6.2/src/libsodium/src/libsodium/include/sodium/private/common.h` -> **Severity: 13.884** (Embedded: 0.2211 * Error Risk: 62.7919%)
- `pynacl-1.6.2/src/libsodium/src/libsodium/sodium/utils.c` -> **Severity: 13.686** (Embedded: 0.2123 * Error Risk: 64.4747%)
- `pynacl-1.6.2/src/libsodium/src/libsodium/randombytes/randombytes.c` -> **Severity: 11.108** (Embedded: 0.2015 * Error Risk: 55.1365%)
- `pynacl-1.6.2/src/libsodium/test/default/cmptest.h` -> **Severity: 10.782** (Embedded: 0.1498 * Error Risk: 71.9729%)
- `pynacl-1.6.2/src/libsodium/src/libsodium/sodium/core.c` -> **Severity: 9.924** (Embedded: 0.1694 * Error Risk: 58.5777%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `pynacl-1.6.2/src/libsodium/src/libsodium/include/sodium/private/common.h` -> **Severity: 2713.1** (Blast Radius: 27.131 * Doc Risk: 100.0%)
- `pynacl-1.6.2/src/libsodium/src/libsodium/randombytes/randombytes.c` -> **Severity: 2136.5** (Blast Radius: 21.365 * Doc Risk: 100.0%)
- `pynacl-1.6.2/src/libsodium/test/default/cmptest.h` -> **Severity: 1971.5** (Blast Radius: 19.715 * Doc Risk: 100.0%)
- `pynacl-1.6.2/src/libsodium/src/libsodium/sodium/utils.c` -> **Severity: 1934.4** (Blast Radius: 19.344 * Doc Risk: 100.0%)
- `pynacl-1.6.2/src/libsodium/src/libsodium/sodium/core.c` -> **Severity: 1370.2** (Blast Radius: 13.702 * Doc Risk: 100.0%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 1064 literal sites + 2 sites through wrappers = 1066
- **`memory_alloc`:** 23 literal sites + 1 sites through wrappers = 24

- `usage` (function, debug_prints, primitive): 2 call sites in 1 files -- `pynacl-1.6.2/docs/vectors/c-source/secretstream_test_vector.c`
- `sodium_stackzero` (function, memory_alloc, primitive): 1 call sites in 1 files -- `pynacl-1.6.2/src/libsodium/src/libsodium/sodium/utils.c`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 7096 call pairs -- scoped 26.0%, unique 22.1%, ambiguous 1.5%, external 50.4%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| c | 4025 | 22.9% | 38.5% | 0.7% | 38.0% |
| python | 1830 | 36.7% | 0.0% | 4.4% | 59.0% |
| m4 | 963 | 21.3% | 1.8% | 0.0% | 76.9% |
| shell | 208 | 16.3% | 0.0% | 0.0% | 83.7% |
| zig | 40 | 2.5% | 0.0% | 0.0% | 97.5% |
| cpp | 21 | 38.1% | 9.5% | 0.0% | 52.4% |
| csharp | 9 | 77.8% | 0.0% | 0.0% | 22.2% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 292 source files by call graph, 165 headers by include count, 76 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `pynacl-1.6.2/src/libsodium/src/libsodium/sodium/utils.c` | 96 | 177 | 268 |
| `pynacl-1.6.2/src/libsodium/src/libsodium/randombytes/randombytes.c` | 79 | 98 | 136 |
| `pynacl-1.6.2/src/libsodium/src/libsodium/sodium/codecs.c` | 30 | 42 | 25 |
| `pynacl-1.6.2/src/libsodium/src/libsodium/sodium/core.c` | 25 | 57 | 97 |
| `pynacl-1.6.2/src/nacl/exceptions.py` | 16 | 94 | 82 |

| Header | Files that include it |
|---|---|
| `pynacl-1.6.2/src/libsodium/src/libsodium/include/sodium/private/common.h` | 80 |
| `pynacl-1.6.2/src/libsodium/src/libsodium/include/sodium/export.h` | 75 |
| `pynacl-1.6.2/src/libsodium/src/libsodium/include/sodium/utils.h` | 67 |
| `pynacl-1.6.2/src/libsodium/src/libsodium/include/sodium/randombytes.h` | 50 |
| `pynacl-1.6.2/src/libsodium/src/libsodium/include/sodium/core.h` | 32 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 18 | 18 | 0 |
| hypothesis | 5 | 9 | 0 |
| _pytest | 1 | 2 | 0 |
| cffi | 1 | 1 | 0 |
| nox | 1 | 1 | 0 |
| setuptools | 1 | 3 | 0 |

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
