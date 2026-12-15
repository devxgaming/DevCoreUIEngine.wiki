# Game code

How the game's C# reaches the UI: finding components and elements, changing them, and the fast ways to do it every
frame.

The first rule is that most game code shouldn't reach the UI at all. Write the game's state into a model of
`[State]` fields and let components read it ([Reactivity](06-Reactivity)). What follows is for the rest: opening
a window from a key, a one-off effect on an element, a page loaded at runtime.

## Finding things: `ref:id` and `GetComponent<T>`

Give an element or a component a name with `ref:id`, and find it with the methods every Unity developer knows.

![ref:id names the shop, its gold label and each item card](images/api-refid.png)

```html
<!-- Shop.dcue -->
<section class="shop" ref:id="shop">
    <span ref:id="gold-label">{gold} gold</span>
    {#each items as item (item.Id)}
        <ItemCard ref:id="item-{item.Id}" Item={item} />
    {/each}
</section>
```

```csharp
var app = DevCoreApp.Current;

var shop = app.GetComponent<Shop>("shop");            // the component: its [State], props and methods
shop.gold += 100;                                     // [State] public int gold: the page updates this frame

var label = app.GetElement("gold-label");             // an element: style, classes, attributes, events
label.ClassList.Add("flash");

var sword = shop.GetComponent<ItemCard>("item-1");    // inside the shop only
ItemCard[] cards = app.GetComponents<ItemCard>();     // every ItemCard
var hud = CoreEngine.GetComponent<Hud>("hud");        // in every view: screen app, world panels
```

![GetComponent<Shop>: its state, props and methods](images/api-getcomponent.png)

![GetElement: an element's classes, style and events](images/api-getelement.png)

![GetComponents<ItemCard> narrowed by a class: the sold-out cards](images/api-many.png)

| Method | Returns |
|---|---|
| `GetComponent<T>(id = null, className = null)` | The first `T` with that `ref:id` and class, or null |
| `GetComponents<T>(id = null, className = null)` | All of them, in document order, as an array |
| `GetComponents<T>(List<T> results, id, className)` | Fills a list you reuse: allocates nothing |
| `GetElement(id, className)`, `GetElements(id, className)` | The same for plain elements |

- `T` is a component type, `Component` (any component) or `Element`.
- **Where to search**: a `DevCoreApp`, `DevCore3DView` or `UIView` (its page), a `DocumentView`, any node
  (`element.GetComponent<T>(...)`: under it), a component (its own nodes), or `CoreEngine` (every view).
- A component is found by the `ref:id` on its tag, or as the nearest component around an element of that name: a
  component can name its own root element and needs no name where it is used.
- Names may contain expressions (`ref:id="item-{item.Id}"`) and follow them. Several things may share a name.
- Components inside an `{#if}` that is false, or destroyed, aren't found: the result is null.
- Fields set from outside must be public: `[State] public int gold;`.
- Lookups by name are fast. Still, look things up once and keep the result.

![Search inside a component, in one view, or in every view](images/api-scope.png)

**A view is a `MonoBehaviour` too.** `GetComponent<T>()` on a view finds in the page when `T` is a UI component type
(or `Element`) and is Unity's own `GetComponent` for every other type:

```csharp
app.GetComponent<Hud>();           // the page's HUD
app.GetComponent<AudioSource>();   // the GameObject's audio source, as always
```

## When is the UI there?

A view loads its page when it is enabled, and makes its first frame at the end of that frame. Use `WhenReady`:

```csharp
void Start()
{
    DevCoreApp.Current.WhenReady(app => _hud = app.GetComponent<Hud>("hud"));
}
```

![WhenReady: find the HUD, then hide the loading screen](images/api-ready.png)

It runs at once when the view is ready already, else once, when it becomes ready
([Apps and views](02-Apps-and-Views) has `Ready`, `IsShowing`, `Visible` and the rest).

## The document

Every page is a document with the web's API, in C#:

```csharp
var doc = view.Document;
var hp = doc.GetElementById("hp");
hp.TextContent = "100";
hp.ClassList.Toggle("low", health < 20);
hp.SetAttribute("data-team", "red");
doc.QuerySelectorAll(".enemy").ForEach(e => e.Remove());
hp.AddEventListener(EventType.Click, e => Debug.Log("clicked"));

var fresh = doc.CreateElement("div");
fresh.TextContent = "new";
doc.Body.AppendChild(fresh);
```

`QuerySelector`, `QuerySelectorAll`, `Matches` and `Closest` take any selector the engine supports. `QuerySelectorAll(selector, list)` fills a list you pass in and allocates nothing.

## Styles from code: typed setters

```csharp
element.Style.SetProperty("width", "40%");                         // parses CSS text, allocates
element.Style.Set(CssPropertyId.Translate, x, y, CssUnit.Px);      // typed: no parsing, no allocation
element.Style.Set(CssPropertyId.Width, 40, CssUnit.Percent);
element.Style.Set(CssPropertyId.Opacity, 0.5f);
element.Style.SetColor(CssPropertyId.BackgroundColor, new Rgba(1, 0, 0));
element.Style.Remove(CssPropertyId.Translate);
```

For anything that changes every frame, use the typed setters (`using DevCore.UiEngine.Css.Properties;` and
`DevCore.UiEngine.Css.Values;`). Setting a value again updates it in place.

| Setter | For |
|---|---|
| `Set(property, value, unit)` | A length, a percentage, an angle: `Left`, `Width`, `Rotate`... |
| `Set(property, x, y, unit)` | Two values: `Translate`, `Scale` (`CssUnit.Number`) |
| `Set(property, number)` | A plain number: `Opacity`, `ZIndex` |
| `SetColor(property, rgba)` | A color |

`translate`, `rotate`, `scale` and `opacity` set this way skip layout completely, which makes them the cheapest way
to move or fade something. A drag handler that moves a window does exactly this:

```csharp
void Drag(PointerEvent e)
{
    frame.Style.Set(CssPropertyId.Translate, e.ClientX - grabX, e.ClientY - grabY, CssUnit.Px);
}
```

In a component you get the same from the template: `style:translate="{x}px {y}px"`,
`style:scale="{fill} 1"`, `style:opacity={alpha}` ([Components](04-Components#styles-from-values)).

## Text from code

```csharp
var text = (Text)element.FirstChild;
text.Data = "Score: 12";                 // a string
text.SetData(chars);                     // a ReadOnlySpan<char>: no string is made
```

In a component, `{score}` already writes numbers without making a string.

## Geometry and hit testing

```csharp
using DevCore.UiEngine.View;

ClientRect rect = element.GetBoundingClientRect();      // X, Y, Width, Height in CSS pixels
Element under = doc.ElementFromPoint(x, y);             // as in a browser
var slot = under?.Closest(".slot");
```

- Reading geometry brings layout up to date first, as in a browser: don't read and write in turns inside a loop.
- `ElementFromPoint` returns `<html>` over empty space and null outside the view; `ElementsFromPoint` lists every
  element at the point, topmost first (an overload fills your list).
- `view.View.HitTest(x, y)` is the cheap per-frame form: the last frame as it is on screen, null over empty space.
- `view.View.HitTestContent(x, y)` is the same, but null where only the page's bare root is (an `<html>` and
  `<body>` without a background): "does this page show anything here?". It is what the engine asks when several
  views lie under one pointer, so a HUD over the whole screen lets the mouse through to a screen in the world
  wherever it shows nothing (see the Input page).

**Screen and world**: `view.ScreenToView(screenPosition, out position)`, `view.RayToView(ray, ...)` for world
panels, and `view.ViewToScreen(position, out screen)`.

**Drag and drop** is built with pointer events: `SetPointerCapture` on `pointerdown`, a `pointer-events: none`
class on what is dragged, and `ElementFromPoint(...)?.Closest(...)` on `pointermove` to find where it would land.
The HTML drag-and-drop API (`draggable`, `dragstart`, `drop`) isn't part of the engine.

**Did the UI take the mouse?** `CoreEngine.Input.TryGetMouseView(out view, out position)` says which view is under
the mouse, so the game can ignore a click the UI handled. `CoreEngine.Input.HasTextFocus` says that a text box has
the keyboard, so letters are text and not commands.

## Events

```csharp
element.AddEventListener(EventType.PointerDown, e =>
{
    var pointer = (PointerEvent)e;
    Debug.Log(pointer.ClientX + ", " + pointer.ClientY);
    e.PreventDefault();
});
```

Events bubble and can be cancelled as in the DOM. Event objects are pooled: use them during the handler, don't keep
them. An exception thrown by a handler is logged to the Console; the other handlers and the frame go on.

## Pages

A `UIView` shows an HTML **page** loaded at runtime instead of an app: for pages written by
players, or made in code.

```csharp
var view = gameObject.AddComponent<UIView>();
view.LoadHtml("<p style='color: white'>Score: <b id=score>0</b></p>");
var score = view.Document.GetElementById("score");

view.LoadUrl("streaming://ui/news.html");        // also resources://, file:, data:
new GameUI.Components.Counter().Mount(view.Document.Body);   // a compiled component, into the page
```

| URL | Where from |
|---|---|
| `resources://ui/main.dcue` | A `Resources` folder (name binary files `*.bytes`: `logo.png.bytes`) |
| `streaming://ui/main.dcue` | `StreamingAssets` |
| `file:///C:/...` | A file (desktop) |
| `data:image/png;base64,...` | Inline data |

A page is a whole document: `<!DOCTYPE html>`, `<head>` with `<style>` and `<link rel=stylesheet>`, `<body>`. Style
sheets cascade as in a browser, and relative URLs resolve against the page's URL. A page can use compiled components
as tags: `<Shop></Shop>`, `<Card Title="Sword"></Card>` (attribute strings are converted to the props' types).

## The engine as a whole: `CoreEngine`

| Member | |
|---|---|
| `CoreEngine.ActiveViews` | The views that are enabled |
| `CoreEngine.GetComponent<T>()`, `GetComponents<T>()`, `GetElement()`, `GetElements()` | Find in every view |
| `CoreEngine.Stats` | The last frame's numbers: milliseconds, draw calls and more |
| `CoreEngine.Input` | Input for every view: `TryGetMouseView`, `HasTextFocus`, `KeyPressed`, and pointers, keys and rays sent from code (see the Input page) |
| `CoreEngine.Resources`, `CoreEngine.Loader` | The fonts, images and files every view shares; each URL is read once |
| `CoreEngine.InvalidateResources(url)` | Forgets what was loaded from a URL (null: everything) |

The engine updates every view once per frame, after `LateUpdate`. Nothing has to be called from your code.

## Or let the game own the state

Much of what a game shows doesn't need a lookup at all. Keep it in a model with `[State]` fields and hand the model
to the UI as a prop or through context: the game changes the model, and every screen that shows it follows
([Reactivity](06-Reactivity)).

![A model passed as a prop: the HUD and the shop follow player.Gold](images/api-model.png)

---

Previous: [Reactivity](06-Reactivity) | [Contents](Home) | Next: [Styling](08-Styling)
