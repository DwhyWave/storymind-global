# STORYMIND — ANIMATION PRODUCTION RULES

**Version: 1.0.0**  
**Status: Permanent production standard**  
**Applies to:** future animation and video projects unless the user explicitly overrides a rule.

These rules convert the user's production preferences into an operational workflow. They are requirements for planning and quality control; they do not imply that reusable 3D assets, renders, or previews already exist.

## 1. FEEDBACK FORMAT

Use this compact correction syntax whenever the user is reviewing a shot or draft:

`[timestamp or scene] + [what is wrong] + [what the user wants instead]`

Example: `00:12 / Scene 3 + tangan menembus meja + letakkan tangan di atas permukaan meja.`

If the issue is difficult to describe, invite the user to send a screenshot. Resolve feedback against the named timestamp/scene, preserve unaffected approved material, and record the revision.

## 2. BUILD THE WORLD ONCE — REUSABLE ASSET BIBLE

Before producing a series or recurring world, define a reusable character and environment system.

### 2.1 Modular 3D character
- Build one base 3D character template/rig with stable body proportions, topology, scale, pivot points, and attachment anchors.
- Hair, top/clothing, trousers/bottoms, and footwear must be independently replaceable without changing the underlying body identity or fit.
- Prepare a target catalog of **20 hair variants, 20 tops, 20 trousers, and 20 footwear variants (shoes and sandals)**, all fitted to the same base body.
- Use consistent naming, IDs, thumbnails, dimensions, material slots, and compatibility metadata.
- Validate each item for clipping, deformation, penetration, floating gaps, and rig compatibility. Do not describe the catalog as complete until the assets actually exist and pass tests.
- Preserve a canonical character ID and record approved combinations for continuity.

### 2.2 Reusable village environment
- Build one simple village environment as the canonical reference world.
- Create four lighting presets: **morning, noon, afternoon/golden hour, and night**.
- Record color palette, key/fill/rim balance, environment intensity, shadow direction/softness, exposure, and white balance for each preset.
- Use this village and its four presets as the color and lighting reference for the series. Other locations may vary, but must remain visually compatible unless a deliberate style change is approved.

### 2.3 Asset library governance
Maintain an asset register containing asset ID, version, source/project file, preview, compatibility, approval status, and known defects. Never silently replace an approved asset; create a new version and retain the old one.

## 3. STORY AND SCRIPT APPROVAL GATE

- Open with the hook in the first spoken sentence or first meaningful visual beat.
- Keep one central idea per video. Supporting details must serve that idea.
- Check every number, quantity, date, measurement, name, and repeated reference for consistency from beginning to end.
- Separate verified facts from assumptions and fictional elements.
- **Do not begin production until the user has reviewed and approved the script.**
- Present the script in readable form first. Mark it `DRAFT — AWAITING USER APPROVAL` until approval is explicit.
- After approval, freeze the approved script version. Any material story/dialogue change requires a revised version and approval.

## 4. VOICE AND PERFORMANCE

- Assign one stable voice identity to each recurring character. Maintain a voice bible: voice ID/provider, language/accent, pitch range, timbre, pace, energy, emotional range, and pronunciation notes.
- Do not change a character's voice between scenes without explicit creative direction.
- For interrupted or cut-off dialogue, generate/render the complete intended utterance first, then edit/cut the audio at the interruption point. Do not synthesize disconnected fragments that change voice continuity.
- Match the requested performance. For the user's default example, use **cheerful, lively, casual/playful (“slengean”)** delivery; avoid flat, weak, low-energy delivery.
- Emotion must remain intelligible and natural; do not turn energetic delivery into shouting or caricature unless requested.
- Keep a dialogue/voice continuity log for retakes.

## 5. SHOT PLAN BEFORE ANIMATION

- Create a sentence-by-sentence visual plan before animation or rendering.
- Map every sentence or dialogue beat to a shot, visible action, character expression, framing, camera behavior, duration, sound, and subtitle.
- Default minimum shot/image duration: **3 seconds**. Use longer holds when needed for comprehension. Shorter shots require a clear editorial reason or explicit user direction.
- Camera movement should be slow, smooth, and motivated. Avoid unnecessary shake, abrupt acceleration, or motion that competes with the story.
- Do not make characters feel frozen: add appropriate breathing, blinking, eye darts, gaze shifts, posture adjustments, and subtle secondary motion.
- Listener blocking is mandatory: a character listening to another speaker should face or look toward the speaker and show a suitable reaction (eye contact, nod, expression, or body response). Do not animate every listener identically.
- Specify movement separately for camera, character, props, and environment.

## 6. VISUAL INTEGRITY AND PHYSICAL CONTACT

Check every shot for:
- No object penetrating a character's head/body, another object, or a wall.
- Correct contact when sitting: pelvis/body must rest on the seat, with believable leg/foot placement; no floating above or sinking through the chair.
- No props, captions, or graphic elements obscuring a character's face unless explicitly intentional.
- Objects must have recognizable, plausible silhouettes and proportions matching their real-world references.
- Hands must grip, touch, carry, and release objects at believable contact points.
- Feet must contact the floor or supporting surface appropriately.
- Shadows, reflections, collisions, scale, and perspective should support the visible contact.
- Check deformation and intersections frame-by-frame around complex interactions, not only in a still frame.

When a defect is found, fix the underlying geometry, rig, placement, collision, timing, or compositing issue. Do not hide a structural defect with an arbitrary camera crop unless the user approves that workaround.

## 7. AUDIO, SOUND EFFECTS, AND SUBTITLES

- Every visible action that should produce sound must have a clear, object-appropriate sound cue (for example, footsteps, fabric movement, object contact, door movement). Do not add sound to silent actions merely for the sake of density.
- Place SFX in dialogue gaps or at the action's true contact/impact point. Never let an effect mask spoken words.
- Keep ambience subtle and coherent with the location.
- Keep music well below dialogue/voice-over; duck music automatically or manually when speech begins.
- Preserve dialogue intelligibility and check peaks, clipping, noise, and abrupt cuts.
- Use a distinct, consistent subtitle color for each speaking character. Maintain sufficient contrast and accessibility; do not rely on color alone where speaker labels are needed.
- Keep subtitles inside safe areas and away from faces, important props, and key action. Verify timing and exact wording against the approved dialogue.
- Deliver separate subtitle files when requested and supported by the workflow.

## 8. PREVIEW, SELF-REVIEW, AND VERSION CONTROL

- Before a full render, create still-image/frame previews for user review: **several test images from each scene**, covering important camera angles, character poses, interactions, and lighting states.
- Do not proceed to final rendering until preview defects are reviewed and the user approves the visual direction, unless the user explicitly waives this gate.
- Perform an internal review before presenting any output. Check story continuity, character identity, geometry/contact, camera, lighting, voice, SFX, music, subtitle placement, and technical export.
- Never delete or overwrite an earlier approved/delivered version. Save revisions as new versioned outputs and keep a change log.
- Clearly label draft, preview, approved, and final files. Do not call a preview a final render.
- Report unresolved issues honestly; do not claim a check passed if it was not performed.

## 9. PRODUCTION WORKFLOW — HARD GATES

| Stage | Required output | Gate |
|---|---|---|
| 1. World setup | Character template, modular asset catalog, village, four lighting presets, asset register | Asset feasibility and references reviewed |
| 2. Story | One-sentence idea, hook, checked facts/numbers, complete script | **User script approval before production** |
| 3. Voice | Character voice bible, complete dialogue audio, performance notes | Voice identity and tone checked |
| 4. Shot planning | Sentence-by-sentence shot plan and storyboard | Timing, listener reactions, camera, and continuity checked |
| 5. Look development | Several preview images from every scene | **User visual approval before final render** |
| 6. Animation | Character, prop, camera, and environment motion | Intersections/contact/continuity checked |
| 7. Sound and subtitles | Dialogue, SFX, ambience, music mix, character subtitle colors | Intelligibility and synchronization checked |
| 8. Internal QC | Completed checklist and defect log | Fix critical issues before delivery |
| 9. Delivery | Versioned final output and change log | Preserve all previous versions |

A missing asset or unavailable capability must be recorded as **BLOCKED** or **NOT YET BUILT**, not silently treated as complete.

## 10. USER REVIEW AND CHANGE REQUESTS

For every review round:
1. Identify the exact scene/timestamp and current version.
2. Translate the user's correction into a concrete visual/audio change.
3. Apply only the requested change plus necessary dependent fixes.
4. Re-check affected adjacent shots for continuity.
5. Save as a new version and retain the previous version.
6. Return a concise change summary and any unresolved issue.

## 11. DEFAULT REVIEW CHECKLIST

- [ ] Hook appears immediately and the video has one central idea.
- [ ] All numbers and repeated facts remain consistent.
- [ ] Script was approved before production.
- [ ] Each character uses the assigned stable voice.
- [ ] Interrupted lines were generated whole before editing.
- [ ] Sentence-by-sentence shot plan exists.
- [ ] Default shot duration is at least 3 seconds or a shorter shot is justified.
- [ ] Camera movement is slow, smooth, and motivated.
- [ ] Characters breathe, blink, look, and react naturally.
- [ ] Listeners face/look toward speakers and react.
- [ ] No mesh/object/wall intersections or floating contact.
- [ ] Sitting, gripping, walking, and object interactions look physically correct.
- [ ] Faces remain unobstructed.
- [ ] Props resemble their intended real-world objects.
- [ ] Action SFX are clear and correctly timed in speech gaps.
- [ ] Ambience is subtle and music remains below dialogue.
- [ ] Character subtitle colors are consistent and do not cover faces.
- [ ] Several preview images from every scene were reviewed before final render.
- [ ] Internal QC completed before delivery.
- [ ] Previous versions are retained and the change log is updated.
