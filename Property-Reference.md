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

- [path](#path)
- [skipCollection](#skipCollection)
- [preserveTags](#preserveTags)
- [exclude](#exclude)
  - [generic](#exclude.generic)
  - [named](#exclude.named)

---

#### `path`
The path for this category in the form tree/key/value.
<table>
<tr><td>Required     </td><td>yes</td></tr>
<tr><td>Type         </td><td><code>String</code></td></tr>
<tr><td>Example      </td><td><code>"brands/amenity/cafe"</code></td></tr>
<table>

---

#### `skipCollection`
If 'true', skip the step to merge in new names collected from the OSM planet
<table>
<tr><td>Required     </td><td>no</td></tr>
<tr><td>Type         </td><td><code>Boolean</code></td></tr>
<tr><td>Default      </td><td><code>false</code></td></tr>
<table>

---

#### `preserveTags`
For tags matching these regular expressions, values in NSI should not replace an existing value in OSM
<table>
<tr><td>Required     </td><td>no</td></tr>
<tr><td>Type         </td><td><code>Array[String]</code></td></tr>
<tr><td>Example      </td><td><code>["^name"]</code></td></tr>
<table>

---

#### `exclude`
Regular expressions to match names that should be excluded from this category
<table>
<tr><td>Required     </td><td>no</td></tr>
<tr><td>Type         </td><td><code>Object</code></td></tr>
<table>


##### `exclude.generic`
Patterns to match generic names that should be excluded (e.g. 'restaurant', 'burger')
<table>
<tr><td>Required     </td><td>no</td></tr>
<tr><td>Type         </td><td><code>Array[String]</code></td></tr>
<table>

##### `exclude.named`
Patterns to match proper names to exclude from this category (e.g. 'china wok', 'pizza king')
<table>
<tr><td>Required     </td><td>no</td></tr>
<tr><td>Type         </td><td><code>Array[String]</code></td></tr>
<table>

---


&nbsp;

## Item Properties

##### `displayName` (required)

The `displayName` can contain anything, but it should be a short text appropriate for display in lists or as preset names in editor software.  This is different from the OpenStreetMap `name` tag.

The `displayName` should be written in the local language of the item.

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

##### `id` (generated)

Each item has a unique `id` generated for it.
When adding new data, don't add the `id` line (key and value).
Then run `npm run build` which will add the key and generate the value automatically.

The identifiers are stable unless the name, key, value, or locationSet change.


##### `locationSet` (required)

Each item requires a `locationSet` to define where the item is available.  You can define the `locationSet` as an Object with `include` and `exclude` properties:

```js
"locationSet": {
  "include": [ Array of locations ],
  "exclude": [ Array of locations ]
}
```

The "locations" can be any of the following:
* Strings recognized by the [country-coder library](https://github.com/ideditor/country-coder#readme). These should be [ISO 3166-1 2 or 3 letter country codes](https://en.wikipedia.org/wiki/List_of_countries_by_United_Nations_geoscheme) or [UN M.49 numeric codes](https://en.wikipedia.org/wiki/UN_M49).<br/>_Example: `"de"`_<br/>Tip: The M49 code for the whole world is `"001"`.
* Filenames for custom `.geojson` features. If you want to use a custom feature, you'll need to add these under the `features/` folder (see [Feature Files](Feature-Files) for more details).

You can view examples and learn more about working with `locationSets` in the [@ideditor/location-conflation](https://github.com/ideditor/location-conflation/blob/main/README.md) project.

⚡️ You can test locationSets on this interactive map:  https://ideditor.github.io/location-conflation/


##### `tags` (required)

Each item requires a `tags` value.  This is just an Object containing all the OpenStreetMap tags that should be set on the feature.


##### `matchNames`/`matchTags` (optional)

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


##### `note` (optional)

You can optionally add a `note` property to any item.  The note can contain any text useful for maintaining the index - for example, information about the brand's status, or a link to a GitHub issue.

The notes just stay with the name-suggestion-index; they aren't OpenStreetMap tags or used by other software.

```js
  {
    "displayName": "United Bank (Connecticut)",
    "id": "unitedbank-28419b",
    "locationSet": { "include": ["peoples_united_bank_ct.geojson"] },
    "note": "Merged into People's United Bank (Q7165802) in 2019, see https://en.wikipedia.org/wiki/United_Financial_Bancorp",
    "tags": {
      …
    }
  },
```

