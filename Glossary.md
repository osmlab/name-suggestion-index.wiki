A glossary of common words and phrases used in this wiki and in issues, pull requests, and discussions relating to the Name Suggestion Index (NSI).

## Terms for internal topics
### Build script
_Also known as:_ `bun run build`

The NSI is built by the script file [build_json.ts](https://github.com/osmlab/name-suggestion-index/blob/main/scripts/build_json.ts). This script is run by executing `bun run build` in a terminal window (command prompt) with a copy of the NSI repository as the current directory.

_Main wiki page:_ [[Info for Maintainers#building-the-index]]

### locationSet
A [geofence](https://en.wikipedia.org/wiki/Geo-fence) outlining the area or areas in which an entity operates.

_Main wiki page:_ [[Item Property Reference#locationset]]

### Wikidata sync script
_Also known as:_ `bun run wikidata`

The script used to keep the NSI in sync with [[Wikidata|Glossary#wikidata]]. It lives in [wikidata.ts](https://github.com/osmlab/name-suggestion-index/blob/main/scripts/wikidata.ts).

_Main wiki page:_ [[Info for Maintainers#syncing-with-wikidata]]

## Terms for external topics
### Wikidata
[Wikidata.org](https://www.wikidata.org/wiki/Wikidata:Main_Page), a free and open knowledge base operated by the Wikimedia Foundation.

_Main wiki page:_ [[Adding Wikidata Tags]]

### Wikidata ID
_Also known as:_ QID, Wikidata QID

The alphanumerical ID beginning with the letter "Q" at the top of every Wikidata item page.

_Main wiki page:_ [[Adding Wikidata Tags#adding-tags-to-existing-entities]]