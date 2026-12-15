# Components

A component is one `.dcue` file: a C# script, markup and its own CSS, together. When you save it, it's compiled to
a C# class with the file's name.

This is the counter of the app **Create App** gives you, in VS Code with the DevCore extension:

![Counter.dcue in VS Code: the script, the markup and the style of one component](images/vscode-counter.png)

## The three parts

```html
<script lang="cs">
    using System;
    using DevCore.UiEngine.Dom;

    [Prop] public string Label = "";

    [State] int count;
    [State] int best;

    void Add(int step)
    {
        count = Math.Max(0, count + step);
        if (count > best) best = count;
    }
</script>

<div class="counter">
    <span class="label">{Label}</span>
    <span class="value">{count}</span>
    <span class="best">{T("counter.best", best)}</span>
    <div class="buttons">
        <button class="small" disabled={count == 0} onclick={() => Add(-1)}>-1</button>
        <button class="main" onclick={() => Add(1)}>{T("counter.add")}</button>
        <button class="small" onclick={() => Add(10)}>+10</button>
    </div>
    <button class="reset" onclick={() => count = 0}>{T("counter.reset")}</button>
</div>

<style>
    .counter { display: flex; flex-direction: column; align-items: center; gap: 14px; }
    .value   { font-size: 128px; font-weight: 800; font-variant-numeric: tabular-nums; }
    .main:hover { transform: translateY(-2px); }
</style>
```

- **`<script lang="cs">`** is plain C#: fields, methods, `using` lines.
- **The markup** is HTML with C# in braces. When `count` changes, only the text that shows it is written again.
- **`<style>`** is CSS that applies to this component's elements only.

<details>
<summary><b>The whole file</b>: <code>Counter.dcue</code> as Create App writes it</summary>

```html
<script lang="cs">
    using System;
    using DevCore.UiEngine.Dom;
    using DevCore.UiEngine.Input;

    [Prop] public string Label = "";

    [State] int count;
    [State] int best;

    Element main;

    void Add(int step)
    {
        count = Math.Max(0, count + step);
        if (count > best) best = count;
        // -1 is switched off at 0, and a switched-off button cannot keep the focus. A pad or keyboard player who
        // was on it goes on from +1 instead of losing the focus.
        if (count == 0 && step < 0) main.Focus();
    }
</script>

<div class="counter">
    <span class="label">{Label}</span>
    <!-- {#key}: the number is built again when it changes, so its pop animation plays on every click. -->
    {#key count}
        <span class="value">{count}</span>
    {/key}
    <span class="best">{T("counter.best", best)}</span>
    <div class="buttons">
        <button class="small" disabled={count == 0} onclick={() => Add(-1)}>-1</button>
        <!-- "home": the button the app gives the focus to when a gamepad is picked up (App.dcue, Device). -->
        <button bind:this={main} class="main home" onclick={() => Add(1)}>{T("counter.add")}</button>
        <button class="small" onclick={() => Add(10)}>+10</button>
    </div>
    <button class="reset" onclick={() => count = 0}>{T("counter.reset")}</button>
</div>

<style>
    .counter {
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 14px;
        min-width: 380px;
        padding: 38px 52px 30px;
        border: 1px solid var(--line);
        border-radius: 30px;
        background: linear-gradient(180deg, rgba(255, 255, 255, 0.08), rgba(255, 255, 255, 0.02));
        box-shadow: 0 30px 80px rgba(0, 0, 0, 0.45);
    }

    .label { font-size: 13px; font-weight: 600; letter-spacing: 0.3em; text-transform: uppercase; color: var(--dim); }

    /* tabular-nums: every digit is as wide as the others, so the number does not shake as it counts. */
    .value {
        font-size: 128px;
        font-weight: 800;
        line-height: 1;
        font-variant-numeric: tabular-nums;
        background: linear-gradient(135deg, #ffffff 15%, var(--accent-2) 60%, var(--accent));
        background-clip: text;
        color: transparent;
        animation: pop 0.35s cubic-bezier(0.2, 1.6, 0.4, 1);
    }

    @keyframes pop {
        from { transform: scale(0.82); opacity: 0.4; }
        to { transform: scale(1); opacity: 1; }
    }

    .best { font-size: 14px; color: var(--dim); }
    /* The buttons change sides in a right-to-left language; their texts (+1, -1) still read left to right. */
    .buttons { display: flex; align-items: center; gap: 12px; margin-top: 8px; }
    .buttons button { direction: ltr; }

    .main {
        padding: 15px 38px;
        border: 0;
        border-radius: 16px;
        background: linear-gradient(135deg, var(--accent), var(--accent-2));
        font-size: 20px;
        font-weight: 700;
        box-shadow: 0 12px 30px rgba(139, 92, 246, 0.45);
        transition: transform 0.12s;
    }

    .main:hover { transform: translateY(-2px); }
    .main:active { transform: scale(0.96); }

    .small {
        width: 64px;
        height: 52px;
        border: 1px solid var(--line);
        border-radius: 16px;
        background: rgba(255, 255, 255, 0.06);
        font-weight: 600;
        transition: background-color 0.2s;
    }

    .small:hover { background: rgba(255, 255, 255, 0.12); }
    /* Dimmer colours, not opacity: opacity on a box with content of its own is a layer (two more draw calls). */
    .small:disabled { border-color: rgba(255, 255, 255, 0.05); background: rgba(255, 255, 255, 0.02); color: rgba(238, 241, 255, 0.3); cursor: default; }

    .reset { padding: 4px 10px; border: 0; background: none; font-size: 13px; color: var(--dim); }
    .reset:hover { color: #ffffff; }
</style>
```

</details>

All three are optional. A file in an app folder (under `Assets/DevCoreUIEngine`, see
[Apps and views](02-Apps-and-Views)) is a component. A component uses another by importing it:

```html
<script lang="cs">
    import Counter from "./Components/Counter.dcue";
</script>

<Counter Label={T("counter.label")} />
```

## The script

| Declaration | |
|---|---|
| `[State] int count;` | State: change it and everything that shows it updates |
| `[Derived] int percent => (int)Math.Round(Value * 100);` | Worked out from state, kept until what it reads changes |
| `[Prop] public string Label = "";` | Given by the parent: `<Counter Label="Score" />`. `[Prop(Required = true)]` must be given |
| `[Prop, Bindable] public float Value;` | A prop the component may change itself. The parent binds it: `<Slider bind:Value={volume} />` |
| `[Effect] void Save() { ... }` | Runs after the page updates, and again whenever what it read changes |
| `[Tick] float timeLeft => Round.TimeLeft;` | Read every frame; the page only updates when the value changed. For values your game systems own |
| `OnMount()`, `OnDestroy()` | When the component comes into the page and when it leaves |

`[State]` fields get their first values when the component is mounted. Change them from `OnMount()` on, or from
game code once the view is ready. What a component starts with comes from its parent, through a `[Prop]`.

The script names types as any C# file does, with `using` lines at its top next to the imports. The attributes above
and `T(...)` need none.

| `using` | For |
|---|---|
| `System` | `Math`, `Action`, `Func`, `DateTime` |
| `System.Collections.Generic` | `List<T>`, `Dictionary<K, V>` |
| `UnityEngine` | `Time`, `Mathf`, `Debug` |
| `DevCore.UiEngine.Dom` | `Element`, `Node`, `Text`, `Document` |
| `DevCore.UiEngine.Input` | `PointerEvent`, `KeyboardEvent`, `WheelEvent`, `FocusEvent`, `InputEvent` |
| `DevCore.UiEngine.Reactivity` | `StateList<T>`, `StateDictionary<K, V>`, `Signal<T>` |
| `DevCore.UiEngine.Localization` | `Locale` |
| `DevCore.UiEngine.View` | `GetBoundingClientRect`, `ElementFromPoint` |

A mistake in the script is shown at its own line of the `.dcue` file, in the Console and in your editor, as for any
C# file. So are warnings, such as a variable you never use.

## The markup

### Text and values

| | |
|---|---|
| `{count}`, `{time:F1}` | A value as text, with C#'s format rules. Numbers are written without allocating |
| `{(open ? "Close" : "Open")}` | A conditional goes in parentheses |
| `{T("menu.play")}`, `{T("hud.gold", gold)}` | A text in the player's language (see Locales). It changes when the language does |
| `disabled={count == 0}`, `title="Level {level}"` | An attribute from C# |
| `class:selected={item == current}` | A class switched on and off |

### Styles from values

```html
<div class="fill" style:width="{health}%"
     style:background-color="{(health < 20 ? Low : Fine)}"></div>
<div class="marker" style:translate="{x}px {y}px" style:opacity={alpha}></div>
```

`style:` sets one property from a value: a number, a number with a unit, two numbers, or a color (a Unity `Color`
or `Color32`). It goes straight to the engine, with no CSS text made or read, and nothing is allocated when the
value changes. That makes it the way to drive a health bar or a marker that moves every frame.

### Events

```html
<button onclick={() => Add(1)}>+1</button>
<div class="track" onpointerdown={Press} onpointermove={Drag}></div>
<div class="menu" listen={menuOpen} onkeydown={Key}></div>
```

A handler is made once, never per frame. `listen={...}` next to an element's handlers lets them run only while its
condition holds: here, keys reach the menu only while it's open.

### Bindings

| | |
|---|---|
| `bind:value={name}`, `bind:checked={sound}` | A form control and a field, kept equal both ways |
| `bind:Value={volume}` | A child's `[Bindable]` prop and a field, kept equal both ways |
| `bind:this={main}` | The element itself, to call `main.Focus()` or read its size |

### Blocks

`{#if}`, `{#switch}`, `{#each}`, `{#virtual}` and `{#key}` show content by a condition, a value or a list. They
have a page of their own: [Conditions and lists](05-Conditions-and-Lists). The counter uses `{#key count}` so its
number is built again on every change, and its pop animation plays on every click.

## Components inside components

The parent gives props as attributes, and content between the tags:

```html
<!-- Panel.dcue -->
<script lang="cs">
    [Prop] public string Title = "";
</script>

<section class="panel">
    <h2>{Title}</h2>
    <slot />
    <footer><slot name="footer" /></footer>
</section>
```

```html
<Panel Title="Settings" --panel-bg="#1b2236">
    <Slider Label="Music" bind:Value={music} />
    <button slot="footer" onclick={Close}>Done</button>
</Panel>
```

- `<slot />` is where the parent's content goes; `<slot name="footer" />` takes what is marked `slot="footer"`.
- `--panel-bg="#1b2236"` passes a CSS variable into the child, for its CSS to use.
- A prop given an expression follows it: when the parent's value changes, the child shows the new one.
- A callback prop (`Action`, `Action<T>`, `Func<...>`) lets a child tell its parent something without knowing it.

### Context

A value handed to every component below, without passing it through each one as a prop. A key names it:

```csharp
using DevCore.UiEngine.Components;

public partial class GameModel
{
    public static readonly ContextKey<GameModel> Key = new ContextKey<GameModel>("game");
    // [State] fields of the game: gold, health, quests...
}
```

The app sets it in its constructor, and any component inside reads it, however deep it is.

![SetContext at the top of the tree, GetContext anywhere below it](images/react-context.png)



```html
<!-- App.dcue -->
<script lang="cs">
    public readonly GameModel game = new GameModel();
    public App() { SetContext(GameModel.Key, game); }   // set before the components inside are made
</script>
```

```html
<!-- Components/GoldLabel.dcue -->
<script lang="cs">
    GameModel game => GetContext(GameModel.Key);
</script>

<span class="gold">{game.Gold}</span>
```

`GetContext` gives the value the nearest component above set for that key, and the default (`null`) when none did.
`HasContext(key)` asks first. Keys are compared as objects, so two keys with the same name are still two keys.

## Scoped styles

A component's `<style>` applies to its own elements only, so two components can both have a `.title` without
touching each other.

- `:global(...)` reaches outside the component.
- CSS variables pass through into child components.
- Rules can be nested: `.card { .title { ... } &:hover { ... } }`.
- A component's `@keyframes` are its own: two components can each have a `pop`.

What every component shares (fonts, colors, resets, a `spin` animation) goes into the app's `App.css`.

## Pages with component tags

An HTML page loaded while the game runs can use components by name: `<Shop></Shop>`,
`<Card Title="Sword"></Card>`. The attribute texts are turned into the props' types. A standard HTML element's name
always wins over a component's.

---

Previous: [Engine Settings](03-Engine-Settings) | [Contents](Home) | Next: [Conditions and lists](05-Conditions-and-Lists)
