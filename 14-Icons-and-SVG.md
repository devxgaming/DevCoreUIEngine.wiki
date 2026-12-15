# Icons and SVG

Icons, charts and vector art are SVG, either written inline in a page or component or loaded as image files. The
engine draws them itself, anti-aliased as in Chrome, crisp at whatever size and resolution they're shown at. And any
of the 200,000+ icons of Iconify is one tag away: see [Icons from Iconify](#icons-from-iconify-icon).

## Inline SVG

![An inline svg styled by the page's CSS: currentColor follows the button, :hover works on one shape](images/svg-inline.png)

```html
<button class="home">
    <svg width="24" height="24" viewBox="0 0 24 24">
        <path d="M3 11 L12 3 L21 11 V21 H14 V15 H10 V21 H3 Z" fill="currentColor"/>
    </svg>
</button>
```

An inline `<svg>` is a replaced element of the page: it lays out like an image (its `width` / `height` attributes or
CSS, `viewBox`, `preserveAspectRatio`) and its shapes are elements of the DOM, styled by the page's CSS.

![What the engine draws: shapes, strokes, gradients, patterns, clips and masks, text, filters, HTML](images/svg-features.png)

| Supported | |
|---|---|
| Shapes | `path` (all commands, arcs), `rect` (with `rx` / `ry`), `circle`, `ellipse`, `line`, `polyline`, `polygon` |
| Structure | `g`, `a`, `switch`, nested `svg`, `use` (of shapes, groups, symbols and svgs), `symbol`, `defs`, the `transform` attribute |
| Paint | `fill`, `stroke` and their parts (opacity, rule, width, caps, joins, miter limit, dashes), `paint-order` (`stroke` puts a shape's stroke under its fill), `opacity` (groups drawn as a layer), `currentColor`. They work in a style sheet too, and there `stroke-width` and `stroke-dashoffset` can be plain numbers (`stroke-width: 3`), as in the attributes |
| Gradients | `linearGradient` and `radialGradient` (with a focal point), `gradientUnits`, `gradientTransform`, `spreadMethod`, `href` to another gradient |
| Patterns | `fill="url(#p)"` and `stroke="url(#p)"` naming a `pattern`: its tile (`x`, `y`, `width`, `height`, `patternUnits`), `patternContentUnits`, `viewBox` and `preserveAspectRatio`, `patternTransform`, `href` to another pattern. See [Patterns and markers](#patterns-and-markers) |
| Markers | `marker-start`, `marker-mid` and `marker-end` (attributes or CSS, inherited) and the `marker` shorthand in CSS, on `path`, `line`, `polyline` and `polygon`: a `marker` with `markerWidth`, `markerHeight`, `refX`, `refY`, `markerUnits`, `orient` (`auto`, `auto-start-reverse`, an angle), `viewBox`, `preserveAspectRatio` and `overflow`; `context-fill` and `context-stroke` in its shapes; `paint-order` with `markers` |
| Text | `<text>` with `<tspan>` and `<textPath>`: `x`, `y`, `dx`, `dy` and `rotate` (one value, or a list for single characters), `text-anchor`, `textLength` and `lengthAdjust`, `dominant-baseline`, `alignment-baseline`, `baseline-shift`, `letter-spacing`, `word-spacing`, `text-decoration`, `xml:space` and `white-space`; the page's fonts with every font property; `fill`, `stroke`, gradients and patterns, `paint-order`. See [Text inside an SVG](#text-inside-an-svg) |
| Pictures | `<image href="...">` with `x`, `y`, `width`, `height` (the picture's own size where one isn't written), `preserveAspectRatio` (fitted, `slice`, `none`), `opacity`, `transform`, `clip-path`, `mask`, `image-rendering: pixelated`: a PNG or JPEG, or an svg file. See [Pictures inside an SVG](#pictures-inside-an-svg) |
| Filters | `filter="url(#f)"` on shapes, groups, text, pictures and `use`: a `filter` with its region (`x`, `y`, `width`, `height`, `filterUnits`, `primitiveUnits`) and the primitives `feGaussianBlur`, `feDropShadow`, `feOffset`, `feFlood`, `feMerge`, `feComposite`, `feBlend`, `feColorMatrix`, `feComponentTransfer`, `feMorphology`, `feTurbulence` and `feDisplacementMap`, each with `in`, `in2`, `result` and a rectangle of its own; `flood-color`, `flood-opacity` and `color-interpolation-filters` as attributes or CSS. See [Filters](#filters) |
| HTML | `<foreignObject x y width height>` with HTML in it, laid out in the svg's units and drawn through its view box and transforms. CSS, components, input and bindings work in it as anywhere. See [HTML inside an SVG](#html-inside-an-svg) |
| Clipping | `clip-path="url(#c)"` on shapes, groups, `use` and nested svgs: a `clipPath`'s shapes (and `use` of shapes) with `clip-rule`, its `transform`, `clipPathUnits` (`userSpaceOnUse` or `objectBoundingBox`), a clipPath clipped by another |
| Masking | `mask="url(#m)"`: a `mask`'s content (anything drawable, with gradients and opacity) as luminance, or alpha with `mask-type="alpha"`; `maskUnits`, `maskContentUnits`, the mask region (`x`, `y`, `width`, `height`, by default 10% around the masked content) |
| Styling | presentation attributes (`fill="red"`), CSS from the page (`.icon path { stroke: ... }`), `:hover` on shapes, transitions of colors |
| Animation | `<animate>`, `<animateTransform>` (translate, scale, rotate, skewX, skewY) and `<set>` inside an inline svg: of lengths and numbers (`r`, `cx`, `x`, `width`, `rx`, `opacity`, `fill-opacity`, `stroke-opacity`, `stroke-width`, `stroke-dashoffset`), `stroke-dasharray`, `fill` and `stroke` colors, `d` (paths of the same commands), `transform`, `display` and `visibility`; `values` or `from` / `to` / `by`, `keyTimes`, `calcMode` (linear, discrete, spline with `keySplines`), `dur`, `repeatCount`, `repeatDur`, `fill="freeze"`, `additive="sum"`, and `begin` as a time or after another animation (`begin="0;spin.end"`, `a.begin+0.1s`) |
| Strokes that keep their width | `vector-effect: non-scaling-stroke` (attribute or CSS) on a shape: its stroke, dashes and dash offset are pixels of the page, whatever size the svg is drawn at and however the shape is stretched. An outline that stays one pixel when an icon or a map is scaled |
| Transforms from CSS | `rotate`, `scale`, `translate`, `transform` and `transform-origin` on shapes, groups and `use`, with `transform-box` (`view-box`, `fill-box`, `stroke-box`); moved by transitions and animations. See [Shapes turned by CSS](#shapes-turned-by-css) |

Not supported: `<animateMotion>`.

`clip-path` is read from the attribute, as SVG files write it, or from CSS when it names a clipPath
(`clip-path: url(#c)` in a rule or a `style`). `mask` is read from the attribute. Neither works on the outermost
`<svg>` itself (CSS `clip-path` and `mask-image` work there, as on any element). A clipPath that isn't displayed
(`display: none` on it or around it) clips nothing: what names it is drawn whole. A clipPath clips elements of the
page too: see [A clip path drawn in an SVG](08-Styling#a-clip-path-drawn-in-an-svg).

A masked or clipped drawing of one color stays one color, so icons that are cut out by a mask (Iconify's IconPark
set, for example) still recolor on `:hover` without being drawn again. A mask or a clip is worked out when the
drawing is made, that is when its shapes or its size on screen change, like everything else in an SVG.

## Patterns and markers

A `pattern` is a small drawing laid side by side over what a shape's fill or stroke covers: a hatched area of a
chart, a grid behind a map, a striped warning bar. A `marker` stands at the corners of a line: arrowheads, the dots
of a route.

```html
<svg width="240" height="120" viewBox="0 0 240 120">
    <defs>
        <pattern id="hatch" width="8" height="8" patternUnits="userSpaceOnUse" patternTransform="rotate(45)">
            <rect width="4" height="8" fill="gold" />
        </pattern>
        <marker id="arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
            <path d="M 0 0 L 10 5 L 0 10 z" fill="context-stroke" />
        </marker>
        <marker id="dot" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="5" markerHeight="5">
            <circle cx="5" cy="5" r="5" fill="white" />
        </marker>
    </defs>
    <path d="M 10 110 L 60 40 L 120 80 L 230 20 V 110 Z" fill="url(#hatch)" />
    <polyline points="10,110 60,40 120,80 230,20" fill="none" stroke="tomato" stroke-width="2"
              marker-start="url(#arrow)" marker-mid="url(#dot)" marker-end="url(#arrow)" />
</svg>
```

![A hatched chart with arrowheads and dots; one marker takes the color of each line](images/svg-patterns.png)

The tile of a pattern is `width` by `height`, by default as fractions of the painted shape's bounding box
(`width="0.25"`: four tiles across the shape). With `patternUnits="userSpaceOnUse"` they're user units, and the
tiles of two shapes line up. The pattern's shapes are drawn from the tile's corner, in user units, in fractions of
the shape's box with `patternContentUnits="objectBoundingBox"`, or in the units of a `viewBox`. What they draw
outside the tile is cut off. A pattern that has no size or no content paints nothing, and a color written after
the url (`fill="url(#p) gold"`) is used then, as for a url that names nothing.

A marker's point (`refX`, `refY`) lies on the corner: `marker-start` at the line's first point, `marker-end` at its
last, `marker-mid` at every point between (the ends of a path's commands; an arc is one command). It's as large as
its `markerWidth` and `markerHeight` times the line's `stroke-width`, or in user units with
`markerUnits="userSpaceOnUse"`. `orient="auto"` turns it the way the line runs (between the two directions at a
corner), and `auto-start-reverse` turns the start marker the other way round, so one arrowhead serves both ends.
What a marker draws outside its box is cut off unless it has `overflow="visible"`. `context-stroke` and
`context-fill` in a marker's shapes paint with the stroke and the fill of the line the marker stands on: one
arrowhead for lines of every color. `marker: url(#dot)` in CSS sets all three at once, and the three properties are
inherited (a `g` gives its lines their markers). `paint-order: markers` paints them under the line.

Patterns and markers are part of the svg's drawing: made once, and again when the svg changes or is shown at
another size. A pattern costs about what a gradient costs.

## Text inside an SVG

```html
<svg width="220" height="120" viewBox="0 0 220 120">
    <defs><path id="arc" d="M 20 100 A 90 90 0 0 1 200 100" /></defs>
    <text x="110" y="40" text-anchor="middle" font-size="22" font-weight="bold" fill="gold" stroke="black" stroke-width="3" paint-order="stroke">
        Level <tspan fill="white">{level}</tspan>
    </text>
    <text font-size="11" fill="white"><textPath href="#arc" startOffset="50%" text-anchor="middle">{title}</textPath></text>
    <text x="110" y="110" text-anchor="middle" font-size="10">HP <tspan dy="-4" font-size="7">max</tspan></text>
</svg>
```

![A level badge: an outlined text with a tspan, and a title along an arc](images/svg-text.png)

A `text` is drawn from its `x` on the baseline `y`, in the page's fonts: `font-family`, `font-size`, `font-weight`
and the other font properties, as attributes or from CSS, with the same fallback fonts the page's text has. A
`tspan` inside it has its own style, and may have its own place (`x`, `y`) or be moved from where it would stand
(`dx`, `dy`). Each of these, and `rotate`, takes one value or a list: one for each character.

- `text-anchor="middle"` or `"end"` puts the middle or the end of the text at its `x`.
- `textLength` makes a text exactly so long, by the room between its characters or, with
  `lengthAdjust="spacingAndGlyphs"`, by the glyphs' width too.
- `dominant-baseline` chooses the line of the font that lies on `y` (`middle`, `central`, `hanging`,
  `text-before-edge`...), and `baseline-shift` moves a `tspan` up or down (`sub`, `super`, a length).
- A `textPath` puts its text along a path (its `href`), from `startOffset` on.

White space is collapsed as in HTML, across the tspans, and dropped at the text's ends; `xml:space="preserve"` or
`white-space: pre` keeps it. Text is filled and stroked like a shape: a gradient or a pattern lies over the whole
text, `paint-order="stroke"` puts the outline under the letters, and `text-decoration` draws its lines in the
text's own paint. A text bound to a value (`{level}` above) redraws the svg when the value changes, and nothing of
the page is laid out for it.

Upright text is as sharp as the page's own text, letter for letter, and text that's turned, stretched or on a path
keeps clean edges at any angle. `GetBoundingClientRect()` of a `text` or a `tspan` answers the box of its glyphs.

Not supported in text: text of both directions in one `text` (right-to-left scripts are shaped, but a line that
mixes them with left-to-right text isn't put in order), vertical writing, `side`, `method` and `spacing` of a
`textPath`, and text inside an svg file that's shown as a picture.

## Pictures inside an SVG

```html
<svg width="200" height="120" viewBox="0 0 200 120">
    <defs><clipPath id="round"><circle cx="60" cy="60" r="50" /></clipPath></defs>
    <image href="portraits/anna.png" x="10" y="10" width="100" height="100"
           preserveAspectRatio="xMidYMid slice" clip-path="url(#round)" />
    <image href="icons/crown.svg" x="120" y="30" width="60" height="60" />
</svg>
```

An `image` puts a picture into the box `x`, `y`, `width`, `height`. The `href` is a URL like an `<img>`'s `src`,
from where the page is. A width or height that isn't written is the picture's own, or follows from the other one
and the picture's proportions. The picture is fitted into the box whole and centered. `preserveAspectRatio` with
`slice` fills the box and cuts off what's over, and `none` stretches. A bitmap drawn larger is smooth between its
pixels, or sharp with `image-rendering: pixelated` (pixel art), and one drawn much smaller stays clean, as in a
browser. An svg file is drawn as its own shapes, sharp at every size. A picture can be moved and turned by
`transform`, faded by `opacity`, cut out by `clip-path` or `mask`, used in a `pattern` and copied by `use`. While
it loads nothing is drawn, and the svg is drawn again when it arrives. `GetBoundingClientRect()` of an `image`
answers its box.

A picture inside an svg is part of the svg's drawing: stretched over a large area it costs a millisecond or two,
once. In an svg that changes every frame (animations inside it, attributes set from code) that's paid every frame,
so put a large picture beside such an svg as an `<img>`, not into it.

## Filters

```html
<svg width="220" height="120" viewBox="0 0 220 120">
    <defs>
        <filter id="glow" x="-50%" y="-50%" width="200%" height="200%">
            <feGaussianBlur stdDeviation="5" result="soft" />
            <feMerge><feMergeNode in="soft" /><feMergeNode in="SourceGraphic" /></feMerge>
        </filter>
        <filter id="shadow" x="-30%" y="-30%" width="160%" height="160%">
            <feDropShadow dx="4" dy="4" stdDeviation="3" flood-color="black" flood-opacity="0.6" />
        </filter>
    </defs>
    <circle cx="60" cy="60" r="30" fill="none" stroke="aqua" stroke-width="6" filter="url(#glow)" />
    <rect x="130" y="30" width="60" height="60" rx="8" fill="tomato" filter="url(#shadow)" />
</svg>
```

![A glow, a drop shadow, and noise with displacement; the star has a CSS drop-shadow()](images/svg-filters.png)

An element with `filter="url(#f)"` goes through the filter's primitives in their order. Each makes a picture: from
the element itself (`in="SourceGraphic"`), from its shape alone (`in="SourceAlpha"`), or from what an earlier
primitive made, by the name that one gave its `result`. Without an `in` a primitive takes what the one before it
made, and the first takes the element. What the last one makes is drawn in the element's place. The element's
`clip-path`, `mask` and `opacity` come after its filter.

| Primitive | |
|---|---|
| `feGaussianBlur` | `stdDeviation`: one number, or two (across and down) |
| `feDropShadow` | `dx`, `dy`, `stdDeviation`, `flood-color`, `flood-opacity`: the element over its shadow |
| `feOffset` | `dx`, `dy` |
| `feFlood` | `flood-color`, `flood-opacity` |
| `feMerge` | its `feMergeNode`s over each other, the first at the bottom |
| `feComposite` | `operator`: `over`, `in`, `out`, `atop`, `xor`, `lighter`, or `arithmetic` with `k1` to `k4` |
| `feBlend` | `mode`: `normal`, `multiply`, `screen`, `darken`, `lighten`, `overlay`, `color-dodge`, `color-burn`, `hard-light`, `soft-light`, `difference`, `exclusion` |
| `feColorMatrix` | `type`: `matrix` with twenty `values`, `saturate`, `hueRotate`, `luminanceToAlpha` |
| `feComponentTransfer` | an `feFuncR`, `feFuncG`, `feFuncB` or `feFuncA` for each channel to change: `type` `linear` (`slope`, `intercept`), `gamma` (`amplitude`, `exponent`, `offset`), `table` or `discrete` (`tableValues`) |
| `feMorphology` | `operator` (`erode`, `dilate`) and `radius`: a shape made thinner or fatter |
| `feTurbulence` | `type` (`turbulence`, `fractalNoise`), `baseFrequency`, `numOctaves`, `seed`: noise, the same for the same seed as in a browser |
| `feDisplacementMap` | `scale`, `xChannelSelector`, `yChannelSelector`: every pixel taken from somewhere else, as far away as the colors of `in2` say (with noise as `in2`: a wavy, torn or watery picture) |

A filter has a region, and nothing of it is drawn outside: the element's box and a tenth of it more on every side,
unless the filter says otherwise. A blur or a shadow needs more room than that, so give the filter a larger region
(`x="-50%" y="-50%" width="200%" height="200%"`), or one in the svg's own units with `filterUnits="userSpaceOnUse"`.
An element whose box has no width or no height (a straight line across) has no region in fractions of its box and
isn't drawn at all: its filter needs a region in user units. A primitive may have a rectangle of its own (`x`, `y`,
`width`, `height`) that its picture is cut to. With `primitiveUnits="objectBoundingBox"` on the filter these
rectangles and the primitives' lengths are fractions of the element's box.

Colors are mixed in linear light, as in a browser; `color-interpolation-filters="sRGB"` on the filter or on one
primitive mixes them as they're written. A number of a primitive can be bound (`stdDeviation={blur}`), set from
code or animated by `<animate>`, and the svg is drawn again.

A filter is paid for when the svg is drawn: about a millisecond for a blur, a glow or a shadow of a shape 200
pixels wide (the shadow of a 24 pixel icon costs a thirtieth of that), five for as much noise. An svg that stays as
it is pays once. One that changes every frame pays every frame, so keep what a filter is on small there. For a
shadow or a blur of a whole svg, the CSS `filter` on the `<svg>` element (`filter: drop-shadow(...)`) is the
cheaper way: the graphics card makes it, and one `drop-shadow()` on an icon is drawn with the page, at no extra
draw call ([Performance](17-Performance)).

Not supported: `feImage`, `feTile`, `feConvolveMatrix` and the two lighting primitives (each passes on what it
takes, unchanged), `stitchTiles`, `BackgroundImage`, `FillPaint` and `StrokePaint` as inputs, and the CSS `filter`
property on an element inside an svg.

## HTML inside an SVG

```html
<svg width="320" height="200" viewBox="0 0 160 100">
    <path d="M 10 90 L 60 30 L 110 60 L 150 10" fill="none" stroke="aqua" stroke-width="2" />
    <foreignObject x="60" y="34" width="70" height="40">
        <div class="note">Sales rose <b>{percent}%</b> in March</div>
    </foreignObject>
</svg>
```

![A chart with an HTML note and a button inside it, turned with the svg](images/svg-foreign.png)

A `foreignObject` is a box in the svg's own units (`x`, `y`, `width`, `height`) with HTML in it: text that wraps,
boxes with backgrounds and borders, flex and grid, buttons and inputs, other components. It's laid out in that box
and drawn through whatever the svg does to its coordinates: here the view box makes everything twice as large, the
note too. A `transform` on it or on a group around it moves, scales and turns it. Clicks, hover and focus reach
what's in it, `GetBoundingClientRect()` answers where it is on the page, and a box inside it with
`position: absolute` is placed against it. Its `width` and `height` can come from CSS as well, and one without a
width or a height has no size. What's larger than it is cut off unless it has `overflow: visible`, and the svg's own
box cuts it in any case. Text in it takes its font and color from the svg and what's around it, like any child.

Good to know:

- It's drawn over all the svg's shapes, also those that come after it in the svg. Put what must lie over HTML into a
  second svg on top.
- `opacity`, `clip-path`, `mask` and `filter` of a group around it don't reach it. Set `opacity` and the CSS
  properties on the `foreignObject` or on what's in it.
- It follows a group that's moved by its `transform` attribute or by CSS, not one that `<animateTransform>` moves.
- A `use` doesn't copy it, and one in `defs`, a `symbol`, a `pattern` or a `mask` isn't drawn.

## Icons from Iconify: `<Icon>`

Any of the 200,000+ icons of [Iconify](https://icon-sets.iconify.design) can be shown by its name, with no import:

```html
<button class="save">
    <Icon id="material-symbols:save" /> Save
</button>
<Icon id="mdi:fuel" color="gold" width="32" />
<Icon id={(muted ? "mdi:volume-off" : "mdi:volume-high")} class="speaker" onclick={() => muted = !muted} />
```

![Iconify icons in a page, sized by font-size and drawn in the text's color](images/svg-icon.png)

An icon whose name follows a value keeps the icons it has shown (sixteen at most). When a name comes again its
icon is put back as it was, so switching between a few icons builds nothing.

`<Icon>` is an inline `<svg>` of the component: `class`, `style`, `class:` / `style:` directives, events, `bind:this`
and `ref:id` work as on any element, and the component's scoped styles reach it, with no wrapper element:

```html
<Icon id="mdi:content-save" class="tool" />
<Icon icon="mdi:cog" id="settings" class="tool" />   <!-- icon= names the icon: id is the element's own id -->

<style>
    .tool { color: rgb(160, 170, 190); transition: color 0.15s; }
    .tool:hover { color: white; }
    #settings { font-size: 32px; }
</style>
```

![A toolbar of icons: classes, scoped styles and events reach each one](images/svg-iconcss.png)

`id` names the icon unless `icon` does: write `icon="..."` (as Iconify's own components do) when the element needs an
`id` of its own. The name is `prefix:name`, as the Iconify site shows it; a name from code needs its expression in
parentheses when it has `? :`. Only `<Icon>` with a capital I is the engine's tag (the compiler warns about `<icon>`).

Without `width` or `height` an icon is `1em` high and as wide as its shape, so it follows the text's size: **size icons
with `font-size`** (on the icon, `.big { font-size: 48px }`, or on its parent), as with Iconify's own components, and
keep `width` / `height` for a size that must not follow the text. It is drawn in the text's color: the parent's, a
class's, `:hover`'s. `color="gold"` is an inline style, so CSS rules (`:hover`) don't change it: use a class for colors
that change. Icons drawn in several colors of their own keep them.

Where icons come from:

1. **The offline files**, one per icon set, in `Assets/Resources/DevCoreUIEngine/Icons/Iconify` (so built games have
   them). **Tools → DevCore → Download Used Icons** writes them. It reads every `.dcue` file as the compiler does,
   collects the icon names their `<Icon>` tags give (including names written as text in an `id={...}` expression)
   and downloads those icons and no others.
2. **The Iconify API**, for an icon the files lack (a name made in code, an icon added since the last download): it
   is fetched when shown and kept in memory only; the Console says so, as a reminder to download the icons.
   `IconStore.UseOnlineApi = false` (namespace `DevCore.UiEngine.Icons`) turns this off, for a game that must not
   go online.

![Download Used Icons: the icons your pages use, in files that ship with the game](images/svg-download.png)

**Licenses.** A license belongs to the icon set, so every icon of a set has the same one. The tool checks each set's
license before it downloads anything, and it only uses sets whose license needs no credit in the game and allows
commercial use: MIT, ISC, Apache 2.0, BSD, Unlicense, CC0, OFL (what Iconify's site calls "No attribution required, commercial use is allowed"). Sets that require
attribution (CC BY), forbid commercial use, are copyleft (GPL) or share-alike are refused: their icons aren't
downloaded, and one shown anyway draws a blocked sign (a circle with a slash) with a warning in the Console. The
download tool also writes `Assets/DevCoreUIEngine/Licenses/iconify_icons_licence.txt`: Iconify, then each set used
with its author, its license, the icons used from it and the license's text (the set's own license file, else SPDX's
text). Every build copies it into its `Licenses` folder.

![Licenses: sets that need no credit are taken, the others refused](images/svg-licenses.png)

An icon that uses an SVG feature the engine doesn't draw (the "Not supported" notes on this page) doesn't look as it
does on the Iconify site. An icon that's animated inside its SVG (`<animate>`: the sets `line-md` and `svg-spinners`, and
the loading icons of `eos-icons`) runs as in a browser. **Download Used Icons** lists these icons in its report
because of what they cost ([Animations inside an SVG](#animations-inside-an-svg)).

## Animations inside an SVG

```html
<svg viewBox="0 0 24 24" width="48" height="48">
  <g>
    <animateTransform attributeName="transform" type="rotate" from="0 12 12" to="360 12 12" dur="1s" repeatCount="indefinite"/>
    <path fill="none" stroke="currentColor" stroke-width="2" d="M12 3a9 9 0 1 0 9 9"/>
  </g>
</svg>
```

![Loading icons animated inside their svg, and what they cost](images/svg-animate.png)

- An SVG's animations start when the SVG is first drawn. A browser starts them when the page loads, so here an SVG
  in a panel that's opened later plays from its beginning.
- While an animation moves, its SVG is drawn again in every frame. Nothing of the page is styled, laid out or
  painted for it, and nothing is allocated. It costs about what drawing the SVG once costs, so a small icon is cheap and a large drawing isn't: a loading icon of eight dots takes about 0.06 ms a frame at 23 px
  and 0.13 ms at 154 px in Unity. An animation that has ended (`fill="freeze"`, or simply over) costs nothing
  more. The Inspector's Performance tab and `CoreEngine.Stats.SvgsRedrawn` say how many SVGs were drawn again in
  the frame.
- For a spinner that only turns, an icon that stands still with `animation: spin 1s linear infinite` in CSS on the
  `<svg>` costs nothing per frame. (An animation in CSS on a shape inside the SVG is drawn again each frame, as
  these are: see [Shapes turned by CSS](#shapes-turned-by-css).)
- Not animated: an SVG file shown as an image (`<img src="spinner.svg">`, `background-image`) stands at its first
  frame; `begin` by a click or a key (`begin="click"`); `fill` or `stroke` going to `currentColor`.

## Shapes turned by CSS

A shape, a group or a `use` inside an SVG takes `rotate`, `scale`, `translate` and `transform` from CSS, and they
can be animated:

```html
<svg viewBox="0 0 24 24" width="48" height="48" class="loader">
  <circle class="track" cx="12" cy="12" r="9"/>
  <circle class="arc" cx="12" cy="12" r="9"/>
</svg>
```

```css
.loader circle { fill: none; stroke-width: 3; }
.loader .track { stroke: rgba(255, 255, 255, 0.2); }
.loader .arc   { stroke: white; stroke-dasharray: 20 37;
                 transform-box: fill-box; transform-origin: center;   /* turn about the shape's own middle */
                 animation: turn 1s linear infinite; }
@keyframes turn { to { rotate: 360deg; } }
```

![One shape, two origins: about the svg's corner, and about its own middle with fill-box](images/svg-turn.png)

- **Where it turns about.** Left alone, a shape inside an SVG turns about the corner of the SVG's coordinates
  (0, 0), not about its middle as an HTML box does. That's how SVG has always been, and what a browser does. There
  are two ways to the middle: `transform-box: fill-box; transform-origin: center` (the shape's own box, wherever
  it is), or the point written out in the SVG's units, `transform-origin: 12px 12px`.
- **`transform-box`** names the box that `transform-origin` and the percentages of `translate` are measured in:
  `view-box` (the default: the SVG's view), `fill-box` (the shape's own bounding box; for a group, the box of
  what's in it) or `stroke-box` (that box with the stroke).
- **With the `transform` attribute.** A `transform` in CSS takes the attribute's place. `rotate`, `scale`,
  `translate` and `transform-origin` apply to the attribute's transform as they would to the property's.
- **What it costs.** The SVG is drawn again in every frame the value moves, like an SVG with `<animate>` inside
  (see the numbers above). To turn a whole icon, put the animation on the `<svg>` itself, which costs nothing per
  frame.
- A `use` turns about the box of what it refers to, before its own `x` and `y` are applied, as in Chrome.

## Where a shape is

`GetBoundingClientRect()` (namespace `DevCore.UiEngine.View`) answers for the elements inside an SVG too. For a
shape, a group, a `use` or an svg inside the svg it's the rectangle around what the element draws, in the page's
pixels, through the view box and every transform on the way, those of the svg itself and of the boxes around it
included (the stroke isn't counted, as in a browser). That's what you need for a marker
on a map drawn as an SVG, the tip of a gauge's needle, or a tooltip that should sit next to one slice of a chart:

```csharp
var slice = doc.GetElementById("slice-3");             // a <path> inside the chart's svg
var rect = slice.GetBoundingClientRect();
tooltip.Style.Set(CssPropertyId.Left, rect.X + rect.Width, CssUnit.Px);
tooltip.Style.Set(CssPropertyId.Top, rect.Y, CssUnit.Px);
```

![A tooltip placed beside one slice of a pie chart](images/svg-where.png)

An element that isn't drawn (inside `defs` or a `symbol`, or not displayed) answers a rectangle of zeros. A shape
that's drawn but has no size (a circle of radius 0 in a loading animation) answers a rectangle of no size at its
place.

## An SVG that code changes

```html
<script lang="cs">
    [Prop] public float Speed;   // 0 to 1
</script>

<svg viewBox="0 0 24 24" width="64" height="64">
  <circle cx="12" cy="12" r="9" fill="none" stroke="#333" stroke-width="3"/>
  <circle cx="12" cy="12" r="9" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round"
          stroke-dasharray="56.5" style:stroke-dashoffset="{56.5f * (1 - Speed)}px" transform="rotate(-90 12 12)"/>
</svg>
```

- A style or an attribute of a shape can follow a value: `stroke-dashoffset` for a gauge's arc, `r`, `d`,
  `transform`, a `class:` on a path. For each value the SVG is drawn again, and only the SVG. The page around it
  isn't painted, and nothing is laid out unless the SVG's own size changes.
- What it costs is drawing the SVG once, in each frame in which it changes: in Unity about 0.16 ms for the gauge
  above at 64 px and 0.41 ms at 160 px, and 0.035 ms for a stroked 24 px icon (Unity's own runtime, Mono; a game
  built with IL2CPP is quicker). A frame in which the value stays the same costs nothing, and nothing is allocated.
  `CoreEngine.Stats.SvgsRedrawn` counts these SVGs too.
- A ring made of two turned halves ([Recipes](18-Recipes#a-ring-gauge)) costs nothing per frame at any size. Take it for a large
  gauge that moves all the time, and the SVG where the look matters more.

## SVG files as images

`<img src="icons/star.svg">` and `background-image: url(icons/star.svg)` load SVG files. A file is a document of its
own: its own style sheets apply, the page's don't (as in browsers). A file without a `viewBox` is scaled as a whole
to the size it is shown at.

## Recoloring

Single-color drawings, which covers most icons, change color for free. An icon that uses `currentColor` follows
`:hover`, a theme switch or a color transition at no extra cost. Icons with several colors of their own cost a
little more when their colors change.

## Your own icons as path data

A game's own icons (items, skills, abilities) don't need image files. Keep each one's path as text in C# and draw it
with a bound `d`:

```html
<svg viewBox="0 0 24 24" width="32" height="32" class="item" class:rare={item.IsRare}>
    <path d={item.Icon} fill="currentColor" />
</svg>
```

They're sharp at any UI scale and take the `color` of their element: an item's rarity, a button's hover color. A
new path draws the svg again, once.

---

Previous: [Locales](13-Locales) | [Contents](Home) | Next: [World UI and Unity content](15-World-UI-and-Unity-Content)
