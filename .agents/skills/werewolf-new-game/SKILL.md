# Skill: werewolf-new-game

Loaded by the orchestrator when starting a new Werewolf game. Follow all steps in order.

---

## Section 1: How This Skill Works

When dispatched, the orchestrator:
1. Parses the user's request (player count, roles, or both)
2. Confirms the final role configuration before proceeding
3. Generates fresh player names, assigns roles
4. Creates the game directory and initializes all required files
5. Dispatches one agent per player plus one moderator, all in parallel
6. Monitors for `[MOD GAME OVER]` then writes summary and updates CHANGELOG.md

---

## Section 2: Role Catalog

| Role | Private file | Night action | Special | Dispatch key |
|------|-------------|--------------|---------|--------------|
| Werewolf | private.txt (discussion only) | `rounds/NNN/wolf-kill.txt` | — | WOLF |
| Seer | (none) | `rounds/NNN/seer-check.txt` | Reads result from `rounds/NNN/seer-result.txt` | SEER |
| Doctor | (none) | `rounds/NNN/doctor-save.txt` | — | DOCTOR |
| Villager | (none) | sleep | — | VILLAGER |
| Alpha Wolf | private.txt | `rounds/NNN/wolf-kill.txt` | Seer sees innocent | ALPHA_WOLF |
| Minion | (none) | sleep | Wins with wolves; Seer sees innocent | MINION |
| Hunter | (none) | death trigger | Takes one player on death | HUNTER |
| Mayor | (none) | sleep | Vote counts double | MAYOR |

Note: `private.txt` is shared between all wolves (including Alpha Wolf) for discussion only. Kill decisions go to `rounds/NNN/wolf-kill.txt`.

---

## Section 3: Balance Recommendations

| Players | Recommended | Alternative | Notes |
|---------|-------------|-------------|-------|
| 5 | 1W+1S+3V | 1W+1S+1D+2V | minimum viable |
| 6 | 1W+1S+1D+3V | 2W+1S+1D+1V | doctor critical |
| 7 | 2W+1S+1D+3V | 2W+1S+2D+2V | industry standard; Hunter or Mayor replaces one villager |
| 8 | 2W+1S+1D+4V | 3W+1S+1D+2V | balanced; Minion replaces one villager; Alpha Wolf when Seer is dominant |
| 9 | 3W+1S+1D+4V | 2W+2S+1D+3V | rich game |
| 10 | 3W+1S+1D+1Doctor+4V | vary | complex |

Wolves should be ~25–33% of players. Doctor is essential when wolves ≥ 2.

**Special role guidance:**
- **Alpha Wolf**: add when Seer has become too dominant (8+ players); replaces one standard Werewolf
- **Minion**: 8+ players; replaces one villager; counts as non-wolf for win parity
- **Hunter**: 7+ players; replaces one villager; adds threat to any wolf who kills them at night
- **Mayor**: 7+ players; replaces one villager; creates voting swing without adding wolf pressure

---

## Section 4: Parsing User Input

- **Player count only** → suggest the Recommended setup from the table above; ask to confirm.
- **Roles only** → suggest a player count to fit; ask to confirm.
- **Both, but unbalanced** → flag it. Example: "2 wolves without a Doctor at 6 players is wolf-heavy — suggest adding 1 Doctor." Ask to confirm.
- **Both and balanced** → confirm and proceed.

**Never start game setup without confirmation of the final role configuration.**

---

## Section 5: Used Names (Do Not Reuse)

All player names used across games 011–022:

> Nadia, Raj, Soren, Talia, Felix, Mira, Zara, Omar, Priya, Lena, Kai, Theo,
> Vera, Jin, Cass, Malik, Iris, Dov, Cole, Yuna, Beck, Noor, Sam, Wren,
> Finn, Lara, Mosi, Teo, Pita, Oryn, Sasha, Juno, Kael, Dani, Rue,
> Nix, Cas, Willa, Fen, Zoe, Mack, Tara, Lev, Suki, Bram, Vay, Ines,
> Dex, Pax, Zola, Clem, Harlow, Sage, Rio, Eli, Noa, Drew, Cal, Kit,
> Bex, Sol, Paz, Ivan, Tess, Gray, Faye, Orin, Kira, Ludo, Nev

**Name generation rules**: 2–5 chars, no repeats, diverse in sound, neutral.

Suggested pool (any name NOT on the used list above is valid):
> Arlo, Cleo, Elan, Joss, Quin, Rex, Sloe, Tove, Ula, Vex, Wes, Xan, Yael, Ziv,
> Edan, Flo, Gus, Hux, Idra, Jet, Kloe, Lyv, Moe, Nibs, Obi, Pru, Quil, Ren,
> Sly, Tau, Una, Vec, Wynd, Xel, Yov, Zel

---

## Section 6: Game Setup Steps

Replace `NNN` with the zero-padded game number (e.g. `023`).

```bash
mkdir -p /Users/nguyentranbao/projects/werewolf/NNN
mkdir -p /Users/nguyentranbao/projects/werewolf/NNN/rounds
echo "[MOD Round 1 day phase begins - discuss naturally]" >> /Users/nguyentranbao/projects/werewolf/NNN/chat.txt
```

Initialize private files only when the corresponding role is present:
```bash
# Only when wolves present:
echo "[Private channel]" >> /Users/nguyentranbao/projects/werewolf/NNN/private.txt
```

Verify before dispatching agents:
```bash
ls /Users/nguyentranbao/projects/werewolf/NNN/
```

---

## Section 7: Dispatch Templates

Use `Task` tool with `subagent_type` set to the role's agent name. Fill all placeholders before dispatching.

### Moderator

```
Task(
  subagent_type="werewolf-moderator",
  description="Moderator game NNN",
  prompt="""Wolves: NAME1, NAME2. Seer: NAME3. Doctor: NAME4 (DOCTOR_NAME=NAME4).
Players: NAME1, NAME2, NAME3, NAME4, NAME5, NAME6, NAME7.
GAME_DIR=/Users/nguyentranbao/projects/werewolf/NNN
CHAT_FILE=$GAME_DIR/chat.txt
PRIVATE_FILE=$GAME_DIR/private.txt
ROUNDS_DIR=$GAME_DIR/rounds
Stop when you write [MOD GAME OVER] or see [MOD EMERGENCY STOP]."""
)
```

### Wolf (repeat for each wolf, substituting NAME and PARTNER)

```
Task(
  subagent_type="werewolf-wolf",
  description="Wolf NAME game NNN",
  prompt="""You are NAME. Partner: PARTNER.
GAME_DIR=/Users/nguyentranbao/projects/werewolf/NNN
CHAT_FILE=$GAME_DIR/chat.txt
PRIVATE_FILE=$GAME_DIR/private.txt
ROUNDS_DIR=$GAME_DIR/rounds
Stop if [MOD GAME OVER], [MOD EMERGENCY STOP], or [MOD NAME eliminated] in chat.txt."""
)
```

### Seer

```
Task(
  subagent_type="werewolf-seer",
  description="Seer NAME game NNN",
  prompt="""You are NAME.
GAME_DIR=/Users/nguyentranbao/projects/werewolf/NNN
CHAT_FILE=$GAME_DIR/chat.txt
ROUNDS_DIR=$GAME_DIR/rounds
Stop if [MOD GAME OVER], [MOD EMERGENCY STOP], or [MOD NAME eliminated] in chat.txt."""
)
```

### Doctor

```
Task(
  subagent_type="werewolf-doctor",
  description="Doctor NAME game NNN",
  prompt="""You are NAME.
GAME_DIR=/Users/nguyentranbao/projects/werewolf/NNN
CHAT_FILE=$GAME_DIR/chat.txt
ROUNDS_DIR=$GAME_DIR/rounds
Stop if [MOD GAME OVER], [MOD EMERGENCY STOP], or [MOD NAME eliminated] in chat.txt."""
)
```

### Villager (repeat for each villager, substituting NAME)

```
Task(
  subagent_type="werewolf-villager",
  description="Villager NAME game NNN",
  prompt="""You are NAME.
GAME_DIR=/Users/nguyentranbao/projects/werewolf/NNN
CHAT_FILE=$GAME_DIR/chat.txt
Stop if [MOD GAME OVER], [MOD EMERGENCY STOP], or [MOD NAME eliminated] in chat.txt."""
)
```

### Alpha Wolf (repeat for each alpha wolf, substituting NAME and PARTNER)

```
Task(
  subagent_type="werewolf-alpha-wolf",
  description="Alpha Wolf NAME game NNN",
  prompt="""You are NAME. Partner: PARTNER.
GAME_DIR=/Users/nguyentranbao/projects/werewolf/NNN
CHAT_FILE=$GAME_DIR/chat.txt
PRIVATE_FILE=$GAME_DIR/private.txt
ROUNDS_DIR=$GAME_DIR/rounds
Stop if [MOD GAME OVER], [MOD EMERGENCY STOP], or [MOD NAME eliminated] in chat.txt."""
)
```

### Minion (substituting NAME and WOLF_NAMES)

```
Task(
  subagent_type="werewolf-minion",
  description="Minion NAME game NNN",
  prompt="""You are NAME. Wolves: WOLF_NAMES.
GAME_DIR=/Users/nguyentranbao/projects/werewolf/NNN
CHAT_FILE=$GAME_DIR/chat.txt
Stop if [MOD GAME OVER], [MOD EMERGENCY STOP], or [MOD NAME eliminated] in chat.txt."""
)
```

### Hunter (substituting NAME)

```
Task(
  subagent_type="werewolf-hunter",
  description="Hunter NAME game NNN",
  prompt="""You are NAME.
GAME_DIR=/Users/nguyentranbao/projects/werewolf/NNN
CHAT_FILE=$GAME_DIR/chat.txt
Stop if [MOD GAME OVER], [MOD EMERGENCY STOP], or [MOD NAME eliminated] in chat.txt."""
)
```

### Mayor (substituting NAME)

```
Task(
  subagent_type="werewolf-mayor",
  description="Mayor NAME game NNN",
  prompt="""You are NAME.
GAME_DIR=/Users/nguyentranbao/projects/werewolf/NNN
CHAT_FILE=$GAME_DIR/chat.txt
Stop if [MOD GAME OVER], [MOD EMERGENCY STOP], or [MOD NAME eliminated] in chat.txt."""
)
```

---

## Section 8: Post-Game Steps

After `[MOD GAME OVER]` appears in chat.txt:

1. Write `[GAME_DIR]/summary.md` — result, key turning point, what worked/failed. One paragraph.
2. Update `/Users/nguyentranbao/projects/werewolf/CHANGELOG.md` — add new game entry:
   - Game number, result, player names with roles
   - One-line summary of what worked/failed
   - Any rule or prompt fix needed for the next game
   - Keep it concise — no padding.
