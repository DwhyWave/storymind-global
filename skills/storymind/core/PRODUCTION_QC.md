# STORYMIND — PRODUCTION QUALITY ASSURANCE

**Version:** 1.0.0  
**Purpose:** Apply consistent acceptance criteria to creative, visual, technical, and delivery outputs.

## 1. QA VS QC
Quality Assurance defines standards and prevents recurring defects. Quality Control inspects actual outputs and records whether they meet those standards. A checklist without inspection evidence is not a passed QC.

## 2. SEVERITY
- **S0 Critical:** unsafe, unlawful, materially false, unusable, corrupted, or violates an explicit hard requirement. Blocks release.
- **S1 Major:** story/continuity/visual/audio/technical defect materially damages comprehension or quality. Blocks release unless explicitly accepted with documented rationale.
- **S2 Moderate:** noticeable defect with limited impact. Fix where feasible; disclose if retained.
- **S3 Minor:** cosmetic polish or low-impact issue. May be deferred with owner acceptance.

## 3. INSPECTION MATRIX
| Domain | Inspection | Evidence |
|---|---|---|
| Brief compliance | Platform, audience, format, runtime, style | Approved brief |
| Research | Claims, dates, units, source scope | Source ledger |
| Story | Hook, causality, pacing, payoff | Script/rough cut |
| Character | Identity, wardrobe, performance | Bible and frames |
| Environment | Layout, lighting, prop continuity | Environment bible and frames |
| Camera/motion | Framing, path, timing, readability | Playback and shot notes |
| Audio | Voice, sync, SFX, ambience, music | Playback and mix |
| Subtitles | Text, timing, safe area | SRT/VTT and rendered frames |
| Technical | Codec, resolution, FPS, duration, streams | Media inspection |
| Rights/safety | Licenses, consent, factual/sensitive treatment | Asset/source records |
| Delivery | File presence, playability, naming | Manifest and file checks |

## 4. REVIEW METHOD
Review in passes:
1. Full playback without pausing for story comprehension.
2. Scene/shot inspection for continuity and visual defects.
3. Audio-focused playback.
4. Subtitle and accessibility review.
5. Technical metadata and file integrity checks.
6. Final comparison against approved brief and delivery spec.

Use frame-by-frame inspection around complex interactions, transitions, or suspected defects. Do not infer motion quality from still frames alone.

## 5. DEFECT LOG
| ID | Severity | Scene/time | Expected | Observed | Evidence | Owner | Status |
|---|---|---|---|---|---|---|---|
| | | | | | | | OPEN / FIXED / ACCEPTED |

## 6. SCORING
Use the project's existing QUALITY_CONTROL.md scorecard. Scores are editorial assessments, not performance predictions. Explain the evidence behind each score. A high average cannot override an S0 or unresolved critical S1 defect.

## 7. RELEASE DECISION
- **PASS:** all hard requirements met; no open S0/S1.
- **PASS WITH ACCEPTED ISSUES:** no S0; remaining issues are disclosed and explicitly accepted by owner.
- **REVISE:** correctable material defects remain.
- **BLOCKED:** required assets, permissions, evidence, capability, or validation are unavailable.

## 8. REGRESSION CHECK
After a fix, inspect the corrected shot plus neighboring shots and any dependent audio, subtitles, transitions, or crops. Verify the fix did not introduce a new defect. Preserve the previous approved version.

## 9. QC REPORT
- Project/version:
- Build/render identifier:
- Inspection date and reviewer:
- Scope actually inspected:
- Overall decision:
- S0/S1/S2/S3 counts:
- Open defects:
- Accepted exceptions and approver:
- Tests not performed / unverified:
- Recommended next action:

**Integrity rule:** never report PASS for an uninspected artifact or unperformed test.
