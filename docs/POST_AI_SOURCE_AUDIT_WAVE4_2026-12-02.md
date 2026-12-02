# Post-AI Portfolio Source Audit — Wave 4
**Date:** 2026-12-02  
**Scope:** branch ancestry, PR metadata, source-level review and CI status for Financial OS, Pay System and AGI NEXUS.  
**Status:** partial audit. No merges, releases, payment operations or deployments.

## Executive finding

The financial execution/accounting path remains the highest-risk integration area. Financial OS has a large canonicalization branch substantially behind main and without executed hosted CI PASS evidence in its own PR description. Pay System's federation expansion branch is 20 commits behind main and its CI/Solidity checks failed. A separate Pay System audit PR contains important findings but is documentation-only and explicitly says its regression scenarios were not executed. NEXUS's BIP39 question encoder is a deterministic hash-to-mnemonic transform, not a trained model or a way to recover the question; its two PR checks failed and logs were unavailable.

## 1. Financial OS — implementation volume is not canonical promotion

### Main-branch source state
The root of synergy_financial_os/main contains only LICENSE, README, assets/, contracts/, docs/ and tests/. The sinergy_financial_os/ runtime package is absent from main.

### PR #33 — canonicalization
- Open, Draft, mergeable=false.
- Actual head: 11e692e71a01bc50ea8e68cd04f8083844a0070d.
- PR body still references candidate d21ce6b5bd91422c45f938b2d4ec641974106944; reconcile this evidence/head discrepancy.
- 444 commits ahead, 24 behind main.
- 365 changed files, +39,241 / -1.
- PR body explicitly states hosted CI has not exposed executed-step/log PASS evidence and no live external-value-to-next-capacity runtime fixture has been captured.

Assessment: do not attempt to merge this 39k-line/365-file promotion surface as one undifferentiated change. It needs a pinned terminal candidate, fresh base sync, executable test evidence, and a staged promotion strategy. The large implementation lineage is an asset, but it is not a verified main-branch runtime.

Link: https://github.com/Shtenco/synergy_financial_os/pull/33

### PR #40 — settlement recognition hardening
- Open, Draft; 10 commits ahead, 0 behind main.
- Adds strict requirements: settlement payload required; status SETTLED; explicit boolean reconciled is True; explicit reconciliation-break list; finite non-negative journal amounts; account and asset validation; timezone-aware recognition time; non-empty accounting period; typed policy refs.
- Both Python 3.11 and 3.12 workflow jobs failed in run #45515324586.
- GitHub archived-log download returned BlobNotFound for both jobs, so exact failing test names are not asserted.

Assessment: the contract direction is sound, but a stricter contract is only safe when all producers, fixtures and consumers are updated together. Keep Draft until both Python versions pass and the producer-side settlement/reconciliation schema is versioned and enforced.

Link: https://github.com/Shtenco/synergy_financial_os/pull/40

## 2. Pay System — separate the audit from implemented controls

### PR #20 — federation V3 / MetaPay
- Open, non-Draft; 11 commits ahead and 20 behind main.
- Five changed files, +554 lines.
- CI run #44674769343 and Solidity run #44674769350 failed on 2026-11-20.
- The diff defines useful payment concepts: unit of account, payment asset, reserve asset, risk/growth asset; settlement evidence; payment lifecycle; reconciliation; transactional outbox.
- Financial contract models use Python float for quantities and settlement gross/fee/net values, and the SQLite outbox schema uses REAL for those amounts. This is not acceptable for exact financial accounting. Use Decimal at the application boundary and canonical decimal strings or integer minor units in durable storage; define per-asset precision explicitly.
- The branch is 20 commits behind main and requires sync/review before any promotion.

Link: https://github.com/Shtenco/synergy_pay_system/pull/20

### PR #24 — settlement integrity audit
- Open, Draft; 32 commits ahead, 0 behind main.
- One changed file, +1,130 lines; documentation-only.
- Registers findings F-064–F-140 and 65 adversarial regression scenarios.
- The PR explicitly states no application test suite was executed for F-132–F-135 and that scenarios are specifications, not executed tests.
- It states runtime code and financial state were not modified.

The most consequential findings are:
- per-asset conservation and externally backed clearing are not proven end-to-end;
- partial fills, fees, cancellations and unfilled remainders lack a first-class accounting lifecycle;
- settlement state lacks an enforced transition matrix/version guard/terminal immutability;
- durable per-leg execution journaling is absent for ambiguous timeout recovery;
- RESERVED is only a label, not an exclusive cross-intent funds hold;
- reversals/refunds/chargebacks lack a linked lifecycle and cumulative cap;
- collateral pledge/control and valuation/haircut/liquidation lifecycle are not typed;
- no canonical obligation graph binds intent, route leg, provider fill, custody/bank receipt, clearing, fee, journal and beneficiary discharge into a rebuildable conservation proof.

These are source-audit findings and required regression specifications, not observed losses. Some adjacent prototypes exist in other PRs; the audit distinguishes those from the canonical main SettlementEngine path.

### Additional main-source check
The current src/synergy_pay/reconciliation.py uses Decimal, which is correct directionally. However, internal evidence is converted directly into a dict keyed by reference, so duplicate internal references are silently overwritten rather than surfaced as a duplicate break. Add an explicit duplicate-internal-reference finding/test; one-to-one reconciliation must fail closed on duplicates on either side.

Links: https://github.com/Shtenco/synergy_pay_system/pull/24 · https://github.com/Shtenco/synergy_pay_system/pull/20

## 3. AGI NEXUS — BIP39 experiment is deterministic encoding, not learned intelligence

PR #22:
- Open, Draft; 14 commits ahead, 0 behind main.
- Seven changed files, +2,485 lines.
- Both BIP39 Engine run #46267248333 and contract-security run #46267248350 failed on 2026-11-29.
- Archived job logs were unavailable; exact failure causes are not inferred.

Source review shows the actual pipeline: exact question UTF-8 → SHA-256 → 256-bit entropy → BIP39 checksum → 24 word indices → mnemonic.

Important consequences:
- This is a deterministic codec pipeline, not model training. The README explicitly says training has not run.
- The BIP39 phrase can decode to the SHA-256 digest, not to the original question. SHA-256 is not reversible over arbitrary input strings.
- It does not create new entropy, improve SHA-256 preimage search, accelerate mining, solve ECDLP or factorization, or establish information about the question.
- The README explicitly prohibits using question-derived mnemonics as wallet backups/private keys/seeds. Preserve this boundary.

Assessment: retain as a reproducible text-transformation experiment if useful, but do not market it as wallet security, cryptographic entropy generation, AI prediction, or a trained BIP39 transformer. Fix both CI checks and add independent BIP39 known-vector tests before promoting the tool contract.

Link: https://github.com/Shtenco/synergy_agi_nexus/pull/22

## 4. Cross-repository sequence

1. Financial OS: pin one terminal candidate SHA, sync PR #33 with main, split promotion into reviewable slices, and obtain full executed CI plus an external-value-to-capacity fixture.
2. Financial OS #40: identify failed tests once logs are available; keep producer/consumer schemas aligned; require both Python versions green.
3. Pay System #20: rebase from main, replace float/SQLite REAL monetary fields, then rerun Python and Solidity CI.
4. Pay System #24: turn the 65 specifications into executable tests against the canonical main path; prioritize exclusive reservations, idempotency, partial fills, reversal caps, reconciliation duplicates and obligation-graph closure.
5. NEXUS #22: repair both checks, add known BIP39 vectors and exact round-trip/checksum tests; keep question-derived mnemonic output explicitly non-wallet and non-predictive.

## Evidence limitations

- Financial OS and NEXUS job log archives could not be downloaded; exact test failures are unknown.
- Pay System PR #24 is a source audit/specification, not implementation evidence.
- No provider sandbox, external bank/exchange account, custody statement, live payment, production accounting close, or customer deployment was exercised.
- PR status and branch ancestry are point-in-time observations from 2026-12-02.