# Post-AI Portfolio Source Audit — Wave 2
**Date:** 2026-12-02  
**Scope:** strategic source/branch/PR/CI triage of seven repositories  
**Status:** partial audit; no merge, deletion, archive, release, or deployment performed.

## Executive finding

The portfolio's main bottleneck is now integration integrity rather than lack of code. Several strategic responsibilities are clearly assigned in architecture, but their implementation is split across many long-lived branches and draft pull requests. CI failures are visible in the canonical paths. A repository's README, branch inventory, PR size, or passing isolated test does not establish a production deployment.

## Live repository observations

| Repository | Branches | Open PRs | Latest observed CI | Audit status |
|---|---:|---:|---|---|
| `synergy_financial_os` | 41 | 39 | Contract tests failed 2026-11-25; DeFi tests failed 2026-11-27 | Partial source audit |
| `synergy_pay_system` | 27 | 21 | CI #473 and Solidity #167 failed 2026-11-20 | Partial source audit |
| `synergy_system` | 62 | 50 | Federation Maturity Gate #120 failed 2026-12-01 | Partial source/CI audit |
| `synergy_meta_os` | 34 | 29 | Runtime tests #8 failed 2026-12-02 | Partial source/CI audit |
| `synergy_agi_nexus` | 59 | 21 | BIP39 Engine #16 and contract security #29 failed 2026-11-29 | Partial source/CI audit |
| `synergy_net` | 22 | 20 | Secure Transport #2/#1 passed 2026-09-06; current runtime not verified | Metadata/CI triage |
| `synergy_turbo_linux` | 11 | 5 | Stage-1F #2 and MetaRAM/MetaFS smoke #4 failed 2026-11-21 | Metadata/CI triage |

Counts are point-in-time API snapshots; PR totals count open PRs, not issues. CI observations refer to the named workflow runs/branches only.

## Repository findings

### 1. Financial OS — KEEP; canonicalization blocker

Evidence:
- The default `main` tree has only 21 entries. It contains README/docs/contracts/tests, but not the terminal `sinergy_financial_os/` runtime package described by the README.
- PR #33, "CANONICALIZATION: promote Economic OS Financial terminal lineage to main", remains open and draft: 444 commits, 365 changed files, +39,241/-1. The diff shows a large set of real source, schema, fixture, test and workflow files, but these are not yet in the default branch.
- Security PR #40, "require reconciled settlement for accounting recognition", remains draft. Its Financial OS contract CI failed on Python 3.11 and 3.12.
- The README itself correctly labels the system R&D / Federation V3 / regulatory-sandbox candidate, not production.

Assessment:
- This is a high-value moat candidate: canonical double-entry accounting, settlement-evidence recognition, HardNAV, immutable close/restatement and audit trail are harder to commoditize than generic AI software.
- But the canonical runtime is not yet promoted to main. Treat it as a substantial branch-based implementation, not a shipped canonical runtime.
- Next gate: inspect and repair PR #33 terminal lineage; resolve #40 tests; require reconciliation evidence, idempotency, replay/reversal, ledger balancing, close and recovery conformance on the exact candidate commit before promotion.

Links: [repo](https://github.com/Shtenco/synergy_financial_os) · [PR #33](https://github.com/Shtenco/synergy_financial_os/pull/33) · [PR #40](https://github.com/Shtenco/synergy_financial_os/pull/40)

### 2. Pay System — KEEP; external settlement boundary, not accounting authority

Evidence:
- `main` contains a real Python package under `src/synergy_pay`, tests, `pyproject.toml`, CI and Solidity workflow.
- The package includes ledger, settlement, reconciliation, provider registry, compliance, security, live-readiness, secrets and routing modules.
- CI #473 and Solidity #167 on federation-v3-domain-expansion failed on 2026-11-20.
- PR #24 is a 32-commit audit PR with 1,130 additions, but remains draft. PR #20 is the federation V3 split of monetary roles and global liquidity graph.

Assessment:
- Retain as the exclusive settlement/provider adapter authority. Preserve the boundary in `synergy_system/docs/AUTHORITY_BOUNDARIES.md`: Pay System may prove settlement and reconciliation; it must not decide revenue, HardNAV or distributable profit.
- Current evidence does not prove live bank/PSP/CEX settlement, regulatory permission, production custody, or end-to-end external reconciliation.
- Next gate: CI green on main and integration branch; provider contract tests against sandbox/test credentials; reconciliation mismatch, duplicate, timeout, reversal and idempotency tests; documented live canary with limits and rollback.

Links: [repo](https://github.com/Shtenco/synergy_pay_system) · [audit PR #24](https://github.com/Shtenco/synergy_pay_system/pull/24) · [federation PR #20](https://github.com/Shtenco/synergy_pay_system/pull/20)

### 3. System — KEEP; governance authority, but maturity gate currently blocks

Evidence:
- `docs/AUTHORITY_BOUNDARIES.md` defines exclusive owners for architecture, host, P2P transport, runtime orchestration, settlement, accounting, NEXUS, research, trading and blockchain trust.
- It explicitly forbids unsafe authority shortcuts such as AI recommendation → payment, settlement receipt → revenue, P2P success → economic finality, and blockchain commitment → accounting truth.
- Live snapshot: 62 branches and 50 open PRs.
- Federation Maturity Gate #120 failed at "Verify federation registries"; the subsequent security-blocker step was skipped. The exact failing assertion was not available from the retrieved job summary.

Assessment:
- The authority map is one of the strongest durable assets in the portfolio.
- The large open surface is a governance risk: a registry/maturity gate that cannot pass means downstream claims of federation readiness are not established.
- Next gate: reproduce the exact registry failure, freeze one canonical registry schema and source of truth, close duplicate/stale PR lines only after provenance capture, then require maturity + security gates to pass on the same commit.

Links: [repo](https://github.com/Shtenco/synergy_system) · [authority boundaries](https://github.com/Shtenco/synergy_system/blob/main/docs/AUTHORITY_BOUNDARIES.md)

### 4. Meta-OS — KEEP; runtime infrastructure candidate, tests fail

Evidence:
- README clearly separates architecture ownership (`synergy_system`) from node-level service supervision (`synergy_meta_os`).
- It defines signed node manifests, explicit/revocable capabilities, least privilege, staged updates and rollback.
- Latest observed workflow #8 failed at "Run Meta-OS tests"; Python source compilation passed.
- Live snapshot: 34 branches and 29 open PRs.

Assessment:
- The architecture is directionally valuable, but README target design is not proof of an operational isolated node.
- Next gate: make runtime tests pass; add end-to-end local-node tests proving manifest signature verification, capability denial, service crash recovery, update rollback, and that a non-financial service cannot acquire treasury capability.

Links: [repo](https://github.com/Shtenco/synergy_meta_os)

### 5. AGI NEXUS — KEEP as bounded inference/research infrastructure; not financial authority

Evidence:
- Live snapshot: 59 branches and 21 open PRs.
- PR #22 "NEXUS: implement deterministic BIP39 question engine" remains open/draft.
- Latest observed BIP39 Engine #16 and NEXUS contract security #29 runs failed on 2026-11-29.
- The architecture's non-authoritative contract boundary is appropriate: model output, benchmark and provenance must not imply authorization or execution.

Assessment:
- Keep model runtime, benchmark provenance and bounded reasoning interfaces.
- Do not promote BIP39 accuracy or any model result to a security guarantee without exact held-out protocol, leakage audit, reproducible artifact and independent verification.
- Next gate: repair both failed workflows, audit data leakage and benchmark splits, pin the exact model/data/code hashes, and retain explicit "proposal only" authority.

Links: [repo](https://github.com/Shtenco/synergy_agi_nexus) · [BIP39 PR #22](https://github.com/Shtenco/synergy_agi_nexus/pull/22)

### 6. SynergyNet — KEEP provisionally; current runtime freshness unproven

Evidence:
- 22 branches, 20 open PRs.
- Secure Transport runs #1/#2 passed on 2026-09-06; another observed transport workflow from 2026-08-23 failed.
- No current December CI or live multi-node evidence was verified in this wave.

Assessment:
- Transport, peer identity, content availability and routing telemetry can form infrastructure value.
- Do not claim a live distributed network or network effects until independently observed nodes, uptime, throughput, route diversity, security and recovery are measured.
- Next gate: fresh CI, multi-host test with signed node identities, churn/replay/partition tests and measured end-to-end performance.

Links: [repo](https://github.com/Shtenco/synergy_net)

### 7. TURBO Linux — KEEP only behind security/runtime gates

Evidence:
- 11 branches and 5 open PRs.
- Latest observed TURBO Stage-1F Runtime #2 and MetaRAM/MetaFS smoke #4 failed on 2026-11-21.
- Existing registry risk records an unencrypted SSH private key committed on main; PR #13 reportedly removes the file on a branch, but external rotation/revocation and history remediation have not been verified here.

Assessment:
- Host isolation/capability infrastructure is potentially defensible, but credential exposure and failing runtime checks are release blockers.
- Immediately rotate/revoke the exposed credential at its issuer, remove it from active use, audit access, and plan history remediation. Deleting a file in a later commit alone is not sufficient.
- Do not deploy this host substrate externally until secrets, runtime tests, boot/recovery and isolation gates pass.

Links: [repo](https://github.com/Shtenco/synergy_turbo_linux)

## Cross-repository architecture conclusions

The intended separation is coherent and should be enforced, not collapsed:

```text
synergy_system       → architecture and authority map
synergy_meta_os      → per-node service lifecycle and capabilities
synergy_turbo_linux  → host/kernel isolation substrate
synergy_net          → P2P transport observations
synergy_agi_nexus    → model inference and benchmark provenance
synergy_pay_system   → payment execution and settlement evidence
synergy_financial_os → accounting recognition and financial truth
```

The critical economic chain remains:

```text
external event
→ payment/settlement evidence
→ reconciliation
→ Financial OS recognition
→ double-entry ledger
→ close/snapshot
→ human or multisig authorization
→ payment execution
→ new settlement evidence
```

Do not merge these authorities into a single "super-agent" or root process.

## Priority order for the next engineering pass

1. **Financial OS PR #33 and #40:** promote one coherent, tested canonical runtime; do not keep dozens of feature branches as the de facto source of truth.
2. **System maturity gate:** identify exact registry verification failure; make maturity and security gates pass on one SHA.
3. **Pay System:** repair current CI and prove provider settlement/reconciliation with controlled sandbox evidence.
4. **Meta-OS:** repair runtime tests and prove least-privilege + rollback in an executable local node.
5. **TURBO Linux:** secret rotation/revocation and history remediation before any deployment; fix Stage-1F and MetaFS smoke.
6. **NEXUS:** repair BIP39 and contract-security checks; preserve model non-authority.
7. **SynergyNet:** refresh CI and prove multi-host transport under churn.

## Limitations

- This is not a full line-by-line audit of seven repositories.
- Branch counts are first-page GitHub API snapshots with per_page=100; all returned 100-or-fewer branches for each repository in this wave.
- Open PR counts are current snapshots; PR diffs were inspected only for selected high-impact changes.
- Some job log archives were unavailable; where only step summaries were returned, the failing test/assertion is not inferred.
- No production endpoint, live payment, custody, customer deployment, host isolation boundary or external settlement was independently exercised.
- No repository was merged, deleted, archived, or deployed.


## Follow-up verification — 2026-12-02 19:30 UTC

This section supersedes ambiguous statements in the first Wave 2 draft where later log inspection provided more precise evidence.

### Meta-OS: one real regression isolated and fixed on PR #31 branch

The earlier failed run #46913600223 reported 30 passed / 1 failed. The initial failure was a test-fixture defect: the test used an incomplete manifest, so the parser stopped at required-field validation before testing deep nesting. PR #31 corrected that fixture, but the next run #46924752252 then exposed a real gap: Python's JSON decoder accepted the 1,200-level nested array, so the test's expected rejection did not occur.

A bounded pre-parser nesting scan was added to `runtime/orchestrator.py` on the existing PR #31 branch. It counts structural brackets outside quoted JSON strings and rejects nesting above 64 levels with a controlled `ManifestError`. A second regression test ensures bracket characters inside string values do not count as structural nesting.

Validation progression:
- Run #46952001346: compile failed because the first patch emitted a malformed backslash comparison. This was caught by compileall before tests.
- Run #46952188961: compile passed; 30 passed / 1 failed because the test expected the old error wording. The controlled depth rejection itself worked.
- The error wording was aligned with the established test contract.
- A final additional test for brackets inside strings was added on the same PR branch. Its new run is pending/awaiting result at the time this document is written; do not yet claim the expanded 32-test suite passes.
- PR #31 remains Draft and unmerged. Even after CI passes, this is a Linux compatibility runtime, not a production isolation sandbox.

PR: https://github.com/Shtenco/synergy_meta_os/pull/31

### System federation gate: exact registry discrepancies

The PR #57 branch has removed the stale hard-coded counts (91 owner repos and 75 interface repos). The current gate then reaches deeper consistency checks. A direct comparison of the branch registries found:

- Interface registry: 77 entries, declared 77.
- ADAPTER_INTEGRATED: 41 entries.
- Non-integrated interface set: 36 entries.
- Federation backlog: 33 entries, but its counters claim 42 integrated and 33 non-integrated.
- Four non-integrated repositories are missing from the backlog:
  - `Shtenco/shtenco_multi_threaded_trading_robot_with_machine_learning_python`
  - `Shtenco/synergy_hierarchical_cognitive_memory_architecture`
  - `Shtenco/synergy_long_term_harness`
  - `Shtenco/synergy_turbo_linux`
- One backlog entry is stale/renamed: `Shtenco/multi_threaded_trading_robot_with_machine_learning_python`; the interface registry contains the `shtenco_`-prefixed repository instead.
- Security blockers marked `federation_promotion_blocked=true` contain five unresolved repositories, while only three are marked `SECURITY_BLOCKED` in the interface registry. The two exceptions are `synergy_ai_trade_terminal` (currently `EXTERNAL_RUNTIME_PENDING`) and `synergy_hierarchical_cognitive_memory_architecture` (currently `ARCHITECTURAL_ONLY`).

These are registry consistency issues, not runtime integration failures. The two `ARCHITECTURAL_ONLY` entries are explicitly classified, but the current maturity gate rejects that status after a full maturity audit. The gate policy needs an explicit decision: either these entries are accepted as terminal non-runtime/architecture-only classifications with no promotion claim, or they must be reclassified and receive backlog/security treatment. Do not simply weaken the gate to force green.

Important freshness gap: `synergy_system/registry/SYNERGY_REPOSITORIES.json` still declares 92 owner repositories (dated 2026-11-20), while the canonical `Shtenco/synergy/registry/repos.json` now contains 115. PR #57's description refers to a 112-repository pass, but its current branch's owner registry still contains 92 records. The system gate checks only internal count consistency, not freshness against the canonical 115-owner inventory. A separate, controlled registry-sync change is required; owner repositories must not be mistaken for runtime interfaces.

PR: https://github.com/Shtenco/synergy_system/pull/57

### Financial OS: clarify CI state and promotion gate

- PR #33 is still Draft, and GitHub currently reports `mergeable=false`. Its exact head SHA is `11e692e71a01bc50ea8e68cd04f8083844a0070d`. The two associated workflows (`canonical-core-ci` and `distribution-available-capacity-v4`) are failed. Job-log retrieval was unavailable in this pass, so the underlying assertion or runner failure is not inferred.
- PR #40 is Draft and GitHub reports `mergeable=true`, but its workflow is failed. Its own PR description states that jobs had `runner_id=0`, no runner name and zero executed steps. Therefore the Python 3.11/3.12 contract tests did **not** execute; the failure is infrastructure-level, not evidence of test assertions failing.
- PR #40's code changes materially strengthen the recognition boundary (mandatory SETTLED evidence, exact boolean `reconciled=true`, explicit empty reconciliation breaks, finite journal amounts/NAV deltas and timezone-aware recognition). Its own limitations remain: no producer authentication, no independent receipt verification, no event-ID binding, no idempotency/duplicate recognition, no proof of legal ownership and no distribution authority.

Do not describe PR #40 as having failed Python tests; describe it as **CI unable to allocate a runner / tests not executed**. Do not promote PR #33 until its mergeability and failed workflows are resolved on the exact candidate SHA.

PRs: https://github.com/Shtenco/synergy_financial_os/pull/33 · https://github.com/Shtenco/synergy_financial_os/pull/40


### Final verification update — Meta-OS and System

- Meta-OS PR #31 received the follow-up string-bracket regression test. Final run #46952553560 on exact head `713e5a310c6a8ae229dba7a9026ad913cd19390d` passed `python -m compileall -q runtime tests` and the full suite: **32 passed in 0.50s**. PR remains Draft/unmerged.
- System PR #57 registry reconciliation was applied on its existing feature branch. The resulting interface/backlog sets now agree exactly: 77 interface repositories, 41 integrated, 36 non-integrated, 36 backlog entries, zero ARCHITECTURAL_ONLY entries, and exact equality between unresolved federation-promotion blockers and SECURITY_BLOCKED statuses (five each).
- The federation maturity gate passed on head `b1dca1372f85b31ac8cf4ba1507fd98185bab936` (run #46953095730); the federation security gate also passed on that head (run #46953095500).
- A separate typed-contract workflow on an earlier intermediate commit failed because the test dynamically loaded a Pydantic model without registering the module in `sys.modules`. The test loader was corrected on the branch; a fresh typed-contract workflow is running on the new head and must be checked before the PR is described as fully green.
- The 115-owner canonical inventory is still not yet synchronized into `synergy_system/registry/SYNERGY_REPOSITORIES.json`; that file remains a separate stale 92-owner snapshot. The 77 interface registry is intentionally a different scope and must not be inflated to 115 just to match owner repository count.


## Follow-up verification — 2026-12-02 20:50 UTC

This addendum supersedes earlier CI observations where newer run evidence is available. All conclusions remain commit-scoped.

### System PR #57 — three federation checks green

Current PR head: `5409e88c23c485c7d2619f5384323184f9539326` (branch `feat/synergy-112-associative-expansion-2026-11-24`).

On this exact head, the following workflows completed successfully:
- Federation Maturity Gate, run `46954866528`; job `maturity-gate`: registry verification and security-blocker verification both succeeded.
- Federation Security Gate, run `46954879150`; job `security-gate`: unresolved security-blocker enforcement succeeded.
- Typed Contracts, run `46954878902`; registry/graph validation, architecture invariants, schemas and typed trace all succeeded.

This supersedes the earlier intermediate-commit note that typed-contract validation was still pending. PR #57 remains Draft/Open/unmerged. Its successful CI does not update `main`: current `main` remains `455160ee87f08380c3a95ed022b8bbe69e7ec55a`. The owner inventory mismatch also remains: canonical `Shtenco/synergy/registry/repos.json` has 115 owner repositories, while the System owner registry is a separate stale 92-record snapshot. The 77-interface registry is a distinct scope and must not be forced to 115.

### Meta-OS PR #31 — runtime test suite green

Current PR head: `713e5a310c6a8ae229dba7a9026ad913cd19390d`. Run `46952535408` (push) and run `46952553560` (pull request) both completed successfully. The job step summaries confirm successful compile and test steps. The PR's validation record reports **32 passed**. PR #31 remains Draft/Open/unmerged; repository `main` remains `cf3d18ca533ca9824794ad48e208b41b0fdf4475`.

This does not close the broader Meta-OS security gate. PR #32 remains a separate Draft security-hardening change and documents the lack of signed manifests, measured attestation, kernel-enforced isolation, race-free artifact handoff, health-gated supervision and production rollback. Do not infer that PR #31's tests establish production sandboxing.

### Financial OS — promotion remains blocked

Current `main`: `ee8a965a034d84e98e524e62e1ba74d43b2003dc`.
- PR #33 remains Draft/Open, 444 commits, 365 changed files, +39,241/-1, and GitHub reports `mergeable=false`. The canonicalization surface is too large and not mergeable at this snapshot; do not merge or treat it as a single reviewed promotion unit.
- PR #40 remains Draft/Open and GitHub reports `mergeable=true`, but its Python 3.11/3.12 workflows are failed. The PR's own validation statement says the jobs ended before runner allocation (`runner_id=0`, zero executed steps); therefore those compile/tests did not execute. Its stricter settlement-recognition contract is useful but does not authenticate the settlement producer, independently verify external receipts, bind event IDs, enforce idempotency or establish legal ownership.
- The latest observed Financial OS contract and DeFi runs remain failed (2026-11-25 and 2026-11-27). The job-log download endpoint returned storage-level 404 in this pass, so the precise underlying failure was not established.

### Payment System and NEXUS — no new green evidence

Current `main` snapshots: Pay System `d9a05854d3ca38f838c835c56fa5189b536da5a0`; NEXUS `997dbe4934f3f114a36d34bc2b0a719eae1f6a6f`.
- Pay System CI and Solidity runs on branch `federation-v3-domain-expansion` remain failed (2026-11-20). PR #24 is a documentation-only audit of findings F-064–F-140; its 65 scenarios are specifications, not executed regression tests. No provider sandbox or live settlement evidence was produced by that audit.
- NEXUS BIP39 Engine and contract-security workflows on `exp/bip39-question-answer-v1` remain failed (2026-11-29). Job-log retrieval was unavailable; no specific test failure is asserted here. Keep inference non-authoritative until the checks pass and model/data provenance is reproducible.

### Evidence retrieval limitation

GitHub's job-step summaries were available for the successful System and Meta-OS runs. For the older failed jobs, the workflow job-log endpoint returned storage-level `BlobNotFound` (404), so this pass records workflow/job conclusions but does not invent root causes. No code, branch, PR state, deployment or financial state was changed during this follow-up.

### Updated next gates

1. Review PR #57's exact registry diff and decide whether to sync the separate 92-owner registry to the canonical 115-owner inventory; preserve the distinct 77-interface scope.
2. Review Meta-OS PR #31's code and 32-test suite, then separately resolve PR #32's cryptographic trust and OS-isolation blockers before any production claim.
3. Split Financial OS PR #33 into reviewable canonical slices or otherwise resolve its mergeability and executed CI; re-run PR #40 tests on actual runners.
4. Retrieve or re-run Pay System and NEXUS failures with retained logs; require exact SHA, executed tests and provider/provenance evidence before maturity upgrades.


### Correction after direct PR #57 registry-set comparison

A direct, machine-readable comparison was completed against the canonical owner registry at blob `ea5132e4a09afa1de7a1973cb59023570abf05cf` and PR #57's branch files:
- Canonical owner registry: 115 unique `full_name` values.
- PR #57 `SYNERGY_REPOSITORIES.json`: 115 unique `full_name` values.
- Set difference: **0 missing, 0 extra**. The 115 owner records now match exactly on the PR branch; the earlier 92-owner mismatch is resolved in this candidate, not yet on System `main`.
- Interface registry: 77 unique records; 41 `ADAPTER_INTEGRATED`, 36 non-integrated.
- Federation backlog: exactly 36 unique entries and an exact set match to the 36 non-integrated interface records.
- Security blocker registry: 5 unresolved federation-promotion blockers; exact set match to the 5 `SECURITY_BLOCKED` interface records.
- The maturity gate code explicitly enforces the 77-interface/backlog/security set relationships and owner-registry internal count/uniqueness. It does not itself fetch or compare against the external canonical owner inventory; the 115-to-115 exact comparison above was performed separately during this audit.

This provides stronger evidence for PR #57 than the prior note: the owner registry synchronization is now present and exact on the branch, and all three required CI workflows passed on its current head. The remaining gate is review/approval and merge to `main`; no merge was performed. The PR/branch naming still says “112” although the synchronized owner inventory and new map are 115, so titles/docs should be normalized before final acceptance.


## Follow-up verification — 2026-12-02 21:07 UTC

### System PR #57: branch is green; main is still red; PR narrative is stale

Current branch head `5409e88c23c485c7d2619f5384323184f9539326` has successful Federation Maturity Gate, Federation Security Gate, Typed Contracts, and Federation validation runs. The direct 115-record set comparison above remains exact.

However, the same-time push run on `main` at `455160ee87f08380c3a95ed022b8bbe69e7ec55a` failed in an executed runner. Its exact log is:
`OWNER INVENTORY GATE: FAIL 92 92`.
The gate fails before checking interface/backlog/security registries. Thus PR #57 fixes this owner-inventory failure on its branch; main has not received that fix.

PR #57's current title/body remain stale:
- title still says “112 repositories”;
- body says the canonical inventory was 92 plus 20 newly discovered, despite the branch now carrying 115 and exact canonical set equality;
- body still reports the maturity gate as failing on the old registry-consistency blockers, despite the current branch's three relevant gate workflows succeeding.
The PR is still Draft/Open. Its branch name also retains “112”. Before merge, revise title/body and date-scoped docs to describe 115 owner repositories, 77 interfaces, 39 contracts, and the actual successful exact-head checks. Do not imply that main is green.

### Financial OS PR #33: large, diverged canonicalization branch; no current executed test evidence

Live GitHub metadata:
- PR #33 head `11e692e71a01bc50ea8e68cd04f8083844a0070d`, branch `feat/distribution-available-capacity-v4-refund-restored-20260828`, last updated 2026-11-20.
- Base at PR creation `8577ac3da6515695afd7f15c14837dbe506357d6`; current main is `ee8a965a034d84e98e524e62e1ba74d43b2003dc`.
- GitHub compare from current main to PR head reports **444 commits ahead and 24 behind**; compare status `diverged`. GitHub reports `mergeable=false`.
- Changed-file inventory: 365 files: 34 workflows, 36 config files, 42 docs, 21 fixtures, 61 JSON schemas, 84 Python package modules and 85 tests.

The PR does contain substantial useful reference implementation: deterministic ledger-event/close/Merkle-proof code, settlement receipt v2, revenue recognition v2, requirement/schema registries and a broad test suite. But it is not safe to equate file count or test count with verified canonical readiness.

Specific review boundaries:
1. The core journal's `AppendOnlyJournal` is an in-memory Python object with an in-process list and event-ID set. Its own docstring calls it a minimal append-only event journal. It does not itself provide durable storage, tamper-evident persistence, transactional commit or external evidence authentication.
2. The settlement receipt v2 consumer checks strict shape, canonical digest, typed fields and lineage. A content digest proves payload integrity relative to that digest; it does not independently prove the referenced bank, broker, PSP or chain event occurred. The code/docs explicitly leave external producer authentication and independent receipt verification to upstream trust boundaries.
3. The schema history contains overlays `schema_registry_v1.json` through `schema_registry_v31.json`. Named test modules exist for v2-v8; the generic registry-integrity test reads v1. No dedicated v9-v31 chain/overlay tests were present in the 85-file test inventory. This is a validation gap to close before treating the full append-only schema lineage as mechanically verified.
4. Two latest observed workflows on the exact PR head — `canonical-core-ci` run `44673594162` and `distribution-available-capacity-v4` run `44673594230` — are marked failed, but the GitHub job summaries return zero steps and the log endpoint returns storage `BlobNotFound`. Therefore the tests were not evidenced as executed; do not infer a code-level failure or a pass.
5. PR #33's 444-ahead/24-behind divergence and mergeability=false require reconciliation against current main and reviewable slices, not blind merging of the entire branch.

Recommendation: preserve PR #33 as a source/provenance bundle for now. Extract small canonical promotion slices (core accounting/ledger; settlement evidence boundary; schema registry; distribution capacity) with exact parent SHAs, focused CI that actually executes, and explicit owner approval. No merge or code change was made in this pass.

### Financial OS PR #40: security contract improvement, execution evidence still absent

PR #40 is based on current main and adds a strict recognition contract requiring settled status, JSON boolean reconciliation and an empty reconciliation-break list, plus finite decimals, balanced per-asset journal entries and timezone-aware timestamps. Its security-boundary document correctly states that this is not enough for production: producer authentication, external receipt verification, settlement-event ID binding, duplicate/idempotent recognition and legal ownership remain unresolved.

The latest exact-head Python 3.11/3.12 runs fail before runner steps (`runner_id=0`; no executed steps). Thus the code change is promising but currently **unverified by CI**, not a demonstrated test failure and not a demonstrated pass.

### Updated decision

- System PR #57: candidate for review/merge only after correcting its stale narrative; main remains blocked by the 92-owner inventory gate.
- Meta-OS PR #31: 32 tests pass on its exact head; PR #32 and production isolation remain separate security work.
- Financial OS PR #33: do not merge as one unit; diverged, non-mergeable and lacking executed current-head tests.
- Financial OS PR #40: retain as a narrow security hardening candidate, but re-run tests on actual runners and close external evidence/idempotency gaps.
- No PR was merged, closed, retargeted or force-pushed; no production or financial state was changed.


### Pay System PR #20 / #24 — settlement outbox design is useful, but numeric and signature gates are insufficient

Current observed PR state:
- PR #20 `federation-v3-domain-expansion`, head `297a91fa58351e7535a6ecb279d8ec25af84aa3d`, 11 commits, 5 changed files, +554 lines; open, non-Draft, GitHub reports mergeable.
- Exact-head CI run `44674769343` and Solidity run `44674769350` are failed. Their job-log storage is unavailable (`BlobNotFound`); the job summaries do not expose executed step results. No passing execution evidence is available.
- PR #24 is an open Draft with 32 commits but only one changed file: `docs/audits/PAY_SYSTEM_SETTLEMENT_AUDIT_2026-11-11.md` (+1,130 lines). It is an audit artifact, not an implementation or a regression-test suite.

Static review of PR #20's new `federation_contracts.py` and `federation_outbox.py` found concrete pre-merge hardening requirements:
1. Monetary and quantity fields use binary `float` (`gross_amount`, `fees`, `net_amount`, `amount`, `quantity`, `max_total_cost`). Use canonical decimal strings / Decimal at contract boundaries and integer minor units where the asset scale is fixed; SQLite `REAL` is not an exact accounting representation.
2. Numeric validation checks comparisons such as `value < 0` or `value <= 0`, but does not reject NaN/infinity explicitly. NaN can pass ordinary comparison-based positivity checks. Validate `math.isfinite` for floats as an immediate guard, then replace floats with exact decimal/integer representations.
3. `SettlementEvidence` checks a non-empty external reference for SETTLED/PARTIAL and non-negative fees, but does not enforce gross/net/fee conservation (`gross = fees + net`), positive/finite amounts, asset normalization, or timezone-aware settlement time.
4. The outbox docstring calls the event “signed”, but the implementation shown checks only `SHA-256(event_bytes) == expected_event_hash`. A caller-provided hash is not signature verification and does not authenticate an event producer. Add a signature envelope, pinned trust roots, key rotation/revocation and signer-to-provider identity binding before treating the event as trusted.
5. The SQLite transaction/outbox itself is a useful atomicity/idempotency pattern: it commits settlement facts and an outbox row together, rejects conflicting replay and includes an injected crash rollback test. Keep this primitive, but do not promote it to authoritative settlement until the preceding financial and cryptographic checks are addressed.

The tests added in PR #20 cover positive quantity, presence of external reference, typed budget payload, atomic commit, crash rollback, idempotent replay and event-hash mismatch. They do not cover NaN/infinity, precision loss, gross/net mismatch, timestamp validity, signature verification, key revocation or provider identity. The exact-head CI did not provide executed test results in this audit.

**Disposition:** PR #20 is a useful architecture candidate, not ready to be treated as a settlement authority. Add adversarial tests and exact numeric/signature semantics before merge or production use. PR #24 should remain a documentation/audit record and must not be counted as implementation closure.



### NEXUS PR #22 — BIP39 engine is a deterministic codec, not a trained neural model

PR #22 (`exp/bip39-question-answer-v1`) is open Draft, mergeable at the GitHub metadata snapshot, with 14 commits and 7 changed files (+2,485 lines). Exact head: `a39ac5e0679ae197d58560b3fec21873c7e408c1`.

Source review:
- `engine.py` hashes the exact question UTF-8 bytes with SHA-256, uses the 256-bit digest as BIP39 entropy, appends the standard 8-bit BIP39 checksum, and encodes 24 11-bit indices using the pinned official English wordlist SHA-256.
- The decoder reconstructs the entropy and verifies the BIP39 checksum. The tests include the official zero-entropy vector, exact UTF-8 handling, whitespace/Unicode distinctions, wordlist digest pinning, checksum rejection and round-trip checks.
- The engine itself is deterministic ordinary Python code. It is not a transformer, does not learn a question-to-mnemonic mapping, and cannot infer a question from the mnemonic. The mnemonic can recover the 256-bit SHA-256 digest, not the original arbitrary-length question.
- `generate_dataset.py` creates synthetic tool-use examples; the README explicitly says training has not been run and the generated corpus is not a replacement for executing the codec.
- The README correctly states that question-derived mnemonics are not secure wallet seeds. Since the input question may be guessable and the output deterministic, it must never be used as a wallet backup or source of funds.

Validation evidence:
- The PR's BIP39 Engine workflow and both contract-security matrix jobs are failed on exact head `a39ac5e...`.
- Job summaries do not expose executed steps; the older job-log endpoint was unavailable in this audit. Therefore the current CI failure cannot be attributed to a particular assertion, and no successful exact-head test run is evidenced.
- The nine local unit tests in the PR are useful codec tests, but they do not demonstrate any learned model accuracy or 100% generalization.

**Disposition:** retain as a deterministic BIP39 codec/tool adapter candidate. Keep it strictly separate from model training and from wallet/key generation. Before promotion, obtain an exact-head run with visible executed test steps and pass the independent contract-security workflow. If the objective is neural tool selection, train/evaluate only the routing/formatting layer and always call the deterministic codec for the cryptographic transformation.



### TURBO Linux SSH key incident — current-tree removal verified; credential response remains unverified

A fresh recursive tree check of `synergy_turbo_linux/main` (82 entries, not truncated) found no `Linux Ubuntu.ppk`, `.pem`, `.key`, `id_rsa` or `id_ed25519` artifact. The incident report identifies the historical blob as an unencrypted PuTTY private key and explicitly says rotation/revocation, unauthorized-use review and history remediation are not proven.

Git history confirms:
- original upload commit: `49e0de3aaa6282682b528f5fc99f98b11ebd7bda` (2026-02-24);
- removal from current main tree: `c5ee1119369cd90c9ff23b346a405ac3e8bc6cad` (2026-11-21);
- the file's historical blob remains part of reachable Git history unless history is separately rewritten;
- PR #13 (`security/remove-committed-ssh-private-key-20260904`) is **closed, unmerged**. It must not be cited as the mechanism that changed main.

This corrects the earlier wording that the private key was still present in the current main tree. Current-tree removal is verified. The security blocker remains until the old public key is confirmed revoked on every target, replacement credentials are installed, dependent credentials/logs are reviewed, and a human-approved history-remediation decision is completed. Do not print or copy the private-key bytes into audit reports or chat.
