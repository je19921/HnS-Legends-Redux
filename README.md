# HnS Legends Redux

A fork of [HnS Legends](https://github.com/HuyMai0509/HnS-Legends) by Huy Mai, which is itself built on
[Pokémon Heart & Soul](https://github.com/PokemonHnS-Development/pokemonHnS).

Same game, same overworld battles, with every Pokémon added, Gigantamax forms reworked into Megas, a dynamic
weather system and a long list of quality-of-life changes.

**Patch onto:** Pokémon Emerald (USA, Europe), CRC32 `1F1C08FB`
**Download:** see [Releases](../../releases)

---

## The base game

**Pokémon Heart & Soul** is a full remake of Gold/Silver/Crystal and HeartGold/SoulSilver on the GBA, built on
the Modern Emerald decomp. It has the whole Johto story and Kanto postgame, following Pokémon, day and night,
HGSS music, 16 Gym Leader rematches and two Safari Zones.

**HnS Legends** removes the battle screen. Every battle happens on the map: your lead Pokémon steps out next to
you and fights where you stand, with move animations and a small HUD. It also adds Noble boss fights against
legendaries, a postgame chapter in Ultra Space, Mega Evolution on the overworld and 100 extra Pokémon lines.

| | |
|---|---|
| <img width="360" src="1_route29_mega_greninja_water_shuriken.png" /> | <img width="360" src="2_violet_gym_falkner.png" /> |
| Mega Greninja's Water Shuriken on Route 29 | Falkner's Gym in Violet City |
| <img width="360" src="3_gym_arena_mega_delphox_mystical_fire.png" /> | <img width="360" src="4_ilex_forest_mega_chesnaught_vs_suicune.png" /> |
| Mega Delphox in a Gym arena | Mega Chesnaught against Suicune in Ilex Forest |
| <img width="360" src="5_full_party_ring_route36.png" /> | <img width="360" src="6_shiny_eevee_route36.png" /> |
| The party ring on Route 36 | A shiny Eevee on Route 36 |

All of that is still here. Redux adds the following on top.

---

## What Redux adds

### Every Pokémon
- All remaining species up to Generation 9 are in the game, each with its real cry.
- 56 forms that change how a Pokémon plays (regional forms, battle forms and similar). Purely cosmetic forms
  share one slot to save space.
- Terapagos is a three-stage line instead of a single form change.

### Gigantamax forms become Megas
- 34 Gigantamax forms are now Mega Evolutions, with their own stats, abilities and Pokédex entries.
- Each has its own Mega Stone, found in place of unused items.
- Mega Evolution has a new effect, and a Mega's attacks take on the Pokémon's own colours. Mega Charizard X
  breathes blue fire.
- Tiny Pokémon such as Caterpie and Weedle are smaller on the map.

### Battle screen
- Name boxes, HP bars and move buttons in the style of the Gen 4 games. Fights still happen on the map.
- Each Pokémon's types hang under its box, next to its stat changes and conditions, such as Atk+1 or Seed.
- Weather and terrain show at the top, with the turns left when they run out.
- Arrows on the move buttons show what is super effective or not very effective.
- The Mega ribbon only appears when your Pokémon can Mega Evolve right now.
- Press B for the selected move's description, class, power and accuracy.
- The foe's HP bar shows how much the selected move will take off (fights on the map only).
- Select a Ball to see your chance of catching the Pokémon.
- A Trainer's team shows as a row of small Balls, and Shiny and Alpha Pokémon are marked in their name box.
- Double battles, the Bag, switching, level-ups and learning moves all use the same style.

### Dynamic weather
Ported from Perfect Emerald and redone for Johto and Kanto.
- Each area has its own climate, and the weather changes over time.
- Rain and storms darken the screen, snow leaves frost, and mist rolls in at dawn.
- Clouds cast shadows on sunny days, and rain leaves puddles and ripples.
- Harsh sunlight is kept for story moments only.
- Battles pick up the weather: rain starts Rain, snow starts Snow.

### Getting around
- **Fly over the map.** Flying between connected towns shows the trip over the routes instead of a fade.
  The camera leads ahead of you, and each route's name pops up as you pass it.
- **Select wheel.** Register up to four items. Hold Select to open the wheel, choose with the D-pad and
  let go to use it. A quick tap reuses the last one.
- **Outfit Box.** A key item with 62 looks for the player: past heroes, Gym Leaders, Team Rocket and trainer classes.
  Left and Right change clothes on the spot.
- **Riding Pokémon.** Get the Ride Capsule from Samson Oak in Viridian City, then ride a Pokémon from your party.
  L and R switch mounts. Kanto badges unlock jumping up ledges (2), riding on water (4) and flying (8).

### Quest journal and side quests
The journal and 17 of the side quests are ported from HnS Expansion Plus. The other five are new in Redux.
- **Quest journal** on the Start menu. It follows the story through all 16 badges and lists every side quest,
  with where to go next.
- **Quest markers.** Press L on a quest and a red "!" shows its next step on the Pokégear map, the Town Map and
  the Fly map.
- **17 side quests** across Johto and Kanto, including The TcloneR, Rocket Infiltrators, Red's Path, Alpha Hunter
  and Hyper Training. Rocket teams use the expanded roster.
- **Five new side quests** with Mega Stones as prizes. A red "!" marks who to talk to.
  - *The Dragon's Oath*: the Elder in the Dragon's Den, after beating Clair.
  - *Rocket's Last Shipment*: a worker in Goldenrod City, after the Radio Tower.
  - *Elm's Lost Research*: Professor Elm, with all eight Johto badges.
  - *The Light That Went Out*: a sailor in the Olivine Lighthouse.
  - *The Sleeper on Route 11*: a Fisherman on Route 11, after the Snorlax in Vermilion City.
- **Shiny Genome.** Turns any Pokémon shiny. Sold at the Celadon Dept. Store for 500,000.

### Menus
- **New Start menu, party screen and bag**, also from HnS Expansion Plus.
- **Party on the Start menu.** Opening the Start menu shows your party's icons, HP bars and status.
- **One look for all menus.** The Pokégear, shops, bag, PC boxes, Pokédex, summary, options and quest journal share
  the light grey and white style of the battle screen.
- **Normal lettering.** Names, moves, items and menu words are no longer written in all capitals.
- **Instant text.** A new Instant setting for text speed.
- **IV stars.** On the summary's stats page, Select switches the numbers to a 0–3 star rating per stat.
  A perfect IV shows gold stars.
- **Bag sorting.** Sort a pocket by name, type or amount.
- **Pokédex area page.** Shows when a Pokémon appears (morning, day, evening, night) and the usual weather
  where it lives.

### Photo mode
- Press L+R while walking around or during a fight. The menus go away and everything freezes, even in the middle
  of an attack. A, B, Start, Select, L or R brings the game back.

### Pokémon and the world
- **Day and night encounters.** Routes and caves that used the same table all day now have separate morning,
  day and night lists. Each species can still be found at some time of day.
- **Following Pokémon react.** Your partner shows an emote when the weather changes, when it's hurt or poisoned,
  and when a hidden item is close by.
- **Berries and rain.** Rain waters the berry trees in the area and makes them grow faster. Press Select on the
  Pokégear menu to see which trees are ripe.
- **REMATCH in the Pokégear.** Lists the Gym Leaders and Blue: who is waiting at the Saffron Fighting Dojo,
  and where to find the others.
- **DexNav chains.** Chaining the same species raises the shiny odds every five encounters, and the chain goes
  up to 255. Searching for a different species breaks it.
- **Radio events (postgame).** After the Hall of Fame, the radio announces one event a day: a swarm on a route,
  a surfing swarm, or a half-price sale at the Goldenrod or Celadon Dept. Store. Johto events only apply in
  Johto, Kanto events only in Kanto.

### Removed
- The Battle Frontier data. The Frontier was already closed in HnS Legends, so this only frees space.

---

## Redux screenshots

| | |
|---|---|
| <img width="360" src="screenshots/redux/flyover.gif" /> | <img width="360" src="screenshots/redux/mega_evolution.gif" /> |
| Flying over the map on Charizard | Charizard Mega Evolves against a wild Venusaur |
| <img width="360" src="screenshots/redux/item_wheel.gif" /> | <img width="360" src="screenshots/redux/rain.gif" /> |
| Hold SELECT for the item wheel | Rain with puddles |
| <img width="360" src="screenshots/redux/battle_outfit.png" /> | <img width="360" src="screenshots/redux/start_menu.png" /> |
| Kanto outfit from the Outfit Box | New Start menu with party HP |
| <img width="360" src="screenshots/redux/battle_screen.png" /> | <img width="360" src="screenshots/redux/battle_move_info.png" /> |
| The new battle screen in a Trainer fight | Move info |
| <img width="360" src="screenshots/redux/battle_damage.png" /> | <img width="360" src="screenshots/redux/battle_catch.png" /> |
| Damage preview on the foe's HP bar | Catch chance with a Ball selected |
| <img width="360" src="screenshots/redux/battle_team.png" /> | <img width="360" src="screenshots/redux/battle_double.png" /> |
| The Trainer's team under the HP bar | Choosing a target in a double battle |
| <img width="360" src="screenshots/redux/pokegear_rematch.png" /> | <img width="360" src="screenshots/redux/national_dex.png" /> |
| Rematches in the Pokégear | National Pokédex from the start |
| <img width="360" src="screenshots/redux/iv_stars.png" /> | <img width="360" src="screenshots/redux/options.png" /> |
| IV stars on the summary screen | Instant text and autorun |
| <img width="360" src="screenshots/redux/quest_journal.png" /> | <img width="360" src="screenshots/redux/riding.png" /> |
| Quest journal | Riding Charizard |
| <img width="360" src="screenshots/redux/quest_map.png" /> | <img width="360" src="screenshots/redux/photo_mode.png" /> |
| Quest marker on the map | Photo mode, in the middle of an attack |
| <img width="360" src="screenshots/redux/bag.png" /> | <img width="360" src="screenshots/redux/outfit_chooser.png" /> |
| New bag | The Outfit Box |
| <img width="360" src="screenshots/redux/quest_dragons_oath.png" /> | <img width="360" src="screenshots/redux/quest_lighthouse.png" /> |
| The Dragon's Oath | The Light That Went Out |
| <img width="360" src="screenshots/redux/quest_snorlax.png" /> | <img width="360" src="screenshots/redux/pc_box.png" /> |
| The Sleeper on Route 11 | PC boxes |
| <img width="360" src="screenshots/redux/pokedex_entry.png" /> | |
| Pokédex entry | |

---

## How to play
1. Get a clean **Pokémon Emerald (USA, Europe)** ROM, CRC32 `1F1C08FB`.
2. Download the patch from [Releases](../../releases).
3. Apply it with Floating IPS (Flips) or Rom Patcher JS.
4. Play on mGBA, or another accurate emulator, with the real-time clock turned on.

---

## Bug reports
Open an issue with what happened and where, a screenshot if you have one, and your save file if you can.

---

## Credits
- **HnS Legends** by **Huy Mai**: overworld battles, Noble bosses, Ultra Space, and everything else listed in the
  original project.
- **Pokémon Heart & Soul** by Lil Dill and the HnS development team.
- **pokeemerald-expansion** by RHH and its contributors, and the **pret** decompilation team. New species
  graphics, cries and data come from the expansion.
- **Perfect Emerald** by **Kurrokin**: the dynamic weather system and the Outfit Box.
- **HnS Expansion Plus** by **Marcogn**: quest journal, 17 of the side quests, Pokémon riding, and the versions of the menus used here.
- **Soulgold** by **Eemeliri**: bag screen and Shiny Genome. **Mont**: Sword/Shield style party screen.
  **pollythadon**: Start menu strip. **PokemonSanFran**: quest book screen.
- **silversisama** and **pokabbie**: original riding system. **Aio Silver** and **Lucky Capybara**: riding work.
- **SageDeoxys** and **Lasse00**: sprites used for the Gigantamax-to-Mega forms.
- Everyone credited by HnS Legends and Heart & Soul: PMD Sprite Collab, Pokémon Quetzal (Tenma), Modern Emerald
  (resetes12) and the artists listed in those projects.

If your work is used here and you want it credited differently or removed, open an issue and I'll sort it out.

---

*Pokémon is © Nintendo / Creatures Inc. / GAME FREAK inc. / The Pokémon Company. HnS Legends Redux is a free,
non-commercial fan project. No ROMs are distributed.*
