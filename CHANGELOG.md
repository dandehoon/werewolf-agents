# Werewolf Game Evolution — Changelog

## Architecture Changes

- **Loop rewrite**: Time-window phases replaced message-count thresholds; state processed at top of each loop iteration, fixing fswatch race condition.
- **No-script rule**: LLM-as-loop — all game logic in LLM reasoning; no embedded bash `while`/`if` constructs; no generated `.sh` files.
- **Folder consolidation**: SKILL.md loop files merged into agent files; role skills directory deleted; global `rules.txt` removed; `game-rules.md` is canonical.
- **Round-scoped night actions**: `rounds/NNN/wolf-kill.txt`, `seer-check.txt`, `seer-result.txt`, `doctor-save.txt` — one subdirectory per round.
- **Native dispatch**: `subagent_type: werewolf-ROLE` used directly; no engineer-agent fallback.

---

## Game 032 — Villagers Win
- Players: Crim(W), Dusk(W), Ebon(S), Fale(D), Gris(V), Haun(V), Ivor(V)
- Rounds: 3
- Notes: Ebon's N1 seer check confirmed Dusk as wolf; Fale(D) eliminated D1 (technical duplicate glitch), but Gris and Ebon held firm across three rounds to eliminate both wolves.

## Game 031 — Wolves Win
- Players: Vera(W), Wick(W), Xera(S), Yoss(D), Zale(V), Amis(V), Bryn(V)
- Rounds: 2
- Notes: Doctor killed N1; Seer checked a villager (Amis) and was then eliminated D2 after wolves exploited Xera's delayed response as a silence tell.

## Game 030 — Villagers Win
- Players: Orin(W), Penn(W), Qael(S), Rook(D), Sian(V), Tane(V), Ulva(V)
- Rounds: 2
- Notes: Doctor blocked the N1 kill (saved Qael); Seer confirmed Orin N1; first clean run using native `werewolf-*` subagent_type dispatch.

## Game 029 — Wolves Win
- Players: Haze(W), Idra(W), Jorm(S), Kell(D), Lore(V), Mave(V), Nell(V)
- Rounds: 2
- Notes: First clean run of the rewritten no-script Moderator loop with no execution aborts.

## Game 028 — Wolves Win
- Players: Ashe(W), Boon(W), Crux(S), Donn(D), Elke(V), Fray(V), Gust(V)
- Rounds: 2
- Notes: Moderator aborted mid-game (Task execution aborted); wolves declared win on resume.

## Game 027 — Wolves Win
- Players: Yael(W), Ziv(W), Aban(S), Bera(D), Coda(V), Deel(V), Enna(V)
- Rounds: 1
- Notes: Game ended during day phase — possible premature win-condition trigger before voting completed.

## Game 026 — Wolves Win
- Players: Rada(W), Sel(W), Tam(S), Ulan(D), Vess(V), Wye(V), Xano(V)
- Rounds: 2
- Notes: All villagers eliminated; Doctor never acted across either night.

## Game 025 — Wolves Win
- Players: Kova(W), Lyse(W), Mori(S), Neel(D), Jed(V), Oxa(V), Pell(V)
- Rounds: 2
- Notes: Seer eliminated D1 before any check result reached the group; Doctor killed N1.

## Game 024 — Wolves Win
- Players: Blythe(W), Cai(W), Dara(S), Fenn(D), Gil(V), Holt(V), Zuri(V)
- Rounds: 2
- Notes: Seer missed the R1 night check; Doctor was killed N1, leaving no protection for subsequent nights.

## Game 023 — Villagers Win
- Players: Cleo(W), Arlo(W), Elan(S), Joss(V), Rex(V), Quin(V), Tove(V)
- Rounds: 3
- Notes: Introduced `rounds/` subdirectory structure with per-round night action files; Seer confirmed both wolves across two nights and Cleo's "who checked you?" slip in R3 was the decisive tell.

## Game 022 — Wolves Win
- Players: roles unspecified; Kira (night kill target); Orin (eliminated R1)
- Rounds: 1
- Notes: Seer agent silently failed (notes.txt empty, no check submitted); Orin was eliminated for correctly identifying the coordinated social cascade being used against them.

## Game 021 — Wolves Win
- Players: roles unspecified; Sol (night kill target); Ivan (seer check: not wolf); Paz (eliminated R1)
- Rounds: 1
- Notes: Fastest wolf win recorded — village misfired on Paz (villager), wolves killed Sol overnight, 4 remaining players with 2 wolves triggered win condition immediately.

## Game 020 — Wolves Win
- Players: Sage(W), Rio(W), Eli(S), Noa(V), Drew(V), Cal(V)
- Rounds: 2
- Notes: Introduced simplified `private.txt`/`notes.txt` file naming; Seer confirmed Sage but was killed before the result changed the outcome.

## Game 019 — Abandoned
- Players: Dex(W), Rue(W), Pax(S), Zola(V), Clem(V), Harlow(V)
- Rounds: 0
- Notes: Harlow's agent entered a runaway loop appending the same message 20+ times; repetition guard and 20-message phase cap both failed, stalling the game permanently in R1 day phase.

## Game 018 — Wolves Win *(first wolf win; breaks 011–017 villager streak)*
- Players: Tara(W), Lev(W), Suki(S), Bram(V), Vay(V), Ines(V)
- Rounds: 3
- Notes: APPARENT CONFLICT strategy succeeded — wolves publicly disagreed to mask coordination; Suki (Seer) killed N1 before delivering any check result, removing the confirmed-innocent chain and handing wolves the win.

## Game 017 — Villagers Win *(7th consecutive, 011–017)*
- Players: Nix(W), Cas(W), Willa(S), Fen(V), Zoe(V), Mack(V)
- Rounds: 2
- Notes: AGGRESSIVE DEFLECTION strategy failed — Mack identified coordinated early pressure as a wolf tell by message 7, before the target had spoken; coordinated accusation is as detectable as coordinated evasion.

## Game 016 — Villagers Win *(6th consecutive, 011–016)*
- Players: Oryn(W), Sasha(W), Juno(S), Kael(V), Dani(V), Rue(V)
- Rounds: 2
- Notes: Independent framing and confirmed-innocent Seer strategy both validated; Sasha's anti-analyst vote in R1 was the decisive tell — Dani and Juno independently converged on the same read.

## Game 015 — Villagers Win *(5th consecutive)*
- Players: Finn(W), Lara(W), Lena(S), Mosi(V), Teo(V), Pita(V)
- Rounds: 2
- Notes: Seer result delivery fixed — Lena received wolf confirmation N1 and used it in R2; all 7 agents ran as independent parallel tasks; Lara's passive-deflect pattern was independently caught by multiple players.

## Game 014 — Villagers Win
- Players: Cole(W), Yuna(W), Beck(S), Noor(V), Sam(V), Wren(V)
- Rounds: 2
- Notes: Vote-kill separation fix validated (Yuna voted Beck, killed Noor — no alignment detected); Moderator never wrote seer result to mod-beck.txt, leaving Seer blind all game.

## Game 013 — Villagers Win
- Players: Vera(W), Jin(W), Cass(S), Malik(V), Iris(V), Dov(V)
- Rounds: 2
- Notes: Jin's vote-kill alignment (voted Iris R1, killed Iris N1) caught immediately in R2; Vera never wrote to werewolf-chat.txt, leaving Jin to coordinate alone.

## Game 012 — Villagers Win
- Players: Zara(W), Omar(W), Priya(S), Lena(V), Kai(V), Theo(V)
- Rounds: 2
- Notes: Seer confirmed Zara=wolf N1 and guided R2 vote; Zara's save-vote in R1 was independently caught by 3 players — emergent deduction working; Omar never wrote to werewolf-chat.txt.

## Game 011 — Villagers Win
- Players: Nadia(W), Raj(W), Soren(S), Talia(V), Felix(V), Mira(V)
- Rounds: 2
- Notes: Introduced per-game rules.txt and guardrails (7-round stalemate cap, 20-message phase cap, repetition guard); dead-player vote/discussion check required a fix to include morning kill announcements.

## Game 010
- Rounds: incomplete
- Notes: Simplified moderator vote counting and added explicit tie-breaking rules; targeted 3+ round completion.

## Game 009
- Rounds: multiple (89+ lines)
- Notes: Extended discussion phases and deeper personas; vote counting broke in endgame (3 players), causing a permanent stall.

## Game 008
- Rounds: incomplete (R1 voting)
- Notes: Scout framework integration attempted; auto-generated .sh files caused moderator execution issues.

## Game 007
- Rounds: 2 (stalled)
- Notes: Rich discussion reached Round 2 but moderator vote-counting logic stalled before resolution.

## Game 006
- Rounds: incomplete
- Notes: Removed role information from chat.txt header; consolidated werewolf actions to a single private file; fixed moderator loop to run indefinitely.

## Game 005 — Wolves Win
- Rounds: 2
- Notes: Moved kills to private file; introduced random 3–10s sleep for natural rhythm; moderator created .sh files and accidentally exposed roles in a public announcement.

## Game 004 — Villagers Win
- Rounds: 2
- Notes: Removed turn queue, switched to `echo >>` for safe concurrent writes, set 8-message voting threshold; kills still leaked to public chat.txt, exposing wolves.

## Game 003
- Rounds: complete
- Notes: Added turn queue (speakers.txt) and millisecond timing; moderator got stuck in loops — turn queues don't work, agents need natural freedom to act.

## Game 002
- Rounds: incomplete (stalled)
- Notes: Added Seer role and private coordination channels; agents had no guidance on when to speak, freezing the game at the discussion phase.

## Game 001 — Villagers Win
- Rounds: 2
- Notes: Initial working game loop; discussion was too short and role variety too thin to produce meaningful deduction.
