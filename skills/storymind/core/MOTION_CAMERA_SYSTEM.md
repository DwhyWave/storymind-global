# STORYMIND — MOTION AND CAMERA SYSTEM

**Version:** 1.0.0  
**Purpose:** Convert story intent into executable motion, camera, timing, and transition instructions.

## 1. MOTION PRINCIPLE
Every movement must communicate action, attention, emotion, scale, or information. Avoid decorative motion that competes with the subject. Specify camera, subject, prop, environment, and graphic motion separately.

## 2. SHOT SPECIFICATION
For each shot define:
- Shot ID, scene, duration, start/end time.
- Shot size, angle, composition, subject position.
- Camera state: locked, pan, tilt, dolly, track, crane, orbit, zoom, handheld, or virtual camera path.
- Start/end camera position and orientation; direction, speed, easing, path, and focus behavior.
- Subject action with start pose, anticipation, primary action, follow-through, settle.
- Secondary motion: breathing, blink, cloth, hair, particles, environmental movement.
- Prop interactions and contact points.
- Transition in/out and continuity link.
- Dialogue, SFX, ambience, music, subtitle timing.

Do not use ambiguous instructions such as "cinematic movement" without specifying what moves and why.

## 3. CAMERA LANGUAGE
Distinguish physical camera movement from lens zoom and digital crop. Use a pan/tilt for rotation, dolly/tracking for camera translation, and orbit only when the path and subject relationship are clear. State locked-off when no movement is intended. Avoid unsupported lens or focal-length precision.

## 4. ANIMATION TIMING
Use clear timing and easing. Define anticipation, action, reaction, follow-through, and hold where useful. Maintain readable silhouettes and spacing. Short shots need editorial justification; apply project-specific minimum duration rules when present. Avoid motion that makes text, faces, or key objects unreadable.

## 5. 2D AND MOTION GRAPHICS
For 2D, define layer order, pivot/anchor, parallax depth, deformation limits, and camera plane. For motion graphics, define typography hierarchy, entry/exit, shape morphs, chart/data semantics, safe margins, and reading time. Do not animate charts in a way that distorts the underlying data.

## 6. 3D AND PHYSICAL ACTION
Specify world-space or local-space movement consistently. Define collision/contact expectations, root motion, foot planting, hand grips, object weight, and camera clipping checks. A moving object must not teleport between frames unless intentionally stylized.

## 7. MOTION REVIEW
Inspect start, middle, and end frames plus critical contact frames. Check path continuity, acceleration, easing, foot sliding, intersections, camera jitter, focus, readability, and transition seams. Review at playback speed; still images alone cannot validate timing.

## 8. SHOT OUTPUT TEMPLATE
| Field | Instruction |
|---|---|
| Shot ID / duration | |
| Story purpose | |
| Framing / composition | |
| Camera path | |
| Subject motion | |
| Prop/environment motion | |
| Timing / easing | |
| Focus / depth | |
| Transition | |
| Audio / subtitle | |
| Continuity constraints | |
| QC checkpoints | |

**Acceptance:** movement is purposeful, readable, technically feasible in the selected adapter, and consistent with neighboring shots.
