# Styling controls

Some parts of a page are drawn by the engine itself: scrollbars, the select's drop-down list, sliders,
checkboxes and radio buttons, progress bars, meters and color inputs. They're styled with the CSS Chrome uses for
them, so the same styles work in a browser.

![Every control, every part: a slider, a progress bar, a meter, a switch and a color input, each styled by its parts](images/css-controls.png)

Want to start from working code? [Control examples](10-Control-Examples) has six small components we made for this
page's controls, with pictures and complete code: text fields, scroll bars, selects, a select with icons,
checkboxes and switches, and sliders.

## Text fields

A text field (`<input>`, `<textarea>`) is styled like any box: border, background, round corners, padding, `font`.
`::placeholder` styles the hint shown while it's empty, `:focus` the field being typed in, and `:disabled` one
that's turned off. For an icon inside a field, put the icon and the field in one box that draws the border, and
light that box with `:focus-within`. [Control examples](10-Control-Examples#text-fields) has a complete one.

## Scrollbars

`overflow` decides when a box scrolls, on each axis: `overflow-x` / `overflow-y` (or `overflow: x y`) set to `auto`
(a scrollbar when the content doesn't fit), `scroll` (always a scrollbar), `hidden` (clipped, no scrollbar; code can
still scroll it), `clip` or `visible`.

By default scrollbars are thin overlays that take no space (games rarely want desktop scrollbars); `scrollbar-width`
(`auto`, `thin`, `none`) and `scrollbar-color: <thumb> <track>` adjust them. A box whose element has a
`::-webkit-scrollbar` rule gets **custom scrollbars**, as in Chrome: they take their space from the box's content
area (the box keeps its size), and each part is a box styled by its own pseudo-element:

| Pseudo-element | The part |
|---|---|
| `::-webkit-scrollbar` | The whole bar. Its `width` is the vertical bar's thickness, its `height` the horizontal one's (15 px when not set); `display: none` hides the bars (the box still scrolls). |
| `::-webkit-scrollbar-track` | The track the thumb moves in, between the buttons; its `margin` insets it from the ends. |
| `::-webkit-scrollbar-track-piece` | The track before the thumb (`:start`, `:decrement`) and after it (`:end`, `:increment`). |
| `::-webkit-scrollbar-thumb` | The thumb. Its length follows how much of the content shows; its `height` (`width` on the horizontal bar) or `min-height` is its minimum (17 px when not set). |
| `::-webkit-scrollbar-button` | The buttons at the ends: up / left (`:decrement`) and down / right (`:increment`). Only there when styled; 15 px long unless `height` (vertical) or `width` (horizontal) says otherwise. A press scrolls a line, and again while held. |
| `::-webkit-scrollbar-corner` | The square where the two bars meet. |

Parts take backgrounds (colors, gradients, images, so a button can show an icon), borders, `border-radius`,
`box-shadow`. Pseudo-classes after the part test its state: `:hover` and `:active` (the part under the pointer, the
part pressed), `:vertical` / `:horizontal`, `:decrement` / `:increment`, `:start` / `:end`, `:corner-present`,
`:enabled` / `:disabled` (nothing to scroll). Before the part they test the element as usual
(`.list:hover::-webkit-scrollbar-thumb`).

```css
.inventory { overflow-y: auto; }
.inventory::-webkit-scrollbar { width: 14px; background: #151824; }
.inventory::-webkit-scrollbar-thumb { background: #c9a13a; border: 3px solid #151824; border-radius: 7px; }
.inventory::-webkit-scrollbar-thumb:hover { background: #f5c542; }
.inventory::-webkit-scrollbar-button { height: 14px; background: #262a3c center / 9px no-repeat; }
.inventory::-webkit-scrollbar-button:vertical:decrement { background-image: url(icons/up.svg); }
.inventory::-webkit-scrollbar-button:vertical:increment { background-image: url(icons/down.svg); }
```

![A long bag with its own scrollbar: a gold thumb that lights on hover, and buttons with icons](images/css-scrollbars.png)

`scrollbar-width` or `scrollbar-color` other than `auto` win over `::-webkit-scrollbar` rules (as in Chrome 121 and
later): the box gets the overlay scrollbars again. In right-to-left boxes the vertical bar is on the left. The page's
own scrollbars (the viewport's) stay overlays.

## Selects

A select keeps the engine's own look and drop-down list (`appearance: auto`). With `appearance: base-select` on the
select **and** on its list, as in Chrome 135 and later, every part of it becomes a box that CSS styles:

```css
select, ::picker(select) { appearance: base-select; }
```

| Part | What it is |
|---|---|
| `select` | The select itself: an `inline-flex` box with a 1 px border in the text color, rounded corners, `0.25em 0.5em` padding, a transparent background and the page's font. |
| `<button>` (first child) | Optional: the select's own button. Its content is shown in the select (it is `display: contents`); it doesn't take the focus, the select does. |
| `<selectedcontent>` | Inside that button: a copy of the chosen option's content (its elements, images and text), made again when the choice or the options change. Without a button, the select shows the chosen option's label. |
| `::picker-icon` | The arrow, after the content (`content: "▾"`, `margin-inline-start: auto`). Set `content` to other text, or to `""` with a size and a `background-image` for an icon; `content: none` removes it. |
| `::picker(select)` | The drop-down list, shown while the select is `:open`: a box of the top layer, above everything on the page (it isn't clipped by the select's ancestors), white with a 1 px border, scrolling when its options don't fit. |
| `option` | A flex row (`gap: 0.5em`, at least 24 px high) that can hold anything: images, inline SVG, spans. `:checked` is the chosen one, `:disabled`, `:hover`, `:active`; the one the keys move to is `:focus` / `:focus-visible`. |
| `::checkmark` | Before each option's content: `✓` on the chosen option, hidden on the others. Change its `content`, move it with `order`, or remove it with `content: none`. |
| `optgroup`, `hr` | A group (its `label` in bold above its options) and a separator line. |

```css
.inventory { border: 1px solid #c9a13a; border-radius: 6px; background: #1e2130; color: #e8e2cf; }
.inventory:open { border-color: #f5c542; }
.inventory::picker-icon { content: ""; width: 12px; height: 12px; background: url(icons/arrow.svg) center / contain no-repeat; }
.inventory:open::picker-icon { transform: rotate(180deg); }
.inventory::picker(select) { margin-top: 4px; border-radius: 6px; background: #1e2130; max-height: 240px; }
.inventory option:checked { background: rgba(245, 197, 66, 0.15); }
.inventory option::checkmark { order: 1; color: #f5c542; }
```

```html
<select class="inventory" bind:value={weapon}>
    <button><selectedcontent></selectedcontent></button>
    <option value="sword"><img src="icons/sword.png"> Iron sword</option>
    <option value="bow"><img src="icons/bow.png"> Long bow</option>
</select>
```

![A weapon select with appearance: base-select, open: item icons in the options, the chosen one marked](images/css-select.png)

The list opens below the select, from its start edge, at least as wide as the select; where it doesn't fit there,
above the select, then extending toward the start (Chrome's `position-area` and `position-try-fallbacks`); where it
fits nowhere, below, as tall as the room there. It follows the select when the page scrolls. Its `margin` keeps it
apart from the select, `max-height` limits it, and `top` / `left` / `right` / `bottom` move it within its place.

A press on the select opens and closes the list; a click on an option chooses it (the page sees the option's
`click` first, then `input` and `change` on the select); a press elsewhere closes it. The keys work as on a classic
select: Space, Alt+Down or F4 open it, the arrows, Home, End, Page Up and Page Down move between the enabled options,
Enter or Space choose, Escape and Tab close it; a gamepad's d-pad moves and its confirm button chooses. The options
are elements of the page: `bind:value`, events and queries see them as usual.

## Range sliders

A range is built as Chrome builds it: `::-webkit-slider-container` (a flex box) holding
`::-webkit-slider-runnable-track` holding `::-webkit-slider-thumb`. Each part is a box that CSS styles. With
`appearance: none` on the range and on its thumb, nothing native is left:

```css
.volume { appearance: none; width: 240px; background: transparent; }
.volume::-webkit-slider-runnable-track { height: 6px; border-radius: 3px; background: linear-gradient(90deg, #8a6a1e, #f5c542); }
.volume::-webkit-slider-thumb {
    appearance: none; width: 18px; height: 18px; margin-top: -6px; border-radius: 50%;
    background: #fff7dc; border: 3px solid #f5c542;
}
.volume:hover::-webkit-slider-thumb { box-shadow: 0 0 10px #f5c542; }
```

- The thumb is laid out at the top of the track's content box, so its `margin-top` centers it
  (`(track height - thumb height) / 2`), then moved along the track by the value: from the track's start to its end
  less the thumb's width (from the right in right-to-left ranges). Dragging follows the same track.
- A range is 129 px wide unless sized, and as tall as its track (or its thumb, when that is taller). Given a
  `height` of its own, the track and the thumb stand in the middle of it.
- Without `appearance: none` on the thumb (or with the native look on the range), the thumb is the native 16 px
  circle in the `accent-color`; a styled track still shows. A range without styled parts keeps its whole native look:
  the part of the track up to the thumb in the `accent-color`, the rest light, or dark when the accent color is a
  light one (gold), so the two parts stay apart. A disabled range is gray, and the empty part of its track lets
  what's behind it show through.
- `:hover`, `:active`, `:focus` and `:focus-visible` after a part (`::-webkit-slider-thumb:hover`) test the range.

## Checkboxes and radio buttons

`appearance: none` removes a checkbox's or radio button's native look: it is then a box like any other (0 x 0 unless
sized), and its `::before` and `::after` draw what it shows. `:checked`, `:indeterminate`, `:disabled` and
`:focus-visible` style its states:

```css
.switch { appearance: none; position: relative; width: 44px; height: 24px; border-radius: 12px; background: #3a3f55; }
.switch::before { content: ""; position: absolute; left: 3px; top: 3px; width: 18px; height: 18px; border-radius: 50%; background: white; }
.switch:checked { background: #2e7d4f; }
.switch:checked::before { left: 23px; }
```

`::before` and `::after` also show over the native look, as in Chrome.

With their native look, checkboxes and radio buttons are drawn as in Chrome, at any size. `accent-color` colors a
checked checkbox, and a checked radio button's ring and dot. On a light accent color (gold, a light blue) the check
mark and the radio button's ground are dark instead of white, so the mark stays readable. A disabled one is partly
see-through: what's behind it shows through.

```css
input[type=checkbox], input[type=radio] { accent-color: gold; width: 20px; height: 20px; }
```

## Progress bars and meters

`<progress value="30" max="100">` shows how far something is. Without a `value` it shows that something is going on
(its bar moves to and fro). `<meter min max low high optimum value>` shows a measure, in a color that says whether
the value is good: with `optimum` above `high`, high values are green, those between `low` and `high` yellow, and
low ones red. With `optimum` below `low` it's the other way round. Both are ten and five ems wide and one high
unless sized, and stand in a line like a word.

```html
<progress value={loaded} max={total}></progress>
<meter min="0" max="100" low="25" high="60" optimum="100" value={fuel}></meter>
```

Out of the box they look as in Chrome, and `accent-color` colors a progress bar's value. To draw them yourself,
take the native look off the progress bar and style the parts, each inside the one before:

```css
.loading { appearance: none; width: 320px; height: 14px; }
.loading::-webkit-progress-bar { background: #1c1c2a; border-radius: 7px; }
.loading::-webkit-progress-value { background: linear-gradient(90deg, #f5c542, #ff8a3c); border-radius: 7px; }

.fuel::-webkit-meter-bar { background: #1c1c2a; border: 1px solid #555; border-radius: 3px; }
.fuel::-webkit-meter-optimum-value { background: #58d68d; }
.fuel::-webkit-meter-suboptimum-value { background: #f5c542; }
.fuel::-webkit-meter-even-less-good-value { background: #e74c3c; }
```

- A progress bar is drawn by its parts once it has `appearance: none`, or a background or a border of its own. A
  meter always is (its bar is the middle half of its height).
- The value part is as wide as the value's share of the bar. Setting the `value` attribute every frame costs no
  layout of the page and no memory: the bar alone is laid out and painted again.
- `progress:indeterminate` matches a progress bar without a value.
- For a bar that follows a number every frame, a `<div>` with a typed `scale` or `width` (see
  [Performance](17-Performance)) is the cheapest of all. These two elements are the convenient way, and they say
  what they are.

## Color inputs

`<input type="color">` shows a color: a small box (50 by 27 px) with a swatch of its value in it. The value is any
CSS color, in the attribute or set from code, and it's kept and read back as `#rrggbb`: `red` is `#ff0000`,
`rgb(10 20 30 / 0.5)` is `#0a141e`, `oklch(0.7 0.2 150)` is `#00bf54`, and anything that isn't a color is black.

```html
<input type="color" class="team" value={teamColor} onclick={PickTeamColor} />
```

```css
.team { appearance: none; width: 40px; height: 24px; border: 0; padding: 0; background: none; }
.team::-webkit-color-swatch-wrapper { padding: 0; }
.team::-webkit-color-swatch { border: 2px solid white; border-radius: 6px; }
```

- Two parts draw it, as in Chrome: `::-webkit-color-swatch-wrapper` (a flex box with a padding of 4px 2px) and,
  inside it, `::-webkit-color-swatch` (a 1px border; its background is the value, whatever background a rule gives
  it).
- The box itself is drawn like a button until it has `appearance: none`, or a background or a border of its own.
- In a line of text it stands on the bottom of its swatch.
- We don't open a color picker of our own. A game has no system window to open, and the picker that suits your
  game is the one you draw: a panel of swatches, three sliders. The click is yours to answer; set `value` once the
  player has chosen.

## Not stylable

The engine draws no spin buttons on number fields and doesn't resize text areas by dragging, so
`::-webkit-inner-spin-button` and `::-webkit-resizer` have nothing to style (`resize: none` hides the text area's grip).

---

Previous: [Styling](08-Styling) | [Contents](Home) | Next: [Control examples](10-Control-Examples)
