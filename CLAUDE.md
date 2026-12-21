# Music Room — handoff notes

Context carried over from a Claude chat (Dec 2026). Claude Code reads this file automatically.

## What this is
A static site (no build step) showing Tushar's music/projector room, rebuilt in 3D from a LiDAR scan (iPhone 17 Pro + Scaniverse). Four apps plus a hub page:

| Path | App | Notes |
|---|---|---|
| `index.html` | Hub | Four cards, each with a small canvas floor plan; footer links to the repo |
| `studio/` | **Music Room Studio** (main app) | Design tool: 17 layout variants, 139-piece furniture catalogue, moods, wall finishes, drag/rotate/copy/delete, free-flying drone walk mode |
| `walk/` | Music Room Walk | First-person/third-person walk through the *real* scan (`geo.glb` + `tex2k/4k/8k.jpg`) |
| `model/` | Music Room Model | Clean modelled version of the room with a hero, jumping, and a door that opens to "Wonderland" |
| `planner/` | Planner | First draft: the raw scan (`scan.glb`) with simple placement |

three.js **r128** from CDNs: `cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js` and `cdn.jsdelivr.net/npm/three@0.128.0/examples/js/...` (OrbitControls, GLTFLoader, RoundedBoxGeometry, RoomEnvironment). `.nojekyll` is present for GitHub Pages.

Run locally: `python3 -m http.server 8000`, then open http://localhost:8000. The GLBs are loaded with fetch, so `file://` won't work.

## Deployment (live since 21 Dec 2026)
- Repo: `https://github.com/tusharnegi/music-room.git` (public), branch `main`.
- Live site: https://tusharnegi.github.io/music-room/. GitHub Pages deploys from `main`, folder `/` (root), so every push to `main` updates it.
- Checked at launch on desktop: the hub and all four apps load, including the GLBs and textures. Also checked at emulated phone size: layout issues M1 to M7 in `FEATURES.md` are fixed and live. Not tried on a real phone.
- Studio on small screens (860 px wide or less, or a phone held sideways): the room stays pinned and the panel shows one tab at a time. New panel sections need a `data-tab` of `designs`, `look`, `add` or `room`.
- Upcoming work: `FEATURES.md` holds ideas, statuses and designs. Build only what Tushar has approved there.

## Room coordinate frame (metres)
- x: entrance wall `X0=-2.40` → screen wall `X1=4.07`. The screen is on x=4.07, centred at z≈1.1.
- z: alcove wall `ZE=-1.73`, left wall `ZL=-0.62`, door wall `ZR=2.74`.
- Alcove step / gym door at `XS=0.90`. Ceiling `H=3.0`.
- Wooden double door spans x -1.5..0.5 on the door wall and swings 1 m into the room. Keep that zone clear.

## Studio internals (`studio/index.html`)
- **Catalogue:** `CAT.key = {n, c, w, d, f: o => THREE.Group, mount?, flat?, isNew?, party?}`. `n` is the name, `c` the category, `w`/`d` the footprint, `f` builds the mesh.
- Animation hooks: `g.userData.spin` spins a part; `g.userData.anim = (t, dt) => {}` is called every frame.
- **Categories:** `CATS`, starting with 'Audio'. A search box `#catSearch` filters across all categories. New pieces show a NEW tag.
- **Variants:** array `V` of `{id, name, isNew?, items: [[type, x, z, rotDeg, opts, y]]}`. There are 17: today, hangout, cafe, stage, royal, library, speakeasy, cinema, zen, arcade, studio, garden, sports, mehfil, creator, yoga, listening ("Vinyl Lounge", the newest).
- `warnFor` flags pieces that block the door, the walls or the entrance. Ceiling items such as `edisonCluster` are excluded. Known real warning: in the "today" variant the recliner blocks the wooden door.
- Layouts persist in localStorage (`mrs-<id>`, `mrs-last`). The user's own designs are listed in `mrs-mine` as `{id, name, base}`, with ids starting `my-`.
- **Added in Dec 2026 (45 pieces):**
  - Audio: turntable, vinylCrate, hifiRack, floorSpeakers, bookshelfSpeakers, subwoofer, soundbar, jukebox, gramophone, reelDeck, headphoneStand, djBooth, karaokeSpeaker.
  - Stage & music: grandPiano, synth, bassGuitar, cello, violinWall, pedalboard, musicStand.
  - Seating: rockingChair, papasan, sectional, chaise, ottoman.
  - Tables: nestingTables, consoleTable, diningSet, chessTable.
  - Lighting: lavaLamp, tripodLamp, edisonCluster, moonLamp, wallSconces, neonGuitar.
  - Decor: globeBar, floorMirror, wallClock (shows live time), pampas, tapestry, fireplace.
  - Fun: poolTable, airHockey, pinball, kegerator, retroTV.

## Conventions
- Each app page has a single `<html>/<head>/<body>` and a "← All rooms" link (`.home-link`, href `../`) back to the hub.
- Keep the site static and self-contained: no bundler, no npm runtime deps.
- Characters must be original designs. No copyrighted characters (e.g. Spider-Man was declined).

## Owner preferences
Tushar is a Java backend lead. He wants direct, brief, practical answers, likes structured lists and visuals, and prefers to see the design before execution.
