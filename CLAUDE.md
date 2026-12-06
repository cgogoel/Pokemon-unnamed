# CLAUDE.md

## Project
A Pokémon ROM hack (working title: TBD) built on **pokeemerald-expansion** (RHH),
a GBA hack base on top of pret's pokeemerald decompilation. This repo is a fork of
`rh-hideout/pokeemerald-expansion`. The hack is built in **FireRed (Kanto) mode**; output is `pokemon-unnamed.gba`.

Current expansion version: `include/constants/expansion.h` (`EXPANSION_VERSION_*`; currently 1.17.2).
Per-release notes live in `docs/changelogs/<X.Y.x>/` (`docs/CHANGELOG.md` is just an mdBook include stub).

## Environment
- macOS, devkitARM toolchain (installed via devkitPro pacman, `DEVKITPRO`/`DEVKITARM` set in `~/.zshrc`).
  Non-interactive shells don't load `~/.zshrc`: prefix builds with
  `export DEVKITPRO=/opt/devkitpro DEVKITARM=/opt/devkitpro/devkitARM PATH=/opt/devkitpro/devkitARM/bin:$PATH`
- libpng, pkg-config, coreutils via Homebrew
- Emulator for testing: mGBA
- Map editor: Porymap (maps and tilesets are edited there by hand, not in code)

## Commands
- Build (FireRed is the Makefile default): `make -j$(sysctl -n hw.ncpu)` (writes `pokemon-unnamed.gba`)
- Vanilla Emerald / LeafGreen builds: `make emerald` / `make leafgreen` (run `make clean` when switching game versions)
- Build with debug symbols: `make debug`
- Release build (strips debug features): `make release`
- Act 2 playtest build (a new game starts at Act 2): `make act2` (writes `pokemon-unnamed-act2.gba`). Build it
  alongside the normal ROM after each change.
- Run expansion test suite: `make check`
- Copying each built ROM elsewhere (e.g. iCloud): set `ROM_COPY_DIR` in an untracked `local.mk` (see `local.mk.example`).
- Clean: `make clean`

Always run a build after making changes and fix any errors before reporting a task
as done. Run `make check` after touching battle logic, species data, moves or abilities.

## Where things live (verify paths before editing; they shift between versions)
- Feature toggles / generation behavior: `include/config/` (e.g. `battle.h`, `pokemon.h`, `debug.h`, `overworld.h`)
- Constants (species, moves, items, flags, vars): `include/constants/`
- Species data: `src/data/pokemon/species_info/`
- Trainer parties: `src/data/trainers.party` (FRLG variant: `trainers_frlg.party`; `trainers.h` is generated)
- Wild encounters: `src/data/wild_encounters.json` (`wild_encounters.h` is generated from it)
- Maps (headers, events, connections): `data/maps/<MapName>/map.json` (Kanto maps are the `*_Frlg` ones;
  new maps need `"region": "REGION_KANTO"` or no region — see `docs/tutorials/how_to_frlg.md`)
- Map scripts: `data/maps/<MapName>/scripts.inc`
- Shared event scripts: `data/scripts/`
- Graphics: `graphics/`
- Expansion docs: `docs/`

## Working rules
- Prefer changing config flags in `include/config/` over editing engine code when a toggle exists.
- Don't hand-edit map layout binaries (`*.bin`) — those are Porymap's job. When asked for a base design, generate it
  with a script that stamps pieces of existing maps (e.g. `tools/hack/compose_university.py`) and preview it with
  `tools/hack/render_layout.py`; the fine-tuning stays in Porymap. Editing `map.json`
  events and `scripts.inc` in code is fine; tell me when a change needs a Porymap step.
- Keep changes small and on feature branches; commit with clear messages.
- Never commit built ROMs (`*.gba`, `*.elf`) or any original game ROM.
- When unsure how the expansion implements something, read the existing code and `docs/`
  before inventing a new approach.

## Upstream
- `origin` = `https://github.com/cgogoel/Pokemon-unnamed` (this hack)
- Upstream remote `RHH` = `https://github.com/rh-hideout/pokeemerald-expansion` — not configured locally yet;
  add with `git remote add RHH https://github.com/rh-hideout/pokeemerald-expansion && git fetch RHH --tags`
- Update incrementally by release tag: `git pull RHH expansion/X.Y.Z`, resolve conflicts, rebuild, `make check`.

## Hack design
**Region:** Kanto, built on the expansion's FireRed mode (`IS_FRLG`). Porymap project is set to `pokefirered`.

**Premise:** An ordinary person's life with Pokémon, from childhood through university to a career.
They're a small-town kid who loves Pokémon but has no training. Told in a short prologue and three acts
that grow in length. Act 3 retells Kanto events (Red, Blue, Oak, Giovanni, Silph Co.) from an insider's view.

### Prologue / Act 1 — Childhood (short)
- Small hometown. The player is untrained and has no Poké Balls.
- The professor visits town but doesn't choose the player for their study because they lack schooling.
- The player learns moves by experimenting with Pokémon and discovers new kinds of moves through battling and befriending them.
- **Befriending replaces catching.** One Pokémon follows the player at a time. The rest live in a farmyard at the player's house.
- **Act ends** once the player has beaten the town's 2 strongest unique Pokémon and befriended a 3rd.

### Act 2 — University (medium)
- Time skip: the player finished local schooling and was accepted to university (Celadon University).
- Introduces Poké Balls and teams of up to 3.
- **3v3 battles:** each turn the player chooses which of their 3 Pokémon attacks and which of the
  3 opponents it targets. The enemy side does the same. Each move hits 1, 2 or all 3 targets.
- Structure (docs/hack/act2_story.md): three courses, Fire, Water and Grass, in that order. Each is a field trip
  (Cinnabar Island, Vermilion City, Viridian City) with a research sheet: catch a Pokémon of the type, use and
  record its moves, solve the site's puzzle with it. That makes a TM (Flamethrower, BubbleBeam, Giga Drain),
  then the professor's exam (a battle; using the TM's move isn't required). TMs are reusable.
- The friends' club teams grow with what they caught on each field trip.
- Between courses, the player's friends take them to a secret battle club at the campus stadium at night.
- No Trainer Card until the third night's exam: until then trainers refuse to battle; only wild Pokémon do.
- **Act ends** with a final research project: catch a Pokémon that's two of Fire, Water and Grass.

### Act 3 — Workforce (large)
- Time skip: the player is a lead researcher at Silph Co., on secret early Master Ball research. Full story and its
  mapping onto FireRed: `docs/hack/act3_story.md`.
- Insider-threat plot: Team Rocket is buying the loyalty of Silph employees. The player exposes them through a quest
  chain (three employees, then the Silph Scope employee), helped by KAI (his Act 2 friend, now a colleague), who
  turns out to be the mole: the Rockets hold his dad's Game Corner debt.
- Act 3 ends where FireRed passes through Silph: the player is the 7F worker who gives Red the Lapras. Saffron's
  lockdown is around Red's first day; the siege lasts Red's journey to Celadon.
- **Climax:** the player fails to hold Silph: he loses to Giovanni at the 7F warp (KAI switches to his side), keeps
  only his **Lapras** (which has mastered the ultimate move), watches Red beat Blue and hands Red the Lapras. It's the young Lapras the player saved on
  Vermilion's docks in Act 2 (`FLAG_ACT2_GOT_LAPRAS`). Then he rescues KAI from a Saffron safe house as the Rockets
  retreat, and ends at the ranger station with Mew.

### Open decisions
- Names: player, hometown, university, the professor.
- Difficulty goals; which Pokémon generations appear.

### Technical notes (custom systems the design needs)
- **3v3 battles:** built (`src/triple_battle.c`, `include/triple_battle.h`, `docs/hack/triple_battles.md`,
  tests in `test/battle/triple_battle.c`). Not the Gen 5 triple battle: one acting battler per side per turn, with
  move reach, a near/middle/far formation and 1/2/3-target moves. From Act 2 on, trainers written as
  `Battle Type: Doubles`/`Triples` and any ordinary field trainer carrying more than one Pokémon use these rules
  (`TrainerUsesTripleBattleRules`): two a side is a 2v2 in the same style, a lone Pokémon a single battle. The
  story's own battles (`Act2_IsStoryTrainer`) keep their authored type.
- **Befriending without balls (Act 1):** custom battle outcome and script hooks. Farmyard = a house map
  whose Pokémon are shown with `OBJ_EVENT_GFX_SPECIES` (`OW_POKEMON_OBJECT_EVENTS` is already on). Storage
  could reuse the PC box system behind the scenes.
- **One follower:** `OW_FOLLOWERS_ENABLED` in `include/config/overworld.h` (currently FALSE).
- **Discovering moves by experimenting:** custom move-unlock tracking (flags/vars or save data) instead of level-up learnsets.
- **Ultimate move:** custom move that's super effective vs. all types (special-case it in the type effectiveness logic).
- **Act time skips:** story vars gating maps/events; possibly a change of player sprite per act.
