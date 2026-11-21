Each [[category file|Category Files]] contains an `Array` of `items` that belong to that category.

The items can include:
- ["Normal" items](#normal-items) - items representing brands, flags, routes, or other map features.
- [Templates](#templates) - placeholders that will **expand all the normal items** from another source category, but modify the source tags to fit the destination category.

You can include both normal and template items in the same `items` Array.


## Normal Items

```js
"items": [
  …
  {
    "displayName": "McDonald's",
    "id": "mcdonalds-658eea",
    "locationSet": {"include": ["001"]},
    "tags": {
      "amenity": "fast_food",
      "brand": "McDonald's",
      "brand:wikidata": "Q38076",
      "cuisine": "burger",
      "name": "McDonald's"
    }
  },
  …
```

Normal item properties:
- [displayName](#displayName)
- [id](#id)
- [issues](#issues)
- [locationSet](#locationSet)
- [matchNames](#matchNames-matchTags)
- [matchTags](#matchNames-matchTags)
- [note](#note)
- [preserveTags](#preserveTags)
- [tags](#tags)

---

### displayName
<sub>
<table>
<tr><td>Required</td><td>yes</td></tr>
<tr><td>Type    </td><td><code>String</code></td></tr>
<tr><td>Example </td><td><code>"McDonald's"</code></td></tr>
</table>
</sub>

The `displayName` can contain anything, but it should be a short text appropriate for display in lists or as preset names in editor software.  This is different from the OpenStreetMap `name` tag.

The `displayName` should be written in the local language of the item, and the `displayName` value must be unique within a category file.

#### Disambiguating between entries
By convention, if you need to disambiguate between multiple brands, operators, or transit networks with the same name, we add text in parenthesis. Values used for disambiguation should be concise, but also distinct enough so that everyone can tell the entities apart. For a general overview of how the [[build script|Glossary#build-script]] handles similarly-named entries, see [[Category Files|Category Files#identical-names-different-entities]].

As an example, here is a snippet from `brands/shop/department_store.json` with two items named "Target". Each entry has been assigned a different display name to tell them apart.

```js
"items": [
  …
  {
    "displayName": "Target (Australia)",
    "id": "target-c93bbd",
    "locationSet": {"include": ["au"]},
    "tags": {
      "brand": "Target",
      "brand:wikidata": "Q7685854",
      "name": "Target",
      "shop": "department_store"
    }
  },
  {
    "displayName": "Target (USA)",
    "id": "target-592fe0",
    "locationSet": {"include": ["us"]},
    "tags": {
      "brand": "Target",
      "brand:wikidata": "Q1046951",
      "name": "Target",
      "shop": "department_store"
    }
  },
  …
```

Disambiguation in the NSI for entries with identical names has generally followed the following guidelines:
* Entries for completely different entities (brands, operators, etc.) are each given a disambiguator, such as in the Target example above.
* Entries pertaining to local branches or subsidiaries of a larger entity are given disambiguators while the entry for the larger entity is not typically given a disambiguator.
  * Example: in `brands/amenity/fast_food.json`, an entry for McDonald's locations in France has a `displayName` of "McDonald's (France)" while the global entry for McDonald's has a `displayName` of just "McDonald's".
  * One exception to this practice is when a local branch or subsidiary shares an operating area with its parent. For example, in `brands/amenity/bank.json`, State Bank of India and State Bank of India (California) both operate in California, United States. In order to clearly distinguish the entries for end users in California, the global State Bank of India entry is given a `displayName` of "State Bank of India (Global)".

Disambiguation values are usually geographic in nature, such as the administrative area (e.g., country) in which the entry operates or the name of the city or area in which the entry is based.

---

### id
<sub>
<table>
<tr><td>Required</td><td>no (generated automatically)</td></tr>
<tr><td>Type    </td><td><code>String</code></td></tr>
<tr><td>Example </td><td><code>"mcdonalds-658eea"</code></td></tr>
</table>
</sub>

Each item has a unique `id` generated for it. When adding a new item, you don't need to add an `id`. Running the [[build script|Glossary#build-script]] (`bun run build`) after modifying a data file will generate the `id` for the new data automatically. You can run `bun run build` before submitting your pull request if you'd like, but this is completely optional. If you don't know how to run `bun run build`, don't worry: maintainers routinely perform this operation on the index and can generate the `id` for you.

The identifiers are generated based on these values:
* A name taken from the entry's tags. The build script checks the tags in an order that depends on the entry's parent tree: `name` first for brands and transit networks, `operator` first for operators, and `flag:name` then `subject` for flags. For each name tag it also checks companion tags like `name:en`, Latin script variants like `name:ja-Latn`, and other `name:xx` languages. It uses the first value that is written in plain Latin letters and numbers once punctuation and spaces are removed. If no tag has a value like that (for example, the names are all in a non-Latin script), it uses a six-character hash of the first name instead.
* The `key` and `value` pairing associated with the entry's parent category file (e.g., `shop=supermarket` for `brands/shop/supermarket.json`).
* The contents of the entry's `locationSet` Array.

The `id` value is stable unless any of the above values are modified.

---

### issues

<sub>
<table>
<tr><td>Required</td><td>no</td></tr>
<tr><td>Type    </td><td><code>Array[Integer]</code></td></tr>
</table>
</sub>

Sometimes users will want to discuss certain entries within the NSI, and this can be done by posting an issue. A reference to each issue (or PR) can be included using the ```issues``` tag which will allow the issue to be displayed on https://nsi.guide, allowing others to view the issue.

The ```issues``` tag is an integer based array, and can contain more than one issue, PR or discussion.

```js
"issues": [2548,5500,6842,7542],
```

A single issue added for the entry _Hageland_ would look like this:

```js
    {
      "displayName": "Hageland",
      "id": "hageland-664184",
      "issues": [5500],
      "locationSet": {"include": ["no"]},
      "preserveTags": ["^name"],
      "tags": {
        "brand": "Hageland",
        "shop": "garden_centre"
      }
    },
```

![A screenshot of issues being displayed on the web site](https://raw.githubusercontent.com/osmlab/name-suggestion-index/main/docs/img/issues-screenshot.png)

---

### locationSet
<sub>
<table>
<tr><td>Required</td><td>yes</td></tr>
<tr><td>Type    </td><td><code>Object {}</code></td></tr>
</table>
</sub>

Each item requires a `locationSet` to define where the item is available.  You can define the `locationSet` as an Object with `include` and `exclude` properties:

```js
"locationSet": {
  "include": [ Array of locations ],
  "exclude": [ Array of locations ]
}
```

The "locations" can be any of the following:

- Strings recognized by the [country-coder library](https://github.com/rapideditor/country-coder#readme).<br/>
  These include [ISO 3166-1 two- or three-letter country codes](https://en.wikipedia.org/wiki/ISO_3166-1), [UN M49 numeric codes](https://en.wikipedia.org/wiki/UN_M49), and supported Wikidata QIDs.<br/>
  _Examples: `"de"`, `"001"`, `"conus"`, `"gb-sct"`, `"Q620634"`_<br/>
  👉 A current list of supported codes can be found at <https://ideditor.codes><br/>
  👉 See [[Regional Features]] for country subdivisions, such as US States and international regions.

- The `id` values of custom `.geojson` features (see [[Feature Files]] for details). Existing features can be found under the `features/*` folder of this project. If you want to use your own features, you need to add the new features to the `features/*` folder as part of your pull request.<br/>
  A feature's `id` is its filename in lowercase, ending in `.geojson`. Running `bun run build` sets the `id` automatically, replacing any `id` already in the file.<br/>
  _Examples: `"de-hh.geojson"`, `"us-nj.geojson"`_

- Circular areas defined as a `[longitude, latitude, radius?]` Array.<br/>
  `longitude` and `latitude` are the coordinates of the area's center point. `radius` is specified in kilometers and is optional. If `radius` is not specified, the area will default to a 25km radius around the center point.<br/>
  _Examples: `[8.67039, 49.41882]`, `[-88.3726, 39.4818, 32]`_

#### `locationSet` Tips:
- The M49 code for the whole world is `"001"`
- A current list of supported codes can be found at <https://ideditor.codes>
- You can view examples and learn more about working with `locationSets` in the [@rapideditor/location-conflation](https://github.com/rapideditor/location-conflation/blob/main/README.md) project.
- You can test locationSets on this interactive map: <https://location-conflation.com/>

---

### matchNames, matchTags
<sub>
<table>
<tr><td>Required</td><td>no</td></tr>
<tr><td>Type    </td><td><code>Array[Strings]</code></td></tr>
</table>
</sub>

Brands are often tagged inconsistently in OpenStreetMap.  For example, some mappers write "International House of Pancakes" and others write "IHOP".

This project includes a "fuzzy" matcher that can match alternate names and tags to a single entry in the Name Suggestion Index.  The matcher keeps duplicate items out of the index, and the names collected by the matcher are used in the iD editor to help suggest tag improvements.

`matchNames` and `matchTags` properties can be used to supply the matcher with a list of the less-preferred alternatives.

```js
"properties": {
  "path": "brands/amenity/fast_food"      // all items in this file will match the tag `amenity=fast_food`
  …
},
"items": [
  …
  {
    "displayName": "Honey Baked Ham",
    "id": "honeybakedham-4d2ff4",
    "locationSet": { "include": ["us"] },
    "matchNames": ["honey baked ham company"],    // also match these less-preferred names
    "matchTags": ["shop/butcher", "shop/deli"],   // also match these less-preferred tags
    "tags": {
      "alt_name": "HoneyBaked Ham",                    // match `alt_name`
      "amenity": "fast_food",
      "brand": "Honey Baked Ham",                      // match `brand`
      "brand:wikidata": "Q5893363",
      "cuisine": "american",
      "name": "Honey Baked Ham",                       // match `name`
      "official_name": "The Honey Baked Ham Company"   // match `official_name`
    }
  },
  …
```

👉 The matcher code also has some useful automatic behaviors…

You don't need to add `matchNames` for:
- variations in capitalization, punctuation, spacing (the middots common in Japanese names count as punctuation, so "V・ドラッグ" already matches "vドラッグ")
- variations that already appear in the `name`, `brand`, `operator`, `network`.
- variations that already appear in an alternate name tag (e.g. `alt_name`, `short_name`, `official_name`, etc.)
- variations that already appear in any international version of those tags (e.g. `name:en`, `official_name:ja`, etc.)
- variations in diacritic marks (e.g. "Häagen-Dazs" already matches "Haagen-Dazs")
- variations in `&` vs. `and`

You don't need to add `matchTags` for:
- Tags assigned to _match groups_ (defined in `config/matchGroups.json`).
For example, you don't need add `matchTags: ["shop/doityourself"]` to every "shop/hardware" and vice versa.
_Tags in a match group will automatically match any other tags in the same match group._

👉 Bonus: The build script (`bun run build`) will automatically remove any extra `matchNames` and `matchTags` that are unnecessary due to the above automatic features.

_Note:_ the automatic behaviors described above apply only to the NSI category files, and not to products that use NSI data (such as OSM's iD editor). Releases of the NSI contain only a static list of names and tags for each entry, and any efforts to match this data to suggestions and presets are the responsibility of the downstream product. See [#10040](https://github.com/osmlab/name-suggestion-index/issues/10040) for details.

---

### note
<sub>
<table>
<tr><td>Required</td><td>no</td></tr>
<tr><td>Type    </td><td><code>String</code></td></tr>
</table>
</sub>

You can optionally add a `note` property to any item.  The note can contain any text useful for maintaining the index - for example, information about the item's real-world status, or a link to a GitHub issue.

The notes just stay within the Name Suggestion Index; they aren't OpenStreetMap tags or used by other software.

```js
{
  "displayName": "United Bank (Connecticut)",
  "id": "unitedbank-28419b",
  "locationSet": { "include": ["peoples_united_bank_ct.geojson"] },
  "note": "Merged into People's United Bank (Q7165802) in 2019, see https://en.wikipedia.org/wiki/United_Financial_Bancorp",
  "tags": {
    …
  }
}
```

---

### preserveTags
<sub>
<table>
<tr><td>Required</td><td>no</td></tr>
<tr><td>Type    </td><td><code>Array[Regex Strings]</code></td></tr>
<tr><td>Example </td><td><code>["^name"]</code></td></tr>
</table>
</sub>

For tags matching these [regular expressions][regex], values in NSI should not replace an existing value in OSM.

By default, all of the tags as they appear in NSI are how they should appear on an OSM feature.  Validator software (such as built into iD) can suggest updates to OSM by comparing an OSM feature's tags against NSI's tags.

In some situations, we want to leave an existing OSM tag value alone.  `preserveTags` contains an Array of regular expressions to match OSM keys where we want to preserve any existing tag value and never suggest a replacement.

> <br></br>
> 👉 The `preserveTags` property can be set per-category (applying to all items in a category) or per-item.<br></br>
> <br></br>

`preserveTags` is useful for tags such as `"^name"` (key starts with "name"), on items where the `name` tag is expected to be unique:
- Amazon Locker ("Amazon Locker - Robot")
- Apple Store ("Apple Bridgewater")

> [!NOTE]  
> If `preserveTags` is used as a [category property](https://github.com/osmlab/name-suggestion-index/wiki/Category-Property-Reference#preservetags) and as an item property for an item within that category, the value of the item's `preserveTags` Array will override the category-wide `preserveTags` value - the values of the two Arrays are not combined. Thus, if there are values in the category's `preserveTags` Array that should also be applied to the item, it is necessary to copy them to the item's `preserveTags` Array.

See also [issue #4906](https://github.com/osmlab/name-suggestion-index/issues/4906#issuecomment-785135653)

---

### tags
<sub>
<table>
<tr><td>Required</td><td>yes</td></tr>
<tr><td>Type    </td><td><code>Object {}</code></td></tr>
</table>
</sub>

Each item requires a `tags` value.  This is just an Object containing all the OpenStreetMap tags that should be set on the feature in OSM.

Please note that a handful of common tags are not accepted by NSI and will be removed from the data by the [[build script|Glossary#build-script]] if submitted. These are generally deprecated tags (such as `wikipedia`/`wikipedia:*`) or tags relating to contact details (such as `website`/`website:*` or `contact:*`). Consider adding the additional details that would go into these tags (like links to the official websites or Facebook pages of entities) to the entry's [[Wikidata item|Editing Wikidata]] instead. (See [[Editing Wikidata|Editing Wikidata#adding-properties]] for a list of often-related Wikidata properties.) If Wikidata does not have an item for the entry, in most cases an item will have to [[be created|Editing Wikidata#creating-wikidata-pages]] in order for an entry to be considered for inclusion in the NSI.

The Wikidata item is then referenced by the entry via the appropriate `*:wikidata` tag: [`brand:wikidata`](https://wiki.openstreetmap.org/wiki/Key:brand:wikidata) for brands; [`flag:wikidata`](https://wiki.openstreetmap.org/wiki/Key:flag:wikidata) for flags; [`operator:wikidata`](https://wiki.openstreetmap.org/wiki/Key:operator:wikidata) for operators; and [`network:wikidata`](https://wiki.openstreetmap.org/wiki/Key:network:wikidata) for transit networks.

Some additional tags may not be automatically removed by the build script, but have nonetheless been determined to fall outside of the scope of the NSI. Other tags may be accepted only in a limited amount or on a case-by-case basis. Examples of these tags include `payment:*`, `operator:addr`, or `ref:*`. Please see [[Judge Case|Judge-Case#adding-specific-keys]] for additional guidance on this topic.

---

&nbsp;

## Templates

Templates can appear in the `items` Array alongside the "normal" items.

A template is placeholder that will **expand all the normal items** from another source category, but modify the source tags to fit the destination category.

Templates are used in the name-suggestion-index to implement several convenient rules:
- For each Bank in `brands/amenity/bank`, create an ATM in `brands/amenity/atm` but with the `operator` set to the bank
- For each Post Office in `operators/amenity/post_office`, create a Post Box item in `operators/amenity/post_box`
- For each Bus Route in `transit/route/bus`, create a Bus Stop item in `transit/highway/bus_stop`
- and more…

See also [issue #2883](https://github.com/osmlab/name-suggestion-index/issues/2883)


```js
"properties": {
  "path": "brands/amenity/atm",
  "skipCollection": true,
  "exclude": {"generic": ["^atm$"]}
},
"items": [
  …
  {
    "templateSource": "brands/amenity/bank",
    "templateTags": {
      "amenity": "atm",
      "operator": "{source.tags.brand}",
      "operator:wikidata": "{source.tags.brand:wikidata}"
    }
  },
  …
```

Template item properties:
- [templateSource](#templateSource)
- [templateTags](#templateTags)
- [templateInclude](#templateInclude)
- [templateExclude](#templateExclude)

---

### templateSource
<sub>
<table>
<tr><td>Required</td><td>yes</td></tr>
<tr><td>Type    </td><td><code>String</code></td></tr>
<tr><td>Example </td><td><code>"brands/amenity/bank"</code></td></tr>
</table>
</sub>

A tree/key/value path to use as the source of the expanded items.

---

### templateTags
<sub>
<table>
<tr><td>Required</td><td>yes</td></tr>
<tr><td>Type    </td><td><code>Object {}</code></td></tr>
</table>
</sub>

By default, all source item tags are copied as-is into the destination item tags.

The `templateTags` Object contains the tags which should be different (added, modified, or removed).

You can use replacement tokens in the form `{source.tags.key}` to refer to source tag values.
For example, to copy the bank `brand` tags to ATM `operator` tags:
```js
{
  "templateSource": "brands/amenity/bank",
  "templateTags": {
    "amenity": "atm",
    "operator": "{source.tags.brand}",
    "operator:wikidata": "{source.tags.brand:wikidata}"
  }
},
```

You can also use empty tags to indicate that a source tag should not be copied.
For example, to expand bus stops for every bus route, you can remove the source `route` tag like this:
```js
{
  "templateSource": "transit/route/bus",
  "templateTags": {
    "highway": "bus_stop",
    "route": ""
  }
}
```

---

### templateInclude
<sub>
<table>
<tr><td>Required</td><td>no</td></tr>
<tr><td>Type    </td><td><code>Array[Regex Strings]</code></td></tr>
</table>
</sub>

By default, a template will expand all source items into destination items.

If `templateInclude` is specified, only the source items with `id` matching the [regular expressions][regex] in the `templateInclude` Array will be included.

See also [issue #4866](https://github.com/osmlab/name-suggestion-index/issues/4866)

---

### templateExclude
<sub>
<table>
<tr><td>Required</td><td>no</td></tr>
<tr><td>Type    </td><td><code>Array[Regex Strings]</code></td></tr>
</table>
</sub>

By default, a template will expand all source items into destination items.

If `templateExclude` is specified, source items with `id` matching the [regular expressions][regex] in the `templateExclude` Array will be excluded.

See also [issue #4866](https://github.com/osmlab/name-suggestion-index/issues/4866)


[regex]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions/Cheatsheet
