# ARCHITECTURAL_BRIEF: cryptography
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
- **Scope:** 353 analyzed artifact(s), 77045 LOC.
- **Load-bearing artifact:** `cryptography-46.0.6/src/cryptography/hazmat/primitives/hashes.py` -- 66 in-repo importer(s) depend on it. Changes here propagate furthest.
- **Top orchestrator:** `cryptography-46.0.6/src/rust/src/lib.rs` -- pulls in 93 dependencies, the widest assembly point in the scan.
- **Heaviest artifact:** `cryptography-46.0.6/tests/x509/test_x509_ext.py` at magnitude 2633.06 (structural weight, not risk).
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
| Total Artifacts | 441 |
| Analyzed Artifacts (Scanned) | 353 |
| Excluded Artifacts (Unparsable data, binaries, unsupported formats) | 88 |
| Total LOC | 77045 |
| Volatility Index | 0.0 |
| % Scanned of codebase = | 80.0% |
| Dominant Lang | PYTHON |

## 3.5 MACRO-NETWORK TOPOLOGY (Resilience & Coupling)
| Metric | Value | Interpretation |
|---|---|---|
| Modularity | 0.5809 | High = Clean micro-boundaries. Low = Spaghetti coupling. |
| Assortativity | -0.2375 | Positive = Resilient core. Negative = Fragile single-points-of-failure. |
| Cyclic Density | 15.6% | % of files trapped in dependency loops (Static Friction). |
| Avg Path Length | 2.5259 | Mean import hops from a file to each file it transitively depends on. Higher = Longer dependency chains. |
| Articulation Pts | 17 | Number of single files that, if removed, shatter the network. |

## 4. COMPOSITION
| Lang | Files | LOC | Share |
|---|---|---|---|
| PYTHON | 250 | 54162 | 70.8% |
| RUST | 94 | 21770 | 26.6% |
| GO | 5 | 504 | 1.4% |
| MAKEFILE | 1 | 124 | 0.3% |
| JAVA | 1 | 319 | 0.3% |
| BATCH | 1 | 166 | 0.3% |
| PLAINTEXT | 1 | 0 | 0.3% |

## 4.1 SOURCE ENCODINGS
All 353 parsed files are UTF-8.

## 4.5 REPOSITORY ECOSYSTEM BASELINE (GLOBAL ARCHITECTURE)
> **Assigned Ecosystem Baseline:** `Unvalidated`
> **Architectural Drift Z-Score:** `0.0`
> **Composition Archetype:** `Unvalidated` (z +0.00; from the repo's file-archetype mix)
> **File Composition:** Data / Markup / Trivial 20%, Parameter Forwarders Files 19%, Large Core Modules (2) 13%, Declarative / Non-Code 12%, Generic / Templated Code Files 12%
> **ℹ️ TYPICAL INTERPRETATION:** This repository falls within standard variance (Z-Score between -1.0 and 2.0), representing a typical implementation of this archetype.

## 4.6 FILE ARCHETYPES & STATIC ASSETS
### Active Execution Logic (ML Clusters)
| Archetype | Count | Repo % |
|---|---|---|
| Unclassified | 352 | 99.7% |

### Inert Structural Mass (Static Categories)
| Category | Count | Repo % |
|---|---|---|
| Static: Literature & Documentation | 1 | 0.3% |

## 5. EXCLUDED ARTIFACTS (Unparsable or Shielded Files)
*Total Excluded Artifacts: 88*

**Composition by Extension & Reason:**
- `.rst`: 66x Excluded (Unsupported Extension: '.rst')
- `.toml`: 11x Excluded (Unsupported Extension: '.toml')
- `no_extension`: 4x Excluded (System Exclusion, Hidden Directory, or Dynamic Ignored Dir), 1x Unsupported Format (.undeterminable)
- `.lock`: 1x Excluded (Unsupported Extension: '.lock')
- `.apache`: 1x Excluded (Unsupported Extension: '.APACHE')
- `.bsd`: 1x Excluded (Unsupported Extension: '.BSD')
- `.py`: 1x Excluded (Machine-Generated Source Code Signature: 213 LOC)
- `.mod`: 1x Excluded (Unsupported Extension: '.mod')
- `.typed`: 1x Excluded (Unsupported Extension: '.typed')

## 6. STRUCTURAL SURFACE PROFILE (formerly Risk Exposure) ANALYSIS (0-100%)
| Structural Surface Vector | Min | Max | Mean | Med | Mode |
|---|---|---|---|---|---|
| Complexity Load (formerly Cognitive Load Exposure) | 0.0 | 96.9 | 13.6 | 6.0 | 0.0 |
| Guard Balance (formerly Error & Exception Exposure) | 0.0 | 92.5 | 42.4 | 50.8 | 0.0 |
| Debt Markers (formerly Tech Debt Exposure) | 0.0 | 100.0 | 15.8 | 0.0 | 0.0 |
| Test Surface (formerly Testing Exposure) | 0.0 | 80.0 | 12.6 | 2.3 | 0.0 |
| Connectivity (formerly API Exposure) | 0.0 | 100.0 | 21.7 | 10.8 | 0.0 |
| Concurrency Surface (formerly Concurrency Exposure) | 0.0 | 82.1 | 0.7 | 0.0 | 0.0 |
| Mutation Surface (formerly State Flux Exposure) | 0.0 | 100.0 | 26.9 | 0.0 | 0.0 |
| Dead Code Surface (formerly Commented Logic Exposure) | 0.0 | 8.4 | 0.0 | 0.0 | 0.0 |
| Historical Stability (predictive layer, promotion pending #2987) (formerly Instability Exposure) | 50.0 | 50.0 | 50.0 | 50.0 | 50.0 |
| Historical Churn (predictive layer, promotion pending #2987) (formerly Volatility Exposure) | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |
| Doc Surface (formerly Documentation Exposure) _(coverage)_ | 0.0 | 100.0 | 69.2 | 100.0 | 100.0 |
| Credential Material (formerly Hardcoded Payload Artifacts) | 0.0 | 100.0 | 1.2 | 0.0 | 0.0 |

> `Doc Surface (formerly Documentation Exposure)` is **documentation coverage, not a fragility driver**. It is reported for context beside program length, and is deliberately excluded from the ranked-file drivers in this brief: it measures the share of a file's unit weight a reader cannot recover from documentation, so on a codebase that documents little it sits near ceiling everywhere and describes the repo rather than distinguishing files within it.
> `Spec Alignment (formerly Specification Exposure)` was **not measured** on this scan and is therefore absent above rather than reported as 0 (which would assert full alignment). Enable it with `--spec-alignment` if this codebase uses the corresponding convention.

## 6b. SURFACE FAMILY PROFILE (Tier 1/2/3 -- gitgalaxy#2994)
> Percentile columns elsewhere in this brief that come from the Tier-2 snapshot percentiles are SNAPSHOT-RELATIVE: "87" means this file's value sits at the 87th percentile of THIS repo's files for that surface -- true by construction (Hazen average-rank), not a calibrated 0-100 risk threshold like the section 6 sigmoid scores above. An all-zero surface across the whole repo reads as 0.0 for every file, never a false-median 50.
| Family | Repo Total | Files w/ Signal | P90 File Value | Top File |
|---|---|---|---|---|
| memory | 938 | 78 | 3 | `cryptography-46.0.6/tests/test_utils.py` |
| cleanup | 1675 | 96 | 11 | `cryptography-46.0.6/tests/x509/test_x509.py` |
| guards | 5130 | 207 | 23 | `cryptography-46.0.6/tests/x509/test_x509_ext.py` |
| danger | 1544 | 162 | 11 | `cryptography-46.0.6/src/rust/cryptography-x509-verification/src/types.rs` |
| concurrency | 39 | 13 | 0 | `cryptography-46.0.6/docs/development/custom-vectors/secp256k1/generate_secp256k1.py` |
| connectivity | 5309 | 289 | 29 | `cryptography-46.0.6/tests/x509/test_x509_ext.py` |
| io | 318 | 38 | 1 | `cryptography-46.0.6/tests/hazmat/primitives/test_serialization.py` |
| crypto | 551 | 188 | 4 | `cryptography-46.0.6/src/cryptography/x509/extensions.py` |
| ipc | 5 | 3 | 0 | `cryptography-46.0.6/release.py` |
| time | 408 | 13 | 0 | `cryptography-46.0.6/tests/x509/test_x509.py` |
| serialization | 5 | 5 | 0 | `cryptography-46.0.6/noxfile.py` |
| regex | 19 | 5 | 0 | `cryptography-46.0.6/tests/utils.py` |
| events | 0 | 0 | 0 | - |
| tests | 4870 | 131 | 30 | `cryptography-46.0.6/tests/x509/test_x509_ext.py` |
| docs | 539 | 64 | 2 | `cryptography-46.0.6/src/rust/cryptography-x509-verification/src/types.rs` |
| debt | 466 | 71 | 2 | `cryptography-46.0.6/src/cryptography/x509/extensions.py` |
| mutation | 21485 | 283 | 126 | `cryptography-46.0.6/tests/x509/test_x509_ext.py` |
| dead_code | 1326 | 122 | 8 | `cryptography-46.0.6/tests/x509/test_x509_ext.py` |
| credential | 51 | 12 | 0 | `cryptography-46.0.6/tests/hazmat/primitives/test_ssh.py` |
| threat | 316 | 21 | 0 | `cryptography-46.0.6/tests/x509/test_x509_ext.py` |
| ml_ai | 13 | 1 | 0 | `cryptography-46.0.6/docs/development/custom-vectors/rsa-oaep-sha2/VerifyRSAOAEPSHA2.java` |
| ui | 3 | 1 | 0 | `cryptography-46.0.6/src/cryptography/hazmat/primitives/serialization/ssh.py` |

**Relations (repo medians):**
- `guard_balance_ratio` (guards / (danger + 1)): **0.5455**
- `alloc_cleanup_pairing` (cleanup / (memory + 1)): **0.0**

## 7. ARCHITECTURAL CHOKE POINTS & DEPENDENCIES
### Top I/O Latency Risks
- `cryptography-46.0.6/tests/hazmat/primitives/test_serialization.py` (Hits: 74)
- `cryptography-46.0.6/tests/hazmat/primitives/test_ec.py` (Hits: 31)
- `cryptography-46.0.6/tests/hazmat/primitives/test_ssh.py` (Hits: 28)

### Top 5 Structural Pillars (Highest 'Imported By' / Blast Radius)
These are the most interconnected files relative to the rest of this repository. On a repo with dense internal coupling, that means core load-bearing infrastructure -- changes carry real cascading-break risk. On a repo with a flatter internal architecture, the gap between #1 and #5 may be small, and this list is a weaker signal accordingly; compare the connection counts below before treating it as a verdict.

1. **hashes.py** (`cryptography-46.0.6/src/cryptography/hazmat/primitives/hashes.py`) — 66 inbound connections
2. **exceptions.py** (`cryptography-46.0.6/src/cryptography/exceptions.py`) — 62 inbound connections
3. **utils.py** (`cryptography-46.0.6/tests/utils.py`) — 59 inbound connections
4. **utils.py** (`cryptography-46.0.6/src/cryptography/utils.py`) — 53 inbound connections
5. **error.rs** (`cryptography-46.0.6/src/rust/src/error.rs`) — 38 inbound connections

### Top 5 Orchestrators (Highest 'Imports' / Fragility Index)
These files pull in the most external dependencies. They are highly coupled and fragile to API changes.

1. **lib.rs** (`cryptography-46.0.6/src/rust/src/lib.rs`) — 93 outbound dependencies
2. **mod.rs** (`cryptography-46.0.6/src/rust/cryptography-x509-verification/src/policy/mod.rs`) — 65 outbound dependencies
3. **certificate.rs** (`cryptography-46.0.6/src/rust/src/x509/certificate.rs`) — 54 outbound dependencies
4. **extension.rs** (`cryptography-46.0.6/src/rust/cryptography-x509-verification/src/policy/extension.rs`) — 39 outbound dependencies
5. **pkcs7.rs** (`cryptography-46.0.6/src/rust/src/pkcs7.rs`) — 37 outbound dependencies

## 8. CORE FUNCTION HITLIST (Heaviest Functions)
> *Note: The 'Impact' metric below represents Structural Magnitude (complexity, arguments, and length), NOT operational risk. These are the load-bearing pillars of the logic.*

- `pkey_private_bytes` **(Many-Argument Workhorses)** (@ `cryptography-46.0.6/src/rust/src/backend/utils.rs`) -> Impact: **322.1** | LOC: 203
- `create_ocsp_response` **(Many-Argument Workhorses)** (@ `cryptography-46.0.6/src/rust/src/x509/ocsp_resp.rs`) -> Impact: **167.3** | LOC: 211
- `get_cipher_registry` **(Compute Cores)** (@ `cryptography-46.0.6/src/rust/src/backend/cipher_registry.rs`) -> Impact: **164.5** | LOC: 207
- `pkey_public_bytes` **(Many-Argument Workhorses)** (@ `cryptography-46.0.6/src/rust/src/backend/utils.rs`) -> Impact: **161.3** | LOC: 115
- `parse_cert_ext` **(Many-Argument Workhorses)** (@ `cryptography-46.0.6/src/rust/src/x509/certificate.rs`) -> Impact: **151.0** | LOC: 179
- `setup_signature_ctx` **(Many-Argument Workhorses)** (@ `cryptography-46.0.6/src/rust/src/backend/rsa.rs`) -> Impact: **146.3** | LOC: 122
- `encode_extension` **(Many-Argument Workhorses)** (@ `cryptography-46.0.6/src/rust/src/x509/extensions.rs`) -> Impact: **145.2** | LOC: 184
- `sign_and_serialize` **(Many-Argument Workhorses)** (@ `cryptography-46.0.6/src/rust/src/pkcs7.rs`) -> Impact: **123.9** | LOC: 198
- `serialize_key_and_certificates` **(Many-Argument Workhorses)** (@ `cryptography-46.0.6/src/rust/src/pkcs12.rs`) -> Impact: **114.6** | LOC: 123
- `new` **(Many-Argument Workhorses)** (@ `cryptography-46.0.6/src/rust/src/backend/ciphers.rs`) -> Impact: **112.4** | LOC: 101

*Function archetypes referenced above:*
  * **Compute Cores**: dense algorithmic logic (high decision density per line)
  * **Many-Argument Workhorses**: large, many-parameter procedural function doing heavy lifting

## 9. DIRECTORY GROUPS (Top 10 Heaviest Modules)
| Folder Path | Files | Total Impact | Avg Complexity Load | Avg Debt Markers |
|---|---|---|---|---|
| `cryptography-46.0.6/tests/hazmat/primitives` | 48 | 8816.84 | 11.3% | 0.0% |
| `cryptography-46.0.6/tests/x509` | 7 | 5905.4 | 8.19% | 0.0% |
| `cryptography-46.0.6/src/rust/src/backend` | 20 | 4436.16 | 13.66% | 32.16% |
| `cryptography-46.0.6/src/rust/src/x509` | 11 | 3507.5 | 16.1% | 3.86% |
| `cryptography-46.0.6/src/cryptography/x509` | 9 | 3038.1 | 19.59% | 33.41% |
| `cryptography-46.0.6/tests` | 10 | 1879.02 | 9.33% | 0.0% |
| `cryptography-46.0.6/src/rust/src` | 12 | 1834.16 | 9.79% | 5.11% |
| `cryptography-46.0.6/src/cryptography/hazmat/primitives/serialization` | 5 | 1457.16 | 19.28% | 13.81% |
| `cryptography-46.0.6/src/rust/cryptography-x509/src` | 13 | 828.56 | 1.69% | 1.97% |
| `cryptography-46.0.6/src/cryptography/hazmat/primitives/asymmetric` | 12 | 775.84 | 14.14% | 39.71% |

## 10. TARGETED STRUCTURAL SURFACE VECTORS (formerly Risk Vectors, Top 5 by Surface)
### Highest Debt Markers (formerly Tech Debt; Fragile/Planned)
- `cryptography-46.0.6/src/cryptography/hazmat/bindings/_rust/__init__.pyi` -> **100.0%** Exposure
- `cryptography-46.0.6/src/cryptography/hazmat/bindings/_rust/ocsp.pyi` -> **100.0%** Exposure
- `cryptography-46.0.6/src/cryptography/hazmat/bindings/_rust/openssl/aead.pyi` -> **100.0%** Exposure
- `cryptography-46.0.6/src/cryptography/hazmat/bindings/_rust/openssl/ec.pyi` -> **100.0%** Exposure
- `cryptography-46.0.6/src/cryptography/hazmat/bindings/_rust/openssl/kdf.pyi` -> **100.0%** Exposure
### Highest Mutation Surface (formerly State Flux; Mutation/Volatility)
- `cryptography-46.0.6/docs/_ext/linkcode_res.py` -> **100.0%** Exposure
- `cryptography-46.0.6/docs/development/custom-vectors/aes-192-gcm-siv/generate_aes192gcmsiv.py` -> **100.0%** Exposure
- `cryptography-46.0.6/docs/development/custom-vectors/arc4/generate_arc4.py` -> **100.0%** Exposure
- `cryptography-46.0.6/docs/development/custom-vectors/cast5/generate_cast5.py` -> **100.0%** Exposure
- `cryptography-46.0.6/docs/development/custom-vectors/chacha20/generate_chacha20_overflow.py` -> **100.0%** Exposure
### Highest Design Slop (Dead & Duplicated Logic)
- `cryptography-46.0.6/tests/x509/test_x509_ext.py` -> **170** Orphaned Functions | **0** Duplicates
- `cryptography-46.0.6/tests/hazmat/primitives/test_ssh.py` -> **92** Orphaned Functions | **0** Duplicates
- `cryptography-46.0.6/src/cryptography/x509/extensions.py` -> **0** Orphaned Functions | **88** Duplicates
- `cryptography-46.0.6/src/cryptography/hazmat/bindings/_rust/x509.pyi` -> **51** Orphaned Functions | **36** Duplicates
- `cryptography-46.0.6/tests/hazmat/primitives/test_pkcs7.py` -> **78** Orphaned Functions | **0** Duplicates

## 10.6 WEAPONIZABLE SURFACE EXPOSURES (RULE-BASED SAST)
> Secondary Evidence: The following files tripped specific static threat signatures. Use these to see which static signatures each file tripped.

### Credential Material (formerly Hardcoded Payload Artifacts)
- `cryptography-46.0.6/src/rust/cryptography-x509-verification/src/ops.rs` -> **99.9977%** Exposure
- `cryptography-46.0.6/tests/hazmat/primitives/test_ssh.py` -> **99.2548%** Exposure
- `cryptography-46.0.6/src/rust/cryptography-x509-verification/src/certificate.rs` -> **99.0918%** Exposure
- `cryptography-46.0.6/tests/hazmat/primitives/test_serialization.py` -> **52.3975%** Exposure
- `cryptography-46.0.6/src/cryptography/hazmat/primitives/serialization/ssh.py` -> **18.8232%** Exposure

## 10.7 ECOSYSTEM SECURITY AUDITS
> **AI CONTEXT:** High-level perimeter defense metrics from the X-Ray, Import Policy Gate, and API Network Mapper.

### ☢️ X-Ray & 🧱 Import Policy Gate
- **Binary Anomalies (X-Ray):** `0` (High entropy, packed payloads, or magic byte mismatches).
- **Blacklisted Dependencies:** `0` explicitly banned packages imported.
- **Unknown Dependencies:** `2132` packages imported that bypass the dependency whitelist.

## 11. RANKED ARTIFACTS (Top 25 by Structural Magnitude)
> Ranked by Structural Magnitude: the file's structural weight and centralization within the system. Magnitude is **not** a risk score and is independent of the surface vectors in section 6. Each entry carries a **Blast Radius** line stating what a change to it would reach -- that, not the vector percentages, is the actionable part.

### `cryptography-46.0.6/tests/x509/test_x509_ext.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 10.399)
- **Top Global Matches:** file_cluster_12: 10.399, file_cluster_15: 11.2, file_cluster_16: 12.224
- **Magnitude:** 2633.06 | **LOC:** 7507 | **CtrlFlow:** 0.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **19**; blast radius 1.061; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (43.3%), Connectivity (formerly Api Exposure) (14.1%), Complexity Load (formerly Cognitive Load) (10.3%)
- **Documentation Coverage:** 99.7875% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_public_bytes` **(I/O & Config Routines)** (Impact: 6.4)
  * `test_ne` **(I/O & Config Routines)** (Impact: 6.1)
  * `test_hash` **(I/O & Config Routines)** (Impact: 5.4)
  * `test_certbuilder` **(Many-Argument Workhorses)** (Impact: 5.2)
  * `test_certbuilder` **(Many-Argument Workhorses)** (Impact: 5.0)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 5 instances
* *State Mutation (weighted view):* 930
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 5`, Structural Keywords (return/def/void/export) `structural_boundaries: 1442`, Calls & Signatures With Arguments `args: 480`, Function Declarations `func_start: 470`, Class / Struct Declarations `class_start: 67`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 81`, State Mutation `state_mutation: 920`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 170`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 537`, Imports & Includes `import: 19`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 738`, Documentation Blocks `doc: 1`, Test Assertions `test: 614`, Immutability (const/readonly/final) `immutability_locks: 48`, Resource Cleanup (close/free/dispose) `cleanup: 137`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.061
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 16):` ..hazmat.primitives.test_ec, ..hazmat.primitives.test_rsa, ..utils, .test_x509, binascii, cryptography, cryptography.hazmat._oid, cryptography.hazmat.bindings._rust...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cryptography-46.0.6/tests/x509/test_x509.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_15` (Centroid distance: 7.542)
- **Top Global Matches:** file_cluster_15: 7.542, file_cluster_12: 7.581, file_cluster_16: 8.907
- **Magnitude:** 2185.2 | **LOC:** 6963 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **5** in-repo importer(s); it depends on **22**; blast radius 1.394; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (88.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (41.3%), Complexity Load (formerly Cognitive Load) (9.3%)
- **Documentation Coverage:** 98.503% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_build_cert` **(Many-Argument Workhorses)** (Impact: 9.3)
  * `test_subject_dn_asn1_types` **(Many-Argument Workhorses)** (Impact: 8.6)
  * `test_revoked_extensions` **(Defensive Guards)** (Impact: 8.2)
  * `test_build_cert_with_ec_private_key` **(Many-Argument Workhorses)** (Impact: 7.8)
  * `_generate_ca_and_leaf` **(Stateful Encapsulated Methods)** (Impact: 7.2)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 802
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 1158`, Calls & Signatures With Arguments `args: 374`, Function Declarations `func_start: 336`, Class / Struct Declarations `class_start: 26`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 43`, State Mutation `state_mutation: 758`
* *Architecture:* File & Network I/O `io: 10`, Public / Exported Surface `api: 358`, Imports & Includes `import: 22`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 742`, Documentation Blocks `doc: 7`, Test Assertions `test: 549`, Immutability (const/readonly/final) `immutability_locks: 4`, Resource Cleanup (close/free/dispose) `cleanup: 170`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.394
  * `Betweenness (structural):` 0.000852 | `Closeness (structural):` 0.014205
  * `Imports (Out-Degree: 30):` ..hazmat.primitives.fixtures_dsa, ..hazmat.primitives.fixtures_ec, ..hazmat.primitives.fixtures_rsa, ..hazmat.primitives.test_ec, ..hazmat.primitives.test_rsa, ..utils, binascii, copy...
  * `Imported By (In-Degree: 5):` (Excluded from Brief to save tokens)

### `cryptography-46.0.6/src/cryptography/x509/extensions.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 8.532)
- **Top Global Matches:** file_cluster_0: 8.532, file_cluster_15: 9.874, file_cluster_16: 9.965
- **Magnitude:** 1664.84 | **LOC:** 2529 | **CtrlFlow:** 14.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **17**; blast radius 2.52; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (100.0%), Mutation Surface (formerly State Flux) (98.9%), Connectivity (formerly Api Exposure) (58.4%), Guard Balance (formerly Safety Score) (52.8%)
- **Documentation Coverage:** 99.5546% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 55.2)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 54.3)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 33.9)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 24.1)
  * `__init__` **(Stateful Encapsulated Methods)** (Impact: 21.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 72 instances
* *State Mutation (weighted view):* 335
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 187`, Structural Keywords (return/def/void/export) `structural_boundaries: 761`, Calls & Signatures With Arguments `args: 309`, Function Declarations `func_start: 309`, Class / Struct Declarations `class_start: 48`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 1`, State Mutation `state_mutation: 191`, Duplicated Logic `duplicate_logic: 88`
* *Architecture:* Public / Exported Surface `api: 181`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 114`, Documentation Blocks `doc: 1`, Immutability (const/readonly/final) `immutability_locks: 6`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.52
  * `Betweenness (structural):` 0.001448 | `Closeness (structural):` 0.039773
  * `Imports (Out-Degree: 12):` __future__, abc, collections.abc, cryptography, cryptography.hazmat.bindings._rust, cryptography.hazmat.primitives, cryptography.hazmat.primitives.asymmetric.ec, cryptography.hazmat.primitives.asymmetric.rsa...
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `cryptography-46.0.6/tests/utils.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 11.223)
- **Top Global Matches:** file_cluster_6: 11.223, file_cluster_8: 13.087, file_cluster_4: 17.586
- **Magnitude:** 1330.78 | **LOC:** 977 | **CtrlFlow:** 32.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **59** in-repo importer(s); it depends on **10**; blast radius 17.853; role: Pure Producer (Foundation)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (92.5%), Connectivity (formerly Api Exposure) (90.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (33.9%)
- **Documentation Coverage:** 62.963% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `load_pkcs1_vectors` **(Compute Cores)** (Impact: 59.8)
    * *Intent:* """ Loads data out of RSA PKCS #1 vector files. """
  * `load_kasvs_ecdh_vectors` **(Compute Cores)** (Impact: 47.7)
    * *Intent:* """ Loads data out of the KASVS key exchange vector data """
  * `load_rsa_nist_vectors` **(Type Conversions)** (Impact: 32.5)
  * `load_nist_ccm_vectors` **(Compute Cores)** (Impact: 30.4)
  * `load_fips_dsa_sig_vectors` **(Compute Cores)** (Impact: 29.6)
    * *Intent:* """ Loads data out of the FIPS DSA SigVer vector files. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 282 instances
* *State Mutation (weighted view):* 866
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 208`, Structural Keywords (return/def/void/export) `structural_boundaries: 120`, Calls & Signatures With Arguments `args: 27`, Function Declarations `func_start: 27`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 40`, State Mutation `state_mutation: 302`
* *Architecture:* File & Network I/O `io: 1`, Public / Exported Surface `api: 28`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 17`, Documentation Blocks `doc: 10`, Test Assertions `test: 3`, Resource Cleanup (close/free/dispose) `cleanup: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Producer (Foundation) | `Blast Radius (PageRank, structural):` 17.853
  * `Betweenness (structural):` 0.000156 | `Closeness (structural):` 0.175606
  * `Imports (Out-Degree: 1):` binascii, collections, contextlib, cryptography.exceptions, cryptography_vectors, json, os, pytest...
  * `Imported By (In-Degree: 59):` (Excluded from Brief to save tokens)

### `cryptography-46.0.6/src/cryptography/hazmat/primitives/serialization/ssh.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 8.229)
- **Top Global Matches:** file_cluster_12: 8.229, file_cluster_4: 8.343, file_cluster_16: 8.809
- **Magnitude:** 1133.0 | **LOC:** 1620 | **CtrlFlow:** 11.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **16**; blast radius 2.784; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (100.0%), Guard Balance (formerly Safety Score) (68.8%), Complexity Load (formerly Cognitive Load) (55.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 78.9116% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `load_ssh_private_key` **(Many-Argument Workhorses)** (Impact: 50.3)
  * `sign` **(Many-Argument Workhorses)** (Impact: 43.2)
  * `_load_ssh_public_identity` **(Many-Argument Workhorses)** (Impact: 34.1)
  * `_serialize_ssh_private_key` **(Many-Argument Workhorses)** (Impact: 17.8)
  * `valid_principals` **(Compute Cores)** (Impact: 13.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 141 instances
* *State Mutation (weighted view):* 572
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 130`, Structural Keywords (return/def/void/export) `structural_boundaries: 204`, Calls & Signatures With Arguments `args: 86`, Function Declarations `func_start: 84`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 290`
* *Architecture:* Public / Exported Surface `api: 66`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 47`, Documentation Blocks `doc: 51`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 2.784
  * `Betweenness (structural):` 0.003496 | `Closeness (structural):` 0.074841
  * `Imports (Out-Degree: 18):` __future__, base64, bcrypt, binascii, cryptography, cryptography.exceptions, cryptography.hazmat.primitives, cryptography.hazmat.primitives.asymmetric...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `cryptography-46.0.6/tests/hazmat/primitives/test_rsa.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.855)
- **Top Global Matches:** file_cluster_12: 7.855, file_cluster_15: 8.169, file_cluster_13: 8.479
- **Magnitude:** 876.62 | **LOC:** 2798 | **CtrlFlow:** 1.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **7** in-repo importer(s); it depends on **13**; blast radius 1.461; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (85.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (48.1%), Complexity Load (formerly Cognitive Load) (9.9%)
- **Documentation Coverage:** 99.1736% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_generate_rsa_keys` **(Defensive Guards)** (Impact: 9.5)
  * `test_decrypt_oaep_sha2_vectors` **(Many-Argument Workhorses)** (Impact: 7.5)
  * `_build_oaep_sha2_vectors` **(I/O & Config Routines)** (Impact: 6.6)
  * `test_pss_signing` **(Many-Argument Workhorses)** (Impact: 6.2)
  * `test_rsa_encrypt_oaep_sha2` **(Defensive Guards)** (Impact: 5.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 337
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 21`, Structural Keywords (return/def/void/export) `structural_boundaries: 353`, Calls & Signatures With Arguments `args: 196`, Function Declarations `func_start: 123`, Class / Struct Declarations `class_start: 17`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 18`, State Mutation `state_mutation: 303`
* *Architecture:* File & Network I/O `io: 5`, Public / Exported Surface `api: 136`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 100`, Documentation Blocks `doc: 1`, Test Assertions `test: 289`, Resource Cleanup (close/free/dispose) `cleanup: 91`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.461
  * `Betweenness (structural):` 0.000572 | `Closeness (structural):` 0.020919
  * `Imports (Out-Degree: 12):` ...doubles, ...utils, .fixtures_rsa, .utils, binascii, copy, cryptography.exceptions, cryptography.hazmat.primitives...
  * `Imported By (In-Degree: 7):` (Excluded from Brief to save tokens)

### `cryptography-46.0.6/tests/hazmat/primitives/test_ssh.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.475)
- **Top Global Matches:** file_cluster_12: 7.475, file_cluster_15: 8.452, file_cluster_10: 8.843
- **Magnitude:** 802.98 | **LOC:** 1975 | **CtrlFlow:** 2.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 1.061; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (99.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.6%), Complexity Load (formerly Cognitive Load) (17.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `make_file` **(Many-Argument Workhorses)** (Impact: 32.2)
  * `test_load_ssh_public_key` **(Many-Argument Workhorses)** (Impact: 28.7)
  * `test_load_ssh_private_key` **(Many-Argument Workhorses)** (Impact: 28.4)
  * `test_dsa_private_key_sizes` **(Defensive Guards)** (Impact: 7.8)
  * `test_invalid_signature` **(Defensive Guards)** (Impact: 6.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 36 instances
* *State Mutation (weighted view):* 328
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 31`, Structural Keywords (return/def/void/export) `structural_boundaries: 368`, Calls & Signatures With Arguments `args: 146`, Function Declarations `func_start: 98`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 19`, State Mutation `state_mutation: 256`, TODO / Stub Markers `planned_debt: 2`, Unreferenced Definitions `unreferenced_by_name: 92`
* *Architecture:* File & Network I/O `io: 28`, Public / Exported Surface `api: 108`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 131`, Documentation Blocks `doc: 1`, Test Assertions `test: 240`, Resource Cleanup (close/free/dispose) `cleanup: 117`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.061
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 15):` ...doubles, ...utils, .fixtures_rsa, .test_ec, .test_rsa, base64, cryptography, cryptography.exceptions...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cryptography-46.0.6/tests/hazmat/primitives/test_aead.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.712)
- **Top Global Matches:** file_cluster_12: 6.712, file_cluster_15: 8.4, file_cluster_13: 9.062
- **Magnitude:** 754.0 | **LOC:** 1060 | **CtrlFlow:** 5.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **10**; blast radius 1.445; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (76.3%), Guard Balance (formerly Safety Score) (59.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (41.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_vectors` **(Defensive Guards)** (Impact: 13.3)
  * `test_boringssl_vectors` **(Defensive Guards)** (Impact: 13.2)
  * `test_vectors` **(Defensive Guards)** (Impact: 11.6)
  * `test_vectors_invalid` **(Many-Argument Workhorses)** (Impact: 11.6)
  * `test_vectors` **(Many-Argument Workhorses)** (Impact: 9.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 60 instances
* *State Mutation (weighted view):* 421
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 37`, Structural Keywords (return/def/void/export) `structural_boundaries: 250`, Calls & Signatures With Arguments `args: 67`, Function Declarations `func_start: 67`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 14`, State Mutation `state_mutation: 301`
* *Architecture:* Public / Exported Surface `api: 71`, Imports & Includes `import: 10`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 59`, Test Assertions `test: 173`, Resource Cleanup (close/free/dispose) `cleanup: 98`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.445
  * `Betweenness (structural):` 0.000801 | `Closeness (structural):` 0.008523
  * `Imports (Out-Degree: 5):` ...utils, .utils, binascii, cryptography.exceptions, cryptography.hazmat.bindings._rust, cryptography.hazmat.primitives.ciphers.aead, mmap, os...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `cryptography-46.0.6/src/rust/src/x509/certificate.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.622)
- **Top Global Matches:** file_cluster_4: 8.622, file_cluster_0: 10.038, file_cluster_16: 11.519
- **Magnitude:** 731.24 | **LOC:** 1091 | **CtrlFlow:** 27.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **54**; blast radius 1.916; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (50.8%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (41.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `parse_cert_ext` **(Many-Argument Workhorses)** (Impact: 151.0)
  * `create_x509_certificate` **(Many-Argument Workhorses)** (Impact: 75.4)
  * `parse_profession_infos` **(Defensive Guards)** (Impact: 30.0)
  * `parse_user_notice` **(Defensive Guards)** (Impact: 21.8)
  * `parse_admissions` **(Defensive Guards)** (Impact: 18.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 16 instances
* *State Mutation (weighted view):* 48
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 268`, Structural Keywords (return/def/void/export) `structural_boundaries: 175`, Calls & Signatures With Arguments `args: 48`, Function Declarations `func_start: 50`, Class / Struct Declarations `class_start: 2`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 16`, TODO / Stub Markers `planned_debt: 1`, FIXME / HACK Markers `fragile_debt: 1`
* *Architecture:* Public / Exported Surface `api: 34`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 23`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.916
  * `Betweenness (structural):` 0.002343 | `Closeness (structural):` 0.036818
  * `Imports (Out-Degree: 19):` crate::asn1::big_byte_slice_to_py_int, crate::asn1::encode_der_data, crate::asn1::oid_to_py_oid, crate::asn1::py_uint_to_big_endian_bytes, crate::backend::hashes, crate::backend::keys, crate::error::CryptographyError, crate::error::CryptographyResult...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `cryptography-46.0.6/src/rust/src/backend/rsa.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 10.433)
- **Top Global Matches:** file_cluster_4: 10.433, file_cluster_6: 10.664, file_cluster_5: 14.118
- **Magnitude:** 654.58 | **LOC:** 834 | **CtrlFlow:** 31.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **3** in-repo importer(s); it depends on **16**; blast radius 1.206; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (54.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (34.6%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `setup_signature_ctx` **(Many-Argument Workhorses)** (Impact: 146.3)
  * `check_private_key_components` **(Many-Argument Workhorses)** (Impact: 97.2)
  * `setup_encryption_ctx` **(Many-Argument Workhorses)** (Impact: 70.0)
  * `private_numbers` **(Compute Cores)** (Impact: 32.5)
  * `private_key` **(Many-Argument Workhorses)** (Impact: 30.9)
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 215`, Structural Keywords (return/def/void/export) `structural_boundaries: 134`, Calls & Signatures With Arguments `args: 45`, Function Declarations `func_start: 33`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 23`, State Mutation `state_mutation: 4`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Test Assertions `test: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.206
  * `Betweenness (structural):` 0.000824 | `Closeness (structural):` 0.020511
  * `Imports (Out-Degree: 6):` crate::backend::hashes, crate::backend::utils, crate::buf::CffiBuf, crate::error::CryptographyError, crate::error::CryptographyResult, crate::exceptions, crate::types, pyo3::types::PyAnyMethods...
  * `Imported By (In-Degree: 3):` (Excluded from Brief to save tokens)

### `cryptography-46.0.6/src/rust/src/x509/extensions.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 12.869)
- **Top Global Matches:** file_cluster_8: 12.869, file_cluster_3: 14.65, file_cluster_6: 24.561
- **Magnitude:** 642.24 | **LOC:** 768 | **CtrlFlow:** 37.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **15**; blast radius 1.426; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (52.8%), Mutation Surface (formerly State Flux) (51.9%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `encode_extension` **(Many-Argument Workhorses)** (Impact: 145.2)
  * `encode_certificate_policies` **(Compute Cores)** (Impact: 65.2)
  * `encode_profession_info` **(Many-Argument Workhorses)** (Impact: 61.3)
  * `encode_issuing_distribution_point` **(Compute Cores)** (Impact: 56.6)
  * `encode_key_usage` **(Compute Cores)** (Impact: 50.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 15 instances
* *State Mutation (weighted view):* 45
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 275`, Structural Keywords (return/def/void/export) `structural_boundaries: 192`, Calls & Signatures With Arguments `args: 16`, Function Declarations `func_start: 15`, Class / Struct Declarations `class_start: 3`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 15`
* *Architecture:* Public / Exported Surface `api: 4`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.426
  * `Betweenness (structural):` 0.000202 | `Closeness (structural):` 0.029692
  * `Imports (Out-Degree: 13):` crate::asn1::py_oid_to_oid, crate::asn1::py_uint_to_big_endian_bytes, crate::error::CryptographyError, crate::error::CryptographyResult, crate::types, crate::x509, crate::x509::certificate, crate::x509::sct...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `cryptography-46.0.6/tests/hazmat/primitives/test_ec.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.669)
- **Top Global Matches:** file_cluster_12: 7.669, file_cluster_15: 8.332, file_cluster_10: 8.656
- **Magnitude:** 631.64 | **LOC:** 1582 | **CtrlFlow:** 2.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **6** in-repo importer(s); it depends on **17**; blast radius 1.495; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Connectivity (formerly Api Exposure) (80.6%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (47.5%), Complexity Load (formerly Cognitive Load) (16.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_key_exchange_with_vectors` **(Many-Argument Workhorses)** (Impact: 22.9)
  * `test_deterministic_nonce` **(Many-Argument Workhorses)** (Impact: 17.6)
  * `test_signature_failures` **(Many-Argument Workhorses)** (Impact: 9.3)
  * `test_signing_with_example_keys` **(Many-Argument Workhorses)** (Impact: 5.7)
  * `test_with_numbers` **(Defensive Guards)** (Impact: 5.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 22 instances
* *State Mutation (weighted view):* 254
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 26`, Structural Keywords (return/def/void/export) `structural_boundaries: 278`, Calls & Signatures With Arguments `args: 117`, Function Declarations `func_start: 85`, Class / Struct Declarations `class_start: 8`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 11`, State Mutation `state_mutation: 210`
* *Architecture:* File & Network I/O `io: 31`, Public / Exported Surface `api: 90`, Imports & Includes `import: 18`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 96`, Documentation Blocks `doc: 2`, Test Assertions `test: 165`, Resource Cleanup (close/free/dispose) `cleanup: 68`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.495
  * `Betweenness (structural):` 0.000868 | `Closeness (structural):` 0.019176
  * `Imports (Out-Degree: 13):` ...doubles, ...utils, .fixtures_ec, .utils, binascii, copy, cryptography, cryptography.hazmat.bindings._rust...
  * `Imported By (In-Degree: 6):` (Excluded from Brief to save tokens)

### `cryptography-46.0.6/tests/hazmat/primitives/test_pkcs7.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.561)
- **Top Global Matches:** file_cluster_12: 6.561, file_cluster_5: 8.772, file_cluster_15: 9.445
- **Magnitude:** 622.12 | **LOC:** 1520 | **CtrlFlow:** 1.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **17**; blast radius 1.061; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Guard Balance (formerly Safety Score) (50.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Complexity Load (formerly Cognitive Load) (17.7%), Connectivity (formerly Api Exposure) (12.2%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_smime_encrypt_smime_encoding` **(Defensive Guards)** (Impact: 10.2)
  * `test_smime_encrypt_der_encoding` **(Defensive Guards)** (Impact: 9.7)
  * `test_smime_encrypt_pem_encoding` **(Many-Argument Workhorses)** (Impact: 9.1)
  * `test_rsa_pkcs_padding_options` **(Defensive Guards)** (Impact: 8.7)
  * `test_load_pkcs7_der` **(Defensive Guards)** (Impact: 7.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 249
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 14`, Structural Keywords (return/def/void/export) `structural_boundaries: 256`, Calls & Signatures With Arguments `args: 121`, Function Declarations `func_start: 87`, Class / Struct Declarations `class_start: 9`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 29`, State Mutation `state_mutation: 227`, Unreferenced Definitions `unreferenced_by_name: 78`
* *Architecture:* File & Network I/O `io: 25`, Public / Exported Surface `api: 95`, Imports & Includes `import: 17`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 82`, Test Assertions `test: 158`, Resource Cleanup (close/free/dispose) `cleanup: 54`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.061
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 15):` ...hazmat.primitives.fixtures_rsa, ...hazmat.primitives.test_rsa, ...utils, contextlib, cryptography, cryptography.exceptions, cryptography.hazmat.bindings._rust, cryptography.hazmat.primitives...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cryptography-46.0.6/tests/x509/test_ocsp.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 7.241)
- **Top Global Matches:** file_cluster_12: 7.241, file_cluster_15: 8.864, file_cluster_16: 9.732
- **Magnitude:** 611.76 | **LOC:** 1762 | **CtrlFlow:** 0.4% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **15**; blast radius 1.061; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (46.4%), Complexity Load (formerly Cognitive Load) (14.0%), Connectivity (formerly Api Exposure) (11.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_multi_valued_responses` **(Defensive Guards)** (Impact: 8.7)
  * `_check_ocsp_response_times` **(Stateful Encapsulated Methods)** (Impact: 8.1)
  * `test_invalid_add_response` **(I/O & Config Routines)** (Impact: 7.3)
  * `_generate_root` **(Stateful Encapsulated Methods)** (Impact: 4.8)
  * `test_load_response` **(Defensive Guards)** (Impact: 4.6)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 278
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 7`, Structural Keywords (return/def/void/export) `structural_boundaries: 351`, Calls & Signatures With Arguments `args: 90`, Function Declarations `func_start: 83`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 24`, State Mutation `state_mutation: 270`, Unreferenced Definitions `unreferenced_by_name: 75`
* *Architecture:* File & Network I/O `io: 3`, Public / Exported Surface `api: 85`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 142`, Test Assertions `test: 185`, Resource Cleanup (close/free/dispose) `cleanup: 98`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.061
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 19):` ..hazmat.primitives.fixtures_ec, ..utils, .test_x509, base64, cryptography, cryptography.exceptions, cryptography.hazmat.backends.openssl.backend, cryptography.hazmat.primitives...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cryptography-46.0.6/src/rust/src/pkcs12.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.28)
- **Top Global Matches:** file_cluster_8: 7.28, file_cluster_6: 14.229, file_cluster_4: 22.668
- **Magnitude:** 594.84 | **LOC:** 830 | **CtrlFlow:** 25.6% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **28**; blast radius 1.119; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (89.1%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `serialize_key_and_certificates` **(Many-Argument Workhorses)** (Impact: 114.6)
  * `decode_encryption_algorithm` **(Compute Cores)** (Impact: 69.6)
  * `serialize_safebags` **(Many-Argument Workhorses)** (Impact: 60.5)
  * `load_pkcs12` **(Many-Argument Workhorses)** (Impact: 52.2)
  * `encrypt` **(Many-Argument Workhorses)** (Impact: 45.3)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 28 instances
* *State Mutation (weighted view):* 84
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 188`, Structural Keywords (return/def/void/export) `structural_boundaries: 149`, Calls & Signatures With Arguments `args: 30`, Function Declarations `func_start: 17`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 28`
* *Architecture:* Public / Exported Surface `api: 5`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 19`, Test Assertions `test: 3`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.119
  * `Betweenness (structural):` 9.5e-05 | `Closeness (structural):` 0.005682
  * `Imports (Out-Degree: 16):` crate::backend::ciphers, crate::backend::hashes, crate::backend::hmac, crate::backend::kdf, crate::backend::keys, crate::buf::CffiBuf, crate::error::CryptographyError, crate::error::CryptographyResult...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `cryptography-46.0.6/src/rust/src/backend/utils.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.743)
- **Top Global Matches:** file_cluster_8: 7.743, file_cluster_6: 13.746, file_cluster_4: 22.07
- **Magnitude:** 548.4 | **LOC:** 406 | **CtrlFlow:** 48.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **9** in-repo importer(s); it depends on **6**; blast radius 2.707; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.0%), Complexity Load (formerly Cognitive Load) (29.5%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `pkey_private_bytes` **(Many-Argument Workhorses)** (Impact: 322.1)
  * `pkey_public_bytes` **(Many-Argument Workhorses)** (Impact: 161.3)
  * `calculate_digest_and_algorithm` **(Stateful Encapsulated Methods)** (Impact: 25.4)
  * `py_int_to_bn` **(Stateful Encapsulated Methods)** (Impact: 11.1)
  * `bn_to_py_int` **(Stateful Encapsulated Methods)** (Impact: 4.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 1 instances
* *State Mutation (weighted view):* 3
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 164`, Structural Keywords (return/def/void/export) `structural_boundaries: 75`, Calls & Signatures With Arguments `args: 13`, Function Declarations `func_start: 7`, Class / Struct Declarations `class_start: 1`
* *Risk/State:* State Mutation `state_mutation: 1`
* *Architecture:* Public / Exported Surface `api: 8`, Imports & Includes `import: 4`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Test Assertions `test: 1`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.707
  * `Betweenness (structural):` 0.001162 | `Closeness (structural):` 0.027049
  * `Imports (Out-Degree: 4):` crate::backend::hashes::Hash, crate::error::CryptographyError, crate::error::CryptographyResult, crate::types, pyo3::types::PyAnyMethods, pyo3::types::PyBytesMethods
  * `Imported By (In-Degree: 9):` (Excluded from Brief to save tokens)

### `cryptography-46.0.6/tests/hazmat/primitives/test_serialization.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_10` (Centroid distance: 8.021)
- **Top Global Matches:** file_cluster_10: 8.021, file_cluster_15: 8.573, file_cluster_13: 9.011
- **Magnitude:** 544.1 | **LOC:** 1847 | **CtrlFlow:** 1.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **16**; blast radius 1.061; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Credential Material (formerly Secrets Risk) (52.4%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (40.1%), Connectivity (formerly Api Exposure) (12.3%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `_skip_fips_format` **(Stateful Encapsulated Methods)** (Impact: 14.8)
  * `test_dh_public_key` **(Compute Cores)** (Impact: 10.2)
  * `test_dh_private_key` **(Compute Cores)** (Impact: 10.0)
  * `test_rsa_traditional_encrypted_values` **(Defensive Guards)** (Impact: 5.3)
  * `test_rsa_pkcs8_encrypted_values` **(Defensive Guards)** (Impact: 5.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 3 instances
* *State Mutation (weighted view):* 142
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 11`, Structural Keywords (return/def/void/export) `structural_boundaries: 308`, Calls & Signatures With Arguments `args: 189`, Function Declarations `func_start: 97`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 136`, Duplicated Logic `duplicate_logic: 4`, Unreferenced Definitions `unreferenced_by_name: 61`
* *Architecture:* File & Network I/O `io: 74`, Public / Exported Surface `api: 107`, Imports & Includes `import: 16`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 122`, Documentation Blocks `doc: 8`, Test Assertions `test: 229`, Resource Cleanup (close/free/dispose) `cleanup: 77`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.061
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 17):` ...utils, .test_ec, .test_rsa, .utils, base64, cryptography.hazmat.bindings._rust, cryptography.hazmat.decrepit.ciphers.algorithms, cryptography.hazmat.primitives.asymmetric...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cryptography-46.0.6/src/rust/src/x509/ocsp_resp.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 7.495)
- **Top Global Matches:** file_cluster_0: 7.495, file_cluster_5: 8.374, file_cluster_12: 9.813
- **Magnitude:** 523.88 | **LOC:** 1046 | **CtrlFlow:** 18.2% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **24**; blast radius 1.18; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (51.3%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Connectivity (formerly Api Exposure) (35.4%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `create_ocsp_response` **(Many-Argument Workhorses)** (Impact: 167.3)
  * `response_status` **(Compute Cores)** (Impact: 21.9)
  * `single_extensions` **(Compute Cores)** (Impact: 15.4)
  * `certificates` **(Generic / Templated Code)** (Impact: 12.2)
  * `load_der_ocsp_response` **(Stateful Encapsulated Methods)** (Impact: 10.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 4 instances
* *State Mutation (weighted view):* 13
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 170`, Structural Keywords (return/def/void/export) `structural_boundaries: 155`, Calls & Signatures With Arguments `args: 71`, Function Declarations `func_start: 57`, Class / Struct Declarations `class_start: 6`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 5`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 13`, Imports & Includes `import: 9`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 9`, Test Assertions `test: 1`, Immutability (const/readonly/final) `immutability_locks: 7`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.18
  * `Betweenness (structural):` 0.000175 | `Closeness (structural):` 0.023011
  * `Imports (Out-Degree: 17):` crate::asn1::big_byte_slice_to_py_int, crate::asn1::oid_to_py_oid, crate::asn1::py_uint_to_big_endian_bytes, crate::error::CryptographyError, crate::error::CryptographyResult, crate::exceptions, crate::types, crate::utils::cstr_from_literal...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `cryptography-46.0.6/src/rust/src/pkcs7.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_8` (Centroid distance: 7.48)
- **Top Global Matches:** file_cluster_8: 7.48, file_cluster_6: 13.623, file_cluster_4: 22.049
- **Magnitude:** 521.92 | **LOC:** 884 | **CtrlFlow:** 23.0% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **1** in-repo importer(s); it depends on **37**; blast radius 1.083; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (52.5%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (39.1%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sign_and_serialize` **(Many-Argument Workhorses)** (Impact: 123.9)
  * `encrypt_and_serialize` **(Many-Argument Workhorses)** (Impact: 100.6)
  * `decrypt_der` **(Many-Argument Workhorses)** (Impact: 77.3)
  * `check_decrypt_parameters` **(Many-Argument Workhorses)** (Impact: 41.3)
  * `symmetric_decrypt` **(Stateful Encapsulated Methods)** (Impact: 19.5)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 11 instances
* *State Mutation (weighted view):* 40
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 173`, Structural Keywords (return/def/void/export) `structural_boundaries: 159`, Calls & Signatures With Arguments `args: 25`, Function Declarations `func_start: 14`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 18`, TODO / Stub Markers `planned_debt: 2`
* *Architecture:* Public / Exported Surface `api: 3`, Imports & Includes `import: 24`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 4`, Test Assertions `test: 7`, Immutability (const/readonly/final) `immutability_locks: 5`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.083
  * `Betweenness (structural):` 2e-05 | `Closeness (structural):` 0.002841
  * `Imports (Out-Degree: 21):` crate::asn1::encode_der_data, crate::backend::ciphers, crate::buf::CffiBuf, crate::error::CryptographyError, crate::error::CryptographyResult, crate::exceptions, crate::padding::PKCS7UnpaddingContext, crate::pkcs12::symmetric_encrypt...
  * `Imported By (In-Degree: 1):` (Excluded from Brief to save tokens)

### `cryptography-46.0.6/src/rust/src/backend/aead.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_0` (Centroid distance: 6.956)
- **Top Global Matches:** file_cluster_0: 6.956, file_cluster_9: 9.644, file_cluster_15: 9.986
- **Magnitude:** 510.24 | **LOC:** 1182 | **CtrlFlow:** 15.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **2** in-repo importer(s); it depends on **12**; blast radius 1.12; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (49.5%), Debt Markers (formerly Tech Debt) (17.8%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `decrypt_with_context` **(Many-Argument Workhorses)** (Impact: 44.5)
  * `encrypt_with_context` **(Many-Argument Workhorses)** (Impact: 44.2)
  * `decrypt` **(Many-Argument Workhorses)** (Impact: 28.8)
  * `encrypt` **(Many-Argument Workhorses)** (Impact: 26.0)
  * `process_data` **(Many-Argument Workhorses)** (Impact: 22.7)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 2 instances
* *State Mutation (weighted view):* 11
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 142`, Structural Keywords (return/def/void/export) `structural_boundaries: 159`, Calls & Signatures With Arguments `args: 46`, Function Declarations `func_start: 38`, Class / Struct Declarations `class_start: 10`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 2`, State Mutation `state_mutation: 7`, Duplicated Logic `duplicate_logic: 4`
* *Architecture:* Public / Exported Surface `api: 1`, Imports & Includes `import: 5`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 10`, Test Assertions `test: 8`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.12
  * `Betweenness (structural):` 3.2e-05 | `Closeness (structural):` 0.005682
  * `Imports (Out-Degree: 6):` crate::buf::CffiBuf, crate::error::CryptographyError, crate::error::CryptographyResult, crate::exceptions, pyo3::types::PyAnyMethods, pyo3::types::PyListMethods, self::AesCcm, self::AesGcm...
  * `Imported By (In-Degree: 2):` (Excluded from Brief to save tokens)

### `cryptography-46.0.6/src/cryptography/x509/base.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.458)
- **Top Global Matches:** file_cluster_12: 6.458, file_cluster_16: 8.36, file_cluster_15: 8.639
- **Magnitude:** 450.02 | **LOC:** 849 | **CtrlFlow:** 13.9% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **8** in-repo importer(s); it depends on **15**; blast radius 2.222; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Mutation Surface (formerly State Flux) (93.8%), Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.7%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%)
- **Documentation Coverage:** 75.5814% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `sign` **(Many-Argument Workhorses)** (Impact: 34.2)
  * `sign` **(Many-Argument Workhorses)** (Impact: 25.7)
  * `sign` **(Many-Argument Workhorses)** (Impact: 20.2)
  * `add_attribute` **(Many-Argument Workhorses)** (Impact: 17.2)
  * `not_valid_after` **(Compute Cores)** (Impact: 11.9)
    * *Intent:* """ Sets the certificate expiration time. """
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 14 instances
* *State Mutation (weighted view):* 84
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 84`, Structural Keywords (return/def/void/export) `structural_boundaries: 124`, Calls & Signatures With Arguments `args: 50`, Function Declarations `func_start: 50`, Class / Struct Declarations `class_start: 11`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 10`, State Mutation `state_mutation: 56`
* *Architecture:* Public / Exported Surface `api: 46`, Imports & Includes `import: 15`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 30`, Documentation Blocks `doc: 20`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.222
  * `Betweenness (structural):` 0.001083 | `Closeness (structural):` 0.038401
  * `Imports (Out-Degree: 15):` __future__, abc, collections.abc, cryptography, cryptography.hazmat.bindings._rust, cryptography.hazmat.primitives, cryptography.hazmat.primitives.asymmetric, cryptography.hazmat.primitives.asymmetric.types...
  * `Imported By (In-Degree: 8):` (Excluded from Brief to save tokens)

### `cryptography-46.0.6/tests/hazmat/primitives/test_pkcs12.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.485)
- **Top Global Matches:** file_cluster_12: 6.485, file_cluster_15: 8.398, file_cluster_16: 9.03
- **Magnitude:** 443.52 | **LOC:** 1201 | **CtrlFlow:** 1.7% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **14**; blast radius 1.061; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (42.0%), Complexity Load (formerly Cognitive Load) (15.9%), Connectivity (formerly Api Exposure) (10.1%)
- **Documentation Coverage:** 97.7778% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_key_serialization_encryption` **(Many-Argument Workhorses)** (Impact: 23.8)
  * `test_key_serialization_encryption` **(Many-Argument Workhorses)** (Impact: 22.9)
  * `test_generate_each_supported_keytype` **(Many-Argument Workhorses)** (Impact: 7.8)
  * `test_load_pkcs12_ec_keys_rc2` **(Annotated & Test Methods)** (Impact: 7.1)
  * `test_generate_localkeyid` **(Defensive Guards)** (Impact: 4.8)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 19 instances
* *State Mutation (weighted view):* 196
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 18`, Structural Keywords (return/def/void/export) `structural_boundaries: 262`, Calls & Signatures With Arguments `args: 61`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 15`, State Mutation `state_mutation: 158`, FIXME / HACK Markers `fragile_debt: 1`, Unreferenced Definitions `unreferenced_by_name: 34`
* *Architecture:* File & Network I/O `io: 11`, Public / Exported Surface `api: 47`, Imports & Includes `import: 14`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 158`, Documentation Blocks `doc: 1`, Test Assertions `test: 100`, Resource Cleanup (close/free/dispose) `cleanup: 28`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.061
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 16):` ...doubles, ...utils, contextlib, cryptography, cryptography.hazmat.decrepit.ciphers.algorithms, cryptography.hazmat.primitives, cryptography.hazmat.primitives.asymmetric, cryptography.hazmat.primitives.ciphers.modes...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

### `cryptography-46.0.6/src/rust/src/backend/ciphers.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_4` (Centroid distance: 8.865)
- **Top Global Matches:** file_cluster_4: 8.865, file_cluster_0: 10.664, file_cluster_5: 11.14
- **Magnitude:** 434.72 | **LOC:** 619 | **CtrlFlow:** 26.1% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **4** in-repo importer(s); it depends on **17**; blast radius 1.213; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Debt Markers (formerly Tech Debt) (98.8%), Test Surface (formerly Verification) (80.0%), Mutation Surface (formerly State Flux) (67.3%), Guard Balance (formerly Safety Score) (52.7%)
- **Documentation Coverage:** 100.0% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `new` **(Many-Argument Workhorses)** (Impact: 112.4)
  * `create_decryption_ctx` **(Many-Argument Workhorses)** (Impact: 33.7)
  * `create_encryption_ctx` **(Generic / Templated Code)** (Impact: 25.4)
  * `finalize_with_tag` **(Many-Argument Workhorses)** (Impact: 24.2)
  * `update_into` **(Stateful Encapsulated Methods)** (Impact: 21.9)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 43
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 141`, Structural Keywords (return/def/void/export) `structural_boundaries: 103`, Calls & Signatures With Arguments `args: 41`, Function Declarations `func_start: 28`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 6`, State Mutation `state_mutation: 23`, FIXME / HACK Markers `fragile_debt: 2`, Duplicated Logic `duplicate_logic: 9`
* *Architecture:* Public / Exported Surface `api: 6`, Imports & Includes `import: 7`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 15`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 1.213
  * `Betweenness (structural):` 2.2e-05 | `Closeness (structural):` 0.011364
  * `Imports (Out-Degree: 5):` crate::backend::cipher_registry, crate::buf::CffiBuf, crate::buf::CffiMutBuf, crate::error::CryptographyError, crate::error::CryptographyResult, crate::exceptions, crate::types, pyo3::IntoPyObject...
  * `Imported By (In-Degree: 4):` (Excluded from Brief to save tokens)

### `cryptography-46.0.6/src/rust/src/x509/common.rs` (RUST | Tier 2)
- **Global Archetype:** `file_cluster_6` (Centroid distance: 8.181)
- **Top Global Matches:** file_cluster_6: 8.181, file_cluster_8: 13.012, file_cluster_4: 14.376
- **Magnitude:** 433.44 | **LOC:** 558 | **CtrlFlow:** 39.3% | **Authorship Centralization:** 0.0%
- **Blast Radius:** changing it is visible to **12** in-repo importer(s); it depends on **25**; blast radius 2.829; role: Transceiver (Middle-Tier)
- **Top Surface Vectors:** Test Surface (formerly Verification) (80.0%), Guard Balance (formerly Safety Score) (53.2%), Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Mutation Surface (formerly State Flux) (48.6%)
- **Documentation Coverage:** 94.4444% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `encode_general_name` **(Many-Argument Workhorses)** (Impact: 78.4)
  * `encode_name_entry` **(Many-Argument Workhorses)** (Impact: 50.8)
  * `parse_general_name` **(Stateful Encapsulated Methods)** (Impact: 45.7)
  * `py_to_datetime` **(Stateful Encapsulated Methods)** (Impact: 32.3)
  * `parse_name_attribute` **(Compute Cores)** (Impact: 26.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 10 instances
* *State Mutation (weighted view):* 30
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 200`, Structural Keywords (return/def/void/export) `structural_boundaries: 92`, Calls & Signatures With Arguments `args: 26`, Function Declarations `func_start: 20`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 5`, State Mutation `state_mutation: 10`, TODO / Stub Markers `planned_debt: 1`
* *Architecture:* Public / Exported Surface `api: 18`, Imports & Includes `import: 8`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 5`, Documentation Blocks `doc: 2`
* *Network Topology:*
  * `Ecosystem Role:` Transceiver (Middle-Tier) | `Blast Radius (PageRank, structural):` 2.829
  * `Betweenness (structural):` 0.000341 | `Closeness (structural):` 0.038352
  * `Imports (Out-Degree: 10):` asn1::SimpleAsn1Readable, crate::asn1::oid_to_py_oid, crate::asn1::py_oid_to_oid, crate::error::CryptographyError, crate::error::CryptographyResult, crate::exceptions, crate::types, crate::x509...
  * `Imported By (In-Degree: 12):` (Excluded from Brief to save tokens)

### `cryptography-46.0.6/tests/hazmat/primitives/test_dh.py` (PYTHON | Tier 1.5)
- **Global Archetype:** `file_cluster_12` (Centroid distance: 6.66)
- **Top Global Matches:** file_cluster_12: 6.66, file_cluster_15: 9.086, file_cluster_10: 9.494
- **Magnitude:** 432.2 | **LOC:** 991 | **CtrlFlow:** 2.8% | **Authorship Centralization:** 0.0%
- **Blast Radius:** nothing in-repo imports it (entrypoint or orphan); it depends on **11**; blast radius 1.061; role: Pure Consumer (Orchestrator)
- **Top Surface Vectors:** Historical Stability (predictive layer, promotion pending #2987) (formerly Stability) (50.0%), Guard Balance (formerly Safety Score) (45.6%), Complexity Load (formerly Cognitive Load) (21.8%), Connectivity (formerly Api Exposure) (11.2%)
- **Documentation Coverage:** 97.8495% of unit weight undocumented
**Top Internal Functions/Classes:**
  * `test_dh_parameters_allows_rfc3526_groups` **(Defensive Guards)** (Impact: 11.2)
  * `test_public_bytes` **(Defensive Guards)** (Impact: 10.3)
  * `test_private_bytes_values` **(Defensive Guards)** (Impact: 9.1)
  * `test_dh_vectors` **(Type Conversions)** (Impact: 8.8)
  * `test_public_bytes_values` **(Defensive Guards)** (Impact: 8.1)
**Contextual Mitigations & Amplifications:**
* *Amplified Cascading Flux:* 17 instances
* *State Mutation (weighted view):* 197
**Structural Signatures (Net Mitigated Signals):**
* *Structure:* Branches & Conditionals `branch: 20`, Structural Keywords (return/def/void/export) `structural_boundaries: 187`, Calls & Signatures With Arguments `args: 63`, Function Declarations `func_start: 47`, Class / Struct Declarations `class_start: 4`
* *Risk/State:* Unsafe Constructs (sprintf/strcpy/void*/any) `safety_bypasses: 16`, State Mutation `state_mutation: 163`, Commented-Out Code `dead_code: 1`, Unreferenced Definitions `unreferenced_by_name: 44`
* *Architecture:* File & Network I/O `io: 12`, Public / Exported Surface `api: 50`, Imports & Includes `import: 11`
* *Defense:* Defensive Checks (assert/try/guards) `safety: 103`, Documentation Blocks `doc: 1`, Test Assertions `test: 116`, Resource Cleanup (close/free/dispose) `cleanup: 32`
* *Network Topology:*
  * `Ecosystem Role:` Pure Consumer (Orchestrator) | `Blast Radius (PageRank, structural):` 1.061
  * `Betweenness (structural):` 0.0 | `Closeness (structural):` 0.0
  * `Imports (Out-Degree: 7):` ...doubles, ...utils, .fixtures_dh, binascii, copy, cryptography.hazmat.primitives, cryptography.hazmat.primitives.asymmetric, itertools...
  * `Imported By (In-Degree: 0):` None (Orphan / Entrypoint)

## 12. ARCHITECTURAL DRIFT ANOMALIES & ANTI-PATTERNS
> **AI CONTEXT:** 'Mixed-Responsibility' files sit almost equally close to two file archetypes (second-nearest centroid within 2% of the nearest), indicating a possible violation of the Single Responsibility Principle.

### Mixed-Responsibility Refactoring Targets for: file_cluster_0
- `cryptography-46.0.6/src/rust/cryptography-key-parsing/src/lib.rs` (RUST) | Magnitude: 13.46 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 24), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Public / Exported Surface (api: 8), Decorators, Annotations & Attributes (decorators: 5)
- `cryptography-46.0.6/src/rust/cryptography-cffi/src/lib.rs` (RUST) | Magnitude: 8.8 | Delta: **0.014** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 15), Structural Keywords (return/def/void/export) (structural_boundaries: 5), Decorators, Annotations & Attributes (decorators: 5), Pointers & Addressing (pointers: 4)

### Mixed-Responsibility Refactoring Targets for: file_cluster_10
- `cryptography-46.0.6/tests/hazmat/primitives/test_sm4.py` (PYTHON) | Magnitude: 60.8 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 130), Variable Declarations (core_var_decl: 47), snake_case Names (design_snake_case: 47), State Mutation (state_mutation: 40)
- `cryptography-46.0.6/tests/wycheproof/test_x448.py` (PYTHON) | Magnitude: 19.68 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 25), Structural Keywords (return/def/void/export) (structural_boundaries: 17), Defensive Checks (assert/try/guards) (safety: 7), Variable Declarations (core_var_decl: 6)
- `cryptography-46.0.6/tests/wycheproof/test_x25519.py` (PYTHON) | Magnitude: 14.58 | Delta: **0.031** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 20), Structural Keywords (return/def/void/export) (structural_boundaries: 13), Defensive Checks (assert/try/guards) (safety: 5), Variable Declarations (core_var_decl: 5)
- `cryptography-46.0.6/tests/hazmat/primitives/test_pbkdf2hmac_vectors.py` (PYTHON) | Magnitude: 17.66 | Delta: **0.156** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 19), Structural Keywords (return/def/void/export) (structural_boundaries: 12), Imports & Includes (import: 6), Variable Declarations (core_var_decl: 6)

### Mixed-Responsibility Refactoring Targets for: file_cluster_12
- `cryptography-46.0.6/src/cryptography/hazmat/primitives/serialization/ssh.py` (PYTHON) | Magnitude: 1133.0 | Delta: **0.114** (centroid distance) | Secondary Pull: `file_cluster_4`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 1151), Variable Declarations (core_var_decl: 394), snake_case Names (design_snake_case: 357), State Mutation (state_mutation: 290)
- `cryptography-46.0.6/src/cryptography/hazmat/primitives/serialization/pkcs7.py` (PYTHON) | Magnitude: 205.16 | Delta: **0.132** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 296), Structural Keywords (return/def/void/export) (structural_boundaries: 60), Variable Declarations (core_var_decl: 53), snake_case Names (design_snake_case: 39)
- `cryptography-46.0.6/docs/development/custom-vectors/arc4/generate_arc4.py` (PYTHON) | Magnitude: 62.68 | Delta: **0.136** (centroid distance) | Secondary Pull: `file_cluster_16`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 67), State Mutation (state_mutation: 22), Structural Keywords (return/def/void/export) (structural_boundaries: 14), Variable Declarations (core_var_decl: 12)
- `cryptography-46.0.6/tests/hazmat/primitives/test_cmac.py` (PYTHON) | Magnitude: 86.46 | Delta: **0.153** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 151), Variable Declarations (core_var_decl: 60), snake_case Names (design_snake_case: 60), State Mutation (state_mutation: 49)

### Mixed-Responsibility Refactoring Targets for: file_cluster_13
- `cryptography-46.0.6/src/rust/src/types.rs` (RUST) | Magnitude: 216.1 | Delta: **0.047** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 277), Public / Exported Surface (api: 189), Variable Declarations (core_var_decl: 189), Global State (globals: 185)
- `cryptography-46.0.6/src/cryptography/hazmat/decrepit/ciphers/algorithms.py` (PYTHON) | Magnitude: 84.28 | Delta: **0.08** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 63), Structural Keywords (return/def/void/export) (structural_boundaries: 33), State Mutation (state_mutation: 30), Variable Declarations (core_var_decl: 21)
- `cryptography-46.0.6/release.py` (PYTHON) | Magnitude: 35.26 | Delta: **0.128** (centroid distance) | Secondary Pull: `file_cluster_15`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 53), Structural Keywords (return/def/void/export) (structural_boundaries: 20), State Mutation (state_mutation: 8), Imports & Includes (import: 8)
- `cryptography-46.0.6/src/cryptography/hazmat/primitives/ciphers/base.py` (PYTHON) | Magnitude: 59.18 | Delta: **0.133** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 65), Structural Keywords (return/def/void/export) (structural_boundaries: 35), Public / Exported Surface (api: 19), Calls & Signatures With Arguments (args: 14)

### Mixed-Responsibility Refactoring Targets for: file_cluster_15
- `cryptography-46.0.6/tests/wycheproof/test_utils.py` (PYTHON) | Magnitude: 3.18 | Delta: **0.012** (centroid distance) | Secondary Pull: `file_cluster_11`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 4), Space Indentation (indent_spaces: 2), Calls & Signatures With Arguments (args: 1), Function Declarations (func_start: 1)
- `cryptography-46.0.6/tests/hazmat/primitives/test_keywrap.py` (PYTHON) | Magnitude: 125.08 | Delta: **0.021** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 163), Structural Keywords (return/def/void/export) (structural_boundaries: 49), Variable Declarations (core_var_decl: 39), snake_case Names (design_snake_case: 39)
- `cryptography-46.0.6/tests/x509/test_x509.py` (PYTHON) | Magnitude: 2185.2 | Delta: **0.039** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 6172), Structural Keywords (return/def/void/export) (structural_boundaries: 1158), Variable Declarations (core_var_decl: 1082), snake_case Names (design_snake_case: 1080)
- `cryptography-46.0.6/tests/bench/test_x509.py` (PYTHON) | Magnitude: 42.06 | Delta: **0.044** (centroid distance) | Secondary Pull: `file_cluster_10`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 47), Structural Keywords (return/def/void/export) (structural_boundaries: 18), Variable Declarations (core_var_decl: 16), snake_case Names (design_snake_case: 16)
- `cryptography-46.0.6/src/cryptography/hazmat/primitives/asymmetric/rsa.py` (PYTHON) | Magnitude: 183.76 | Delta: **0.12** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 116), Structural Keywords (return/def/void/export) (structural_boundaries: 51), State Mutation (state_mutation: 25), Calls & Signatures With Arguments (args: 23)

### Mixed-Responsibility Refactoring Targets for: file_cluster_16
- `cryptography-46.0.6/src/cryptography/x509/general_name.py` (PYTHON) | Magnitude: 167.16 | Delta: **0.141** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 185), Structural Keywords (return/def/void/export) (structural_boundaries: 103), Calls & Signatures With Arguments (args: 41), Function Declarations (func_start: 41)

### Mixed-Responsibility Refactoring Targets for: file_cluster_17
- `cryptography-46.0.6/src/rust/src/x509/mod.rs` (RUST) | Magnitude: 27.3 | Delta: **0.153** (centroid distance) | Secondary Pull: `file_cluster_13`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 12), Public / Exported Surface (api: 12), Private Scope (private/static/_name) (encapsulation: 12), Space Indentation (indent_spaces: 2)

### Mixed-Responsibility Refactoring Targets for: file_cluster_2
- `cryptography-46.0.6/src/cryptography/hazmat/primitives/asymmetric/types.py` (PYTHON) | Magnitude: 26.92 | Delta: **0.111** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 66), Variable Declarations (core_var_decl: 15), State Mutation (state_mutation: 10), Structural Keywords (return/def/void/export) (structural_boundaries: 7)

### Mixed-Responsibility Refactoring Targets for: file_cluster_5
- `cryptography-46.0.6/src/rust/src/backend/hashes.rs` (RUST) | Magnitude: 123.22 | Delta: **0.122** (centroid distance) | Secondary Pull: `file_cluster_0`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 189), Structural Keywords (return/def/void/export) (structural_boundaries: 48), Branches & Conditionals (branch: 39), Generics & Type Parameters (generics: 28)

### Mixed-Responsibility Refactoring Targets for: file_cluster_7
- `cryptography-46.0.6/tests/hazmat/primitives/test_poly1305.py` (PYTHON) | Magnitude: 63.66 | Delta: **0.029** (centroid distance) | Secondary Pull: `file_cluster_12`
  * Top Architectural Signatures: Space Indentation (indent_spaces: 104), Structural Keywords (return/def/void/export) (structural_boundaries: 43), Test Assertions (test: 31), State Mutation (state_mutation: 25)
- `cryptography-46.0.6/src/cryptography/hazmat/bindings/_rust/declarative_asn1.pyi` (PYTHON) | Magnitude: 15.1 | Delta: **0.18** (centroid distance) | Secondary Pull: `file_cluster_5`
  * Top Architectural Signatures: Structural Keywords (return/def/void/export) (structural_boundaries: 13), Space Indentation (indent_spaces: 13), Public / Exported Surface (api: 6), Calls & Signatures With Arguments (args: 5)

## 12.5 STRATEGIC REFACTORING TARGETS (Volatility & Authorship Centralization)
> **AI CONTEXT:** Use these intersections to recommend pragmatic next steps. Risk is exponentially worse when combined with high churn (frequent edits) or high authorship centralization (single points of failure).

## 12.8 SYSTEMIC NETWORK BOTTLENECKS (N-Dimensional Topology)
> **AI CONTEXT:** These metrics cross-multiply Network Graph Theory against Risk Exposure to identify the exact mechanisms of runtime failure.

### ☣️ Cascading State Flux (Betweenness * State Flux)
These files act as structural bridges between components, but possess highly volatile, mutating state. They cause unpredictable side-effects for all downstream consumers.

- `cryptography-46.0.6/src/cryptography/hazmat/backends/openssl/backend.py` -> **Severity: 0.362** (Bridge: 0.0065 * Flux: 55.7637%)
- `cryptography-46.0.6/src/cryptography/hazmat/primitives/serialization/ssh.py` -> **Severity: 0.35** (Bridge: 0.0035 * Flux: 100.0%)
- `cryptography-46.0.6/src/cryptography/hazmat/primitives/asymmetric/ec.py` -> **Severity: 0.267** (Bridge: 0.0027 * Flux: 99.9768%)
- `cryptography-46.0.6/src/cryptography/hazmat/bindings/openssl/binding.py` -> **Severity: 0.24** (Bridge: 0.0024 * Flux: 99.9775%)
- `cryptography-46.0.6/src/cryptography/x509/__init__.py` -> **Severity: 0.214** (Bridge: 0.0021 * Flux: 99.948%)

### 🃏 Close-Reach Files (Closeness * Error Exposure, structural)
These files are deeply embedded (1 or 2 hops from the entire codebase) but carry high error exposure. This is a structural ranking (closeness times error-handling exposure), not a validated fix-risk predictor (#8957).

- `cryptography-46.0.6/src/cryptography/utils.py` -> **Severity: 18.217** (Embedded: 0.2729 * Error Risk: 66.7577%)
- `cryptography-46.0.6/src/cryptography/hazmat/primitives/hashes.py` -> **Severity: 17.972** (Embedded: 0.2344 * Error Risk: 76.6866%)
- `cryptography-46.0.6/tests/utils.py` -> **Severity: 16.243** (Embedded: 0.1756 * Error Risk: 92.4974%)
- `cryptography-46.0.6/src/cryptography/exceptions.py` -> **Severity: 11.975** (Embedded: 0.2236 * Error Risk: 53.5654%)
- `cryptography-46.0.6/src/cryptography/hazmat/primitives/ciphers/algorithms.py` -> **Severity: 8.562** (Embedded: 0.1378 * Error Risk: 62.1488%)

### 🙈 Opaque Critical Nodes (Dependency Blast Radius * Doc Risk)
These are 'Core Architecture Nodes' that the entire ecosystem relies upon, but they lack human intent, documentation, or ownership metadata. Modifying them is flying blind.

- `cryptography-46.0.6/src/cryptography/utils.py` -> **Severity: 8617.4** (Blast Radius: 86.174 * Doc Risk: 100.0%)
- `cryptography-46.0.6/src/rust/src/error.rs` -> **Severity: 6125.4** (Blast Radius: 61.254 * Doc Risk: 100.0%)
- `cryptography-46.0.6/src/rust/src/exceptions.rs` -> **Severity: 5609.8** (Blast Radius: 56.098 * Doc Risk: 100.0%)
- `cryptography-46.0.6/src/cryptography/exceptions.py` -> **Severity: 3099.9** (Blast Radius: 30.999 * Doc Risk: 100.0%)
- `cryptography-46.0.6/src/cryptography/hazmat/primitives/hashes.py` -> **Severity: 1893.09** (Blast Radius: 41.017 * Doc Risk: 46.1538%)

## 14. PROJECT IDIOM WRAPPERS (Hidden Literal Vocabulary)
> **AI CONTEXT:** Project-local helpers that wrap a literal primitive (print, abort, allocation). Their call sites are NOT in the literal signal counts above -- read a low `debug_prints`/`panics_and_aborts`/`memory_alloc` count together with this list. Full detail in `wrapper_data`.

- **`debug_prints`:** 104 literal sites + 2 sites through wrappers = 106
- **`panics_and_aborts`:** 515 literal sites + 3 sites through wrappers = 518

- `_check_byteslike` (function, panics_and_aborts, primitive): 2 call sites in 1 files -- `cryptography-46.0.6/src/cryptography/utils.py`
- `run` (function, debug_prints, primitive): 2 call sites in 1 files -- `cryptography-46.0.6/release.py`
- `_bcrypt_kdf` (function, panics_and_aborts, primitive): 1 call sites in 1 files -- `cryptography-46.0.6/src/cryptography/hazmat/primitives/serialization/ssh.py`

## 15. FUNCTION CALL RESOLUTION (Call Graph Confidence)
> **AI CONTEXT:** Each function's callee names, linked to the definition they most plausibly mean. *scoped* = same class/file, an imported file, or a class-qualified call; *unique* = the only definition in the repository; *ambiguous* = several candidates or an untyped receiver (never a graph edge); *external* = defined nowhere here (built-ins, packages). A high scoped/unique share means the resolver made a confident choice, not that the choice was correct; resolution accuracy is measured separately (gitgalaxy#3332). Detail in `fcall_data` / `fcall_rate_data`.

- **Repository:** 20896 call pairs -- scoped 40.1%, unique 0.0%, ambiguous 11.4%, external 48.5%

| Language | Pairs | Scoped | Unique | Ambiguous | External |
|---|---|---|---|---|---|
| python | 14547 | 47.3% | 0.0% | 13.6% | 39.1% |
| rust | 6171 | 23.7% | 0.0% | 6.6% | 69.6% |
| go | 119 | 8.4% | 0.0% | 0.8% | 90.8% |
| java | 59 | 28.8% | 0.0% | 0.0% | 71.2% |

## 16. REACH (Who Depends On What)
> **AI CONTEXT:** For a source file, how many other files and functions call a function it defines; for a header, how many files include it. It says how much code is on the receiving end of a change, not whether the file is defective. Counts are lower bounds: calls to names the scan cannot resolve (standard library, macros) are not recorded, and ambiguous or tied calls show as *possible* callers beside the count. `gitgalaxy reach <scan>_galaxy_master.db` lists more; `--callee NAME` scopes a rename or removal.

- **Measured:** 262 source files by call graph, 0 headers by include count, 91 files not measured (no functions found).

| File | Caller files | Caller functions | One hop out |
|---|---|---|---|
| `cryptography-46.0.6/src/cryptography/hazmat/backends/openssl/backend.py` | 44 (+16 possible) | 57 | 125 |
| `cryptography-46.0.6/src/rust/src/types.rs` | 31 | 131 | 184 |
| `cryptography-46.0.6/src/rust/src/x509/crl.rs` | 30 (+8 possible) | 87 | 86 |
| `cryptography-46.0.6/src/cryptography/hazmat/primitives/ciphers/base.py` | 18 | 75 | 41 |
| `cryptography-46.0.6/src/rust/cryptography-x509/src/common.rs` | 17 (+3 possible) | 70 | 164 |

## 17. LIBRARIES (What The Repository Leans On)
> **AI CONTEXT:** External libraries found from the imports and includes the scan stored (the standard library, system headers and the repository's own code are set aside; a C or C++ library is listed only if it is in the shipped table). A *site* is a matching import or include plus a call to one of the library's API names; API names are counted only for the libraries in the shipped table (C and C++), so other languages show imports only. Where work on a library tends to land, not a risk rating. `gitgalaxy libsurface <scan>_galaxy_master.db --lib NAME` lists the coupled files.

| Library | Files | Sites | API names |
|---|---|---|---|
| pytest | 82 | 82 | 0 |
| pyo3 | 39 | 76 | 0 |
| openssl_sys | 5 | 5 | 0 |
| cryptography_vectors | 4 | 4 | 0 |
| once_cell | 4 | 4 | 0 |
| foreign_types_shared | 3 | 6 | 0 |
| pretend | 3 | 3 | 0 |
| botan | 2 | 2 | 0 |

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
