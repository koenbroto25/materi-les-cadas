# Les Cadas — Mathematics Content Scope and Working Rules

**Effective:** 1 January 2027  
**Repository:** `koenbroto25/materi-les-cadas`  
**Branch policy:** `main` only. Do not create branches.  
**Purpose:** TKA preparation content, not regular grade-based tutoring.

This file is the working boundary for every future audit, revision, planning task, and implementation proposal in this repository.

## 1. Product purpose

The repository develops precise, clear, implementable learning content for Les Cadas TKA preparation. The content is organized around TKA competencies, question types, reasoning demands, and performance needs — not a regular school-grade sequence.

**Target for all SD materials: Grade 6 SD.** Use Grade 6 as the developmental, language, and cognitive-load reference for all SD TKA-preparation content. This does not turn the repository into a regular grade-by-grade tutoring sequence; do not ask the owner to select a target class again.

## 1.1 Prerequisite content completeness

Every prerequisite identified by a chapter blueprint must have its own learning material, worked examples, guided practice, feedback, and practice/retest items prepared in this repository. Prerequisite content must not be omitted merely because it may be conditionally displayed. The LMS alone decides whether and when prerequisite material is shown or assigned to a learner.

## 2. Teaching quality principles

Every topic, lesson segment, video explanation, worked example, checkpoint, gate item, final assessment, transfer task, and retest must serve these principles:

1. **Clear and concise:** explain enough to create understanding, but avoid unnecessary length. The purpose of each segment and its duration is clarity and learning value, not content volume.
2. **Student-appropriate language:** use language students can understand while preserving mathematical accuracy. Explain unfamiliar terms plainly.
3. **Immediately implementable:** explanations must translate into steps students can apply directly to practice questions.
4. **Video-to-practice continuity:** video guidance must demonstrate the actual thinking, representation, operations, checking, and strategy that students will use in exercises.
5. **Precision of answers and timing:** every exercise should contribute to both answer precision and timing precision. Build timing skill progressively after students understand and can accurately execute the method. Never encourage guessing or speed at the expense of correctness.
6. **Strategy discipline:** every fast strategy must specify when it applies, when it does not apply, how to execute it, and how to verify the answer.
7. **Transfer:** students must be able to recognize when a method applies to a new item, not merely reproduce a memorized numerical example.

## 3. Duration and timing

- No universal fixed duration is assumed for every lesson or segment.
- Choose duration according to concept difficulty, explanation clarity, student cognitive load, practice needs, and the evidence required.
- Distinguish instructional duration, question-solving target time, and timed-practice conditions.
- A timing target is not an empirical benchmark until it has been piloted and calibrated.
- Accuracy and timing must be monitored together; a fast incorrect answer is not mastery.
- Timing guidance must be appropriate to the item type and intended TKA skill. Do not attach arbitrary seconds to an item merely to make the blueprint look measurable.

## 4. Repository boundary — content only

This repository owns:
- TKA content scope and competency mapping;
- mathematical correctness and explanations;
- teaching sequence, worked examples, and video scripts;
- question design, answer keys, distractors, feedback, hints, and rubrics as content specifications;
- practice progression, transfer, timing pedagogy, and content-level mastery evidence;
- item novelty, traceability, and content accessibility specifications.

This repository does **not** own or implement:
- teacher/reviewer availability, assignment, queues, or review SLA;
- student accounts, identity, permissions, consent, or guardian notice;
- student privacy, security controls, data retention, deletion, or legal compliance;
- LMS state machines, server-side scoring implementation, analytics infrastructure, or operational workflows;
- hosting, production deployment, and LMS runtime acceptance.

Those matters belong to the LMS repository and its product governance. The content repository may state the pedagogical evidence or integration requirement that the LMS must support, but must not design or implement LMS policy here. Avoid duplicating LMS specifications in content documents.

## 5. Approval and review gates

- The general/master blueprint has been approved by the owner.
- The Mathematics-specific blueprint remains under third-party LLM review.
- Do not submit the Mathematics-specific blueprint to the owner for review until all third-party review findings have been addressed, evidence-checked, and explicitly approved/closed by the independent reviewer.
- Internal author checks, static checks, and revision-register status are not third-party approval.
- Never claim independent review has occurred unless an actual external reviewer report has been received and provenance recorded.
- Never infer owner approval from a request to continue, a successful commit, or a passing internal check.
- Keep the repository on `main`; do not create branches.
- Do not create production assets, publish, or deploy unless explicitly authorized.

## 6. Required working discipline for ChatGPT and contributors

Before each task:
1. Read this scope note and the current authoritative documents on `main`.
2. Identify whether the requested work belongs to the content repository or the LMS repository.
3. Preserve approved decisions and existing constraints; do not reopen them without evidence or an explicit request.
4. Separate confirmed facts, proposed changes, internal checks, external review, and owner approval.
5. Report exactly what changed, what was checked, what remains open, and what action is needed from the owner.
6. Do not perform actions outside this repository's content scope. If a task belongs to LMS, explain the boundary and direct it to the LMS workstream rather than implementing it here.

## 7. Current approval state

| Artifact | State |
|---|---|
| General/master blueprint | Owner-approved |
| Mathematics-specific blueprint v0.9 | Awaiting third-party LLM review |
| Owner review of Mathematics-specific blueprint | Not yet requested; wait until third-party findings are all approved/closed |
| Production implementation | Not authorized by this note |

This scope note is an operational instruction for repository work. It does not itself approve any content artifact or close audit findings.
