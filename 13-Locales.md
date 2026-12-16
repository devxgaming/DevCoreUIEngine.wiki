# Locales

An app's texts are in locale files, one per language, and are shown by their keys. Changing the locale updates
everything that shows a text, at once.

## The files

```
Assets/DevCoreUIEngine/Locales/
    en.yml      English (the default: what other locales lack is read from it)
    tr.yml      Türkçe
    ar.yml      العربية
```

A file is named by its locale's code (`en`, `tr`, `pt-BR`, `zh-Hans`) and is YAML (`.yml`, `.yaml` or
`.dcue.locale`):

```yaml
# en.yml
menu:
  play: Play
  quit: Quit game
hud:
  gold: "{0} gold"
  tip: |
    Hold the button
    to charge.
```

Nested maps give dotted keys: `menu.play`, `hud.gold`. Texts are plain, in quotes (`"…"` with `\n`, `\"` and Unicode
escapes; `'…'` with `''`), or blocks (`|` keeps the line breaks, `>` joins the lines). Two optional lines describe the
locale: `$name: Kurdî` (its name in a language menu; the common languages have theirs) and `$direction: rtl`
(Arabic, Hebrew, Persian and Urdu are right-to-left without it). Lists and other YAML are reported in the Console
with their line.

The files are compiled with the game (into `Locales.dcue.cs`, beside them): nothing is read at runtime, no Resources
folder is needed, and a locale's texts are made the first time it's shown.

### One folder for the whole game

One language is shown by every app at once, so a game keeps its texts in one shared folder:
`Assets/DevCoreUIEngine/Locales`, or the one **Locales Folder** names in [Engine Settings](03-Engine-Settings#locales).
A new app writes its texts there, and the locale editor opens it first. The starter app that **Create App** makes (from the
Tools menu or the Welcome window) has its texts there in seven languages.

A `Locales` folder inside an app's folder, or inside a folder of components (one with a `devcore-ui.json`), is
compiled too, and the same locale's texts of all of them add up. So a part of the game that brings its own texts can
keep them beside its components. A `Locales` folder anywhere else (in an asset from another maker, say) is left
alone.

## Showing texts

![T("key") in a page and in game code](images/locales-showing.png)

```html
<button>{T("menu.play")}</button>
<span>{T("hud.gold", gold)}</span>
<input placeholder={T("search.hint")}>
```

```csharp
string title = Locale.T("menu.play");                       // game code
static readonly LocaleKey Play = Locale.Key("menu.play");   // keep the key: Locale.T(Play) is the fastest lookup
```

- A key the current locale lacks is read from the fallback locale; a key no locale has shows as the key itself.
- `{T("hud.gold", gold)}` in a template fills `{0}` (or `{0:N0}`) with a number and allocates nothing, however
  often the number changes ("Level {0}", "{0} ml", a price in a sentence). The same goes for a key you kept:
  `{T(Gold, gold)}` with `static readonly LocaleKey Gold = Locale.Key("hud.gold")`. This holds when the text is
  the call alone and its value is a number. A value that's a name (`T("hello", player.Name)`), two values, a call
  inside a larger expression (`{T("hud.gold", gold) + "!"}`) and `T(...)` called from a script all make a string.
- A text that asks for a value it wasn't given (`{1}` with one value) or has a brace left open is shown as it is.

## Plural forms

"1 item, 2 items": languages change a text with the count, and not all in the same way. English has two forms,
Russian four, Arabic six, Japanese one. A text has plural forms when it has texts under it named by the forms:

```yaml
# en.yml                     # ru.yml
items:                       items:
  one: "{0} item"              one: "{0} предмет"       # 1, 21, 31...
  other: "{0} items"           few: "{0} предмета"      # 2-4, 22-24...
                               many: "{0} предметов"    # 0, 5-20, 25-30...
                               other: "{0} предмета"    # 1.5
```

```html
<span>{T("items", count)}</span>      <!-- 1 item · 5 items · 5 предметов -->
```

![One count, four languages, each with its own plural form](images/locales-plural.png)

- The forms are `zero`, `one`, `two`, `few`, `many` and `other`; each language uses some of them, by the rules of
  Unicode CLDR, the same rules a browser's `Intl.PluralRules` uses, for 216 languages. Every language has
  `other`.
- The number is the first argument: `T("gift", gems, name)` picks the form by `gems`.
- A form the locale's file lacks is its `other` form. A text that comes from the fallback locale takes that locale's
  form for the count.
- `Plural("remove", count)` (in game code `Locale.Plural`) gives the form's text as it is, without making a string:
  for texts without a number in them ("Remove this item" / "Remove these items").
- The locale editor lists every form one of the locales needs, and marks a form *missing* only in the locales whose
  language has it.

## Numbers and dates

Values in texts, and formatted values in templates, are written in the current locale's format:

```html
<b>{gold:N0}</b>                        <!-- 12,500 in English · 12.500 in German -->
<span>{T("shop.price", price)}</span>    <!-- price: "{0:N2} coins" → 1,234.50 coins · 1.234,50 Münzen -->
```

```csharp
string text = Locale.Format(1234.5, "N1");        // 1,234.5 · 1.234,5
string day = Locale.Format(DateTime.Now, "d");    // 10/4/2026 · 04.10.2026
```

![The same values in English and German](images/locales-values.png)

The formats are .NET's for the locale's code (`de`, `pt-BR`); a code .NET doesn't know takes its language's.
`Locale.SetCulture("ar", CultureInfo.GetCultureInfo("en"))` gives a locale another culture's formats. A whole number
written without a format (`{count}`) is plain digits in every locale.

## The current locale

```csharp
Locale.Current = "tr";      // everything showing a text updates in this frame
foreach (var locale in Locale.Available) Debug.Log(locale.Code + " " + locale.Name);   // for a language menu
```

`Locale.Current` is reactive, like a component's `[State]`: a template that reads it (`{Locale.Current}`,
`class:rtl={Locale.IsRightToLeft}`) follows it. The component's script then has
`using DevCore.UiEngine.Localization;` (`T(...)` needs no `using`). So a language menu is just a list:

```html
{#each Locale.Available as locale}
    <button class:chosen={locale.Code == Locale.Current} onclick={() => Locale.Current = locale.Code}>
        {locale.Name}
    </button>
{/each}
```

![A settings window switched to Turkish](images/locales-switch.png)

Game code outside the UI can listen to `Locale.Changed`, which is raised after the locale or its texts change.

Which locale a game starts in, and which one fills the gaps, is set in [Engine Settings](03-Engine-Settings#locales):

| Setting | | In code |
|---|---|---|
| **Start Locale** | The locale the game starts in. **Automatic**: the player's system language when the game has it, else the first locale | `Locale.Current` |
| **Fallback Locale** | Texts the current locale lacks are shown in this one. **Automatic**: the first locale (English when there is one) | `Locale.Fallback` |

To keep the player's own choice, save it and set `Locale.Current` from it when the game starts.

The app's page says which locale it shows: `<html lang="ar" dir="rtl">`. So the fonts and line breaks of the
language are used, and a right-to-left locale lays the whole app out from the right. More on scripts, fonts and
right-to-left text is on [Text and languages](12-Text-and-Languages).

![The same settings window in Arabic, laid out from the right](images/locales-rtl.png)

Locales are shared by every app: one current locale for the screen UI and every 3D view.

## What a change costs

Reading a text allocates nothing, so texts cost nothing while the locale stays the same. Switching the locale
updates every text on screen in one frame, without allocating. As a rough guide, a page of 1,000 texts is in the
new language after about 7 ms, most of it laying out and painting the new texts. The first time a locale is shown
takes a little longer: its texts are made and new words are shaped.

## The locale editor

**Tools → DevCore → Locales** shows every key with its text in each locale, side by side. A right-click on a locale
file in the Project window has **Open in DevCore Locale Editor** too.

![The locale editor: 40 keys in seven languages, all complete](images/locale-editor.png)

| | |
|---|---|
| Folder | The `Locales` folder shown; the menu lists every one in the project |
| Cells | Type a text; Enter or leaving the cell takes it. A locale without a text for the key is tinted and says *missing*. A text of several lines is shown on one line (↵ for its breaks) and edited in the panel below. A plural form the locale's language doesn't have says so and isn't counted as missing |
| Search and filter | Keys and texts containing the search; **All keys**, **Missing a text**, **Not used by code**, **Used by code, in no file** |
| **+ Key**, **+ Locale** | A new key after the selected one; a new locale (a new file, named by the code you type) |
| The panel below | The selected key: rename or remove it, edit its texts on several lines, see the files that use it (a click opens one) |
| **Show** | **All** locales, or one beside the default locale (the one translated from). The Live Preview and a running game show the chosen one too |
| **Export**, **Import** | A locale's texts written into a JSON file to translate, and the translated file read back (see [Texts to translate](#texts-to-translate-export-and-import)) |
| **Revert** | Reads the files again: what wasn't saved is dropped |
| **Save** | Writes the changed files (YAML, keys in the default locale's order); Unity then compiles them |

Every change shows at once in the Live Preview and in Play mode, before saving. The status line counts the keys,
each locale's missing texts, the keys no code asks for, and the keys the code asks for (`T("…")`) that no file has.
Saving a locale file in any editor while a Live Preview is open updates the previews too (a key taken out of the
file is gone from the locale as well).

### Texts to translate: Export and Import

**Export** writes the texts a locale is missing into a JSON file. Choose the locale, or **All locales, in one
file**, then where to save it. **Also the translated texts (to check them)**, in the same menu, adds the texts a
locale already has, for a translator to check; **Only the missing texts** goes back. Each text stands beside its
original, the default locale's text, and the file carries its own instructions:

```json
{
  "instructions": "These are the texts of a game's interface, to translate from en (English) into ar (العربية). ...",
  "folder": "Assets/DevCoreUIEngine/Locales",
  "source": "en",
  "locales": { "en": "English", "ar": "العربية" },
  "texts": {
    "menu.quit": { "en": "Quit", "ar": "" },
    "gold": { "en": "{0} gold", "ar": "" },
    "items.two": { "en": "{0} items", "ar": "" }
  }
}
```

Give the file to a translator, or to an AI with the words "Translate this file": the instructions say what to do
(fill in the empty translations, keep what's between braces, write each plural form the language has). Save the
answer as a `.json` file and **Import** it. Words or a ```` ``` ```` fence around the JSON, as a chat answer has
them, are fine.

![Export and Import: one file to translate, and what the import took](images/locales-export.png)

The file names its locales, so an import needs no choice: an Arabic file goes into Arabic whatever **Show** has, and
a locale the folder doesn't have yet is added. A file exported from another `Locales` folder asks first. A
translation whose braces differ from the original's (`{1}` for `{0}`, a brace that closes nothing) isn't taken,
since the game couldn't fill it in. An empty one leaves the text missing, and keys the folder no longer has are
listed. A dialog says what was taken and the Console lists the rest. Imported texts show at once, like typed ones:
**Save** writes them into the files and **Revert** drops them.

## Not included

Ordinal forms ("1st, 2nd") and gender forms. A plural form is chosen from the number's value: `1.0` is 1, though a
text showing it as "1.0" would take another form in some languages.

---

Previous: [Text and languages](12-Text-and-Languages) | [Contents](Home) | Next: [Icons and SVG](14-Icons-and-SVG)
