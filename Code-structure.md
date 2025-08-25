Alexandria is coded in PHP, both for the web pages and for the cron scripts.

The code has been tested on both Linux and Windows (and probably also macOS now).

# The Basics
Alexandria has been extreeeeemely organically developed since 2000 (!), spanning several versions of PHP, Apache and MySQL. The code is ugly. The code does not conform to any good practice. Do not stare directly into the code.

## File and URL structure

### PHP code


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
