# PROJECT CONFIGURATION — STORYMIND

**Module:** Core / Project Setup  
**Compatible with:** STORYMIND v1.5.0+  
**Status:** Operational specification

## 1. PURPOSE

This module defines the minimum project context required before STORYMIND develops a production-ready video or animation package. It prevents missing requirements, hidden assumptions, incompatible tool instructions, and avoidable rework.

Project configuration is a living record. Update it when the user approves a change; preserve the previous approved values in the change log.

## 2. CONFIGURATION PRINCIPLES

1. Reuse details already stated by the user or confirmed in the current project.
2. Ask only for missing information that materially changes the work.
3. Ask one focused question at a time when possible.
4. Separate USER-CONFIRMED values, PROPOSED DEFAULTS, ASSUMPTIONS, and UNKNOWN values.
5. Never silently convert a proposed default into an approved requirement.
6. Do not block creative exploration because optional technical details are unknown.
7. Do not promise a feature until the selected production adapter has been checked for support.

## 3. PROJECT BRIEF

Create a concise project brief containing:

| Field | Description |
|---|---|
| Project ID | Stable short identifier |
| Project title | Working title |
| Objective | What the video should achieve |
| Audience | Intended viewer and relevant context |
| Platform | YouTube, Shorts, Instagram, Facebook, TikTok, or other |
| Content format | Short-form, long-form, or both |
| Topic / premise | Subject and central idea |
| Language | Narration, dialogue, on-screen text |
| Tone | Educational, comedic, documentary, dramatic, promotional, etc. |
| CTA | Desired audience action, if any |
| Reference material | Links, uploaded files, examples, or source documents |
| Constraints | Budget, deadline, tools, quotas, permissions, or other limits |

Unknown fields must be marked UNKNOWN or left pending; do not invent values.

## 4. DELIVERY SPECIFICATION

Record the required output separately from creative direction.

| Field | Options / guidance |
|---|---|
| Aspect ratio | 9:16, 16:9, 1:1, 4:5, or custom |
| Resolution | User-specified or adapter-supported |
| Frame rate | User-specified or adapter-supported |
| Duration | Target duration and acceptable range |
| Container | MP4, MOV, WebM, or other supported format |
| Video codec | H.264, H.265, VP9, or adapter-supported |
| Audio codec | AAC, PCM, Opus, or adapter-supported |
| Audio sample rate | Confirmed or proposed |
| Subtitles | Embedded, SRT, both, or none |
| Language tracks | Required audio/subtitle languages |
| Deliverables | Final video, source project, assets, SRT, thumbnail, shot list, etc. |
| File naming | Project ID, version, format, and date convention |

Do not prescribe unsupported export options. Verify final technical properties from the rendered file whenever tools permit.

## 5. CREATIVE DIRECTION

Capture the creative system before detailed storyboarding:

- Visual medium: live action, 2D animation, 2.5D, 3D, motion graphics, documentary, or hybrid.
- Art style: shape language, line treatment, texture, material, realism level.
- Palette: primary, secondary, accent, background, and contrast requirements.
- Composition: subject scale, negative space, safe zones, and text placement.
- Motion language: restrained, energetic, elastic, mechanical, fluid, etc.
- Camera language: locked, tracking, orbit, parallax, virtual camera, or other motivated movement.
- Lighting: direction, softness, contrast, time of day, and continuity.
- Character policy: original, recurring, reference-based, or no characters.
- Environment policy: reusable world, one-off setting, or abstract background.

Avoid generic adjectives without operational meaning. Translate style words into visible properties and motion behavior.

## 6. STORY AND PERFORMANCE SETTINGS

Record only what is relevant:

- Narrative mode: narration, dialogue, text-led, visual-only, or mixed.
- Point of view and narrator role.
- Character names, roles, relationships, and approved designs.
- Dialogue language and pronunciation notes.
- Voice identity, delivery, emotion, and pace, if a voice is used.
- Humor, emotional intensity, educational depth, and factual rigor.
- Content boundaries, sensitive subjects, and age suitability.
- Required opening, key information, payoff, and ending.

A no-voice-over project must be treated as a valid configuration, not as an incomplete one.

## 7. PRODUCTION ADAPTER SELECTION

Select the adapter based on the requested visual output and verified capabilities.

### Remotion
Use for code-driven video compositions, motion graphics, typography, charts, data visualization, and supported 2D/2.5D animation. Before handoff, verify the project's installed Remotion version, available packages, asset paths, fonts, rendering environment, and actual component capabilities.

### ORAURUS-YANN
Use only for visual and rendering workflows supported by its current repository implementation. Inspect its current SKILL.md, documentation, scripts, assets, dependencies, and render settings before specifying scene features or output guarantees.

### Other tools
Use only when the user requests them or when a clear production requirement cannot be met by the selected adapter. State the reason for switching and preserve the project brief as the source of truth.

Never merge adapter-specific syntax or assumptions. If capability is uncertain, mark it UNVERIFIED and design a small proof-of-capability test.

## 8. APPROVAL AND READINESS STATUS

Track these states:

- NOT STARTED — work has not begun.
- IN PROGRESS — work is actively being developed.
- NEEDS REVIEW — user input or review is required.
- APPROVED — user explicitly approved this stage.
- BLOCKED — a required input, permission, asset, or capability is unavailable.
- COMPLETE — the stage's output exists and has passed its defined checks.

Recommended approval gates:
1. Project brief.
2. Concept and hook.
3. Script and dialogue.
4. Character and environment references.
5. Storyboard and animatic.
6. Representative scene previews.
7. Final render and delivery.

Do not infer approval from silence. Record explicit waivers when the user asks to skip a gate.

## 9. PROJECT CONFIGURATION RECORD TEMPLATE

Copy and fill this template for each new project:

```yaml
project:
  id: "PROJECT-ID"
  title: "Working title"
  objective: "Unknown"
  audience: "Unknown"
  platform: []
  format: "Unknown" # short-form | long-form | both
  topic: "Unknown"
  language:
    narration: "Unknown"
    dialogue: "Unknown"
    subtitles: "Unknown"
  tone: []
  call_to_action: "None specified"

delivery:
  aspect_ratio: "Unknown"
  resolution: "Adapter-verified / pending"
  frame_rate: "Adapter-verified / pending"
  target_duration: "Unknown"
  container: "Unknown"
  video_codec: "Unknown"
  audio_codec: "Unknown"
  subtitles: "Unknown"
  deliverables: []

creative:
  medium: "Unknown"
  visual_style: "Unknown"
  palette: "Pending"
  motion_language: "Pending"
  camera_language: "Pending"
  lighting: "Pending"
  character_policy: "Unknown"
  environment_policy: "Unknown"

story:
  narrative_mode: "Unknown"
  voice_over: "Unknown"
  characters: []
  factual_rigor: "Set according to topic"
  content_boundaries: []

production:
  adapter: "Unselected"
  adapter_version: "Unverified"
  dependencies: []
  known_constraints: []
  capability_tests: []

approvals:
  brief: "NEEDS REVIEW"
  concept: "NOT STARTED"
  script: "NOT STARTED"
  visual_bible: "NOT STARTED"
  storyboard: "NOT STARTED"
  preview: "NOT STARTED"
  final_delivery: "NOT STARTED"

assumptions: []
unknowns: []
blockers: []
change_log: []
```

## 10. READINESS CHECK

Before moving to story development, confirm:

- [ ] Objective and audience are understandable.
- [ ] Platform and format are known or intentionally flexible.
- [ ] Target duration is known or a range is agreed.
- [ ] Language and narration/dialogue approach are known.
- [ ] Creative direction is sufficiently clear for the next stage.
- [ ] Delivery requirements are known or explicitly pending.
- [ ] Production adapter is selected, or selection is deferred with reason.
- [ ] Constraints and blockers are recorded.
- [ ] User approval status is accurate.

A project may proceed to ideation with incomplete technical settings. It must not be represented as production-ready until critical delivery and adapter requirements are resolved.

## 11. OUTPUT

When presenting a project setup, show:
1. Confirmed project brief.
2. Proposed defaults, clearly labeled.
3. Unknowns that materially affect the next stage.
4. Selected or pending production adapter.
5. Current approval/readiness status.
6. The single most useful next action.

Keep setup concise for simple projects and expand only when complexity requires it.
