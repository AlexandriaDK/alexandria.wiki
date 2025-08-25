Not all data is stored in the database.

# Files
Files (such as scenarios, convention folders, etc.) are stored in their own directory and domain. The `files` table simply stores the file name. The files are hosted at `download.alexandria.dk`, still on the same server as Alexandria, as files are uploaded through the [[editor|Editor sections]] and moved to the appropriate directory for the download web site.

Files are stored in `/files/(type)/(id)/`. Type can be `conset`, `convent`, `issue`, `scenario`, `system`, and `tag`. The scenario [Spice](https://alexandria.dk/en/data?scenarie=18443) has an id of `18443`, and the file is called `SPICE.PDF`. The resulting URL is therefore:
<https://download.alexandria.dk/files/scenario/18443/SPICE.pdf>

An item can have more than one file. These are all stored in the same folder.

A list of all public files in the `files` table can be retrieved [through the API](https://alexandria.dk/export?dataset=files). One has to construct the full URL path oneself.

# Thumbnails
Games, conventions, convention series, RPG systems, tags and issues can have thumbnails/preview of the front page. These are created at the [[file settings|Editor sections]] at the editor section for a given item by clicking the 📷 icon for an uploaded file. For a PDF file only one page is saved as an image, the first page as default. It is also possible to create a thumbnail from the left or the right part of a page, especially useful when folders are scanned in two pages per page.

The full image is stored in the corresponding folder for the item underneath the `https://alexandria.dk/gfx/` folder along with a smaller thumbnail. The items' folders are:

| Folder | Item |
|--------|------|
| `conset` | Convention series |
| `convent` | Convention |
| `issue` | Magazine issue |
| `scenarie` | Game |
| `system` | RPG system |
| `tag` | Tag |

The file is stored as (id)_l.jpg and (id)_s.jpg for large and small thumbnails. For the previous mentioned scenario Spice (game, id 18443) the thumbnails are located at:
* <https://alexandria.dk/gfx/scenarie/l_18443.jpg> (full)
* <https://alexandria.dk/gfx/scenarie/s_18443.jpg> (small)

These thumbnails are only stored at the web server. There is no connection connecting the database and the file meaning they have to be recreated for a new setup.

We ought to have the thumbnails exportable or otherwise have a reference to which file that was the source for the thumbnail.