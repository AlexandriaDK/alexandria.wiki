Alexandria is coded in PHP, both for the web pages and for the cron scripts.

The code has been tested on both Linux and Windows (and probably also macOS now).

# The Basics
Alexandria has been extreeeeemely organically developed since 2000 (!), spanning several versions of PHP, Apache and MySQL. The code is ugly. The code does not conform to any good practice. Do not stare directly into the code.

## File and URL structure

### PHP code
Almost all PHP code makes use of the huge [`base.inc.php`](https://github.com/AlexandriaDK/alexandria/blob/main/www/base.inc.php) include file, containing a bunch of internal logic and custom functions. This also sets up Smarty for template functions.

#### Database abstraction library
No database abstraction library is currently used. Only home-made functions is used which internally calls [`mysqli_query()`](https://www.php.net/mysqli_query) directly. The queries need to handle escaping strings themselves. A better model would be to migrate to PHP's own [PDO](https://www.php.net/pdo) or even a third party component such as [ADOdb](https://adodb.org/dokuwiki/doku.php?id=index). Having prepared statements with placeholders instead of constructing the query string itself is much more safe and effective.

### URLs
Every PHP file is directly called, par the file extension (thanks to [.htaccess magic](https://github.com/AlexandriaDK/alexandria/blob/main/www/.htaccess)).

Every URL under Alexandria.dk has a [[two letter language code|Naming-policies#countries-and-languages]] as a prefix, e.g. 
* <https://alexandria.dk/en/about> (About page in English)
* <https://alexandria.dk/da/about> (About page in Danish)
* <https://alexandria.dk/sv/about> (About page in Swedish)

The language code is read by PHP and is used to find the correct translations as well as formatting numbers and dates.

Alexandria's URLs [should never change](https://www.w3.org/Provider/Style/URI) - or, if it is unavoidable, provide a corresponding `301` or `302` redirect.

Some URLs/PHP file names are in Danish. Originally the site was only in Danish. If these files are to be renamed (or end points changed otherwise) there must be set up corresponding redirects to avoid dead links.

For old time's sake a 404 page works as a search/redirect function, allowing to enter <https://alexandria.dk/Arken> to visit the scenario [Arken](https://alexandria.dk/en/data?scenarie=11). Or, at least it ought to, but the feature has stopped working recently ...

## Smarty
PHP uses [Smarty](https://www.smarty.net/) as a template system. However due to legacy code not everything has been ported over to Smarty templates. Some PHP code generates a lot of HTML. This should definitely be migrated to Smarty templates.

## Translations
Translations are utilized with variables fetched from the database.

PHP fetches all of the language strings from the `weblanguages` table from the current language (as defined by the URL) and falls back to English text strings, as these are assumed to always be present. Every string is saved as a Smarty variable with `_` prepended. As an example, the translation with the database label `fp_upcomingevents` is thereby stored as the Smarty variable `_fp_upcomingevents`.

Smarty templates display translation text using e.g. `{$_download|ucfirst}`.
