# World UI and Unity content

## Where a view draws

A game's own UI is an app, shown by a **DevCore App** (on the screen) or a **DevCore 3D View** (in the world):
[Apps and views](02-Apps-and-Views). Both are UI Views, so what this page says about render modes, scale, world
panels and input holds for them. A DevCore App offers the two camera modes, a DevCore 3D View the two texture modes.

A view's **Render Mode** says where its page goes:

| Render mode | What it is for |
|---|---|
| **Screen Overlay** (default) | HUDs and menus over a camera's finished image, after its image effects |
| **Camera** | In a camera's image before its image effects, so post-processing (bloom, color grading) applies to the UI too |
| **World** | A panel in the scene: name tags, terminals, screens on a wall, VR menus |
| **Render Texture** | Into a texture (`TargetTexture`, or the view's own of `TextureSize`) for any material: a monitor in the scene, a curved screen, a page on a mesh |

![The four render modes: over the screen, in the camera's image, a panel in the world, a texture on a mesh](images/unity-modes.png)

**Camera** names the camera (the main camera by default). The page is drawn as one mesh with one material, almost
always in one draw call, and only what changed is written again.

## Render pipelines

The engine draws in URP (2D and 3D), HDRP and Built-in, and you don't have to add anything to the project for it: no renderer
feature, no volume, no asset. URP is the pipeline we build the engine for first: every change is tested there
before the others, and our published numbers are measured in it. HDRP and Built-in are tested after it.

| Render mode | URP | HDRP | Built-in |
|---|---|---|---|
| **Screen Overlay** | Exact colors | Exact colors | Exact colors |
| **Camera** | A pass before post-processing; the scene's HDR values are kept | A custom pass before post-processing; half-transparent pixels blend with the scene's linear colors, and `backdrop-filter` / `mix-blend-mode` see no scene | Before the image effects; HDR kept |
| **World** | An unlit panel with URP's fog | An unlit panel drawn after post-processing, so it shows the page's exact colors. Things in front of it still hide it. No fog | An unlit panel with fog |
| **Render Texture** | The same in every pipeline | | |

Screen Overlay also works in custom scriptable pipelines. Camera mode needs URP, HDRP or Built-in; in any other
pipeline it's drawn over the finished image instead, and the Console says so once. Keep in mind that in HDRP a
Camera-mode view goes through tone mapping and bloom like everything else in the scene, while Screen Overlay and
world panels keep the page's colors.

With URP's camera stacks, give a Screen Overlay view the **last** camera of the stack: URP writes the stack to the
screen when that camera is done.

**2D games.** URP's 2D Renderer, the renderer of Unity's 2D project templates, needs nothing either. Screen Overlay
views, Camera-mode views and world panels all draw there under an orthographic camera, and a world panel shows the
sprites behind it wherever its page is transparent.

### HDRP and automatic exposure

A new HDRP project has automatic exposure switched on, which means HDRP looks at the picture to decide how bright
to make it. World panels stay out of that. In HDRP a world panel is drawn after post-processing, so exposure, tone
mapping, bloom and depth of field leave it alone and it shows the page's exact colors. The same goes for a mesh of
your own that uses `UIView.PanelShader`. Objects standing in front of a panel still hide it.

Without this, a big dark panel that fills the view (a computer screen the player sits at, for instance) would push
the exposure up until the world around it turned white, and a big bright one would make the scene go dark.

Two things to know:

- The camera's frame setting **After Post-process** has to stay on. It's on by default. Without it HDRP doesn't
  draw world panels at all.
- If you want a panel inside the scene's post-processing, so that bloom and tone mapping apply to it, set
  `view.PanelRenderer.sharedMaterial.renderQueue = 3000;` (or do the same on your own material with
  `UIView.PanelShader`). Automatic exposure then counts the panel again.

Camera mode is different. A Camera-mode view is part of the picture HDRP measures, so a page that covers much of
the screen shifts the exposure of the scene behind it. Put a full-screen page in Screen Overlay, or give the scene
a fixed exposure.

The world itself still follows HDRP's exposure as usual: walk under a roof and the sunlit scene outside looks
brighter. That's HDRP's doing, and the **Exposure** override in your volume profile controls it.

## Scale

**Scale Mode** sets how big a CSS pixel is on the screen:

- **Constant Pixel Size**: `Scale` screen pixels per CSS pixel.
- **Scale With Screen Size**: the page is laid out for a **Reference Resolution** (1920 × 1080 by default) and scaled
  with the screen, like Unity's Canvas Scaler. **Screen Match Mode** says how the reference fits a screen of another
  shape:
  - **Match Width Or Height** (the default): **Match** blends between fitting the width (0) and the height (1).
  - **Expand**: the whole reference always fits. A wider screen gives a wider page, a taller one a taller page, and
    a layout made for 1920 × 1080 is never cut off (at 2880 × 1080 the page is 2880 × 1080 CSS pixels; at
    1024 × 768 it's 1920 × 1440).
  - **Shrink**: the reference always covers the screen, so the page is never larger than the reference (at
    2880 × 1080 it's 1920 × 720).
- **Constant Physical Size**: a CSS pixel is 1/96 inch on the real screen.

![Expand: a layout made for 1920 × 1080 on a 1024 × 768 screen becomes a 1920 × 1440 page](images/unity-scale.png)

Pages use media queries (`@media (max-width: 800px)`, `(orientation: portrait)`, `(pointer: coarse)`) to adapt to
phones and small windows, and `env(safe-area-inset-*)` to stay clear of notches.

## World panels

A **World** view is a panel at the GameObject's transform, facing its forward direction like a world-space canvas:

- **Panel Size** in meters and **Pixels Per Meter** give the page's size in CSS pixels (1.6 × 0.9 m at 1000 px/m:
  a 1600 × 900 page).
- **Pivot** places the panel on the transform; **Double Sided** shows its back.
- **Resolution**: texture pixels per CSS pixel (more for panels seen close up).

![A World view: a terminal standing in the scene, clicked by a ray from the camera](images/unity-world.png)

The panel is unlit, takes fog, and its texture is only drawn again when its page changes. Pointers reach it by rays
from the view's camera, so the mouse and touches work on it as they do on a screen.

For a page on a mesh of any shape, use **Render Texture** with an **Input Collider** (a `MeshCollider`): hits on the
collider become positions in the page from their texture coordinates.

![Render Texture with an Input Collider: a page on a curved screen, clicked like any other](images/unity-rtex.png)

Text in world panels stays sharp at any distance with `-devcore-text-rendering: sdf`.

## Unity content in pages

Pages can show what Unity renders, laid out and clipped like any element:

```html
<unity-camera camera="Rear Camera" fps="30"></unity-camera>
<unity-prefab src="Knight" autorotate zoom></unity-prefab>
<unity-model src="prefabs/Sword" autorotate></unity-model>
<unity-texture src="Crest"></unity-texture>
<video src="streaming://intro.mp4" autoplay loop muted></video>
<div style="-unity-material: url(materials/Glow.mat)"></div>
```

| Element | What it shows |
|---|---|
| `<unity-camera camera="Name" fps="30">` | A scene camera (listed on a Scene Content component, registered with `UnityElements.RegisterCamera`, or found by GameObject name) rendered into the element at its size, at most `fps` times a second |
| `<unity-prefab src="...">` | **A live prefab**: really instantiated, so its Animator, particles and scripts run; seen by its own camera, which goes around it (see below) |
| `<unity-model src="...">` | A still preview of a prefab (a copy that is switched off between renders: nothing of it runs) with its own camera and lights on layer 31 (`UnityElements.PreviewLayer`); `autorotate`, and drag to turn; drawn again only when it turns |
| `<unity-texture src="...">` | A Unity texture as it is, by its name or by its path in a Resources folder. The page draws it, and nothing is rendered for it. Its size is the element's natural size. A picture with transparency (a PNG as Unity imports it) is drawn the way a browser draws it |
| `<video src="...">` | Unity's VideoPlayer (`autoplay`, `loop`, `muted`; a clip by its name, or a file by its URL); the video's size is the element's natural size |
| `-unity-material: url(...)` | A material (by its name, or from Resources) drawn every frame into a texture of the element's box: animated backgrounds, shader effects |

Each is rendered at the size it is shown, only while it is on the screen, and keeps the element's rounded corners,
clips, opacity and transforms. A rear-view mirror is a `<unity-camera>` at 30 frames a second with its own
`border-radius`; a hero window shows a live prefab; a shop shelf shows its items as still previews.

![<unity-model> in a shop: each item is a still preview, drawn again only when it turns](images/unity-model.png)

![<unity-texture>: a texture with transparent edges, drawn as a browser draws it](images/unity-texture.png)

![-unity-material: a material of the project drawn into a rounded box every frame](images/unity-material.png)

### Names every view shares

A texture, a prefab, a video clip, a material or a sound is shown by a name (`<unity-prefab src="Knight">`), and the
names are the same in every app and view. You give them in one of three places:

| Where | For | When |
|---|---|---|
| **Tools → DevCore → Engine Settings**, Content | What the whole game shows: icons, portraits, UI sounds, a logo video | Registered when the game starts (and in the editor, for previews) |
| A **Scene Content** component (**Add Component → DevCore → Scene Content**) | A level's own content: its textures, its cameras (`<unity-camera camera="Rear">`) | Registered while the component is enabled, let go with the scene |
| Code: `UnityElements.RegisterTexture`, `RegisterPrefab`, `RegisterVideo`, `RegisterMaterial`, `RegisterCamera`, `Audio.Register` | Content made or loaded while the game runs (a render texture, an Addressable) | When your code says so |

![The Scene Content component: tabs for Textures, Prefabs, Videos, Materials, Sounds and Cameras](images/scene-content.png)

Each place is a list of names and objects set in the Inspector, and the Inspector warns about a name given twice
or an entry with nothing set. What Engine Settings lists is loaded with the game and stays loaded, so big content
that only some screens show is better in a Resources folder (shown by its path: `src="prefabs/Knight"`) or
registered from code while it's needed. A name that isn't registered anywhere is looked up in Resources.

A scene may give a name that Engine Settings gives too: its own object is shown while the scene is loaded (a
level's own `Boss` prefab), and the settings' one again after the scene is unloaded. The settings themselves are
on [Engine Settings](03-Engine-Settings#content).

### A live prefab: `<unity-prefab>`

```html
<unity-prefab src="Knight" autorotate zoom style="width: 280px; height: 340px"></unity-prefab>
```

The prefab is instantiated for the page and stays active while its element is on the screen: animations play,
particles fly, its scripts' `Update` runs. It stands on a stage of its own far below the scene, on the preview layer,
lit by the preview's two lights; the camera goes around it, so the prefab itself is never moved or turned (its own
movement, such as a jump, is seen as it is). While the element is hidden or scrolled away, the instance is switched
off; when the element leaves the page, it is destroyed.

**Where the prefab comes from**: its name ([names every view shares](#names-every-view-shares): the Prefabs of
Engine Settings or of a Scene Content component, or `UnityElements.RegisterPrefab("Knight", prefab)` from code), or
else a prefab in a Resources folder (`src="prefabs/Knight"`). When the name is given another prefab, the element
shows the new one.

| Attribute | Meaning |
|---|---|
| `src` | The prefab's name. Changing it swaps the prefab |
| `autorotate`, `rotate-speed="30"` | The camera goes around by itself (degrees per second) |
| `yaw="20"`, `pitch="10"` | Where the camera starts (degrees) |
| `fov="30"`, `distance="1"` | The camera's field of view, and a factor on the distance that fits the prefab in the element |
| `zoom` | The wheel moves the camera nearer and farther |
| `fixed` | Dragging doesn't turn it |
| `fps="30"` | Rendered at most that often (every frame by default) |
| `physics` | Its rigidbodies stay as they are (otherwise they are made kinematic: nothing holds them up on the stage) |
| `keep-layers` | Its objects stay on their own layers (the preview's camera sees the preview layer only) |

**From game code**, the instance is an ordinary GameObject:

```csharp
// In a component: <unity-prefab bind:this={stage} src="Knight">
var knight = UnityElements.PrefabInstance(stage);          // null until it is shown
knight.GetComponent<Animator>().SetTrigger("Wave");

// From a MonoBehaviour: view.PrefabInstance(view.Document.GetElementById("hero"))
```

![A hero window: a live prefab, and a button that makes it wave from code](images/unity-prefabcode.png)

The element's background, border and rounded corners are CSS: the render behind the prefab is transparent. The
scene's lights that reach every layer light the preview too; take layer 31 out of their culling masks for previews
lit by their own lights only (in HDRP the engine switches the scene's directional lights off while a preview
renders, since HDRP's lights don't look at layers).

**A preview costs one camera of the pipeline** each time it's rendered. A `<unity-model>` is rendered when it changes
(turned, dragged, swapped for another model). A `<unity-prefab>` is alive, so it's rendered every frame unless you
give it something like `fps="30"`. In URP and Built-in a preview is one small camera. In HDRP a camera costs a lot
more, and previews with see-through materials (glass, particles) are rendered twice. Setting the HDRP asset's
**Color Buffer Format** to `R16G16B16A16` avoids the second render.

## Several views

A game can have any number of views: a HUD over the camera, a menu, panels in the world. Each has its own document.
The engine updates them all once per frame after `LateUpdate`; input goes to the view under the pointer (pages over a
camera first, then world panels along the ray) and keys go to the view last pressed.

A HUD over the whole screen and a screen in the world work together without any code: a page takes the pointer only
where it shows something, so the world panel behind the HUD's empty parts is clicked, dragged and typed into
directly (see [Input](11-Input)). After a click on the panel the keyboard is the panel's; `view.View.Input.Blur()`
gives it back. Call it when the player walks away from a terminal, so the game's own W A S D don't end up as text in
a text box that still had the focus.

![A HUD over the screen and a terminal in the world, working together with no code between them](images/unity-views.png)

The views of one camera are drawn in the order they were enabled, with the last one on top. One thing to know: while
the game plays, a view in **Camera** mode sets the camera's `forceIntoRenderTexture`, and puts it back when the view
goes away.

For the screen UI itself (HUD, menus, inventory), prefer **one view**: it draws in one call, and each further view
costs memory and start-up time while ordinary frames cost the same. Open and close screens with `display: none`, and
keep what appears often (tooltips, toasts) in the page, shown by `visibility`. The measurements are on the
[Performance](17-Performance) page.

---

Previous: [Icons and SVG](14-Icons-and-SVG) | [Contents](Home) | Next: [Audio](16-Audio)
