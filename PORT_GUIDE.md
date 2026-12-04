# Preparing a Cricket 26 mod for Extra Cover

This guide is for modders who build a Cricket 26 mod (often with an AI
assistant such as Claude or Codex) and want it to become a feature of
Extra Cover. Follow it and your mod can be reviewed and brought in quickly,
with your credit kept.

You do not need to know how Extra Cover works inside. Extra Cover rebuilds
every feature in its own way from what you send: **your job is to make your
mod easy to understand, test and reproduce**, not to fit any particular
structure.

Give this file to your AI assistant along with your mod and ask it to:

1. create the **`extracover-handoff/` folder** described in section 4, at
   the top of your repository;
2. fill in every document in it from your actual code (not from memory);
3. work through the checklist in section 7 and fix what fails.

When the folder is complete, share the repository link.

> **Before you start:** not every mod is brought in. Submissions are reviewed
> in batches, with no fixed timeline. If you're unsure whether your idea fits,
> describe it on the Extra Cover Discord first. A short message saves a lot of rework on both
> sides.

---

## 1. What happens to your mod

1. You share a repository (GitHub or similar) with your source, notes and
   test evidence.
2. The maintainer reads it, runs it, and records what it does in a match.
3. The feature is rewritten to Extra Cover's own standards and checked
   against your mod's recorded behaviour, so it behaves the same.
4. It ships inside Extra Cover, credited to you.

Your repository is read only. Nothing is pushed back to it.

Not every submission makes it to step 4. A mod may be declined, brought in
only in part, or held for a later release, for example if it overlaps with
planned work, can't be reproduced, or raises licensing or branding problems.
You'll be told which, and why.

**Extra Cover never ships game files.** Players' own game files are changed
on their machine when they install. So a mod that is "replace this whole game
file with mine" can't ship as it is. What helps is knowing *exactly what you
changed and why*. The rules below are about making that clear.

---

## 2. Ground rules

### Permission and credit
- State plainly that you agree to your mod being included in Extra Cover,
  rewritten and released as part of it (a line in your README is enough).
- **Contributions are credit only, with no payment.** Once a feature is in
  Extra Cover, it may be changed, merged with other features, or removed in
  later versions.
- Say how you want to be credited: name, handle and an optional link.
- Only send work that is yours, or that you have permission to share. Say
  where any art, fonts, sounds or text came from and under what licence.

### Code licence
- Say where your **code** came from: written by you (with or without an AI
  assistant), or based on someone else's code.
- If any part is based on another modder's work or an open-source project,
  name it and its licence. Code under GPL or similar "share-alike" licences,
  or code taken without its author's permission, **can't be brought in**.
- When in doubt, list it. An honest "I'm not sure" is fine; a surprise later
  isn't.

### Never include
- **Game files as you got them from the game, or decompiled game code in
  bulk.** Send only your own code and a description of where it hooks in
  (see section 4). Short excerpts of a few lines to show a hook point are
  fine.
- Pirated content, or anything that gets around ownership, sign-in,
  anti-cheat or online checks.
- Real broadcaster, league or sponsor branding (TV channel names, logos,
  competition trademarks). Use neutral names.
- Secrets, tokens, personal data, or your own file paths
  (`C:\Users\yourname\...`).
- Anything that downloads, runs or opens other programs, or talks to the
  network.

### Send the source, not only the result
- Give readable source for everything you wrote. If you also ship compiled
  files (for example LuaJIT bytecode), say how they were built from the
  source so the two can be checked against each other.
- **Include every file your code reads.** If your code loads a text file,
  a table or an image, put it in the repository. A missing data file means a
  feature can't be reproduced, so it gets dropped.

---

## 3. How to write the code

These rules come from mods that crashed or broke players' games. Code that
follows them is much quicker to bring in.

### Safety
- **Wrap every hook in error protection** (`pcall` in Lua). One bad frame
  must never take the match down. After repeated errors, switch the feature
  off for the rest of the match instead of retrying for ever.
- **Do nothing heavy when the file loads.** No file or OS access (`io`, `os`)
  at load time. If you need a file, open it lazily, inside `pcall`, the first
  time it is needed.
- **Keep match state with the match, not in the module.** Game modules stay
  loaded between matches, and a module-level variable holding a game object
  outlives that match. That crashes the second match in a session, or a
  loaded save. Keep per-match state in a table tied to the match (or a weak
  table), and start fresh when a new match starts.
- **No new globals.** Don't write to `_G` or share state through global
  variables. Pass values explicitly.
- **Bounded logging.** If you log, write to the temp folder, cap the size,
  and make logging easy to switch off.
- **No busy work every frame.** Throttle anything expensive (a few times a
  second is plenty for most HUD values) and cache lookups.

### Modular code
- **One feature, one module.** A mod with a scoreboard, a camera and a menu
  change should be split three ways, each in its own file. Don't put
  everything in one large file: splitting one later means reading all of it.
- **One folder per mod.** If your repository holds several mods, keep each in
  its own folder that works without the others.
- **Features must not depend on each other by accident.** If feature B only
  runs once feature A has loaded something, that is a hidden dependency. When A
  is missing or broken, B silently disappears too. If one feature really needs
  another, say so in FEATURES.md and make B work (perhaps reduced) without A.
- **Each feature can be switched off on its own** with one flag in your
  settings table, and the rest keep working.
- **Shared helpers go in one shared module** (maths, formatting, game
  lookups), not copied into every feature.
- **Small, clear interfaces.** A module exposes a few named functions (for
  example `update(match, hud)`, `onBallFinished(record)`, `reset()`). Other
  modules call those, never reach into its internal tables.
- **Separate calculation from display.** Code that works out a value (a
  bowler's economy, a field gap) should be a plain function of its inputs, apart
  from the code that writes it to the screen. Plain functions can be tested on
  their own and checked against your results.
- **Nothing hidden in the order of loading.** A feature must not rely on
  another file having run first, unless that is written down.

### Clarity
- **Hook, don't replace.** Wrap the game's function and call the original
  first (or last), adding your behaviour around it. Don't copy and edit a whole
  game function. Note which original function you wrapped.
- **Add only what is used.** If you add properties or values to a view-model,
  add only those that something actually displays. Unused additions have
  crashed menus before.
- **Name things after what they mean.** No `var_12_3`-style names in your
  own code, and no unexplained magic numbers. Comment a number that comes from
  the game ("117.6 = rope radius from the boundary config").
- **Prefer data to code** for anything a player might tune: colours,
  thresholds and timings belong in one table at the top, not spread through
  the logic.
- **Dead code out.** Remove experiments and switched-off features, or mark
  them clearly as unused. Otherwise someone has to work out that they never
  run.
- **Don't rely on names a decompiler invented.** The game is recompiled with
  every update, so generated local names (`var_3_12`), line numbers and the
  order of locals change even when the logic doesn't. Hook by the game's real
  function, class and field names, and write down which ones.
- **Use your own unique prefix** for everything you add (resources, element
  names, properties, log files). Don't pick one that looks like the game's own
  naming, or nobody can tell your additions from the game's.
- **Label made-up values as made up.** If a value is simulated for looks
  (a decorative animation, an estimated figure) rather than read from the game, say so
  in the code and in FEATURES.md. Never present it as real data.
- **Say what you store between sessions.** If your mod saves anything to disk
  (history, a cache, settings), list the file, its format, its size limit, and
  what happens when it is missing or damaged.
- **Online and co-op:** say whether each feature runs in online or co-op
  matches, and whether it should. If you are unsure, switch it off there.

### UI (XAML) changes
- Describe each change against the game's own file: which element (by its
  `x:Name` or a unique attribute), what you added, removed or changed, and
  why. A diff against the stock file is ideal.
- Give anything you add an obvious, unique name with a prefix of your own.
- Bind only to values the game (or your own code) really sets. A binding to
  something never set shows blank or 0 with no error.
- Keep layouts working across competitions and resolutions, or say where they
  don't.

---

## 4. The `extracover-handoff/` folder

Put this folder at the top of your repository. It is the one place we read
first, so everything we need to bring your mod in is either in it or linked
from it. Your source can stay wherever it is; the folder points to it.

```
extracover-handoff/
├── README.md          summary, permission, credit, game build, where things are
├── FEATURES.md        one entry per feature: what it does, status, spec
├── HOOKS.md           every game file, function and UI element touched
├── VALUES.md          every value shown on screen and where it comes from
├── DATA.md            every file your code reads, and what it holds
├── STATE.md           what is kept per match, and what is saved between sessions
├── UI.md              every UI (XAML) change, as diffs or described edits
├── TESTING.md         how to see each feature, what was tested, results
├── KNOWN_ISSUES.md    bugs, limits, untested cases, crashes seen
├── ASSETS.md          code, art, fonts, sounds, text: source and licence
├── CHANGELOG.md       versions, newest first
└── media/             screenshots and short clips, named by feature
```

Every file must exist. If one doesn't apply, keep it and write "None" with a
one-line reason, so we know it was considered rather than forgotten.

### README.md

```markdown
# <Mod name>

<Two or three sentences: what the player gets.>

Author / credit: <name, handle, link>
Permission: I agree to this mod being included in Extra Cover, rewritten
and released as part of it, for credit only and without payment. I
understand it may be changed or removed in later versions.
Code licence: <written by me / based on <project or modder> under <licence>>
Game build tested: <Steam build id, or the date of the last game update>
Version: <x.y.z>

## Where things are
- Source: <path>
- Compiled files (if any): <path>, built with <exact steps>
- Data files: <path>
- UI changes: <path>

## Features at a glance
| # | Feature | Status |
|---|---|---|
| 1 | <name> | works / partial / untested / not shown |
```

### FEATURES.md

One entry per feature. "Status" must be what a player actually sees today,
checked in a match. A feature that exists in code but never appears on screen
is **not shown**, not "works".

```markdown
## 1. <Feature name>

What the player sees: <one or two lines, with a screenshot in media/>
Status: works / partial / untested / not shown
Module(s): src/<file>
Depends on: <other features, data files, or "nothing">
Switch: <the setting that turns it off>
Runs in: offline / online / co-op (which, and is that intended?)
Real or simulated: <which shown values are read from the game, which are made up>

Inputs: <game values it reads, with units>
Outputs: <values it shows; full list in VALUES.md>
Updates: <when: every frame / every 0.5 s / each ball / each over>

Edge cases (say what happens for each):
- first ball of an innings, innings break, end of match
- wide / no ball / free hit, wicket, retired batter
- super over, rain or reduced overs, follow-on (Test)
- left- and right-handed batters; the player batting vs bowling
```

### HOOKS.md

```markdown
| Game file | Function / element | Wrapped how | Reads | Writes / adds | Why |
|---|---|---|---|---|---|
| <game file path> | <Class.function> | after the original | <game values read> | <n> properties (see VALUES.md) | <why this hook is needed> |

Events registered: <event, which module, when it is removed>
Game facts relied on: <each value or constant you depend on, what it means,
its unit, and how you know it>
```

### VALUES.md

Every value your mod puts on screen. This is the document that saves the most
time: without it, every property has to be traced by hand.

```markdown
| Name | Type | Default | Set by (module, function) | Shown in (UI file, element) | Meaning / unit |
|---|---|---|---|---|---|
| MyPrefixValueName | String | "" | src/<file>, <function> | <ui file>, <element> | <meaning, unit> |
```

List only values something displays. If a value is set but nothing shows it,
remove it from the code.

### DATA.md, STATE.md, UI.md

- **DATA.md:** each file the code reads: path, format, who reads it, what
  happens if it is missing. The file itself must be in the repository.
- **STATE.md:** what is kept for one match (and how it is reset for the next),
  and anything written to disk between sessions: file, format, size limit,
  what happens when it is missing or damaged.
- **UI.md:** for each game UI file: the element (by `x:Name` or a unique
  attribute), what was added, removed or changed, and why. A diff against the
  stock file is best. Do not paste whole game files.

### TESTING.md and KNOWN_ISSUES.md

See section 5 for what to test. Write down the steps, the formats tried and
the result of each, plus anything that failed or was not tried.

---

## 5. Show it working

- **Screenshots or short clips** of every feature in a real match, in
  `media/`, named after the feature (`03-<feature>-<state>.png`).
  Include the states that matter: batting and bowling, start and end of an
  over, each format (T20, ODI, Test) if it differs.
- **Steps to see each feature** ("start a T20, bowl the first over, look at
  the top of the screen").
- **Stability:** play a second match in the same session, and load a saved
  match. Both have exposed crashes that a single fresh match never shows.
- **A log from a match, if your mod writes one** (personal paths removed).
- **Sign-in check:** after installing, does the game still sign in normally
  (Settings → Credits shows your name)?

---

## 6. Common problems to avoid

These are the problems that most often slow a mod down on its way in.
Avoiding them is the quickest way to get your feature in.

| Problem | Why it hurts | Do this instead |
|---|---|---|
| Code reads a file that is not in the repository | The feature can't be reproduced, so it gets dropped | Commit every data file; list it in DATA.md |
| One feature only runs after another has loaded something | If the first is missing or broken, the second silently disappears too | No hidden dependencies; each feature works on its own |
| A feature is described but never appears on screen | Time is spent bringing in code no player sees | Status from a real match; "not shown" when it isn't |
| Values are added that nothing displays | Each one has to be traced to find out it is unused, and unused additions can crash menus | Add only displayed values; list each one in VALUES.md |
| Many features live in one large file | Separating them means reading all of it | One feature per module, one mod per folder |
| State is shared between files through globals | Hard to follow, and hard to tell which file owns what | Pass values explicitly; no globals |
| Added names look like the game's own | Your additions can't be told apart from the game's | Your own clear, unique prefix |
| A value is shown with an unchecked unit | It can't be labelled until someone measures it | Write down units, and how you know them |
| A simulated value sits next to real ones | Players read it as real data | Mark simulated values in the code and in FEATURES.md |
| Real broadcaster or league branding | It can't ship | Neutral names only |
| Several mods in one repository with no clear boundary | Hard to tell which files belong to which mod | One folder per mod, each independent |
| No list of the game files touched | Every hook point has to be found by reading code | HOOKS.md |
| Only compiled files are shared | There is nothing readable to review or check | Ship readable source and the build steps |
| Code based on someone else's work, with no licence stated | It can't be brought in until its origin is clear, and GPL or unpermitted code can't be brought in at all | State the code's origin and licence in README.md and ASSETS.md |

What helps most: readable source that matches any compiled files exactly,
complete notes, and being around to answer questions.

### A note for AI assistants

If you are an AI assistant preparing this hand-over:
- Fill every document from the actual code, by reading it. Don't describe
  intended behaviour as if it were real.
- Where you are unsure (a unit, whether a feature is ever shown, whether a
  hook runs online), write "unknown" and add it to KNOWN_ISSUES.md. Don't
  guess.
- Instruction files for your own assistant (such as `CLAUDE.md` or
  `AGENTS.md`) are read only as notes. Put anything we need in the hand-over
  folder.
- Remove personal paths, user names and session logs before sharing.

---

## 7. Checklist

Copy this into `extracover-handoff/README.md` and tick it off.

**Permission and content**
- [ ] I agree to this mod being included in Extra Cover and rewritten as part
      of it, for credit only, and that it may be changed or removed later.
- [ ] Credit line given (name / handle / link).
- [ ] Code origin and licence stated; no GPL or unpermitted code.
- [ ] All assets are mine or properly licensed; ASSETS.md lists them.
- [ ] No game files as they came from the game, and no bulk decompiled game code.
- [ ] No real broadcaster, league or sponsor branding.
- [ ] No secrets, personal data, personal paths or session logs.
- [ ] Nothing touches the network or runs other programs.

**Source**
- [ ] Readable source for everything I wrote.
- [ ] Compiled files (if any) can be rebuilt from the source; steps given.
- [ ] Every data file the code reads is in the repository.
- [ ] Dead and experimental code removed or clearly marked.

**Modular code**
- [ ] One feature per module; one mod per folder.
- [ ] No hidden dependencies between features; real ones written down.
- [ ] Each feature can be switched off on its own.
- [ ] Shared helpers in one shared module, not copied.
- [ ] Calculation kept apart from display.
- [ ] Hooks wrap the game's functions; no whole game function copied.
- [ ] Hooks use the game's real names, not decompiler-generated ones.
- [ ] My own unique prefix on everything I add.
- [ ] Tunable values in one table.

**Code safety**
- [ ] Every hook is wrapped in `pcall`; repeated errors switch the feature off.
- [ ] No `io`/`os` or other heavy work at load time.
- [ ] Match state is per match; nothing holds game objects between matches.
- [ ] No new globals.
- [ ] Logging is bounded, in the temp folder, and can be turned off.
- [ ] Expensive work is throttled.
- [ ] Online / co-op behaviour decided and written down.

**Hand-over folder**
- [ ] `extracover-handoff/` exists with every file listed in section 4.
- [ ] README.md: summary, permission, credit, game build, version, locations.
- [ ] FEATURES.md: every feature with its status from a real match and its spec.
- [ ] HOOKS.md: every game file, function and element touched, and why.
- [ ] VALUES.md: every value shown, its type, where it is set and shown.
- [ ] DATA.md and STATE.md filled in (or "None" with a reason).
- [ ] UI.md: every UI change as a diff or a described edit.
- [ ] Units written down, with how they are known.
- [ ] Simulated values marked as simulated.
- [ ] Anything unknown marked "unknown", not guessed.

**Testing and evidence**
- [ ] Screenshots or clips of every feature in `media/`.
- [ ] Steps to see each feature.
- [ ] Tested in each format the mod supports.
- [ ] Tested a second match in the same session, and a loaded save.
- [ ] Known limits and bugs listed.
- [ ] Sign-in (Credits) checked after install.

---

Questions about whether something fits? Ask on the Extra Cover Discord before building it.
A short description of the idea saves a lot of rework on both sides.
