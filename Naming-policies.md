# Code of conduct
_tl;dr version: **Don't be a dick**_.

Default code of conduct rules obviously apply for the Alexandria project.  Alexandria is an international project. We don't discriminate against countries, religions (or lack thereof), sexuality, gender identity and so on.

## Archive integrity
We want to preserve the history of the role-playing communities and similar communities. We live on the community's goodwill and acceptance. Information in Alexandria should not be controversial by itself. Having information in Alexandria should not be seen as a recommendation of the works unless explicitly noted. At the moment we don't have reviews or recommendations.

People should feel comfortable with content related to themselves that is available at Alexandria. In general only affected people (e.g. authors, organizers, people mentioned in documents) should be able to demand changes such as removing or replacing scenarios, changing names and similar changes.

## Name policy
People should have their preferred name shown. When people change their name we should consider the nature of the name change. We do not wish to deadname people. We can keep public aliases for old names if people change their name due to marriage/civil unions and similar reasons. If in doubt, ask the person what they prefer.

At the moment we store the deadname internally as a note and non-public alias for several transgender people. This is **always** with their consent and clear knowledge. The reason is that we want to make sure we don't create a new person under the deadname if we are about to enter old material. Having it stored internally helps us prevent this issue. The internal note will not be exported in the API, preventing non-editors from seeing this information.

We might still have material online (PDF's of flyers, old magazines, and so on) where a person's deadname is present. Our experience is that people understand that publicized material is as-is. People who want a name change away from their deadname can be informed about what content we might have stored at Alexandria where we can't change the deadname. We do accept new versions of scenarios where old names have been replaced to preferred names. The nature and purpose of the scenario by itself would still be unchanged, and this is not pose a conflict in our quest for preserving history.

If people do not want to be present in Alexandria at all for any reason we offer to anonymize or pseudonymize them. At first we should offer to pseudonymize, e.g. changing their name to initials, keeping their real name in the database and as an unlisted alias to make sure we don't re-create them again. In other cases we might remove their name completely, even though this could lead to them being re-created when old documents show up and are entered.

## Controversial topics, people, et al.
We do not perform [Damnatio memoriae](https://en.wikipedia.org/wiki/Damnatio_memoriae). We do not remove names from organizer lists, author lists, awards and so on. We might anonymize a person if the person request it themselves.

We have scenarios online with controversial topics and even slurs in the scenario text or outright in the description. At the moment we do not censor content. Ugly parts of our collective history is still part of our history and should be preserved in the documentation for better or worse.

However we do not accept any scenario or description for every purpose. We have no interest hosting outright racist material that has no connection to our history (e.g. someone writing their own Nazi fantasy scenario that no convention or magazine would ever accept can host it on their own server - we don't need it).

At the moment we don't have any structured way of having content warnings. We might want that in the future, also for scenario descriptions with slurs in the presentations. In general we would encourage people to add content warnings in their presentations as needed.

## Countries and languages
We want to make content accessible in several languages for several countries. Where applicable we use ICU's (International Components for Unicode) `intl` libraries to provide the correct name for countries and languages, as well as date and number formatting.

We can proactively change content, such as changing _Hviderusland_ (White Russia) to _Belarus_ for the Danish name for the `by` language code, by overriding the Danish name in the `intl` ICU libraries.

We separate language and countries. We do not use country flags for languages. Some countries share the same language (e.g. German for Germany, Switzerland, Austria, ...), and some countries have several languages (e.g. French and English for Canada, Bokmål and Nynorsk for Norway).

We use [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) for country codes (`dk` for Denmark, `se` for Sweden, ...) and [ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639_language_codes) for language codes (`nb` for Bokmål, `nn` for Nynorsk, `da` for Danish, ...). In rare cases we might want to be flexible.
