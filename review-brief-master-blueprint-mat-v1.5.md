# REVIEW BRIEF — MASTER BLUEPRINT MATEMATIKA v1.5

- **Status:** READY FOR FRESH-ROOM RE-REVIEW; author reconciliation is applied; independent re-review has not yet occurred.
- **Repository:** koenbroto25/materi-les-cadas
- **Branch:** main only
- **Primary object:** master-blueprint-mat.md v1.5
- **Related standards:** ai-audit-reference-mat.md v1.8, master-blueprint.md v2.5, ai-audit-reference.md v1.2, acuan-tka-mat.md v1.2, project-rules.md.
- **Review mode:** fresh-room review of the current baseline. Do not treat author reconciliation notes as evidence of closure.
- **Purpose:** independently determine whether the revised Mathematics master blueprint is mathematically/pedagogically sound, coherent across related standards, source-aligned within verified evidence, and ready for owner approval.

## 1. Exact baseline

Fetch current HEAD of `main` before review. The baseline at preparation is:

- HEAD: `b97728c2dabb8cdde8aad906b5dc7d97c15877b9`
- `master-blueprint-mat.md` v1.5: `fd17f71ec3880a81595c3ed5e0c048fe292b67ca`
- `ai-audit-reference-mat.md` v1.8: `258a200209f8779037bbd187928a4f43bd1dbdf6`
- `master-blueprint.md` v2.5: `accb2748f921de5816d7d18728c1dd826c9185a4`
- `ai-audit-reference.md` v1.2: `ee4308a9cf538f5e63006f2ee0224b0d6a8482bf`
- `acuan-tka-mat.md` v1.2: `9aa00b762259d08b1d5f186d1e35af5b3d7949a6`
- `project-rules.md`: `de584990171068fef1c1fc48d10cef0bd366cb0b`

If any blob SHA differs when review begins, report the current SHA and review the current main version, not a stale copy.

## 2. Required review packet

Read each current-main document in full:

1. `project-rules.md` — governance, repository boundaries, review/approval gates.
2. `master-blueprint.md` — universal learning-design standard.
3. `ai-audit-reference.md` — universal audit standard.
4. `master-blueprint-mat.md` — primary object under review.
5. `ai-audit-reference-mat.md` — domain-specific audit criteria.
6. `acuan-tka-mat.md` — TKA Mathematics scope, profile, timing and source protocol.
7. Relevant official curriculum/TKA primary sources required to verify claims.

Do not infer source verification from internal citations. Open primary sources where a claim requires it. List sources not accessed and mark affected claims NOT VERIFIED.

## 3. Fresh-room requirements

- Do not use the previous review report, issue comments, or author explanations as evidence that a finding is closed.
- Do not assume author changes are correct because they are described in a changelog.
- Independently test the revised rules and cross-document consistency.
- SD-01 v2.2 is not a proxy for the master standard. If used as a limited example, disclose it and do not treat its approval as approval of the master.
- Record whether answer/key checks are BLIND, NON-BLIND, or PARTIAL-BLIND.
- Distinguish fresh-room LLM review from human expert review, owner approval, runtime testing, and empirical validation.

## 4. Required review dimensions

1. Governance and scope: consistency across project rules and all master/audit documents.
2. Mathematical pedagogy: prerequisite validity, S00, readiness gate, Three-Step, basic mastery validation, quick strategies, and transfer.
3. Question modelling: use of TKA Question Detective only when contextual modelling is needed.
4. Assessment design: item validity, Skill ID evidence, scoring/rubrics, MCMA exact-set, PGK category scoring, auto-gradability and normalization.
5. Novelty and evidence independence: worked examples, checkpoints, readiness gate, post-Three-Step validation, final, retest and transfer.
6. Key verification: independent second-checker or reproducible computational verification, with non-deterministic cases handled by a competent human.
7. Visual standards: mathematical accuracy, accessibility specifications, and separation between specified, produced and QA-passed assets.
8. TKA alignment and timing: primary-source verification, year-specific profile, difficulty vs cognitive level, timing modes and calibration status.
9. Repository/LMS boundary: content evidence requirements must not prescribe runtime implementation, APIs, storage, event transport, permissions or state machine.
10. Definition of Done and cross-document consistency: no contradictions, missing dependencies or ungrounded universal rules.

## 5. Explicit re-test of prior findings

Independently test each prior finding against current artifacts:

- **F-01:** canonical sequence remains Pahami → Matangkan Prasyarat → Lulus Gerbang PASS → Terapkan Tiga Langkah Dasar → Kuasai Strategi Cepat → Transfer ke Soal Baru. Confirm readiness PASS and post-Three-Step basic-mastery validation are distinct and consistently named.
- **F-02:** readiness statuses are mutually exclusive and deterministic; one confirmed critical gap vs two or more; insufficient/conflicting evidence maps to NEEDS_REVIEW; supporting prerequisites do not block; each SP triggers re-evaluation before another SP.
- **F-03:** self-study process evidence is deterministically auto-gradable or explicitly outside the self-study gate; no free-response-only gate.
- **F-04:** key/solution verification is separate from the author and records method/version/date/result; no blanket expert-review requirement is silently reintroduced.
- **F-05:** PGK category scoring is explicit per item and not misrepresented as official TKA scoring without primary evidence.
- **F-06:** Question Detective evidence is not double-scored in SIAPKAN; each evidence dimension has one primary rubric location.
- **F-07:** pedagogical content requirements are separated from LMS runtime implementation.
- **F-08:** evidence floor, item-parallel definition, observable progress and transfer novelty are operational and not over-prescriptive.
- **F-09:** answer normalization covers relevant mathematical forms beyond fractions and remains item-specific.
- **F-10:** timing fields and calibration vocabulary are consistent across the Math Master Blueprint, Math Audit Reference and TKA schema; no universal timing field is forced on untimed items.
- **F-11:** fresh-room review, owner approval and internal AI audit have one consistent order and version-specific status across documents.
- **F-12:** SD-01-specific criteria are clearly historical/non-normative and do not constrain other chapters; section numbering is consistent.
- **F-13:** 30-item TKA 2026 count and derived 2.5-minute average remain NOT VERIFIED unless a primary source is found.

For each F finding, report ACCEPTED / PARTIALLY ACCEPTED / NOT ACCEPTED with evidence and exact location. Do not treat the author's changelog as closure evidence.

## 6. Adversarial tests

At minimum test:

1. High aggregate score with one confirmed critical prerequisite gap.
2. One confirmed critical gap vs two confirmed critical gaps.
3. Insufficient evidence with no confirmed gap.
4. Two gaps where SP1 closes the first and SP2 should only open if the second remains.
5. Correct final answer reached through invalid process where process is a construct.
6. MCMA with one correct option omitted and one incorrect option added.
7. PGK category with mixed per-statement responses and an explicit scoring rule.
8. Self-study item requiring ungradable free-response as the only gate evidence.
9. Equivalent answer not in requested canonical form.
10. Retest reusing the same item or only changing a number.
11. Visual specification incorrectly treated as a produced/QA-passed asset.
12. Timing target claimed calibrated without evidence.
13. Content blueprint prescribing runtime LMS behavior.
14. Key authored and verified by the same person without an independent check.

For each test state stimulus, expected outcome, actual rule behavior, evidence location and severity.

## 7. Required report format

Provide:

- exact repository/branch/commit/blob baseline;
- documents and sources inspected/not inspected;
- verdict: PASS / PASS WITH CONDITIONS / CHANGES REQUIRED / NOT AUDITABLE;
- findings with IDs, severity, exact location, evidence, impact and acceptance criteria;
- result for all 10 review dimensions;
- disposition of F-01 through F-13;
- adversarial test results;
- blind/non-blind status;
- source verification table with dates, URLs and sections;
- residual risks and downstream checks not performed.

Do not claim runtime, accessibility, pilot, calibration, or effectiveness results unless actually tested. Do not claim owner approval.

## 8. Decision boundary

The reviewer gives an independent verdict only for the exact baseline reviewed. The reviewer does not grant owner approval. Owner approval remains a separate explicit decision after findings and acceptance criteria are reconciled. Production authorization, asset/HTML/H5P QA, runtime acceptance and empirical validation remain separate gates.

A PASS requires no unresolved BLOCKER, CRITICAL or MAJOR finding. PASS WITH CONDITIONS must list only bounded conditions that do not invalidate the standard. CHANGES REQUIRED means substantive corrections remain. NOT AUDITABLE means evidence is insufficient.

Do not give PASS to please the project owner. Do not withhold PASS for optional preferences or unsupported recommendations.
