# Apps and views

Your game's UI is an **app**: one root component, its style sheet and its components. A **view** is what shows
the app in Unity: **DevCore App** on the screen, **DevCore 3D View** in the world.

## An app

**Tools → DevCore → Create App** asks where the app should go (by default `Assets/DevCoreUIEngine/App`) and writes
its files there:

```
Assets/DevCoreUIEngine/App/
    App.dcue            the root component: what is on screen
    App.css             the app's style sheet, for the whole page
    Components/         the app's components (Hud.dcue, Inventory.dcue...)
Assets/DevCoreUIEngine/Locales/
    en.yml, ja.yml...   the texts of every app of the game
```

The same command is in **Assets → Create → DevCore UI → App**, so you can right-click a folder in the Project window.

| File | What it is |
|---|---|
| `App.dcue` | A component like any other (script, markup and `<style>`). It imports the app's components and places them. Its class is `GameUI.App` |
| `App.css` | The style sheet for the whole page: fonts, colors, resets, classes every component shares |
| `<style>` in a `.dcue` file | Scoped to its own component. What must be global goes into `App.css` |
| `Components/Hud.dcue` | The class `GameUI.Components.Hud`, imported with `import Hud from "./Components/Hud.dcue";` |

Every `.dcue` file is compiled to C# when you save it, and `App.css` is compiled into the app's class. A build
doesn't need either file.

```html
<!-- App.dcue -->
<script lang="cs">
    import Hud from "./Components/Hud.dcue";
    import Inventory from "./Components/Inventory.dcue";

    [State] public bool inventoryOpen;
</script>

<Hud />
<section class="screen" class:closed={!inventoryOpen}>
    <Inventory />
</section>
```

Put the whole screen UI into one app, with the HUD, the menus and the inventory as its components. One view is
drawn in one call, and an ordinary frame costs what changed, however big the app is.

## DevCore App: the UI on the screen

**Tools → DevCore → Add App (2D) to Scene** (or **GameObject → DevCore UI → App (2D)**) adds a GameObject with the
**DevCore App** component. You can also add it to any GameObject: **Add Component → DevCore → DevCore App**.

![The DevCore App component in the Inspector](images/devcore-app.png)

The header shows the app's file, whether its first frame is done (**Ready**), and its settings at a glance. Tick
**Descriptions** to show or hide the line of help under each setting.

| Group | Setting | |
|---|---|---|
| App | **App** | The `App.dcue` file the view shows: drag it in. Only its class is kept, so the file isn't part of a build. **Edit App**, **Edit App.css** and **Show in Project** open the app's files |
| Display | **Render Mode** | **Screen Overlay**: drawn on top of everything, after the camera's image. **Camera**: drawn by the camera, before its image effects |
| | **Camera** | Empty: the main camera, found again in each scene |
| | **Visible** | Off: the app keeps its state, but it isn't drawn and takes no input |
| | **Keep Between Scenes** | On: the app stays when another scene loads, with its page and state |
| Scaling | **Scale Mode** | **Constant Pixel Size**: the page keeps its size in pixels on every screen, times **Scale**. **Scale With Screen Size**: the page is laid out for a reference resolution and scaled with the screen (Match Width Or Height, Expand or Shrink), as Unity's Canvas Scaler does. **Constant Physical Size**: a CSS pixel is 1/96 inch on the screen |
| Performance | **Update Rate** | How many times a second the page is updated. 0: every frame |
| Content | **Engine Settings** | Opens the textures, prefabs, videos, materials and sounds every page can show by name (see [Engine Settings](03-Engine-Settings)) |

From game code:

```csharp
var app = DevCoreApp.Current;                               // the game's app
var root = (GameUI.App)app.Root;                            // its root component
root.inventoryOpen = true;
var hud = app.GetComponent<GameUI.Components.Hud>("hud");   // by its ref:id name
```

### One app for the whole game

A DevCore App stays when another scene is loaded. The UI is built once:

- Its page, the state of its components and its fonts and images are kept. The next scene starts with the UI
  already there.
- It's drawn by the new scene's camera. With **Camera** empty, that's the main camera, found again in each scene.
- Put the app's GameObject in your first scene. When that scene is loaded again later (back to the main menu), the
  copy in it removes itself and the app you already have goes on, with its state.
- Give the app a GameObject of its own: Unity keeps the whole GameObject.
- An app that belongs to one scene only: switch **Keep Between Scenes** off.

### Ready, showing, hidden

A UI's first frame is the costly one: its styles, layout and text are made for the first time and its glyphs are
drawn. After that, a frame costs only what changed. A game can wait for it:

```csharp
void Start()
{
    var app = DevCoreApp.Current;
    app.WhenReady(_ => loadingScreen.SetActive(false));      // now if it already is, else once
    app.ShowingChanged += (_, showing) => crosshair.SetActive(!showing);
}
```

A view that's hidden before it's ready still makes its first frame, without drawing it. So the whole UI can be
prepared behind the loading screen and appear with nothing left to do:

```csharp
app.Visible = false;                       // or switch Visible off in the Inspector
app.WhenReady(_ =>
{
    loadingScreen.SetActive(false);
    app.Visible = true;                    // on screen in this frame, no hitch
});
```

Hide a view with **Visible**, not by switching its GameObject off. Switching it off unloads the page, and showing it
again loads everything anew. To hide a *part* of the UI, use `{#if}` or a class (`display: none`).

| Member | |
|---|---|
| `IsReady`, `Ready`, `WhenReady(action)` | The first frame is done, and nothing the page loads is still on its way |
| `IsShowing`, `ShowingChanged` | The view is on screen this frame |
| `Visible` | `false` hides the view and keeps its page and state |
| `UpdateRate`, `RequestUpdate()` | How often the page is updated, and "update it in the next frame anyway" |

### A view that changes slowly

A scoreboard, name tags, a terminal's screen: a page like that doesn't have to be updated every frame. Give its
view an **Update Rate**:

```csharp
scoreboard.UpdateRate = 10;        // ten times a second
```

Between two updates the view costs nothing, and what it drew last stays on screen. Transitions and animations the
GPU runs by itself stay smooth. A view in use answers at once: a pointer on it, a key or a pad's button bring the
next update forward, so a button still lights up and clicks without a wait.

## DevCore 3D View: an app in the world

**Tools → DevCore → Add 3D View to Scene** (or **GameObject → DevCore UI → 3D View**) adds a panel that stands in the
scene: name tags, terminals, screens on a wall, menus in VR.

![The DevCore 3D View component in the Inspector](images/devcore-3d-view.png)

| Group | Setting | |
|---|---|---|
| App | **App**, **Class** | The app the panel shows. When that app doesn't exist yet, the header says **Missing** and **Create the app's files** writes them |
| Display | **Render Mode** | **World**: a panel standing in the 3D world. **Render Texture**: the page is drawn into a texture for any material (with its **Target Texture**, **Texture Size** and an **Input Collider** for the pointer) |
| | **Camera** | The camera pointer rays come from. Empty: the main camera |
| | **Visible** | As on DevCore App |
| Panel | **Panel Size** | The panel's size in meters |
| | **Pixels Per Meter** | The page's size in CSS pixels is the panel's size times this: 1.6 × 0.9 m at 1000 is a page of 1600 × 900 |
| | **Pivot** | The panel's anchor: 0.5, 0.5 is its center |
| | **Double Sided** | The panel can be seen from behind too |
| | **Resolution** | Texture pixels per CSS pixel: 2 draws twice as sharp |
| Performance | **Update Rate** | As on DevCore App |

**Every folder under `Assets/DevCoreUIEngine` is an app.** `Assets/DevCoreUIEngine/Terminal/App.dcue` is
`GameUI.Terminal.App`, with its own `App.css` and components. Drag its `App.dcue` onto the view's **App** field.

A 3D View belongs to its scene, like any other object in it, and goes with it.

## What every app shares

Apps never load anything twice:

| | |
|---|---|
| Files | A style sheet, a font or an icon used by three apps is read once |
| Fonts | One font face for every app; its glyphs are drawn once |
| Images and icons | Decoded once, one place in the atlas |
| Language | One current language and one set of texts for all apps |
| Atlases | The glyph atlas and the image atlas are shared by every view |

## Namespaces

| Folder | Namespace |
|---|---|
| `Assets/DevCoreUIEngine/App` | `GameUI` |
| `Assets/DevCoreUIEngine/App/Components` | `GameUI.Components` |
| `Assets/DevCoreUIEngine/Terminal` | `GameUI.Terminal` |
| A folder with a `devcore-ui.json` | What the file says: `{ "namespace": "MyGame.UI" }` |

---

Previous: [Getting started](01-Getting-Started) | [Contents](Home) | Next: [Engine Settings](03-Engine-Settings)
