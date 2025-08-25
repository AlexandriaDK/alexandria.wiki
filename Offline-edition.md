= Offline edition
Every night an offline edition of Alexandria is created. This is basically just a copy of the latest JSON export, an HTML page, and javascript to present the JSON. This can be run locally or hosted anywhere as this is based on static files. Data is presented interconnected, e.g. a page for a scenario links to the authors, the conventions, and so on.

This file does not include all the scenarios and other files, which at the moment takes up about 40 GB of data.

== Updater script
The offline edition includes a Powershell updater. It has two features:

=== Update database
The "Update database" button downloads the latest copy of the nightly JSON dump (about 25 MB).

It also contains an undocumented feature to fetch a live dump: Hold down `CTRL` when the "Update database" button is pressed.

=== Download files
The "Download files" button downloads every locally missing file from Alexandria. A list is created based on the file tree in the JSON file. Local files are checked to see which (if any) are already downloaded. If any files are missing locally they will be downloaded. A maximum of 100 files are downloaded.
