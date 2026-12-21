# Features: brainstorm, review, build

The working list for what comes next. Nothing here is approved until its status says so.

## How this file works

| Status | Meaning | Who moves it on |
|---|---|---|
| 💡 Idea | Worth discussing | Tushar: approve, change or drop |
| ✅ Approved | Agreed, ready for a short design | Claude: writes the design under "Designs" |
| 📐 Design ready | Design written, waiting for review | Tushar: approves the design |
| 🔨 Building | Being implemented | Claude |
| 🚀 Live | Pushed and checked on the live site, desktop and phone size | Done |
| ❌ Dropped | Decided against, with the reason in the decision log | Done |

Small bug fixes (size S in section 1) can skip the design step.

**Size:** S = a small edit in one app. M = a new piece of UI or logic. L = several parts, or touches several apps.

## 1. Mobile fixes

From the check on 21 Dec 2026: live site in an emulated phone (375 × 812 portrait; Studio and Walk also at 740 × 360 landscape). All five pages load without console errors or sideways scrolling, and Walk picks the lighter 2K texture. Not yet tried on a real phone, so frame rate, pinch gestures, sound and Safari are unknown.

| ID | App | Problem | Proposed fix | Size | Status |
|---|---|---|---|---|---|
| M1 | Studio | The catalogue is about 2,500 px down the page. Tapping a piece adds it to a 3D view that has scrolled out of sight, so nothing seems to happen | Keep the 3D view pinned at the top and put Designs / Mood / Walls / Catalogue in tabs below it | M | 🚀 Live |
| M2 | Studio | With a piece selected, "Done" sits off the right edge (starts at 393 px on a 375 px screen) | Icon buttons, or two rows, so every action fits | S | 🚀 Live |
| M3 | Studio | A tap on the sofa selected the string lights hanging in front of it | Prefer floor pieces over ceiling pieces when both are under the finger | S | 🚀 Live |
| M4 | Walk, Model | In portrait, the Jump button covers the "3rd person" button | Move the status row to the top on phones | S | 🚀 Live |
| M5 | Studio | In landscape the 3D view is only about 220 px high, with the panel below it | Side-by-side layout for short, wide screens | S | 🚀 Live |
| M6 | Studio, Planner | View buttons wrap onto 2 to 3 rows and cover the room | One row that scrolls sideways | S | 🚀 Live |
| M7 | Studio | Mood and category buttons are 33 px high and paint swatches 28 px, which is small for a thumb | At least 44 px on touch screens | S | 🚀 Live |
| M8 | Walk, Model | Once in the room on a phone there was no way out | An "All rooms" button that is always on screen | S | 🚀 Live |

M1 to M7 went live on 21 Dec 2026 (commit `097a719`). Tushar tried them on a phone the same day and they passed, apart from M8. M8 and F3 went live later that day (commit `9f08f5b`).

## 2. Feature ideas

### Studio: planning the real room

| ID | Feature | Why | Size | Status |
|---|---|---|---|---|
| F1 | **Undo / redo** | Delete is instant and can't be reversed; the only way back is resetting the whole design | M | 💡 Idea |
| F2 | **Share link** | Designs live only in one browser. Put the layout in the URL so it opens on any phone, with no server | M | 💡 Idea |
| F3 | **Save my own designs** | Edits overwrite one of the 17 variants. Add "Save as…" with a name, rename and delete | M | 🚀 Live |
| F4 | **Shopping list and budget** | Turn "In this design" into a list with editable prices, a total, and copy/print | M | 💡 Idea |
| F5 | **Measure and clearance** | Show the gap to walls and nearby pieces while dragging; flag walkways that are too narrow | M | 💡 Idea |
| F6 | **Custom-size piece** | A plain box with your own width, depth and height, for furniture you are thinking of buying | S | 💡 Idea |
| F7 | **Snap to wall and align** | Quicker, tidier placement, especially with a thumb | M | 💡 Idea |
| F8 | **Save a picture** | Download the current view as a PNG to send to family or a carpenter | S | 💡 Idea |
| F9 | **Compare two designs** | Flip between, for example, "today" and "Vinyl Lounge" from the same camera | M | 💡 Idea |

### Studio: music and projector

| ID | Feature | Why | Size | Status |
|---|---|---|---|---|
| F10 | **Projector planner** | Show the beam, picture size and viewing angle from each seat, and what blocks the beam | L | 💡 Idea |
| F11 | **Speaker placement guide** | Show the listening triangle and best seat for the speakers you placed | M | 💡 Idea |
| F12 | **Playable instruments in Studio** | Walk already has piano, guitar and drum sounds; reuse them in the design tool | M | 💡 Idea |

### Walk and Model

| ID | Feature | Why | Size | Status |
|---|---|---|---|---|
| F13 | **Walk inside a Studio design** | Design it, then walk through it as the hero instead of only by drone | L | 💡 Idea |
| F14 | **Your own film on the projector** | Pick a video from the device to play on the screen. It stays on the device | M | 💡 Idea |
| F15 | **Record and loop** | Record a short piano, guitar or drum take and layer it | L | 💡 Idea |

### Whole site

| ID | Feature | Why | Size | Status |
|---|---|---|---|---|
| F16 | **Install as an app, works offline** | Home Screen icon, and no repeat download of the scan | M | 💡 Idea |
| F17 | **View in the real room (AR)** | See a piece at true size through the phone camera. Needs a trial first: iPhone and Android need different file formats | L | 💡 Idea |

## 3. Suggested order

1. **Usable on a phone:** M1 to M7
2. **Safe to experiment:** F1 undo, F3 own designs, F2 share link. All three build on the same saved-layout format, so they belong together
3. **Helps you buy:** F6 custom size, F5 clearance, F4 shopping list
4. **The fun one:** F10 projector planner or F13 walk inside a design

## 4. Questions for Tushar

1. Who is this mainly for: you planning the real room, or something to show people?
2. Which phone and browser should be the test target?
3. For F4: are prices in ₹, typed in by you?
4. For F10: what are the projector model and its throw ratio?
5. Should Planner stay as it is? Studio now covers most of what it does, so new work could skip it.

## 5. Ground rules

- Static site: no build step, no server, no npm runtime dependencies.
- three.js stays on r128 unless upgrading is approved as its own item.
- Layouts already saved in a browser (`mrs-<id>`) must keep working.
- Original characters only.
- Every feature is checked on desktop and at phone size before it is marked 🚀 Live.

## 6. Designs

Written here once an item is approved. Template:

```md
### F0 Name
- **Goal:** the one thing it lets you do
- **How it works:** steps from the user's side, with a sketch
- **Changes:** files and functions touched, and any change to saved data
- **Done when:** a list that can be checked
- **Left out:** what this version won't do
```

### M1 Studio panel on phones
- **Goal:** see a piece land in the room the moment you add it.
- **How it works:** the page itself no longer scrolls. The room stays on top, four tabs sit under it, and only the tab's content scrolls.

```text
+---------------------------+
| Overview  From the door > |
|                           |
|      3D room (55%)        |   always visible
|                           |
| [ selected piece bar ]    |
+---------------------------+
| Designs  Look  Add  Room  |   tabs, 44 px high
+---------------------------+
| Search pieces...          |
| Audio  Seating  Tables    |   only this part scrolls
| [Turntable] [Vinyl crate] |
+---------------------------+
```

| Tab | What's in it |
|---|---|
| Designs | "All rooms" link, title, 17 variants, description of the current one |
| Look | Mood lighting, wall colour, accent wall |
| Add | Search, categories, catalogue |
| Room | Pieces in this design, warnings, reset |

- **Changes:** `studio/index.html` only: tab buttons, the phone CSS, and a small tab switcher. No change to saved layouts.
- **Sideways phones:** the panel stays beside the room, with the same tabs.
- **Desktop:** unchanged, one long panel and no tabs.
- **Done when:** adding a piece from "Add" shows it selected in the room without scrolling; each tab keeps its scroll position; desktop looks the same as before.
- **Changed while building:** the intro text in "Add" is hidden on small screens, so pieces show without scrolling. Narrow desktop windows (860 px or less) get the tabs too.
- **Left out:** dragging a piece from the catalogue straight into the room; a panel you can resize by swiping.
- **To check on a real phone:** that the on-screen keyboard leaves room for search results.

### F3 Save my own designs
- **Goal:** keep your own layouts next to the 17 built-in ones.
- **How it works:** "Save as my own design" under "My designs" copies what is on screen under a name you choose, and switches to it. Later changes save as you make them. Own designs can be renamed, copied and deleted (with a confirmation).
- **Changes:** `studio/index.html` only. New saved entry `mrs-mine`, a list of `{id, name, base}`; each layout is stored under `mrs-<id>` in the existing format, so older saved layouts are untouched.
- **Done when:** a saved design survives a reload; renaming keeps the layout; deleting removes only that design; a blocked or full browser store gives a clear message.
- **Left out:** moving designs between devices (F2 share links). Clearing browser data deletes them.

## 7. Decision log

| Date | Item | Decision |
|---|---|---|
| 21 Dec 2026 | – | File created; mobile check recorded in section 1 |
| 21 Dec 2026 | M1–M7 | Approved. M2–M7 built as small fixes; M1 designed first because it changes the layout |
| 21 Dec 2026 | M3 | Only string lights give way to furniture behind them. Compact ceiling pieces, such as the disco ball, still take the tap |
| 21 Dec 2026 | M1 | Four-tab design approved and built |
| 21 Dec 2026 | F3 | Approved ahead of F1 and F2, built without a separate design review |
| 21 Dec 2026 | F3 | "Reset" is hidden for own designs, because it would wipe the layout back to the design it was copied from |
