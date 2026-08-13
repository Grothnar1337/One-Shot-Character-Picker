# One-Shot Character Picker

A single self-contained web page for choosing a pre-generated level-3 D&D 5e character ahead of a one-shot. Players browse a gallery of characters, filter by class, and open the full character sheet PDF — no server, database, or build step required.

**Live site:** `https://<your-username>.github.io/<your-repo-name>/` (fill in once GitHub Pages is enabled — see below)

## What's in here

- `index.html` — the entire app: markup, styles, filtering logic, and all 24 character sheet PDFs embedded directly in the file (as base64 data). This is the only file GitHub Pages needs to serve.

## Running it

Just open `index.html` in any browser — locally or hosted, it works the same way since there's nothing external to load.

## Hosting on GitHub Pages

1. Push `index.html` to the root of this repo (already done if you're reading this from the repo).
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to "Deploy from a branch," pick your default branch (usually `main`) and the `/ (root)` folder, then **Save**.
4. GitHub publishes the site at `https://<your-username>.github.io/<your-repo-name>/` within a minute or two. Share that link with your players.

No other configuration, workflow, or build step is needed — it's a static file.

## Updating the roster

The app was generated from a folder of pre-made character sheet PDFs (D&D Beyond–style exports) using a small Python script that:

1. Extracted race, class, subclass, background, AC, HP, speed, initiative, proficiency bonus, and all six ability scores from each PDF's text layer.
2. Wrote a fitting character name onto the blank "Character Name" field of each PDF (these came as unnamed pre-gens).
3. Embedded the updated PDFs and their parsed stats into `index.html` as a single JSON payload the page's JavaScript renders into cards.

To add or change characters, the source PDFs and generation scripts would need to be re-run — ping the person who built this if you want more added.

## The roster (24 characters)

- **Bjorn Wolfsbane** — Barbarian (Totem Warrior), Human, Outlander
- **Ugrash Bloodfang** — Barbarian (Berserker), Half-Orc, Outlander
- **Kessandra Nightpaw** — Bard (College of Swords), Tabaxi, Courtier
- **Rowan Silvertongue** — Bard (College of Lore), Human, Entertainer
- **Borin Thunderaxe** — Cleric (Tempest Domain), Mountain Dwarf, Acolyte
- **Vex Hollowgrin** — Cleric (Trickery Domain), Tiefling, Faction Agent
- **Elowen Moonshadow** — Druid (Circle of the Moon), Wood Elf, Hermit
- **Osric Fernwalker** — Druid (Circle of the Land), Firbolg, Acolyte
- **Thistlewood Greyoak** — Druid (Circle of Dreams), Firbolg, Acolyte
- **Korga Stonefist** — Fighter (Champion), Goliath, Outlander
- **Kenji Windstrike** — Monk (Way of the Elements), Human, Acolyte
- **Wen Li Brightbrush** — Monk (Way of the Open Hand), Human, Guild Artisan (Calligrapher)
- **Rhogar Stormscale** — Paladin (Oath of Devotion), Blue Dragonborn, Acolyte
- **Corvin Nightstalker** — Ranger (Monster Slayer), Human, Hermit
- **Kestrel Thornwood** — Ranger (Hunter), Half-Elf, Outlander
- **Dashiell Marrow** — Rogue (Arcane Trickster), Human, Entertainer
- **Jax Stormwhisker** — Rogue (Swashbuckler), Tabaxi, Sailor
- **Pip Nettlefoot** — Rogue (Thief), Lightfoot Halfling, Urchin
- **Sable Ashford** — Rogue (Scout), Human, Outlander
- **Corin Stormrigger** — Sorcerer (Storm Sorcery), Half-Elf, Sailor
- **Cassian Vane** — Warlock (Pact of the Fiend), Human, Sage
- **Malphas Cinderwick** — Warlock (Pact of the Tome), Tiefling, Charlatan
- **Vaelrin Duskblade** — Wizard (War Magic), Dark Elf, Mercenary Veteran
- **Wrenna Copperwhistle** — Wizard (Enchanter), Forest Gnome, Sage

*Still missing 4 Fighter sheets that didn't come through in the original upload — add them once available.*

## Credits

Character sheets are pre-generated D&D 5th Edition character sheets (Wizards of the Coast, permission granted to photocopy for personal use). This app is for organizing a personal home game and isn't for redistribution or commercial use.
