# Text and languages

The engine does its own text (no TextMeshPro), and it comes out the way it does in Chrome, with the same fonts, the
same glyph positions and the same line breaks. Every script works, also mixed in one line, with a font picked per
character.

## Fonts

A page names fonts like a web page: `font-family: "Noto Sans", sans-serif`, and `@font-face` for the game's own
files:

```css
@font-face {
    font-family: Title;
    src: url(resources://ui/fonts/Title-Bold.ttf);   /* the file is Resources/ui/fonts/Title-Bold.ttf.bytes */
    font-weight: 700;
    unicode-range: U+0000-024F;
}
```

TrueType and OpenType files (`.ttf`, `.otf`, `.ttc` collections, CFF outlines) and color fonts (COLR v0, CBDT such as
Noto Color Emoji, sbix) are read. A face without the weight or slope asked for is drawn in synthetic bold or oblique,
as Chrome does (`font-synthesis` turns that off). Not read: WOFF / WOFF2, variable fonts, COLR v1 and SVG glyphs.

Generic families (`sans-serif`, `serif`, `monospace`, `system-ui`...) are the system's: on Windows the fonts Chrome
uses (Arial, Times New Roman, Consolas, Segoe UI), on Android, macOS, iOS and Linux their usual fonts. A font pack can
serve them instead (below): on WebGL it has to, since a browser gives no access to the system's fonts.

Which face a weight gets: among the fonts your project adds, the CSS rule decides (`font-weight: 500` takes a 500
face, otherwise a lighter one before a heavier one). Among the faces of a font installed on Windows it's the
nearest weight, as Chrome chooses there: Segoe UI has no medium face, so `font-weight: 500` in it is Semibold and
800 is Black. `<b>` and `<strong>` are `bolder`, which is 700 in normal text and 900 inside text that's already 600
or more (a heading). `text-transform: uppercase` writes out letters whose capital form is several letters:
"straße" becomes "STRASSE", and the ligature "ﬁ" becomes "FI".

## Fallback: a font for every character

When the fonts the CSS names lack a character, the engine looks further, per character, in this order:

1. the game's **font packs** for the character's script (and the page's language),
2. the platform's own choice for the character,
3. the system's fonts known for that script, then any installed font that has it.

The `lang` attribute counts: Chinese, Japanese and Korean share characters but not glyph shapes, and
`lang="ja"`, `zh-Hans`, `zh-Hant` or `ko` choose the right font. Emoji (with variation selectors and
sequences) come from a color font.

![The starter app in Japanese: every text, from the title to the settings, finds its font](images/05-japanese-settings.png)

### Font packs

A game that ships its fonts (always on WebGL and consoles; on other platforms so that text looks the same everywhere)
lists them under **Font packs** in [Engine Settings](03-Engine-Settings) (**Tools → DevCore → Engine Settings**).
Each pack has:

- font files, renamed to `*.ttf.bytes` (or `.otf.bytes`, `.ttc.bytes`);
- the scripts it is for: ISO 15924 codes (`Arab`, `Hebr`, `Deva`, `Thai`...), or `Hans`, `Hant`, `Jpan`, `Kore`,
  `Emoji`, `Symbols`, `Math`, `Default`;
- optionally the generic families it serves (`sans-serif`, `serif`...), usually only for the base pack.

The first pack listed for a script or a generic family is tried first. A pack can be switched off, and **Use System
Fonts** says whether the fonts installed on the device are searched after the packs. Both are read when the game
starts. With no font packs, a page uses the fonts named in its CSS, then the system's.

Code can add packs later, for example from an asset bundle the game loads:

```csharp
UiFontPack.AddTo(CoreEngine.Resources.Fonts, packs);
```

Packs added this way come after the settings' packs for a script, and before them for a generic family.

## Scripts

Complex scripts are shaped properly, with ligatures, kerning and marks: Arabic (joining), Hebrew, the nine Indic
scripts, Khmer, Myanmar, Thai, Lao, Hangul, and others such as Tibetan, Javanese and Balinese. OpenType features can
be set with `font-feature-settings` and `font-variant-*`.

Lines break by the Unicode rules, with the CJK options (`line-break`, `word-break`). Thai, Lao, Khmer and Burmese
have no spaces between words and still break at word boundaries (their word lists are loaded the first time such
text is shown). `hyphens: manual` breaks at soft hyphens, and CJK punctuation spacing (`text-spacing-trim`) works as
in Chrome.

## Right to left

Arabic and Hebrew text is reordered with the Unicode bidirectional algorithm; `direction: rtl` (or `dir="rtl"`)
lays out the block from the right (alignment, inline order, flex and grid order, list markers, scroll origin), and
`unicode-bidi` isolates or overrides. Text fields edit right-to-left text; the arrow keys follow the field's
direction.

`dir="auto"` takes the direction from the text, from its first letter. On a text field or a text area that's the
text the player typed, so one box serves every language, whatever the interface's own language is:

```html
<textarea dir="auto" bind:value={notes}></textarea>
```

In a text area each paragraph then runs from the side of its own first letter. Leave `dir="auto"` off a field that
shows a placeholder: while it's empty it's left-to-right, and its placeholder would stand on the left in an Arabic
interface.

## Vertical text

We set text vertically the way Japanese and Chinese books are set, with the `writing-mode` a browser uses. Lines
run down the page and follow each other from the right (`vertical-rl`), or lie on their side (`sideways-rl` reads
down the page, `sideways-lr` up the page, with lines from the left). The old names `tb-rl` and `tb` mean
`vertical-rl`. Use it for a label along the edge of a panel, a tab that stands upright, or a whole page of Japanese:

```css
.tab     { writing-mode: sideways-lr; }                   /* a Latin label, read from the bottom up */
.novel   { writing-mode: vertical-rl; height: 320px; }    /* lines 320px long, as many as the text needs */
.heading { writing-mode: vertical-rl; text-orientation: upright; }
```

- The element's height is the length of its lines. Give it one: without it the lines are as long as the text, up to
  the height of the box around it or of the screen. Its width is what its lines take, unless you give it one (the
  lines then start at its right edge).
- In `vertical-rl`, characters that stand upright in vertical writing do: ideographs, kana, Hangul, fullwidth
  letters. Latin letters, digits and brackets lie on their side, as in a browser. `text-orientation: upright` stands
  every character upright, one under the other, and `text-orientation: sideways` lays them all down.
- A font's vertical forms and metrics are used where it has them: commas and full stops sit in the upper right of
  their square, and two punctuation marks that meet close up. A font without them still works.
- Everything in the element turns with its lines: spans, backgrounds, borders and padding, underlines, inline
  blocks, blocks, flex and grid containers. `width`, `height`, `margin-top` and the other properties that name a
  side keep meaning the screen's sides. The logical ones (`margin-inline-start`, `inline-size`, `padding-block`)
  follow the text, which is usually what you want inside vertical text: `inline-size` is the length of the lines,
  and `margin-block-start` the space before the first line.
- Rectangles, hit testing, hover, clicks and selection work as anywhere else, and computed styles give the screen's
  sides and sizes.

A few things to know:

- `vertical-lr` (lines that run down the page and follow each other from the left) is right for one line, which is
  what a label has: it stands at the left of its box. With more than one line, the lines follow each other from the
  right, like those of `vertical-rl`.
- A picture, an SVG or an emoji inside vertical text is drawn turned with the line, not upright. Put an icon next to
  the vertical element, not in it.
- A gradient, a background image and a `transform` on an element inside vertical text aren't turned back: they're
  drawn as if the line were horizontal.
- `writing-mode` on the page's root element, on a table or its parts, on a form control and on an inline element
  (`display: inline`) does nothing. Give an inline element `display: inline-block`.
- An absolutely positioned element in a vertical element that holds it (`position: relative`) is placed from the
  inside of that element's padding, not from its border as in a browser. It's the same place when there's no
  padding.

## Text with an outline

![Titles, numbers and a name tag with outlined text](images/text-outline.png)

```css
.title  { color: white; -webkit-text-stroke: 4px #16233f; paint-order: stroke; }
.hollow { -webkit-text-fill-color: transparent; -webkit-text-stroke: 2px gold; }
```

- `-webkit-text-stroke` (or `-webkit-text-stroke-width` and `-webkit-text-stroke-color`) draws a line along the
  outline of every letter, half of its width outside the letter and half inside. Without a color it takes the
  text's. `thin`, `medium` and `thick` are 1, 3 and 5 forty-eighths of the font size, as in Chrome.
- The line is drawn over the letters, so it takes its inner half from them and thin letters fill up. With
  `paint-order: stroke` it's drawn under them: the letters stay whole and the line shows as a border around them.
  That's usually what a title or a number over a picture wants.
- `-webkit-text-fill-color` fills the letters with a color of its own (`transparent` leaves hollow letters).
  `color` stays what `currentcolor` means everywhere else (borders, a `text-shadow` without a color).
- Underlines and other lines of the text take the stroke's color when the text has a stroke, otherwise the fill
  color.
- All four are inherited, and they can change with a class, a `style:` directive or a transition like any other
  property. Each stroke width keeps its own picture of every letter it's used on, so animate a stroke's color
  rather than its width. Color glyphs (emoji) have no outline to stroke.

## Text filled with a gradient

![Titles filled with gradients](images/text-gradient.png)

```css
.title { background: linear-gradient(90deg, gold, deeppink, deepskyblue);
         background-clip: text; -webkit-background-clip: text; color: transparent; }
```

- `background-clip: text` shows the element's background only inside its letters: a gradient, a picture or a
  plain color. `color: transparent` lets it be seen alone, and a half-clear `color` tints it.
- The letters are those of the element's own text and of the blocks and inline elements inside it. Inline blocks
  and flex items are wholes of their own and take no part. Underlines are filled too, and a `-webkit-text-stroke`
  makes the letters as fat as its width, whatever its color.
- A `text-shadow` is drawn over the filled letters, as in a browser. Leave it off such a text, or put the shadow
  on an element around it with `filter: drop-shadow(...)`.
- Each background layer has its own clip: `background-clip: text, border-box` fills the letters with the first
  layer and the box with the second.

What it costs: one gradient, picture or color behind plain letters costs nothing extra, because the letters are
drawn with the rest of the page in its one draw call. Anything more (two layers clipped to the text, a color under a
gradient, an underline, an emoji, an inline element broken over two lines, letters that scroll in a box inside it)
costs what an element with a mask costs: the element is drawn on its own, which splits the page's draw call around
it. Either way the element is painted whole when its text or something in it changes. Good for a title, a rank, a
price tag or the gold on a HUD; not for a hundred list rows whose numbers keep changing.

## Titles with lines of one length

![A banner, a quest card and two tooltips: wrapped as usual on the left, balanced on the right](images/text-balance.png)

```css
.card h3  { text-wrap: balance; }
.banner   { text-align: center; text-wrap: balance; }
.tooltip  { text-wrap: balance; }
```

`text-wrap: balance` gives a title, a tooltip or a short paragraph lines of about one length, instead of a full
line and a short rest.

- A text of up to six lines is balanced. In a block with a forced line break, what comes before the break is.
- Left as it is: a longer text, a text with a word too long for its line, and a text beside a float.
- The block keeps its size, and `text-align` works as always.
- `pretty` and `stable` wrap the usual way.

`white-space` can also be written as its two parts, `white-space-collapse` and `text-wrap-mode`.

## Underlines and other lines

![Underlines in each style, with the CSS that makes them](images/text-underlines.png)

`text-decoration` draws lines under, over and through text. A line can be `solid`, `double`, `dotted`, `dashed` or
`wavy`, and it can have a thickness (`text-decoration-thickness`), a color (`text-decoration-color`) and a distance
from the text (`text-underline-offset`) of its own.

- A line under or over text leaves a gap where a letter crosses it, like the tail of a g or a y, as in a browser.
  `text-decoration-skip-ink: none` draws the line straight through. Put it on one element, or on `:root` for a
  whole interface.
- An underline belongs to the element that has it. It stays straight and keeps one thickness under `<sup>`,
  `<sub>` and text of another size inside that element.

## Sharp text at any size

Text is drawn sharp at the size it's shown, and it looks as heavy as it does in a browser: light text on a dark
ground comes out a little heavier than dark text on a light one, as it does there. Text that's rotated or scaled by
a transform would blur that way, so it's drawn in a second way that stays sharp at any size.
`-devcore-text-rendering` chooses between the two: `auto` (the default, which switches by itself), `bitmap`, or
`sdf` (for text whose size is animated, or on world panels seen from any distance).

## Text that changes every frame

A timer, a score or a health value changes without allocating: in a component, `{time:F1}` writes the number
straight into the text; from code, `((Text)node).SetData(span)` takes characters. Only the line that changed is laid
out again, and only its letters are drawn again (see [Performance](17-Performance)).

## Languages in the starter app

The starter app that **Tools → DevCore → Create App** makes has its texts in seven languages: English, Arabic,
Turkish, German, Spanish, French and Japanese, one file each in the game's Locales folder. Choosing a language in its
settings panel changes every text at once, and Arabic turns the whole layout around: the settings panel comes in
from the other side, and the sliders fill from the right. [Locales](13-Locales) shows how the texts are written and
edited.

---

Previous: [Input](11-Input) | [Contents](Home) | Next: [Locales](13-Locales)
