The [[build script|Glossary#build-script]] checks for potential issues as it processes all of the [[category files]] in the `data` folder. If the script comes across an issue, it will output a warning in the terminal window with details about the issue. These details give a clue about which category file to edit and how to fix or suppress the warning. If you aren't sure about what to do, just ask on GitHub!

## Potential duplicate items in multiple trees
```
⚠️   Warning - matchIndex errors:
------------------------------------------------------------------------------------------------------
  `key/value/name` occurs multiple times in the match index.
  To resolve these, make sure the key/value/name does not appear in multiple trees
    (e.g. `amenity/post_office/ups` should not be both a "brand" and an "operator")
------------------------------------------------------------------------------------------------------
Duplicate cache key "amenity/post_office/estafeta" in trees "operators" and "brands", check items: estafeta-d15952,estafeta-0b19e1
Duplicate cache key "amenity/post_office/q108185876" in trees "operators" and "brands", check items: estafeta-0b19e1
```

_What it means:_  The build script detected a specific `key/value/name` combination in multiple trees. In other words, two items have the same value for `name`, `brand`, and/or `operator` in related category files, such as `brands/amenity/post_office` and `operators/amenity/post_office`. As the example shows, the build script also checks to see if [[Wikidata IDs|Glossary#wikidata-id]] are used in `*:wikidata` tags multiple times across related category files.

_How to fix:_  First, make sure that the warning is not a false positive. If the items do represent different entities, then both items should be kept - but one or both will need their OpenStreetMap (OSM) `name`, `brand`, `operator`, and/or `*:wikidata` tags changed. This is best done via a conversation on GitHub or with the relevant local OSM community. However, if the warning is accurate and the items are for the same entity, then the item should be deleted from one of the category files. Use your [[judgment|Judge Case#brand-or-operator]] or start a discussion to determine which tree is most applicable for the item (e.g., `brands` or `operators`).

## Missing companion tags
```
⚠️   Warning - Missing tag:
------------------------------------------------------------------------------------------------------
  To resolve these, add the missing tag.
------------------------------------------------------------------------------------------------------
  "entity1-000000" -> missing tag? -> "healthcare"
  "entity2-000001" -> missing tag? -> "cuisine"
  …
```
_What it means:_  Certain `key/value` combinations are expected to have an additional tag elaborating on what services the entity provides. The combinations and the additional tag are:

| `key/value` set | Additional tag |
| --- | --- |
| [`amenity/clinic`](https://wiki.openstreetmap.org/wiki/Tag:amenity%3Dclinic)<br>[`amenity/hospital`](https://wiki.openstreetmap.org/wiki/Tag:amenity%3Dhospital)<br>[`amenity/pharmacy`](https://wiki.openstreetmap.org/wiki/Tag:amenity%3Dpharmacy) | [`healthcare`](https://wiki.openstreetmap.org/wiki/Key:healthcare) |
| [`amenity/gambling`](https://wiki.openstreetmap.org/wiki/Tag:amenity%3Dgambling)<br>[`leisure/adult_gaming_centre`](https://wiki.openstreetmap.org/wiki/Tag:leisure%3Dadult_gaming_centre) | [`gambling`](https://wiki.openstreetmap.org/wiki/Key:gambling) |
| [`amenity/fast_food`](https://wiki.openstreetmap.org/wiki/Tag:amenity%3Dfast_food)<br>[`amenity/restaurant`](https://wiki.openstreetmap.org/wiki/Tag:amenity%3Drestaurant) | [`cuisine`](https://wiki.openstreetmap.org/wiki/Key:cuisine) |
| [`amenity/training`](https://wiki.openstreetmap.org/wiki/Tag:amenity%3Dtraining) | [`training`](https://wiki.openstreetmap.org/wiki/Key:training) |
| [`amenity/vending_machine`](https://wiki.openstreetmap.org/wiki/Tag:amenity%3Dvending_machine) | [`vending`](https://wiki.openstreetmap.org/wiki/Key:vending) |
| [`man_made/flagpole`](https://wiki.openstreetmap.org/wiki/Tag:man_made%3Dflagpole) | [`flag:type`](https://wiki.openstreetmap.org/wiki/Key:flag:type) |
| [`shop/beauty`](https://wiki.openstreetmap.org/wiki/Tag:shop%3Dbeauty) | [`beauty`](https://wiki.openstreetmap.org/wiki/Key:beauty) |

Some entries of `man_made/flagpole` are also expected to have tags for [`subject`](https://wiki.openstreetmap.org/wiki/Key:subject) and [`subject:wikidata`](https://wiki.openstreetmap.org/wiki/Key:subject:wikidata), and their absence in these cases will also result in warnings.

_How to fix:_ Add the missing tags with appropriate values to the entity specified in the warning. It may be helpful to [[use overpass-turbo|Using Overpass Turbo]] to view how the entity is currently tagged in OSM.

## OSM tags with unconventional values
```
⚠️   Warning - Unusual OpenStreetMap tag:
------------------------------------------------------------------------------------------------------
  To resolve these, make sure the OpenStreetMap tag is correct.
------------------------------------------------------------------------------------------------------
  "entity1-000000" -> unusual tag? -> "beauty = SPA"
  "entity2-000001" -> unusual tag? -> "operator = City of San Francisco;City of Oakland"
  "entity3-000002" -> unusual tag? -> "wikidata = Q38076"
```

_What it means:_  An OSM tag preset has a value that may not be in line with general OSM conventions and practices, or with the scope of the NSI. This portion of the build script checks for:

| Category | Relevant tags | What's checked |
| --- | --- | --- |
| OSM tag value conventions (#1) | [`beauty`](https://wiki.openstreetmap.org/wiki/Key:beauty)<br>[`cuisine`](https://wiki.openstreetmap.org/wiki/Key:cuisine)<br>[`gambling`](https://wiki.openstreetmap.org/wiki/Key:gambling)<br>[`government`](https://wiki.openstreetmap.org/wiki/Key:government)<br>[`sport`](https://wiki.openstreetmap.org/wiki/Key:sport)<br>[`training`](https://wiki.openstreetmap.org/wiki/Key:training)<br>[`vending`](https://wiki.openstreetmap.org/wiki/Key:vending) | specified value |
| Semicolon-delimited multivalue (#2) | [`name`](https://wiki.openstreetmap.org/wiki/Key:name)<br>[`brand`](https://wiki.openstreetmap.org/wiki/Key:brand)<br>[`operator`](https://wiki.openstreetmap.org/wiki/Key:operator)<br>[`network`](https://wiki.openstreetmap.org/wiki/Key:network) | specified value |
| Wikidata tags (#3) | [`wikidata`](https://wiki.openstreetmap.org/wiki/Key:wikidata) | if this tag is present

Category explanations:
1. Per OSM conventions and practices, values for these tags are expected to be in all lowercase text, with underscores for spaces. Any value that does not match this description will generate a warning.
2. Each entry in the NSI is expected to be about one specific entity. A semicolon in the value of these tags indicates that the NSI entry in question is about multiple entities in some form, and in these cases it is impossible to provide individualized preset tags for each listed entity. Thus, the presence of a semicolon in these specific tags will generate a warning.
3. The `wikidata` tag is intended to be used by individual objects to link to its page on [[Wikidata|Glossary#wikidata]] (see [key:wikidata on the OSM wiki](https://wiki.openstreetmap.org/wiki/Key:wikidata)). The NSI covers groups of objects (brand chains, operator networks, transit networks, etc.), not individual objects, and so `wikidata` without a prefix should not be in the NSI data. Its presence will generate a warning.

_How to fix:_
1. Adjust the values of the tags to comply with OSM conventions and practices. It may be helpful to [[use overpass-turbo|Using Overpass Turbo]] to view how the entity is currently tagged in OSM, and to view the tag's page on the OSM wiki (e.g., [key:beauty](https://wiki.openstreetmap.org/wiki/Key:beauty)) for more guidance and information.
2. The entry in question probably needs to be filtered out of the NSI data. If this was added as a one-off item, this task is as simple as deleting the entry; however, if the entry was added as part of an [[NSI Collector import|Info for Maintainers#collecting-names-from-the-osm-planet]], then the entry will also have to be added to the [[named exclude Array|Category Property Reference#exclude]] of the relevant category file so that the entry is not readded to the file the next time the build script is run.
3. If the specified [[Wikidata ID|Glossary#wikidata-id]] is about the entry, and the entry belongs in the NSI, simply add the correct prefix to the `wikidata` tag (`brand:` for brands, `operator:` for operators, etc.). Otherwise, delete the `wikidata` tag.

<!--
## Duplicate names

```
  Warning - Potential duplicate:
------------------------------------------------------------------------------------------------------
  If the items are two different businesses,
    make sure they both have accurate locationSets (e.g. "us"/"ca") and wikidata identifiers.
  If the items are duplicates of the same business,
    add `matchTags`/`matchNames` properties to the item that you want to keep, and delete the unwanted item.
  If the duplicate item is a generic word,
    add a filter to config/genericWords.json and delete the unwanted item.
------------------------------------------------------------------------------------------------------
  "shop/supermarket|Carrefour" -> duplicates? -> "amenity/fuel|Carrefour"
  "shop/supermarket|VinMart" -> duplicates? -> "shop/department_store|VinMart"
```

_What it means:_  These names are commonly tagged differently in OpenStreetMap.  This might be ok, but it might be a mistake.

For "VinMart" we really prefer for it to be tagged as a supermarket.  It's a single brand frequently mistagged.
* Add `"matchTags": ["shop/department_store"]` to the (preferred) `"shop/supermarket|VinMart"` entry
* Delete the (not preferred) entry for `"shop/department_store|VinMart"`

For "Carrefour" we know that can be both a supermarket and a fuel station.  It's two different things.
* Make sure both items have a `brand:wikidata` tag and appropriate `locationSet`.

Existing tagging (you can compare counts in `dist/json/filtered/brands_keep.json`), information at the relevant Wikipedia page or the company's website, and [OpenStreetMap Wiki tag documentation](https://wiki.openstreetmap.org/wiki/Map_Features) all help in deciding how to address duplicate warnings.

If the situation is unclear, one may contact the [local community](https://community.osm.be/) and ask for help.

&nbsp;
-->

## Wikidata tags with incorrect values
```
⚠️   Warning - Incorrect `wikidata` format:
------------------------------------------------------------------------------------------------------
  To resolve these, make sure "*:wikidata" tag looks like "Q191615".
------------------------------------------------------------------------------------------------------
  "wendys-658eea" -> "*:wikidata": "550258"
  "acf-379caa" -> "*:wikidata": ""
  "aerobus-d8d67b" -> "*:wikidata": "none"
```

_What it means:_  The value of an item's `*:wikidata` tag is invalid. Values must be in the format "Q####", where "####" is the numerical portion of the item's [[Wikidata ID|Glossary#wikidata-id]], also known as a QID.

_How to fix:_  If the value of the `*:wikidata` tag has the right numerical code but is missing the "Q" prefix (such as the Wendy's example), simply add "Q" to the front of the number. Otherwise, if the tag's value has nothing to do with a page on Wikidata or a valid QID (like the other two examples), the `*:wikidata` tag and value should be deleted.