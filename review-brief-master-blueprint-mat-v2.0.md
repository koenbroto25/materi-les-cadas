# REVIEW BRIEF — MASTER BLUEPRINT MATEMATIKA v2.0

- **Status:** READY FOR EXTERNAL INDEPENDENT FRESH-ROOM REVIEW; reviewer not assigned; review not performed.
- **Repository:** `koenbroto25/materi-les-cadas`
- **Branch:** `main` only.
- **Object under review:** `master-blueprint-mat.md` v2.0.
- **Review mode:** independent fresh-room review by an external LLM or independent human reviewer who has not participated in authoring or prior internal audit.
- **Purpose:** determine whether v2.0 is internally coherent, mathematically/pedagogically sound, source-aligned within evidence supplied, implementable as a content standard, and ready for Owner approval.
- **Boundary:** reviewer issues a verdict only; reviewer does not approve on behalf of Owner or authorize production.

## 1. Exact baseline to fetch at review start

The reviewer MUST fetch the latest `main` HEAD at the start and record the exact HEAD commit SHA and blob SHA of every file actually inspected. Baseline at brief creation:

- `master-blueprint-mat.md`: `5735837aaceedf0edaf55732ff7462f55c991db8`
- `master-blueprint.md`: `1cc3063285b297f494da81e01111ee33281913b2`
- `ai-audit-reference-mat.md`: `fe8c4dcbe8449dc3b270ecfafc27535aa9d6b6aa`
- `project-rules.md`: `b741cd86248569e7f25ac9d9e453b1383b352241`
- `acuan-tka-mat.md`: `e81c4f7b219ddb360f0008a3531067f6e4d7cb45`

If any blob SHA changes before review begins, use the current `main` content, record the new SHA, and review that version. Do not review a stale copy. Do not create or use another branch.

## 2. Required review packet

Read these files from current `main`:

1. `project-rules.md` — governance, scope, review and approval gates.
2. `master-blueprint.md` — universal design and governance requirements.
3. `ai-audit-reference.md` — universal audit criteria.
4. `master-blueprint-mat.md` — object under review.
5. `ai-audit-reference-mat.md` — Mathematics-specific audit criteria.
6. `acuan-tka-mat.md` — TKA Mathematics profile, source provenance and timing protocol.
7. `materi matematika/ACUAN-UTAMA-REVISI-DAN-PEMATANGAN-TKA-MATEMATIKA-2027.md` only where a historical or research claim in the master needs corroboration.
8. Relevant official primary TKA/CP sources needed to verify claims made by the master.

Do not use prior review reports, revision registers, cross-audit outcomes, author notes, or earlier reviewer findings as evidence for the verdict. They may be inspected only after the independent verdict is completed, if the reviewer needs a separate reconciliation stage. Do not infer source verification merely because an internal document cites a source. Open and inspect primary sources where needed. Mark inaccessible or uninspected sources NOT VERIFIED and identify affected claims.

## 3. Fresh-room and blindness requirements

- Start from the exact current `main` baseline; do not rely on conversation summaries or prior audit context.
- Do not inspect prior audit findings or author explanations before completing the independent assessment.
- Independently test the normative rules, examples, constraints and internal consistency of v2.0.
- Do not assume the changes described in changelog are correct; test the actual content.
- Record key/answer checks as BLIND, NON-BLIND, or PARTIAL-BLIND. This review concerns a master blueprint, not certification of the 385 exercise items in the SMP ledger.
- Disclose whether reviewer is a human or external LLM, and disclose any limitation on subject expertise or source access.

## 4. Required review dimensions

1. **Governance and scope:** consistency with universal master and project rules; approval, provenance and production boundaries.
2. **Mathematical pedagogy:** prerequisite validity, S00 diagnosis, concept/representation/procedure progression, Three-Step, Gerbang PASS, quick strategies and transfer.
3. **Question modelling:** use of TKA Question Detective only where contextual modelling is required.
4. **Assessment design:** item validity, skill-level evidence, scoring/rubrics, MCMA exact-set, automated grading for independent self-study and response normalization.
5. **Novelty and evidence independence:** worked examples, checkpoints, gates, final, retest and transfer have distinct evidence functions where required.
6. **Visual standards:** mathematical accuracy, accessibility, asset specification and separation of specified assets from produced/QA-passed assets.
7. **TKA alignment and prior learning:** verify claims against current official sources and prior-learning evidence; distinguish official requirements from internal editorial conventions.
8. **Timing:** distinguish difficulty, cognitive level, target time and empirical calibration; check S02-A/S02-B separation, precision guardrails, 150-second package average versus item targets, and mandatory S02-B in each Mathematics chapter.
9. **Repository/LMS boundary:** content evidence requirements must not prescribe LMS runtime implementation, APIs, storage, event transport, authorization or permissions.
10. **Definition of Done and consistency:** check cross-section consistency, dependencies, missing acceptance criteria and ungrounded universal rules.

## 5. Adversarial tests

At minimum, test and report:
- a student with a high aggregate score but one critical prerequisite gap;
- a correct final answer reached through an invalid process where process is part of the construct;
- an MCMA response omitting one correct option and adding one incorrect option;
- a self-study item requiring an ungradable free-response explanation;
- equivalent fraction input where simplest form is explicitly requested;
- a transfer item that changes only numbers while retaining the same reasoning path;
- a retest that accidentally repeats the original item;
- a visual specification mistaken for a produced/verified asset;
- a timing target treated as calibrated without empirical evidence;
- a content blueprint specifying LMS technical behavior outside repository scope.

For each test, state stimulus, expected result, actual design behavior, exact evidence location and severity.

## 6. Required report format

Provide:
- repository, branch, HEAD commit and blob SHA baseline;
- exact scope inspected and not inspected;
- verdict: PASS / PASS WITH CONDITIONS / CHANGES REQUIRED / NOT AUDITABLE;
- findings with unique IDs, severity, exact location, evidence, impact and acceptance criteria;
- results for each of the 10 review dimensions;
- adversarial test outcomes;
- blind/non-blind status;
- source verification table with dates, URLs and sections;
- residual risks and downstream checks not performed.

Do not claim runtime, accessibility, student pilot, calibration or effectiveness results unless actually tested. Do not treat expert review as a separate mandatory acceptance gate. Do not treat approval of SD-01 v2.2 or Master Blueprint Matematika v1.9 as approval of v2.0.

## 7. Independence and decision boundary

The reviewer provides an independent verdict only for `master-blueprint-mat.md` v2.0 at the exact reviewed commit. The reviewer does not grant Owner approval. Owner approval remains a separate explicit decision after findings and acceptance criteria are reconciled. Production authorization, asset/HTML/H5P QA, runtime acceptance and empirical validation remain separate gates.

## 8. Reviewer response template

- Reviewer type/name or model:
- Date:
- Main HEAD SHA:
- Master v2.0 blob SHA:
- Other inspected blob SHAs:
- Verdict:
- Blindness status:
- Findings:
- 10-dimension scorecard:
- Adversarial test results:
- Primary sources accessed / not accessed:
- Limitations:
- Conditions for re-review:
