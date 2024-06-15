Editing pages on Wikidata is something that anybody can do.
It helps not just our project, but anybody who uses this data for other purposes too!
You can read more about contributing to Wikidata [here](https://www.wikidata.org/wiki/Wikidata:Contribute).
You can edit anonymously, but it is recommended to make an account.

- Add Wikidata pages for items that don't yet have them.
- Improve the labels and descriptions on the Wikidata pages.
- Translate the labels and descriptions to more languages.
- Add social media accounts under the "Identifiers" section.  If a brand or organization has a Facebook or Twitter account, name-suggestion-index can fetch its logo automatically.

> [!TIP]
> 👉 &nbsp; The browsable index at [https://nsi.guide](https://nsi.guide) can show you where the Wikidata information is missing or incomplete.


### Adding properties to Wikidata

If a Wikidata item doesn't have sufficient information, it can be at risk for deletion.  Some useful properties that you can easily add to Wikidata include:

* [Instance Of (P31)](https://www.wikidata.org/wiki/Property:P31) - For example 'organization', 'retail chain', 'business'
* [Official Website (P856)](https://www.wikidata.org/wiki/Property:P856) -  URL to the organization's main web page
* [Location Information URL (P12454)](https://www.wikidata.org/wiki/Property:P12454) -  URL to the organization's locations page
* Social media accounts, such as Facebook, Twitter, Instagram, etc. - Name-suggestion-index uses these social media account properties to fetch the logos that are displayed on presets in the Rapid and iD editors.

<img width="800px" alt="Adding information on Wikidata" src="https://raw.githubusercontent.com/osmlab/name-suggestion-index/main/docs/img/wikidata.gif"/>

When adding an entry for a social media account, it might be worth checking if that account has a "verified badge" which indicates a verified social media account, and if it does, this can be added via the "add qualifier" option, using "has quality" along with either  "verified account" or "verified badge".

<img width="730px" alt="Checking Twitter references in Wikidata" src="https://raw.githubusercontent.com/osmlab/name-suggestion-index/main/docs/img/wikidata-applebees-twitter.png"/>


### Adding references to Wikidata

Wikidata pages without a matching Wikipedia article should have some additional references by independent sources. For our purposes, the easiest one to add is usually something in form of "this shop brand had N shops on some specific date".

<img width="800px" alt="Adding references on Wikidata" src="https://raw.githubusercontent.com/osmlab/name-suggestion-index/main/docs/img/wikidata_references.gif"/>
<!--See https://www.wikidata.org/w/index.php?title=Wikidata:Administrators%27_noticeboard&oldid=941582891#Entries_that_should_be_now_fixed for discussion on Wikidata-->

If adding a general reference, you can use "described at URL" (P973) as a top-level claim.  The ideal would be links to articles in major newspapers that are primarily about the brand in question.  Press releases and articles guest-written by the CEO are not as good.


### Creating Wikidata pages

For minor brands there may be no Wikipedia article and it may be [impossible](https://en.wikipedia.org/wiki/Wikipedia:Notability) to create one. In such cases one may still go to [Wikidata](https://www.wikidata.org) and select "[Create a new item](https://www.wikidata.org/wiki/Special:NewItem)" in menu. For such entries it is mandatory to add external identifiers and references in order to comply with Wikidata's notability policies (see section above with animation showing how it can be done).


### Undeletion of Wikidata pages

Occasionally Wikidata pages may be deleted for various reasons, you can request them to be [undeleted](https://www.wikidata.org/wiki/Wikidata:Guide_to_requests_for_undeletion).
Some possible starting points include:

- Lack of detail. Apologise and add more.
- Notability:
- - If you know the number of POIs, say it. It's hard to argue that a chain with a bunch of physical locations isn't worth having data on.
- - "structural need". This one is harder to argue, there definition of "structural need" is just for Wiki projects. NSI isn't one. But we are open data and share goals. NSI has a complete need for this entry to be restored, without wikidata a brand can't be in NSI.
- Age, this entry was probably brand new by you. It can't reasonably have had multiple editors yet. Also after the next NSI release (weekly) it would have gotten P8253 which has "Wikidata property for an identifier that suggests notability".