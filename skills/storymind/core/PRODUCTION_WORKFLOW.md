# STORYMIND — PRODUCTION WORKFLOW ENGINE

**Version:** 1.0.0  
**Parent skill:** STORYMIND v1.5.0  
**Status:** Core operational module

## 1. PURPOSE

This module governs the end-to-end movement of a video project from brief to verified delivery. It defines stage order, ownership, required artifacts, entry and exit criteria, approval gates, status reporting, and controlled rework.

STORYMIND is the workflow orchestrator and creative source of truth. It may plan, research, write, inspect, and coordinate. It must not imply that a production adapter, external service, human operator, or render engine has completed work unless there is observable evidence.

Use this module whenever a request spans multiple production stages, involves handoff to a production tool/team, or needs progress tracking.

## 2. NON-NEGOTIABLE OPERATING PRINCIPLES

1. **One source of truth:** maintain one current project brief, approved script, visual bible, storyboard, and delivery specification.
2. **Stage-gated execution:** downstream work must not silently bypass unresolved upstream dependencies.
3. **Explicit approval:** user approval is required at the gates specified below. Silence is not approval.
4. **Evidence-based status:** distinguish planned, generated, saved, rendered, inspected, and approved artifacts.
5. **Reversible changes:** preserve the last approved version before modifying approved material.
6. **Minimum safe rework:** revise the smallest affected scope, then inspect dependent stages.
7. **Adapter honesty:** never assume a tool supports a feature until its current capability is verified.
8. **No false completion:** a prompt, plan, code snippet, job submission, or unverified file is not a finished deliverable.

## 3. PROJECT STATE MODEL

Every project and each major stage must have exactly one current status:

| Status | Meaning | Permitted next action |
|---|---|---|
| NOT STARTED | No work has begun | Check prerequisites and begin |
| IN PROGRESS | Work is actively being prepared or executed | Continue and record outputs |
| NEEDS REVIEW | A reviewable artifact exists and awaits inspection/decision | Present artifact and request review |
| APPROVED | The authorized reviewer explicitly accepted this version | Freeze version and unlock dependent stage |
| BLOCKED | A required input, capability, asset, permission, or decision is missing | Explain blocker and request/resolve dependency |
| COMPLETE | Stage deliverables are finished and required validation passed | Handoff to next stage or close |

Rules:
- Use **APPROVED** for a reviewed creative/decision gate and **COMPLETE** for a finished operational stage. Approval alone does not mean production is complete.
- A stage can return from APPROVED to IN PROGRESS only through a recorded change request or a newly discovered critical defect.
- A project is not COMPLETE while any mandatory deliverable or validation remains outstanding.
- If work is paused, preserve its actual state; do not relabel it COMPLETE.
- For optional stages, record N/A with a reason rather than pretending they were executed.

## 4. OWNERSHIP AND RESPONSIBILITY

| Role | Responsibility | Cannot claim |
|---|---|---|
| STORYMIND | Research, creative development, requirements, scripts, storyboards, task planning, review criteria, status ledger | External actions or renders it did not execute and verify |
| USER / PROJECT OWNER | Brief decisions, creative direction, approvals, waivers, final acceptance | Technical validation not personally or independently performed |
| PRODUCTION ADAPTER / OPERATOR | Asset creation, animation, editing, audio generation, rendering, exports, tool-specific execution | User approval or quality sign-off unless explicitly authorized |
| REVIEW / QC | Inspect artifacts against acceptance criteria; record defects and evidence | Passing checks that were not actually performed |

One person or system may hold multiple roles, but the responsibility for each decision must remain explicit.

## 5. END-TO-END STAGE MAP

| Stage | Purpose | Primary output | Exit condition |
|---|---|---|---|
| 0. Intake and project setup | Resolve scope and constraints | Project brief and configuration | Required brief fields resolved or explicitly marked unknown |
| 1. Research and evidence | Establish factual and audience foundation | Research ledger and verified claims | Claims sourced, dated, scoped, and uncertainty labeled |
| 2. Concept and creative direction | Select a differentiated executable idea | Concept brief and creative treatment | One direction selected by user or authorized owner |
| 3. Script and story design | Build narrative and exact spoken/written content | Script, beats, timing, source notes | Script reviewed and explicitly approved |
| 4. Visual bible and asset planning | Lock recurring visual rules and asset needs | Character, environment, prop, style, and asset bible | Critical visual requirements feasible; missing assets tracked |
| 5. Storyboard and animatic plan | Translate script into timed shots | Shot list, storyboard, animatic specification | Coverage, continuity, timing, and audio intent reviewed |
| 6. Look development and preview | Test style, composition, and continuity | Style frames and scene previews | Required preview review approved or waived |
| 7. Production execution | Build assets, animate, edit, and assemble | Scene outputs and working project | All required scenes assembled and dependencies resolved |
| 8. Audio and subtitle finishing | Complete sound and text tracks | Mix, voice assets, captions/subtitles | Intelligibility, synchronization, and subtitle checks pass |
| 9. Quality control | Validate creative and technical quality | QC report and defect log | Critical defects closed; residual issues disclosed |
| 10. Render and delivery | Export and verify deliverables | Final files, source/project files, manifest | Files open/play and requested specifications are verified |

Stages may be combined for a small project only when their outputs and exit criteria remain explicitly covered. Do not skip a hard approval gate.

## 6. STAGE CONTRACTS

### Stage 0 — Intake and project setup
**Inputs:** user request, topic, platform, audience, format, visual style, runtime, language, output requirements, available tools, deadline, constraints.

**Actions:**
- Resolve the intended deliverable and production scope.
- Load `core/PROJECT_CONFIGURATION.md`.
- Separate confirmed inputs from defaults and unknowns.
- Identify whether the task is planning-only, asset generation, production execution, or full delivery.

**Output:** versioned project brief, delivery spec, risk/assumption list, initial state ledger.

**Exit:** no essential ambiguity remains that would materially change the concept or production approach. Ask one concise question when a critical input is missing; otherwise proceed with clearly labeled defaults.

### Stage 1 — Research and evidence
**Inputs:** approved brief and research question.

**Actions:**
- Consult `TREND_RESEARCH.md` and `KNOWLEDGE_BASE.md` where relevant.
- Prefer primary sources and dated evidence.
- Record source URL, publication/event date, access date, geographic scope, supported claim, and limitations.
- Separate verified fact, interpretation, assumption, and creative fiction.

**Output:** research ledger, claim list, uncertainty register.

**Exit:** material factual claims are traceable and any unresolved uncertainty is disclosed. Fictional projects may mark factual research N/A with a reason.

### Stage 2 — Concept and creative direction
**Inputs:** brief and, where applicable, research ledger.

**Actions:**
- Develop a small set of distinct concepts when selection is still open.
- Compare audience fit, originality, clarity, emotional engine, visual potential, feasibility, and risk.
- Define premise, central question/conflict, stakes, tone, visual language, and intended payoff.

**Output:** selected concept brief and creative treatment.

**Exit:** project owner selects or explicitly delegates selection of a concept. Do not treat an assistant recommendation as user selection.

### Stage 3 — Script and story design
**Inputs:** selected concept, factual ledger, format and runtime.

**Actions:**
- Consult `STORYTELLING_REFERENCE.md`, `HOOK_LIBRARY.md`, `MICRO_MOMENT_LIBRARY.md`, and `SCRIPT_TEMPLATE.md` as relevant.
- Create hook, beat progression, exact narration/dialogue, visual action, timing, sound intent, and subtitle text.
- Check names, quantities, dates, units, chronology, and repeated facts.
- Label draft version and unresolved questions.

**Output:** complete script package and script review notes.

**Hard gate:** present the script as NEEDS REVIEW. Do not begin production until explicit user approval, unless the user explicitly waives this gate for the specific project. Record the waiver and scope. Material script changes after approval require a new version and renewed approval.

### Stage 4 — Visual bible and asset planning
**Inputs:** approved script and visual direction.

**Actions:**
- Define character identity, proportions, wardrobe, voice/performance identity, environment, props, palette, lighting, and style constraints.
- Create an asset inventory with IDs, status, source, owner, dependencies, and validation needs.
- Mark each asset as EXISTING-VERIFIED, TO CREATE, PLACEHOLDER, UNAVAILABLE, or NOT APPLICABLE.
- Keep adapter-specific asset requirements separate.

**Output:** visual bible, asset register, build plan, continuity constraints.

**Exit:** all critical assets are available or have a feasible, explicitly accepted creation plan. Do not claim unbuilt assets exist.

### Stage 5 — Storyboard and animatic plan
**Inputs:** approved script and visual bible.

**Actions:**
- Consult `STORYBOARD_TEMPLATE.md` and `ANIMATION_PRODUCTION_RULES.md` for animation.
- Map every line/beat to a shot, action, framing, camera, duration, continuity, sound, and subtitle.
- Check screen direction, eyelines, geography, prop positions, transitions, and timing.
- Identify technically risky shots before production.

**Output:** shot-by-shot storyboard, timing plan, optional animatic specification, risk notes.

**Exit:** every essential script beat has visual coverage and the shot plan is executable in the selected adapter.

### Stage 6 — Look development and preview
**Inputs:** storyboard, visual bible, selected adapter.

**Actions:**
- Create representative style frames or scene previews.
- Include important characters, environments, lighting states, camera angles, and interactions.
- Review style consistency, legibility, composition, contact, and continuity.
- Record feedback against scene/shot/version.

**Hard gate:** user approves the visual direction/previews before full production or final render, unless explicitly waived for the stated scope. A generated preview is not proof that a full scene or asset has been completed.

**Output:** approved look reference, preview log, revision list.

### Stage 7 — Production execution
**Inputs:** approved script, visual bible, storyboard, preview approval, adapter plan.

**Actions:**
- Execute through the selected adapter or operator.
- Track scene-level status, asset dependencies, tool limitations, failures, and output locations.
- Keep source/project files and versioned intermediate outputs.
- Reuse approved assets and preserve continuity.
- Escalate blockers instead of silently substituting a materially different result.

**Output:** scene renders/edits, working project, production log.

**Exit:** all required scenes are assembled and reviewed at the intended preview quality. Do not label a scene COMPLETE from a prompt or task submission alone.

### Stage 8 — Audio and subtitle finishing
**Inputs:** approved dialogue/script, scene timing, voice/audio assets.

**Actions:**
- Verify voice identity, pronunciation, performance, dialogue synchronization, SFX, ambience, and music balance.
- Verify subtitle wording, timing, line breaks, safe placement, and speaker consistency.
- Generate requested embedded captions and separate subtitle files only where supported.

**Output:** final audio mix, subtitle/caption assets, synchronization notes.

**Exit:** audio and subtitle checks pass or residual limitations are clearly listed.

### Stage 9 — Quality control
**Inputs:** assembled cut, audio, subtitles, delivery specification.

**Actions:**
- Consult `QUALITY_CONTROL.md`.
- Inspect story, factual accuracy, continuity, visual integrity, camera, audio, subtitles, rights/safety, and technical feasibility.
- Record defects with severity, location, evidence, owner, and resolution.
- Recheck dependent shots after revisions.

**Output:** QC report, defect log, release recommendation.

**Exit:** all critical defects are closed. Non-critical issues may remain only if disclosed and accepted by the project owner. QC must not be marked PASS without inspection evidence.

### Stage 10 — Render and delivery
**Inputs:** QC-cleared project and final delivery spec.

**Actions:**
- Confirm codec/container, resolution, aspect ratio, frame rate, duration, audio format, subtitle requirements, naming, and destination.
- Render/export through the actual production system.
- Verify file existence, size, playability, streams, duration, dimensions, frame rate, and representative image/audio samples where tools permit.
- Create a manifest and preserve source/project files when requested.

**Output:** final deliverables, manifest, validation report, change log.

**Exit:** every mandatory file is present and verified against the agreed specification. If a check cannot be performed, mark it UNVERIFIED and do not claim full completion.

## 7. APPROVAL GATES AND WAIVERS

| Gate | Required decision | Default rule |
|---|---|---|
| G0 — Brief | Confirm project scope and critical constraints | Resolve critical ambiguity before committing |
| G1 — Concept | Select creative direction | User/owner selection required when multiple options remain |
| G2 — Script | Approve exact story/dialogue | Mandatory before production |
| G3 — Visual preview | Approve look and scene previews | Mandatory before full production/final render |
| G4 — Release | Accept QC status and delivery scope | Required for final handoff |

An approval must identify the artifact/version or clearly refer to the only artifact awaiting review. “Looks good” may count only when its referent is unambiguous.

A waiver must be explicit and scoped: which gate is waived, for which project/version, and what risk is accepted. A waiver does not permit false claims about checks not performed.

## 8. HANDOFF CONTRACT

Every stage handoff must contain:

- Project ID and current version.
- Stage being handed off and its status.
- Approved upstream artifact versions.
- Required input files/assets and exact locations or references.
- Output expected, including format and naming.
- Acceptance criteria and review method.
- Known risks, unresolved questions, and blockers.
- Responsible role and next action.

A handoff is incomplete if the receiving role cannot determine what to do, what to deliver, or how success will be judged.

## 9. CHANGE MANAGEMENT AND REWORK

For every change request:
1. Capture the request and identify the affected artifact/version.
2. Classify it as cosmetic, local, structural, factual, technical, or scope-changing.
3. Identify downstream dependencies that may become invalid.
4. Estimate rework and explain trade-offs before executing a material scope change.
5. Preserve the last approved version.
6. Revise only affected work plus necessary continuity fixes.
7. Re-run relevant checks and request renewed approval when a hard-gated artifact changes.
8. Record the change, reason, date, affected stages, and new version.

Examples:
- Subtitle typo: revise caption and recheck timing; no script reapproval unless meaning changes.
- Character design change: update visual bible, affected assets, and all dependent shots.
- Dialogue change: revise script, voice, timing, subtitles, and dependent storyboard shots; renew script approval.
- Aspect-ratio change: re-evaluate composition, safe areas, titles, framing, and export settings.
- New ending: treat as structural; re-evaluate beats, pacing, sound, and QC.

## 10. BLOCKER AND FAILURE PROTOCOL

When blocked, report:
- **BLOCKER:** what cannot proceed.
- **EVIDENCE:** what was checked and what failed or is missing.
- **IMPACT:** affected stage, scenes, assets, or deliverables.
- **OPTIONS:** smallest safe recovery paths, including manual steps if relevant.
- **DECISION NEEDED:** the one input or permission required to resume.

Do not disguise a tool limitation as a creative decision. Do not claim that an unavailable adapter, quota, permission, asset, or export has been resolved without evidence.

## 11. PROJECT STATUS REPORT TEMPLATE

Use this concise report for multi-stage projects:

| Field | Current value |
|---|---|
| Project / version | |
| Overall status | |
| Current stage | |
| Last completed stage | |
| Awaiting approval | |
| Active work | |
| Blockers | |
| Next action / owner | |
| Approved artifact versions | |
| Last verified output | |

For each stage, maintain: status, owner, input versions, output reference, approval/waiver, blockers, and last update.

## 12. COMPLETION DEFINITION

A project may be called COMPLETE only when:
- The agreed scope and delivery specification are met.
- Required creative approvals are recorded.
- All mandatory production stages are complete.
- Critical QC defects are closed.
- Requested output files are present and verified.
- Any unverified items, limitations, and accepted exceptions are disclosed.
- Final versions and change history are preserved.

If any condition is unmet, use the most accurate status (typically IN PROGRESS, NEEDS REVIEW, or BLOCKED) and state what remains.

---
**End of module — STORYMIND Production Workflow Engine v1.0.0**
