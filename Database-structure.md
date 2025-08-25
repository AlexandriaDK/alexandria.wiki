Alexandria uses a relational database (currently MySQL) with constrains to preserve data integrity.

# Database structure
For users of the Alexandria web site data is mainly *presented* as Persons, Scenarios, Board Games, Conventions, and Magazines. This is only a small part of the complete database structure

## Relation overview (ERD)
:TODO: entity relationship diagram image

## Tables
Some tables have generic purposes (links, trivia, alias, etc.) and can be related to many other tables.

Some of these tables might not be in the dump and are just remains of Peter's setup during the years.

| Table             | Description |
|-------------------|-------------|
| achievements      | Possible achievements for visitors of the web site |
| actions_log       | Experiment for working with actions (such as asking Alexa about a scenario) |
| alias             | List of aliases for a person, game, convention, etc. |
| article           | A single article in an issue |
| article_reference | Reference from a single article to a person, game, convention, etc. |
| atl               | Old [Atlantis Scenario Service](https://atlantis.alexandria.dk/) content table |
| award_categories  | Categories for awards, links to convention or tag |
| award_nominee_entities | Relations to persons or games for a single award nomination |
| award_nominees | Nominees and nomination text for a single award category

...
awards
cgrel
conset
contributor
convention
feedcontent
feeds
filedata
filedownloads
files
game
game_description
gamerun
gamesystem
genre
ggrel
installation
issue
links
live_arrangoer
locations
log
loginmap
lrel
magazine
news
pcrel
person
pgrel
presentation
remotelogin
review
reviews
rpgforum_posts
searches
tag
tags
title
trivia
updates
user_achievements
userlog
users
weblanguages


# MySQL specific features
We allow "invalid" dates such as `2012-00-00` to be stored. This is to expand the `DATE` data type in MySQL to allow partial dates where we only know the year or the year and month.

We run `SET sql_mode = ''` in the connection to allow these dates. We should probably instead explicit use [ALLOW_INVALID_DATES](https://dev.mysql.com/doc/refman/8.4/en/sql-mode.html#sqlmode_allow_invalid_dates). However due to extremely old SQL code we might run into issues with [ONLY_FULL_GROUP_BY](https://dev.mysql.com/doc/refman/8.4/en/sql-mode.html#sqlmode_only_full_group_by) as well, as some queries do not include every field in the `GROUP BY` statement.

We use [MySQL spatial types](https://dev.mysql.com/doc/refman/8.4/en/spatial-types.html) for storing coordinates for locations. These are mainly compatible with the OGC specification. At the moment we do not use other functions besides `ST_X()`, `ST_Y()` and `ST_GeomFromText()`. No spatial optimization or spatial specific requests are used, and the coordinates could just as well be stored as simple strings. However, being a geodata geek Peter wanted to implement it accordingly.