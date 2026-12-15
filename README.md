# Eternal Game

A text-and-choices life, year by year. You are a man of twenty in **2000 BC**, in **Danuwika** on the west bank of the Danu (the Dnipro), among the Danu folk. This version plays from age 20 in 2000 BC through age 120 in 1900 BC.

The art is placeholder: flat shapes, a muted earth palette, no music. The home ground is a small top-down map. The wider world is only names you have heard.

## Run it

```bash
npm install
npm run dev
```

Open the URL Vite prints (usually `http://localhost:5173`) in a desktop browser or a phone-sized window.

To play with no install and no server, open `eternal-game.html` directly in Chrome or Edge on a PC, or in the phone's browser. That file is the whole game: script, styles, and fonts are inside it, and saves stay in the browser. Rebuild it with:

```bash
npm run build:html
```

The file is written to `dist-single/eternal-game.html`.

A normal production build, for a static host or a later Capacitor wrap:

```bash
npm run build
npm run preview
```

`npm run sim` plays several lives from age 20 through 120. It checks the story beats, the raid gate, that skills never fall, that a dead person is never shown as if they were still here, that a focused 60-year hunter masters only a handful of skills, and that the same scene does not keep returning.

The build uses a relative asset path so the same `dist/` folder can later be wrapped with Capacitor for iPhone and Android. Nothing here is wired to Capacitor yet. Saves use `localStorage` (`src/engine/save.ts`); a native wrapper should swap that module for device storage, because a browser can clear site data.

## How to play

Each year gives you **ten action points**. Your work takes its share before anything else:

| Work | Points |
|---|---|
| No trade | 0 |
| Landowner | 1 |
| Elder | 2 |
| Leader | 4 |
| Hunter, farmer, fisher, or merchant | 5 |
| Carpenter | 5 |
| Copper worker (smith) | 6 |
| Apprentice or soldier | 7 |
| A campaign | 9 |

Flint working and pottery, which are not in that confirmed table, cost **5** when you practice them as your own trade. That cost is a guess; see below.

One point is about five weeks. Watching a craft alone is 2, and it moves a skill much more slowly than a teacher. Family lessons are 1. A season of courtship is 1. An afternoon with the person you are courting, or an evening at home, is free because it changes the relationship. Hiding a stash is not offered while he still lives in the first village, and the meadow camp still counts as that village. What you do not spend is gone at the year's end, and the next year starts with the same choices if they still fit. Skills are hidden on a scale of 0–100 and shown only as words, from "only a beginning" through "a master's hand." Watching alone stops at "practiced" for skills you can figure out, and at "only a beginning" for pottery and copper until someone has shown you the fire. The village is described in words — a full village, stores adequate, defense modest, mood content — not in counts. Your standing is a phrase. After 33, so is the talk about you. The year ending also carries a short "Family this year" and "The village," so the houses stay present even in a quiet year.

You may ask one villager a year to teach you: Torv, Olna, Bren, Hesta, Gavor, or Ayos. They may take you fully, take you only part of the time, or refuse. Once a year you may offer furs to be excused from the work. The elders do not tell you their price.

**Keep to the work until something matters** skips quiet years. It stops for the omen years, the age-33 hunt, a death close to you, a birth, and anything else that has no safe default.

The game keeps an autosave on this device, and three slots you can mark from **Remember**. Memories are the journal. You cannot read or write yet; the screen is what you carry in your head.

## What this version contains

- The opening at age 20 (2000 BC) and the choice to stay with Darun or seek a teacher.
- The yearly loop: work, the points above, 0–2 events, then a one-line year ending with up to two smaller lines.
- Courtship, marriage, births, and infant loss. Parents and a wife cannot die before the end of age 33. Siblings are in mild danger. Children are not protected.
- The omen years at 29, 30, 31, and 32, then the shortage, the blackout in the wild, the waking, and who you tell.
- Play continues to age 120, in 1900 BC, and then pauses.
- After 33 the years run on to 120: family aging and deaths, children and grandchildren, raids on the village only from age 40, captivity if a fight goes badly, and the village changing around a man who does not. The only pause is at the end of age 120.

Village attacks are rejected before age 40 even if a later event file tries to schedule them. The ids are SV-052, SV-053, SV-072, SV-073, SV-118, SV-119, SV-120, SV-121, SV-161, and SV-162. A raid you choose to join (SV-075) can happen.

### Sheet rows this version plays

116 of the 175 sheet rows have a playable card, including the village life, hardship, feud, feast, wedding, and later-craft rows. Four scenes that are not on the sheet live in `src/data/extra-events.json` (`EX-teach`, `EX-birth`, `EX-lean`, `EX-friend`). 53 cards carry more than one telling, so a hunt, a season, or a sickness does not repeat the same paragraph.

SV-001 is the shape of the year ending, not a card of its own. Rows held back are the ones that would empty the village, send him across the sea, or belong to the next century (horse riders, spoke-wheeled carts, the Donets mine, the wolf-pelt brotherhood). All 175 sheet rows stay in `src/data/sheet-events.json`.

## How to add an event

Content is data. The engine does not have a function per event.

1. The sheet export lives in `data/sheets/starting-village-events.csv`. `npm run data` (also run automatically before `dev` and `build`) rewrites `src/data/sheet-events.json` and `src/data/names.json` from the CSVs.
2. Playable cards are authored in `scripts/content.mjs` and written to `src/data/runtime-events.json`.
3. You can add or replace a card without editing that script. Put an object in `src/data/extra-events.json`. An `id` that already exists replaces the built-in card. Then run `npm run data`.

A card looks like this:

```json
{
  "id": "SV-200",
  "sheetId": "SV-065",
  "implemented": true,
  "type": "popup",
  "pool": true,
  "title": "A second stranger",
  "scene": "hearth",
  "text": "Another lone man comes up the bank at dusk.",
  "minAge": 21,
  "maxAge": 40,
  "weight": 3,
  "cooldown": 5,
  "echo": "A second stranger asked for a night's shelter.",
  "choices": [
    {
      "id": "feed",
      "label": "Feed him",
      "text": "You feed him. He leaves in the morning.",
      "effects": [{ "op": "standing", "delta": 1 }]
    }
  ]
}
```

`minAge`, `maxAge`, `age`, and `storyAtAge` are the real gates. The sheet's "When it can happen" prose is kept on each row for people; the engine does not parse it at play time. Effects the engine understands include `skill`, `language`, `standing`, `suspicion`, `bond`, `mood`, `resources`, `defense`, `population`, `wealth`, `flag`, `journal`, `item`, `wound`, `queue`, `marry`, `birth`, and `deathWake`. A choice may also carry a `check` (`skill` and `dc`, or `chance`), an `injury` pair of outcomes, or a `combat` block with `win`, `hurt`, and `lose`. Skills and languages only rise. A negative skill change is ignored.

`scene` picks the colored band on the card: `village`, `hearth`, `forest`, `river`, `night`, `lights`, `hunt`, `mound`, `feast`, `storm`, `fire`, `trade`, `wedding`, `copper`, `encounter`, `revive`, `grief`, `field`.

Give a dangerous card `"quiet": true` on the choice that means "keep your head down", or set `"stopFast": true` if fast-forward must stop and ask.

## Rules that had to be guessed

The design doc and the sheet disagree in a few places, or they leave a number open. Newest decisions win. Where they still don't say, this version does the following:

- **Flint and pottery cost 5** action points as a job. The sheet proposed 4 or 5 and it was never confirmed. Apprenticeship to any of those trades still costs 7.
- **"Year 33" means the year he is 33**, which is 1987 BC, not the 33rd year since the start. Age 20 is 2000 BC. A raid on the village is allowed from age 40 onward, reading "before year 40" as the years before that birthday and "after year 40" on the sheet as the same threshold.
- **Before age 33 a lost fight or a goring costs him and may spoil the year's food.** He blacks out. He does not hear, from the telling or from himself, that he died. At 33 the same thing happens in the wild, and he wakes with the wound closed. Later losses are told the same way. Other people's deaths are stated plainly.
- **Teacher odds** are not in the design. This version uses a full apprenticeship 40% of the time, part of the time 35%, and a refusal 25%.
- **Masterful work** (85 or higher on the hidden scale) lowers that job's point cost by 1, to a minimum of 1. A full year at a trade is worth about +8 at the start and about +1 or +2 near the top. A teacher doubles that, up to the teacher's own level.
- **Courtship** is 1 point for a season of it. An afternoon with her is free, and it still moves the courtship. A walk around the village is not a yearly choice. A stash waits until he has left the first village for good.
- **The copper teacher is Ayos**, as in the design doc. The names sheet's proposed rename survived the export spelled the same way. Torv was not renamed.
- **The home map is canvas**, not Phaser or Pixi. It is one village and its walks. A scene library can wrap the travel map when that map opens.
- **Suspicion is tracked from the start and shown only after the encounter**, as a phrase.
- **Infant loss** is possible and not rare (about one birth in five or six, lower if Medra is fetched). It is not every birth. A wife does not die in childbirth in this slice.
- If you do not type a name, you are **Nerto**.

## How to add an event image

Every narrative card looks for a picture next to `index.html` (the same folder, no subfolder). The file is not inside the HTML.

Name it `scene-<eventId>.jpg`. For event `SV-080` that is `scene-SV-080.jpg`. A 3:2 frame, about 1536×1024 (1280×853 is fine), under 250 KB. The card crops it with `object-fit: cover`. Keep the protagonist's face out of the picture.

Some cards try a beat file first: `scene-<eventId>-<beat>.jpg`, then a less specific beat if there is one, then `scene-<eventId>.jpg`, then `scene-generic.jpg`. A day with Rudha and a coughing child looks for `scene-EX-wed-day-rudha-child.jpg`, then `scene-EX-wed-day-rudha.jpg`. The river crossing's fording beat looks for `scene-SV-072-fording.jpg`, then `scene-SV-066-fording.jpg`. Its armed-men beat looks for `scene-SV-072.jpg`, then `scene-generic.jpg`. Wife beats are only used when that wife is in the scene.

Portraits are separate: `portrait-<name>.jpg`, 2:3, about 640×960. The whole card is shown with `object-fit: contain`, not cropped. The names in use are `portrait-ausa.jpg`, `portrait-berza.jpg`, `portrait-rudha.jpg`, and `portrait-immortal.jpg`. A missing portrait is hidden.

Until that file exists, the card uses `scene-generic.jpg`. If a request fails, that id is remembered for the rest of the session and later cards skip the missing file. A missing generic file leaves a dark earth-tone gradient in the box.

Several events can share one picture. On the event, set `image` to the filename:

```json
"image": "scene-wedding.jpg"
```

That name is the fallback after `scene-<eventId>.jpg`. Raising a building looks for `scene-SV-045.jpg`, then `scene-building.jpg`. The alt text is the event title.

The ids and titles are listed in `docs/scene-image-ids.txt`, one scene per line.

## After he leaves

The bookmark at the top right of the title screen, labeled "Start at year 50", opens a life already at the putting-out: age 50, 1970 BC. If a save exists, it asks before replacing it. He is married to Ausa, with a teenage son and daughter. He can take all of them, only Ausa, only the children, or no one. People who come share the food on the map and age while he does not. People who stay are still alive in Danuwika.

The last step of leaving opens a painted map of Europe and the lands around it: Scandinavia, the British Isles, Iberia, North Africa to the Sahara and the Nile, Anatolia, the Levant, Mesopotamia, Arabia, the Caucasus, Iran, and the steppe east to the Urals and the Aral Sea. The drawing is coast, river, and soft country. The hex grid is hidden. It is an H3 resolution-5 grid, about 17 km across a cell, used only to measure the walk, the fog, and the data. A tap drops a pin and draws the path. The round button in the corner centers on him and zooms to the walking view. The map also centers on him when it opens.

Food is still counted per person. Open country is one day a cell, forest or hills two, marsh three, mountains four, desert two with a chance the water fails. Winter is slower. A river without a ford cannot be crossed. What he finds can be hunted, traded, joined, or used as the place for a shack. A new camp starts its own count of years. Living alone has no elders counting his face until visitors come back often enough to notice.

The country is not inside `index.html`. These files sit next to it: `world/meta.json`, `world/terrain.png`, `world/lines.json.gz`, `world/settlements.json.gz`, and `world/tiles/*.bin.gz`. `?reveal=1` lifts the fog. A long press on the words "The country" does the same. Hex outlines stay off until "Show the hex grid" is pressed in that view.

To grow the map to the whole world later, widen the box in `scripts/build-world.mjs` and run it again. Tiles are already named by their H3 parent, so new ground is new tiles, not a new program. The Black Sea and the Caspian use their modern shores. Mountain belts are named ranges, not a elevation grid. Generated village names are invented. Historical names and dates come from the settlements sheet in `data/world-src`.

On the road, **What you carry** lists kit, food, trade goods, rare finds, and marked places. Weight is 8, plus 4 for each person with him. He can drop things. Coin and silver stay hidden until 700 BC. Before that, trade is in goods.

A living village has trades and a tech level from its culture and the year. A generated village's trades are fixed by its id. A historical place is richer. After he has met them, he can see what they make, including whether there is a smithy.

Ask to stay opens a bargain. A skill they lack helps a lot. A skill they already have helps a little. Gifts leave his pack even if they refuse, and the same offer cannot be made again until he brings more, works a harvest or a hunt, or a year has passed. The screen says unlikely, possible, likely, or very likely. It never shows a percentage. His home language does not count as theirs. Word of a grave theft, or of help given on the road, reaches the next village. If they take him in, a craft they lacked can become his work there.

Hunting can add a forest fur or a steppe hide. Foraging can add flint, salt, or herbs. A walked cell can hold a salt spring, an ore outcrop, amber, or pasture, and Mark it keeps the place. The same ground gives less the more often he works it. A grave, a lame beast, or a stray animal can put something in the pack. Trading pays more where they lack the good.

On the road, time moves by season. Spring, summer, autumn, and winter are each a turn, and four of them make a year. He and anyone with him age when winter ends. Each season has 4 road actions, separate from a village's yearly points. Hunt takes 2. Forage, fishing, and a camp take 1. Travel takes 1 per leg, and a leg is one cell, or two when a spring ford is in flood or winter is on hard ground. A camp restores him and counts as shelter into the next season. Winter cuts the hunt and the gathering. With no shelter, he goes from fit to worn to weak, and someone with him can fall sick. Summer and autumn are the generous seasons. Before he lives the season, a forecast says whether food for the next one looks short, enough, or in reserve, and whether winter shelter is missing. Provisions on the road screen use those three words. Exact food days stay in the pack.

A tap anywhere on land, however far, draws the route around rivers and through fords. It is not refused for distance. The bright part of the line is as far as this season's travel reaches. The pale part is the rest. The route stays until he taps a new place, which replaces it. Hunt, forage, and camp leave it in place. A discovery pauses it. Mark it and move on, and the season keeps walking. The map says how many seasons the whole way is, and about how much food it needs. The route is saved. Joining a village returns the game to years.

A solo pack holds 12, so the kit and a few furs still leave room for finds. If it is full, the game says so and he can drop something. Food for the road starts at about ten days a person, enough for two seasons of walking. Hunting the same ground gives less each time. An empty bag wears him down, then sickens anyone with him, and can black him out. It does not kill them. A wife left behind stays his wife for five years. After that, or if news says she has died or married again, he can court.

In a village he joins, Court starts empty: he does not know anyone well enough yet. Each year he lives there, he may meet an unmarried woman of a local house, at a trade, at her family's work, at a rite, at the river, or in the harvest. She enters the pool as "Name, the potter's daughter," or whatever her house is. A look, or a rarer open admission, can happen even when he is not courting. Her family starts unlikely to agree. Years in the village, and a trade they lack, move that toward possible, likely, or very likely. Gifts, what the road has heard of him, and his standing still count. The words are never a percentage. Marriage and children then follow the same rules as at home. Suspicion in that village starts over and counts from the year he arrived: the face, the rumor, the asking, and the putting-out come on the same span of years as they did in Danuwika. Danuwika's own courtship is unchanged.

## Layout

`src/engine` is the year, the effects, and the gates. It does not know about HTML. `src/ui.ts` and `src/map.ts` are the screen. `src/data/runtime-events.json` is what a played year reads. `data/sheets` is the source export of the Starting Village sheet.
