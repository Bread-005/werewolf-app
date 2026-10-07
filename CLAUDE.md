# Werewolf App

A browser-based game moderator for "One Night Ultimate Werewolf" and its expansions. The app guides players through the night phase automatically: it announces each role in order, plays audio instructions, runs countdown timers, and handles special mechanics — no human moderator needed.

## Technology

Vanilla HTML, CSS, and JavaScript — no build tool, no framework, no package manager. The app uses ES modules (`type="module"`) and runs entirely in the browser. State is persisted in `localStorage` under the key `werewolf-app`.

Because ES modules require HTTP, open the app via a local server (e.g. `python3 -m http.server`) rather than directly as a `file://` URL.

## File Structure

```
index.html          Entry point and DOM structure
index.js            Core logic: role selection, night phase loop, voting timer
doppelganger.js     Doppelganger special mechanics (verbose text, extra wake-up)
cow.js              Cow interaction during Alien/Werewolf phases
leader.js           Leader action: reveals Werewolf and Alien factions
settings.html/js    Global settings: action time, voting time, role-specific links
role_settings.html  Per-role random action probability editor
role_settings.js    Logic for the probability editor
roles.json          Role definitions with edition and metadata
phases.json         Night phase order, instruction texts, and random action configs
images/             One PNG per role (filename: lowercase role name, spaces → _)
voices/             MP3 audio files organised per role and phase
```

## Data Model

All state lives in `localStorage` as a single JSON object:

| Key | Type | Description |
|-----|------|-------------|
| `activatedRoles` | `Role[]` | Roles selected for the current game |
| `enabledEditions` | `string[]` | Editions whose roles are shown in the grid |
| `actionTime` | `number` | Seconds given per night action (1–10) |
| `votingTime` | `number` | Seconds for the discussion phase (1–600) |
| `currentSettingRole` | `string` | Navigation bridge to `role_settings.html` |
| `alienRandomActionChances` | `object` | Weights for alien random actions |
| `psychicRandomActionChances` | `object` | Weights for psychic random actions |
| `morticianRandomActionChances` | `object` | Weights for mortician random actions |

A `Role` object comes directly from `roles.json`. Roles with the same name (e.g. two Werewolves) are distinguished by an `id` field (`werewolf1`, `werewolf2`, etc.).

## Game Flow

1. **Role selection** — `index.js` renders a card grid filtered by `enabledEditions`. Clicking a card toggles it in `activatedRoles`.
2. **Start** — `index.js` loads `phases.json` and filters it: only phases whose `name` matches an activated role (plus always-present transitions like `all_sleep`) are kept. The filtered list is iterated in the fixed order defined in `phases.json`.
3. **Night phase loop** — for each phase:
   - Display the role image and a wake-up text.
   - Play the wake-up audio (`voices/<role>/<role>.mp3`).
   - Read the instruction text and play `voices/<role>/text.mp3`.
   - Run `waitCycle()` — a countdown from `actionTime` seconds.
   - Execute special mechanics if applicable (see below).
   - Play the close-eyes audio and wait for the next phase.
4. **Voting** — after all phases, a countdown from `votingTime` runs. At zero, the app plays the voting sequence and reloads.

## Special Mechanics

### Random Actions (Alien, Psychic, Mortician)
Some roles pick an instruction randomly each game. The probability of each option is controlled by the corresponding `*RandomActionChances` object. Options are added to a pool once per weight unit, then shuffled. The `alien` action has additional special handling: `timer` halves the voting time, and `view` draws a random card target from `viewOptions`.

### Doppelganger (`doppelganger.js`)
- **Verbose text**: if any "verbose roles" (Sentinel, Alphawolf, Robber, etc.) are in play, the app tells the Doppelganger which role actions to copy.
- **Extra wake-up**: after every phase that has a `doppelganger` key in `phases.json`, the Doppelganger is woken again to perform that phase's action.

### Cow (`cow.js`)
During the Alien and Werewolf phases, if the Cow role is active, the Cow stretches out a fist and the faction members tap it if seated adjacent.

### Leader (`leader.js`)
The Leader phase reveals factions by asking Werewolves and Aliens to raise thumbs, with additional cues for Alphawolf, Synthetic Alien, Groob, and Zerb.

## Adding a New Role

1. Add an entry to `roles.json` with `name`, `germanName`, and `edition`.
2. Ask between which roles the role should be placed. (It is based on wake up order).
3. If that role has "mark" in their ability text add the attribute "mark" and their value true.
4. Add an entry to `phases.json` at the correct position in the night order with `name`, `text`, and any optional fields (`isMultiple`, `secondText`, `randomActions`, `doppelganger`, etc.).
5. Tell me to add an image in the images directory.
6. Tell me to create a directory with the roles name in voices. Then tell me to add the .mp3 files "<roleName>.mp3" and "text.mp3" in there.
7. Think about what else the role code wise needs.

## Editions

| Edition      | German label |
|--------------|--------------|
| `Werewolves` | Werwölfe     |
| `Daybreak`   | Morgengrauen |
| `Vampires`   | Vampire      |
| `Aliens`     | Aliens       |
| `Bonus Pack` | Bonus Pack   |

The `minion` phase is suppressed when no wolf role is active. The `apprentice_tanner` phase requires the Tanner role. Groob and Zerb together trigger an extra joint-wake segment inside the Alien phase.

