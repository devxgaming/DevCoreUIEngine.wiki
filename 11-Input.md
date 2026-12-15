# Input

The engine reads the devices of Unity's Input System (mouse, pen, touch, keyboard, gamepads, joysticks) and sends
DOM events to pages. Event order, targets and defaults follow the browser, so what works in a web page works here.
Game code can hear the same input from the engine, which means no script has to poll a device in `Update`.

![A click goes to the element under the pointer, a key to the element with the focus, and a gamepad to every element that listens](images/input-v-routes.png)

| | Goes to | In a component | In game code |
|---|---|---|---|
| Mouse, pen, finger | The element under the pointer | `onclick`, `onpointerdown`, ... | `CoreEngine.Input.TryGetMouseView` |
| Key | The element with the focus (or the page, when nothing has it) | `onkeydown`, `onkeyup` | `CoreEngine.Input.KeyPressed` |
| Gamepad, joystick | Every element that listens | `ongamepad`, `onjoystick` | `CoreEngine.Input.GamepadChanged` |
| The device in use changed | Every element that listens | `ondevicechange`, `InputDevices.Current` | `CoreEngine.Input.DeviceChanged` |

The engine is a UI engine: it doesn't bind keys or buttons to game commands. It sends input to the UI and tells
game code about keys and pads; what a key does in the game is up to the game
([The game's own input system](#the-games-own-input-system)).

The game decides how much of this runs: [which devices may work the UI, and whether input is read at
all](#what-the-game-decides). An element decides for itself with [`listen`](#listening-only-at-times-listen).

## Pointer

`pointerdown`, `pointermove`, `pointerup`, `pointercancel`, `pointerover` / `out` / `enter` / `leave`, `click`,
`dblclick`, `contextmenu`, `auxclick`, `wheel`, and the mouse events. `element.SetPointerCapture(pointerId)` (an
extension in `DevCore.UiEngine.Input`) keeps a drag on its element. `:hover` and `:active` follow the pointer. Hit
testing uses what is painted: transforms, rounded corners, clips, `pointer-events: none` and `visibility` all count.
`CoreEngine.Input.TryGetMouseView` tells which view (if any) is under the mouse, so the game can ignore clicks the UI
took.

**Several views under one pointer.** A pointer goes to the nearest view that shows something under it: pages drawn
over a camera first (the last enabled on top), then panels in the world along the ray from the camera. A page has
nothing under the pointer where it shows only its empty root, an `<html>` and `<body>` that paint no background. So
a HUD that covers the whole screen doesn't keep the mouse from a panel in the world behind it: the panel is clicked
through every empty part of the HUD, with no code and no collider. What makes a page take the pointer everywhere:

![A HUD over the whole screen, and a panel in the world behind it that still takes the click](images/input-v-pointer.png)

| The page's root | A pointer over an empty part of the page |
|---|---|
| No background (a HUD) | Goes to the view behind; to this page when no view shows anything there |
| `body { background: ... }` (a menu that dims or covers the game) | Stays with this page |
| An element that covers the screen (`<div class="backdrop">`) | Stays with this page: an element is always found |
| A background and `pointer-events: none` on the root | Goes to the view behind (the author's choice) |

**`pointer-events: none`**, as in a browser: an element with it is never the target of a pointer, and the pointer
goes to what is behind it. The value is inherited, so one rule switches a whole part of a page off; a child that
sets `auto` (or `all`: every other value means `auto` for an HTML element) is a target again, whatever its parents
say, and so are its own children.

```css
.hud   { pointer-events: none; }   /* painted, but clicks go through to the game and to panels in the world */
.panel { pointer-events: auto; }   /* its buttons work */
```

With `body { pointer-events: none }` the body is never a target; a pointer over an empty part of the page is then
on the root element (`<html>`), as in a browser, and write `html { pointer-events: none }` for a page where it is
on nobody. Between views it makes no difference: an empty root never keeps a pointer from a view behind it. An
event on a child still passes its ancestors on its way up (a listener on the body hears a click on a panel, with
the panel as `e.Target`), and `:hover` holds for the ancestors of the element the pointer is on.

While a button is held the pointer stays with the view it went down on (a drag that leaves a world panel still
belongs to it). `view.View.HitTestContent(x, y)` answers the same question from code: the element at a point, or
null where there's only the bare root.

## The mouse cursor

The cursor is CSS. The engine has no cursor setting: a game styles its cursor in its style sheet, with the `cursor`
property of the element under the mouse. Every keyword works (`default`, `pointer`, `text`, `grab`, `grabbing`,
`move`, `not-allowed`, `wait`, `crosshair`, `help`, the resize cursors, `zoom-in` and the rest), and `none` hides
the cursor over that element.

A game's own cursor is an image. You give it the point that clicks (x and y, counted from the image's top left)
and a keyword to fall back on when the image can't be shown:

```css
/* App.css: the whole game, then what differs */
html   { cursor: url(Cursors/arrow.png) 3 2, default; }
button { cursor: url(Cursors/hand.png) 9 2, pointer; }
.map   { cursor: url(Cursors/cross.png) 16 16, crosshair; }
```

The files are loaded like every other file of the app (here `Resources/DevCoreUIEngine/Cursors/arrow.png.bytes`).
The value is inherited, so one rule on the root gives the whole UI its arrow, and a rule on a class changes it for
those elements. For a cursor that changes with the game's state, change a class: `class:aiming={aiming}`.

The engine sets the cursor through Unity's `Cursor.SetCursor`, and only when it changes. A game that draws its
cursor itself switches that off with `MouseCursor.Enabled = false`.

## Keyboard and focus

`keydown` / `keyup`, `Tab` and `Shift+Tab` through focusable elements when Tab Navigation is on (`tabindex` works
as in browsers), `:focus`, `:focus-visible` (shown after keyboard or gamepad input), `:focus-within`, `focus` /
`blur` / `focusin` / `focusout`. Enter and Space activate buttons and links.

### Tab: the game's key or the UI's

In a game, Tab usually belongs to the game: it opens the bag, the map or the score board. So the UI leaves it alone
unless the game turns **Tab Navigation** on, in [Engine Settings](03-Engine-Settings) or from code:

```csharp
CoreEngine.Input.TabNavigation = true;    // Tab and Shift+Tab move the focus, as in a browser
```

![Tab Navigation on: Tab moves the focus through a form, and :focus shows where it is](images/input-v-focus.png)

While it's off (the default), Tab moves nothing in the UI, and the game still hears it through
`CoreEngine.Input.KeyPressed` and a page's `onkeydown`. You can switch it whenever you like, for example on while a
settings menu is open and off again when it closes. The Live Preview follows the same setting.

### Keys for the whole page (shortcuts)

A key goes to the element that has the focus, or to the page when nothing has it, and from there up to the
document. So a single `keydown` listener on the document hears every key the page gets. That's the place for an
app's shortcuts (M opens the map, Esc closes a window), and no script has to poll the keyboard in `Update`.

```html
<script lang="cs">
    using System;
    using DevCore.UiEngine.Dom;
    using DevCore.UiEngine.Dom.Events;
    using DevCore.UiEngine.Dom.Forms;
    using DevCore.UiEngine.Input;

    Action<KeyboardEvent> keys;

    protected override void OnMount()
    {
        keys = OnKey;
        Document.AddEventListener(EventType.KeyDown, keys);
    }

    protected override void OnDestroy() => Document.RemoveEventListener(EventType.KeyDown, keys);

    void OnKey(KeyboardEvent e)
    {
        // A key typed into a text box belongs to the text box; a key held down counts once.
        if (e.Target is Element at && FormControlTypes.IsEditableText(at.ControlType)) return;
        if (e.Repeat) return;
        switch (e.Code)                       // the key's place on the keyboard; e.Key is the letter
        {
            case "KeyM": model.MapOpen = !model.MapOpen; break;
            case "Escape": model.MapOpen = false; break;
        }
    }
</script>
```

The starter app that **Tools → DevCore → Create App** makes opens and closes its settings with Escape this way
(`App.dcue`). With more than one view, keys go to the page of the view that was clicked last (the first view until
then, or the one `CoreEngine.Input.KeyboardView` names).

### Keys for game code

A game's own keys (open the bag, use a skill, talk) can come from the engine's input as well. `CoreEngine.Input`
reports every key that goes down, after the page that has the keyboard got it, whichever view that was:

```csharp
void OnEnable() => CoreEngine.Input.KeyPressed += OnKey;
void OnDisable() => CoreEngine.Input.KeyPressed -= OnKey;

void OnKey(KeyPress key)
{
    if (key.Repeat) return;                          // a key held down counts once
    if (CoreEngine.Input.HasTextFocus) return;       // a text box is taking the letters
    switch (key.Code)                                // "KeyI": the key's place, whatever the layout prints on it
    {
        case "KeyI": app.Toggle("inventory"); break;
        case "KeyE": Interact(); break;
    }
}
```

![KeyPressed in game code: while the bag's search box has the focus, the I goes into the box and opens nothing](images/input-v-gamekeys.png)

The handler runs when a key is pressed and at no other time, so nothing polls the keyboard in `Update`. `KeyPress`
has `Key`, `Code`, `Repeat`, `Shift`, `Control`, `Alt` and `Meta`. `KeyReleased` is the same for a key that comes
up.

A key that's held is a state, not an event: walking moves the player in every frame the key is down. Read that
each frame from the Input System (an action, or the device), and ask the engine just one thing,
`CoreEngine.Input.HasTextFocus`, so the player stands still while a text box is taking the letters.

### The game's own input system

The game's keys belong to the game: the engine doesn't bind any key to a command. A game that has an input system
of its own (Unity's Input System with an Input Actions asset, or another one) keeps it, and the player changes keys
there. The engine adds what only the UI knows. A key typed into a text field of the UI is a letter, not a command:

```csharp
void OnEnable() => controls.Game.Get().actionTriggered += OnAction;
void OnDisable() => controls.Game.Get().actionTriggered -= OnAction;

void OnAction(InputAction.CallbackContext context)
{
    if (!context.performed) return;
    // A text field of the UI has the keyboard: the I typed into the bag's search box opens no bag.
    if (context.control.device is Keyboard && CoreEngine.Input.HasTextFocus) return;
    switch (context.action.name)
    {
        case "Bag": app.Toggle("inventory"); break;
        case "Interact": Interact(); break;
    }
}
```

While the player picks a new key in a settings screen (the Input System's `PerformInteractiveRebinding`),
`CoreEngine.InputEnabled = false` keeps that press away from the UI as well, so it opens no window and presses no
button.

## Gamepads and joysticks

A gamepad works a page without any code from you. The d-pad and the left stick move the focus to the nearest
element in that direction (spatial navigation, the way TV browsers do it), and `-devcore-nav-up: #other` (also
`-down`, `-left`, `-right`) overrides a move. The confirm button (A / Cross) clicks the focused element. The back
button (B / Circle) sends a `cancel` event, which a page can use to close a dialog. The right stick scrolls
whatever is under the focus, and on a focused `<input type="range">` left and right change the value.

![A main menu worked by a pad: the d-pad moves the focus, A clicks, B sends cancel](images/input-v-padnav.png)

A joystick does the same with its stick or its hat, its trigger (confirm) and its second button (back).
`view.View.Input.ArrowKeysNavigate = true` makes the arrow keys move the focus too, which suits a menu built for
gamepads.

![The starter app with a gamepad in use: +10 has the focus, and the footer names the pad's buttons](images/06-gamepad-focus.png)

The starter app shows what a game screen adds on top: Start opens the settings and B closes them (one `ongamepad`
on the app's root), the first press of a pad puts the focus on a button so the player sees where they are, and the
footer names the pad's buttons while a pad is in use.

### Choosing what navigation reaches: `-devcore-nav`

The gamepad, the arrow keys (when they navigate) and Tab (when Tab Navigation is on) reach every element that can
take the focus: buttons, links, form controls, and anything with `tabindex="0"`. `-devcore-nav: none` takes an
element out of that. It's inherited, so on a panel it takes out everything in the panel, and `-devcore-nav: auto`
brings an element or a part of it back.

A `-devcore-nav-up`, `-down`, `-left` or `-right` that names an element still goes there, even when that element is
`none`. So a screen can be wired by hand:

```css
:root { -devcore-nav: none; }                 /* nothing is reached by itself */
.menu button { -devcore-nav: auto; }          /* except the menu's buttons */
#play { -devcore-nav-down: "#shop"; }         /* and #shop, from Play */
```

From `#shop` the next move follows `#shop`'s own `-devcore-nav-*`, or goes to the nearest element navigation
reaches. When there's none, the focus stays where it is. A click and `element.Focus()` focus any element, whatever
its `-devcore-nav`. `tabindex="-1"` does the same as `none`, for one element and without the inheritance. These
properties are read only when the focus moves, so they cost nothing in a frame.

![The starter app's settings with a pad: the focus stays in the panel, because the screen behind it is out of reach](images/07-gamepad-settings.png)

The starter app keeps the focus inside its open settings panel with one rule: while the panel is open, the screen
behind it gets `-devcore-nav: none` (a click on it still works).

### A pad's buttons in a component: `ongamepad`

Everything a gamepad does also arrives as an event called `gamepad`. It's one event for the whole pad. It tells
you which button went down or came up, and it carries every other button, both sticks and the triggers as they are
at that moment.

```html
<script lang="cs">
    using DevCore.UiEngine.Input;

    [State] bool bagOpen;
    float aim;

    void Pad(GamepadEvent e)
    {
        if (e.Pressed && e.Button == PadButton.North) bagOpen = !bagOpen;   // a button went down
        if (e.Released && e.Button == PadButton.South) Throw();             // a button came up
        aim = e.RightStickX;                                                // a stick, whenever it moves
        if (e.IsDown(PadButton.LeftShoulder)) aim *= 0.5f;                  // any button, held or not
    }
</script>

<main ongamepad={e => Pad(e)}>
    ...
</main>
```

![ongamepad: a bag on North, and an aim from the right stick](images/input-v-ongamepad.png)

A click is aimed at the element under the pointer, and a key at the element with the focus. A pad isn't aimed at
anything, so every element that writes `ongamepad` hears it, whichever element has the focus (or none), in every
view that's showing. An element that doesn't write it gets nothing, and a `keydown` handler never gets a pad's
buttons. No script has to poll the pad in `Update`, and nothing is allocated when an event arrives.

| `GamepadEvent` | |
|---|---|
| `Button` | The button this event is about. `PadButton.None` means only a stick or a trigger moved |
| `Pressed`, `Released` | It went down, it came up |
| `Repeat` | A direction that's held repeats, the way a held key does |
| `IsDown(button)` | Whether any given button is down at that moment |
| `LeftStickX`, `LeftStickY`, `RightStickX`, `RightStickY` | -1 to 1. X is positive to the right, Y upward |
| `LeftTrigger`, `RightTrigger` | 0 (released) to 1 (pulled all the way) |
| `PressedUp`, `PressedDown`, `PressedLeft`, `PressedRight` | A direction of the d-pad or the left stick was pressed (or repeats) |
| `InFocus` | This element has the focus, or contains the element that has it |
| `Pad` | Which gamepad: 0 for the first |
| `ControlName` | The device's own name for the button (`"touchpadButton"`) |
| `State` | All of it as one value, a `GamepadInput`, to keep or pass on |

`PadButton` names the buttons by their place, so the same code works on every pad: `South`, `East`, `West`, `North`
(A B X Y on an Xbox pad, Cross Circle Square Triangle on a PlayStation pad), `LeftShoulder`, `RightShoulder`,
`LeftTrigger`, `RightTrigger`, `Start`, `Select`, `LeftStickPress`, `RightStickPress`, `DpadUp`, `DpadDown`,
`DpadLeft`, `DpadRight`. A stick pushed far counts as a button too (`LeftStickUp` ... `RightStickRight`), and
that's what moves through a menu. Buttons a pad has beyond these, such as a touchpad's click, a share button or
paddles, are `Extra1` to `Extra7`, and `ControlName` tells them apart.

**A control of your own.** Every element that listens hears the pad, so a control that should act only while it's
the one in use asks `InFocus` first. `PreventDefault` keeps the press for the control: the engine then doesn't
move the focus, click or cancel with it.

```csharp
void Pad(GamepadEvent e)
{
    if (!e.InFocus) return;                    // another slider is the one in use
    if (e.PressedRight) Value += 0.05f;
    else if (e.PressedLeft) Value -= 0.05f;
    else return;                               // up and down: the engine moves the focus on
    e.PreventDefault();                        // left and right belong to this slider
}
```

![Three sliders hear the pad; only the focused one steps on left and right](images/input-v-infocus.png)

The starter app's `Slider.dcue` and `Choice.dcue` are controls of this kind: they step on left and right while they
have the focus, and up and down move on to the next setting.

**Joysticks** have an event of their own, `joystick` (`onjoystick`, `JoystickEvent`), with the same members
wherever a joystick has the part: `Button` (`JoystickButton.Trigger`, `Button2` to `Button16`, `StickUp` /
`StickDown` / `StickLeft` / `StickRight`, `HatUp` / `HatDown` / `HatLeft` / `HatRight`), `X` and `Y` of its stick,
`Pressed`, `Released`, `Repeat`, `IsDown`, the four `Pressed...` directions, `InFocus`, `Joystick` (which one),
`ControlName` and `State`.

### The UI's pad or the game's

`CoreEngine.Input.GamepadNavigation` is the engine's own part of the pad: moving the focus, clicking, canceling
and scrolling. It's on by default. A game that's played with the pad switches it off during play and on while a
menu is open:

```csharp
CoreEngine.Input.GamepadNavigation = menuOpen;
```

With it off, the pad does nothing to the UI by itself. `ongamepad` handlers and game code hear it as before. To
keep a pad away from the UI altogether, leave `Gamepad` out of the [allowed devices](#which-devices-may-work-the-ui).

### A screen in the world and the pad

Keys, typed text and the pad's part in the UI (the focus it moves, the button that A presses) go to one view, the
one that has the keyboard. A press with the mouse or a finger gives a view the keyboard. A player with a pad never
presses anything that way, so a game that lets the player sit down at a screen in the world hands the keyboard over
itself:

```csharp
CoreEngine.Input.KeyboardView = terminal;   // the d-pad moves the focus on that screen from here on
...
CoreEngine.Input.KeyboardView = null;       // standing up: back to the first view, the screen UI
```

### A pad for game code

What belongs to the world (walking, talking) can come from the engine's input as well, after the pages have heard
it:

```csharp
void OnEnable() => CoreEngine.Input.GamepadChanged += OnPad;
void OnDisable() => CoreEngine.Input.GamepadChanged -= OnPad;

void OnPad(GamepadInput pad)
{
    walk = new Vector2(pad.LeftStickX, pad.LeftStickY);      // kept: the walk reads it in each frame
    if (pad.Pressed && !pad.Repeat && pad.Button == PadButton.South) Interact();
}
```

![GamepadNavigation off during play, and the game reads the pad from GamepadChanged](images/input-v-padgame.png)

`GamepadInput` has the members of the event, and `CoreEngine.Input.JoystickChanged` is the same for joysticks. The
handler runs when the pad does something and at no other time. That includes the stick, whose position comes with
each report, so no script has to read the device.

## Which device the player is using

A hint should name the button of the device in the player's hands: "E" for somebody on the keyboard, the pad's
button for somebody holding a gamepad. `InputDevices.Current` says which kind of device was used last:
`InputDeviceKind.KeyboardMouse`, `Gamepad`, `Joystick` or `Touch`. The value is reactive, like `[State]`, so a
template that reads it follows it without a handler.

```html
<script lang="cs">
    using DevCore.UiEngine.Input;
</script>

<p class="hint">
    {#if InputDevices.Current == InputDeviceKind.Gamepad}
        <kbd>{KeyLabels.Pad(PadButton.South, InputDevices.PadStyle)}</kbd>
    {:else}
        <kbd>{KeyLabels.Key("KeyE")}</kbd>
    {/if}
    Talk
</p>
```

![A talk hint with a PlayStation pad in use: the hint shows the cross](images/input-v-device.png)

What a key cap prints, `KeyLabels` tells you. `KeyLabels.Key("Escape")` is "Esc", and `KeyLabels.Key("KeyQ")` is
the letter the player's keyboard layout prints there ("A" on a French keyboard). `KeyLabels.Pad(PadButton.South,
InputDevices.PadStyle)` is "A" on an Xbox pad, a cross on a PlayStation pad and "B" on a Switch pad. It reads the
pad's family, so a hint that prints it follows when the player picks up another pad. `KeyLabels.Joystick` names a
joystick's buttons. The starter app's footer prints its pad hints this way.

What changes the device: a key; a mouse button, the wheel, or the mouse moved more than a few pixels; a button of
a gamepad or a joystick, or a stick pushed far; a finger on the screen. A stick that doesn't rest exactly at its
middle and a mouse that gets bumped change nothing. A game starts with the platform's kind: touch on a phone, a
gamepad on a console, keyboard and mouse elsewhere.

There are two more ways to the same news, for code that has to do something when it happens:

```html
<main ondevicechange={e => Changed(e)}>      <!-- DeviceChangeEvent: e.Device, e.Previous -->
```

```csharp
void OnEnable() => CoreEngine.Input.DeviceChanged += OnDevice;
void OnDisable() => CoreEngine.Input.DeviceChanged -= OnDevice;

void OnDevice(InputDeviceKind device) => Cursor.visible = device == InputDeviceKind.KeyboardMouse;
```

`ondevicechange` is heard by every element that writes it, like `ongamepad`, and it comes before the input that
caused it. `CoreEngine.Input.Device` is the current kind for game code.

## Listening only at times: `listen`

`listen={condition}` next to an element's handlers says when they're called. While the condition is false the
element hears nothing: no pad, no key, no click. Without the attribute its handlers are always called.

```html
<script lang="cs">
    [State] bool menuOpen;       // the game sets it
</script>

<div class="menu" ongamepad={e => Pad(e)} onkeydown={e => Key(e)} onclick={() => Pick()} listen={menuOpen}>
    ...
</div>
```

![A pause menu that hears the pad, keys and clicks only while menuOpen is true](images/input-v-listen.png)

The condition can be any expression: a `[State]` field, a value of the model, `!game.Paused`. It's read at the
moment an event arrives, so it follows the game by itself. The game sets `menuOpen`, and the next press is either
heard or it isn't. Nothing is added or removed when it changes. It applies to every handler written on that
element, whatever the event. Other elements, including the element's own children, have their own.

It's meant for things like a menu that takes the pad only while it's open, a part of the HUD that takes a key
only during play, or a panel that takes no clicks during a cutscene. An element hears a pad while it's hidden too
(`display: none`), so a window that's kept when it's closed writes `listen={Open}` next to its `ongamepad`.

## What the game decides

The engine switches none of the following by itself. Each one is a value your game sets, from code or once in
[Engine Settings](03-Engine-Settings) (**Tools → DevCore → Engine Settings**), where the Input section holds
Devices, Input Enabled, Respect Cursor State, Gamepad Navigation and Tab Navigation.

![What the game decides: the allowed devices, InputEnabled and RespectCursorState](images/input-v-decide.png)

### Which devices may work the UI

```csharp
CoreEngine.AllowedDevices = UiDevices.Mouse | UiDevices.Keyboard | UiDevices.Gamepad;
```

The kinds are `Mouse`, `Keyboard`, `Touch`, `Pen`, `Gamepad` and `Joystick`, and `UiDevices.All` is the default.
A kind you leave out is never read. It costs nothing, nothing from it reaches a page or the engine's game events,
and it doesn't count as the device in use. Taking a kind away lets go of whatever it was holding (a pressed button
comes up). A kind that's allowed again while a button is held starts with the next press.

On a desktop with a touch screen, Windows hands a touch to a game as a mouse click as well. A game that leaves
`Touch` out there gets each tap once, as a click. What it gives up is scrolling a list by dragging a finger.

### Input on and off

```csharp
CoreEngine.InputEnabled = menuOpen;
```

With `InputEnabled` false the engine reads no device and sends nothing: no pointer, no key, no gamepad, to pages
or to game code, whatever `listen` says. It costs one check per frame. This is for a game that has its own input
during play and gives the UI the devices only while a menu is open. It's also the switch for games without a
mouse cursor, such as a gamepad-only game or a phone game.

When it goes off, whatever was pressed or hovered is let go, so no button stays highlighted. When it comes back,
a button that's still held doesn't count as a fresh press, so the press that opened the menu isn't passed on to
the menu. `CoreEngine.InputActive` says whether input was read in the last frame.

### The cursor's state

```csharp
CoreEngine.RespectCursorState = true;
```

Many games already say when the UI is in use: they free the cursor for a menu and lock or hide it to play. With
`RespectCursorState` the engine follows that. While the game has the cursor (`Cursor.lockState` is `Locked`, or
the game set `Cursor.visible` to false) no input is read, exactly as with `InputEnabled` false. A cursor that a
page hides with `cursor: none` doesn't count. That's the page's doing, and the mouse still belongs to the UI.

A gamepad has no cursor, so the cursor's state says nothing about it. A game played with a pad either frees the
cursor when its menu opens, as it would for the mouse, or uses `InputEnabled`.

### Defaults

The engine applies Engine Settings when the game starts, and a change in the Inspector while the game runs takes
effect at once. The defaults are: every device, input on, the cursor's state ignored, gamepad navigation on, Tab
navigation off. `CoreEngine.Settings = asset` applies another settings asset from code.

## What reading input costs

The engine reads the devices once per frame, before the game's `Update`, and it reads as little as it can:

- only the kinds the game allows, and only kinds that have a device connected;
- a device only in a frame in which it sent something. A keyboard nobody touches, a mouse at rest and a gamepad
  lying on the table aren't read;
- nothing at all while input is off.

![What reading input costs: 1.5 microseconds a frame with a keyboard and a mouse at rest](images/input-v-cost.png)

Measured in the editor (Mono, an Intel i7-7700), the whole input step takes 1.5 microseconds a frame with a
keyboard and a mouse at rest, 1.7 with a gamepad and a joystick connected as well, and 0.03 with input off. For
scale, a frame at 60 frames a second is 16,667 microseconds. What an event costs is whatever its handlers do.

Nothing is allocated by reading input or by an event.

## Touch

Taps click; a finger dragged on a scroll container scrolls it, with momentum (fling) like a phone; `touch-action`
says which gestures the page handles itself.

## Text editing

`<input>` (text, password, email, number, search...) and `<textarea>` edit like Chrome on Windows: caret and
selection by mouse, touch and keyboard (words, lines, Home / End, Shift), double and triple click, undo / redo with
typing grouped, Ctrl+C / X / V through the system clipboard, word deletion, `beforeinput` / `input` / `change`,
`::selection` and `caret-color`. Page text is selectable too (`user-select`).

Input methods (Chinese, Japanese, Korean...) compose in place: the composition shows underlined in the field and the
IME's candidate window opens next to the caret. On phones and consoles, a focused field opens the on-screen
keyboard (`OnScreenKeyboard`), and the text it returns goes into the field.

## Form controls

Buttons, text fields, text areas, checkboxes, radio buttons, ranges, number fields, selects, progress bars,
meters and color inputs have the look of Chrome on Windows (until styled with `appearance: none`) and the same
sizes ([Styling controls](09-Styling-Controls)). `bind:value` and `bind:checked` connect them to component state.

A **select** opens its drop-down list when it is pressed, or with Alt+Down / Alt+Up, F4, Space or a gamepad's
confirm: the list opens under the select (above it near the bottom of the screen), with the chosen option
highlighted. The arrows, Home, End, Page Up / Down, the d-pad and the pointer move the highlight; Enter, Space, a
release over an option or confirm choose it (`input` and `change`); Escape, the back button or a press elsewhere
close it. On a closed select the arrows choose the previous or next option directly.

## From code

`view.View.Input` (a `DocumentInput`) takes input directly, for tests, custom devices or XR:
`PointerDown(new PointerInput(id, PointerType.Mouse, x, y))`, `KeyDown("Enter")`, `TextInput("é")`,
`Navigate(NavigationDirection.Down)`, `Confirm()`, `Cancel()`, `ScrollBy(0, 40)`, `Focus(element)`,
`Gamepad(new GamepadInput(...))`, `Joystick(new JoystickInput(...))`, `DeviceChanged(device, previous)`.
`CoreEngine.Input` does the same for all views at once, finding the view under a screen position. XR controllers
and other rays use its `RayMove` / `RayDown` / `RayUp` / `RayWheel`, which hit world panels.

---

Previous: [Control examples](10-Control-Examples) | [Contents](Home) | Next: [Text and languages](12-Text-and-Languages)
