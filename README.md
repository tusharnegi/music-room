# Music Room

My music and projector room, scanned with an iPhone 17 Pro (LiDAR, Scaniverse) and rebuilt in the browser with three.js.

**Live:** https://tusharnegi.github.io/music-room/

| App | Folder | What it does |
|---|---|---|
| Studio | `studio/` | 17 design concepts, a 139-piece furniture catalogue (search, add, drag, rotate, copy, delete), mood lighting, wall finishes, door-clearance warnings and a fly-through drone |
| Walk | `walk/` | Third-person game in the photo-textured scan: sit, play piano/guitar/drum, projector, jump onto furniture, Wonderland door |
| Model | `model/` | The same game in a clean, fully modelled version of the room |
| Planner | `planner/` | First layout tool: four arrangements, real-scan overlay, door-swing arcs |

## Room measurements (from the scan)

Coordinates are metres. `x` runs along the room from the entrance (−2.40) to the screen wall (4.07); `z` runs across from the alcove wall (−1.73) and left wall (−0.62) to the wooden-door wall (2.74). Ceiling 3.0 m.

## Working on it

There is no build step. Each app is one self-contained `index.html`; three.js r128 loads from cdnjs/jsDelivr.

```sh
python3 -m http.server 8000   # then open http://localhost:8000
```

Serve over HTTP (not `file://`) so the scan files (`*.glb`, `*.jpg`) can load.

### Adding a catalogue piece to the Studio

Pieces live in the `CAT` object in `studio/index.html`. Each entry is:

```js
myPiece:{n:'Display name',c:'Category',w:0.6,d:0.4,f:o=>{ /* return a THREE.Group, origin on the floor, front = +z */ }}
```

`w`/`d` are the footprint in metres (used for selection, clearance warnings and drag). Add `mount:true` for wall-hung pieces and `isNew:1` for the NEW tag. Optional `g.userData.anim=(t,dt)=>{}` animates it.

Saved layouts live in each visitor's browser (`localStorage`), per design.

## Files

- `planner/scan.glb`: LiDAR mesh with a 2K texture (7.5 MB)
- `walk/geo.glb`: LiDAR mesh geometry (6.7 MB), with `tex2k/4k/8k.jpg` textures loaded by screen size
