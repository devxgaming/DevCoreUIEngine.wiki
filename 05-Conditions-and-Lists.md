# Conditions and lists

Most of a game's UI follows its state: a panel is open or it isn't, a slot holds a sword or a potion, the quest
log grows, the chat never stops. In the markup you say that with blocks: `{#if}`, `{#switch}`, `{#each}`,
`{#virtual}` and `{#key}`. Each one touches only what changed: when a condition flips, the branch that holds
now is shown, and when an item joins a list, one row is added.

This page goes through every block with examples, and ends with what each one costs.

## Showing one thing or another: `{#if}`

![An {#if} with {:else if} and {:else}: a health display](images/blocks-if.png)

```html
<script lang="cs">
    [Prop] public int Health = 100;
    [State] bool shieldUp;
</script>

{#if Health <= 0}
    <p class="dead">Defeated</p>
{:else if Health < 20}
    <p class="low">Low health: {Health}</p>
{:else}
    <p>{Health}</p>
{/if}

{#if shieldUp}
    <Icon id="mdi:shield" class="shield" />
{/if}
```

The condition is any C# expression of the component: a `[State]` field, a prop, a `[Derived]` value, a method call.
When what it reads changes, the condition is read again and the page follows.

- Only the branch that holds exists. The others aren't hidden, they aren't there: CSS rules and `QuerySelector`
  don't see them, and a component inside them doesn't exist either.
- When the condition changes, the branch that holds now is built and the one before is taken away. A component in
  it is destroyed (its `OnDestroy` runs) and starts fresh the next time.
- `{:else if}` can be written as often as you need, and `{:else}` is optional. Blocks nest inside each other, and
  inside lists.

## One of several: `{#switch}`

When one value decides between several things, `{#switch}` reads better than a chain of `{:else if}`:

![A {#switch} picks a slot's icon by the item's kind](images/blocks-switch.png)

```html
{#switch item.Kind}
    {:case ItemKind.Weapon}<Icon id="mdi:sword" />
    {:case ItemKind.Potion or ItemKind.Food}<Icon id="mdi:bottle-tonic" />
    {:case > ItemKind.Quest}<Icon id="mdi:star" />
    {:default}<Icon id="mdi:help" />
{/switch}
```

It shows the case its value has, and `{:default}` when no case has it (or nothing, without a default). What stands
after `case` is what C# accepts in a switch: a constant (`ItemKind.Weapon`, `3`, `"fire"`), several joined with
`or`, or a comparison (`> 6`). The cases are tried from the top.

## Keeping what was shown: `keep`

A plain `{#if}` or `{#switch}` builds what it shows each time its condition or its case changes. That's right for
something shown once in a while: a game-over screen, a tutorial tip. For things that flip all the time, write
`keep` after the value in parentheses:

```html
<!-- The bag opens and closes with a key: built the first time, kept after that. -->
{#if (bagOpen) keep}
    <Bag />
{/if}

<!-- A hotbar slot whose item changes all the time: each icon is built once. -->
{#switch (slot.Kind) keep}
    {:case ItemKind.Weapon}<Icon id="mdi:sword" />
    {:case ItemKind.Potion}<Icon id="mdi:bottle-tonic" />
    {:default}<Icon id="mdi:help" />
{/switch}

<!-- Tabs: each one is built when it's first opened, then switching is free. -->
{#switch (tab) keep}
    {:case Tab.Stats}<Stats />
    {:case Tab.Skills}<Skills />
    {:case Tab.Quests}<QuestLog />
{/switch}
```

What was shown is put aside as it is, out of the page, and shown again when its turn comes: nothing is built and
nothing is allocated. A component in it keeps its state: its `[State]` fields, what was typed in its search box.
While it's away it keeps following its values, so it's up to date the moment it comes back. It costs
its memory for as long as the block is there.

`keep` comes after a value in parentheses: `{#if (open) keep}`. Written without them, `{#if keep}` is a condition
that reads a variable named `keep`.

![Opening the bag four times: built once with keep, four times without](images/blocks-keep.png)

### Three ways to show and hide

| | `{#if open}` | `{#if (open) keep}` | A class with `display: none` |
|---|---|---|---|
| While hidden | Not there, no memory | Put aside, out of the page | In the page, hidden by CSS |
| Shown again | Built again | Nothing built | Nothing built |
| A component inside | Starts fresh | Keeps its state | Keeps its state |
| CSS and `QuerySelector` while hidden | Don't find it | Don't find it | Find it |
| Best for | What shows once or seldom | Panels, tabs, icons that flip often | Whole screens of an app |

## Lists: `{#each}`

```html
<script lang="cs">
    // A list that tells the page what changed: adding a quest adds one row, removing one removes one row.
    [Prop] public StateList<Quest> Quests;
    [State] Quest tracked;

    void Track(Quest quest) => tracked = quest;
</script>

<ul class="quests">
    {#each Quests as quest, i (quest.Id)}
        <li class:done={quest.IsDone} class:tracked={quest == tracked} onclick={() => Track(quest)}>
            {i + 1}. {quest.Title} <small>{quest.Progress}/{quest.Goal}</small>
        </li>
    {:else}
        <li class="empty">No quests yet. Talk to the villagers.</li>
    {/each}
</ul>
```

A list can be a `StateList<T>` (the page follows each item added, removed or moved), or an array or any
`IReadOnlyList<T>` held in a `[State]` field (the page follows when the field gets another list). Inside the block
`quest` and `i` are live: a handler like `onclick={() => Track(quest)}` always sees the row's current item.

`{:else}` is what shows while the list is empty.

![A keyed {#each}: the quest log](images/blocks-each.png)

### Keys: things or places

The part in parentheses is the key. It says what a row stands for.

- **With a key, a row belongs to its item.** When items are added, removed or sorted, the rows move with them and
  none is built again. Use it for things: quests, players, messages, items in a shop.
- **Without a key, a row belongs to its place.** Row *i* shows item *i*, and when the list changes the rows stay
  where they are and show their new items. Use it for places: the slots of an inventory, the cells of a grid.

![Without a key: eight slots, each showing the item at its place](images/blocks-places.png)

```html
<!-- Places: 24 slots. A slot stays where it is, whatever it holds. -->
<div class="bag">
    {#each slots as slot, i}
        <div class="slot" class:empty={slot.IsEmpty}>{slot.Label}</div>
    {/each}
</div>
```

### Rows that are used again: `reuse`

In a keyed list a row is destroyed when its item leaves, and an item that arrives gets a row built for it. For a
list whose items come and go all the time (a chat, a kill feed, notices, a shop filtered as you type), write
`reuse` after the key:

```html
{#each lines as line (line.Id) reuse}
    <p class:own={line.Mine}><b>{line.Who}</b> {line.Text}</p>
{/each}
```

![A chat with reuse: 29 messages so far, 8 rows ever built](images/blocks-reuse.png)

A row whose item left is kept and given to the next item that arrives: its texts, classes and attributes are
written for that item, and nothing is built. Rows whose items stay are untouched and move with them. A chat that
runs all evening builds its rows once, for its first screenful.

- Whatever a row holds that doesn't come from its item stays in it for the next one: text typed into a field of the
  row, or the state of a component inside it (a `[State]` field the item doesn't set). So use `reuse` for rows that
  only show their item.
- The block keeps aside no more rows than it has shown at once.
- Inside a row that's used again, every `{#if}` and `{#switch}` keeps what it showed, as with `keep`, and every list
  keeps its rows, as with `reuse`, also in the components the row uses. You don't write either word there. Only
  `{#key}` builds its content each time, which is what it's for.

## Long lists: `{#virtual}`

A leaderboard of ten thousand players, a long inventory, a chat history: `{#virtual}` makes elements only for the
rows on screen.

```html
<div class="board">   <!-- the box needs a height and overflow: auto -->
    {#virtual players as player, i (30)}
        <div class="row">{i + 1}. {player.Name} <b>{player.Score}</b></div>
    {/virtual}
</div>

<style>
    .board { height: 420px; overflow: auto; }
    .row { height: 30px; }
</style>
```

![A leaderboard of 10,000 players: 19 rows exist](images/blocks-virtual.png)

The number in parentheses is the height of a row in CSS pixels, the same for every row. Scrolling gives the row that
leaves the view the item that comes in, and its rows are used again like those of a list with `reuse`: once every
row has shown what the items ask for, scrolling builds nothing and allocates nothing, however long the list. Ten
thousand rows scrolled every frame cost the engine about 0.11 ms.

A virtual list follows a `StateList<T>` the game adds to or takes from, which makes it right for a chat or a log:

```html
<script lang="cs">
    using DevCore.UiEngine.Reactivity;

    // The game writes here: Lines.Add(line) shows the new line at once.
    public readonly StateList<string> Lines = new StateList<string>();
</script>

<div class="log">   <!-- a height and overflow: auto -->
    {#virtual Lines as line, i (24)}<div class="row">{line}</div>{/virtual}
</div>
```

`Lines.Add(line)` shows the new line, and `Lines.RemoveAt(0)` (a log kept to a number of lines) moves every row up
one. Only the rows whose item changed run again, and a line added below the view builds nothing until it's scrolled
to. A plain `List<T>` is followed when the field gets a new list.

## Starting again: `{#key}`

`{#key}` builds its content again whenever its value changes. Use it to play an animation again:

```html
{#key gold}
    <span class="gold pop">{gold}</span>
{/key}

<style>
    .pop { animation: pop 0.3s ease-out; }
    @keyframes pop { from { scale: 1.4; color: white; } }
</style>
```

![{#key gold}: the purse pops on every change](images/blocks-key.png)

Each time the gold changes the number pops. It's built on every change, so keep it for events (a reward, a level
up), not for a value that changes every frame.

## A value for the block: `{@const}`

`{@const}` names a value inside a block, worked out for each row:

```html
{#each cart as line (line.Id)}
    {@const total = line.Price * line.Count}
    <div class="line" class:costly={total > 500}>{line.Name} x{line.Count}: {total} gold</div>
{/each}
```

## Tables

A table is read as a browser reads it: rows written straight inside `<table>`, also the rows an `{#each}` or an
`{#if}` makes, are put in a `<tbody>`. So `tbody` rules reach them, and a table copied from a web page looks the
same. It also means `table > tr` matches nothing, as in a browser: write `table tr` or `tbody > tr`.

```html
<table class="scores">
    <tr><th>Player</th><th>Score</th></tr>
    {#each players as p (p.Id)}
        <tr><td>{p.Name}</td><td>{p.Score}</td></tr>
    {/each}
</table>
```

## What each one costs

| | Building | Showing again | Every frame |
|---|---|---|---|
| `{#if}`, `{#switch}` | The branch that holds | Built again (a small icon is about 10 KB) | Nothing |
| The same with `keep` | Each branch the first time it shows | Nothing built, nothing allocated | Nothing |
| `{#each}` with a key | One row for each item that arrives | Rows move, none built | Nothing |
| `{#each}` with `reuse` | Rows for the most shown at once | Rows given to new items, none built | Nothing |
| `{#virtual}` | The rows on screen | Rows given to the items scrolled in | Nothing |
| `{#key}` | Its content, on every change of its value | Built again | Nothing |

None of them costs anything in a frame where nothing they read changes. What a frame costs when something does
change is on the Performance page.

---

Previous: [Components](04-Components) | [Contents](Home) | Next: [Reactivity](06-Reactivity)
