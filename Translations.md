Alexandria serves multiple languages, both for web site text descriptions, for names and titles, for descriptions, and for downloadable files.

The language is based on the Alexandria URL. Every URL begins with an ISO 639-1 language code, specifying the page's content language and preferred language. This is the `en` part in e.g. [`https://alexandria.dk/en/privacy`](https://alexandria.dk/en/privacy). The corresponding Danish page is located at [`https://alexandria.dk/da/privacy`](https://alexandria.dk/da/privacy).

Language selection is available at the left side menu (currently showing options for Danish, German, English, Norwegian (Bokmål), and Swedish). These are links back to the current URL, just with the language code replaced.

The HTML header also contains link alternate references, e.g.:<br>
`<link rel="alternate" hreflang="de" href="https://alexandria.dk/de/privacy" />`

At the moment mainly the Danish, English, and Swedish texts are translated completely. German is lacking a bit behind, and so is Norwegian.

Alexandria will use the language code at the current URL to determine website texts as well as aliases for persons, scenarios, etc. and the order of scenario presentations, usually stored as a constant, `LANG`. Presentations for games will be sorted with descriptions in `LANG` first.

Example: The scenario **Hvid Død** (original Danish title) has translations for the title in English and Swedish as well as descriptions in different languages:

* When viewing the [English version](https://alexandria.dk/en/data?scenarie=3784) the title is **White Death** and an English description is shown first
* When viewing the [Swedish version](https://alexandria.dk/sv/data?scenarie=3784) the title is **Vit Död** and a Swedish description is shown first
* When viewing the [Danish version](https://alexandria.dk/da/data?scenarie=3784) the title is **Hvid Død** and the first available description is shown first
  * This is also the result when viewing the [German version](https://alexandria.dk/de/data?scenarie=3784) or any other version where there are no aliases or descriptions in that language

In all cases aliases of the title is shown underneath the title, with the original title shown as bold text.

## [[Website texts]]
The text strings for the web site is stored in the database and accessible through the [[Editor section|Editor sections#translations]].

Every text string is first read in English (which is assumed complete) and then overloaded with the current language. Non-translated strings will therefore show up in English.

More information: [[Website texts]]

## [[Aliases]]
Items in the database can have aliases. Based on the current language (`LANG`) aliases are shown when they are available. This goes pretty much everywhere: not only is the label for the item replaced in the title and header, it is also replaced in lists (e.g. the list of an author's scenarios, the list of recent downloadable scenarios, etc.).

More information: [[Aliases]]