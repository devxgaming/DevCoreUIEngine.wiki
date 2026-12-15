# Reactivity

Reactivity is what keeps the page in sync with your values. You change a field and whatever shows it updates.
There's nothing to refresh, no event to raise and no binding to register.

Three things are worth knowing up front:

- Changes are picked up at the end of the frame. Set a value ten times in a frame and the page updates once, with
  the last value.
- Setting a value to what it already is does nothing.
- Only the places that show a value are touched when it changes.

## State

```html
<script lang="cs">
    [State] int count;
    [State] string name = "Aldric";
    [State] public float health = 1;     // public: game code may set it
</script>
```

![[State]: only the number is written again](images/react-state.png)

`[State]` turns a field into a reactive property of the same name. Use it for every value the page shows that can
change. A value nothing on the page reads doesn't need it, so keep that a plain field.

## Derived values

```csharp
[Derived] float percent => maxHealth > 0 ? health / maxHealth : 0;
[Derived] string label => count == 1 ? "1 item" : count + " items";
```

![[Derived]: the label is worked out once per change](images/react-derived.png)

A derived value is computed from other reactive values and cached. It's computed again only when something it read
has changed, and the page hears about it only when the result is different. So with
`[Derived] int whole => (int)health;` the text showing `whole` is rewritten maybe twice a second, even though
`health` changes every frame.

Derive a value rather than storing a second copy and keeping it up to date by hand. Write plain loops in them,
because LINQ allocates each time it runs.

## Effects

```csharp
[Effect]
void ApplyVolume()
{
    AudioListener.volume = volume;       // runs once, then whenever volume changes
}
```

![[Effect]: Apply() runs each time the volume changes](images/react-effect.png)

An effect is code that runs when something it read changes. It's meant for things outside the page: a sound's
volume, a camera, a saved setting. It runs after the page was updated, or before it with `[Effect(EffectKind.Pre)]`.
An effect that reads nothing reactive runs once.

Don't use an effect to compute one value from another. That's what `[Derived]` is for.

## Tick: values somebody else owns

```csharp
[Tick] float timeLeft => Round.TimeLeft;                 // a game system's plain field
[Tick] int fps => Mathf.RoundToInt(1f / Time.smoothDeltaTime);
```

![[Tick]: read 617 times, the page updated 11 times](images/react-tick.png)

Game systems have values that aren't reactive: a timer in a manager, a statistic, `Time.time`. `[Tick]` reads such a
value once per frame and updates the page only when it's different from last time. Round to what you show. A
`[Tick]` that returns `Time.time` changes every frame, while one that returns whole seconds changes once a second.

## Lists

```csharp
public readonly StateList<Quest> quests = new StateList<Quest>();

quests.Add(quest);            // one row appears
quests.RemoveAt(0);           // one row goes
quests.Move(3, 0);            // one row moves (with a keyed {#each})
quests.Sort((a, b) => a.Order.CompareTo(b.Order));
```

![StateList: one item removed, one row gone](images/react-list.png)

`StateList<T>` is a list that tells the page when it changes. With a keyed `{#each quests as quest (quest.Id)}`,
adding, removing or reordering items touches only the rows involved. `StateDictionary<TKey, TValue>` does the same
for a dictionary: `{Stock["Potion"]}` and `{Stock.Count}` follow it.

![StateDictionary: the shop's stock by name](images/react-dict.png)

A list that's replaced as a whole can simply be a `[State]`: `[State] ItemStack[] slots;` and `slots = newArray;`.
An `{#each}` without a key then goes through the rows and updates the ones whose item is a different object.

## Reactive classes: game state outside components

State doesn't have to live in a component. A plain C# class becomes reactive with the same attribute, as long as
it's `partial`:

```csharp
using DevCore.UiEngine.Reactivity;

public partial class PlayerModel
{
    [State] float health = 100;      // you get a property called Health
    [State] int gold;                // ... and Gold

    public void Hurt(float amount) => Health = Mathf.Max(0, Health - amount);
}
```

![One model, two screens: the HUD and the shop both follow player.Gold](images/react-model.png)

Each `[State]` field gets a generated property with the field's name capitalized (`health` becomes `Health`, and
`_gold` or `m_gold` becomes `Gold`).

This is the shape we recommend for a game:

```
game code  --writes-->  the model ([State] fields, StateList)  --read by-->  components
components --call-->    the model's methods
```

- Game code sets `player.Health -= 10`. It never touches an element and doesn't know which screens exist.
- Every component that shows `player.Health` updates: the HUD, a character sheet, a panel in the world. Views that
  know nothing of each other show the same value.
- The UI can be tested without a scene. Make a model, mount a component, set values.

Components get the model through [context](04-Components#context), a prop, or a static.

## When things happen

1. During the frame, game code and event handlers set values.
2. After `LateUpdate`, the `[Tick]` values are read. Then effects marked `Pre` run, then the page updates (text,
   attributes, classes, blocks), then the other effects.

An update that sets another value is handled in the same frame.

## Habits that keep it fast

- Give `[State]` only to values the page shows.
- Use `[Derived]` for anything computed. It's cached, and it filters out changes that wouldn't show anyway.
- Round `[Tick]` and `[Derived]` values to what's displayed.
- Use a keyed `{#each}` for things and an unkeyed one for places. Things move with their rows, places keep theirs.
- Put values that change every frame into typed styles: `style:translate`, `style:scale`, `style:opacity`
  (see the Performance page).
- Write `HP {health}` in the template, not `{"HP " + health}`. The second one builds a string every time.
- Create locale keys once: `static readonly LocaleKey Title = Locale.Key("bag.title")`.

## The classes behind the attributes

The attributes are the usual way in. The classes they stand for can be used directly in code that isn't a
component:

| Class | |
|---|---|
| `Signal<T>` | A reactive value: `Value` (read and tracked, or set), `Peek()` (read without tracking), `Notify()` |
| `Derived<T>` | A cached computed value: `new Derived<int>(() => a.Value + b.Value)` |
| `Effect` | `new Effect(() => ..., EffectKind.Post)`; `Dispose()` stops it |
| `Tick<T>` | A value read every frame |
| `StateList<T>`, `StateDictionary<K, V>` | Reactive collections |
| `Reactive.Untracked()` | `using (Reactive.Untracked()) { ... }`: reads inside don't subscribe |
| `Reactive.Flush()` | Applies pending changes now (useful in tests) |

---

Previous: [Conditions and lists](05-Conditions-and-Lists) | [Contents](Home) | Next: [Game code](07-Game-Code)
