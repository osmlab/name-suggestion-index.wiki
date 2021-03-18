## Category Properties

Category properties appear at the top of each category file.

```js
  "properties": {
    "path": "brands/amenity/bar",
    "skipCollection": true,
    "preserveTags": ["^name"],
    "exclude": {
      "generic": ["^(pool|snack)?\\s?bar$"],
      "named": ["^уют$"]
    }
  },
```

Category properties:
- [path](#path)
- [skipCollection](#skipCollection)
- [preserveTags](#preserveTags)
- [exclude](#exclude)
  - [generic](#excludegeneric)
  - [named](#excludenamed)

---

#### path
<sub>
<table>
<tr><td>Required</td><td>yes</td></tr>
<tr><td>Type    </td><td><code>String</code></td></tr>
<tr><td>Example </td><td><code>"brands/amenity/cafe"</code></td></tr>
</table>
</sub>

The path for this category in the form tree/key/value.

Paths must be unique across the name-suggestion-index.

---

#### skipCollection
<sub>
<table>
<tr><td>Required</td><td>no</td></tr>
<tr><td>Type    </td><td><code>Boolean</code></td></tr>
<tr><td>Default </td><td><code>false</code></td></tr>
</table>
</sub>

When true, do not merge in new items collected from the OSM planet.

By default, commonly used names are collected from the OpenStreeMap planet and merged into the name-suggestion-index as new items.

> (These common names are collected in `dist/collected/*` and filtered into `dist/filtered/*` keep and discard lists.)

If `skipCollection` is `true`, common names from OSM are **not** merged into the name-suggestion-index as new items for this category.
`"skipCollection": true` is useful for:
- categories that are mostly generated via templates from other categories (e.g. `amenity/atm`, `amenity/post_box`),
- categories that are mostly not branded and would generate a lot of noisy items (`amenity/college`, `amenity/university`, `leisure/playground`)

---

#### preserveTags
<sub>
<table>
<tr><td>Required</td><td>no</td></tr>
<tr><td>Type    </td><td><code>Array[String]</code></td></tr>
<tr><td>Example </td><td><code>["^name"]</code></td></tr>
</table>
</sub>

For tags matching these regular expressions, values in NSI should not replace an existing value in OSM.

By default, all of the tags as they appear in NSI are how they should appear on an OSM feature.  Validator software (such as built into iD) can suggest updates to OSM by comparing an OSM feature's tags against NSI's tags.

In some situations, we want to leave an existing OSM tag value alone.  `preserveTags` contains an array of regular expressions to match OSM keys where we want to preserve any existing tag value and never suggest a replacement.

> <br></br>
> The `preserveTags` property can be set per-category (applying to all items in a category) or per-item. <br></br>
> <br></br>

`preserveTags` is useful for tags such as `"^name"` (key starts with "name"), in categories where the `name` tag is expected to be unique:
- Cinemas ("AMC Mountainside 10")
- Hotels ("Embassy Suites Berkeley Heights")
- Auto Dealerships ("Toyota Autoland Route 22")

`preserveTags` is also used for the flagpole features - `"^flag:name"` (key starts with "flag:name"):
- Because `flag:name` is expected to be written in the local language and shouldn't be replaced

See also [issue #4906](https://github.com/osmlab/name-suggestion-index/issues/4906#issuecomment-785135653)

---

#### exclude
<sub>
<table>
<tr><td>Required</td><td>no</td></tr>
<tr><td>Type    </td><td><code>Object {}</code></td></tr>
</table>
</sub>

An `Object` containing regular expressions to match names that should be excluded from this category.

These lists are useful for 2 things:
- names matching "generic" or "named" patterns will not be merged into the name-suggestion-index
- names matching "generic" patterns will raise a warning in iD to encourage mappers to not use them in the `name` tag.

See also [issue #4924](https://github.com/osmlab/name-suggestion-index/issues/4924).

##### exclude.generic
Regular expressions to match **generic names** that should be excluded (e.g. 'restaurant', 'burger', 'food court')

Generic names are commonly used in the `name` tag, but they are not really names.
- For these, iD should warn the user "Hey don't put 'food court' in the name tag".


##### exclude.named
Regular expressions to match **proper names** to exclude from this category (e.g. 'China Wok', 'Pizza King', 'Kebabai')

Proper names are real names like "Kebabai" that is just common, but not operating as a brand.
- For these, iD should just let it be. We don't want these in NSI, but we don't want to warn users about it either.


---


&nbsp;

## Item Properties

Each category contains an `Array` of items that belong to that catetory.

Items can either be **normal** items or **template** items.


### Normal items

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
      "brand:wikipedia": "en:McDonald's",
      "cuisine": "burger",
      "name": "McDonald's"
    }
  },
  …
```

"Normal" item properties:
- [displayName](#displayName)
- [id](#id)
- [locationSet](#locationSet)
- [matchNames](#matchNames-matchTags)
- [matchTags](#matchNames-matchTags)
- [preserveTags](#preserveTags)
- [note](#note)
- [tags](#tags)

---

#### displayName
<sub>
<table>
<tr><td>Required</td><td>yes</td></tr>
<tr><td>Type    </td><td><code>String</code></td></tr>
<tr><td>Example </td><td><code>"McDonald's"</code></td></tr>
</table>
</sub>

The `displayName` can contain anything, but it should be a short text appropriate for display in lists or as preset names in editor software.  This is different from the OpenStreetMap `name` tag.

The `displayName` should be written in the local language of the item.

`displayName` must be unique within a category.

By convention, if you need to disambiguate between multiple brands with the same name, we add text in parenthesis.  Here there are 2 items named "Target", but they have been assigned different display names to tell them apart.

In `brands/shop/department_store.json`:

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
      "brand:wikipedia": "en:Target Australia",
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
      "brand:wikipedia": "en:Target Corporation",
      "name": "Target",
      "shop": "department_store"
    }
  },
  …
```

---

#### id
<sub>
<table>
<tr><td>Required</td><td>no (generated automatically)</td></tr>
<tr><td>Type    </td><td><code>String</code></td></tr>
<tr><td>Example </td><td><code>"mcdonalds-658eea"</code></td></tr>
</table>
</sub>

Each item has a unique `id` generated for it.  When adding a new item, you don't need to add an `id`.
The next time `npm run build` is run, the `id` will be generated automatically.

The identifiers are stable unless the name, key, value, or locationSet change.

---

#### locationSet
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

- Strings recognized by the [country-coder library](https://github.com/ideditor/country-coder#readme).
These include [ISO 3166-1 2 or 3 letter country codes](https://en.wikipedia.org/wiki/List_of_countries_by_United_Nations_geoscheme), [UN M.49 numeric codes](https://en.wikipedia.org/wiki/UN_M49), and supported Wikidata QIDs.
_Example: `"de"`_

- Filenames for custom `.geojson` features (aka [geofence](https://en.wikipedia.org/wiki/Geo-fence)). To reference a custom feature, you'll need to add these under the `features/` folder (see [Feature Files](Feature-Files) for more details).
_Example: `"new_jersey.geojson"`_

##### 👉 `locationSet` Tips:
- The M49 code for the whole world is `"001"`
- A current list of supported codes can be found at <https://ideditor.codes>
- You can view examples and learn more about working with `locationSets` in the [@ideditor/location-conflation](https://github.com/ideditor/location-conflation/blob/main/README.md) project.
- You can test locationSets on this interactive map:  https://ideditor.github.io/location-conflation/

---

#### matchNames, matchTags
<sub>
<table>
<tr><td>Required</td><td>no</td></tr>
<tr><td>Type    </td><td><code>Array [String]</code></td></tr>
</table>
</sub>

Brands are often tagged inconsistently in OpenStreetMap.  For example, some mappers write "International House of Pancakes" and others write "IHOP".

This project includes a "fuzzy" matcher that can match alternate names and tags to a single entry in the name-suggestion-index.  The matcher keeps duplicate items out of the index and is used in the iD editor to help suggest tag improvements.

`matchNames` and `matchTags` properties can be used to list the less-preferred alternatives.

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
      "brand:wikipedia": "en:The Honey Baked Ham Company",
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

👉 Bonus: The build script will automatically remove extra `matchNames` and `matchTags` that are unnecessary.

---

#### preserveTags
<sub>
<table>
<tr><td>Required</td><td>no</td></tr>
<tr><td>Type    </td><td><code>Array[String]</code></td></tr>
<tr><td>Example </td><td><code>["^name"]</code></td></tr>
</table>
</sub>

For tags matching these regular expressions, values in NSI should not replace an existing value in OSM.

By default, all of the tags as they appear in NSI are how they should appear on an OSM feature.  Validator software (such as built into iD) can suggest updates to OSM by comparing an OSM feature's tags against NSI's tags.

In some situations, we want to leave an existing OSM tag value alone.  `preserveTags` contains an array of regular expressions to match OSM keys where we want to preserve any existing tag value and never suggest a replacement.

> <br></br>
> The `preserveTags` property can be set per-category (applying to all items in a category) or per-item. <br></br>
> <br></br>

`preserveTags` is useful for tags such as `"^name"` (key starts with "name"), on items where the `name` tag is expected to be unique:
- Apple Store ("Apple Bridgewater")

See also [issue #4906](https://github.com/osmlab/name-suggestion-index/issues/4906#issuecomment-785135653)

---

#### note
<sub>
<table>
<tr><td>Required</td><td>no</td></tr>
<tr><td>Type    </td><td><code>String</code></td></tr>
</table>
</sub>

You can optionally add a `note` property to any item.  The note can contain any text useful for maintaining the index - for example, information about the brand's status, or a link to a GitHub issue.

The notes just stay with the name-suggestion-index; they aren't OpenStreetMap tags or used by other software.

```js
{
  "displayName": "United Bank (Connecticut)",
  "id": "unitedbank-28419b",
  "locationSet": { "include": ["peoples_united_bank_ct.geojson"] },
  "note": "Merged into People's United Bank (Q7165802) in 2019, see https://en.wikipedia.org/wiki/United_Financial_Bancorp",
  "tags": { … }
}
```

---

#### tags
<sub>
<table>
<tr><td>Required</td><td>yes</td></tr>
<tr><td>Type    </td><td><code>Object {}</code></td></tr>
</table>
</sub>

Each item requires a `tags` value.  This is just an Object containing all the OpenStreetMap tags that should be set on the feature.

