# Changelog

All notable changes to WhistleMute are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.5.2] - 2026-12-27

### Fixed

- Docs and comments name where the workspace keeps its planning files since 2026-12-22 (BMad v7 migration entry 13). No behaviour change.

## [0.5.1] - 2026-12-18

### Verified

- Re-verified on V8.3.8 (build 27470737, 2026-12-18; game update V8.3.8 story 4): the match scenario on the host; Tower Island. `mod.json` `game` names V8.3.8 and 27470737. For players: none.

## [0.5.0] - 2026-12-17

### Changed

- Tests: `run.ps1` takes the test driver out of the game copy when the run ends, pass or fail (a plain `deploy.ps1` after the game closes and the log and recordings are copied out). A WhistleMuteDriver left enabled sent the host to the menu while a later pair run's lobby was open and failed every pair run after it (2026-12-13/14). For players: none.

### Verified

- Re-verified on V8.3.7 (build 27332074, 2026-12-13; game update V8.3.7 story 3): the match scenario on the host (through the host lock); Tower Island. `mod.json` `game` names V8.3.7 and 27332074. For players: none.

## [0.4.0] - 2026-12-11

### Verified

- Re-verified on V8.3.6 (build 27286658, 2026-12-10; game update V8.3.6 story 3): the match scenario on the host (its runner has no VM target; all checks passed, the muted whistle 10.2 dB below stock), Tower Island. `mod.json` `game` names V8.3.6 and 27286658. For players: none.

### Changed

- Tests: the load line's version and the source's VERSION come from `mod.json`, and the game fields are checked for their shape, not pinned to one build (21 checks had gone stale at the 0.3.0 release and V8.3.4-V8.3.6). For players: none.

## [0.3.0] - 2026-12-10

Game: Nuclear Nightmare V8.3.5 (build 27253792). UE4SS: v3.0.1-1181-g83330635.

### Verified

- Re-verified on V8.3.5 (build 27253792, 2026-12-10; game-update V8.3.5 story 3): the match scenario on the host (its runner has no VM target; 13 of 13); Tower Island. `mod.json` `game` names V8.3.5 and 27253792. For players: none.
- Re-verified on V8.3.4 (build 27195472, 2026-12-08; game-update V8.3.4 story 3): the match scenario on the host (its runner has no VM target; first run failed one audio check, the rerun passed 13 of 13); Tower Island. `mod.json` `game` names V8.3.4 and 27195472. For players: none.

- Re-verified on V8.3.3 (build 27145386, 2026-12-05; game-update spec story 3): the routine scenario passes on Tower Island (host). `mod.json` `game` names V8.3.3 and 27145386. For players: none.

### Changed

- `mod.json` `game.unverified` is `allow`: the mod keeps running on game builds it hasn't been verified on yet (V8.3.6, build 27286658, came out 2026-12-10) instead of being held back. For players: the mod keeps working right after a game update, before it has been re-checked.

## [0.2.2] - 2026-11-27

Game: Nuclear Nightmare V8.3 (build 26967657). UE4SS: v3.0.1-1181-g83330635. Standalone: doesn't need Nucleus.

For players: made for game V8.3; nothing else changes.

### Changed

- Made for V8.3 (build 26967657): re-verified on paper from the V8.3 dumps and decompile, no game run (user decision; game update V8.3 story 8, evidence in `README.md`); the unit tests' pins and the examples move with it. No other change.

## [0.2.1] - 2026-11-20

- Catalog listing: the display name "Whistle Emote Mute", a description and categories.

## [0.2.0] - 2026-11-14

Game: Nuclear Nightmare V8.2.3 (build 26601774). UE4SS: v3.0.1-1181-g83330635. Standalone: doesn't need Nucleus.

For players: nothing changes in the game.

### Changed

- The mod id is now `nuclearnightmare-community.whistle-mute` (was `whistle-mute`; distribution story 13, `mod-ids.md`): the namespaced id every released mod takes before the first public release. The folder, `mods.txt` line and `name` are unchanged, and so are the run-guard group and the dumps folder (`run.ps1` takes them from the id's mod part).

## [0.1.0] - 2026-11-13

Soft release to a few testers, not released publicly. Game: Nuclear Nightmare V8.2.3 (build 26601774). UE4SS: v3.0.1-1181-g83330635. Standalone: doesn't need Nucleus.

For players: the whistle emote is silent for you, whoever whistles, you or another player. Only your own game is changed; other players hear everything as before.

### Added

- Sets the whistle sound's volume to 0 on this machine once per map, and reads it back. If the sound isn't loaded yet it retries 3 times, 5 s apart.
- Log lines `[WhistleMute] loaded`, `MUTED`, `MISS` and `WARN` in `UE4SS.log`.
