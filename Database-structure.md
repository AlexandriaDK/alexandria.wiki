Alexandria uses a relational database (currently MySQL) with constrains to preserve data integrity.

# Database structure
For users of the Alexandria web site data is mainly *presented* as Persons, Scenarios, Board Games, Conventions, RPG systems, and Magazines. This is only a small part of the complete database structure

## Tables
Some tables have generic purposes (links, trivia, alias, etc.) and can be related to many other tables. These are displayed in **bold**.

Mapping tables are displayed in _italics_.

Some of these tables might not be in the dump and are just remains of Peter's setup during the years.

| Table             | Description |
|-------------------|-------------|
| achievements      | Possible achievements for visitors of the web site |
| actions_log       | Experiment for working with actions (such as asking Alexa about a scenario) |
| **alias**             | **List of aliases for a person, game, convention, etc.** |
| article           | A single article in an issue |
| article_reference | Reference from a single article to a person, game, convention, etc. |
| atl               | Old [Atlantis Scenario Service](https://atlantis.alexandria.dk/) content table |
| award_categories  | Categories for awards, links to convention or tag |
| award_nominee_entities | Relations to persons or games for a single award nomination |
| award_nominees | Nominees and nomination text for a single award category
| awards | Main types of awards for a specific convention or tag (not well implemented) |
| _cgrel_ | _Convention, game, and presentation_ |
| conset | Sets of conventions, e.g. "Fastaval" as a single entry for all Fastaval conventions |
| contributor | Contributor from person table to a specific article |
| convention | Individual convention such as "Fastaval 2024" |
| feedcontent | Text content from imported RSS feeds for search functionality |
| feeds | List of RSS/ATOM feeds which are checked hourly for Blog feed page|
| filedata | Content of individual pages for specific files, using full text indexing |
| filedownloads | Log of every file download since late 2020. Mostly for debugging |
| **files** | **Individual files for download, usually scenarios, issues of magazines, convention programmes** |
| game | Individual game such as a scenario, LARP, or board game |
| game_description | Game description for a game for a specific language |
| gamerun | Individual runs of LARPs with locations and dates |
| gamesystem | RPG systems |
| genre | 9 genres and 4 scenario types. Should be migrated to tags |
| _ggrel_ | _Game and genre_ |
| installation | Installation status for fresh installations |
| issue | Individual issue of magazine |
| **links** | **URLs with descriptions for games, conventions, etc.** |
| live_arrangoer | Old import of external lists of Danish LARP organizers |
| locations | Location table with coordinates used by conventions and game runs |
| log | Log with editor updates of the database |
| loginmap | Map between external sites + site id and users (not person) |
| _lrel_ | _Location and game/convention_ |
| magazine | Individual magazines (physical or e-magazines), e.g. "Playground Magazine" |
| news | News for the front page of Alexandria.dk |
| _pcrel_ | Persons and conventions (for organizer list) |
| person | Individual person, usually connected to games, conventions, articles, etc. |
| _pgrel_ | _Persons, games and title (author, organizer, editor, illustrator, etc._ |
| presentation | Run type for game at convention (e.g. premiere, re-run, cancelled) |
| remotelogin | Obsolete remote login site data |
| review | Test table for metions or reviews |
| reviews| Test table for metions or reviews |
| rpgforum_posts | Archive of posts from old RPGFORUM site |
| searches | Log of user searches 
| tag | Description of individual tags |
| tags | Tags associated with a game |
| title | Type of person association with a game (e.g. author, designer, translator) |
| **trivia** | **Trivia for games, conventions, persons, etc.** |
| updates | User submitted updates for editor review |
| user_achievements | Achievements unlocked by individual logged in users |
| userlog | Users' own log of played games and visited conventions |
| users | Users (including editors) at Alexandria web site |
| weblanguages | Page texts in different languages |

## Relation overview (ERD)
Gaze into the mountains of madness!

<a href="https://github.com/user-attachments/assets/2c36a92d-83e0-4f35-8248-440d8ba164af">
<img width="842" height="624" alt="alexandria_erd" src="https://github.com/user-attachments/assets/2c36a92d-83e0-4f35-8248-440d8ba164af" />
</a>

# MySQL specific features
We allow "invalid" dates such as `2012-00-00` to be stored. This is to expand the `DATE` data type in MySQL to allow partial dates where we only know the year or the year and month.

We run `SET sql_mode = ''` in the connection to allow these dates. We should probably instead explicit use [ALLOW_INVALID_DATES](https://dev.mysql.com/doc/refman/8.4/en/sql-mode.html#sqlmode_allow_invalid_dates). However due to extremely old SQL code we might run into issues with [ONLY_FULL_GROUP_BY](https://dev.mysql.com/doc/refman/8.4/en/sql-mode.html#sqlmode_only_full_group_by) as well, as some queries do not include every field in the `GROUP BY` statement.

We use [MySQL spatial types](https://dev.mysql.com/doc/refman/8.4/en/spatial-types.html) for storing coordinates for locations. These are mainly compatible with the OGC specification. At the moment we do not use other functions besides `ST_X()`, `ST_Y()` and `ST_GeomFromText()`. No spatial optimization or spatial specific requests are used, and the coordinates could just as well be stored as simple strings. However, being a geodata geek Peter wanted to implement it accordingly.