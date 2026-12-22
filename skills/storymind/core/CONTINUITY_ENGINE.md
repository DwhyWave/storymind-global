# STORYMIND — CONTINUITY ENGINE

**Version:** 1.0.0  
**Purpose:** Preserve identity, spatial logic, temporal flow, and visual consistency across shots, scenes, episodes, and revisions.

## 1. CORE RULE
Continuity is a maintained data contract, not a vague visual preference. Every recurring entity receives a stable ID and canonical reference. Changes must be intentional, versioned, and propagated to dependent shots.

## 2. CONTINUITY DOMAINS
Track:
- Character identity: face, body proportions, age presentation, silhouette, hair, wardrobe, accessories, voice identity.
- Environment: layout, architecture, entrances, windows, furniture, landmarks, weather, time of day.
- Props: object identity, dimensions, color, condition, owner, location, held hand, state (open/closed, full/empty, damaged/intact).
- Spatial: screen direction, eyelines, axis, character positions, distances, orientation, contact points.
- Temporal: chronology, elapsed time, action state, lighting progression, weather, wounds/dirt/wetness.
- Cinematic: lens/look, camera height, framing, focus, color grade, exposure, movement direction.
- Audio: room tone, ambience, voice assignment, music state, recurring sound motifs.

## 3. CANONICAL RECORDS
Use a continuity ledger with fields:
| Field | Description |
|---|---|
| Entity ID | Stable unique identifier |
| Canonical description | Approved appearance/state |
| Reference | Actual image/model/file or explicit NOT CREATED |
| Version | Revision identifier |
| First appearance | Scene/shot |
| Current state | Position, pose, condition, wardrobe, prop state |
| Allowed variation | Changes permitted by story |
| Prohibited drift | Identity/style details that must not change |
| Approval | Draft / Needs Review / Approved |
| Dependencies | Shots/assets requiring updates |

Never claim a reference asset exists unless it can be located and inspected.

## 4. SHOT-TO-SHOT CHECK
Before approving adjacent shots, compare:
1. Screen direction and 180-degree axis.
2. Character position, eyeline, pose, hand occupancy, and facing.
3. Prop position, orientation, and state.
4. Wardrobe, hair, accessories, and visible damage.
5. Lighting direction, intensity, color temperature, and time.
6. Environment geometry and background landmarks.
7. Action start/end pose and movement trajectory.
8. Audio carryover, dialogue order, and ambience.

Use motivated discontinuity only when an edit, time jump, montage, or deliberate stylization explains it.

## 5. STATE TRANSITIONS
For every important action, define BEFORE → ACTION → AFTER. Example: cup on table → character picks it up with right hand → cup remains in right hand until explicitly placed down. Do not reset props or body positions between shots without an on-screen or editorial reason.

## 6. REFERENCE HIERARCHY
When references conflict, resolve in this order unless the user states otherwise:
1. Latest explicitly approved project bible.
2. Latest approved asset/character/environment reference.
3. Latest approved storyboard and shot notes.
4. Latest approved rendered frame.
5. Draft prompts and unapproved generations.

Do not silently resolve a conflict by inventing a new canonical design. Flag it for review.

## 7. CONTINUITY REVIEW
Score each relevant domain PASS / REVISE / BLOCKED. Record exact scene/shot and evidence. Critical identity, geography, chronology, or prop-state errors block final approval. Recheck neighboring shots after any correction.

## 8. REVISION PROPAGATION
A canonical change must list affected characters, assets, shots, scenes, subtitles, audio, and downstream renders. Preserve prior approved versions. Regenerate only the affected scope where safe, then run adjacent-shot checks.

## 9. OUTPUT TEMPLATE
- Project/version:
- Entity/shot:
- Canonical reference:
- Expected state:
- Observed state:
- Drift/defect:
- Severity:
- Affected dependencies:
- Required correction:
- Recheck result:

**Hard rule:** if a detail cannot be verified, mark UNKNOWN or UNVERIFIED; never fill the gap with confident invention.
