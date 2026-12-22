# STORYMIND — ENVIRONMENT BIBLE

**Version:** 1.0.0  
**Purpose:** Maintain coherent locations, set geometry, atmosphere, lighting, and environmental storytelling.

## 1. LOCATION RECORD
Each location receives a stable ID and:
- Name, story purpose, interior/exterior, geographic/cultural context if relevant.
- Layout, dimensions or scale relationships, entrances/exits, windows, landmarks.
- Architectural language, materials, surface condition, palette.
- Fixed props/furniture and their coordinates or relative positions.
- Weather, season, time-of-day options, ambient conditions.
- Sound identity: room tone, environmental beds, recurring cues.
- Canonical reference images, model/project files, version and approval.

## 2. SPATIAL MAP
Create a top-down plan or explicit spatial description when blocking matters. Record:
- North/orientation or camera-relative axes.
- Door/window/furniture locations.
- Character start marks and movement paths.
- Camera positions, screen direction, eyelines, and 180-degree axis.
- Prop positions and interaction zones.
- Safe paths and collision/contact constraints.

If no measured map exists, label dimensions as approximate rather than exact.

## 3. LIGHTING PRESETS
Define presets by scene intent, not just labels. Record key/fill/rim direction, softness, intensity ratio, color temperature, exposure, white balance, practical sources, shadow direction, atmosphere, and time. Example preset families: morning, noon, golden hour, night/interior practicals. Values must come from the actual tool or be labeled creative targets.

## 4. ENVIRONMENT LAYERS
Separate fixed geometry, movable set dressing, interactive props, atmospheric elements, and transient effects. Mark which elements may change between shots. Track state changes such as open doors, moved chairs, broken objects, rain-wet surfaces, smoke, or footprints.

## 5. CAMERA AND COMPOSITION
For each location establish usable camera zones, lens/framing conventions, background landmarks, depth layers, occlusion rules, and continuity-safe directions. Avoid impossible camera placements or changing architecture between angles.

## 6. GENERATION / BUILD BRIEF
Every environment instruction includes location ID, canonical reference, camera position, time/weather, lighting preset, required fixed elements, allowed changes, people/props, mood, output dimensions, and defect checks. Use reference assets when supported. Do not claim a location has been built because a prompt was written.

## 7. ENVIRONMENT QA
- [ ] Geometry and layout match canonical map.
- [ ] Doors, windows, furniture, and landmarks remain consistent.
- [ ] Scale and perspective are coherent.
- [ ] Lighting direction and time continuity make sense.
- [ ] Shadows/reflections support object placement.
- [ ] Weather and surface states persist correctly.
- [ ] Background does not introduce unapproved objects or text.
- [ ] Ambient sound matches location and scene.
- [ ] Reference/source assets are accessible and versioned.

## 8. VERSION CONTROL
Location changes create a new environment version. Record affected scenes, camera setups, lighting presets, props, and audio beds. Preserve old approved versions for rollback.

**Output:** environment card, spatial map/description, lighting presets, asset list, and continuity constraints.
