Alexandria has a helper table called `alias` where translations for items in the database is stored.

As a rule every item has its own name/title/label entered in the original language in its corresponding table:

| table      | column(s) | description |
| ---------- | --------- | ----------- |
| person     | firstname<br>surname | A person's first name(s) and surname(s). Registered in two columns to help sorting |
| game       | title     | Title of a game (LARP, scenario, board game) |
| convention | name      | Name of an individual convention, e.g. "Fastaval - Mad Science" for Fastaval 2017 |
| conset     | name      | Name of a series of connected conventions, e.g. "Fastaval" for all Fastaval conventions |
| gamesystem | name      | Name of a role-playing system, e.g. "Call of Cthulhu", "GURPS", etc. |
| locations  | name      | Name of specific place, e.g. "Valby Kulturhus" |

An item can have one or more aliases stored in the `alias` table. Each alias for an item can have a language code attached to it.

In most database lookups an alias substitution is performed for the item if an alias exists for the current selected language for Alexandria. Otherwise the original label is used.

Example: The scenario White Death is registered under its original Danish name, [Hvid død](https://alexandria.dk/da/data?scenarie=3784). It also has specific aliases in English (White Death) and Swedish (Vit Död):
* When viewing the [English page](https://alexandria.dk/en/data?scenarie=3784) the English title is shown
* When viewing the [Swedish page](https://alexandria.dk/sv/data?scenarie=3784) the Swedish title is shown
* When viewing in any other language (including Danish) the Danish title is shown.

This is consistent among all lists, e.g. the list of an author's scenarios, scenarios recently put up for download, the calendar with con and LARP titles and so on.

The usual way to fetch a name is simply to join the `alias` table and use COALESCE to fetch the alias if it exists, otherwise the original label:

```sql
SELECT game.id, COALESCE(alias.label, game.title) AS title, game.title AS original_title
FROM game
LEFT JOIN alias ON game.id = alias.game_id AND alias.language = [LANG] AND alias.visible = 1
...
```

`[LANG]` shall be substituted for the ISO 639-1 language code, e.g. `'da'` for Danish. This is usually done by the server based on the current URL.