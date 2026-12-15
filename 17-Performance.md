# Performance

The engine is built for UI that changes every frame: timers, health bars, maps with moving markers, damage numbers. A page that
doesn't change costs about 0.03 ms a frame whatever its size, a change costs roughly what it touches, and nothing is
allocated per frame, so the garbage collector never runs because of the UI.

Most of that you get without doing anything. This page covers the rest: which changes are cheap, which aren't,
and how to measure.

## When the UI updates

UI events (clicks, keys) are delivered before your `Update`. Only devices that sent something are read, and none
at all while the game has switched the UI's input off ([Input](11-Input#what-the-game-decides)). Everything you
change during the frame is applied in one go after `LateUpdate`. You never have to call an update yourself.

That update runs in steps: input, reactivity (`[Tick]` values, effects, the state that changed), animations, style,
layout, paint, and the mesh that's drawn. Each step touches only what changed, and a step that nothing reaches is
skipped.

![A frame in which nothing changed: every step skipped, 0.03 ms](images/perf-frame.png)

## What's cheap and what isn't

### Nearly free

- `transform`, `translate`, `rotate`, `scale` and `opacity`, whether they come from typed setters, `style:`
  directives, CSS transitions or animations. They aren't styled, laid out or painted again. Move things this way. In
  a component that's `style:translate="{x}px {y}px"` for a marker, `style:scale="{fill} 1"` for a bar's fill and
  `style:opacity={alpha}` for a fade. Whatever else the element's style holds doesn't matter, and a frame that also
  changes one of those other things (a gauge that turns and takes another color past a threshold) paints that
  element alone.
- One thing to know about `opacity`. A floating number, a toast or a tooltip (anything positioned or transformed)
  fades without a paint. An element that is neither paints the page when its opacity leaves 1 and when it comes
  back; give one that fades often `will-change: opacity`. To show and hide something, use `display` or
  `visibility`, not an opacity of 0: at 0 nothing of it is drawn, but it's still styled and laid out.
- A number whose digits change and nothing else, such as a timer, a score or a percentage: it isn't laid out again,
  the new digits are written over the old ones. This only works when all digits have the same width, so give
  counters `font-variant-numeric: tabular-nums; font-kerning: none`. Many fonts pull a 7 or a 1 towards its
  neighbour, which makes "47" narrower than "48", and then every step costs a layout. Some weights of a font have
  equal-width digits and others don't, so look at your counter with a 7 and a 1 in it.
- Plain colors and backgrounds on a box that keeps its size.
- Showing a tooltip, a toast or a menu (`position: absolute` or `fixed`) that has been shown before: nothing is
  built and nothing is allocated, pictures and icons in it included. When something in it changed while it was
  away (another icon, a text, a bar's length), only that part is built again. Keep the element and show it again (a
  class that sets `display: none` or `visibility: hidden`, or `{#if (open) keep}`) instead of building a new one
  each time.
- An `{#if}` or a `{#switch}` written with `keep` (`{#if (open) keep}`) whose condition flips often: a panel that
  opens and closes, the icon of a slot whose item changes, a tab. What was shown is put aside and shown again as it
  is, so nothing is built and nothing allocated ([Conditions and lists](05-Conditions-and-Lists#keeping-what-was-shown-keep)).
- Hundreds of positioned boxes (item counts, badges, markers) cost nothing while they don't change. Only those
  around a change are placed again.
- A CSS animation that never ends, like a spinner or a pulsing marker, on a page where other things change every
  frame (a counter, a bar). It's handed to the graphics card once, and costs again only when the animated element
  itself, or a box around it, changes its place, size or style.
- A CSS animation of values that can't be mixed (`visibility`, `pointer-events`, `text-align`: a marker that blinks
  by `visibility`) costs nothing between the moments its value changes.
- A block of text given another width, its own or that of the panel it's in (a panel dragged wider, a column that
  opens): its lines are broken again and nothing else is redone, in any script. A page of text keeps up with a panel
  that's resized every frame.
- The cells of a grid or the rows of a keyed list in another order, or after one of them left: no cell is built or
  laid out again. They're placed, and whatever is positioned inside a cell (a picture, a count in its corner) moves
  with it.
- Colors and sizes kept in CSS variables (`var(--accent)`) cost the same as writing the value out.
- An animation or transition inside an element that isn't displayed (`display: none` on it or on an element around
  it, like a panel hidden with a class) costs nothing, as in a browser. Its animations wait and start from their
  beginning when the element is displayed again, so whatever a panel holds animates in each time the panel is
  shown. Transitions are cancelled, and none starts while the element appears.
- A view with an **Update Rate** (a scoreboard in the world, name tags) costs nothing in the frames between its
  updates ([Apps and views](02-Apps-and-Views#a-view-that-changes-slowly)).
- The mouse cursor changing as it crosses elements (`cursor: pointer` on buttons): one call to Unity per change.

![A spinner and pulsing markers: handed to the graphics card once, then nothing on the processor](images/perf-gpu.png)

![Digits of one width: a score that climbs changes only its glyphs](images/perf-digits.png)

### Cheap

- Text from `{expr}` or `Text.SetData`. Nothing is allocated. Give a counter's box a set width so its neighbours
  don't have to move when the text gets wider. When a text does change its length, what it pushes along (the unit
  after a number, the label next to it, an icon in the same chip) is painted again where it is, not the whole page.
- `width` and `height` through a typed setter, for example `Style.Set(CssPropertyId.Width, 40, CssUnit.Percent)`.
  Good enough for bars, although scaling a fill is still about four times cheaper than resizing it.
- A class toggled on one element.
- A transition of `scale`, `translate`, `rotate` or `transform` on an element that doesn't have a transform of its
  own (a button that grows on hover) paints the page once when it starts and once when the element is back where it
  was. On an element that always has one (a bar's fill with a `scale`, a marker with a `translate`), nothing is
  painted at all.
- An animation or transition that goes beyond the simple ones: more than two keyframes, a property other than
  `opacity`, `translate`, `scale`, `rotate`, `transform`, `background-color` and the border colors, a
  `transform` that isn't one move, one turn and one scale in that order (a skew that changes, two lists of
  different functions, anything in 3D), or a box that clips (`overflow`) or has an effect of its own (a pulsing
  panel with a scroll area, a film strip). It costs a few numbers per element per frame and allocates nothing. A
  property that needs layout (`width`, `left`) lays out. A pulse of opacity
  (`0%, 100% { opacity: 1 } 50% { opacity: 0.35 }`, linear or `ease-in-out`) still runs on the graphics card. The
  stats overlay counts these elements (**Animated: GPU / CPU / waiting**), and the Inspector's Performance tab names
  each one with the reason.
- An SVG with animations inside it (an animated icon) is drawn again in every frame its animations move. Nothing
  of the page is laid out or painted for it and nothing is allocated. A small icon is cheap (a 23 px loading icon is
  about 0.06 ms a frame), and a spinner turned by a CSS animation instead costs nothing
  ([Icons and SVG](14-Icons-and-SVG#animations-inside-an-svg)).
- A frame where only a little changes (a few texts, a few bars, a hover) costs those few things, no matter how many
  elements the page has.
- `fill`, `stroke` and the other values of an SVG's drawing, set or animated on an element around SVGs (a panel
  whose icons take another color): the SVGs in it are painted again, and nothing else.
- `color`, or another value that elements inherit (a line height, a letter spacing, a text shadow), animated or in a
  transition on an element with elements in it: a button with an icon and a label whose color changes on hover. It's
  written every frame for the element and each element inside, and their texts are painted again where they are.
  Nothing is allocated while it runs or when it runs again; the first time, each element inside takes about 2 KB,
  once. Many alike that change together (the entries of a menu) are styled once for all of them, and
  `transition: all` costs no more than `transition: color` here.

### Costs more

- `left`, `top`, `margin`, font size, and sizes set as strings or through a class. These need layout for the box
  and for whatever depends on it.
- Adding or removing elements (`{#if}`, `{#each}`, `AppendChild`, `Remove`) or switching `display: none`. That
  element is built and its container is laid out again. The rest of the page is left alone.
- An `{#if}` or `{#switch}` without `keep` builds what it shows each time it changes (a small icon is about 10 KB).
  Fine for something shown once in a while, wasteful for something that flips all the time.
- A class on the body that switches a theme. Every element is restyled, which is fine once but not every frame.
- A CSS variable set on an element (`.rare { --rarity: ... }`, `style:--accent={color}`) restyles that element and
  everything under it when the value changes. Set variables high up for themes and low down for one item's color.

### Keep out of per-frame code

- String setters like `Style.SetProperty("left", "10px")` or `SetAttribute("style", ...)`. They parse and allocate.
  Use the typed `Style.Set(CssPropertyId.Left, x, CssUnit.Px)`.
- `{@html}`, strings built in templates (`{"Level " + n}`) and LINQ in `[Derived]`. They allocate. Use
  interpolation (`Level {n}`) and plain loops.
- Animated `font-size`. Every new size is shaped and drawn again (about 4 KB a size). Use `transform: scale()`,
  or `-devcore-text-rendering: sdf`.

![Typed setters and interpolation keep the managed heap flat](images/perf-typed.png)

## Draw calls

A page is one draw call. Two kinds of things add more:

- `opacity` below 1, an opacity animation while it's running, `will-change: opacity`, `filter`, `backdrop-filter`,
  `mask`, `mix-blend-mode` and `background-clip: text`. An element with one of these is drawn on its own, as a
  layer. While nothing in it changes it's kept as it is and costs one draw call, also while it scrolls or fades. In
  a frame where something in it changes it costs about four. That's fine for a panel that fades. For lots of small
  things that change (dots on a map, messages coming in) use a color, a `scale`, a `translate`, a `text-shadow` or,
  on icons, one `drop-shadow()`. Once a fade-in has finished it costs nothing extra.
- `<unity-camera>`, `<unity-prefab>`, `<unity-model>`, `<video>` and `-unity-material` take a draw call each, plus
  their own rendering. `<unity-texture>` takes a draw call while it can be seen, and renders nothing. Give such an
  element its own `border-radius` rather than putting it in a rounded parent with `overflow: hidden`.

Some of these cost nothing at all:

- A faded element that holds one thing (a line of text, one icon, a box of one color without a border) takes the
  opacity itself and stays in the page's draw call.
- A `filter` that only changes colors (`grayscale()`, `invert()`, and `brightness()`, `contrast()` and `saturate()`
  up to 1) on an element with no other effect inside is drawn with the page: a hundred locked cards, gray and dark,
  stay in the page's one draw call.
- One `drop-shadow()` on an icon, an inline `<svg>` or an `<Icon>` that has no background, border or round corners
  of its own and isn't faded, whatever the shadow's color, offset and blur.
- `background-blend-mode`, and `background-clip: text` with one gradient, picture or color behind plain letters.

A layer that isn't showing costs nothing: in a long list of cards with a `filter`, only the cards the list shows
count. A card whose content keeps changing (a timer on it, an animation in it) costs its four every frame, and so
does one larger than 512 x 512 pixels, one cut by the edge of its list or of the screen, and one that blends with
what's below it (`mix-blend-mode`, `backdrop-filter`). For many of those at once, a darker color or a box drawn
over the card is far cheaper than a `filter`. What's kept for layers takes up to 32 MB of video memory (about 4 MB
per thousand small ones), and it's given back with the rest of a view's memory.

`backdrop-filter` (a glass panel) copies and filters what's below it every frame, since that may have changed. A
few panels cost little; don't put it on every row of a list.

To see what makes a page more than one draw call, call `UIView.DescribeDrawCalls()`: it names each layer with the
element that makes it and why (an opacity below 1, a filter, a mask...), and each camera picture, video or texture.
It walks the whole page, so use it when you investigate, not every frame. The Inspector's **Layers** tab shows the
same ([Editor tools](19-Editor-Tools#inspector)).

## The screen's UI

The UI on the screen is kept as a picture. Each frame only what changed is drawn again: where a marker was and where
it is now, the digits of a clock that changed, a bar that fills. A HUD that stands still draws none of its pixels.
This matters most on a weak graphics card, which pays for every pixel of every box, letter and shadow drawn over the
game's image.

A HUD of five panels, a small map and nine slots at 1920 x 1080, on an RTX 3060 Ti:

| The HUD | Time on the graphics card |
|---|---|
| Drawn whole every frame | 0.23 ms |
| Kept, standing still | 0.08 ms |
| Kept, its clock changing | 0.09 ms |
| Kept, six things in different places changing every frame | 0.12 ms |
| A frame that draws all of it again (a panel comes or goes) | 0.19 ms |

- The picture takes a texture of the screen's size (8 MB at 1920 x 1080). **Keep Screen Picture** in
  [Engine Settings](03-Engine-Settings#rendering) (`CoreEngine.KeepScreenPicture`) switched off draws the pages
  whole every frame instead.
- `CoreEngine.Stats.PixelsDrawn`, and each view's `FrameStats`, say how many pixels of the screen's UI a frame drew.
- A page with a `backdrop-filter` or a `mix-blend-mode` that reads the game's image is drawn whole every frame (with Browser blending, below).
- Unity content in a page is drawn again when it shows another picture: a texture whose pixels Unity updated
  (`Apply`; after writing one another way, call `texture.IncrementUpdateCount()`), and a render texture (a
  camera's picture, a video) every frame.

**Blending.** In a Linear color space project, the screen's UI is blended with the game's image exactly as a
browser blends: a copy of the game's image and one pass over the part of the screen the UI covers, per camera that
has UI on it. **Blending: Fast** in Engine Settings (`CoreEngine.Blending = UiBlending.Fast`) makes that a single
pass. Half-clear UI over the 3D scene then looks a little lighter; the UI among itself is unchanged. It makes a good
graphics option for players with weak cards. A camera whose views have nothing to draw costs no pass at all.

## Large pictures

- A picture in `<img>` or `background-image` up to 2048 x 2048 px is drawn at its own size. A larger one is made
  smaller to fit. **Atlas Page: 4096 px** in [Engine Settings](03-Engine-Settings#pictures) raises that limit to
  4096 px, at 64 MB for a picture that large (16 MB at 2048).
- A picture shown much smaller than it is (a 512 px item picture on a 96 px card) is kept at about the size it's
  shown at, as a browser does it. It's averaged, not grainy, and two hundred thumbnails take the memory of
  thumbnails. Shown at twice the size later, it's decoded again for that.
- A picture that's enlarged by a transform alone (a card zoomed with `scale`) keeps the sharpness of the size it
  was laid out at. So lay out a picture that will be zoomed far at the largest size it will show at.
- `image-rendering: pixelated` keeps every pixel.
- If a page still shows more pictures than fit, all of them are kept smaller and the Console says so.
- A picture that's a Unity texture already can be shown with `<unity-texture>` instead: no copy, one draw call.

## Conditions and lists

How a template shows and hides things decides what opening a panel or adding a row costs. Four examples
([Conditions and lists](05-Conditions-and-Lists) has the details):

```html
<!-- A bag that opens and closes with a key: built the first time, then shown again as it was. -->
{#if (bagOpen) keep}
    <Bag />
{/if}

<!-- A hotbar slot whose item changes: each icon is built once, switching between them builds nothing. -->
{#switch (slot.Kind) keep}
    {:case ItemKind.Weapon}<Icon id="mdi:sword" />
    {:default}<Icon id="mdi:help" />
{/switch}

<!-- A chat: a row whose message scrolled away is given to the next message. -->
{#each lines as line (line.Id) reuse}
    <p><b>{line.Who}</b> {line.Text}</p>
{/each}

<!-- A leaderboard of 10,000 players: elements only for the rows on screen. -->
<div class="board">
    {#virtual players as player, i (30)}
        <div class="row">{i + 1}. {player.Name} <b>{player.Score}</b></div>
    {/virtual}
</div>
```

![A tooltip that comes and goes: built nine times without keep, once with it](images/perf-keep.png)

- In a keyed `{#each}` without `reuse`, every message that arrives gets a new row and every one that leaves is
  destroyed. With `reuse`, a chat that runs all evening builds its rows once.
- `{#virtual}` rows are used again by themselves: once they've shown what the items ask for, scrolling builds nothing
  and allocates nothing. Ten thousand rows scrolled every frame cost about 0.11 ms.
- Whole screens of an app open and close best with a class that sets `display: none`: a closed screen costs nothing,
  and nothing is built when it opens again.

![10,000 rows in a virtual list: 13 rows exist](images/perf-lists.png)

## Numbers

The engine's own time per frame in a Windows player (URP, Mono). Nothing is allocated in any of these. They were
measured on our earlier test PC (Intel Core i7-7700, RTX 3060 Ti); [Benchmarks](22-Benchmarks) has these and the
current results, with the method and the comparison with uGUI and UI Toolkit.

| Scenario | Engine time per frame |
|---|---|
| An empty page | 0.03 ms |
| Idle: a shop page of 400 cards (1,600 elements), nothing changes | 0.03 ms |
| A game UI playing: HUD and a map changing (1,450 elements) | 0.20 ms |
| The same with an inventory open and changing | 0.35 ms |
| 1,000 markers moved every frame (`translate`) | 0.48 ms |
| Timers: 200 texts changing every frame | 1.22 ms |
| Timers showing whole seconds: 200 texts set every frame, 3 or 4 changing | 0.09 ms |
| Health bars: 300 widths changing every frame | 1.32 ms |
| Health bars: 30 of 300 widths changing in a frame | 0.23 ms |
| Health bars: 300 fills scaled every frame (no layout) | 0.44 ms |
| Long list: 10,000 virtual rows scrolled every frame | 0.11 ms |
| Transitions: 200 tiles changing color and scale | 0.23 ms |
| Three world panels, each changing every frame | 0.40 ms |

IL2CPP builds are faster than Mono, often by half.

## Measuring

- Add the **DevCore → UI Stats Overlay** component to see, in a corner of the screen, frames per second (with the
  rate of the slowest frame), frame time, the engine's time per step, elements restyled, boxes laid out, items
  painted, draw calls, allocated bytes, memory and the engine's own video memory, and how many elements are animated
  (on the GPU, on the CPU, or waiting in elements that aren't displayed).
- From code, read `UIView.FrameStats` for one view or `CoreEngine.Stats` for all of them. Among their numbers are
  `AnimatedByRenderer`, `AnimatedByClock` and `AnimationsWaiting`, and the memory: `TextureBytes` (the textures
  of letters and pictures on the graphics card), `BufferBytes` (what the views draw from), `LayerBytes` (the textures
  that elements with a filter, a group opacity, a mask or a blend mode are drawn through), `GpuBytes` (the three
  together) and `AtlasPageBytes` (the letters' and pictures' textures in main memory).
- `UIView.DescribeDrawCalls()` lists what makes a page more than one draw call ([Draw calls](#draw-calls)).
- In the Unity Profiler the engine's work shows up under markers for each step: `DevCore.Input`,
  `DevCore.Reactivity`, `DevCore.Animation`, `DevCore.Style`, `DevCore.Layout`, `DevCore.Paint`, `DevCore.Mesh`,
  `DevCore.Draw` and `DevCore.Content`.
- The Inspector's **Performance** tab graphs recent frames, and its **Layers** tab lists draw calls and tells you
  why a batch breaks ([Editor tools](19-Editor-Tools#inspector)).

![The UI Stats Overlay and the Profiler markers](images/perf-measure.png)

Measure in a player, or in the editor with release code optimization (**Edit → Preferences → General → Code
Optimization On Startup: Release**, or the button in the status bar). Debug code is several times slower.

## Memory

A page uses memory while it's shown: its elements, and the letters and pictures it draws. When it's taken away,
that memory comes back.

- **By itself.** A view lets go of what it kept for elements that are gone for good within about 1,200 of its
  updates. What can come back keeps what it has, however long it's away: a row a list keeps for reuse, an element
  that isn't displayed, a text that changes once a minute. Letting go allocates nothing, and nothing that was let go
  has to be made again later, so no frame of your game pays for it.
- **When you ask.** `CoreEngine.ReleaseMemory()` does the same at once for every view, shrinks what a larger page
  left behind to what the page on screen needs, and gives back the room that the letters and pictures of closed
  screens took. Every view then paints its page whole in its next frame, with only what it shows now, and pictures
  are read from their files again. Call it when a large screen was closed (a shop, a map, an inventory) and at the
  start of a scene that needs the memory, not every frame. `ReleaseMemory(false)` keeps the letters and pictures
  and costs nothing you'd see. `UIView.ReleaseUnused()` does the same for one view.
- **Fonts and picture files.** A font is read whole when a text first needs it (a system font for Japanese, Chinese
  or Korean is 13 to 19 MB), and a picture's file stays in memory too. Both stay after the page that used them, so
  the next page with the same font or picture has it at once. `CoreEngine.ReleaseMemory()` lets go of the fonts no
  text shows any more and of the pictures no page shows any more. What's on screen stays and is never read twice,
  and what was let go is read from its file again when a page needs it (a 15 MB font in a few milliseconds).

```csharp
void OnShopClosed()
{
    CoreEngine.ReleaseMemory();
}
```

![After the shop closes: fonts, picture files, atlas pages and view buffers given back](images/perf-memory.png)

All views share one set of textures for letters and pictures, however many views there are. On Direct3D, Vulkan and
Metal they live on the graphics card alone; elsewhere Unity keeps a copy in main memory. A UI that shows no picture
has no picture texture at all.

What the fonts and files hold in main memory can be read at any time (it's counted when you ask, so not every
frame):

```csharp
var shared = CoreEngine.Resources;
Debug.Log($"fonts {shared.FontBytes >> 20} MB, picture files {shared.ImageFileBytes >> 20} MB, " +
          $"other files {shared.LoadedFileBytes >> 20} MB, atlas pages {CoreEngine.Stats.AtlasPageBytes >> 20} MB");
```

## One view or several?

Put the whole screen UI into one app: HUD, menus, map and inventory as its components.

- One view is the cheapest to draw, to build and to keep in memory, and a normal frame costs what changed in it,
  not what's in it.
- Elements can only reach each other inside a view. That goes for CSS selectors, gamepad focus, and
  `ElementFromPoint` when you drag from the inventory to the hotbar.
- A map with markers gains nothing from having its own view. Its markers move by `translate`, which is as cheap as it gets.
- Open and close whole screens with a class that sets `display: none`. A closed screen costs nothing.
- Keep things that appear often (tooltips, toasts, a drag ghost) in the page and show them again rather than
  building them each time. Move them with `translate`.
- World panels and render textures are views of their own anyway. For many small things in the world, like name
  tags, draw one view into one texture and cut it into quads ([World UI and Unity content](15-World-UI-and-Unity-Content)).

## Checklist

| | |
|---|---|
| Things that move every frame | `translate` (`style:translate="{x}px {y}px"`), never `left` / `top` |
| Bars | A fill as wide as the track with `style:scale="{fill} 1"` and `transform-origin`, not `width: N%` ([Recipes](18-Recipes#a-health-bar)) |
| Gauges and rings | Two turned halves cost nothing per frame ([Recipes](18-Recipes#a-ring-gauge)). An SVG ring with `stroke-dashoffset` works too, and is drawn again for each value |
| Fading | `style:opacity={alpha}` for one thing, but no `opacity` on many small things |
| Counters | `font-variant-numeric: tabular-nums; font-kerning: none`, and a box with a set width |
| Text every frame | `{value}` in the template, never strings built per frame |
| Lists | A key for things, no key for places, `{#virtual}` for thousands of rows |
| Screens that open and close | A class with `display: none`, or `{#if (open) keep}`: shown again as they were, nothing built |
| Chats, feeds, notices | `reuse` after the key of the `{#each}`, so rows that leave serve the rows that come |
| After a big screen closes | `CoreEngine.ReleaseMemory()` gives its memory back ([Memory](#memory)) |
| Draw calls | Skip `filter`, `backdrop-filter`, `mask` and `opacity` where a color, a `scale` or a `text-shadow` will do |
| Classes | Toggle them on events, not every frame. Use typed styles for per-frame values |
| Cameras in pages | `fps="20"` on a `<unity-camera>` that doesn't need every frame |
| Weak graphics cards | Keep **Keep Screen Picture** on, and offer **Blending: Fast** as a graphics option |
| Hiding a view | `view.Visible = false` keeps the page, and it costs nothing while hidden |
| Game state | A model of `[State]` fields that game code writes and components read ([Reactivity](06-Reactivity)) |

## Our recommendation

For the best performance, we highly recommend two things:

- **Build with IL2CPP.** The engine runs on Mono too, but IL2CPP builds are faster, often by half
  ([Numbers](#numbers), [Benchmarks](22-Benchmarks)).
- **Use one app for the whole screen UI.** HUD, menus, map and inventory as components of one app, not one app
  each ([One view or several?](#one-view-or-several)).
- **Use a map picture for a minimap, not a live camera.** An image of the map with markers moved by `translate`
  costs far less than a `<unity-camera>` that draws the world again every frame.

---

Previous: [Audio](16-Audio) | [Contents](Home) | Next: [Recipes](18-Recipes)
