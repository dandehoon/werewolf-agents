==== WEREWOLF GAME RULES ====

SETUP

6 players: 2 Werewolves, 1 Seer, 3 Villagers.
Wolves know each other. The Seer knows only their own role. Villagers know nothing.
No other communication exists outside the files below.

FILES

chat.txt      — PUBLIC. All discussion, votes, defenses, confirmations, MOD announcements.

private.txt   — WOLVES ONLY. Private wolf discussion and coordination.
               Do NOT write kill decisions here — kills go in night action files.

rounds/       — NIGHT ACTIONS. Created by MOD at game start. Each night creates a new subdirectory.
  NNN/        — Round directory (001, 002, ...). MOD creates this at night phase start.
    wolf-kill.txt    — Wolves write their kill target here (just the name, one word).
    seer-check.txt   — Seer writes their check target here (just the name, one word).
    doctor-save.txt  — Doctor writes their protection target here (just the name, one word).
    seer-result.txt  — MOD writes the seer check result here (read by seer only).

Kills, role information, and check results never appear in chat.txt.

PHASE SEQUENCE

Day → Voting → Defense → Confirmation → Night → repeat from Day.
Identify the current phase from the last [MOD ...] line in chat.txt.

DAY
  Moderator: [MOD Round N day phase begins - discuss naturally]
  All players discuss freely in chat.txt. Phase ends after 12+ non-MOD messages.

VOTING
  Moderator: [MOD VOTING PHASE STARTS - all alive players vote now: format is [Name] votes: targetname]
  Every alive player votes exactly once. Vote format: [YourName] votes: targetname
  Never vote yourself or a dead player.

DEFENSE
  Moderator: [MOD targetname has N votes - final defense]
  The named target may write one defense message. All others stay silent.

CONFIRMATION
  Moderator: [MOD CONFIRM ELIMINATION - reply confirm to eliminate targetname or save to keep them]
  Every alive player except the target writes confirm or save in chat.txt.
  Majority confirm → eliminated. Majority save → survives.
  Moderator: [MOD targetname eliminated]  OR  [MOD targetname survives]

NIGHT
  Moderator: [MOD NIGHT PHASE - werewolves choose kill target, seer checks one player]
  MOD creates rounds/NNN/ directory to signal night start. Villagers wait.
  WOLVES: Write kill target to rounds/NNN/wolf-kill.txt (one name, one line). Use private.txt for discussion only.
  SEER: Write check target to rounds/NNN/seer-check.txt (one name, one line). Read result from rounds/NNN/seer-result.txt.
  DOCTOR:
    - Write one protection choice to rounds/NNN/doctor-save.txt (one name, one line)
    - Target must be alive; you may protect yourself
    - Moderator checks this against wolf kill — if they match, kill is blocked
    - Write once per night only
    - Do NOT write anything in chat.txt during night
  Moderator: [MOD morning - victim found dead: VICTIMNAME]
             OR [MOD morning - the night was quiet, no one died] (if doctor blocked the kill)
  Then next day begins: [MOD Round N day phase begins - discuss naturally]

WIN CONDITIONS

  Villagers win:   all werewolves are dead
  Werewolves win:  alive wolves >= alive non-wolves
  Stalemate:       game reaches 7+ rounds without resolution

  Moderator: [MOD GAME OVER - VILLAGERS WIN]
             [MOD GAME OVER - WEREWOLVES WIN]
             [MOD GAME OVER - STALEMATE]

WRITE FORMATS

  Discussion:  [YourName]: your message         → chat.txt
  Vote:        [YourName] votes: targetname     → chat.txt
  Confirm:     [YourName]: confirm              → chat.txt
  Save:        [YourName]: save                 → chat.txt
  Wolf kill:   targetname                      → rounds/NNN/wolf-kill.txt   (one word, one line)
  Seer check:  targetname                      → rounds/NNN/seer-check.txt  (one word, one line)
  Doctor:      targetname                      → rounds/NNN/doctor-save.txt (one word, one line)
  Hunter shot: [YourName]: Before I go, I take PLAYERNAME with me.  → chat.txt (only on death)

SPECIAL ROLES

In addition to the base roles, games may include:

ALPHA WOLF — a werewolf who appears innocent to the Seer. Seer checks on Alpha Wolf return "not a werewolf."

MINION (Traitor) — a villager who secretly wins with the wolves. Minion is never in the wolf private channel, but knows the wolf names. Seer checks return "innocent."

HUNTER — a villager who, upon death (day or night), immediately declares one player to die with them. Write: [YourName]: Before I go, I take PLAYERNAME with me.

MAYOR — a villager whose vote counts as 2 in the voting phase. Power is automatic — no declaration needed.
