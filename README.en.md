# Velvet Brew

Bahasa Indonesia: [README.md](README.md)

A cozy pixel-art cafe game. You make drinks by hand for the people who walk in, get to know the regulars who keep coming back, and slowly grow the cafe.

Shown at the expo on 2026-12-19. Windows PC, offline, one player, English and Indonesian.

If you are explaining the game to a visitor, the first five sections are written for you. The technical sections start at "Under the hood".

## Contents

1. [What the game is for](#what-the-game-is-for)
2. [How to play](#how-to-play)
3. [Characters](#characters)
4. [The team](#the-team)
5. [How it was made](#how-it-was-made)
6. [Under the hood](#under-the-hood)
7. [Running and building](#running-and-building)
8. [Credits and licences](#credits-and-licences)

---

## What the game is for

Velvet Brew is a small game for people who like calm games with characters. It started as a class project (Python was a class requirement) and is shown at an expo and in a portfolio. It is not sold and has no online features.

**Who plays it.** Students and young adults who play casually. At the expo booth a visit lasts a few minutes. At home a session is meant to last 15 to 30 minutes, and one in-game day takes about 3 to 5 minutes. These are design assumptions from `design/gdd/game-concept.md`, not research.

**What it should feel like.** You are the barista people come back to. You learn how each regular likes their drink, and over time they tell you what is going on in their lives.

The design rests on four ideas (the "pillars" in `design/gdd/game-concept.md`):

| Pillar | In plain words |
|---|---|
| People before profit | Money exists so you can reach the people and their stories |
| Calm craft | Making a drink is hands-on and unhurried |
| A cafe that is yours | What you choose shows on screen |
| Always something next | There is always a next unlock or story part in sight |

The game also avoids three things on purpose: punishment (no failing, no bankruptcy, nobody storms out), online play, and branching stories (they would double the writing in two languages).

---

## How to play

### One day, step by step

A day has 8 customers. For each one:

1. **Read the order.** The customer shows a speech bubble with the drink they want.
2. **Fill the cup.** Drag ingredients from the shelf into the cup. The cup list shows what is inside. Press **Recipes** at any time to open a sheet showing the ingredients of every drink.
3. **Hold Brew.** Press and hold the Brew button on the coffee machine until the bar fills. Let go early and the bar slides back.
4. **Serve.** Press Serve. A correct drink pays its price plus a tip. A wrong drink pays nothing, empties the cup and the order stays, so you can try again. The ingredients are used up either way.
5. **Throw away.** If the cup holds too much, press Throw away and start over. Ingredients are not given back.

The first customer of day 1 orders an americano and a hint line walks you through it.

Things to know:

- **Waiting only affects the tip.** Nobody leaves angry. The tip is full for the first 30 seconds of waiting, then shrinks to a minimum of a quarter of the full tip.
- **Sold out.** When an ingredient runs out, it is marked "Sold out" and drinks that need it cannot be made until you restock. If the cup can no longer make the current order, the customer politely changes to another drink you can make.
- **Stuck without money.** If you cannot afford to restock anything useful, the game gives a small free refill so you can always keep playing.
- **Quitting mid-day.** The game saves when a day ends. If you quit during a day, that day is lost (the game asks first).

### Between days: the shop

When the day ends you see the shop with three tabs:

| Tab | What you do |
|---|---|
| Stock | Restock one ingredient at a time or press Refill all. Once you unlock premium origins (for example Gayo coffee) you can choose them per ingredient. They cost more to restock and raise the drink price |
| Upgrades | Buy faster coffee machine, bigger storage or a nicer tip jar |
| Decor | Reserved for decorations. This tab is empty in this version (decorations were postponed) |

Press **Start next day** when you are ready.

### Level and unlocks

Your cafe level goes up with the total money you have ever earned. Spending never lowers it. Each level opens new things:

| Level | Total earned needed | Opens |
|---|---|---|
| 2 | $25.00 | Iced chocolate, nicer tip jar |
| 3 | $55.00 | Es kopi susu gula aren, bigger storage, Lembang milk |
| 4 | $90.00 | Teh tarik, the regular Dewi, Gayo coffee |
| 5 | $130.00 | Faster coffee machine, Toraja coffee, Bali chocolate |
| 6 | $175.00 | The regular Budi, Java tea |

Level 1 has americano and latte, and the regular Shimizu. (The goals are computed by a formula, shown under "The math".)

### Regulars and their stories

Some customers are regulars. Serve a regular a correct drink and your friendship with them grows by one. At 1, 3 and 5 correct drinks they tell you the next part of their story in a small overlay with their portrait. You press Continue to go on. Stories are fixed, so you cannot get them wrong. A regular who likes the premium origin you used says so in the speech bubble.

### Menu

Press the **Menu** button (or Esc) at any time. The menu pauses the game and has:

- **Resume**
- **Sound** button, which opens a small window with a **Music** slider, an **Effects** slider (0 mutes that part) and a Close button
- **Bahasa Indonesia / English** language switch (works instantly, no restart)
- **New game** (asks first, because it erases progress)
- **Quit** (asks first)

### Daily login reward

When you open the game, the title screen offers a daily reward if you have not claimed one today. It uses the computer's date. There are 7 rewards in a cycle, from $2.00 up to a $10.00 bonus on day 7. A missed day just pauses the cycle. Rewards add to your money but do not count towards your level.

---

## Characters

Three regulars each have their own look, favourite drink and short story. Their texts live in `assets/text/en.json` and `assets/text/id.json`.

| Name | Favourite drink | Origin | Story in short | Parts | Appears from |
|---|---|---|---|---|---|
| Shimizu | Latte | none | A student who got lost on the way to class, followed the smell of coffee, and ends up feeling at home in the cafe | 3 | Level 1 |
| Dewi | Es kopi susu gula aren | Gayo coffee | A farm photographer whose family grows coffee in the Gayo highlands. She goes home for the harvest and promises to bring beans | 2 | Level 4 |
| Budi | Teh tarik | Java tea | An office worker who ate lunch standing at his desk, found the cafe by chance, and learns to slow down | 3 | Level 6 |

Dewi and Budi react when you serve their favourite origin. Dewi says: "Gayo! That's the taste of home."

Regulars take the 3rd and 6th customer slot of a day. A regular visits at most once a day, and unlocked regulars take turns.

**Molly** is a walk-in customer. Walk-ins have no story and no friendship meter. They order any drink you can currently make.

---

## The team

| Name | Student ID | Role |
|---|---|---|
| Jessya | 2631190 | Project manager and coder |
| Kelly Marcelina | 2631098 | Design |
| Rubi | 2631074 | Design |
| Syafa Azhara | 2631192 | Audio |
| Michelle Ng | 2631010 | Audio |

All pictures, sounds and music were either created by the team or are non-copyright versions the team found. The exact source of each sound is listed in `assets/audio/CREDITS.md`.

---

## How it was made

This section explains the working method. Everything named here exists in the repository.

### Planning

- **Game concept** (`design/gdd/game-concept.md`): pitch, audience, core loop, the four pillars and what is in or out of scope.
- **Design document per system** in `design/gdd/` (day and orders, drink making, economy and shop, progression, regulars and story, save and load, game data and text, screens and input, audio). Each follows a standard list of sections: overview, player fantasy, detailed rules, formulas, edge cases, dependencies, tuning knobs and acceptance criteria.
- **Systems index and dependency map** (`design/gdd/systems-index.md`) so systems are built in a sensible order.
- **Art bible** (`design/art/art-bible.md`) and **asset list** (`design/art/asset-list.md`) for the look; UX specs for the screens in `design/ux/`; **accessibility requirements** (`design/accessibility-requirements.md`).
- **Architecture decision records** in `docs/architecture/`. ADR-0001 chose Python with pygame-ce and PyInstaller, and lists the options that were rejected and why. ADR-0002 to ADR-0004 cover module layers, saved state and audio.
- **Epics and stories** in `production/epics/`. Each story has acceptance criteria and a type of test evidence (automated test, screenshot or manual check).
- **Sprint plan** (`production/sprints/sprint-001.md`) and **gate checks** (`production/gate-checks/`) that decide whether the project may move to the next stage.
- **Scope cuts decided in advance** (`production/expo-scope-cut-2026-12-10.md`): the expo build is a short demo slice, and decorations were postponed on purpose.

### Building

- Stories were built one at a time by AI helper roles (programmer, UI, audio, QA and so on), with a lead role reviewing.
- Tests were written first for anything with rules (prices, tips, saving, level math).
- **Gameplay numbers live in data files**, not in code (`assets/data/*.json`), so they can be tuned without touching the program.
- Work was done in batches of 10 stories, then stopped for review.
- A collaboration rule applied throughout: the human approves before files are written (`docs/COLLABORATIVE-DESIGN-PRINCIPLE.md`).

### Fixing

- Reproduce the problem with a failing test first.
- Find the root cause before changing code.
- Make small, targeted fixes.
- After repeated failed fixes, step back and look at the problem again with a second pair of eyes.
- Code review after each batch.

### Playtesting and QA

- **Dated playtest reports** from the developer in `production/qa/playtests/` (2026-12-10, 2026-12-15 twice). Each one lists confusion points and pain points and what was changed. For example, the report of 2026-12-15 found the drink guide hard to read, and the answer was the Recipes sheet. Money was hard to read in the pixel font, and sound was missing, so sounds were added.
- **Screenshots kept as proof** for every visible change, in `production/qa/evidence/`, so the look is checked and not only the code.
- **QA plan and sign-off** (`production/qa/qa-plan-sprint-001-2026-12-09.md`, `production/qa/qa-signoff-sprint-001-2026-12-09.md`), a **smoke run** (`production/qa/smoke-2026-12-09.md`) and manual test cases (`production/qa/test-cases/`).
- **Windows checks:** the Windows build is made and started by an automatic machine on GitHub (see "Running and building"). Saving to a read-only folder on Windows still needs a manual check on a real Windows laptop; this was postponed in Sprint 1.
- **Playtests still open.** All recorded playtests were by the developer. A test where someone else plays with no help is listed as not yet done in `production/gate-checks/pre-production-to-production-2026-12-10.md`. It is planned before the expo.

### Other practices

- **Git** with trunk-based development (everything goes to `main`) and Conventional Commits (`feat:`, `fix:`, `docs:` and so on).
- **GitHub Actions** build and test (`.github/workflows/`).
- **Retrospective** after Sprint 1 (`production/retrospectives/retro-sprint-1-2026-12-09.md`).
- **Accessibility target "Basic"**: text contrast of at least 4.5 to 1, no meaning by colour alone, playable with sound off, click targets at least 32 by 32 pixels, and no timing pressure.
- **Two languages from the start.** All text is in keyed files, and the game refuses to start if one language has a key the other lacks.
- **Credits file for sounds** (`assets/audio/CREDITS.md`).
- **Session checkpoint file** (`production/session-state/active.md`) that records the current state of work so a session can resume after an interruption.

The automated test suite currently has **1003 tests**, all passing (`.venv/bin/python -m pytest -q tests`).

---

## Under the hood

This part is for developers. Each subsection starts in plain words and then gives detail.

### Project map

| Path | What is in it |
|---|---|
| `src/main.py` | Starts the window (640x360 canvas, scaled), runs the 60 fps loop, loads data and the save |
| `src/gamedata.py` | Loads and validates all data and text files |
| `src/savefile.py` | Reads and writes the save file |
| `src/drinks.py` | The cup, recipe check, Brew hold |
| `src/orders.py` | The day: customers, orders, swaps, waiting time |
| `src/economy.py` | Money, stock, tips, upgrades, restock |
| `src/progression.py` | Level, unlocks, daily login calendar |
| `src/regulars.py` | Who visits, friendship, story parts |
| `src/game.py` | The coordinator that calls the modules above in order |
| `src/screens.py` | The `App`, title, day, menu, dialogs, event handling |
| `src/hud.py`, `src/shop.py`, `src/title.py` | Drawing of the day screen, shop and title (display only) |
| `src/ui.py` | Buttons, slider, drag and drop, screen stack, art loading |
| `src/audio.py` | Sound cues and the streamed music loop |
| `assets/data/` | Game numbers and content as JSON |
| `assets/text/` | `en.json` and `id.json` |
| `assets/art/`, `assets/audio/`, `assets/fonts/` | Pictures, sounds and music, the Pixelify Sans font |
| `assets/source/` | Working files (not shipped in the exe) |
| `tests/unit/`, `tests/integration/` | 19 unit test files, 7 integration test files |
| `design/` | Game design documents, UX specs, art bible |
| `docs/` | Architecture decisions and engine reference pages |
| `production/` | Epics, sprints, gate checks, QA, playtests, retrospective |
| `.github/workflows/` | CI: tests, and the Windows build |

### Data and text loading

**In plain words.** Almost everything you can tune is in JSON files, and the program checks them carefully when it starts. A typo gives a clear message instead of a mystery crash later.

Files in `assets/data/`:

| File | Content |
|---|---|
| `drinks.json` | Drinks: id, name key, art, price in cents, recipe |
| `ingredients.json` | Ingredients: restock price, stock maximum, optional colour |
| `regulars.json` | Regulars: portrait, favourite drink, story keys, optional origin pair |
| `levels.json` | What each level opens (drinks, upgrades, regulars, origins) |
| `origins.json` | Premium origins: ingredient, restock price, price bonus |
| `upgrades.json` | Upgrades and prices |
| `decorations.json` | Empty list for now |
| `settings.json` | All tuning numbers (see "The math") |

Text is in `assets/text/en.json` and `assets/text/id.json`: one flat object of key to text. Data files never contain player text, only keys such as `drink.latte.name`.

**Validation** (`src/gamedata.py`, `load()`). On start it checks:

- JSON syntax, and that no key is repeated in a file.
- Every item has exactly the required fields: a missing or unknown field is an error.
- Types and ranges: for example prices are whole numbers of 0 or more, `tip_percent` is 1 to 100, `base_hold_ms` is at least 100, and `login_rewards` must have exactly 7 values.
- Ids use lowercase letters, digits and single underscores.
- References exist: a regular's `favorite_drink` must be a real drink, a text key must exist in the text files.
- Levels: each level number is 2 or more and used once, an id is listed in only one level, and a regular never unlocks before their favourite drink.
- The tutorial drink is open from level 1, and no regular has more story parts than `story_thresholds`.
- Both languages have the same keys and the same `{blanks}` in each text.

On a problem, the game shows a "could not load its files" window with the message instead of starting. Examples of messages produced by the code: `regulars.json: 'regular_b': field 'favorite_drink': unknown id 'mocha'` or `keys in one language only: hud.hint_serve`.

**Language switching.** Code never holds player text. It asks `GameData.t(key, lang, **blanks)`. An unknown key returns the key itself, so a gap is visible rather than fatal. `{n}`-style blanks are filled by name (for example `Day {n}`). The language setting is saved. Both languages are checked to match at start, so switching cannot show a missing text.

**Optional ingredient colour.** An ingredient may have a `color` such as `#5A3A24`. If its picture is missing, the shelf shows a tile in that colour with the name on it, and text colour chosen for contrast.

**Art lookup by name.** An art name such as `cup_latte` is found at `assets/art/<prefix>/<name>.png`, with the prefix being the part before the first underscore (`assets/art/cup/cup_latte.png`; see `_art_path` in `src/ui.py`). If the file is missing, the game draws a labelled box (or for some items a shape drawn in code), so the game runs while art is still arriving.

### Saving

**In plain words.** The game saves at safe moments (when a day ends, when you buy something, claim a reward or change a setting). If the file is damaged, the game keeps a copy and starts clean instead of crashing.

Code: `src/savefile.py`; the coordinator `src/game.py` is the only place that triggers saves of game state.

- **Location.** `pygame.system.get_pref_path("VelvetBrew", "VelvetBrew")` plus `save.json`. This is the per-user data folder of the operating system. If that folder cannot be found, the game runs with saving off and shows a notice. (The exact Windows path was not checked on a Windows machine.)
- **Format.** JSON text. Top level: `version` (currently 1), `language`, `sound`, `music_percent`, `sections`. The sections are `economy` (money, total earned, stock, origin stock and choice, upgrades), `progression` (last claim date, calendar step, last announced level), `regulars` (friendship and parts seen per regular) and `orders` (the day number).
- **What triggers a save.** Day end, each shop purchase or restock, origin choice, a login claim, New game, and each language, music volume or effects volume change (the slider saves when you release it). A day in progress is never saved.
- **Safe write.** The file is first written to `save.json.tmp`, flushed and synced to disk, then moved over `save.json` with `os.replace`, so a crash during writing cannot leave a half-written save.
- **Validation on load.** The file must be a JSON object with a known version. Each section is checked by its owner module: wrong types and negative numbers are rejected, unknown ids are dropped, stock is cut to its maximum, and a locked origin falls back to house.
- **Broken file.** If the whole file cannot be read, it is moved to `save.backup.json`, a new game starts and the notice "Your save could not be read. A backup was kept and a new game started." appears.
- **Part reset.** If only some parts are bad, those parts return to their starting values, the good parts are kept, a copy of the original file is written to `save.backup.json` and the notice "Part of your save could not be read. A backup was kept." appears.
- **Old saves.** A missing field takes its default. For example a save without `music_percent` gets 40 from `settings.json`, with no notice.
- **When a disk is not writable.** If the backup cannot be written, saving is switched off for the session with "Saving is off until you close the game." If a normal write fails, the notice "The game could not be saved." appears and play continues. A manual test for a read-only folder on Windows is still open.
- **Smoke runs** (`--frames N`) use no save file at all.

### The math

All numbers come from `assets/data/settings.json` and the data files. Money is stored in whole cents (450 is shown as $4.50). `//` means division rounded down.

Key settings: `customers_per_day` 8, `starting_money` 2000, `tip_percent` 20, `tip_floor_percent` 25, `tip_grace_seconds` 30, `tip_fall_seconds` 60, `tip_jar_percent` 125, `storage_percent` 150, `machine_percent` 50, `base_hold_ms` 2000, `brew_drain_ms` 300, `level_first_goal` 2500, `level_goal_growth` 500, `free_refill_drinks` 3, `regular_slots` [3, 6], `story_thresholds` [1, 3, 5], `login_rewards` [200, 200, 300, 300, 400, 400, 1000].

**Price with origins** (`progression.drink_price`). Price is the drink's base price plus the `price_bonus` of each chosen origin, once per ingredient whatever the quantity.
Example: a latte is 450. With Gayo coffee (+80) and Lembang milk (+60) it sells for 450 + 80 + 60 = 590 ($5.90).

**Tip** (`economy.Economy.tip`).

```
over    = wait_seconds - tip_grace_seconds
percent = 100                                              if over <= 0
          max(tip_floor_percent, 100 - over*100 // tip_fall_seconds)   otherwise
jar     = tip_jar_percent if the tip jar is owned, else 100
tip     = price * tip_percent * percent * jar // 1000000
```

Example: americano (300), no jar. Served after 30 seconds: 300 * 20 * 100 * 100 // 1000000 = 60 ($0.60). After 60 seconds: over is 30, percent is 100 - 50 = 50, tip is 30. After 120 seconds: percent would be negative, so the floor 25 applies, tip is 15. With the tip jar, the first case becomes 300 * 20 * 100 * 125 // 1000000 = 75. The first customer of day 1 counts as 0 seconds. Waiting time excludes paused time. A correct serve pays price + tip, which also counts toward total earned.

**Brew hold** (`economy.hold_ms`, `drinks.Cup`). The hold needs `base_hold_ms` = 2000 ms. With the faster machine: 2000 * 50 // 100 = 1000 ms. The bar shows `min(100, held_ms * 100 // hold_ms)`; holding 500 ms on a normal machine shows 25. After an early release the bar slides back by `dt_ms * hold_ms // brew_drain_ms` per frame, so a full bar empties in about 300 ms.

**Friendship and story** (`regulars.py`). Each correct serve to a regular adds 1. Parts unlocked = number of `story_thresholds` that are at most the friendship, limited by the regular's number of story parts. With friendship 3 and 1 part seen, 2 parts are unlocked, so part 2 is shown. A regular's slot on day `d`: with `visits = min(usable slots, unlocked regulars)`, the j-th slot gets regular number `((d - 1) * visits + j) mod regular_count`. With three regulars and slots 3 and 6, day 1 is the first two regulars, day 2 is the third and the first.

**Level goals** (`progression.goal`).

```
goal(n) = level_first_goal*(n-1) + level_goal_growth*(n-1)*(n-2)//2
```

goal(2) = 2500, goal(3) = 5000 + 500 = 5500, goal(4) = 7500 + 1500 = 9000, goal(5) = 13000, goal(6) = 17500 cents. The level is the highest `n` with `goal(n) <= total earned`. The level bar shows `(total - goal(level)) * 100 // (goal(level+1) - goal(level))`. Example: total 6000 is level 3 and the bar is (6000 - 5500) * 100 // 3500 = 14. Spending does not lower this, since it uses total earned. What each level unlocks is in `assets/data/levels.json`.

**Login calendar.** `claim(today)` is allowed if the saved last claim date differs from today. It pays `login_rewards[step]` and sets `step = (step + 1) mod 7`. Rewards are 200, 200, 300, 300, 400, 400 and 1000 cents. The date comes from the computer's clock, so changing the clock can claim again (this is accepted in the design). Rewards add to money only, not total earned.

**Stock, restock and storage.** Every ingredient starts full at `stock_max` 20; premium origins start at 0. Restock buys one unit at the chosen source's price (for example coffee 50, Gayo 90). Refill all costs the sum of `(max - units) * price`. Example: milk at 5 of 20 costs 15 * 40 = 600. Bigger storage multiplies the maximum: 20 * 150 // 100 = 30. Purchases are refused during a day. Upgrade prices: faster machine 4500, bigger storage 4000, tip jar 2500.

**Free refill.** At day start, if no unlocked drink can be completed with the money held, the cheapest drink gets house stock raised to `min(max, qty * free_refill_drinks)` per ingredient. For an americano that is 3 coffee and 3 water. Money does not change.

### Architecture

**In plain words.** The rules of the game (what a drink is, how tips work) do not know about the screen. A coordinator calls the rules in a fixed order and hands back a list of "things that happened". The screens turn that list into pictures and sounds. Because of this, nearly everything can be tested without opening a window.

Decisions are recorded in `docs/architecture/adr-0001-python-pygame-ce.md` through `adr-0004-audio-playback.md`.

```
 main.py  ->  screens.App  ->  game.Game  ->  drinks / orders / economy / progression / regulars
                  |                |
                  |                +-> savefile.SaveStore (reads gamedata, owns the save)
                  +-> hud / shop / title (draw only), ui (widgets), audio
```

- **App and screen stack** (`screens.App`, `ui.Stack`). The App holds the language, the save store and a stack of layers: the base screen (title, day or shop) with overlays pushed on top (menu, confirmation, notice, story, recipes). Only the top layer gets input, and a pausing overlay pauses the day.
- **Game coordinator** (`src/game.py`). `Game` owns Day, the Cup, Economy, Progression and Regulars. It does not import pygame, does not read a clock (time arrives as milliseconds, dates as arguments) and takes its random source as an argument, so tests are repeatable. It holds no rules of its own: it passes values between modules. Only it triggers saves.
- **Events.** Every state-changing call returns a list of small frozen records: `Served`, `Paid`, `UnitAdded`, `CustomerArrived`, `Brewed`, `FriendshipGrew`, `StoryDue`, `DayStarted`, `DayEnded`, `LoginClaimed` and others. `App.apply` passes each one to `App.emit(name, **payload)`, which logs it, plays a sound cue if sound is on, and then updates what is on screen. Screens also emit events of their own (`restock`, `origin`, `brew_start`).
- **Sound cues.** A table maps event names to cue files (`UnitAdded` to `pour`, `DayEnded` to `day_end`, and so on). `Audio` queues cues with a small gap between them, and is silent if a file or the audio device is missing. Music is streamed from `music.ogg`, scaled by the Music slider and turned down while a story is open.
- **Testing.** pytest, 1003 tests. Rules modules are tested directly with plain values. Tests are deterministic (no unseeded randomness or real clock). CI sets `SDL_VIDEODRIVER=dummy` and `SDL_AUDIODRIVER=dummy` so screens can be built with no display or sound card.
- **Windows build** (`.github/workflows/build-windows.yml`). On every push to `main` (and pull requests) a Windows runner installs the pinned packages, runs all tests, packages `src/main.py` with PyInstaller as one file (`--onefile --windowed`, name `VelvetBrew`, bundling `assets/data`, `assets/text`, `assets/fonts`, `assets/art` and `assets/audio`), starts the built exe with `--frames 30` and fails if it does not exit cleanly, then uploads `VelvetBrew.exe` as the artifact `VelvetBrew-windows`. A second workflow (`tests.yml`) runs the tests on Linux.

---

## Running and building

**From source** (Python 3.12):

```
python3.12 -m venv .venv
.venv/bin/pip install -r requirements-dev.txt
.venv/bin/python src/main.py
```

(On Windows use `.venv\Scripts\python`.) Useful options: `--frames 30` runs 30 frames and exits (a smoke test, no save is used) and `--screenshot out.png` saves the last frame.

**Run the tests:**

```
.venv/bin/python -m pytest -q tests
```

**Windows exe.** PyInstaller cannot build a Windows exe from a Mac, so the exe comes from the GitHub Actions workflow "Build Windows": open the workflow run and download the `VelvetBrew-windows` artifact. The same options are in `VelvetBrew.spec` for building on a Windows machine.

**"Windows protected your PC".** The exe is not code-signed, so Windows SmartScreen may warn when it is first opened. Choose "More info", then "Run anyway". Tell visitors and team members about this before the expo.

**Saves** are written to the per-user data folder of the operating system (see "Saving"). To start fresh, use Menu, then New game, or delete `save.json` there.

**Demo key.** On the title screen, F9 makes the next daily reward claimable again. It is a hidden key for demos.

---

## Credits and licences

- **Font:** Pixelify Sans, under the SIL Open Font License. See `assets/fonts/OFL.txt`.
- **Sounds and music:** each file was either created by the team or is a non-copyright version found by the team. See `assets/audio/CREDITS.md`.
- **Pixel art and pictures:** created by the team, or non-copyright versions found by the team.
- **Library:** pygame-ce 2.5.8, packaged with PyInstaller 6.22.3.
