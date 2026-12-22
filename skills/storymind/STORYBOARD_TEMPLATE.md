# STORYMIND — CINEMATIC STORYBOARD TEMPLATE

**Version: 1.4.0**

## 1. Project setup
| Field | Value |
|---|---|
| Project title | |
| Format / platform | |
| Duration | |
| Aspect ratio / resolution / FPS | |
| Visual style | |
| Art direction | |
| Character references | |
| Environment references | |
| Production tool | |
| Audio direction | |

## 2. Visual bible
Define palette, line/shape language, texture, lighting, environment, perspective, depth, character proportions, clothing, materials, and motion language. Preserve identity and continuity across shots.

## 3. Reusable world and character bible
| Component | Canonical ID / version | Variants / preset target | Fit / compatibility | Approval / status |
|---|---|---|---|---|
| Base 3D character / rig | | One stable body template | | |
| Hair catalog | | 20 variants | | |
| Tops / clothing | | 20 variants | | |
| Trousers / bottoms | | 20 variants | | |
| Footwear (shoes / sandals) | | 20 variants | | |
| Village environment | | One canonical village | | |
| Lighting presets | | Morning / noon / afternoon / night | | |

Do not mark a target catalog as complete until all assets exist and have passed fit/intersection checks.

## 4. Asset and continuity register
| Asset / character | Fixed appearance | Position / geography | Movement rules | Reference | Continuity risks |
|---|---|---|---|---|---|

## 5. Story sequence
| Sequence | Time | Beat | Purpose | Audience emotion | Key visual |
|---|---|---|---|---|---|

## 6. Master shot list
| Shot | In–out | Duration | Scene | Subject / action | Shot size | Angle | Camera movement | Direction / speed | Composition | Focus | Lighting | Animation / VFX | Transition | VO / dialogue | SFX / music | Subtitle |
|---|---|---:|---|---|---|---|---|---|---|---|---|---|---|---|---|---|

Every shot must state a specific movement or `LOCKED-OFF`. If a field is not applicable, mark N/A rather than silently omitting a critical instruction.

## 7. Detailed shot specification
Repeat for shots requiring precise execution.

### SHOT [ID]
- Timestamp / duration:
- Narrative purpose:
- Environment / geography:
- Subject and action:
- Shot size:
- Camera height / angle:
- Starting position:
- Movement type:
- Direction / path:
- Speed / duration:
- Subject tracking:
- Focus behavior:
- Ending position:
- Composition / negative space:
- Lighting:
- Animation / secondary motion:
- VFX:
- Transition:
- Audio / SFX:
- Dialogue / VO:
- Subtitle:
- Continuity notes:

## 8. Camera movement reference
- Dolly: camera physically moves toward/away from subject.
- Zoom: focal length changes; camera position stays fixed.
- Pan / tilt: camera rotates horizontally / vertically.
- Tracking / truck: camera translates with or alongside subject.
- Orbit / arc: camera travels around subject.
- Crane / jib: camera moves vertically and/or through an elevated arc.
- Rack focus: focus shifts between depth planes.
- Parallax: visual planes move at different relative speeds to imply depth.
- Multi-plane: separated layers move independently in a designed depth space.
- LOCKED-OFF: camera remains fixed.

## 9. Camera movement timeline
| Shot time | Camera state / position | Movement phase | Subject relation | Focus state |
|---|---|---|---|---|
| Start | | | | |
| Midpoint | | | | |
| End | | | | |

## 10. Animation direction
For each animated action define:
- Starting pose / state.
- Anticipation.
- Main action.
- Timing and spacing.
- Contact / impact.
- Follow-through and overlap.
- Secondary motion.
- Hold / settle.
- Loop behavior if any.

For 2D parallax specify layer order, anchor points, depth relationship, and relative movement. For motion graphics specify graphic hierarchy, reveal order, easing intent, and readable hold duration.

## 11. Continuity audit
Check screen direction, axis, eyelines, geography, prop state, character design, lighting direction, shadow direction, focus, camera path, and match-cut alignment. Any deliberate break must be identified and motivated.

## 12. Edit and sound map
| Time | Picture edit | Transition | Ambience | SFX | Music | Dialogue / VO | Subtitle |
|---|---|---|---|---|---|---|---|

## 13. Production prompt handoff
For each shot, produce a self-contained prompt containing:
1. Subject and environment.
2. Exact visible action.
3. Visual style and continuity anchors.
4. Composition and shot size.
5. Camera movement and timing.
6. Lighting and atmosphere.
7. Animation / secondary motion.
8. Negative constraints (what must not change).
9. Audio only if the target tool supports it.

Do not assume a video-generation model can preserve identity, text, or complex motion perfectly. Identify where reference images, separate passes, compositing, or manual correction may be needed.

## 14. Export specification
Record requested aspect ratio, resolution, frame rate, codec/container, audio format, subtitle delivery, safe areas, and platform-specific constraints. Do not invent export capabilities of the selected tool.
