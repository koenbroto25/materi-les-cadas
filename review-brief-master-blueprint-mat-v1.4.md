# REVIEW BRIEF — MASTER BLUEPRINT MATEMATIKA v1.4

- **Status:** READY FOR INDEPENDENT FRESH-ROOM REVIEW; reviewer not yet assigned / review not yet performed.
- **Repository:** koenbroto25/materi-les-cadas
- **Branch:** main only
- **Object under review:** master-blueprint-mat.md v1.4
- **Review mode:** independent fresh-room, blind to prior audit findings and author revision notes.
- **Purpose:** determine whether the Mathematics master blueprint is internally coherent, mathematically/pedagogically sound, source-aligned within the evidence supplied, implementable as a content standard, and ready for owner approval.

## 1. Exact baseline

The reviewer must fetch the current HEAD of main and record the commit SHA and blob SHA of every file actually inspected. Baseline at brief preparation:

- Master Blueprint Matematika v1.4 blob: afcba26087f62e8998ad18d855689520edcba616
- Audit Reference Matematika v1.7 blob: c0aa81d56ac0f36f29fcbcaa1028992ccf7ac9e6
- Project Rules blob: 8ebe60619121d4c60e30e171a64de937fd93cc1e

If any blob SHA differs when review begins, report the new SHA and review the current main version; do not review a stale local copy.

## 2. Required review packet

Read the following current-main documents as applicable:

1. project-rules.md — governance, repository boundaries, approval gates.
2. master-blueprint.md — universal learning-design standard.
3. ai-audit-reference.md — universal audit standard.
4. master-blueprint-mat.md — object under review.
5. ai-audit-reference-mat.md — domain-specific audit criteria.
6. acuan-tka-mat.md — TKA Mathematics scope, profile and source protocol.
7. Relevant official curriculum/TKA primary sources and prior-learning source materials needed to verify claims made by the master blueprint.

Do not infer that a source has been verified merely because it is cited by an internal document. Open and inspect primary sources where the claim requires it. List every source not accessed and mark affected claims NOT VERIFIED.

## 3. Fresh-room / blindness requirements

- Do not use prior audit reports, revision registers, issue comments, previous reviewer findings, or author explanations as evidence.
- Do not inspect SD-01 v2.2 as a proxy for the master standard unless a specific example is required to test a master-level rule; if used, disclose that use and do not treat its owner approval as approval of this master document.
- Do not assume author changes are correct because they are described in the change log.
- Independently test the rules and examples in the current v1.4 artifact.
- Record whether key/answer checks are BLIND, NON-BLIND, or PARTIAL-BLIND.

## 4. Required review dimensions

1. **Governance and scope:** consistency with project rules, universal blueprint, approval and production boundaries.
2. **Mathematical pedagogy:** prerequisite validity, S00 diagnostic design, concept/representation/procedure progression, Three-Step Solutive Learning, Gerbang PASS, quick strategies and transfer.
3. **Question modelling:** correct use of TKA Question Detective only where contextual modelling is required.
4. **Assessment design:** item validity, skill-level evidence, scoring/rubrics, MCMA exact-set rules, automatic grading for independent self-study, and response normalization.
5. **Novelty and evidence independence:** worked examples, checkpoints, gate, final, retest and transfer must serve distinct evidence functions where required.
6. **Visual standards:** mathematical accuracy, accessibility, asset specification and clear separation between specified assets and produced/QA-passed assets.
7. **TKA alignment and prior learning:** verify claims against current official sources and prior-learning evidence; distinguish official requirements from internal editorial conventions.
8. **Timing:** distinguish difficulty, cognitive level and target time; assess provisional/un-calibrated values without treating them as empirical facts.
9. **Repository/LMS boundary:** content evidence requirements must not prescribe LMS runtime implementation, APIs, storage, event transport or permissions.
10. **Definition of Done and consistency:** no contradictions across sections, no missing dependencies, and no ungrounded universal rules.

## 5. Adversarial tests

At minimum, test:
- a student with a high aggregate score but one critical prerequisite gap;
- a correct final answer reached through an invalid process where process is part of the construct;
- a MCMA response with one correct option omitted and one incorrect option added;
- a self-study item that requires an ungradable free-response explanation;
- equivalent fraction input when simplest form is explicitly requested;
- a transfer item that only changes numbers but retains the same reasoning path;
- a retest that accidentally repeats the original item;
- a visual specification that is mistaken for a produced/verified asset;
- a timing target that is treated as calibrated without empirical evidence;
- a content blueprint that specifies LMS technical behavior outside repository scope.

For each test, state stimulus, expected result, actual design behavior, evidence location and severity.

## 6. Required report format

Provide:
- exact repository/branch/commit/blob baseline;
- scope inspected and not inspected;
- verdict: PASS / PASS WITH CONDITIONS / CHANGES REQUIRED / NOT AUDITABLE;
- findings with unique IDs, severity, exact location, evidence, impact and acceptance criteria;
- results for each of the 10 review dimensions;
- adversarial test outcomes;
- blind/non-blind status;
- source verification table with dates/URLs/sections;
- residual risks and downstream checks not performed.

Do not claim runtime, accessibility, pilot, calibration, or effectiveness results unless those tests were actually run. Do not treat expert review as a separate mandatory acceptance gate. Do not treat approval of SD-01 v2.2 as approval of this master blueprint.

## 7. Independence and decision boundary

The reviewer provides an independent verdict only for master-blueprint-mat.md v1.4 at the reviewed commit. The reviewer does not grant owner approval. Owner approval remains a separate decision after findings and acceptance criteria are reconciled. Production authorization, asset/HTML/H5P QA, runtime acceptance, and empirical validation remain separate gates.

