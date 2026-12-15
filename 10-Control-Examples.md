# Control examples

We made six small components that show how to style each kind of control. Every picture on this page was drawn
by the engine in Unity, from the code under it. They aren't files in the package: copy the one you need from this
page, press Play, then make the colors and sizes your game's.

## How to use an example

1. Save the code as a `.dcue` file (the name over each block) in your app's components folder: `Assets/DevCoreUIEngine/App/Components/`.
2. In `Assets/DevCoreUIEngine/App/App.dcue`, import it and write its tag:

```html
<script lang="cs">
    import TextFields from "./Components/TextFields.dcue";
</script>

<TextFields />
```

3. Press Play. Each file has its markup, its styles, and comments that say what each rule does.

The text fields and the select with icons use icons from Material Design Icons (`mdi:sack`, `mdi:lock`,
`mdi:flash` and others). In the editor the engine finds them by name. Before a build, **Tools → DevCore → Download
Used Icons** writes them into the project, so the built game has them and needs no connection
([Icons and SVG](14-Icons-and-SVG)). An icon is `1em` high, so `font-size` sizes it and `color` paints it. The
examples use `'Segoe UI', sans-serif`, and any font of your app works the same way.

The CSS in the examples is the browser's own, including Chrome's names for the parts of controls, so the same
rules style these controls in Chrome and Edge. [Styling controls](09-Styling-Controls) is the full reference.

## Text fields

![Text fields](images/control-text-fields.png)

Fields styled like any box: border, background, round corners, `::placeholder`, a gold border and glow on `:focus`,
and `:disabled`. The "Gold to send" field has an icon inside it: one box holds the `<Icon>` and the field, and
`:focus-within` lights the whole box. The locked field is disabled, and `:has(input:disabled)` dims its box. The
name comes back to the script with `bind:value`. In the picture the first field has the focus, with "Aria" typed
in.

`TextFields.dcue`:

```html
<script lang="cs">
    // Text fields: a plain one, one with an icon inside, and one that is turned off.
    // bind:value keeps heroName equal to what the player types into the first field.
    [State] string heroName = "";
</script>

<div class="card">
    <h3>Text fields</h3>

    <!-- A label and its field. "for" names the field's id: a click on the label puts the cursor in the field. -->
    <label for="hero">Hero name</label>
    <input id="hero" type="text" placeholder="Type a name..." bind:value={heroName} />

    <!-- An icon in a field: a box that holds the icon and the field side by side. -->
    <label for="gold">Gold to send</label>
    <div class="with-icon">
        <Icon id="mdi:sack" />
        <input id="gold" type="number" placeholder="0" />
    </div>

    <!-- A field that can't be used right now. -->
    <label for="guild">Guild</label>
    <div class="with-icon">
        <Icon id="mdi:lock" />
        <input id="guild" type="text" value="Opens at level 10" disabled />
    </div>
</div>

<style>
    /* The card around the fields. */
    .card { width: 320px; padding: 20px 22px 24px; border-radius: 12px; background: #1b1f2d; color: #e8e2cf; font: 15px 'Segoe UI', sans-serif; }
    h3 { margin: 0 0 6px; font-size: 18px; color: #f5c542; }
    label { display: block; margin: 14px 0 6px; font-size: 13px; color: #a9a4b8; }

    /* Every field: its box, its text and the room inside it. */
    input {
        box-sizing: border-box; width: 100%; padding: 9px 12px;
        border: 1px solid #3a3f55; border-radius: 8px;
        background: #11141e; color: #f3eedd; font: inherit;
        outline: none;
    }

    /* The grey hint shown while the field is empty. */
    input::placeholder { color: #6d6a80; }

    /* The field the player is typing in: a gold border and a soft glow. */
    input:focus { border-color: #f5c542; box-shadow: 0 0 0 3px rgba(245, 197, 66, 0.25); }

    /* A field that is turned off. */
    input:disabled { color: #7b778c; }

    /* The box with an icon and a field: the box draws the border, the field in it draws none. */
    .with-icon {
        display: flex; align-items: center; gap: 8px; padding: 0 12px;
        border: 1px solid #3a3f55; border-radius: 8px; background: #11141e;
        color: #8a86a0; font-size: 18px;
    }
    .with-icon input { padding: 9px 0; border: none; background: transparent; box-shadow: none; font-size: 15px; }

    /* :focus-within: the box lights up while the field in it has the focus. */
    .with-icon:focus-within { border-color: #f5c542; color: #f5c542; box-shadow: 0 0 0 3px rgba(245, 197, 66, 0.25); }

    /* :has(): the box of a turned-off field fades. */
    .with-icon:has(input:disabled) { opacity: 0.6; }
</style>
```

## Scroll bars

![Scroll bars](images/control-scroll-bars.png)

One list in three boxes. The first has our own bar, with nothing written for it: small, on top of the content,
taking no room. The second is `scrollbar-width: thin` with `scrollbar-color`. The third is drawn by the page with
`::-webkit-scrollbar`, `-track`, `-thumb` and `-thumb:hover`. A comment shows how to hide a bar and keep the
scrolling.

`ScrollBars.dcue`:

```html
<script lang="cs">
    // The same list in three boxes, each with another scroll bar.
    string[] quests =
    {
        "Find the lost ring", "Feed the chickens", "Talk to the smith", "Gather ten herbs", "Light the beacon",
        "Clear the old mine", "Bring water to the farm", "Mend the bridge", "Hunt the grey wolf", "Deliver the letter",
        "Train with the guard", "Climb the tower",
    };
</script>

<div class="card">
    <h3>Scroll bars</h3>
    <div class="row">
        <div class="column">
            <p class="title">As it comes</p>
            <!-- overflow-y: auto (in the CSS) gives the box a scroll bar when the list is taller than the box. -->
            <div class="list">
                {#each quests as quest}<p>{quest}</p>{/each}
            </div>
        </div>
        <div class="column">
            <p class="title">Thin, in your colors</p>
            <div class="list thin">
                {#each quests as quest}<p>{quest}</p>{/each}
            </div>
        </div>
        <div class="column">
            <p class="title">Drawn by you</p>
            <div class="list custom">
                {#each quests as quest}<p>{quest}</p>{/each}
            </div>
        </div>
    </div>
</div>

<style>
    .card { padding: 20px 22px 24px; border-radius: 12px; background: #1b1f2d; color: #e8e2cf; font: 15px 'Segoe UI', sans-serif; }
    h3 { margin: 0 0 14px; font-size: 18px; color: #f5c542; }
    .row { display: flex; gap: 18px; }
    .title { margin: 0 0 8px; font-size: 13px; color: #a9a4b8; }

    /* A box that scrolls: a fixed height, and overflow-y: auto. */
    .list { width: 190px; height: 160px; overflow-y: auto; padding: 4px 12px; border-radius: 8px; background: #11141e; }
    .list p { margin: 0; padding: 7px 0; border-bottom: 1px solid #23273a; font-size: 14px; }

    /* 1. Nothing to write: a small bar over the content, which takes no room. */

    /* 2. scrollbar-color: the color of the thumb, then of the track. scrollbar-width: thin makes it narrower. */
    .thin { scrollbar-width: thin; scrollbar-color: #f5c542 #23273a; }

    /* 3. Your own bar, part by part: the whole bar, the track it runs in, and the thumb you drag. */
    .custom::-webkit-scrollbar { width: 12px; }
    .custom::-webkit-scrollbar-track { background: #23273a; border-radius: 6px; }
    .custom::-webkit-scrollbar-thumb { background: #c9a13a; border: 3px solid #23273a; border-radius: 6px; }
    .custom::-webkit-scrollbar-thumb:hover { background: #f5c542; }

    /* (To hide a box's bar and still let it scroll: .list::-webkit-scrollbar { display: none; }) */
</style>
```

## Selects

![Selects](images/control-selects-open.png)

Two selects. The first takes a few lines of CSS on its box and keeps our list. The second is styled through and
through with `appearance: base-select`: the list (`::picker(select)`), the options with `:hover` and `:checked`,
`::checkmark`, and the arrow (`::picker-icon`), which `:open` turns over. In the picture the second select is open
and the pointer is on "The coast".

`Selects.dcue`:

```html
<script lang="cs">
    // Two selects. bind:value keeps each field equal to the value of the option the player chose.
    [State] string difficulty = "normal";
    [State] string region = "north";
</script>

<div class="card">
    <h3>Selects</h3>

    <!-- 1. A few lines of CSS change the select's box. Its list stays the engine's own. -->
    <label>Difficulty</label>
    <select class="simple" bind:value={difficulty}>
        <option value="easy">Easy</option>
        <option value="normal">Normal</option>
        <option value="hard">Hard</option>
    </select>

    <!-- 2. With appearance: base-select (see the CSS) the list can be styled too. -->
    <label>Start in</label>
    <select class="styled" bind:value={region}>
        <option value="north">The northern woods</option>
        <option value="coast">The coast</option>
        <option value="desert">The red desert</option>
        <option value="peaks">The frozen peaks</option>
    </select>
</div>

<style>
    .card { width: 320px; height: 330px; padding: 20px 22px 24px; border-radius: 12px; background: #1b1f2d; color: #e8e2cf; font: 15px 'Segoe UI', sans-serif; }
    h3 { margin: 0 0 6px; font-size: 18px; color: #f5c542; }
    label { display: block; margin: 14px 0 6px; font-size: 13px; color: #a9a4b8; }

    /* 1. The select's box: its border, its colors and the room inside. */
    .simple { width: 160px; padding: 8px 12px; border: 1px solid #3a3f55; border-radius: 8px; background: #11141e; color: #f3eedd; font: inherit; }
    .simple:focus { border-color: #f5c542; }

    /* 2. This line makes the select and its list boxes that CSS can style. */
    .styled, .styled::picker(select) { appearance: base-select; }

    .styled { width: 260px; padding: 8px 12px; border: 1px solid #3a3f55; border-radius: 8px; background: #11141e; color: #f3eedd; font: inherit; }

    /* :open is the select while its list is shown. */
    .styled:open { border-color: #f5c542; }

    /* The arrow at the end, turned over while the list is open. */
    .styled::picker-icon { color: #f5c542; }
    .styled:open::picker-icon { transform: rotate(180deg); }

    /* The list. */
    .styled::picker(select) { margin-top: 4px; padding: 4px; border: 1px solid #3a3f55; border-radius: 8px; background: #1b1f2d; }

    /* Each choice in it: the one under the pointer, and the chosen one. */
    .styled option { padding: 7px 10px; border-radius: 6px; color: #e8e2cf; }
    .styled option:hover { background: #2a2f44; }
    .styled option:checked { color: #f5c542; }
    .styled option::checkmark { color: #f5c542; }
</style>
```

## A select with icons

![A select with icons](images/control-icon-select-open.png)

![A select with icons](images/control-icon-select-chosen.png)

Options that hold an `<Icon>` and a name. `<button><selectedcontent></selectedcontent></button>` shows the chosen
option in the closed select, icon and all. Each icon takes its color from its class, and `::checkmark { content:
none }` takes the check mark away. First the open list, with the pointer on "Frost"; then the closed select once
Frost is chosen.

`IconSelect.dcue`:

```html
<script lang="cs">
    // A select whose choices have icons. bind:value keeps element equal to the chosen option's value.
    [State] string element = "flash";
</script>

<div class="card">
    <h3>Spell element</h3>

    <!-- An option can hold anything: here an icon and a name.
         <selectedcontent> inside the select's <button> shows a copy of the chosen option, icon and all. -->
    <select class="elements" bind:value={element}>
        <button><selectedcontent></selectedcontent></button>
        <option value="flash"><Icon id="mdi:flash" class="lightning" /> Lightning</option>
        <option value="water"><Icon id="mdi:water" class="water" /> Water</option>
        <option value="frost"><Icon id="mdi:snowflake" class="frost" /> Frost</option>
        <option value="sun"><Icon id="mdi:white-balance-sunny" class="sun" /> Sunfire</option>
        <option value="nature"><Icon id="mdi:seed" class="nature" /> Nature</option>
    </select>
</div>

<style>
    .card { width: 300px; height: 280px; padding: 20px 22px 24px; border-radius: 12px; background: #1b1f2d; color: #e8e2cf; font: 15px 'Segoe UI', sans-serif; }
    h3 { margin: 0 0 14px; font-size: 18px; color: #f5c542; }

    /* The select and its list become boxes that CSS can style. */
    .elements, .elements::picker(select) { appearance: base-select; }

    .elements { width: 240px; padding: 8px 12px; border: 1px solid #3a3f55; border-radius: 8px; background: #11141e; color: #f3eedd; font: inherit; }
    .elements:open { border-color: #f5c542; }
    .elements::picker-icon { color: #f5c542; }

    /* The copy of the chosen option in the closed select: its icon and name in a row, like in the list. */
    .elements selectedcontent { display: flex; align-items: center; gap: 10px; }

    /* The list, and each choice in it: a row with its icon and its name. */
    .elements::picker(select) { margin-top: 4px; padding: 4px; border: 1px solid #3a3f55; border-radius: 8px; background: #1b1f2d; }
    .elements option { gap: 10px; padding: 7px 10px; border-radius: 6px; color: #e8e2cf; }
    .elements option:hover { background: #2a2f44; }
    .elements option:checked { background: #2f2a1c; }

    /* No check mark: the chosen row has its own background. */
    .elements option::checkmark { content: none; }

    /* The icons: 1em high, so font-size sizes them; color paints them. */
    .elements svg { font-size: 20px; }
    .lightning { color: #f5c542; }
    .water { color: #4fa3ff; }
    .frost { color: #9fe6ff; }
    .sun { color: #ff8a3d; }
    .nature { color: #6fd36f; }
</style>
```

## Checkboxes and switches

![Checkboxes and switches](images/control-checkboxes.png)

The quickest way first: a checkbox in your color with `accent-color`. Then a checkbox drawn in CSS (`appearance:
none`, and a tick made of two borders turned 45 degrees), a switch (a checkbox drawn as a track with a knob that
slides), and radio buttons with a dot made by `radial-gradient`. `:focus-visible` marks the one the keyboard is on,
and `bind:checked` hands each value to the script.

`CheckBoxes.dcue`:

```html
<script lang="cs">
    // Checkboxes, a switch and radio buttons. bind:checked keeps each field equal to whether its box is ticked.
    [State] bool damageNumbers = true;
    [State] bool subtitles = true;
    [State] bool music = true;
</script>

<div class="card">
    <h3>Checkboxes and switches</h3>

    <!-- A label around a checkbox: a click on the text ticks the box too. -->

    <!-- 1. The easiest way: accent-color paints the checkbox in your color. -->
    <label class="line"><input type="checkbox" class="tinted" bind:checked={damageNumbers} /> Show damage numbers</label>

    <!-- 2. A checkbox drawn by your CSS: a box, and a tick when it is checked. -->
    <label class="line"><input type="checkbox" class="box" bind:checked={subtitles} /> Subtitles</label>

    <!-- 3. A switch is a checkbox too, drawn as a track with a knob. -->
    <label class="line"><input type="checkbox" class="switch" bind:checked={music} /> Music</label>

    <!-- 4. Radio buttons: the same name makes them one choice. -->
    <p class="title">Difficulty</p>
    <label class="line"><input type="radio" name="difficulty" class="dot" /> Easy</label>
    <label class="line"><input type="radio" name="difficulty" class="dot" checked /> Normal</label>
    <label class="line"><input type="radio" name="difficulty" class="dot" /> Hard</label>
</div>

<style>
    .card { width: 300px; padding: 20px 22px 18px; border-radius: 12px; background: #1b1f2d; color: #e8e2cf; font: 15px 'Segoe UI', sans-serif; }
    h3 { margin: 0 0 12px; font-size: 18px; color: #f5c542; }
    .title { margin: 14px 0 4px; font-size: 13px; color: #a9a4b8; }
    .line { display: flex; align-items: center; gap: 10px; padding: 6px 0; }

    /* 1. The checkbox's own look, in your color. */
    .tinted { width: 18px; height: 18px; margin: 0; accent-color: #f5c542; }

    /* 2. appearance: none takes the checkbox's own look away: it is a box like any other. */
    .box { appearance: none; position: relative; width: 18px; height: 18px; margin: 0; border: 2px solid #6d6a80; border-radius: 5px; }
    .box:checked { border-color: #f5c542; background: #f5c542; }
    /* The tick: two borders of a small box, turned by 45 degrees. */
    .box:checked::after {
        content: ""; position: absolute; left: 4px; top: 0; width: 5px; height: 10px;
        border: solid #1b1f2d; border-width: 0 2px 2px 0; transform: rotate(45deg);
    }

    /* 3. The switch: a track, and a knob (::before) that moves to the right when it is on. */
    .switch { appearance: none; position: relative; width: 40px; height: 22px; margin: 0; border-radius: 11px; background: #3a3f55; transition: background 0.2s; }
    .switch::before {
        content: ""; position: absolute; left: 3px; top: 3px; width: 16px; height: 16px;
        border-radius: 50%; background: #f3eedd; transition: left 0.2s;
    }
    .switch:checked { background: #c9a13a; }
    .switch:checked::before { left: 21px; }

    /* 4. A round box, with a dot in it when it is the one chosen. */
    .dot { appearance: none; width: 18px; height: 18px; margin: 0; border: 2px solid #6d6a80; border-radius: 50%; }
    .dot:checked { border-color: #f5c542; background: radial-gradient(#f5c542 0 35%, transparent 40%); }

    /* The one that has the keyboard's or the gamepad's focus. */
    input:focus-visible { outline: 2px solid #f5c542; outline-offset: 2px; }
</style>
```

## Sliders

![Sliders](images/control-sliders.png)

A range in your color with `accent-color`, and one drawn in CSS: `appearance: none`, a gradient track
(`::-webkit-slider-runnable-track`), a thumb (`::-webkit-slider-thumb`, with the `margin-top` that centers it) and
a glow on `:hover`, which you see in the picture with the pointer on that thumb. `bind:value` goes straight to an
`int`, shown as a percentage.

`Sliders.dcue`:

```html
<script lang="cs">
    // Two sliders. bind:value keeps each number equal to where the slider stands.
    [State] int music = 70;
    [State] int effects = 45;
</script>

<div class="card">
    <h3>Sliders</h3>

    <!-- 1. The easiest way: accent-color paints the slider in your color. -->
    <label>Music <b>{music}%</b></label>
    <input type="range" class="tinted" min="0" max="100" bind:value={music} />

    <!-- 2. A slider drawn by your CSS: its track and its thumb (see the CSS). -->
    <label>Effects <b>{effects}%</b></label>
    <input type="range" class="custom" min="0" max="100" bind:value={effects} />
</div>

<style>
    .card { width: 300px; padding: 20px 22px 24px; border-radius: 12px; background: #1b1f2d; color: #e8e2cf; font: 15px 'Segoe UI', sans-serif; }
    h3 { margin: 0 0 6px; font-size: 18px; color: #f5c542; }
    label { display: flex; justify-content: space-between; margin: 16px 0 8px; font-size: 13px; color: #a9a4b8; }
    label b { color: #f3eedd; font-weight: 600; }
    input { width: 100%; margin: 0; }

    /* 1. The slider's own look, in your color. */
    .tinted { accent-color: #f5c542; }

    /* 2. appearance: none takes the slider's own look away; its parts are styled one by one. */
    .custom { appearance: none; height: 18px; background: transparent; }

    /* The track the thumb runs along. */
    .custom::-webkit-slider-runnable-track { height: 6px; border-radius: 3px; background: linear-gradient(90deg, #8a6a1e, #f5c542); }

    /* The thumb you drag. margin-top puts it in the middle of the track: (6px - 18px) / 2. */
    .custom::-webkit-slider-thumb {
        appearance: none; width: 18px; height: 18px; margin-top: -6px;
        border: 3px solid #f5c542; border-radius: 50%; background: #fff7dc;
    }
    .custom:hover::-webkit-slider-thumb { box-shadow: 0 0 10px #f5c542; }
</style>
```

---

Previous: [Styling controls](09-Styling-Controls) | [Contents](Home) | Next: [Input](11-Input)
