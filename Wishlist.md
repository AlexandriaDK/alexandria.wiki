# Wishlist

This is an updated version of a [Facebook post](https://www.facebook.com/groups/alexandriaeditor/posts/3886094091612044/) by Peter Brodersen from March 22nd 2025 in the [Alexandria's editor group](https://www.facebook.com/groups/alexandriaeditor/) at Facebook:

***
# The future of Alexandria
Headlines like these usually sound ominous, but this is mostly a follow-up on the note I wrote three weeks ago when Alexandria turned 22 years old.

_First and foremost_: Alexandria is definitely still a labour of love. This has never been what worries me. The issue might more be that my energy levels have sunk below my ambitions.

And I need to delegate stuff. Or need to delegate the task of delegating stuff to someone.

I mentioned that my personal to-do list has become more of a wishlist. These are some of the items I have recently thought about. This is not a prioritized list, but mainly just extremely random fragments on different levels; some practical and hands-on and some more organizational and management in nature.

## Regular updates and maintenance
* Volunteers in "charge" of updating different conventions, LARP series and so on. This could be having a person updating The Smoke, another person updating GothCon and so on.
* Volunteers in Facebook groups with announcements such as Globetrotting LARPs to pick up announcements of new projects - as well as digging into the archive for earlier scenarios we are missing. There should be a lot here.
* Take a look at tickets/updates from users on a regular basis. There could be an "Open tickets in the recent month" notification box for editors when logged in.
* Have someone else as a main contact for Alexandria when people want to submit stuff. I'm not always great at replying in a swift manner.
* In general have a visible presence in groups, forums and so on. Mentioning at the announcements that the LARP has been added to Alexandria and so on, spreading the idea and concept of notifying Alexandria when new stuff is created.

## Mentions (Danish: Omtaler)
* A general way of entering and receiving reviews, descriptions, synopses. This includes recommendations, reviews from judges, honorary mentions, user reviews and war stories.
* Featured highlights and remarks from authors, organizers, designers, etc. commenting their own works and events. What was their line of though behind a scenario or convention?
* Curation (lists, recommendations, BoardGameGeek like lists and categories) based on groupings. Scenarios well suited for children, scenarios diving into specific topics, and going into more detail for the individual scenarios.
* As usual I would recommend gathering and collecting about a hundred items for each category (author comments, reviews, curated scenarios) in advance to have critical mass before announcing these feature.
* User reviews would definitely push Alexandria in an area where we risk negative content. Hopefully - or through enforcement of "Don't be a dick" guidelines - this will not tarnish the goodwill of Alexandria.

## Layout
* Make the site god damn mobile friendly! This is on top of my personal prioritized wishlist.
* Incorporation of the Alexandria logo! This is pretty much only visible in preview links at Social Media sites when there is no other picture.
* Better calender overview (hi Jost!) and implementation. Calender feeds.
* Country flags (*not* "language flags") at event overview, calendar, etc.
* Information about expected length of tabletop scenarios and board games to make it easier to find a game with a preferred playing time.
* My friend and awesome web developer, designer and RPG'er [Morten Dk](https://www.facebook.com/groups/1602088646679278/user/632465662/?__cft__[0]=AZX3b94fgAAPD0115_dgNyeocw9uTyptOGcDJY_gC08VbttYhjcGgdyaaO_3VYlgs1tO9dzgQkOaCxGeEVplUZQxao1ascGvlDVZQ25L8nomK3Q6ZjRomhq04K_xD-u9CkDdSuRmOgEH8w16rC09uiAu&__tn__=-]K-R) has more than one time mentioned that he would love to shine the site up. We should take him up on his word.
    I don't think apps are that interesting anymore. Usually they get published by someone with a developer account for different app stores and then get unmaintained. Modern web development should be preferable, even though some people still prefer to go though an app store instead of just bookmarking a web page to their home screen.

## Languages
* Translations into more languages.
* Poland is in the Top 3 of game runs by country. We have a partial Polish translation, but it definitely needs to be polished (sorry) before announced.
* Other languages where English is not common.
* Updates for existing languages (mainly Norwegian Bokmål). Having people on top of different languages' translations.

## More user features
* Bookmarking/star highlighting to find conventions, scenarios and so on easier in overviews, lists, etc.
* User reviews, notes, war stories.
* User configuration (preferred language, etc.)
* Cleanup of the current "Read/GM'ed/Played/Visisted" system, perhaps with more details. More of a "diary"; when did you play a specific scenario? At which convention or at which run?

## Server maintenance, backup, distribution, installation
* Easier installation for own setup. [Thomas Mertz](https://www.facebook.com/groups/1602088646679278/user/100001776517209/?__cft__[0]=AZX3b94fgAAPD0115_dgNyeocw9uTyptOGcDJY_gC08VbttYhjcGgdyaaO_3VYlgs1tO9dzgQkOaCxGeEVplUZQxao1ascGvlDVZQ25L8nomK3Q6ZjRomhq04K_xD-u9CkDdSuRmOgEH8w16rC09uiAu&__tn__=-]K-R) has worked on a Docker edition, but it is not published or maintained actively.
* Switching over to Composer for different PHP libraries during installation.
* Updating the editor system to save every revision, making it easier to check what more specifically has been updated. Right now we only log that a person has updated something at a specific point in time.
* Make sure at least one other person uses backups, the Google Drive share for the content, etc. Even though there are remote backups, scenarios are shared in Google Drive, the code is out there and we have distributed more than 100 USB drives it would be fantastic to know that another person has a backup. Stuff can deteriorate sharply if left behind.
* Check Alexandria.dk mail SPF record. It should already be set up correctly, but when I send mails from peter@alexandria.dk (or replies to mails received at that adress) some mail servers do not like that I reply from Gmail. So apparently something is wrong. Also, perhaps changing the setup if other editors want to write from an alexandria.dk mail address and keep stuff there.

## Revamp the login/single sign-on (SSO):
* Ordinary username/password?
* [Web Authentication API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Authentication_API)?
* Check the SSO services that do not fully work (Facebook, etc.)
* Add Bluesky and other services (such as BoardGameGeek if they ever get OAuth up and running).
* User option to merge logins from different services.
    More generic OAuth 2.0 library. Currently the different login functions are a hack of randomly available code for individual services instead of more standardized OAuth login.

## Speedier web site
* Alexandria is not slow per se, but some pages are sluggish. The convention page seems to waste several seconds in a loop, apparently due to of a PHP Smarty template.
* HTTP/2 Server Push for providing mandatory files (CSS, javascript)
* A lot of stuff could definitely be cached! Both the generated HTML from the template system, and relevant HTTP headers for mentioning latest updates. User icons (read, GMed, played, etc.) should be removed from the serverside generated HTML and added with javascript. This functionality already require javascript requests. The cleanup would make the HTML more generic and cache friendly.

## Celebration
* Alexandria's 25 year celebration is still a couple of years away (2028), but as I am not great at hosting celebrations I would still love to hear ideas about fun stuff to do. No, I am not organizing an Alexandria Con 🙂

All of these random thought might lead to the main topic:
## Organization
* For several of the above topics I have mentioned that we should have "some people" performing different tasks. But I am not that kind of organizing or organized person.
* I still prefer Alexandria to be a project of love from volunteers and not a "hard" bureaucratic organization. But there is a looooong way before we risk stepping into that territory.

As mentioned, the above list is just my personal wishlish. I might have overlooked issues, so feel free to add your own ideas. However the main topic is still that I would love a better structure without making the project feel like your second day job.