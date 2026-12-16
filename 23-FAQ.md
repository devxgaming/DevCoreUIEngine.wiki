# Questions and answers

## General

**Is this a web browser inside Unity?**
No. It is a UI engine written in C# that understands HTML and CSS. There's no JavaScript, no browser process and
no native plugin, and it doesn't load pages from the internet. Your UI is compiled to C# and runs like the rest of
your game.

**Do I need to know web development?**
HTML and CSS as far as layout and styling go: flexbox, grid, selectors, transitions. The logic is C#. If you have
used Svelte, Vue or React, a `.dcue` file will look familiar; if you have not, [Getting started](01-Getting-Started)
takes you through a first app.

**Is it Svelte? Can I use my Svelte components?**
No. A `.dcue` file is written in a similar way (markup, a script and a style in one file, `{#if}` and `{#each}`
blocks, values that update what shows them), which is why Svelte is named in these pages. The script is C#, the
compiler and the engine are our own, and Svelte components do not run in it. DevCore UI Engine is not affiliated
with or endorsed by the Svelte project.

**How do I install it?**
From the Unity Asset Store: sign in to the Unity editor with the account that bought it, open
**Window → Package Management → My Assets**, select **DevCore UI Engine**, then **Download** and **Import**
([Getting started](01-Getting-Started)).

**What comes in the package?**
The engine and the VS Code extension for `.dcue` files, nothing else: no app or scene is imported into your
project. You make your first app from the Welcome window (**Create an app**) or from **Tools → DevCore → Create App**:
it goes into a folder you pick, is compiled and put in the open scene, with a starter page and its texts in seven
languages to build on. Make more apps the same way whenever you need one.

**Which Unity version?**
Unity 6000.3 (8f1 or later), with the Input System package. We also check the engine in Unity 6000.6.

**Which render pipelines?**
URP first: it's the pipeline we develop, test and measure in. HDRP and Built-in are supported too, and so is URP's 2D
Renderer for 2D games. Nothing has to be added to the pipeline: no renderer feature, no volume.

**What licence is it under?**
The Unity Asset Store EULA, like every asset bought there.

**Can I paste CSS from the web?**
Usually yes. A rule means what it means in Chrome. The short list of what isn't there is on the
[Styling](08-Styling) page.

**Can it replace uGUI or UI Toolkit in my game?**
For a game's own UI, yes: HUDs, menus, inventories, in-world screens. It runs beside them too, so a project can move
one screen at a time.

## Performance

**How fast is it really?**
A whole game screen (a HUD with a small map, chat, hotbar and damage numbers, and an open inventory: about 330 boxes
and texts) costs about 0.15 ms per frame in an IL2CPP player. While the HUD plays, that is about what uGUI costs and
less than UI Toolkit; a screen that stands still costs less than half of what it costs either of them.
[Benchmarks](22-Benchmarks) has the numbers and how they were measured.

**Does it allocate?**
Not per frame. Once a screen is up, a frame allocates zero bytes. Things that happen once (building a screen,
loading a font) allocate once.

**My counter makes the page lay out every frame. Why?**
Its digits aren't all of one width. Give it `font-variant-numeric: tabular-nums; font-kerning: none`, and a box of
a set width. Many fonts pull a 7 or a 1 towards its neighbours, so "47" is narrower than "48"
([Performance](17-Performance)).

**My draw calls went up.**
Each element with an `opacity` below 1, a `filter`, a `backdrop-filter`, a `mask` or a blend mode becomes a layer,
and a layer whose content changes adds draw calls. Use a color, a `scale` or a `text-shadow` for small things. A
camera picture, a prefab or a video in a page also splits it (the page before, the picture, the page after). The
Inspector's **Layers** tab shows every draw call and why a batch breaks.

**Should the HUD and the inventory be separate views?**
No. Put the whole screen UI into one app. One view is drawn in one call, and a frame costs what changed, however
much is in the view ([Apps and views](02-Apps-and-Views)).

**How do I move a thousand things every frame?**
By their `translate`: `style:translate="{x}px {y}px"` in a template, or `element.Style.Set(CssPropertyId.Translate,
x, y, CssUnit.Px)` from code. Never `left` and `top`: those are layout properties.

**The game runs on weak graphics cards. Is there anything to switch?**
**Engine Settings → Blending → Fast** draws the screen's UI in one pass instead of a few, at the cost of half-clear
UI over the 3D scene looking a little lighter. It's also `CoreEngine.Blending`, so it can be a graphics option in
your settings menu ([Engine Settings](03-Engine-Settings)).

## Building a UI

**Where does global CSS go?**
In the app's `App.css`, the only global style sheet. A `<style>` in a `.dcue` file is scoped to its component.

**How does game code change the UI?**
Best: it doesn't. It writes a model (plain C# classes with `[State]` fields) and components read it
([Reactivity](06-Reactivity)). For the rest, name things with `ref:id` and find them with
`app.GetComponent<T>("name")` ([Game code](07-Game-Code)).

**When can I call `GetComponent` on the app?**
When it is ready: `DevCoreApp.Current.WhenReady(app => ...)`. It runs at once if the app is ready already.

**How do I hide the UI for a cutscene?**
`app.Visible = false`. The page and its state are kept, and a hidden view costs nothing. Disabling the view
(`enabled = false`) unloads its page instead.

**How do I show a loading screen until the UI is ready?**
Hide the app, wait for it, show it:

```csharp
app.Visible = false;
app.WhenReady(_ => { loadingScreen.SetActive(false); app.Visible = true; });
```

A hidden view still makes its first frame, so nothing is left to do in the frame it appears.

**Does the UI survive a scene change?**
The screen app (`DevCoreApp`) does, by default: it is kept between scenes with its state. Switch
**Keep Between Scenes** off for an app that belongs to one scene. Views in the world belong to their scene.

**How do I show a texture, a prefab or a sound by name?**
Drag it into **Engine Settings → Content** and use its name in a page: `<unity-texture src="Portrait" />`,
`<unity-prefab src="Knight" />`. Content that belongs to one level goes on a **Scene Content** component in that
scene ([Engine Settings](03-Engine-Settings)).

**How do I put UI on an object in the world?**
Add a **DevCore 3D View**: World mode for a panel that stands in the scene, Render Texture mode for any material
([World UI and Unity content](15-World-UI-and-Unity-Content)).

**Can a page show a camera or a 3D model?**
Yes: `<unity-camera>`, `<unity-prefab>` (a live instance, its scripts running), `<unity-model>`, `<video>`, and
materials as backgrounds.

**The UI should get no input while the game is played. How?**
Set `CoreEngine.InputEnabled = menuOpen`. If your game locks or hides the cursor to play, switch on
`CoreEngine.RespectCursorState` and the engine follows the cursor instead ([Input](11-Input)).

**Only mouse and keyboard should work the UI. How?**
`CoreEngine.AllowedDevices = UiDevices.Mouse | UiDevices.Keyboard;` or the **Devices** setting in Engine Settings.
A kind you leave out is never read.

**How do I change the mouse cursor?**
In CSS, with the `cursor` property: `html { cursor: url(Cursors/arrow.png) 3 2, default; }`. If your game draws its
own cursor, set `MouseCursor.Enabled = false` and the engine leaves Unity's cursor alone ([Input](11-Input)).

**My panel's animation plays again every time I show the panel. Is that right?**
Yes, as in a browser. Animations inside an element that isn't displayed (`display: none` on it or around it) wait,
and they start from their beginning when the element is displayed again. Transitions are cancelled, and none starts
while the element appears ([Performance](17-Performance)).

**How do I let the player change the keys?**
With your game's own input system. The engine binds no key to a command, so keep Unity's Input System with an
Input Actions asset and its rebinding, and switch the UI's input off while a new key is chosen
(`CoreEngine.InputEnabled = false`) ([Input](11-Input)).

**How do I make a nine-slice frame (a sliced sprite)?**
With `border-image`: one picture of a frame is cut in nine parts and serves boxes of every size.
`border: 24px solid transparent; border-image: url("frame.png") 24 fill / 24px round;`
([Styling](08-Styling)).

**How do I make buttons click?**
In CSS: `button:hover { audio: url(hover) 0.5; }` and `button:active { audio: url(click); }`. The sound is played
when the rule starts to apply ([Audio](16-Audio)).

**How do I show the right button on a hint, keyboard or gamepad?**
Read `InputDevices.Current` in the template. It's reactive, so the hint switches by itself when the player picks up
another device ([Input](11-Input)).

## Text and languages

**Which languages?**
Pretty much all of them: Latin, Cyrillic, Greek, Arabic, Hebrew, the Indic scripts, Thai, Lao, Khmer,
Burmese, Chinese, Japanese, Korean, emoji. A character the page's fonts lack is drawn from a fallback font, one
character at a time.

**How do I translate my UI?**
Put texts into `Assets/DevCoreUIEngine/Locales/en.yml`, `tr.yml`... and show them with `{T("key")}`. Set
`Locale.Current = "tr"` and every text changes in that frame. Plural forms and right-to-left layout are built in.
**Tools → DevCore → Locales** opens every text in every language side by side ([Locales](13-Locales)).

**Which fonts are used?**
The fonts your CSS names (`@font-face` with font files in a Resources folder), then the font packs you list in
Engine Settings, then the system's fonts where a platform lets them be read. On WebGL and consoles, font packs are
the only fallback ([Text and languages](12-Text-and-Languages)).

## Editor and tools

**Is there a visual editor?**
No. You write markup and CSS in your code editor with the **Live Preview** window beside it: saving a file changes
the page at once and keeps its state ([Editor tools](19-Editor-Tools)).

**Do I get code completion in `.dcue` files?**
In VS Code, with the extension that comes with the package: completion, hover, go to definition and errors while
typing, for the C# in the script and in the template.

**Why should I not edit `.dcue.cs` files?**
They are generated. Each is written again whenever its `.dcue` file is saved.

## Builds

**What ends up in a build?**
Code. Every `.dcue` file, `App.css` and locale file is compiled to C#; a build contains none of them. Files loaded
by URL (fonts, images) come from `Resources` or `StreamingAssets` as usual.

**IL2CPP? WebGL? Mobile? Consoles?**
The engine is plain C#, with no native plugin, and works with Mono and IL2CPP. We have tested it in the editor, in
Windows players built with Mono and with IL2CPP, in WebGL in Microsoft Edge, and on Android (a Galaxy A21s and the
BlueStacks emulator). macOS, iOS, Linux and consoles aren't tested yet, for lack of the hardware
([Platforms](20-Platforms)).

---

Previous: [Benchmarks](22-Benchmarks) | [Contents](Home)
