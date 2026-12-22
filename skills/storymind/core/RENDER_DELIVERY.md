# STORYMIND — RENDER AND DELIVERY PIPELINE

**Version:** 1.0.0  
**Purpose:** Define reliable export, file validation, versioning, and delivery evidence.

## 1. PRE-RENDER LOCK
Confirm approved script, visual bible, storyboard, preview gate, final edit, audio, subtitles, QC status, output settings, destination, and naming. Record any waiver or accepted limitation. Do not start a costly full render while critical dependencies remain blocked.

## 2. DELIVERY SPECIFICATION
Record:
- Container and codec (video/audio).
- Resolution, aspect ratio, orientation, frame rate, duration.
- Pixel aspect ratio, color space, bit depth, bitrate/quality mode when relevant.
- Audio codec, sample rate, bit depth, channels.
- Subtitle format, language, embedded/separate requirement.
- Filename, version, output folder, project/source file requirements.

Use requested settings. Defaults must be labeled and approved when material.

## 3. RENDER STRATEGY
Use a representative low-cost preview first. Validate composition, timing, fonts, assets, audio, and transitions. Then render final output using the actual adapter. Record command/job ID, tool version, settings, start/end state, warnings, and output location when available.

## 4. FILE VALIDATION
Where tooling permits, verify:
- File exists and is non-zero.
- Container opens and video/audio streams are present as expected.
- Dimensions, frame rate, duration, codec, orientation match specification.
- Playback succeeds at beginning, middle, and end.
- No missing frames, black gaps, frozen sections, corrupted scenes, or unintended overlays.
- Audio is present, synchronized, and intelligible.
- Subtitles exist, render correctly, and synchronize.
- File naming and version are correct.

A submitted job is not a completed render. A successful render log is not proof of playable output. Validate the actual output file.

## 5. VERSIONING
Use predictable names, e.g. PROJECT_platform_format_v001_preview.mp4 and PROJECT_platform_format_v002_final.mp4. Never overwrite approved or delivered versions. Keep source project, asset manifest, subtitle files, and QC report according to the agreed scope.

## 6. DELIVERY MANIFEST
| File | Purpose | Version | Format | Validation | Notes |
|---|---|---|---|---|---|
| | | | | PASS / FAIL / UNVERIFIED | |

## 7. RELEASE CHECKLIST
- [ ] Final creative approvals recorded.
- [ ] QC critical defects closed.
- [ ] Export matches delivery spec.
- [ ] Output file exists and plays.
- [ ] Representative frames and audio inspected where possible.
- [ ] Subtitles validated where required.
- [ ] Source/project files included when requested.
- [ ] Manifest and change log included.
- [ ] Unverified checks and limitations disclosed.

## 8. FAILURE RECOVERY
Preserve failed logs and last known-good output. Identify whether failure is source, asset, configuration, resource, codec, storage, or adapter-related. Change one cause at a time where practical. Re-render affected scope, then repeat validation.

**Completion rule:** only verified files may be labeled FINAL/DELIVERED. Otherwise use PREVIEW, RENDERED-UNVERIFIED, or BLOCKED.
