# v2.13.0-cf75554968ac: clean full-corpus rescan for timing + archetype retrain (#4111)

Engine: gitgalaxy branch `scan/rescan-engine-2026-12-13` at `cf75554968ac0ec080c16fd7a5640c3704fdb8d1` =
origin/main d66805c0e6 (v2.13.0 line). The branch is pushed to squid-protocol/gitgalaxy for reproducibility; #11020 has since merged and the ReDoS branch is PR #11024.
+ PR #11020 (scan-time fixes: no per-worker Chronometer; long-line secret pass skips provably-unmatchable lines;
  the calls-only JS/TS module unit skips the args search, so no more 60 s timeout drops)
+ branch fix/redos-linear-sweep (ReDoS linear rewrites of ~340 patterns across six shards, plus sqlite
  explicit_casts and ruby/shell/tcl ownership; every rewrite proven match-identical on a corpus sample).

Driver: gitgalaxy-population-analyses batch_process_restored.py @957cce2f1678 (project_root pinned to the worktree
above), sequential, full precision (is_zero_dependency_mode=0), GITGALAXY_LICENSE_KEY=COMMUNITY_FREE_TIER.
Python: Python 3.12.3. Corpus: /srv/storage_16tb/projects/gitgalaxy/data (766 targets).

Run conditions: the box was kept quiet for timing (churn paused, no agents, no test runs) so the speed telemetry is
comparable with v2.12.0-b64f42bfcfb7 (November).

Supersedes the unposted v2.13.0-286d17e3bada batch of 2026-12-12 (two engines mid-batch, run under load).

## Run

- **Started:** 2026-12-13 11:04 EST. **Clock time:** 14,546.57 s (4.04 h), sequential, one engine for the whole batch (no mid-batch patches).
- **Result:** 764 repositories scanned, 0 failed, 283,329,000 LOC (MISSION COMPLETE table in `batch_scan_master_20261213_110403.log`, the only log).
- **Timeout drops:** 10 files hit the 60 s failsafe (34 in the unposted `v2.13.0-286d17e3bada` batch). All 7 react files that the JS module-args bug dropped are back.
- **Conditions:** box kept quiet for timing (churn paused, no agents or test runs on this host).

## Speed vs November (v2.12.0-b64f42bfcfb7)

Over the 177 repositories present in both batches with >= 5 s engine time in November:
summed engine time 8,770 s -> 9,201 s = **1.05x**; per-repo median **1.09x** (IQR 0.94-1.22).
e.g. react 24.8 -> 27.4 s, node 30.4 -> 37.5 s, linux 582 -> 608 s, kubernetes 89.8 -> 87.7 s.
The remaining cost is the call-graph work added since November; follow-up speed-ups are open (gitgalaxy #11031, #11032).

## Oversized master DBs: split xz

linux and freebsd-src master DBs are over GitHub's 100 MB limit as gzip, so each ships as
`<repo>_galaxy_master.db.xz.part00`, `.part01` (`split -b 90M -d -a 2`; `cat *.part?? | xz -d` restores the DB;
verified by sha256 against the gzip original). gitgalaxy-population-analyses' build_master_db.py reads `.xz.partNN`
from the archetype-retrain PR on.
