# Platforms and builds

The engine is plain C# with no native plugins and no reflection, and it draws in URP (2D and 3D), HDRP and the Built-in Render
Pipeline ([render pipelines](15-World-UI-and-Unity-Content#render-pipelines)). Burst speeds up very large pages
where the platform has it; everywhere else the same code runs as plain C#. So it builds for every platform Unity
builds for, with Mono or IL2CPP.

| Platform | Scripting | Tested by us |
|---|---|---|
| Windows | Mono, IL2CPP | The editor, and players built with Mono and with IL2CPP (Direct3D 12) |
| WebGL | IL2CPP | Player built and run in Microsoft Edge, with a graphics card and without one |
| Android | IL2CPP, ARM64 | A real phone (Galaxy A21s, Vulkan) and the BlueStacks emulator (OpenGL ES 3.2), with touch |
| macOS, iOS, Linux, PlayStation, Xbox, Nintendo Switch | | Not tested yet, for lack of the hardware |

## Per platform

**Windows, macOS, Linux.** Mouse, keyboard, gamepads; the system's fonts serve as fallback (on Windows chosen as
Chromium does). The Input System's IME support shows composition in text fields.

**Android (and iOS).** Touch with fling scrolling, the on-screen keyboard for text fields, `env(safe-area-inset-*)`
for notches. `streaming://` files are inside the APK and load through `UnityWebRequest`. Fonts in `/system/fonts`
serve as fallback; ship font packs for a look that doesn't depend on the phone. Set **Player Settings → Active
Input Handling** to **Input System Package (New)**: the engine needs only that, and Unity warns that *Both* is
unsupported on Android.

**WebGL.** WebGL 2 is required. A browser gives no access to the system's fonts: ship font packs for every script
the game shows, including a `Default` pack for the generic families (`sans-serif`...). `streaming://` files load
over HTTP. Copy and paste stay inside the player: Unity doesn't reach the browser's clipboard.

## Code stripping

Nothing to set up. An IL2CPP build (every phone, console and browser build) and a Mono build with managed stripping
keep everything the engine needs, at any stripping level. The engine hands its own `link.xml` to Unity's linker
during the build, so your project needs no `link.xml` for it.

## Fonts to ship

| Platform | Fallback fonts |
|---|---|
| Windows | The system's (all scripts Windows covers); font packs optional |
| Android | The system's (`/system/fonts`); font packs for a consistent look |
| WebGL, consoles | Font packs only: every script the game shows |

Noto fonts (SIL Open Font License) cover every script; a pack per script keeps downloads small (see
[Text and languages](12-Text-and-Languages)). The engine ships no font: without packs, a game reads the fonts
installed on the player's machine and copies none into the build. Never put a font of the system (Windows' Arial,
Segoe UI...) into a game: its licence doesn't allow giving it away. A font the game ships comes with its licence:
put that text in `Assets/DevCoreUIEngine/Licenses` (below).

## Licences in a built game

After every player build the engine writes a `Licenses` folder beside the game:

```
MyGame/
  MyGame.exe
  MyGame_Data/
  Licenses/
    DevCoreUIEngine_licence.txt   the engine's licence
    third_party_licence.txt       the third-party material the engine puts in a game
    OFL.txt                       your own, from Assets/DevCoreUIEngine/Licenses
```

| Build | Where the folder goes |
|---|---|
| Windows, Linux | Beside the executable |
| WebGL, an exported project | Inside the build's folder |
| macOS | Inside the app's bundle (`Contents/Resources/Licenses`) |
| Android `.apk` / `.aab` | Nowhere: the build is one file. The Console says so; show the texts in the game (a credits screen) |

The texts come from the engine's own `Licenses` folder and from `Assets/DevCoreUIEngine/Licenses` (every `.txt`
file there: the licences of your fonts and other assets, and the icons' licences that **Download Used Icons**
writes there). A file of yours named like one of the engine's is left out, with a warning in the Console. The
Console lists the files after each build.

If one of the engine's two texts (`DevCoreUIEngine_licence.txt`, `third_party_licence.txt`) is missing from its
folder, deleted by hand, the Console warns after the build that the game goes without it. Importing the package
again brings it back.

---

Previous: [Editor tools](19-Editor-Tools) | [Contents](Home) | Next: [API reference](21-API-Reference)
