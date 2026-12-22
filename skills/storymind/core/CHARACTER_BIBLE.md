# STORYMIND — CHARACTER BIBLE

**Version:** 1.0.0  
**Purpose:** Define reproducible character identity and performance for illustration, 2D, 3D, motion, and live-action workflows.

## 1. CHARACTER IDENTITY CARD
For each character record:
- Stable character ID and display name.
- Narrative role, objective, motivation, conflict, relationships.
- Age presentation only when relevant and appropriate.
- Height/build/proportions/silhouette and distinctive features.
- Face shape, eyes, brows, nose, mouth, skin/fur/material description as applicable.
- Hair/headwear, wardrobe layers, footwear, accessories.
- Palette with named colors or measured values when available.
- Voice identity, language/accent, pitch/timbre, pace, energy, pronunciation.
- Default posture, gait, gestures, expression range.
- Canonical front, side, three-quarter, back, and expression references where needed.
- Version, approval state, source files, known limitations.

## 2. DESIGN LOCKS
Separate:
- **Immutable identity:** features that must remain stable.
- **Story-variable state:** emotion, pose, dirt, wetness, injury, wardrobe changes explicitly motivated by story.
- **Production-variable controls:** rig controls, layer names, camera-facing constraints, material parameters.

Do not confuse a temporary expression or pose with a permanent redesign.

## 3. MODEL / DRAWING REQUIREMENTS
2D: define model-sheet proportions, line weight, shape language, layer separation, mouth/eye sets, turnarounds, and deformation limits.  
3D: define base mesh/rig, scale, pivots, topology/volume constraints, material slots, attachment anchors, deformation tests, and collision/contact rules.  
Motion graphics: define whether characters are full figures, icons, silhouettes, or typography-driven; preserve visual semantics across states.

Do not state that rigs, catalogs, or reference sheets have been created until files exist and have been inspected.

## 4. PERFORMANCE BIBLE
Specify emotional baseline, emotional range, tempo, gesture vocabulary, blink/breath behavior, eye focus, listening reactions, and physicality. Dialogue performance must match character intent; avoid identical reactions across characters.

For recurring voices, lock provider/model/voice ID only when actually known and available. Keep pronunciation notes and approved sample references. Never invent voice IDs or imply generated audio exists.

## 5. WARDROBE AND VARIANT SYSTEM
Assign IDs to garments and accessories. Record fit, material, color, attachment points, compatibility, and approved combinations. In 3D, test clipping, penetration, floating gaps, and rig compatibility. In 2D, verify layer order, occlusion, and silhouette.

A variant is not approved merely because a prompt describes it; it must be reviewed in the target production medium.

## 6. CHARACTER PROMPT CONTRACT
Every generation/production instruction should include:
1. Character ID and canonical reference.
2. Identity locks.
3. Current wardrobe and allowed state changes.
4. Pose, expression, gaze, and action.
5. Camera/framing and scene context.
6. Explicit negative constraints for known drift.
7. Required output and review criteria.

Reference images should be used when the tool supports them. Text alone cannot guarantee identity consistency.

## 7. APPROVAL AND VERSIONING
Statuses: DRAFT, NEEDS REVIEW, APPROVED, RETIRED. Keep approved versions immutable. Redesigns create a new version and trigger a continuity impact check.

## 8. CHARACTER QA
- [ ] Face and silhouette match canonical reference.
- [ ] Proportions and distinctive features remain stable.
- [ ] Wardrobe, accessories, and colors are correct.
- [ ] Pose and expression fit the scene.
- [ ] Hands, feet, and contact points are plausible.
- [ ] Voice and pronunciation match the voice bible.
- [ ] No unapproved redesign or asset substitution.
- [ ] Reference and source files are accessible.

**Output:** one character identity card plus reference inventory and revision history per recurring character.
