Editing pages on [Wikidata](https://www.wikidata.org/wiki/Wikidata:Main_Page) is something that anybody can do.
It helps not just our project, but anybody who uses this data for other purposes too!
You can read more about contributing to Wikidata [here](https://www.wikidata.org/wiki/Wikidata:Contribute).
You can edit anonymously, but it is recommended to make an account.

How you can help:
- Add Wikidata pages for items that don't yet have them.
- Improve the labels and descriptions on the Wikidata pages.
- Translate the labels and descriptions to more languages.
- Add social media accounts under the "Identifiers" section.  If a brand or organization has a Facebook account, the Name Suggestion Index can fetch its logo automatically.

> [!TIP]
> 👉 &nbsp; The browsable index at [https://nsi.guide](https://nsi.guide) can show you where the Wikidata information is missing or incomplete.

## Editing existing Wikidata pages (items)
### Adding properties

If a Wikidata item doesn't have sufficient information, it can be at risk for deletion.  Some useful properties that you can easily add to Wikidata include:

* [P31: "instance of"](https://www.wikidata.org/wiki/Property:P31) - For example: "organization", "retail chain", "business"
* [P856: "official website"](https://www.wikidata.org/wiki/Property:P856) - URL to the organization's main web page
* [P12454: "location information URL"](https://www.wikidata.org/wiki/Property:P12454) - URL to the organization's locations page. This could be a store location list on a brand's official website, of service locations on an operator's official website, etc.
* Social media accounts, such as Facebook, X (Twitter), Instagram, etc. - Name Suggestion Index uses the Facebook username property to fetch the logos that are displayed on presets in the Rapid and iD editors.
  * [P2002: "X (Twitter) username"](https://www.wikidata.org/wiki/Property:P2002) - don't include `@` symbol
  * [P2013: "Facebook username"](https://www.wikidata.org/wiki/Property:P2013) - everything that follows URL part 'https://www.facebook.com/'

<img width="800px" alt="Adding information on Wikidata" src="https://raw.githubusercontent.com/osmlab/name-suggestion-index/main/docs/img/wikidata.gif"/>

When adding an entry for a social media account, it might be worth checking if that account has a "verified badge" which indicates a verified social media account, and if it does, this can be added via the "add qualifier" option, using "has quality" along with either  "verified account" or "verified badge".

<img width="730px" alt="Checking Twitter references in Wikidata" src="https://raw.githubusercontent.com/osmlab/name-suggestion-index/main/docs/img/wikidata-applebees-twitter.png"/>


### Adding references

Wikidata pages without a matching Wikipedia article should have some additional references by independent sources. For our purposes, the easiest one to add is usually something in form of "this shop brand had N shops on some specific date". (The example below uses [P2670 (has part(s) of the class)](https://www.wikidata.org/wiki/Property:P2670) to store this information; however, after this example was made, a new property - [P8368 (number of branches)](https://www.wikidata.org/wiki/Property:P8368) - was created for this specific purpose.)

<img width="800px" alt="Adding references on Wikidata" src="https://raw.githubusercontent.com/osmlab/name-suggestion-index/main/docs/img/wikidata_references.gif"/>
<!--See https://www.wikidata.org/w/index.php?title=Wikidata:Administrators%27_noticeboard&oldid=941582891#Entries_that_should_be_now_fixed for discussion on Wikidata-->

If adding a general reference, you can use "described at URL" (P973) as a top-level claim.  The ideal reference would be links to articles by major news outlets (newspapers, credible national or local news television networks or stations, credible news websites, etc.) that are primarily about the brand in question.  Press releases and articles guest-written by the CEO are not as good.


### The NSI identifier (P8253)

The [OSM Name Suggestion Index ID](https://www.wikidata.org/wiki/Property:P8253) property links a Wikidata item to its entries in the index. You don't need to add or edit it by hand. A maintainer runs the [[Wikidata sync script|Glossary#wikidata-sync-script]] regularly, which sets these claims to match the index (using each entry's main Wikidata tag, such as `brand:wikidata` for brands): it adds missing identifiers, updates changed ones, and removes ones that are no longer in the index. Manual changes will be overwritten, so to change an identifier, change the index instead.

The script doesn't add a reference to these claims. It used to add "stated in: Name Suggestion Index", but Wikidata editors removed those as redundant on an identifier, so we stopped ([#13076](https://github.com/osmlab/name-suggestion-index/issues/13076)).


## Creating Wikidata pages

For minor brands, there may be no Wikipedia article, and it may be [impossible](https://en.wikipedia.org/wiki/Wikipedia:Notability) to create one. In such cases, one may still go to [Wikidata](https://www.wikidata.org) and select "[Create a new item](https://www.wikidata.org/wiki/Special:NewItem)" in the side menu. For such entries, it is mandatory to add external identifiers and references to comply with Wikidata's notability policies (see section above with animation showing how it can be done).


## Undeletion of Wikidata pages

Occasionally, Wikidata pages may be deleted for various reasons. You can request them to be [undeleted](https://www.wikidata.org/wiki/Wikidata:Guide_to_requests_for_undeletion). Do **_not_** create new Wikidata pages to replace deleted pages; these will be deleted on sight.

Some possible reasons for deletion include:

- Lack of detail: Apologise, and be respectful when requesting undeletion, and add more details and reliable references to the Wikidata page once it has been restored.
- Unclear notability:
  - Since the [OSM Name Suggestion Index ID](https://www.wikidata.org/wiki/Property:P8253) property is an instance of [Wikidata property for an identifier that suggests notability](https://www.wikidata.org/wiki/Q62589316), entries accepted by the Name Suggestion Index have enough notability in Wikidata. Usually, citing that the entry is listed in the Name Suggestion Index is enough in most undeletion requests.
  - If you know the number of POIs, say it. It's hard to argue that a chain with a bunch of physical locations isn't worth having data on.
  - "structural need". This one is harder to argue; their definition of "structural need" is just for Wikimedia Foundation projects (e.g., the various language Wikipedias). NSI isn't one. But we are open data and share goals. NSI has a complete need for this entry to be restored, as without a Wikidata page, a brand/flag/operator/transit network can't be fully integrated into NSI.
- Age: This entry was probably brand new to you. It can't reasonably have had multiple editors yet. As with "lack of detail", kindly request that the page be undeleted and add enough details and reliable references to the Wikidata page once it has been restored to prove that the item is notable enough for Wikidata.