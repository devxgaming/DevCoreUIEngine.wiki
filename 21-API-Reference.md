# API reference

The classes and members a game uses, by namespace. Every public member has a `/// <summary>` in the package, shown
by your editor on hover; this page is the map.

- [Views and apps](#views-and-apps): `DevCoreApp`, `DevCore3DView`, `AppView`, `UIView`, `CoreEngine`
- [Engine Settings](#engine-settings): `EngineSettings`, `SceneContent`, `CoreEngine.Blending`, `CoreEngine.KeepScreenPicture`
- [Components](#components): `Component`, the attributes, `ContextKey<T>`
- [Reactivity](#reactivity): `Signal<T>`, `Derived<T>`, `Effect`, `StateList<T>`, `Reactive`
- [The document](#the-document): `Document`, `Element`, `Text`, events, typed styles, geometry
- [Input](#input): the input options, `PointerEvent`, `KeyboardEvent`, pads, pointer capture, input from code
- [Locales](#locales): `Locale`, `LocaleKey`
- [Unity content](#unity-content): `UnityElements`
- [Audio](#audio): `Audio`, the `<audio>` element, the `audio` property

## Views and apps

Namespace `DevCore.UiEngine.Unity.Hosting`. [Apps and views](02-Apps-and-Views) shows how they're used.

### `DevCoreApp` : `AppView`

The game's UI on the screen. One per game.

| Member | |
|---|---|
| `static DevCoreApp Current` | The first enabled app, or null |
| `bool KeepBetweenScenes` | The app stays when another scene is loaded, with its page and state. On by default; set it before the app's GameObject is active, or in the Inspector |
| `bool IsKept` | This app is the one kept between scenes |

### `DevCore3DView` : `AppView`

An app on a panel in the world (**World** mode) or in a render texture (**Render Texture** mode). It belongs to its
scene.

### `AppView` : `UIView`

| Member | |
|---|---|
| `string App` | The class of the app's root component (`"GameUI.App"`). Setting it shows that app |
| `Component Root` | The mounted root component; null until the app is loaded |
| `event Action<AppView> AppLoaded` | The root is mounted: its elements exist. The first frame isn't made yet (`Ready` says when) |
| `void LoadApp()` | Makes the page and mounts the app again |
| `const string DefaultApp`, `ResourcesUrl` | `"GameUI.App"`; what an app's relative URLs resolve against (`Resources/DevCoreUIEngine`) |

### `UIView` : `MonoBehaviour`

A view: it shows a page (or, as an `AppView`, an app). Everything here works on `DevCoreApp` and `DevCore3DView` too.

| Member | |
|---|---|
| **Content** | |
| `void LoadHtml(string html, string baseUrl = null)` | Shows an HTML page |
| `void LoadUrl(string url)` | Loads and shows a page from the game's own files (`resources://`, `streaming://`, `file:`, `data:`) |
| `T Mount<T>(T component, Node target = null)` | Shows a compiled component, in the body or in `target` |
| `Document Document`, `DocumentView View` | The page; null until one is loaded |
| `event Action<UIView> Loaded` | A page was loaded |
| **Ready, showing, hidden** | |
| `bool IsReady`, `event Action<UIView> Ready` | The first frame is done and nothing is still being loaded |
| `void WhenReady(Action<UIView> action)` | Runs now if ready, else once when ready |
| `bool IsShowing`, `event Action<UIView, bool> ShowingChanged` | Updated this frame and drawn by its camera, panel or texture |
| `bool Visible` | False hides the view and keeps its page and state: no update, no draw, no input |
| `float UpdateRate`, `void RequestUpdate()` | How many times a second the page is updated (0: every frame); update it in the next frame whatever the rate |
| **Finding** | |
| `T GetComponent<T>(string id, string className = null)` | The first UI component (or `Element`) with that `ref:id` and class |
| `T GetComponent<T>()`, `T[] GetComponents<T>()` | In the page for UI component types and `Element`; Unity's own for other types |
| `T[] GetComponents<T>(string id, string className = null)`, `void GetComponents<T>(List<T> results, ...)` | All matches; the list form allocates nothing |
| `Element GetElement(string id = null, string className = null)`, `Element[] GetElements(...)` | Elements |
| **Where it draws** | |
| `UIRenderMode RenderMode` | `ScreenOverlay`, `Camera`, `World`, `RenderTexture` |
| `Camera TargetCamera` | The camera that draws it (screen modes) or that pointer rays come from; null: the main camera |
| `UIScaleMode ScaleMode`, `float Scale` | `ConstantPixelSize`, `ScaleWithScreenSize`, `ConstantPhysicalSize` |
| `Vector2 ReferenceResolution`, `UIScreenMatchMode ScreenMatchMode`, `float Match` | For `ScaleWithScreenSize`: `MatchWidthOrHeight`, `Expand`, `Shrink` |
| `Vector2 PanelSize`, `float PixelsPerMeter`, `Vector2 Pivot`, `bool DoubleSided` | World mode |
| `RenderTexture TargetTexture`, `Vector2Int TextureSize`, `Collider InputCollider` | Render Texture mode |
| `float Resolution` | Texture pixels per CSS pixel (world and texture modes) |
| `RenderTexture Texture`, `int TextureDraws`, `Renderer PanelRenderer` | What the view draws into; how often it drew; the world panel's renderer |
| `static Shader PanelShader` | The world panels' unlit shader, for your own mesh showing a view's texture |
| `bool KeepsScreenPicture` | This screen view is kept as a picture and only what changed is drawn again ([Engine Settings](03-Engine-Settings)) |
| **Coordinates** | |
| `bool ScreenToView(Vector2 screen, out Vector2 position)` | A screen position in the page (CSS pixels) |
| `bool RayToView(Ray ray, out Vector2 position, out float distance, out bool inside)` | A ray into a world panel |
| `bool ViewToScreen(Vector2 position, out Vector2 screen)` | A page position on the screen |
| **Other** | |
| `UiFrameStats FrameStats` | What this view did in the last frame |
| `string DescribeDrawCalls()` | What makes the page more than one draw call, element by element |
| `void ReleaseUnused()` | Gives back at once the memory this view kept for elements that are gone ([Performance](17-Performance)) |
| `Audio AudioOf(Element element)` | The sound of an `<audio>` element of this view's page |

### `CoreEngine` (static)

| Member | |
|---|---|
| `IReadOnlyList<UIView> ActiveViews` | The enabled views |
| `T GetComponent<T>(id, className)`, `T[] GetComponents<T>(...)`, `GetElement`, `GetElements` | Find in every view |
| `UiFrameStats Stats` | The last frame, over all views |
| `ViewInputRouter Input` | Input for every view ([Input](#input)) |
| `UiDevices AllowedDevices`, `bool InputEnabled`, `bool RespectCursorState` | The input options: see [Input options](#input-options) |
| `bool InputActive`, `event Action InputResumed` | Whether input was read in the last frame; input is read again after it was off |
| `EngineSettings Settings` | The settings asset in use. Setting it applies another one |
| `UiBlending Blending`, `bool KeepScreenPicture` | How the screen's UI blends with the game's image, and whether it's kept as a picture ([Engine Settings](#engine-settings)) |
| `ViewResources Resources`, `ResourceCache Loader` | What every view shares: fonts, images, files (each URL read once). `Resources.FontBytes`, `ImageFileBytes` and `LoadedFileBytes` say what they hold in main memory |
| `void ReleaseMemory(bool atlases = true)` | Gives back the memory of closed screens in every view: what was kept for elements that are gone, the fonts and picture files nothing shows, and with `atlases` the room letters and pictures took. Call it when a large screen closes, not every frame |
| `void InvalidateResources(Url url = null)` | Forgets what was loaded from a URL (null: all) |
| `void UpdateViews()`, `void ProcessInput()` | Called by the engine once per frame. Useful in tests |

### `UiFrameStats` (struct)

The numbers of one frame: `Views`, `DrawCalls`, `TotalMs`, `StyleAndLayoutMs`, `PaintMs`, `MeshMs`,
`AllocatedBytes`, `ElementsStyled`, `BoxesLaidOut`, `GlyphsRasterized`, `PixelsDrawn`, `AnimatedByRenderer`,
`AnimatedByClock`, `AnimationsWaiting`, `SvgsRedrawn`, the memory (`TextureBytes`, `BufferBytes`, `LayerBytes`,
`GpuBytes`, `AtlasPageBytes`) and a few more that your editor lists.

## Engine Settings

Namespace `DevCore.UiEngine.Unity.Hosting`. [Engine Settings](03-Engine-Settings) shows the asset.

### `EngineSettings` (asset)

**Tools → DevCore → Engine Settings** selects it. Its values are applied when the game starts, and again when you
change them in the Inspector while the game runs.

| Field | In code while the game runs |
|---|---|
| `AllowedDevices`, `InputEnabled`, `RespectCursorState` | `CoreEngine.AllowedDevices`, `InputEnabled`, `RespectCursorState` |
| `GamepadNavigation`, `TabNavigation` | `CoreEngine.Input.GamepadNavigation`, `TabNavigation` |
| `ImageAtlasPage` | `Size2048` or `Size4096`. Read when the game starts |
| `Blending`, `KeepScreenPicture` | `CoreEngine.Blending`, `CoreEngine.KeepScreenPicture` |
| `AudioMixer2D`, `AudioMixer3D`, `AudioVoices`, `AudioVolume` | `Audio.Mixer2D`, `Mixer3D`, `MaxVoices`, `MasterVolume` |
| `Content` | Textures, videos, prefabs, materials and sounds that pages show by name (`Textures`, `Videos`, `Prefabs`, `Materials`, `Sounds`) |
| `UseSystemFonts`, `FontPacks` | Read when the game starts |
| `LocalesFolder`, `StartLocale`, `FallbackLocale` | `Locale.Current`, `Locale.Fallback` |
| `void Apply()` | Gives the values to the engine: call it after changing the asset from code |
| `static EngineSettings Find()` | The project's settings asset |

### Rendering options

| Member of `CoreEngine` | |
|---|---|
| `UiBlending Blending` | `Browser` (the default): the screen's UI blends with the game's image exactly as a browser does. `Fast`: one pass; half-clear UI over the 3D scene looks a little lighter. A graphics option for weak cards. `UiBlending` is in `DevCore.UiEngine.Unity.Rendering` |
| `bool KeepScreenPicture` | On (the default): the screen's UI is kept as a picture and only what changed is drawn again. Takes a texture the size of the screen (8 MB at 1920 x 1080) |

### `SceneContent` (component)

**Add Component → DevCore → Scene Content**: content one level shows by name, registered while its scene is loaded.

| Member | |
|---|---|
| `UiContentList Content` | The textures, videos, prefabs, materials and sounds listed |
| `List<UiCamera> Cameras` | Cameras pages show by name: `<unity-camera camera="Name">` |
| `void Refresh()` | Registers the lists again after you changed them from code |

## Components

Namespace `DevCore.UiEngine.Components`. A `.dcue` file compiles to a `sealed partial class` deriving from
`Component`. [Components](04-Components) shows how they're written.

### Attributes (in a component's script)

| Attribute | |
|---|---|
| `[State]` | A reactive field |
| `[Derived]` | A cached computed property |
| `[Prop]`, `[Prop(Required = true)]` | An input from the parent |
| `[Prop, Bindable]` | A prop the child may change (`bind:Name={x}`) |
| `[Effect]`, `[Effect(EffectKind.Pre)]` | Code that runs when what it read changes (after or before the page updates) |
| `[Tick]` | A property read every frame |

`[State]`, `[Derived]`, `[Effect]` and `[Tick]` are in `DevCore.UiEngine.Reactivity`; `[Prop]` and `[Bindable]` in
`DevCore.UiEngine.Components`.

### `Component`

| Member | |
|---|---|
| `protected virtual void OnMount()`, `OnDestroy()` | Lifecycle |
| `protected void SetContext<T>(ContextKey<T> key, T value)`, `T GetContext<T>(key)`, `bool HasContext<T>(key)` | Context for descendants |
| `protected static string T(string key)`, `T(LocaleKey key)`, `T(key, count)`, `T(key, args)`, `Plural(key, count)` | Locale texts |
| `GetComponent<T>`, `GetComponents<T>`, `GetElement`, `GetElements` | Find among the component's own nodes |
| `string RefId`, `Element RootElement` | The component's `ref:id`; its first element |
| `Component Parent`, `IReadOnlyList<Component> Children`, `Document Document` | Where it is |
| `bool IsMounted`, `bool IsDestroyed` | |
| `void Mount(Node target)`, `void Destroy()`, `void ReplaceWith(Component replacement)` | From code |
| `static Component OwnerOf(Node node)`, `static IReadOnlyList<Component> RootsOf(Document document)` | The component a node belongs to; a page's root components |

`ContextKey<T>`: `new ContextKey<GameModel>("game")`.

`ComponentRegistry.TryCreate(string name, out Component component)` creates a compiled component by its tag or its
full class name.

## Reactivity

Namespace `DevCore.UiEngine.Reactivity`. [Reactivity](06-Reactivity) shows how it's used.

| Type | Members |
|---|---|
| `Signal<T>` | `T Value` (tracked read, or set), `T Peek()`, `void Set(T)`, `void Notify()` |
| `Derived<T>` | `new Derived<T>(Func<T>)`, `T Value`, `T Peek()`, `Dispose()` |
| `Effect` | `new Effect(Action, EffectKind kind = Post)`, `Dispose()`, `int RunCount` |
| `Tick<T>` | `new Tick<T>(Func<T>)`, `T Value`, `Dispose()` |
| `StateList<T>` | `Count`, indexer, `Add`, `AddRange`, `Insert`, `Remove`, `RemoveAt`, `Move(from, to)`, `Clear`, `Sort`, `IndexOf`, `Contains`, `NotifyChanged()` |
| `StateDictionary<TKey, TValue>` | `Count`, indexer, `TryGetValue`, `ContainsKey`, `Add`, `Remove`, `Clear`, `Keys`, `Values` |
| `Reactive` (static) | `Update()` (ticks, then the queued updates: once a frame), `Flush()`, `Untracked()`, `Untrack<T>(Func<T>)`, `event EffectException` |
| `EffectKind` | `Pre`, `Render`, `Post` |

`[State]` on a field of any `partial` class or struct gives you a generated reactive property, named after the
field with a capital letter.

## The document

Namespaces `DevCore.UiEngine.Dom`, `DevCore.UiEngine.Dom.Events`, `DevCore.UiEngine.View`.
[Game code](07-Game-Code) shows how they're used.

| Type | Members |
|---|---|
| `Document` | `GetElementById`, `QuerySelector`, `QuerySelectorAll`, `CreateElement`, `CreateTextNode`, `Body`, `Head`, `DocumentElement`; `ElementFromPoint(x, y)`, `ElementsFromPoint` (with `using DevCore.UiEngine.View`) |
| `Element` | `Id`, `ClassName`, `ClassList` (`Add`, `Remove`, `Toggle`, `Contains`), `GetAttribute`, `SetAttribute`, `RemoveAttribute`, `HasAttribute`, `ToggleAttribute`, `TextContent`, `Style`, `QuerySelector`, `QuerySelectorAll`, `Matches`, `Closest`, `AppendChild`, `InsertBefore`, `Remove`, `ParentElement`, `Children`, `FirstChild`, `AddEventListener`, `RemoveEventListener`, `Value`, `Checked`, `Disabled` |
| `Text` | `Data`, `SetData(ReadOnlySpan<char>)` |
| `Element.Style` (`InlineStyle`) | `SetProperty(name, value)`, `GetPropertyValue(name)`, `RemoveProperty(name)`; typed: `Set(CssPropertyId, float, CssUnit)`, `Set(CssPropertyId, float x, float y, CssUnit)`, `Set(CssPropertyId, float)`, `SetColor(CssPropertyId, Rgba)`, `Remove(CssPropertyId)` |
| Geometry (`using DevCore.UiEngine.View`) | `element.GetBoundingClientRect()` (`ClientRect`: `X`, `Y`, `Width`, `Height`), `GetScrollTop` / `SetScrollTop`, `GetScrollLeft` / `SetScrollLeft`, `ScrollIntoView` |
| `EventType` | `Click`, `DoubleClick`, `AuxClick`, `ContextMenu`, `PointerDown`, `PointerUp`, `PointerMove`, `PointerEnter`, `PointerLeave`, `PointerOver`, `PointerOut`, `PointerCancel`, `Wheel`, `Scroll`, `ScrollEnd`, `KeyDown`, `KeyUp`, `Input`, `Change`, `Submit`, `Focus`, `Blur`, `FocusIn`, `FocusOut`, `Cancel`, `Gamepad`, `Joystick`, `DeviceChange`, `Play`, `Pause`, `Ended`, the transition and animation events... |
| `Event` | `Type`, `Target`, `CurrentTarget`, `PreventDefault()`, `StopPropagation()`, `StopImmediatePropagation()` |

`CssPropertyId` and `CssUnit` are in `DevCore.UiEngine.Css.Properties` and `DevCore.UiEngine.Css.Values`.

## Input

Namespace `DevCore.UiEngine.Input`, except `CoreEngine`, `ViewInputRouter`, `KeyPress`, `UiDevices` and
`MouseCursor`, which are in `DevCore.UiEngine.Unity.Hosting`. [Input](11-Input) shows how it's used.

### Input options

The engine switches none of these by itself. Each is a value the game sets, from code or in the
[Engine Settings](03-Engine-Settings) asset.

| Option | Default | What it does |
|---|---|---|
| `CoreEngine.AllowedDevices` | all | Flags: `Mouse`, `Keyboard`, `Touch`, `Pen`, `Gamepad`, `Joystick`. A kind left out is never read |
| `CoreEngine.InputEnabled` | true | False: no device is read and nothing is sent, to pages or to game code |
| `CoreEngine.RespectCursorState` | false | True: no input while the game has locked or hidden the cursor |
| `CoreEngine.Input.GamepadNavigation` | true | A gamepad or a joystick moves the focus, clicks and cancels. False: they only reach `ongamepad` / `onjoystick` and the game |
| `CoreEngine.Input.TabNavigation` | false | True: Tab and Shift+Tab move the focus through the UI. False: Tab is the game's key, heard through `KeyPressed` |

### Types

| Type | Members |
|---|---|
| `PointerEvent` | `PointerId`, `PointerType`, `IsPrimary`, `ClientX`, `ClientY`, `Button` (0 main, 1 middle, 2 secondary), `Buttons`, `Detail`, `ShiftKey`, `CtrlKey`, `AltKey`, `MetaKey`, `RelatedTarget` |
| `KeyboardEvent` | `Key`, `Code`, `Repeat`, `ShiftKey`, `CtrlKey`, `AltKey`, `MetaKey` |
| `WheelEvent`, `FocusEvent`, `InputEvent` | As in the DOM |
| Extensions on `Element` | `Focus()`, `Blur()`, `SetPointerCapture(pointerId)`, `ReleasePointerCapture(pointerId)`, `HasPointerCapture(pointerId)` |
| `ViewInputRouter` (`CoreEngine.Input`) | `TryGetMouseView(out view, out position)`, `HasTextFocus`, `TryGetTextFocus`, `KeyboardView` (the view that has the keyboard; set it to hand the keyboard over); from code: `PointerMove`, `PointerDown`, `PointerUp`, `Wheel`, `RayMove`, `RayDown`, `RayUp`, `RayWheel`, `KeyDown`, `KeyUp`, `TextInput`, `Gamepad`, `Joystick`, `Navigate`, `Confirm`, `Cancel`, `ScrollBy` |
| `KeyPressed`, `KeyReleased` (events of `CoreEngine.Input`) | A `KeyPress` (`Key`, `Code`, `Repeat`, `Shift`, `Control`, `Alt`, `Meta`) for every key that goes down or comes up, after the page that has the keyboard got it |
| `GamepadChanged`, `JoystickChanged`, `Device`, `DeviceChanged` (on `CoreEngine.Input`) | The pads' state for game code; the kind of device the player used last, and an event when it changes |
| `GamepadEvent` (`ongamepad`) | `Button` (`PadButton`), `Pressed`, `Released`, `Repeat`, `IsDown(button)`, `LeftStickX`, `LeftStickY`, `RightStickX`, `RightStickY`, `LeftTrigger`, `RightTrigger`, `PressedUp`, `PressedDown`, `PressedLeft`, `PressedRight`, `InFocus`, `Pad`, `ControlName`, `State` (`GamepadInput`) |
| `JoystickEvent` (`onjoystick`) | `Button` (`JoystickButton`), `X`, `Y`, `Pressed`, `Released`, `Repeat`, `IsDown`, the four `Pressed...` directions, `InFocus`, `Joystick`, `ControlName`, `State` |
| `InputDevices` (static) | `Current`, a reactive `InputDeviceKind`: `KeyboardMouse`, `Gamepad`, `Joystick` or `Touch`; `PadStyle`, the style of the pad that was pressed last |
| `DeviceChangeEvent` (`ondevicechange`) | `Device`, `Previous` |
| `UiDevices` (flags) | `None`, `Mouse`, `Keyboard`, `Touch`, `Pen`, `Gamepad`, `Joystick`, `All` |
| `MouseCursor` (static) | `Enabled`: set it to false when the game draws its own cursor |
| `KeyLabels` (static) | `Key(code)`, `Pad(button, style)`, `Joystick(button)`, `PlayStationWordsOnly`, `Codes` (every key name it knows) |
| `PadStyle` | `Xbox`, `PlayStation`, `Switch` |
| `DocumentInput` (`view.View.Input`) | The same for one page: `PointerDown(PointerInput.Mouse(x, y))`, `KeyDown("Enter")`, `TextInput('é')`, `Navigate(NavigationDirection.Down)`, `Confirm()`, `Cancel()`, `Focus(element)`, `Blur()`, `FocusedElement`, `ArrowKeysNavigate` |

## Locales

Namespace `DevCore.UiEngine.Localization`. [Locales](13-Locales) shows how they're used.

| Member of `Locale` (static) | |
|---|---|
| `string Current` | The current locale's code. Setting it changes every text this frame. Reactive |
| `string Fallback` | The locale whose texts are shown for keys the current one lacks |
| `bool IsRightToLeft`, `IReadOnlyList<LocaleInfo> Available`, `bool Has(code)` | `LocaleInfo`: `Code`, `Name`, `IsRightToLeft` |
| `string T(string key)`, `T(LocaleKey key)` | A text. With a `LocaleKey` it is an array read |
| `string T(string key, int count)`, `T(key, double number)` | A text with plural forms, for the number |
| `string T(string key, params object[] args)` | A text with `{0}`, `{1}`... filled in |
| `bool HasText(string key)` | The key has a text |
| `LocaleKey Key(string key)` | A key made once, for `T(key)` |
| `string Plural(string key, long count)`, `PluralCategory PluralOf(long count)` | The plural form's text, unformatted |
| `CultureInfo Culture`, `string Format(IFormattable value, string format)` | Numbers and dates for the current locale |
| `event Action Changed` | The locale, or a text, changed |
| `Add`, `Replace`, `SetText`, `Remove`, `Table` | Locales made or changed at runtime |

## Unity content

Namespace `DevCore.UiEngine.Unity.Elements`. [World UI and Unity content](15-World-UI-and-Unity-Content) shows how
it's used. Content listed in [Engine Settings](03-Engine-Settings) or on a Scene Content component is registered
for you; these calls are for content registered from code while it's needed.

| Member of `UnityElements` (static) | |
|---|---|
| `RegisterCamera(string name, Camera camera)` | A camera a page shows by name: `<unity-camera camera="name">` (or the GameObject's name) |
| `RegisterPrefab(string name, GameObject prefab)`, `RegisterModel(...)` | For `<unity-prefab src="name">` and `<unity-model src="name">` |
| `RegisterTexture(string name, Texture texture)` | For `<unity-texture src="name">`, `<img src="unity-texture:name">` and `url(unity-texture:name)`. Null takes the name away |
| `RegisterVideo(string name, VideoClip clip)` | For `<video src="name">` |
| `RegisterMaterial(string url, Material material)` | For `-unity-material: url(...)` |
| `GameObject PrefabInstance(Element element)`, `view.PrefabInstance(element)` | The live instance a `<unity-prefab>` element shows |
| `int PreviewLayer` | The layer previews are rendered on (31) |

## Audio

Namespace `DevCore.UiEngine.Unity.Hosting`. [Audio](16-Audio) shows how it's used.

| | Members |
|---|---|
| `Audio`, for every sound (static) | `Register(name, clip)`, `Unregister(name)`, `Find(name)`, `IsRegistered(name)`, `PlayOneShot` (a name or a clip, with or without a position), `Of(element)`, `MasterVolume`, `Volume2D`, `Volume3D`, `AllMuted`, `Mixer2D`, `Mixer3D`, `MaxVoices`, `Prewarm(count)`, `ActiveVoices`, `PooledVoices`, `StopAll()`, `CanPlay` |
| `Audio`, a sound you keep | `new Audio(name, spatial)` (or a clip), `Src`, `Clip`, `Play()`, `Pause()`, `Stop()`, `Seek(seconds)`, `CurrentTime`, `Duration`, `PlayOneShot(volumeScale)`, `IsPlaying`, `Paused`, the event `Ended`, `Volume`, `Muted`, `Pitch`, `Loop`, `Pan`, `Priority`, `Spatial`, `Position`, `MinDistance`, `MaxDistance`, `Rolloff`, `Output`, `Source`, `Element` |
| The `<audio>` element | Attributes `src`, `autoplay`, `loop`, `muted`, `volume`, `pitch`, `spatial`, `min-distance`, `max-distance`; events `play`, `pause`, `ended` |
| The `audio` property (CSS) | `none`, `url(...)` or `"name"`, with an optional volume |

---

Previous: [Platforms](20-Platforms) | [Contents](Home) | Next: [Benchmarks](22-Benchmarks)
