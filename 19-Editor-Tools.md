# Editor tools

Edit a page, a stylesheet or a component and see the change at once, without waiting for Unity to compile and
without losing the component's state; then find out why an element looks the way it does.

## The Tools → DevCore menu

Everything the engine adds to the editor is in one menu:

![Tools → DevCore: every option and what it does](images/tools-devcore-menu.png)

| Item | What it does |
|---|---|
| **Live Preview**, **New Live Preview** | Shows a `.dcue` file in its own window, without Play mode ([below](#live-preview)). The second opens one more window, to compare pages or devices |
| **Inspector** | The element inspector ([below](#inspector)) |
| **Locales** | The locale editor: every text in every language side by side ([Locales](13-Locales)) |
| **Welcome** | The setup check and where to start ([below](#the-welcome-window)) |
| **Documentation** | Opens this wiki in your browser |
| **Create App** | Asks for a folder (by default `Assets/DevCoreUIEngine`) and writes `App.dcue`, `App.css` and a starter app there ([Getting started](01-Getting-Started)) |
| **Add App (2D) to Scene**, **Add 3D View to Scene** | Puts an app on the screen, or on a panel in the world, in the open scene ([Apps and views](02-Apps-and-Views)) |
| **Engine Settings** | Selects the settings every app and view shares ([Engine Settings](03-Engine-Settings)) |
| **Live Session (hot reload)** | Switches hot reload on and off without a preview window open ([Hot reload](#hot-reload)). Ticked while it's on |
| **Log Live Preview Input** | Writes to the Console what each click and key in a preview did |
| **Recompile All Components** | Writes the C# of every `.dcue` file again, also while a live session holds Unity's compile back |
| **Download Used Icons** | Downloads the Iconify icons your components use, and only those, into the project, so the game needs no connection ([Icons and SVG](14-Icons-and-SVG)) |

Some of these are where a right-click looks for them too: **Create → DevCore UI → App** in the Project window,
**DevCore UI → App (2D)** and **DevCore UI → 3D View** in the Hierarchy, and **Open in DevCore Live Preview** and
**Open in DevCore Locale Editor** on a file.

## The Welcome window

The Welcome window opens by itself after the engine is imported, and again from **Tools → DevCore → Welcome**.

![The Welcome window: the setup check on the left, where to start on the right](images/welcome-window.png)

On the left it checks the project: Unity's version, the Input System and the **Active Input Handling** setting,
Burst, the Unity modules the engine uses, the render pipeline, the components, and the VS Code extension. Each line
that needs something has a button that puts it right, and **Set up everything** does all of them at once. **Check
again** looks at the project again.

On the right are places to start: open the demo scene (or import the starter app and the demo when they aren't in
the project yet), create an app, open the Live Preview, or read the documentation. Tick **Don't show this again**
to stop it opening with the editor.

The window itself is an HTML and CSS page drawn by the engine.

## Live preview

**Tools → DevCore → Live Preview** (or right-click a `.dcue` file → **Open in DevCore Live Preview**) shows a page
or a component outside Play mode. Its left panel lists every `.dcue` file of the project by folder (pages are marked
*page*): click one to preview it, double-click to open it in your code editor. **Files** in the toolbar hides the
panel; drag its edge to resize it. From VS Code (with the DevCore UI extension), the preview button of a `.dcue` file
opens it here and brings Unity to the front. Several previews can be open side by side, for different devices. The
toolbar sets:

- the **device**: Full HD, HD, Laptop, 4K (scaled 2x), handheld and TV consoles, phone (portrait and landscape),
  tablet, or a custom size, with its pixel ratio (1x to 3x); a button swaps width and height;
- **Touch** (no hover, coarse pointer), **Dark** (`prefers-color-scheme: dark`), the **language** (`lang`, for
  fonts and line breaking) and the **direction** (`ltr` / `rtl`);
- the **zoom** (Fit, or 25% to 200%) and the **background** behind the page (white, dark or transparent);
- **Pick**: click an element to inspect it; its margin, border, padding and content are drawn over the preview, and
  over a grid its tracks and gaps, over a flex container its items;
- **Sound**: when it's on, the page's sounds are played in the preview, outside Play mode too: the sounds its CSS
  asks for (`button:hover { audio: url(hover) }`), its `<audio>` elements, and sounds its own code starts
  ([Audio](16-Audio)). When it's off, this preview is silent. A scene's own pages are always silent outside
  Play mode;
- **Live**: hot reload ([below](#hot-reload)). The ↻ button builds the preview again.

The preview takes mouse and keyboard: buttons, hovers, text fields and selects work as in the game; copy and paste
(also from the **Edit** menu) use the system clipboard. When a page doesn't react as expected, **Tools → DevCore →
Log Live Preview Input** writes to the Console what each click and key did: the element under the pointer, the
focused element, whether a select's list is open.

A component with required props (`[Prop(Required = true)]`) is shown only inside a parent that passes them. Previewed
alone, it says which props it needs and which components use it; preview one of those.

## Hot reload

While a Live Preview is open (**Live** on), saving a file in any editor (VS Code, Rider, Notepad) updates the
previews that show it, or a component it uses, and the views in Play mode, within a fifth of a second, also while
Unity is in the background. A file no preview shows is left alone. To work on a running game without a preview
window, switch on **Tools → DevCore → Live Session (hot reload)**.

| File | What happens |
|---|---|
| A stylesheet | Reloaded where it's used; nothing else is rebuilt |
| An app's `App.css` | Every preview and view of the app (and of its components) gets the new styles |
| A locale file (`Locales/tr.yml`) | Every text shown in that locale is updated ([Locales](13-Locales)) |
| A page `.dcue` | The page is built again |
| A component `.dcue` | Swapped in without waiting for Unity to compile, and it keeps its state: `[State]` values carry over by name. The one exception is a field whose starting value you changed (`gold = 120` to `gold = 122`): there the new value shows |

Unity's own compile waits while Live is on: the `.dcue.cs` files are written only when you press **Apply** (the
toolbar shows how many changes are waiting), close the last preview or leave Play mode. So a refresh another program
asks for (VS Code's Unity integration does on every save) has nothing to compile, and the state stays. The Console
says so the first time an import is held back, and **Tools → DevCore → Recompile All Components** writes every
`.dcue.cs` at once, also while Live is on. If scripts are compiled meanwhile (you changed C# code), the previews are
hot reloaded again afterwards. Errors show over the preview with their `file:line:col`; a click opens the file in
the code editor at that place.

## In Unity's Project window

- Selecting a `.dcue` file shows, in the Inspector, whether it's a component (and its class) or a page, with
  **Watch live** (the Live Preview) and **Edit** (the code editor).
- Selecting a generated `.dcue.cs` file shows a warning in place of its code: it's generated from its `.dcue` file
  and must not be edited. **Edit**, **Watch live** and **Show in Project** lead to the `.dcue` file. Other scripts
  show Unity's usual inspector.

## Inspector

**Tools → DevCore → Inspector** inspects the live previews and the UI views of the scene (in Play mode too). On the
left, the element tree; pick an element there or in a preview (**Pick** in either window). On the right, tabs:

| Tab | Shows |
|---|---|
| **Styles** | The rules that match, strongest first, with their `file:line` (a click opens it); overridden declarations crossed out; inline styles |
| **Computed** | Every computed value |
| **Box model** | Margin, border, padding and content sizes, position |
| **Component** | The component that built the element: its `[State]` values, **editable live** (numbers, text, booleans, enums), its `[Derived]` values and props, and its parents |
| **Listeners** | The event listeners on the element and on its ancestors (which an event at it would reach), their handlers, and whether they capture or run once |
| **Layers** | What the page is drawn in: the parts that are moved, faded or clipped, the draw calls and **why a batch breaks** (a camera, model, video or material draws in a call of its own), and the textures of letters and pictures in use |
| **Performance** | The view's last frame: elements restyled, boxes laid out, what was painted (in part or whole, and why a whole paint was needed), milliseconds per step, and for scene views quads uploaded, draw calls and bytes allocated, plus a graph of the recent frames. It also lists who runs the page's animations: how many the GPU runs, which elements the engine animates itself and why (a click selects the element), and how many wait in elements that aren't displayed |

## In Play mode

Hot reload also works on the views of a running game: change a color, a layout or a component's markup and the
game shows it in the next frame, with the components' state kept. The **UI Stats Overlay** component shows the
engine's numbers in the Game view ([Performance](17-Performance#measuring)).

---

Previous: [Recipes](18-Recipes) | [Contents](Home) | Next: [Platforms and builds](20-Platforms)
