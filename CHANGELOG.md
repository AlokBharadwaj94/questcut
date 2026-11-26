# What changed in QuestCut

Version numbers are **BIG . SMALL . FIX**:

- **BIG** goes up for big changes (a new way of working; old projects might need converting).
- **SMALL** goes up when new features are added.
- **FIX** goes up for bug fixes only.

The version you have is shown in the window title and in **Help → About QuestCut**.
Each saved project also records which version saved it.

## 1.1.0 (26 November 2026)

**New: make a clip longer or shorter, and the whole movie follows**
- Select a clip, right-click → *Make longer: slow motion* → **+20%**, **+50%**, **+80%** or any other amount
  (also in the Edit menu). The clip plays slower and still shows the same moment from start to end.
- Everything after it, on every track (sounds, spells, HUD, music), moves later, so the movie gets longer.
- Sounds and HUD pieces inside the clip move with the action (a punch sound stays on the punch).
- Game frames, bars and looping music that run over the clip get longer to cover it.
- *Make shorter: faster* (−20%, −33%, −50%) does the opposite and moves everything after it earlier.
- Select both cameras (Ctrl+click) to slow them together; they stay in step. QuestCut warns you when another
  camera at the same moment was left at normal speed.
- Option to silence the camera sound of the slowed clip (otherwise it plays slower and deeper).

## 1.0.1 (18 November 2026)

The first numbered version. It includes everything built so far:

**Music (new in this version)**
- 13 original orchestral pieces made by QuestCut's own virtual orchestra (harp, lute, flute, strings, brass,
  choir, timpani and other drums, bells), in stereo with a hall echo. Loops repeat seamlessly.
- Medieval quest (RuneScape-like): Quest giver, Quest accepted, Setting off, Tavern jig, Sneaking,
  Battle: drums and horns, Quest complete: big fanfare.
- Dark fantasy (Elden Ring-like): Monster steals the treasure, Dread, Dark boss, Enemy felled, Resting place,
  Lament.
- Quest conversation (Q) and fight (K) now use the new music.
- Improved built-in sounds replace old saved copies automatically.

**Editing**
- Timeline with cut, trim, move, copy/paste, undo, keyframes.
- Two cameras: sync by sound, switch camera, picture-in-picture.
- Insert mode, insert empty time, remove a marked stretch of time from every track.
- Box selection and groups; every one-click sequence comes out as a group.
- Close gaps; combine several scene projects into one movie; pack a project for another computer.

**Game look**
- Game HUD (health/mana/XP/boss bars, name tags, dialogue, quests, character cards, score, timer, ammo,
  minimap, kill feed, prompts, menus, level-up, damage numbers, frames) in three styles.
- Spell / attack events that lower a health bar at the moment of the hit.
- 42 game-inspired elements: RuneScape (chat box with talking head, Select an Option, overhead bars with damage
  splats, Quest complete scroll, chat messages; quest conversation and fight in one click), Pokémon-style
  (battle start, HP boxes, battle text and menus, catch, Who's that …?, evolution, index entry, badge,
  level-up), Stardew Valley, Skyrim, Elden Ring, Zelda, Street Fighter, Minecraft.
- Automatic cut-out of a person for silhouettes; pictures from files or video frames.
- Looks, vignettes, touch-ups, freeze-frame character cards, title / Game Over / credits cards, transitions.

**Sound and export**
- 33 game sounds, voice-over recording, fades, music ducking under voices.
- Export to MP4 with GPU encoding when available (NVIDIA, Apple, Intel).

**Other**
- Guide tab with 14 hands-on lessons and a practice project.
- 136 automatic tests.
