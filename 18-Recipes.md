# Recipes

Short how-tos for things games need often, each written the way that costs least.

## A health bar

A fill as wide as its track, scaled to the value. Scaling is a number the graphics card reads: nothing is laid out
or painted again, and it's about four times cheaper than changing the fill's `width`.

```html
<script lang="cs">
    [Prop] public float Fill;   // 0 to 1
</script>

<div class="bar"><i class="fill" style:scale="{Fill} 1"></i></div>

<style>
    .bar { width: 200px; height: 12px; background: #2b303b; }
    .fill { display: block; width: 100%; height: 100%; background: #e5484d; transform-origin: left center; }
</style>
```

`transform-origin: left center` makes the fill shrink towards its left end. Three hundred bars scaled every frame
cost about 0.44 ms ([Performance](17-Performance#numbers)).

## A timer or a score

A text whose digits change and nothing else isn't laid out again: the new digits are drawn over the old ones. That
needs digits of one width, with no kerning between them:

```html
<b class="digits">{score}</b>
<b class="digits">{timeLeft:F1}</b>

<style>
    .digits { font-variant-numeric: tabular-nums; font-kerning: none; }
</style>
```

Many fonts pull a 7 or a 1 towards its neighbour, which makes "47" narrower than "48", and then every step costs a
layout. Some weights of a font have equal-width digits and others don't, so look at your counter with a 7 and a 1
in it. When the number can grow longer (99 to 100), give its box a set width, so the label next to it doesn't move.

## A ring gauge

A speed dial, a cooldown ring, a progress circle.

![The gauge at 90, 250 and 360 degrees, over a dark track ring](images/recipes-ring-gauge.png)

An SVG ring whose `stroke-dashoffset` follows the value works too, and it's drawn again for every value
([Icons and SVG](14-Icons-and-SVG#an-svg-that-code-changes): about 0.16 ms at 64 px). A `conic-gradient` is painted
again each time. A ring that costs nothing per frame changes a transform, not the ring itself. Build it from two
halves, each turned into a window that shows one half of the gauge:

```html
<script lang="cs">
    using System;

    [Prop] public float Angle;   // 0 to 360

    [Derived] float First => Math.Min(Angle, 180);
    [Derived] float Second => Math.Max(Angle - 180, 0);
</script>

<div class="gauge">
    <i class="half right"><i class="turn" style:rotate="{First}deg"><i class="ring"></i></i></i>
    <i class="half left"><i class="turn" style:rotate="{Second}deg"><i class="ring"></i></i></i>
</div>

<style>
    .gauge { position: relative; width: 120px; height: 120px; }
    i { display: block; }
    .half { position: absolute; top: 0; width: 50%; height: 100%; overflow: hidden; }
    .right { left: 50%; }
    .left { left: 0; }
    /* The other half of the ring, out of sight beside the window, turned into it about the gauge's middle. */
    .turn { position: absolute; top: 0; width: 100%; height: 100%; overflow: hidden; will-change: transform; }
    .right .turn { left: -100%; transform-origin: 100% 50%; }
    .left .turn { left: 100%; transform-origin: 0 50%; }
    .ring { position: absolute; top: 0; width: 200%; height: 100%; box-sizing: border-box; border: 10px solid gold; border-radius: 50%; }
    .right .ring { left: 0; }
    .left .ring { left: -100%; }
</style>
```

Each change of the angle is two rotations, so nothing is styled, laid out or painted again. The dark track in the
picture is one more element under the two halves: a ring of the same size in a dull color.

The gauge can itself sit in a box that's turned or scaled, and both clips of a half still cut
([Styling](08-Styling#not-supported) has the limits for clips inside each other). Upright, the two halves meet
without a mark. In a box that's turned, a hairline can show where they meet, as it does in a browser: two smoothed
edges side by side.

## A film, or an animated picture

The engine doesn't play GIF files. Put the frames side by side in one picture (a sprite sheet: 8 across and 5 down
gives 40 frames) and step through them with a single animation of `step-end` keyframes on one element:

```html
<div class="film"><unity-texture class="frames" src="Films/Guide"></unity-texture></div>

<style>
    .film { width: 320px; height: 180px; overflow: hidden; }
    .frames { display: block; width: 800%; height: 500%; animation: film 4s step-end infinite; }
    @keyframes film {
        0% { translate: 0 0; } 2.5% { translate: -12.5% 0; } 5% { translate: -25% 0; }   /* ... one for each frame ... */
        97.5% { translate: -87.5% -80%; }
    }
</style>
```

Only one element moves, and only in the frames where the picture changes. Nothing is painted again and nothing is
allocated. `<unity-texture>` shows a texture by the name it's registered under, or by its path in a Resources
folder ([World UI and Unity content](15-World-UI-and-Unity-Content#unity-content-in-pages)).

---

Previous: [Performance](17-Performance) | [Contents](Home) | Next: [Editor tools](19-Editor-Tools)
