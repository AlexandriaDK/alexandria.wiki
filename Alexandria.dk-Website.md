# Alexandria.dk Website
https://alexandria.dk/ is the main website for the Alexandria project. It serves as the presentation as well as the editor for content in the Alexandria database.

The website is currently deployed at a server maintained by Peter Brodersen, hosted by Digital Ocean. It runs using Apache2, PHP and MySQL.

The website does not require any kind of login to access the content. Cookies are also not used (!). This is by design, even if we might lose information about local tracking, inbound links and so forth. Only when logging in are cookies used.

Login is at the moment available through third-part services such as Google and Steam - and sometimes Facebook, when their services and policies are not suddenly out of order. For a user the only purpose of logging in is to [add content directly](https://alexandria.dk/en/create) to Alexandria, and keeping track of played games and visited conventions.

For editors the login allows almost every data page to be updated as well as adding new information.

As a safety mechanism we should have a backup site or [[Offline edition]] available on another server. We do not have that at the moment.