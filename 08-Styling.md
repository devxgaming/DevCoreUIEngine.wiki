# Styling

Pages are styled with real CSS, read the way Chrome reads it. We check layout and computed values against Microsoft
Edge, down to a sixty-fourth of a pixel. If a rule gives you a different result than it does in Chrome or Edge, that's
a bug and we'd like to hear about it. This page lists what's supported, and what the engine adds for games.

Styles live in two places: `App.css` for the whole page, and the `<style>` of each component, which is scoped to it
([Apps and views](02-Apps-and-Views)). Controls such as scrollbars, selects and sliders have their own page:
[Styling controls](09-Styling-Controls).

## Selectors

Type, class, id, universal and attribute selectors (all operators, `i` and `s` flags); combinators (descendant,
`>`, `+`, `~`); pseudo-classes `:hover`, `:active`, `:focus`, `:focus-visible`, `:focus-within`, `:disabled`,
`:enabled`, `:checked`, `:indeterminate`, `:placeholder-shown`, `:read-only`, `:read-write`, `:required`,
`:optional`, `:link`, `:target`, `:open`, `:root`, `:empty`, `:first-child`, `:last-child`, `:only-child`,
`:first-of-type`, `:last-of-type`, `:only-of-type`, `:nth-child()` (with `of S`), `:nth-last-child()`,
`:nth-of-type()`, `:nth-last-of-type()`, `:not()`, `:is()`, `:where()`, `:has()` (relative selectors: `:has(img)`,
`:has(> .x)`, `:has(+ .x)`, `:has(~ .x .y)`; anywhere in a selector, also in `querySelector` and `@supports selector()`;
the page restyles by itself when what it looks at changes), `:lang()`, `:dir()`; pseudo-elements
`::before`, `::after`, `::marker`, `::placeholder`, `::selection`, `::first-letter` and `::first-line` (see
[The first letter and the first line](#the-first-letter-and-the-first-line)), the parts of custom scrollbars
(`::-webkit-scrollbar`, `-track`, `-track-piece`, `-thumb`, `-button`, `-corner`, with `:hover`, `:active`,
`:vertical`, `:horizontal`, `:decrement`, `:increment`, `:start`, `:end` after them) and of the customizable select
(`::picker(select)`, `::picker-icon`, `::checkmark`), of range sliders (`::-webkit-slider-container`,
`::-webkit-slider-runnable-track`, `::-webkit-slider-thumb`, with `:hover`, `:active`, `:focus`, `:focus-visible`
after them), of progress bars (`::-webkit-progress-bar`, `::-webkit-progress-value`) and of meters
(`::-webkit-meter-bar`, `::-webkit-meter-optimum-value`, `::-webkit-meter-suboptimum-value`,
`::-webkit-meter-even-less-good-value`) and of color inputs (`::-webkit-color-swatch-wrapper`,
`::-webkit-color-swatch`); see [Styling controls](09-Styling-Controls).

![Nested rules with :has(), :nth-child(of) and :is(): a slot that holds an item gets its gold border by itself](images/css-selectors.png)

### Nesting

Rules can be written inside a rule, in `App.css` and in a component's `<style>` alike:

```css
.card {
    padding: 12px;
    .title { font-weight: 600; }            /* .card .title */
    > .icon { width: 24px; }                /* .card > .icon */
    &:hover { background: #2a3350; }        /* .card:hover */
    &.selected .title { color: gold; }      /* .card.selected .title */
    .compact & { padding: 6px; }            /* a .card inside .compact */
    @media (max-width: 600px) { padding: 8px; .title { font-size: 14px; } }
}
```

`&` stands for what the rule around it matches. A selector without one is a descendant of it, or whatever its
leading `>`, `+` or `~` says. `@media` and `@supports` inside a rule hold declarations for the same elements, and
more nested rules. Declarations written after a nested rule still win over it, as in a browser. A component's
nested rules are scoped like its other rules.

## At-rules

`@import` (with media), `@media` (width, height, aspect-ratio, orientation, resolution, hover, pointer,
prefers-color-scheme, prefers-reduced-motion and more), `@supports`, `@font-face` (with `unicode-range`,
`font-stretch`), `@keyframes`, `@layer`, `@container` (see [Container queries](#container-queries)), `@property` (see
[Custom properties with a type](#custom-properties-with-a-type)). Not supported: `@page`.

### Container queries

A component that's used in places of different widths (a card in a sidebar and in the main panel, an item row in a
narrow and a wide list) can style itself by the room it's given, not by the size of the screen. Make the element
around it a container, and `@container` rules ask for its size:

```css
.slot { container-type: inline-size; }        /* its width may be asked for */

.card  { display: block; }
.title { font-size: 14px; }

@container (min-width: 320px) {               /* the slot is at least 320px wide */
  .card  { display: flex; gap: 12px; }        /* picture beside the text */
  .title { font-size: 20px; }
}
@container (width < 120px) { .text { display: none; } }
```

![One card in a panel that grows: past the width in its @container rule, the picture moves beside the text](images/css-container.png)

- `container-type: inline-size` lets the width be asked for, and `size` the width and the height (`height`,
  `aspect-ratio`, `orientation`). A container's size then doesn't depend on what's in it: one that isn't given a
  width by its place (an inline block, a float, a flex item without `flex: 1`) is as wide as an empty box, and with
  `size` one without a height is as high as an empty box. Give such a container its size.
- The conditions are those of `@media` for sizes: `min-width`, `max-width`, the comparisons (`width >= 300px`,
  `200px < width <= 400px`), `inline-size`, `block-size`, joined by `and`, `or`, `not`. The size is that of the
  container's content box, and `em` in a condition is the container's font size.
- An element asks the nearest container around it that can answer. `container-name: sidebar` (or the shorthand
  `container: sidebar / inline-size`) names one, and `@container sidebar (min-width: 300px)` asks that one wherever
  it is above the element. An element doesn't ask itself; its `::before` and `::after` do.
- `@container style(--theme: dark) { ... }` asks for the value of a custom property of the element around (any
  element: no `container-type` is needed).
- The units `cqw`, `cqh` (`cqi`, `cqb`), `cqmin` and `cqmax` are hundredths of the container's width and height:
  `font-size: 6cqw` is text that grows with its card. Outside any container they're of the view.

A page whose containers keep their sizes costs nothing more than a page without them. On the frame a container gets
its size, or a new one, what's in it is styled and laid out once more. A transition doesn't start from the style an
element had for an instant before its container was first laid out.

### Layers

`@layer` puts rules in cascade layers. A layer that's named later wins over an earlier one, whatever the
selectors, and rules outside every layer win over all layers. That lets you keep a reset or a library's styles
under your own without counting selectors:

```css
@layer reset, base, theme;            /* the order, once */

@layer reset { * { margin: 0; } button { border: none; background: none; } }
@layer base  { button { padding: 8px 14px; border-radius: 8px; background: #2d3a5c; color: white; } }
@layer theme { .danger { background: #b3261e; } }

.wide { padding-inline: 32px; }       /* outside every layer: over all of them */
```

![Three layers and the rules outside them: the later layer wins, whatever its selectors](images/css-layers.png)

Layers can be inside layers (`@layer theme { @layer dark { ... } }`, or `@layer theme.dark { ... }`), a layer
without a name is one of its own, and a sheet can be imported into one (`@import url(reset.css) layer(reset);`).
For `!important` declarations the order is the other way round, as in a browser: the first layer's wins. There is
one order for the whole page, shared by `App.css` and every component's style, so name it once at the top of
`App.css`. `revert-layer` rolls a property back the way `revert` does.

### Custom properties with a type

`@property` registers a custom property: what its values are, whether elements inside inherit it, and the value it
has where nothing sets it. It's what makes a gradient move.

```css
@property --turn { syntax: "<angle>"; inherits: false; initial-value: 0deg; }
@property --fill { syntax: "<percentage>"; inherits: false; initial-value: 0%; }

.dial { background: conic-gradient(from var(--turn), gold, crimson, royalblue, gold); animation: spin 4s linear infinite; }
@keyframes spin { to { --turn: 360deg; } }

.bar { background: linear-gradient(to right, seagreen var(--fill), dimgray var(--fill)); }
.bar.loading { animation: load 2s ease-out forwards; }
@keyframes load { to { --fill: 100%; } }
```

![A conic gradient turned by an animated --turn, and a bar filled by --fill](images/css-property.png)

- `syntax`: `"<length>"`, `"<number>"`, `"<integer>"`, `"<percentage>"`, `"<length-percentage>"`, `"<color>"`,
  `"<angle>"`, `"<time>"`, `"<custom-ident>"`, a word of your own, alternatives (`"<length> | auto"`), lists
  (`"<length>+"` with spaces, `"<color>#"` with commas), or `"*"` for anything. A value that isn't of the syntax
  counts for nothing: the property keeps its inherited or its initial value. A rule that isn't complete (no
  `syntax`, no `inherits`, no `initial-value` for a syntax other than `"*"`) registers nothing, as in a browser.
- With `inherits: false` a value set on a panel doesn't reach the elements in it: each starts from the initial
  value.
- **Animations.** A registered length, number, percentage, angle, time or color moves in a `@keyframes`
  animation, and everything that reads it through `var()` moves with it: a gradient's angle or stop, a size, a
  color, a number in `opacity` or `scale`. A gradient can't be animated in CSS; a property inside it can. A
  property that isn't registered changes at the half between two keyframes.
- A running animation of one allocates nothing and restyles nothing. Starting one costs about as much as styling
  the element five to twenty times.
- **Transitions.** `transition: --turn 0.3s` (or `all`) moves a registered property of those types when its value
  changes, and with it what reads it: `.dial:hover { --turn: 90deg; }` turns the gradient. The properties that read
  it move in a straight line from what they show to their new values, with the custom property's duration and
  easing. A property that the same rule changes for another reason (a color beside the `--turn`) changes at once.
  The `transitionend` event names `--turn`. A running one allocates nothing when what moves is painted or turned (a
  gradient, a color, a rotation); a size that moves with it costs what a transition of the size itself costs.
- Not supported: reading the property's own value while it's animated (code that reads `--turn` gets the value
  without the animation, and elements inside the animated one that read it don't follow), lengths of the font
  (`em`) as values that are moved, and in a transition what doesn't follow the property in a straight line (a hue
  in `hsl()` goes straight from one color to the other; a `@keyframes` animation follows the hue).

## Values

Lengths in every unit (`px`, `em`, `rem`, `ex`, `ch`, `cap`, `lh`, `rlh`, `vw`, `vh`, `vmin`, `vmax`, the small /
large / dynamic viewport units, the container units `cqw`, `cqh`, `cqi`, `cqb`, `cqmin`, `cqmax`, `%`); `calc()`, `min()`, `max()`, `clamp()` and the other math functions:
`round()` (with `nearest`, `up`, `down`, `to-zero`), `mod()`, `rem()`, `sin()`, `cos()`, `tan()`, `asin()`,
`acos()`, `atan()`, `atan2()`, `pow()`, `sqrt()`, `hypot()`, `log()`, `exp()`, `abs()`, `sign()`, alone or inside
each other (`width: round(down, 33.3%, 8px)` keeps a column on a grid of eight pixels, and
`translate: calc(cos(40deg) * 90px) calc(sin(40deg) * 90px)` puts a marker on a circle; a length divided by a
length isn't accepted); colors (named, hex, `rgb()`, `hsl()`, `hwb()`, `lab()`, `lch()`, `oklab()`, `oklch()`,
`color()` in `srgb`, `srgb-linear`, `display-p3` and the `xyz` spaces, `currentColor`, system colors);
`color-mix()` in every one of those spaces with its percentages and hue methods
(`color-mix(in srgb, var(--accent) 85%, black)` for a darker shade, `color-mix(in oklab, gold, transparent 40%)`
for a clearer one, and with `currentColor` a tint of the element's own text color:
`background: color-mix(in srgb, currentColor 12%, transparent)`); a color made from another one,
`oklch(from var(--accent) calc(l + 0.15) c h)` (see below); `light-dark()` wherever a color is written (see
below); custom properties and `var()`; `env(safe-area-inset-*)`; `attr()`, `counter()` and `counters()` in `content`.

![round() keeps a column on an 8 px grid, and sin() and cos() put markers on a circle](images/css-math.png)

### A color made from another one

Every color function takes a color to start from: `from`, the color, and then the parts of the result. The parts
of the first color have names, which stand for its numbers:

```css
:root { --accent: rgb(40, 120, 200); }

.button         { background: var(--accent); }
.button:hover   { background: oklch(from var(--accent) calc(l + 0.1) c h); }   /* lighter, the same hue */
.button:active  { background: oklch(from var(--accent) calc(l - 0.1) c h); }   /* darker */
.button.ghost   { background: rgb(from var(--accent) r g b / 20%); }           /* the same color, mostly clear */
.badge          { background: hsl(from var(--accent) calc(h + 180) s l); }     /* the color across the wheel */
.icon           { fill: rgb(from currentColor r g b / 0.6); }                  /* the text color, 60% of it */
```

![Every shade made from one accent color: when --accent changes, the hover, press, ghost and badge colors follow](images/css-colors.png)

| Function | The names | What their numbers are |
|---|---|---|
| `rgb()` | `r` `g` `b` | 0 to 255 |
| `hsl()` | `h` `s` `l` | a hue in degrees, then 0 to 100 |
| `hwb()` | `h` `w` `b` | a hue in degrees, then 0 to 100 |
| `lab()`, `oklab()` | `l` `a` `b` | as the function is written: `l` up to 100 in `lab()`, up to 1 in `oklab()` |
| `lch()`, `oklch()` | `l` `c` `h` | the same, and a hue in degrees |
| `color(from ... srgb ...)` and the other spaces | `r` `g` `b`, or `x` `y` `z` | 0 to 1 |
| each of them | `alpha` | 0 to 1 |

A part is a name, a number, a percentage, `none`, or a `calc()` (or another math function) that works with the
names. Without `/ alpha` the result keeps the first color's alpha. `oklch()` is the one to change lightness in,
because the same step looks the same on every hue.

### Two looks from one set of colors

`light-dark(a, b)` is the color `a` in an element whose `color-scheme` is light, and `b` where it's dark. It works
wherever a color does: alone, in a gradient, in a shadow, inside `color-mix()`, in a custom property.
`color-scheme` is inherited, so one rule switches every color under it:

![One window in both looks: as it is on the left, and with the class night on the right](images/styling-light-dark.png)

```css
:root  { --panel: light-dark(#f4f1e8, #1b2130); --ink: light-dark(#222, #e8e8e8);
         --edge: light-dark(rgb(0 0 0 / 0.2), rgb(255 255 255 / 0.15)); }
.night { color-scheme: dark; }

.window { background: var(--panel); color: var(--ink); border: 1px solid var(--edge);
          box-shadow: 0 8px 24px light-dark(rgb(0 0 0 / 0.25), black); }
```

Put the class `night` on the page's root, or on one window, and everything inside takes its second colors. Take
it off and the first ones are back. `color-scheme` takes `normal`, `light`, `dark`, both names (`light dark`: the
element follows what `@media (prefers-color-scheme: dark)` reads) and `only`. An element that names no scheme is
light.

### Gradients in a color space

![One blue and one yellow blended four ways, each with its CSS](images/styling-gradient-spaces.png)

Name a color space after the direction and the gradient is blended in it: `linear-gradient(to right in oklab, ...)`,
`in oklch`, `in oklch longer hue`. This works in linear, radial and conic gradients. Without a name, a gradient
whose stops include an `oklch()`, `lab()`, `color()` or `color-mix()` color is blended in Oklab, as in a browser.

## Properties

| Area | Properties |
|---|---|
| Box | `display` (`block`, `inline`, `inline-block`, `flow-root`, `flex`, `inline-flex`, `grid`, `inline-grid`, `table` and its parts, `inline-table`, `list-item`, `contents`, `none`), `float` (`left`, `right`, `inline-start`, `inline-end`), `clear`, `shape-outside` and `shape-margin` (see [Text round a shape](#text-round-a-shape)), `box-sizing`, `width` / `height` and their min / max (with `min-content`, `max-content`, `fit-content`), `aspect-ratio`, margins, paddings, borders (every style, radii), `outline` (every style too). The same by their logical names (`margin-inline-start`, `padding-block`, `inset-inline`, `border-inline-end-color`, `inline-size`, `border-start-start-radius`...): `inline-start` is the left side in text that runs from the left and the right side in text that runs from the right, and in vertical text the top. For `inset`, `outset`, `groove` and `ridge` see [Borders that look carved or raised](#borders-that-look-carved-or-raised) |
| Positioning | `position` (`static`, `relative`, `absolute`, `fixed`, `sticky`), insets, `z-index` |
| Flex | every flex property, `gap`, `order`, the alignment properties |
| Columns | `columns`, `column-count`, `column-width`, `column-gap`, `column-rule` and its three parts, `column-fill`, `column-span`, `break-before`, `break-after`, `break-inside`, `orphans`, `widows` (see [Columns](#columns)) |
| Tables | `border-collapse`, `border-spacing`, `caption-side`, `empty-cells`, `table-layout`; HTML tables with their attributes (`width`, `height`, `border`, `cellspacing`, `cellpadding`, `align`, `valign`, `bgcolor`, `colspan`, `rowspan`, `span`...) |
| Grid | templates (named lines, areas, `repeat()` with `auto-fill` / `auto-fit`, `minmax()`, `fr`), auto placement (`dense`), spans, implicit tracks, alignment, `gap` |
| Overflow | `overflow` (`visible`, `hidden`, `clip`, `scroll`, `auto`), `overflow-clip-margin` (how far outside its box an `overflow: clip` box lets its content show: a length, from the padding box or from `content-box` / `border-box`. For a glow or a badge that reaches a little over the edge and no further. Only on a box that clips both ways with `clip`, as in a browser), `scroll-behavior`, `scrollbar-width`, `scrollbar-gutter`, `scrollbar-color`, `text-overflow`, `line-clamp` / `-webkit-line-clamp` |
| Text | the font properties (`font-feature-settings`, `font-variant` and its parts `font-variant-caps`, `font-variant-ligatures`, `font-variant-numeric`, `font-synthesis`; see [Small capitals](#small-capitals)), `color`, `line-height`, `text-align`, `text-align-last`, `text-indent`, `text-transform`, `white-space` (and its two parts, `white-space-collapse` and `text-wrap-mode`), `text-wrap` and `text-wrap-style` (`balance` gives a title or a short text lines of about one length, see [Titles with lines of one length](12-Text-and-Languages#titles-with-lines-of-one-length); `pretty` and `stable` wrap as `auto`), `word-break`, `overflow-wrap`, `line-break`, `hyphens` (`manual`, soft hyphens), `letter-spacing`, `word-spacing`, `tab-size`, `text-decoration-*` (lines under, over and through the text; `solid`, `double`, `dotted`, `dashed` and `wavy`; a thickness and a color of their own; `text-decoration-skip-ink`; see [Underlines and other lines](12-Text-and-Languages#underlines-and-other-lines)), `text-underline-offset`, `text-shadow`, `-webkit-text-stroke` (width and color), `-webkit-text-fill-color`, `paint-order`, `text-spacing-trim`, `direction`, `unicode-bidi`, `vertical-align`, `writing-mode` and `text-orientation` (see [Vertical text](12-Text-and-Languages#vertical-text)) |
| Backgrounds | every background property, several layers, linear / radial / conic gradients (and repeating ones; blended in a color space when one is named, as in `linear-gradient(to right in oklab, ...)` or `in oklch longer hue`, and in Oklab by themselves when a stop is an `oklch()`, `lab()`, `color()` or `color-mix()` color, as in a browser: see [Gradients in a color space](#gradients-in-a-color-space)), `background-clip: text` (the background shows only inside the element's letters, see [Text](12-Text-and-Languages#text-filled-with-a-gradient)), `background-blend-mode` (see [A background whose layers blend](#a-background-whose-layers-blend)), `box-shadow`. An inline element that's broken over several lines runs one image or gradient through all of them |
| Frames | `border-image` and its five parts: `border-image-source` (a picture, an svg or a gradient), `border-image-slice` (with `fill`), `border-image-width`, `border-image-outset`, `border-image-repeat` (`stretch`, `repeat`, `round`, `space`). See [A frame from one picture](#a-frame-from-one-picture-border-image) |
| Effects | `filter` and `backdrop-filter` (`blur`, `brightness`, `contrast`, `drop-shadow`, `grayscale`, `hue-rotate`, `invert`, `opacity`, `saturate`, `sepia`; not `url()`), `opacity` applied to the element as a whole, `clip-path` (`inset()`, `xywh()`, `rect()`, `circle()`, `ellipse()`, `polygon()`, `path()`, reference boxes, and `url(#id)` for a `clipPath` of the page: see [A clip path drawn in an SVG](#a-clip-path-drawn-in-an-svg)), `mask` and its longhands (images and gradients, alpha and luminance; `mask-composite` other than add is drawn as add), `mix-blend-mode` (every mode, `plus-lighter`), `isolation` |
| Images | `object-fit`, `object-position`, `image-rendering` |
| Transforms | `transform` (2D and 3D functions), `translate`, `rotate`, `scale`, `transform-origin`, `perspective`, `perspective-origin`, `transform-style`, `backface-visibility`; `transform-box` for the shapes inside an svg, which take these properties too (see [Shapes turned by CSS](14-Icons-and-SVG#shapes-turned-by-css)); `offset-path` with a `path()`, `offset-distance`, `offset-rotate`, `offset-anchor` and the `offset` shorthand (see [Moving along a path](#moving-along-a-path)) |
| Animation | `transition-*`, `animation-*` (keyframes, iteration, direction, fill mode, play state, timing functions with `steps()`, `cubic-bezier()` and `linear()` with stops, as in `linear(0, 0.8 30%, 0.4 60%, 1)` for a bounce or a spring written out), `animation-composition` (`replace`, `add`, `accumulate`: see [Animations that add up](#animations-that-add-up)), `will-change`. A `clip-path` moves from one shape to another of the same kind (see [A clip path that moves](#a-clip-path-that-moves)) |
| Interaction | `cursor` (with images), `pointer-events`, `user-select`, `touch-action`, `caret-color`, `accent-color`, `appearance` (`auto`, `none`, `base-select`), `visibility`, `opacity` |
| Lists | `list-style-*`: `disc`, `circle`, `square`, `decimal`, `decimal-leading-zero`, `lower-` / `upper-roman`, `lower-` / `upper-alpha` (`-latin`), `lower-greek`, or a string marker |
| Counters | `counter-reset`, `counter-increment`, `counter-set`; `counter(name)`, `counter(name, upper-roman)` and `counters(name, ".")` in the `content` of `::before`, `::after` and `::marker`, in the list styles above (see [Counters](#counters)) |
| SVG | `fill`, `fill-opacity`, `fill-rule`, `stroke`, `stroke-opacity`, `stroke-width`, `stroke-linecap`, `stroke-linejoin`, `stroke-miterlimit`, `stroke-dasharray`, `stroke-dashoffset`, `stop-color`, `stop-opacity`, `vector-effect` (`non-scaling-stroke`) (also as presentation attributes) |

### Borders that look carved or raised

`inset`, `outset`, `groove` and `ridge` take one color and draw two: a darker one where the light from the top
left doesn't reach, and a lighter one where it does. Three things about them come from the browser and may
surprise you:

- A border of these styles whose color you didn't set is a pale gray, whatever the text's color is. (In every
  other style a border without a color has the text's color.) So `border: 2px inset` on a red text is gray, and a
  plain `<hr>` is a pale line. Set `border-color` to get that color's dark and light. A table and its cells are the
  exception: theirs come from the text's color.
- Black, and any color about as dark, can't be made darker, so its two colors are both lighter than it (black
  gives two grays). White and colors about as light are their own light side.
- A `groove` or `ridge` one pixel wide is a plain line of its color. There's no room for two halves.

### A frame from one picture (`border-image`)

This is what other engines call a nine-slice or a sliced sprite. One picture of a frame serves boxes of every
size: it's cut in nine parts, the four corners keep their shape, the four sides are stretched or repeated along the
box, and the middle fills it. A game's windows, buttons, tooltips and slots are usually drawn this way.

![One frame picture cut in nine parts, framing a window, a button, slots and a tall bar; below, borders made of gradients](images/styling-border-image.png)

```css
.window {
    border: 24px solid transparent;                        /* how wide the frame is drawn */
    border-image: url("frame.png") 24 fill / 24px round;   /* cut 24 px in from each edge of the picture */
}
.slot { border: 6px solid; border-image: url("slot.png") 12 fill; }   /* a frame drawn at half its size */
.rule { border-bottom: 1px solid;                                     /* a line that fades out at both ends */
        border-image: linear-gradient(to right, transparent, gray, transparent) 1; }
.glow { border: 3px solid; border-image: linear-gradient(45deg, gold, deeppink) 1; }   /* a border in a gradient */
```

- `border-image-slice` says where the picture is cut: so many of its pixels in from the top, right, bottom and
  left (one to four numbers, or percentages of the picture). With `fill` the middle part is drawn too, over the
  box's background. Without it the middle is left out.
- `border-image-width` is how wide the sides are drawn. Left out, it's the border's own width, so
  `border: 24px solid` is the usual way to give it, and the content keeps clear of the frame. A number is that
  many border widths, and `auto` is the size of the cut itself.
- `border-image-outset` draws the frame that far outside the box, so a glow or a shadow that's part of the
  picture doesn't push the content.
- `border-image-repeat` says how the sides and the middle fill their places: `stretch` (one piece pulled long),
  `repeat` (pieces of their own size, cut off at the ends), `round` (a whole number of pieces, each made a little
  wider or narrower) or `space` (whole pieces with even gaps). With two words, the first is across and the second
  down.
- The frame is drawn in place of the border's own lines. The border needs a style (`solid`) for its width to
  count, and its color doesn't show. While the picture is loading nothing is drawn, and if it can't be loaded the
  border's own lines are.
- Write `border` first. `border: ...` written after `border-image` takes the image away again, as in a browser,
  because the shorthand sets it back.
- Round corners (`border-radius`) don't cut the frame. They cut the background under it.

A frame costs nothing after it's first drawn, as long as its box stays as it is.

### A clip path that moves

A transition or an animation takes `clip-path` from one shape to another when the two are of one kind: two
`inset()` (with or without round corners), two `circle()` or two `ellipse()` whose radii are lengths or
percentages, two `polygon()` with the same number of points, or two `path()` with the same commands. That gives
you a wipe, a reveal from a corner, or a shape that opens:

```css
.panel      { clip-path: inset(0 100% 0 0); transition: clip-path 0.3s ease-out; }   /* closed: nothing shows */
.panel.open { clip-path: inset(0 0 0 0); }                                           /* wiped in from the left */

.badge       { clip-path: polygon(50% 0, 100% 50%, 50% 100%, 0 50%); transition: clip-path 0.2s; }   /* a diamond */
.badge:hover { clip-path: polygon(0 0, 100% 0, 100% 100%, 0 100%); }                                  /* opens to a square */

@keyframes iris { from { clip-path: circle(0 at 50% 50%); } to { clip-path: circle(75% at 50% 50%); } }
```

Shapes of two kinds (a circle to a polygon), polygons with different numbers of points, a radius written as
`closest-side` or `farthest-side`, and shapes in different boxes don't move: a transition between them doesn't
run, and an animation switches from one to the other at its half, as in a browser. To move between a triangle and
a square, give the triangle a fourth point on one of its sides. Each frame paints the clipped box again and
nothing else. Nothing is laid out.

### A clip path drawn in an SVG

`clip-path: url(#id)` cuts an element to the shapes of a `<clipPath>` of the page: a shape drawn once, in your
vector editor, and used by any number of elements.

```html
<svg width="0" height="0" style="position: absolute">
  <clipPath id="hex" clipPathUnits="objectBoundingBox">
    <polygon points="0.25,0 0.75,0 1,0.5 0.75,1 0.25,1 0,0.5"/>
  </clipPath>
  <clipPath id="tab"><path d="M 0 8 Q 0 0 8 0 H 72 L 90 18 V 40 H 0 Z"/></clipPath>
</svg>
```

```css
.avatar { clip-path: url(#hex); }   /* a hexagon, whatever size the avatar is */
.tab    { clip-path: url(#tab); }   /* a drawn outline, in pixels from the tab's corner */
```

- With `clipPathUnits="objectBoundingBox"` the shapes are fractions of the element's border box (0 to 1 across and
  down), so the clip fits elements of any size. Without it they're in CSS pixels from the border box's top-left
  corner.
- The clipPath may hold `rect`, `circle`, `ellipse`, `polygon`, `polyline`, `path` and `use` of one of them, each
  with its own `transform`. What stays is what any of them covers. `clip-rule="evenodd"` on a path (or on the
  clipPath, for all of its shapes) leaves holes. A clipPath with no shapes leaves nothing.
- The svg that holds it must be displayed (give it no size, as above; not `display: none`). An id that no
  displayed clipPath has clips nothing, and the element is drawn whole, which is also what you see before the svg
  is there.
- What's cut away isn't hit by the pointer.
- When code changes a shape in the clipPath (an attribute of it, or the clipPath's `transform`), the whole page is
  painted again: fine now and then. For a clip that moves every frame, animate a CSS shape instead (see
  [A clip path that moves](#a-clip-path-that-moves)).

Not read: a clipPath's own `clip-path`, text in a clipPath, `<animate>` inside it, and an address in another file
(`url(shapes.svg#hex)`).

### A background whose layers blend

`background-blend-mode` blends each background layer with the layers under it and with the background color: a
picture tinted by a color, a gradient that darkens a texture, a pattern laid over a color in `overlay`. One mode
for all layers, or a list, one for each (`multiply`, `screen`, `overlay`, `darken`, `lighten`, `color-dodge`,
`color-burn`, `hard-light`, `soft-light`, `difference`, `exclusion`, `hue`, `saturation`, `color`, `luminosity`).

```css
.card       { background: url(paper.png) rgb(60, 110, 200); background-blend-mode: multiply; }   /* blue paper */
.card.rare  { background-color: rgb(170, 60, 200); }                                             /* the same paper, purple */
.plate      { background: linear-gradient(rgba(255, 255, 255, 0.6), rgba(0, 0, 0, 0.6)), url(steel.png), rgb(90, 96, 110);
              background-blend-mode: overlay, luminosity; }
```

- It's free: a hundred tinted cards are still drawn in the page's one draw call.
- Only the box's own background is blended. What's behind the box doesn't take part (that's `mix-blend-mode`).
- The layers must be clipped to one box (`background-clip` the same for all, the usual case). Layers clipped to
  different boxes are drawn one over the other without a blend, and the page's own background (on `html` or
  `body`) isn't blended.

### Text round a shape

Lines beside a float keep off the float's box. With `shape-outside` they keep off a shape instead: text flows round
a round portrait, along the slope of a banner, into the notch of a badge.

```css
.portrait { float: left; width: 80px; height: 80px; margin-right: 8px; border-radius: 50%;
            shape-outside: circle(50%); }
.banner   { float: right; width: 120px; height: 120px;
            clip-path: polygon(100% 0, 100% 100%, 0 100%); shape-outside: polygon(100% 0, 100% 100%, 0 100%); }
```

- The shapes are those of `clip-path`: `circle()`, `ellipse()`, `inset()` (with `round`), `polygon()`, `path()`,
  and one of the float's boxes alone (`margin-box`, `border-box`, `padding-box`, `content-box`), which follows the
  box's `border-radius`. A shape is in the float's margin box unless a box is named after it
  (`circle(50%) content-box`).
- `shape-margin` keeps the text that much further from the shape.
- The shape changes where lines go and nothing else. It isn't drawn (give the float a `border-radius` or the same
  `clip-path` to show it), other floats and blocks still keep off the float's box, and a shape counts only inside
  the float's margin box.
- `shape-outside` moves from one shape to another of the same kind in a transition or an animation, as `clip-path`
  does, and the lines follow it as it moves.

Not read: a picture as the shape (`shape-outside: url(...)`): the declaration is dropped.

### The first letter and the first line

`::first-letter` styles the first letter of a block of text, and `::first-line` its first line, wherever the line
happens to end. A drop cap for a quest's story, a first line in small capitals:

```css
.story::first-letter { float: left; font: 700 40px/36px Georgia, serif; color: gold; margin-right: 6px; }
.story::first-line   { color: aqua; font-variant: small-caps; }
```

- **The first letter** is the first letter or digit of the block's first line, with the punctuation right before
  and after it (`"A`, `(1)`). It takes fonts, colors, backgrounds, margins, padding and borders. With `float` it's
  a drop cap: the lines beside it start after it. A block has no first letter when its first line starts with a
  picture, an inline-block or a line break.
- **The first line** takes what its text inherits: the font properties, `color`, `letter-spacing`, `word-spacing`,
  `text-transform`, `line-height`. The line is as long as it is in that style, so a larger font puts fewer words on
  it. An element inside the line keeps what it sets itself (`<b style="font-size: 8px">`) and takes the rest from
  the line.
- Both reach into the first block inside (`article::first-line` styles the first line of the article's first
  paragraph), and both can be set on one element; the letter then inherits from the line.
- States work as on any rule: `p:hover::first-line { color: gold; }`.

Not done: a background or a text decoration on `::first-line` itself (on `::first-letter` they're drawn), and a
value in `em` set by an element inside the first line stays what the block's font gives it.

### Small capitals

`font-variant-caps: small-caps` (or `font-variant: small-caps`, or `small-caps` in the `font` shorthand) draws
lowercase letters as small capitals, and `all-small-caps` draws the capitals small too. A font that has small
capitals of its own is drawn with them. With any other font the capitals are drawn at seven tenths of the size, as
a browser does it. `petite-caps` and `all-petite-caps` are drawn as small capitals when the font has no petite
ones, `unicase` draws capitals small beside lowercase letters, and `titling-caps` shows only in a font made for it.
`font-synthesis: none` (or `font-synthesis-small-caps: none`) leaves the text as it is in a font without small
capitals.

### Columns

A block with `columns`, `column-count` or `column-width` lays its content out in columns: the text runs down the
first column, then down the next. Think of an item's description, a long list of items, a page of rules.

```css
.story  { columns: 2; column-gap: 16px; column-rule: 1px solid gold; }
.items  { column-width: 120px; }             /* as many columns of at least 120px as fit */
.story h3 { column-span: all; }              /* a heading across all the columns */
.card   { break-inside: avoid; }             /* never broken between two columns */
```

- `column-count` is how many columns there are, and `column-width` the least width of one (the columns share the
  width that's there); `columns` sets both. `column-gap` is the space between two columns (`normal` is `1em`), and
  `column-rule` a line down the middle of it, with the widths, styles and colors of a border. A rule takes no room,
  and is drawn only between two columns that have content.
- **The columns are as tall as their content needs** (`column-fill: balance`, the default): the content is shared
  out evenly. With `column-fill: auto` and a `height` (or a `max-height`), each column is filled to the bottom
  before the next one starts. Content that needs more columns than the box has room for goes on to the side, where
  `overflow` scrolls or cuts it.
- **Where a column ends.** A line of text is never cut. A break isn't made after the first line of a paragraph or
  before its last one when it can be made elsewhere (`orphans` and `widows`, 2 each, say how many lines stay
  together). `break-inside: avoid` keeps a box in one column, `break-before: column` and `break-after: column`
  start a new column, and `break-before: avoid` and `break-after: avoid` keep a box with the one beside it.
  Pictures, form controls, flex and grid containers, tables and boxes that clip or scroll are never broken.
- A block that's broken between two columns keeps its background and borders in both, with no border and no round
  corners where it goes on in the next column.
- `column-span: all` on a child of the container puts it across all columns. The content before it and the content
  after it are in columns of their own.
- The older names are read too: `page-break-inside: avoid`, `-webkit-column-break-inside`, `-webkit-columns`.

```css
.rules { columns: 3; column-gap: 24px; column-rule: 2px dotted currentColor; }
.rules li { break-inside: avoid; }
```

Columns cost nothing on a page that doesn't change, and a change inside costs what it would cost in one column,
however many columns there are.

Not done: a flex container, a grid or a table inside columns isn't broken between them (a browser breaks them
between their rows), a box with `column-span: all` must be a child of the container itself, and a float that
doesn't fit under the lines of its column stays there.

### Counters

Counters number things in the order of the page: quest steps, the rows of a score table, chapters and their
sections.

```css
.quests { counter-reset: step; }
.quests li { counter-increment: step; }
.quests li::before { content: counter(step) ". "; }

ol { counter-reset: item; list-style: none; }
li { counter-increment: item; }
li::before { content: counters(item, ".") " "; }      /* 1, 1.1, 1.2, 2 ... */
```

A counter started by an element counts on through what's in it and through the elements after it. Started again
inside (a list in a list item) it's a counter of its own there, and `counters()` writes all of them. An element
that isn't displayed counts nothing. On a page that uses counters, putting an element in or taking one out numbers
the page again (every number after it may change): fine for a list that changes now and then, not for one that
changes every frame.

### Moving along a path

An element with `offset-path: path("...")` is put on that path: the point of the path at `offset-distance` takes the
element's middle, and the element is turned the way the path goes there. Animate the distance and it moves along:
a marker on a route, a coin that flies into the purse along an arc, a loading dot that goes round.

```css
@keyframes along { to { offset-distance: 100%; } }

.coin { offset-path: path("M 30 140 C 90 10, 200 10, 260 140"); animation: along 0.8s ease-in forwards; }
.dot  { offset-path: path("M 60 75 A 60 50 0 1 1 180 75 A 60 50 0 1 1 60 75 Z"); animation: along 2s linear infinite; }
```

- The path is written as an svg path (`M`, `L`, `C`, `Q`, `A`, `Z` and the others), in pixels, from the top-left
  corner of the element's own box where layout put it.
- `offset-distance` is a length or a percentage of the path's length. Past the end of a closed path (one that ends
  with `Z`) it goes round again; on an open path it stops at the ends.
- `offset-rotate`: `auto` (the default) turns the element the way the path goes, `reverse` the other way,
  `auto 90deg` adds an angle, and an angle alone (`0deg`) keeps the element upright.
- `offset-anchor` names the point of the element that's put on the path (`0 0` is its corner). `auto` is its
  `transform-origin`, the middle unless set.
- `translate`, `rotate` and `scale` apply after it and `transform` before it, as in a browser. The pointer finds the
  element where it's drawn.
- `offset-path` itself moves from one path to another with the same commands, as `clip-path` does.

A frame of such an animation costs what a `transform` animation costs: it styles, lays out and paints nothing, and
allocates nothing.

Not read: `ray()`, a basic shape (`circle()`, `inset()` ...), a box alone or `url()` as the path. A declaration with
one of them is dropped.

### Animations that add up

An animation replaces the value its element has. With `animation-composition: add` its value is put on top of that
value instead: a transform after the element's own transform, a number or a length added to it. So one set of
keyframes serves boxes that stand in different places or are turned differently, and two animations of the same
property both show:

```css
@keyframes nudge { from { transform: translateX(0); } to { transform: translateX(12px); } }
@keyframes spin  { to { transform: rotate(360deg); } }
@keyframes hop   { 50% { transform: translateY(-20px); } }

/* Each arrow keeps its own turn and is nudged along the way it points. */
.arrow       { animation: nudge 0.6s ease-in-out infinite alternate; animation-composition: add; }
.arrow.up    { transform: rotate(-90deg); }
.arrow.right { transform: rotate(0deg); }

/* A coin that spins and hops: the hop is added to the spin. Without the property only the hop would show. */
.coin { animation: spin 2s linear infinite, hop 0.8s ease-in-out infinite; animation-composition: replace, add; }
```

The property is a list like the other `animation-*` properties, one entry for each name in `animation-name`. The
`animation` shorthand doesn't set it. A keyframe may carry its own (`from { transform: translateX(10px);
animation-composition: add; }`).

| Value | `add` | `accumulate` |
|---|---|---|
| Numbers, lengths, percentages (`opacity`, `width`, `margin`, `border-radius`, `background-position`, `letter-spacing` ...) | Summed | Summed |
| Colors | Summed, channel by channel | The same |
| `transform` | The animation's functions after the element's own | Functions that match are summed one by one (`translateX(10px)` and `translateX(30px)` give `translateX(40px)`, two `scale()` give `a + b - 1`); where the lists stop matching, the rest is summed as a matrix |
| `translate`, `rotate`, `scale` | Translations summed, turns one after the other, scales multiplied | The same |
| `filter` | The animation's functions after the element's own | Functions that match are summed (`blur(2px)` and `blur(6px)` give `blur(8px)`); lists that don't match: the animation's value alone |
| `box-shadow`, `text-shadow` | The animation's shadows after the element's own | Shadow by shadow |
| Anything that isn't a number (`visibility`, a `clip-path`, a keyword such as `auto`) | Replaces, as without the property | The same |

An animation that has no `from` (or no `to`) keyframe starts from (or ends at) the value below it: the element's
own value, or what the animation named before it in `animation-name` shows at that moment. An animation that adds
allocates nothing while it runs.

## The engine's own properties

A few properties are the engine's own, for what a game needs and a browser doesn't have. A browser ignores them,
so the same style sheet still works there.

| Property | Meaning |
|---|---|
| `-devcore-text-rendering: auto \| bitmap \| sdf` | Text as bitmap glyphs (sharpest at their own size) or distance fields (sharp at any size and any angle). `auto` uses bitmaps unless the text is transformed ([Text and languages](12-Text-and-Languages#sharp-text-at-any-size)) |
| `-devcore-nav-up / -down / -left / -right: <selector>` | Where gamepad and arrow-key navigation goes from this element |
| `-devcore-nav: auto \| none` | Inherited. `none` takes the element (and what's in it) out of Tab and of gamepad and arrow-key navigation; a `-devcore-nav-*` that names it still goes there ([Input](11-Input#choosing-what-navigation-reaches--devcore-nav)) |
| `-unity-material: url(...)` | A material of your project (by its name, or from a `Resources` folder) drawn every frame into the element's box, over its background: an animated background, a shader shine ([World UI and Unity content](15-World-UI-and-Unity-Content#unity-content-in-pages)) |
| `audio: none \| url(...) \| "name"`, with an optional volume | A sound played when the rule starts to apply: `button:hover { audio: url(hover) 0.5; }`, `button:active { audio: url(click); }` ([Audio](16-Audio)) |

![-devcore-text-rendering: the same turned title as bitmap glyphs and as distance fields](images/css-textrender.png)

![Sounds in the style: a tick on hover or when the gamepad focus arrives, a click on press](images/css-audio.png)

![-unity-material: a shader's shine drawn inside a rare item's rounded box](images/css-material.png)

## Not supported

`@page`, and `writing-mode: vertical-lr` with more than one line: its lines follow each other from the right,
as those of `vertical-rl` do, where a browser starts them at the left. One line is where a browser has it. The
rest of vertical text is on [Text and languages](12-Text-and-Languages#vertical-text).

Drawn with a difference:

- **Clips inside each other in transformed elements.** `overflow: hidden` inside `overflow: hidden` clips as it
  should when the inner one is only moved inside the outer one (scrolled, sticky, translated), which is every list
  in a window that is scaled or turned as a whole. It also clips when the inner box is itself turned or scaled
  against the outer one (a ring gauge made of two turned halves, placed by a turn of its parent): both clip. A
  third clip around those two, in a space turned yet another way, doesn't clip.
- **Rounded clips inside each other**: what the two share is clipped, and a corner is rounded only where a rounded
  corner of one of them reaches it. A scrolling list in the middle of a rounded panel has square corners, and one
  that fills the panel's top has the panel's top corners.
- **White space between the items of a flex or grid container** is no item, whatever `white-space` says (`pre`,
  `pre-line`...). A template can break its lines between items.
- **A custom scroll bar's thickness** is a whole number of pixels, cut off as Chrome cuts it: `0.4vw` of a 1920 px
  screen (7.68 px) is 7 px. A thickness in percent gives no bar.
- **`color-scheme` chooses for `light-dark()` and nothing else.** A browser also darkens its own form controls,
  scroll bars and system colors (`Canvas`, `CanvasText`) in a dark element. Here they keep their look, so give
  them their colors with `light-dark()` too.
- **A gradient `in oklch` or `in lch` that starts or ends at white or a gray.** Such a color has no hue, and the
  gradient keeps the other stop's hue all the way (white to blue is light blue in between). Chrome starts the
  colorless end at another hue, which depends on the color at the other end (white to blue begins toward sky blue,
  white to red toward a pale yellow), so the tints near that end differ. With black, and in `hsl` and `hwb` with
  any colorless stop, Chrome keeps the other stop's hue too and the two agree.
- **A mix with `currentColor` inside a larger value is made where it's declared.** A color property whose whole
  value is the mix (`border-color`, `background-color`, `fill`, a text stroke) is mixed with the color of each
  element it reaches, as in a browser, so a child that inherits it gets its own tint. The same goes for a color
  made from `currentColor` (`fill: rgb(from currentColor r g b / 50%)` on a group gives each shape in it half
  of its own color). A mix that's one part of a
  gradient or of a list of shadows is made once, with the color of the element that writes it. A child that
  inherits that gradient or shadow and has another `color` keeps its parent's result.
- **A balanced text** (`text-wrap: balance`) of more than six lines, one with a word too long for its line, and
  one beside a float are left as they are, as Chrome leaves them.
- **`white-space: break-spaces`** breaks a line after a space, never before one. A word that fits at the end of a
  line without the space after it goes to the next line with it, and of two spaces the second may start a line.

---

Previous: [Game code](07-Game-Code) | [Contents](Home) | Next: [Styling controls](09-Styling-Controls)
