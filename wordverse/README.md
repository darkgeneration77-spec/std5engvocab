# WORDVERSE — Year 5 English
Phase 06 — story, hero progression and Memory Lab, 2026-12-20.

Play: https://darkgeneration77-spec.github.io/std5engvocab/wordverse/

## Worlds and gameplay
- Starter Free Time: Sky Run, a three-lane runner with double jump, slide, hazards, crystals and three power-ups.
- Unit 1 Towns and Cities, Unit 2 Days, Unit 3 Wild Life, and Unit 8 Going Away: Crystal Courier. Navigate a themed grid, avoid roadblocks, collect crystals, choose a destination, and deliver at the station. Normal mode uses movement controls; learning assist can follow a planned route.
- Unit 4 Learning World, Unit 5 Food and Health, and Unit 7 Growing Up: Word Forge, building words or phrases from shuffled letters with keyboard and touch support. Meaning clues, recorded pronunciation, undo, hint, and separate spelling evidence.
- Unit 6 Sport: Goal Arena, select a target, aim, time the power marker and kick a ball. Motor timing misses do not consume a vocabulary attempt.
- Unit 5 includes its six-food kitchen bonus game with three orders. Every world also has the original Sky Run route as an alternative.
- Nine worlds, 65 route groups, 367 vocabulary entries. No new vocabulary entries or changes to the Phase 04 vocabulary data. Mission completion and per-word learning evidence are saved locally; each play mode has its own route progress. 80% independent practice target, not official mastery certification.

## Phase 06: learning adventure
- Nine narrative chapters, one for each original unit. Each island is restored when all its primary routes reach the existing 80% independent accuracy target. Every island remains freely accessible; Continue chapter selects the first unfinished island.
- Seven hero ranks and equipable movement-only Sky Run items (shield, magnet, dash, and upgraded variants). Each distinct word ever answered correctly without a hint grants 10 XP once. Existing Phase 04/05 local practice counts, and repeated attempts do not inflate XP. No purchases, daily streak penalties, or forced continuous play.
- Memory Lab includes six-item review sets, new-word study and extra practice, scoped by unit. Meaning, listening and spelling evidence are tracked independently. Wrong/assisted responses return immediately; independent recall schedules review after 1, 3, 7, 14 and 30 days. Repeats before due do not advance the interval. Recorded MP3 is required for listening evidence; reading fallback is counted separately. Corrections include English definition, Chinese meaning and recorded pronunciation.
- Existing progress remains in the same local browser storage key; no server account or cross-device cloud sync. Memory estimates describe practice, not official mastery certification.

## Vocabulary and MP3
361 distinct MP3 paths, all matched to existing repository audio filenames in Phase 04, with no missing or unused paths. Pronunciation uses recorded files, not device text-to-speech. Existing 180 definitions and 187 supplemental English definitions remain in vocabulary.json. Original DOCX and official DSKP/textbook reconciliation, plus human pronunciation review, are still pending.

## Testing
Seventeen automated rules passed in Phase 06. Browser tests confirmed old-save migration, story continuation, XP de-duplication, persistent equipment and actual runner shield effect, assisted/wrong answer review, correct spelling and meaning, listening with a real embedded MP3, sound-off fallback, and touch layout. The local Chromium desktop test confirmed all 367 entries in route lists, completed a full courier, forge and arena route, opened the runner alternative, and completed all three cafe orders. The normal-mode arena timing miss check recorded no vocabulary progress or attempt. Touch-enabled 393px viewport passed in all three new modes. Not every route, browser or physical device has been individually tested.

Phaser 3.90.0 MIT license is included. The root vocabulary site remains unchanged. The assets directory contains the compiled playable build.
