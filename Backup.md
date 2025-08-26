Alexandria is backed up in several ways.

# Server backup
The server runs as a droplet at [DigitalOcean](https://www.digitalocean.com/) which takes a backup of the server once a week. The last four backups are stored at DigitalOcean.

# Local database backup
Every night a mysqldump is run for all tables except `rpgforum_posts` and `filedata` as these are huge and do not need daily backups (filedata, containing all text from PDFs and other downloadable files can easily be reconstructed). These dumps are stored for a month each.

Every month a mysqldump is run for all tables. This monthly backup is stored for a year.

# Cloud backup
The above backup files are also synced to Google Drive ~and Microsoft OneDrive~ using rclone. (OneDrive has not been syncing since April, need to take a closer look)

# Public static backup
A couple of times a month Peter runs the [[Offline updater|Offline-edition]] which fetches the public database dump and public downloadable files. This is also tied to a [publicly readable Google Drive folder](https://drive.google.com/drive/folders/1-Dt3xGT40zbpa7j2y2f1KRC1cwsiW4F2).

More info about mirrors: <https://mirror.alexandria.dk/>