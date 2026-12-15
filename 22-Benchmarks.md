# Benchmarks

How fast DevCore UI is, measured in a built Windows player next to Unity's two UI systems, uGUI and UI Toolkit.
In every table, lower is better. The screens and pages measured here were built for the benchmark: they are test
content, not part of the package.

## The two machines

Our first benchmark ran on our old PC. Since then we have improved the engine and fixed some bugs. We also upgraded
our PC between the two runs, and we no longer have access to the old one, so its tests can't be run there again.
Both benchmarks are on this page, each with the machine it was measured on. Compare the three UIs within one table,
not numbers from different machines.

| | First benchmark | Current benchmark |
|---|---|---|
| Processor | Intel Core i7-7700 (4 cores, 8 threads, 3.6 GHz) | AMD Ryzen 7 9800X3D (8 cores, 16 threads) |
| Graphics card | NVIDIA GeForce RTX 3060 Ti (8 GB) | NVIDIA GeForce RTX 3060 Ti (8 GB) |
| Memory | 32 GB DDR4-2400 | 32 GB DDR5-6000 |
| System | Windows 10 | Windows 11 Pro |
| Unity | 6000.3.8f1 | 6000.3.30f1 |
| Player | URP, Mono, Direct3D 12, 1920 x 1080, frame cap off | URP, IL2CPP and Mono, Direct3D 12, 1920 x 1080, frame cap off |

## Current benchmark: one game screen in three UIs

A whole game screen, built the same in all three UIs: a HUD (a player frame with three bars, 12 buffs, a small
map with 40 moving markers, the match clock, 4 quests, 8 chat lines, a hotbar of 10 slots, 16 floating damage numbers)
and an inventory (48 slots, the gold, the stats). That's about 330 boxes and texts, and every UI draws the same
picture. Each one is built the way its makers recommend for a game.

The UI's share of the frame in milliseconds.

**IL2CPP** (what a shipped game runs)

| | DevCore UI | UI Toolkit | uGUI |
|---|---|---|---|
| HUD playing | 0.156 | 0.216 | **0.147** |
| HUD playing, inventory open and changing | **0.152** | 0.218 | 0.160 |
| Everything shown, nothing changing | **0.024** | 0.052 | 0.058 |
| Inventory opened or closed every 20th frame | **0.155** | 0.219 | 0.165 |
| Whole view built again every 30th frame | **0.148** | 0.171 | 0.319 |

**Mono**

| | DevCore UI | UI Toolkit | uGUI |
|---|---|---|---|
| HUD playing | 0.179 | 0.241 | **0.163** |
| HUD playing, inventory open and changing | 0.182 | 0.244 | **0.170** |
| Everything shown, nothing changing | **0.022** | 0.047 | 0.053 |
| Inventory opened or closed every 20th frame | 0.191 | 0.248 | **0.177** |
| Whole view built again every 30th frame | **0.209** | 0.212 | 0.377 |

A few notes on reading these:

- While the HUD plays, DevCore UI and uGUI are within a hundredth or two of a millisecond of each other. That's
  less than one run differs from the next. Both are ahead of UI Toolkit.
- A screen that stands still costs DevCore UI less than half of what it costs the other two.
- Building the whole view again costs DevCore UI less than half of what it costs uGUI.
- Nothing is allocated per frame while the HUD plays.

## First benchmark: texts, bars and markers

Three UI systems each showing the same page and making the same change in every frame, on the first machine.

| | |
|---|---|
| DevCore UI | The page as anybody would write it: CSS, one view |
| UI Toolkit | A panel at scale 1 with the default runtime theme, styles from a style sheet, moving elements marked `DynamicTransform` (Unity's recommended setting for them) |
| uGUI | Built the cheapest way we know: one screen-space canvas, everything at fixed places (no layout components, no mask, no raycast targets), texts given their characters without a string |

The UI's share of the frame in milliseconds.

| Every frame | DevCore UI | uGUI | UI Toolkit |
|---|---|---|---|
| 200 texts change | **0.89** | 3.45 (`Text`), 5.23 (TextMeshPro), 12.05 (TextMeshPro in layout groups) | 8.02 |
| 300 bars change their width | **0.89** | 2.36 | 5.41 |
| 300 bars are scaled | **0.39** | 0.45 | not measured |
| 1,000 markers move | 1.00 | **0.89** | 2.05 |

```
200 texts changing every frame (ms, lower is better)

DevCore UI             █ 0.9
uGUI Text              ████ 3.4
uGUI TextMeshPro       ██████ 5.2
UI Toolkit             █████████ 8.0
uGUI TMP + layout      █████████████ 12.1
```

- Texts. DevCore UI is 3.9 times faster than uGUI's legacy `Text`, 5.9 times faster than TextMeshPro and 9 times
  faster than UI Toolkit. The row with layout groups is there because that's what uGUI needs to match what the CSS
  page does anyway, where the parts of a row follow each other's width.
- Bars. By width, 2.6 times faster than uGUI and 6 times faster than UI Toolkit. By scale, DevCore UI and uGUI are
  level.
- Markers. DevCore UI and uGUI cost the same here (the gap is smaller than the difference between two runs). UI
  Toolkit costs twice as much.
- Draw calls. DevCore UI adds 3 draw calls to the scene in every row. UI Toolkit adds 400 for the texts and 600
  for the bars.
- Memory. The managed heap doesn't grow while any of these run.

### What the engine costs by itself

The engine's own time per frame in the same player, on the first machine.

| Scenario | Engine time per frame |
|---|---|
| An empty page | 0.03 ms |
| Idle: a shop page of 400 cards (1,600 elements) | 0.03 ms |
| A game UI playing: HUD and a map changing (1,450 elements) | 0.20 ms |
| The same with an inventory open and changing | 0.35 ms |
| The same, with a tooltip added or removed every 4th frame | 0.40 ms |
| 1,000 markers moved every frame | 0.48 ms |
| Timers: 200 texts changing every frame | 1.22 ms |
| Timers showing whole seconds: 200 texts set, 3 or 4 changing | 0.09 ms |
| Health bars: 300 widths changing every frame | 1.32 ms |
| Health bars: 30 of 300 widths changing in a frame | 0.23 ms |
| Health bars: 300 fills scaled every frame | 0.44 ms |
| Long list: 10,000 virtual rows scrolled every frame | 0.11 ms |
| Transitions: 200 tiles changing color and scale | 0.23 ms |
| Three world panels, each changing every frame | 0.40 ms |

A frame costs what changed. A page of 1,600 elements where nothing changes costs the same as an empty page.

"200 texts changing every frame" is the worst a page can be asked for, with every value new in every frame, and no
game does that. The rows next to it change the way a game's do (timers showing whole seconds, a tenth of the bars
per frame). Read a game's cost from those, and the engine's limits from the others.

A game at 60 frames per second has 16.7 ms per frame. A complete game UI with a HUD, a map and an open
inventory took 0.35 ms of that, or 2.1%.

## How the numbers are measured

- The UI's share is the frame time with the UI, minus the frame time of the scene alone, measured just before.
- Each number is the median of three runs.
- A graphics card lowers its clock during a long run, so whatever is measured first reads a little high. Small
  differences between two UIs in one table say little.

## Measuring your own UI

- Add **DevCore → UI Stats Overlay** to see the engine's time, draw calls and allocations in a corner of the screen.
- Read `CoreEngine.Stats` from code.
- Measure in a player, or in the editor with release code optimization. Debug code is several times slower.
- Compare a change with a baseline measured in the same session. A machine's speed drifts by 10 to 15% over a day.

---

Previous: [API reference](21-API-Reference) | [Contents](Home) | Next: [Questions and answers](23-FAQ)
