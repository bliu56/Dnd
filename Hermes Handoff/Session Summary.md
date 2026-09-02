# Hermes — Session Handoff

> Read this first on a new session to pick up where I left off.

**Last session:** Monday, June 29, 2026 (continued into Sep 1 work)

---

## Constraints
- Ask before writing/overwriting any file. Never assume yes.
- "eos" = write this handoff and stop.
- "bos" = read this file first for context.
- Git: NEVER commit/push — the user's system handles that automatically.

---

## Party Status
- Traveling with Ash toward the Demon King (after staged kidnapping from Hero Party)
- Darrin is with them — can borrow/enhance spells, possibly half-demon
- Hero Party is NOT with them
- Last scene: 3B-2 Caravan — party is RIGHT BEFORE the Crane confrontation

## Key World Facts
- Demon King freed former demon slaves, stabilized villages, doesn't kill non-combatants
- Demon population is critically low — hunted, enslaved, harvested for body parts
- The Collector offers power to Chris/Bowen at 0 HP — wants their sister
- Pranav's shadow = severed fragment of the devil god from her parents' world (parents were reverse-summoned back; fire was the side effect)
- Crane is now a religious fanatic (CR 6, Rosary of Shared Burden: damage transfer + resurrection)

---

## Open / Next to Write
- **3B-2 Crane confrontation is NEXT** — party is at the ridge, Ash vs Adonis offscreen, Crane's Lines table done (madman + scripture mix, multiple options per moment)
- **⚠️ CANVAS IMAGE PATHS ARE BROKEN** — images were moved to Images/World1 with NPC names, but canvas files still point to old folder paths (e.g. `Demons/Caelen, the Bleeding Hand/Image/d4.png`). All canvases need updating to `Images/World1/<NPC name>.png`. The script was written but NOT approved/run — need user consent.
- **⚠️ WIKI LINKS BROKEN** — Hero Party md files reference `![[Image/Pasted image...]]` but those Image folders were deleted. Need to update to `![[Images/World1/Kael.png]]` style.
- Fallowmere, Hearthfen, Corrupted Treant's Lair, Healer's Hut, Twin Peaks, Demon Encampment, Rogue Demon Cell, Ashen Vale
- Fishing quest — empty file
- The Unlit warlock subclass — placeholder only
- Demon faction NPC soundboard JSON — empty folder exists

---

## Treasure World (Side World) — Structure

Located: `DM Sheet/ABCD/Planning Board/Side Worlds/Treasure World Open/`

- **Overview.md** — concept, realm structure, sect tiers, martial levels, encounter links
- **Realm/Overview.md** — 4 color locations (Gray/Orange/Red/Black), invisible world border, magic gates (color = difficulty + reward), White Gate = exit, can't leave mid-challenge, progression up-only (gray → mostly gray + one orange → mostly orange + one red)
- **Realm/CR Reference.md** — tier→CR table (see below)

**Encounters (folders, each with NPC-name folders inside like Hero Party setup):**
1. `01 - The Sect Group/` — Xiao Yun (group leader, CR 4), Xiao Feng (brother, future clan head, CR 2), Falling Leaf Student (generic, CR 1, ×5)
2. `02 - The Timid Snake/` — Jin, Traveler betrayer (no martial level)
3. `03 - The Shaolin Monk/` — Wuchen, high Disciple at best
4. `04 - The Drunk Old Man/` — Old Xu, Grandmaster
5. `05 - The Young Adult Girl/` — Lin Shuang, low-mid Master
6. `06 - The Predator/` — Jin Hao (CR 6, Verdant Serpent Hall, wants Xiao Yun as concubine, poison + hidden weapons), Mo Yan (right hand, CR 4), Serpent Retainer (CR 2)

**Xiao Yun's setup (template for Treasure World NPCs):**
- Folder: `Xiao Yun/` with `Xiao Yun.md` (bio + catchphrases), `Xiao Yun - Statblock.md` (Fantasy Statblocks format), `Xiao Yun.canvas`, `Image/`
- Saves/skillsaves values written WITHOUT "+" (e.g. `dex: "5"`) — plugin adds its own "+", writing "+5" renders as "++5"
- Falling Leaf Sword Art (落叶剑法): 9 forms, sect lost 6-9. She knows 1-5 (Falling Leaf, Whirling Storm, Branch Catch, Autumn Wind, Bare Tree). Statblock uses form names for attacks.

---

## Sect Tiers
- **First Tier** — the three dominant sects = **"The Three Peaks"** (三峰). Shaolin Temple + White Crane Clan + one open slot. Not allied.
- **Second Tier** — strong, established (e.g. Verdant Serpent Hall)
- **Third Tier** — struggling, trying to rise (e.g. Falling Leaf Sect)
- **Sectless / Wandering** — no backing (Travelers, lone wolves)

## Martial Levels → CR Rating

| Martial Level | Approx. CR |
|---|---|
| Low Disciple | CR 1–2 |
| Mid Disciple | CR 3–4 |
| High Disciple | CR 5–6 |
| Low Master | CR 7–8 |
| Mid Master | CR 9–10 |
| High Master | CR 11–12 |
| Grandmaster | CR 13–15 |
| Transcendent | CR 16–20+ |

In-between grades (low/mid/high) exist within each level. Travelers do NOT use this system — no martial level. CR table lives in `Realm/CR Reference.md`.

**Key NPC reference points:** Xiao Yun CR 4 (mid Disciple), Chen Weiming CR 8–9 (Master), Lin Shuang CR 8 (low-mid Master), Old Xu CR 13–14 (Grandmaster).

---

## NPC Generation Guide (Treasure World)

1. Determine **sect tier** (1st/2nd/3rd/sectless) — sets organizational standing
2. Determine **martial level** (Disciple → Master → Grandmaster → Transcendent) — maps to CR via table
3. Build statblock in Fantasy Statblocks format (700px, Basic 5e Layout):
   - `saves`/`skillsaves` values WITHOUT "+" prefix
   - `Cultivated Discipline` trait: weapon attacks magical + unarmored AC = 10 + DEX mod + WIS/CHA mod
   - `Disciple's Limit` trait for lower-tier: no spells, no legendary actions, knows their limits
   - Add sect-flavored traits (e.g. Falling Leaf forms, Serpent poison/hidden weapons)
   - `actions`/`bonus_actions`/`reactions` lists with mechanical descriptions
4. Create `Name/` folder: `Name.md` (bio + catchphrases table), `Name - Statblock.md`, `Name.canvas`, `Image/` (empty until art)
5. Catchphrases: table of Moment → Line(s), multiple options per moment

---

## File Changes This Session
- Archive folder created: moved NC, System, Master List (NC), Player Resource (ABCD), Cool Links into `dnd/Archive/`
- Idea Board.canvas — fixed arrows to white (`#ffffff`)
- 3B split into folder: `3B - Journey to the Demon King/` with `3B-1) The Wrong Target.md`, `3B-2) The Caravan.md`, `3B-3) Twin Peaks.md`
- Crane's Lines added to 3B-2 (religious madman, banter + scripture mix, 3 options per moment)
- Xiao Yun statblock: CR 4, sword forms, saves/skills fixed (no "+")
- Xiao Feng + Falling Leaf Student statblocks created
- 06 - The Predator encounter: Jin Hao, Mo Yan, Serpent Retainer (all with bio + statblock + canvas)
- Music.md — iframes converted to plain links, tracks labeled with real names, organized into 6 categories
- Images reorganized: moved/renamed into `Images/World1/` with NPC names (Kael.png, Gareth Holt.png, Caelen the Bleeding Hand.png, etc.), deleted all `Image/` subfolders. Treasure Realm images already good in `Images/Treasure Realm/`
- Unreferenced images left alone: boy1/2, girl1, kid1-4, lady1/2, OldMan1/2, lowfield.png

## Created This Session
- Treasure World: Overview, Realm/Overview, Realm/CR Reference, 6 encounter folders, 8 NPC statblocks + bios + canvases
- 3B folder structure (3 parts)
- Crane's Lines table
- Music file reorganized
