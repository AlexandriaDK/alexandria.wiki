# API
We provide an extremely simple API to download content from Alexandria in a machine readable format (JSON). This includes the Alexandria database content as well as the SQL structure, used by newly installed Alexandria instances to create and populate the database.

The API is available at [https://alexandria.dk/export](https://alexandria.dk/export), e.g. [https://alexandria.dk/en/export?dataset=magazines](https://alexandria.dk/en/export?dataset=magazines) to fetch information about all magazines.

Internal data is not included in the API response. Contact Peter if you need a full dump.

At the moment there is no API for fetching individual records. There ought to be, but there isn't. This should not be hard to implement.

We do not know if anyone uses the API at the moment. If anyone starts using the API we might create a nightly cached version of the JSON database dump, just as we have a [javascript friendly edition](https://loot.alexandria.dk/AlexandriaOffline/data/alexandria_content.js) (40 MB!) of the dump, wrapped in a function and variable assignment.

Possible use cases for the API would probably just be if anyone made an app.