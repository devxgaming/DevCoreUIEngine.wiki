# Engine Settings

What every app and view of your game shares lives in one asset: **Tools → DevCore → Engine Settings** selects it.
It's always there, every build takes it along, and updating the engine never writes over your values.

The settings are read when the game starts. A change you make while the game runs is in effect at once, except the
atlas page and the fonts, which apply at the next start. Each setting can also be set from code.

![Engine Settings: Input, Pictures, Rendering and Audio](images/engine-settings-1.png)

The header sums up the settings at a glance (devices, atlas page, blending, fonts, start language), and
**In use** says this is the asset the game reads. Tick **Descriptions** to show or hide the help under each setting.

## Input

| Setting | | In code |
|---|---|---|
| **Devices** | The kinds of device that may work the UI: Mouse, Keyboard, Touch, Pen, Gamepad, Joystick. A kind switched off is never read | `CoreEngine.AllowedDevices` |
| **Input Enabled** | Off: nothing is read until your code switches it on | `CoreEngine.InputEnabled` |
| **Respect Cursor State** | On: no input is read while the game locks or hides the cursor | `CoreEngine.RespectCursorState` |
| **Gamepad Navigation** | A gamepad or a joystick moves the focus, clicks and cancels | `CoreEngine.Input.GamepadNavigation` |
| **Tab Navigation** | Tab and Shift+Tab move the focus. Off by default: the Tab key is the game's | `CoreEngine.Input.TabNavigation` |

## Pictures

| Setting | | |
|---|---|---|
| **Atlas Page** | **2048 px**: pictures up to 2048 px keep their size, larger ones are made smaller to fit. A page takes 16 MB. **4096 px** lets pictures up to 4096 px keep their size, at 64 MB a page | Read when the game starts |

## Rendering

| Setting | | In code |
|---|---|---|
| **Blending** | **Browser**: the UI blends with the game's image exactly as a browser does (in Linear color space projects). **Fast**: one pass instead of a few; half-clear UI over the 3D scene looks a little lighter. A good graphics option for weak cards | `CoreEngine.Blending` |
| **Keep Screen Picture** | Only what changed is drawn again: a HUD that stands still costs one pass. Takes a texture the size of the screen | `CoreEngine.KeepScreenPicture` |

## Audio

| Setting | | In code |
|---|---|---|
| **2D Mixer Group** | UI sounds and music play through it. Empty: straight to the listener | `Audio.Mixer2D` |
| **3D Mixer Group** | Sounds in the world play through it | `Audio.Mixer3D` |
| **Voices** | The most sounds that play at once (32). A new one takes the oldest one-shot's place | `Audio.MaxVoices` |
| **Volume** | The volume of everything the engine plays | `Audio.MasterVolume` |

![Engine Settings: Content, Fonts and Locales](images/engine-settings-2.png)

## Content

Textures, prefabs, videos, materials and sounds that pages show **by name**, the same in every app and view. Drag
them onto the list of their tab; each takes its own name, which you can change.

```html
<unity-texture src="Portrait" />
<img src="unity-texture:Portrait">
<unity-prefab src="Knight" />
```

What's listed here is loaded with the game and stays loaded: icons, portraits, UI sounds, a logo video. Big content
that only some screens show is better in a Resources folder (shown by its path, `src="prefabs/Knight"`) or
registered from code while it's needed (`UnityElements.RegisterTexture`, `RegisterPrefab`, `RegisterVideo`,
`RegisterMaterial`, `Audio.Register`).

### Scene Content: what one level shows

Content that belongs to one level goes on a **Scene Content** component in that scene
(**Add Component → DevCore → Scene Content**). It has the same tabs, plus **Cameras**:

![The Scene Content component](images/scene-content.png)

Its names are shown in every app and view while the scene is loaded, and let go with it. When Engine Settings has
the same name, the scene's object is shown meanwhile, and the settings' one again afterwards.

## Fonts

| Setting | |
|---|---|
| **Use System Fonts** | Also the fonts installed on the device, after the packs. Read when the game starts |
| **Font packs** | Your game's own fonts, tried for each character the fonts named in CSS lack. The first pack listed for a script or a generic family comes first; open a pack to see its fonts. On WebGL and consoles they're the only fallback fonts |

With no font packs, a page uses the fonts named in its CSS, then the system's.

## Locales

| Setting | | In code |
|---|---|---|
| **Locales Folder** | Every app's texts, one file a language. New apps write theirs here (by default `Assets/DevCoreUIEngine/Locales`; the folder is made when the first app is created) | |
| **Start Locale** | The language the game starts in. **Automatic**: the player's system language when the game has it, else the first one | `Locale.Current` |
| **Fallback Locale** | Texts a language lacks are shown in this one. **Automatic**: the first locale (English when there is one) | `Locale.Fallback` |

**Open Locales** opens the locale editor, to see and edit every text in every language side by side.

---

Previous: [Apps and views](02-Apps-and-Views) | [Contents](Home)
