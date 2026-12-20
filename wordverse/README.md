# WORDVERSE — Year 5 English
Full vocabulary migration, Phase 04, 2026-12-20.

Play at https://darkgeneration77-spec.github.io/std5engvocab/wordverse/

- 367 vocabulary entries, Starter and Units 1–8, 361 distinct word/audio paths. Each unit is divided into short playable routes. Duplicate words in different units use separate entry IDs.
- 180 legacy definitions retained; 187 missing definitions filled with newly written simple English explanations; vocabulary.json records definition provenance. Original DOCX and official DSKP/textbook curriculum reconciliation remain pending.
- Phaser runner: three lanes, double jump, slide, obstacles and gaps, shield, magnet, dash, three route environments. Meaning/word, listening/meaning and picture gates. All entries are available, with picture gates for the 12 illustrated words.
- Food Kingdom bonus kitchen: six selected food words, read and listen to orders, select food, stop the preparation meter, serve. Food prep timing does not affect English accuracy.
- Recorded MP3 playback uses existing /audio/ assets; the original twelve MP3s are also embedded in the build. No browser text-to-speech. Audio playback can fall back to a written cue on failure. 361 paths are mapped; every recording has not been individually auditioned.
- Learning records are local to the browser; separate independent/assisted accuracy, 80% practice target, review journal, JSON export. No accounts or student personal information required.
- Phaser 3.90.0 MIT license is included in PHASER-LICENSE.md.
- All 367 entries were counted in the actual route UI. Nine unit tests passed. Desktop browser complete six-gate route and all three café orders passed; on-device performance and full curriculum QA remain follow-up work.

The existing root vocabulary application is not replaced by this subdirectory.
