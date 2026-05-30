# AGENTS.md

This file provides guidance to coding agents when working with code in this repository.

## Project Overview

This is a **distributed multi-agent Werewolf game simulation** where AI agents play a social deduction game with asymmetric information. The game is entirely file-based: agents read/write to text files to coordinate, discuss, vote, and play.

**Core Mechanic**: Information asymmetry
- Villagers don't know role distribution
- Werewolves know each other (private coordination)
- Seer has secret night checks
- All deductions happen through discussion patterns

## Architecture

### Game Phases (per round)
1. **Day**: All players discuss naturally in public channel
2. **Voting**: Players vote to eliminate someone
3. **Defense**: Target gets one sentence to defend
4. **Confirmation**: Players confirm/save (eliminate/survive target)
5. **Night**: Werewolves kill silently, Seer checks a target, Doctor protects
6. **Repeat** until werewolves >= non-wolves (wolves win) or all wolves dead (villagers win)

### File-Based Communication

**Communication channels** (never mixed):

```
NNN/chat.txt          # PUBLIC — discussion + votes + MOD announcements
NNN/private.txt       # PRIVATE — wolves coordinate (discussion only; kills go to round files)
NNN/rounds/NNN/       # ROUND FILES — wolf-kill.txt, seer-check.txt, seer-result.txt, doctor-save.txt
```

**Critical Rule**: Kill decisions, seer checks, and role identities NEVER appear in chat.txt. Information asymmetry depends on strict file separation.

### Agent Architecture

**9 self-contained agent files** (`.agents/agents/`):
- `werewolf-moderator.md` — enforces phases, counts votes, announces results
- `werewolf-wolf.md` — werewolf player with private coordination
- `werewolf-alpha-wolf.md` — wolf who appears innocent to Seer
- `werewolf-seer.md` — checks one player per night
- `werewolf-doctor.md` — protects one player per night
- `werewolf-villager.md` — no special powers
- `werewolf-hunter.md` — fires a death shot on elimination
- `werewolf-mayor.md` — vote counts double
- `werewolf-minion.md` — appears innocent, wins with wolves

Each file = YAML frontmatter + complete loop logic (no separate skill files needed).

**1 orchestrator skill** (`.agents/skills/werewolf-new-game/SKILL.md`):
- Handles game setup, role assignment, and agent dispatch

### Agent Loop Structure

All player agents follow the same pattern:

```
loop:
  tail -50 chat.txt
  check stop conditions (GAME OVER / eliminated / dead)
  identify phase from last [MOD ...] line
  take one phase-appropriate action (or skip)
  wait for file change: timeout 30 fswatch -1 chat.txt || sleep 5
  repeat
```

### Moderator Responsibilities

- **Phase transitions**: day → voting → defense → confirm → night → repeat
- **Vote counting**: announces `[MOD PLAYERNAME has N votes - final defense]`
- **Eliminations**: `[MOD PLAYERNAME eliminated]` or `[MOD PLAYERNAME survives]`
- **Night resolution**: reads round files, writes morning announcement, processes seer result
- **Win conditions**: wolves == 0 → villagers win; alive wolves >= alive others → wolves win

**Moderator never reveals**: kill decisions, seer results, roles, or why someone died.

### Dispatch

Agents are dispatched using `Task(subagent_type="werewolf-ROLE", ...)` with a minimal 5-line prompt containing only: player name, partner (wolves), and file paths. The agent's full loop logic is embedded in its agent file.

## How to Run a Game

Load the `werewolf-new-game` skill. It handles:
1. Confirming role configuration with you
2. Creating game directory and initializing files
3. Dispatching all agents in parallel via `Task(...)`
4. Monitoring for `[MOD GAME OVER]` and writing a summary

## Game Rules Reference

Canonical rules: `.agents/rules/game-rules.md` (auto-injected into all agents).

Key points:
- **12+ message threshold**: Day phase advances to voting when 12+ non-MOD messages appear
- **Majority confirmation**: Majority confirms = eliminate; majority saves = survive
- **Night round files**: each round NNN gets its own subdirectory under `rounds/`
- **Doctor save**: if doctor's save target matches wolf kill target, kill is blocked

## File-Based Safety

**Atomic writes**: Always use `echo >> filename` (append), never Edit tool on game files.

**Check for game end before writing**:
```bash
grep -q "GAME OVER" chat.txt || echo "[YourName]: message" >> chat.txt
```

## Common Issues & Fixes

| Issue | Cause | Fix |
|-------|-------|-----|
| Game stalls at voting | Moderator vote counting logic broken | Count `votes: P` lines per player; take plurality |
| Game stalls at defense | Target never speaks | WAIT_COUNT timeout after 3 cycles |
| Agents exit instead of loop | Stop condition fires prematurely | Check dead list carefully — only stop on own name |
| Information leaked | Kill/check written to chat.txt | Enforce strict file separation |
| Moderator creates .sh files | Misunderstanding instructions | Execute each bash command individually; no scripts |
| Slow progress | Agents have fswatch/sleep cycles | Normal — each cycle ~5-30s depending on file activity |

## Game History

- **Game 001-006**: Early iterations, building architecture
- **Game 007**: Reached Round 2, excellent discussion but moderator stalled
- **Game 008**: Reached Round 1 voting, moderator execution issues
- **Game 009**: Multiple rounds, 89+ lines, stalled in endgame (vote counting broke)
- **Game 010-022**: Iterative improvements — rounds directory structure, Doctor role, special roles added
- **Game 023+**: Target: self-contained agents, no separate loop files

See `CHANGELOG.md` for full evolution of game mechanics and lessons learned.

## Future Improvements

1. **Endgame handling**: Special logic when players <= 3 (simpler voting rules)
2. **Better vote reporting**: Show vote breakdown to help debug stalls
3. **Hunter Moderator processing**: Auto-eliminate hunter's shot target
4. **Mayor vote weighting**: Moderator should count mayor vote as 2 in tally logic
