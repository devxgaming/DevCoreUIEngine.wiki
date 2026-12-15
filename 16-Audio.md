# Audio

Sounds for the UI and for the game. A sound gets a name once and is then played by that name from CSS, from a page
or from code. The engine keeps a pool of AudioSources for this, so starting a sound creates no GameObject and
allocates nothing.

DevCore UI is a UI engine, not a sound engine, and its audio is small on purpose: clicks, ticks, music and simple
sounds in the world. A sound is 2D, or 3D at a fixed place. For anything more, use Unity's audio or a sound engine
alongside it.

| | |
|---|---|
| A sound for a state of an element | `button:hover { audio: url(hover); }` |
| A sound that belongs to a page | `<audio src="music/theme" autoplay loop></audio>` |
| A sound from code, played once | `Audio.PlayOneShot("click")`, `Audio.PlayOneShot("hit", position)` |
| A sound from code that you keep | `var music = new Audio("music/theme")`, then `Play`, `Pause`, `Seek`, `Stop` |
| A sound in the world (3D) | `new Audio("water", spatial: true)`, `<audio spatial>` |
| Naming a clip | The **Sounds** tab of Engine Settings or of a Scene Content component, `Audio.Register("click", clip)`, or the clip's path in a Resources folder |
| Volumes | `Audio.MasterVolume`, `Audio.Volume2D`, `Audio.Volume3D` |
| Mixer groups | Engine Settings, or `Audio.Mixer2D`, `Audio.Mixer3D` |

The class is `DevCore.UiEngine.Unity.Hosting.Audio`.

## Naming sounds

A sound's source is a name. Every sound of that name, in every view, shares the one clip. There are a few ways to
give a clip its name:

- **Engine Settings** (**Tools → DevCore → Engine Settings**, Content, the **Sounds** tab): drag your UI sounds onto
  the list. They're known when the game starts, and in the editor too.
- A **Scene Content** component: the sounds of one level, known while its scene is loaded.
- From code, once, when the game starts:

```csharp
using DevCore.UiEngine.Unity.Hosting;

Audio.Register("click", clickClip);
Audio.Register("hover", hoverClip);
```

A clip in a Resources folder doesn't need registering, because its path is its name (`"sounds/click"`, or
`"resources://sounds/click.wav"`). It's loaded the first time it's asked for and then kept.
`Audio.Unregister(name)` takes a name away, `Audio.IsRegistered(name)` tells you whether a name is known, and
`Audio.Find(name)` gives you the clip. See [Engine Settings](03-Engine-Settings#content) for the content lists.

## Sounds in CSS: `audio`

```css
button:hover         { audio: url(hover) 0.5; }    /* the pointer comes over a button */
button:focus-visible { audio: url(hover) 0.5; }    /* a gamepad or Tab moves the focus to it */
button:active        { audio: url(click); }        /* it is pressed */
.toast               { audio: url(notify); }       /* an element that appears */
input:checked        { audio: url(tick); }         /* a box is ticked */
```

![Sounds in CSS: a hover, a click, a tick and a toast, each from one rule](images/audio-css.png)

The value is `audio: none | url(...) | "name"`, with an optional volume from 0 to 1 after the sound. The sound is
a registered name or a file (`url(sounds/click.wav)`, in Resources or next to the style sheet there).

The sound is played when the rule starts to apply to an element: the pointer comes over it, it's pressed, it gets
the focus, a class is added, the element comes into the page. Nothing is played when a rule stops applying. So a
button that's let go is silent, even though its `:hover` rule applies again, and so is a button the pointer
leaves.

As with colors, the last rule that applies gives the value, so write `:hover`, then `:focus-visible`, then
`:active`. A rule can silence an element: `.quiet:hover { audio: none; }`. Several elements that ask for the same
sound in one frame play it once. The property isn't inherited.

![When a sound plays: when a rule starts to apply, never when it stops; three toasts in one frame play once](images/audio-when.png)

The sounds of a page on the screen are 2D. A panel in the world (World render mode) plays its page's sounds from
where the panel stands.

## The `<audio>` element

```html
<audio src="music/theme" autoplay loop volume="0.6"></audio>
<audio src="hum" autoplay loop spatial min-distance="2" max-distance="18"></audio>
```

| Attribute | |
|---|---|
| `src` | A registered name, or a clip in Resources |
| `autoplay` | It starts when the element comes into the page |
| `loop` | It starts again at its end |
| `muted` | Silent, but it keeps playing |
| `volume` | 0 to 1 |
| `pitch` | 1 is as recorded. 2 is twice as fast and an octave higher |
| `spatial` | A 3D sound at the view's place in the world (a panel's hum, a radio). It sounds where the view is at the moment it starts |
| `min-distance`, `max-distance` | For `spatial`: full volume within the first, not heard beyond the second (meters) |

The element shows nothing. Its attributes are the sound's settings: change one and the sound follows after the
page's next update. When the element leaves the page (an `{#if}` that closes, a page that's unloaded), its sound
stops.

`Audio.Of(element)` gives you the element's `Audio`, so you can play, pause or seek it. The element hears `play`,
`pause` and `ended`:

```html
<script lang="cs">
    using DevCore.UiEngine.Dom;
    using DevCore.UiEngine.Unity.Hosting;

    Element jingle;

    void Win() => Audio.Of(jingle).Play();
</script>

<audio bind:this={jingle} src="win" onended={() => Next()}></audio>
<button onclick={() => Win()}>Claim</button>
```

## Sounds from code

**Played once and forgotten.** This is the cheapest way to play a sound. All 2D one-shots share one AudioSource,
so they take nothing from the pool and any number may overlap.

```csharp
Audio.PlayOneShot("click");
Audio.PlayOneShot("coin", 0.6f);                    // at 60 % volume
Audio.PlayOneShot("hit", enemy.position);           // in the world: a source of the pool, given back at its end
```

**Kept.** An `Audio` is a sound you hold on to. It takes a source from the pool while it plays and gives it back
when it ends or is stopped.

```csharp
var music = new Audio("music/theme") { Loop = true, Volume = 0.6f };
music.Play();
music.Pause();            // Play() goes on from here
music.Seek(30);           // seconds; also music.CurrentTime
music.Stop();             // back to the start, its source back to the pool
music.Ended += _ => PlayNext();

var fountain = new Audio("water", spatial: true) { Loop = true, Position = well.position };
fountain.Play();          // a sound at a place in the world: it stays where it started
```

![A sound in the world: full volume within MinDistance, not heard beyond MaxDistance](images/audio-spatial.png)

| Member | |
|---|---|
| `Src`, `Clip` | What it plays: a name, or a clip given directly |
| `Play()`, `Pause()`, `Stop()`, `Seek(seconds)`, `CurrentTime`, `Duration` | |
| `PlayOneShot(volumeScale)` | Plays it once more over whatever is playing, with this sound's settings (a shot fired again before the last one has ended) |
| `IsPlaying`, `Paused`, `Ended` | |
| `Volume`, `Muted`, `Pitch`, `Loop`, `Pan`, `Priority` | Heard at once when set while it plays |
| `Spatial`, `Position`, `MinDistance`, `MaxDistance`, `Rolloff` | A 3D sound and where it is. Set `Position` before `Play`: a sound stays where it started |
| `Output` | A mixer group for this sound alone |
| `Source` | The AudioSource that's playing it, for a setting this class has no member for. Null while it isn't playing |

## Volumes and mixer groups

The engine has a small mixing desk of its own, set from code:

```csharp
Audio.MasterVolume = 0.8f;     // everything the engine plays (a "Sound" slider)
Audio.Volume2D = 1f;           // all 2D sounds: UI, music
Audio.Volume3D = 0.7f;         // all sounds in the world
Audio.AllMuted = true;         // silent; everything keeps playing
```

![The engine's own mixing desk: master, 2D and 3D volumes](images/audio-volumes.png)

A game with an AudioMixer names the groups the sounds go through, either in Engine Settings (**Tools → DevCore →
Engine Settings**, under **Audio**) or from code:

| Setting | In code | |
|---|---|---|
| **2D Mixer Group** | `Audio.Mixer2D` | The group UI sounds and music play through. Empty means straight to the listener |
| **3D Mixer Group** | `Audio.Mixer3D` | The group sounds in the world play through |
| **Voices** | `Audio.MaxVoices` | The most AudioSources the pool creates (32) |
| **Volume** | `Audio.MasterVolume` | The volume of everything the engine plays |

From then on the mixer's own volumes, effects and snapshots apply to the engine's sounds like to any other. A
single sound can name a group of its own with `Output`.

## The pool

The engine creates AudioSources as sounds first need them, up to `Audio.MaxVoices`, and reuses them. They sit on
one hidden object that stays between scenes. `Audio.Prewarm(8)` creates some ahead of time, behind a loading
screen. A sound that has played to its end gives its source back.

When every source is playing, a sound that starts takes the source of the oldest one-shot. If there's none, it
takes the source of the oldest sound that isn't more important than itself (`Priority`: 0 is the most important,
256 the least, 128 the default). A more important sound keeps playing, and the one that wanted to start isn't
played. `Audio.ActiveVoices` and `Audio.PooledVoices` tell you how many are playing and how many were created, and
`Audio.StopAll()` stops everything.

A frame in which nothing plays costs nothing. While sounds play, the engine checks once per frame which have
ended.

## Good to know

- A sound is static: 2D, or 3D at the place it started. The engine doesn't move a sound with an object.
- Sounds play while the game runs. In the editor outside Play mode a scene's pages are shown but silent: no music
  starts and no button clicks (`Audio.CanPlay` says which it is).
- The Live Preview window is the exception. The page it shows is heard as well as seen, outside Play mode too:
  the sounds its CSS asks for, its `<audio>` elements, and sounds its own code starts. The **Sound** button in its
  toolbar switches that off ([Editor tools](19-Editor-Tools)). A spatial element plays flat (2D) in a preview. A
  name that only game code registers while the game runs isn't known there, so put such clips in Engine Settings
  or a Resources folder, or register them where the page's own code runs.
- The scene needs an AudioListener, as for any sound in Unity. The main camera has one by default.

![In the editor: a scene's pages are silent outside Play mode, the Live Preview is heard until its Sound button is off](images/audio-editor.png)

---

Previous: [World UI and Unity content](15-World-UI-and-Unity-Content) | [Contents](Home) | Next: [Performance](17-Performance)
