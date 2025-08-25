# Offline edition
Every night an offline edition of Alexandria is created. This is basically just a copy of the latest JSON export, an HTML page, and javascript to present the JSON. This can be run locally or hosted anywhere as this is based on static files. Data is presented interconnected, e.g. a page for a scenario links to the authors, the conventions, and so on.

This file does not include all the scenarios and other files, which at the moment takes up about 40 GB of data.

The Offline edition can be [viewed online](https://loot.alexandria.dk/AlexandriaOffline/).

## Updater script
The nightly offline edition includes a [Windows Powershell updater](https://github.com/AlexandriaDK/alexandria/blob/main/tools/AlexandriaOffline/_updater.ps1). The updater is executed through a [batch shell script](https://github.com/AlexandriaDK/alexandria/blob/main/tools/AlexandriaOffline/UPDATE_WINDOWS.bat), as the Powershell script needs to be run with `-executionpolicy remotesigned` flag set.

The updater has two features:

### Update database
The "Update database" button downloads the latest copy of the nightly JSON dump (about 25 MB).

It also contains an undocumented feature to fetch a live dump: Hold down `CTRL` when the "Update database" button is pressed.

The dump is converted to a javascript function with the JSON content assigned to a variable

### Download files
The "Download files" button downloads every locally missing file from Alexandria. A list is created based on the file tree in the JSON file. Local files are checked to see which (if any) are already downloaded. If any files are missing locally they will be downloaded. A maximum of 100 files are downloaded per click.

## Self updater
The script checks if a newer version of the script is available online and offers to download it, replacing the Powershell script. There is no option to update the HTML or the Javascript, but it would be easy to create a new version of the updater that also checks the HTML and Javascript files - or just also fetches new versions of those files if a new updater is available.

# USB project
In 2023 to celebrate Alexandria's 20 year birthday we produced 200 USB drives with the offline copy of Alexandria, *including* all the downloadable files at that moment. Each of these drives has a 64 GB storage capacity with a very low write speed (about 1 MB/second). With about 35 GB of data it took about 35,000 seconds or about half a day to copy data to a single drive. Fortunately we had geeky friends with a setup with 37 USB ports, making parallel writing possible, and all the drives were updated over a week.

We have distributed most of the drives, primarily at Knudepunkt 2023, Fastaval, and Viking-Con. Besides creating some attention for the project the purpose is also to show that Alexandria isn't and doesn't want to be a gatekeeper of information. If Alexandria crashes, Peter gets eaten by a dragon, or the project for some reason just ends up sucking, people all around the world has their local copies.

It is not recommended to run the update script directly on the USB files due to its low write speed.

* [Alexandria page for the USB project](https://alexandria.dk/en/usb)

# Bugs and caveats
* The downloader does not use a background task for downloading files. This makes the main window unresponsive when downloading files.
* The original version distributed on the Alexandria USB drives did not use `[System.version]` for the version number, creating the risk of 1.10 not being a higher version than 1.9. Due to this reason we changed to naming the version `1.60` plus the date for the update, e.g. `1.6020250514` for an update created at 2025-05-14. We probably need to keep it this way to preserve backwards compatibility.
