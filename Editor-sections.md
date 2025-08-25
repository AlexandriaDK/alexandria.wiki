The [editor section](https://alexandria.dk/adm/) of the web site has different parts where an editor can create, edit or delete items.

# Editor sections
Some sections share the same sub-sections, such as adding links, aliases, trivia, files, etc. to the current item.

## Info
Description of different sections, as well as list of active editors

## Person
First name and surname for a person.

Names are unique. Add IMDb style (II), (III), etc. to the name (e.g. `Bo Thomasen (II)`) if the name is already in use. This constraint might be removed in the future as it is not strictly needed.

Internal note is useful for mentioning that the person is not the same as a similar sounding person. Also for mentioning if a person does not want to be present in Alexandria.

We also store a possible deadname here with a description of our contact with the person. A deadname should also be added as an alias, but NOT as a visible alias. Having the deadname as an alias helps when entering a new game. If an alias is entered (e.g. the deadname) the person still shows up, preventing re-creating the person under the deadname.

Internal notes (as well as deadnames not marked as "Visisble") are not exported and therefore not visible for ordinary users.

Pseudonyms are not persons. Add them as aliases instead.

Groups of people are not persons as well. Create a tag linking to the people, or create the name as an alias for every member of the group. 

Date of birth and date of death should only be used if the information is publicly available. We mainly use it for deceased persons.

## Game
A game is a single, public known, time limited game. This includes regular con scenarios, LARPs, and designer board game.

**Title**: If the game has no title and is only known in the programme by the RPG system it is advised to create a title based on the system and add a corresponding event, e.g. "AD&D (Fastaval 1990)". This suffix can also be useful if multiple different scenarios happen to have the same title, but this is not necessary.

**Description**: If possible the original description of the game. Several descriptions can be added by pressing the [+] link. Add the language code (e.g. "sv") or the language code and a location pointer if several different descriptions have been publicised (e.g. "sv (GothCon 89)"). Every language serves as its own tab. Double click on the tab to change the language code.
If the task of transcribing the description is too cumbersome simply type a couple of lines (for ease of recognition) and add ".." to the end to mark that the description is not final. 

**Internal note**: E.g. details about file distribution rights for a scenario by the author. Also other stuff that could be useful in the future in an expansion of Alexandria's model (e.g. cost of participating in the game, expected game length). Add your initials if you have questions or answers. 

**Participants**: An integer or a range of GMs and players. E.g. type 4-6 for 4 to 6 players. You can add more details as well.

**Board game?**: Is this a board game? If in doubt ask the author of their view of their own work.
**RPG System**: The RPG system the scenario was originally designed for. This list is derived from the [RPG System](https://alexandria.dk/en/adm/#rpgsystem) section. You can add a note here e.g. "2nd edition", "Forgotten Realms" and so on. If the RPG system is unknown you can add the custom system name as a note.

**By**: People who have created the game. Type in the name of the person (with the help of autocomplete), select the role (e.g. author, illustrator) and add a possible note (e.g. "Character design"). Add another row by clicking the ➕sign). A single person should be noted several times if they have more than one role connected to the game. Remove a person from the list by pressing the 🗑️ icon. If the background of a name of a person is not green the person is not found in the current list of persons in Alexandria. Press the 👤 icon to dynamically add the person.

You can add an optional organizer such as a group name (e.g. "TRC - Taastrup Roleplaying Club") or other moniker the authors and organizers are known as.

**Con**: The conventions the game has been played at. The current connected conventions are listed at the left side. At the right side all conventions in Alexandrias are listed. Connect a convention by selecting it at the right side and press the appropriate button to add it to the left side. Similarly select a convention at the left side and click "Remove" to remove it.

Also: Tags, genres, runs ...

## Con
A convention (con) is a planned open event with a focus on gaming or related activity (e.g. Cosplay). This includes most events spanning several days, but not individual LARPs. 

**Name**: Name of the con without the year. More cons can have the same name, e.g. "Fastaval".

**Year**: Four digit year for the time of the event.

**Start date, End date**: Exact date for the start and end of the con if known.

**Location**: Name of location of the place including name of town, e.g. "Katrinebjergskolen, Århus". After saving a Map link will appear to connect the event to a known location.

**Country code**: Two letter ISO country code for the location of the con, e.g. `se` for Sweden.

**Description**: Various objective information about the event, e.g. guests of honor, pricing, major events at the con. Usually taken from their own folder or web site.

**Internal note**: Stuff that could be useful in the future in an expansion of Alexandria's model (e.g. cost).

**Con series**: The series this con is connected to. Default is Other, a catch-all for cons not part of any series.

**Data validity**: Status for collection and entering data for the convention. Some selections will have the con show up on the [public to-do](https://alexandria.dk/en/todo) page.

**Cancelled?**: Whether the convention was cancelled. The details about the cancellation should be written under the description or as a trivia.

## Con series
A con series is a list of of cons that are connected to each other by the same organizing group or are clearly sequels to each other.

**Name**: The generic name for all cons in this series, usually based on a running name (e.g. ARCON) or the organizing group (e.g. "Con II Crew").

**Description**: Any objective information of the con series as a whole.

**Internal note**: Any internal information of the con series as a whole.

**Country code**: Two letter ISO country code for the location of the con, e.g. `dk` for Denmark. Any convention under this con series without a country code present will default to this country. This makes it easier to have all the conventions for a single con series located in the same country.

## RPG System
An RPG system is an indepent role-playing system. A single RPG system usually contains variations such as editions within itself. These specifications will usually be added for the simple game. If a large amount of scenarios are written in specific variations (e.g. AD&D vs. Dungeons & Dragons 5th Editions) it makes sense to have separate entries for the two editions.

**Name**: The generic name for the system.

**Description**: Any objective information of the system as a whole such as authors, distributors, releases, dates, expansions, and so on.

## Tag
A tag is a keyword (one or several words) that can be attached to one or several games. This is useful for scenarios with sequels, organizer groups, themes, time periods and so on. Tags can exist without any games connected to it as a form of article of a topic.

Fields:
**Tag**: The tag keyword

**Description**: Any useful information about the tag. This can be like an article by itself.

## Magazine
A magazine is a series of issues under the same brand, organization or name. It should somewhat be related to role-playing, board gaming or gaming culture otherwise.

A magazine can be originally a physical magazine or an e-magazine (including newsletters, fanzines, etc.)

Click the "_x_ issues" link underneath a magazine to view the individual issues.

### Issues
An issue is a publication of a single issue for a magazine. The release date is simply sorting key. The date does not have to exact.

Click the "_x_ entries" underneath an issue to view the individual articles.

#### Entries
Every individual entry (usually articles) for a magazine).

Leave the title and page blank to add a colophone section.

"Reference to existing entry" should be any topic in the database that the article mentions, e.g. interview with a person, reference to a new RPG system, review of a convention, etc. This makes it possible to find the article underneath a person, scenario, convention, etc.

"Copy of existing game" is to link to an individual scenario page, if the scenario was published in the issue of the magazine.

## Locations
Locations are somewhat exact places in the world. Game runs (such as individual LARP runs) and conventions can be connected to locations, thereby allowing us to show every event that has taken place at a location.

**Name**: The most popular name for the place. It can be in a local language, but you should add aliases if the place is known under different names (or if it has changed name over the time)

**Address**: Full address, including zip code and city, excluding the country

**City**: Closest city/town. It might be the same as included in the address.

**Country code**: Two letter ISO country code for the location

**Coordinate**: Latitude, Longitude. You can search the map and click the map to update the coordinate.

**Note**: Stuff such as a URL or other relevant notes.

You can also add connections to conventions and game runs here (as well as adding the location at those editor pages as well)

## News
News for the Alexandria.dk front page. Short news posts in English only. HTML as well as [[Alexandria markup]] is allowed.

When adding a news item the front page is updated as well as Alexandria's [RSS feed](https://alexandria.dk/rss.php).

## RPGFORUM
RPGFORUM was an old popular Danish web forum where many persons in the Danish role-playing community were active. The archive spans from 2001 to 2011 (when the forum closed) and is mainly a tool to search for old posts as loads of Danish activities were documented there.

## Reviews
Unused section. As noted at the [[Wishlist|Wishlist#mentions-danish-omtaler]] we would like to have mentions of games, conventions, and so on. This implementation is probably not the one we are moving forward with, so leave the section alone.

## Translations
Translations for the Alexandria web site.

Loads of pages use text strings as articles or as simple terms (e.g. "scenario", "game"). At the moment Alexandria is available in Danish, English, Swedish, German, and Norwegian (although the latter two could need some translations).

The text is parsed using `printf` syntax, allowing for expressions such as %s to substitute text, and allowing more advanced expressions such as %1$s to specifically refer to the first argument. 

## Log
List of recent edits by editors.

## Tickets
User submissions with updates. We should check these regularly and have a better spam filter.

## Checkup
Check the consistency and outliers for the data in the database such as persons without connections to anything, possible wrong language/country codes (e.g. `sv` for Sweden, but `sv` is the country code for El Salvador), etc.

## Feeds
Blog feeds to be fetched hourly. These are shown at the [public blog page](https://alexandria.dk/en/feeds). There is also an [RSS meta feed](https://alexandria.dk/en/feedrss) that includes every blog.

The owner should include the name of the blog publisher (can be any text) and underneath an optional ID if the person exists at Alexandria.

# Administrator sections
Some sections are only available to administrators of Alexandria.

## Achievements
List of all possible achievements. These are awarded to logged in users (also non-editors) at the Alexandria web page.

Every achievement label is visible at the [My Overview](https://alexandria.dk/en/myhistory) page. The description is only shown when the achievement is unlocked.

Achievements are individually implemented directly in the PHP code of the web page.

## Users
List of users that have logged into Alexandria.

Check "Editor" and submit to allow a user to become an editor and edit content at Alexandria and access the Editor section. The user will need to login again to get his new privileges.

This should probably be changed to be checked for every request instead of just storing it in the session variables.

## Markup
Update simple markup with direct links. Checks all descriptions for trivia, tags, game descriptions, conventions and RPG systems for internal links that could be more direct, e.g. updating `[[[Peter Brodersen]]]` to `[[[p1|Peter Brodersen]]]`, linking directly and having the correct CSS style instead of just performing a search.

## Debug
Some debug variables. Mainly just the current session data.

# Shared sections
As mentioned, some sections share the same sub-sections.

## Links

## Trivia

## Alias

## Files

