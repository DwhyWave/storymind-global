# STORYMIND — Global Creative Intelligence

**Version 1.3.1 — Integration & Packaging Update**

Discover worldwide. Validate with evidence. Build original stories. Direct every shot with purpose.

STORYMIND is an all-niche research and video-development skill for Claude. It turns topics, trends, references, and rough ideas into evidence-led, production-ready creative packages.

## Repository

https://github.com/DwhyWave/storymind-global

## What is included

- Global trend and audience research
- Reference-video analysis and creative forensics
- Original idea development and differentiation
- Hook, curiosity-gap, and retention engineering
- Fact-grounded knowledge-base construction
- Story architecture and micro-moment design
- Timestamped scripts and subtitle planning
- Cinematic camera language for live action, 2D, 3D, and motion graphics
- Shot-by-shot storyboards and production handoff
- Quality control with PASS / REVISE / BLOCKED decisions

## Plugin structure

```text
STORYMIND/
├── .claude-plugin/
│   └── plugin.json
├── README.md
└── skills/
    └── storymind/
        ├── SKILL.md
        ├── KNOWLEDGE_BASE.md
        ├── TREND_RESEARCH.md
        ├── IDE_DATABASE.md
        ├── HOOK_LIBRARY.md
        ├── STORYTELLING_REFERENCE.md
        ├── MICRO_MOMENT_LIBRARY.md
        ├── SCRIPT_TEMPLATE.md
        ├── STORYBOARD_TEMPLATE.md
        └── QUALITY_CONTROL.md
```

## How the files work together

`SKILL.md` is the operating system and routing layer. It tells Claude when to consult each reference and which deliverables to create.

| File | Operational responsibility |
|---|---|
| `KNOWLEDGE_BASE.md` | Evidence ledger, fact checking, source hierarchy |
| `TREND_RESEARCH.md` | Global discovery, trend classification, validation |
| `IDE_DATABASE.md` | Idea scoring, comparison, status tracking |
| `HOOK_LIBRARY.md` | Hook patterns and truthful opening design |
| `STORYTELLING_REFERENCE.md` | Narrative architecture and payoff logic |
| `MICRO_MOMENT_LIBRARY.md` | Beat-level development and retention |
| `SCRIPT_TEMPLATE.md` | Timestamped script, dialogue, VO, audio, subtitles |
| `STORYBOARD_TEMPLATE.md` | Shot-level visual, camera, animation, continuity |
| `QUALITY_CONTROL.md` | Audits, scoring, revision gates, production readiness |

These are working references, not decorative documentation. The skill must consult them at the relevant workflow stage.

## Installation

Use Claude Code's supported plugin installation workflow for a GitHub-hosted plugin repository. The repository root must contain `.claude-plugin/plugin.json` and the `skills/storymind/SKILL.md` skill directory.

For local testing, place the complete plugin folder in a Claude Code plugin development location and load it using the currently supported Claude Code plugin workflow. Exact commands can change between Claude Code releases; consult current official documentation rather than relying on stale commands.

## Example requests

- “Discover promising global video ideas across multiple niches.”
- “Research emerging 2D animation opportunities for YouTube Shorts.”
- “Analyze this reference video shot by shot. Separate what is observed from what is inferred.”
- “Develop this idea into the complete nine-part STORYMIND package.”
- “Create a production-ready 2D storyboard with camera movement, parallax, animation timing, SFX, and subtitles.”
- “Audit this script and storyboard. Identify weaknesses and revise them before production.”

## Research integrity

- Never invent views, retention, CTR, revenue, audience demographics, or platform analytics.
- Record source URLs and dates when available.
- Distinguish verified facts, observations, analysis, assumptions, hypotheses, and fiction.
- Do not call a regional signal a global trend without evidence.
- Treat public metrics as snapshots, not proof of causation.
- Do not promise virality or guaranteed performance.

## Version history

### 1.3.1 — Integration & Packaging Update
- Added a complete Claude plugin manifest.
- Replaced placeholder repository URL.
- Expanded all six research and creative reference files into operational playbooks.
- Added explicit file-routing and consultation rules to `SKILL.md`.
- Standardized the end-to-end workflow and handoff gates.
- Clarified evidence labels, scoring, and revision requirements.

### 1.3.0 — Cinematic Camera System
- Added structured physical, optical, rotational, and virtual camera language.
- Integrated camera direction into scripts, storyboards, and QC.
- Added camera continuity standards and shot-level camera specifications.

### 1.2.0 — Global Creative Intelligence
- Established global, all-niche research.
- Added creative discovery and five operating modes.
- Introduced the selected-idea development package.
