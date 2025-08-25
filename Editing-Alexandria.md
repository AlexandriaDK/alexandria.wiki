Alexandria has a public section (viewable for everybody) and an editor section (viewable only for editors).

The editor section for Alexandria is accessed at <https://alexandria.dk/adm/> (_Hotkey+A_) when logged in. Furthermore when logged in as an editor there is an "Edit data" (_Hotkey+R_) link at the bottom for every content page such as a specific game, person, etc.

An editor can add, update and delete every person, game, congress, texts, etc. It gives freedom under responsibility.

For a more in-depth description of the individual editor pages check out [[Editor sections]].

# The Basics
* Most informations are connected at the game page. This is where you connect persons and conventions for a scenario. The scenario will also be displayed at the public section for connected persons and conventions
* You can create new persons directly at the game page if they do not already exist. Conventions must be created in advance if they are to be connected to a game. Don't worry if you have added a game, but are missing people and conventions. You can always save, and later on edit the game again and connect the new items.
* You must save a game, before you can add genres, links, trivia, aliases, runs, files, etc.
* Upload of files is a two step process: At the Edit Files part you must first upload the file (button at the bottom of the page). Afterwards you have to click the file name, add a description, optionally add a language code, and click "Create"
* Do you want to help, but don't know what to do? Check out [the public to-do page](https://alexandria.dk/en/todo).

# Hints
* If you need to enter a lot of scenarios for the same convention you can click "Use con as default con" when viewing a convention page in the editor section. Now the convention will be at the top at the convention list on the game page.
* Don't be afraid to edit. There are performed nightly backups. And don't be afraid to mention if you have made a mistake
* You can't delete all of a scenario, convention or person by mistake. Games can only be deleted if there are no connections to it at all (persons, conventions, trivia, etc.). The same goes for persons and conventions.
* When you are at a page in the editor section you can visit the public section for the item by pressing Hotkey+Q (_Q_ as in _Quit_).

# What is not possible
* View the exact content of earlier versions of a page (besides viewing the log to see who edited the page)
* Totally delete files you have uploaded. You can remove the connection to the game/congress so the file will not be presented for download. However it will still be present on the server and might be found by Google or other search engines. Drop a note to an administrator if you need to completely remove a file.
* Remove a con series completely, even if it's empty.

# Advanced features

* You can create links in descriptions and trivia text boxes with [[Alexandria markup]]. It resembles Wikipedia formatting, but only slightly. The simple version is to write e.g. `[[[Peter Brodersen]]]` with three brackets, which links to a search for "Peter Brodersen". If you want to link directly, the code would be `[[[x#|any text]]]` where "x" is the code for the data type (p=person, g=game, c=convention, cx=cancelled convention, cs=con series, sys=RPG system, t=tag), and og # is the id for the convention, etc. For Fastaval 2015 the code would be: `[[[c329|Visit Fastaval 2015]]]`.
* Do you code? The code is [available at Github](https://github.com/AlexandriaDK/alexandria/)
* Do you love data? Besides the code the data is [available as JSON export](https://alexandria.dk/en/export). Internal notes are removed from the export.