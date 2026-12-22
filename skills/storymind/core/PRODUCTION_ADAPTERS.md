# STORYMIND — PRODUCTION ADAPTER ROUTING

**Version:** 1.0.0  
**Purpose:** Select and hand off work to a production system without conflating tools or overstating capabilities.

## 1. ARCHITECTURE
STORYMIND owns creative intent, requirements, source-of-truth documents, approvals, and QC criteria. An adapter translates those requirements into tool-specific execution. The adapter does not redefine the approved story without authorization.

## 2. ADAPTER SELECTION
Select based on verified requirements:
- Remotion: code-driven video composition and programmatic motion/scene assembly where the installed project and available APIs support the requested implementation.
- ORAURUS-YANN: use only for the specific 3D/block/toon workflow and features confirmed in its current repository, app, or documentation.
- Other tools: add only after checking actual access, input/output formats, reference-image support, audio support, render limits, licensing, and export capability.

These are separate adapters. Do not assume assets, scene files, prompts, rigs, or code are portable between them.

## 3. CAPABILITY VERIFICATION
Before routing, record:
| Capability | Required | Verified? | Evidence / limitation |
|---|---|---|---|
| Input/reference format | | | |
| Character consistency | | | |
| Environment/scene control | | | |
| Camera/motion control | | | |
| Audio/voice support | | | |
| Subtitle workflow | | | |
| Resolution/FPS/export | | | |
| Automation/API access | | | |
| Local/cloud rendering | | | |
| Licensing/usage rights | | | |

Use VERIFIED, PARTIAL, UNVERIFIED, or UNSUPPORTED. A feature mentioned in marketing is not proof it works in the user's current environment.

## 4. ADAPTER CONTRACT
Handoff package:
- Project ID/version and approved creative references.
- Target adapter and verified version/environment.
- Input assets with exact paths/URLs and rights status.
- Scene/shot instructions and timing.
- Output format and naming rules.
- Required controls and constraints.
- Known limitations, manual steps, expected runtime/cost if known.
- Acceptance tests and evidence to return.

Return package:
- Actual outputs and locations.
- Tool/version and settings used.
- Warnings/errors and manual interventions.
- Checks performed and results.
- Unsupported/unverified requirements.
- Next action and status.

## 5. REMOTION ROUTING
For Remotion projects, inspect the actual repository, package versions, composition structure, available components, fonts, assets, and render environment first. Specify composition ID, dimensions, FPS, duration, props/data, audio assets, subtitle source, and render command appropriate to that project. Do not invent API names or assume a package is installed. Keep code deterministic and data-driven; validate with a preview render before full export.

## 6. ORAURUS-YANN ROUTING
For ORAURUS-YANN, inspect the current project and supported workflow before writing instructions. Keep its 3D/block/toon asset and scene assumptions separate from Remotion. Verify model/rig controls, camera controls, asset import/export, animation support, and render outputs from actual evidence. If unavailable, provide a tool-agnostic shot/asset package rather than pretending execution occurred.

## 7. FALLBACK AND PORTABILITY
If an adapter cannot satisfy a requirement:
1. Identify the exact missing capability.
2. Determine whether a manual workaround preserves the approved result.
3. Explain cost, quality, and continuity trade-offs.
4. Request approval for material substitutions.
5. Preserve adapter-neutral source documents.

## 8. SECURITY AND RIGHTS
Do not expose API keys, credentials, private assets, or personal data in prompts, logs, or repository commits. Verify asset licenses and attribution requirements. Never bypass platform controls or usage restrictions.

**Rule:** route only what has been verified; mark all other capabilities UNVERIFIED.
