
<!--

#### :raised_hand: &nbsp; How to help:

* [Prerequisites & installation instruction in the README](https://github.com/osmlab/name-suggestion-index#prerequisites)
* `npm run build` will reprocess the files and output warnings
* Remove generic names - [show me](#hocho--remove-generic-names)
* Add `brand:wikidata` and `brand:wikipedia` tags - [show me](#female_detective--add-wiki-tags)
* Add missing brands - [show me](#convenience_store--add-missing-brands)
* Edit Wikidata in compliance with their policies - [show me](#memo--edit-wikidata)


&nbsp;

-->

### Organization

The `data/*` folder contains a lot of files - one file per category.

_Category files_ are organized in a tree/key/value path.  Each category file contains all the items that share an OpenStreetMap key/value tag.

- _tree_ - The highest level of organization - each tree contains categories that follow a similar approach to naming and linking to Wikidata.
- _key_ - An OpenStreetMap tree key (e.g. "amenity")
- _value_ - An OpenStreetMap tag value (e.g. "fast_food")

The name-suggestion-index currently supports these trees:

- _brands_ - Branded businesses like restaurants, banks, fuel stations, shops
identified by `brand`/`brand:wikidata` tags
- _operators_ - Organizations like post offices, police departments, hospitals
identified by `operator`/`operator:wikidata` tags
- _flags_ - Flagpoles hoisting common kinds of flags (national, regional, religious, advertising)
identified by `flag:wikidata` tag
- _transit_ - Transit networks (bus, rail, ferry, etc.) and related infrastructure
identified by `network`/`network:wikidata` tags


For example:
- `data/`
  - `brands/amenity/fast_food.json`
  - `brands/shop/supermarket.json`
  - `operators/amenity/post_office.json`
  - `flags/man_made/flagpole.json`
  - `transit/route/bus.json`
  - and so on…


<!--
##### Collecting items from OpenStreetMap

These files are created by a several step process:
- Process the OpenStreetMap "planet" data to collect common tags -> for example, `dist/collected/names_all.json`
- Filter all the tags into -> `dist/filtered/names_keep.json` and `dist/filtered/names_discard.json`
- Merge the items we are keeping into -> `data/**/*.json` files for us to decide what to do with them

The data files are organized by topic and OpenStreetMap tag:
* `data/brands/*` - Source files for each kind of branded business, organized by OpenStreetMap tag
  * `amenity/*.json`
  * `leisure/*.json`
  * `shop/*.json`
  * and so on…
 -->

### Category file contents

Each category file contains:
- `properties` - Object containing category-wide properties
- `items` - Array containing the items in the category

For example `brands/amenity/fast_food.json` _(comments added for clarity)_:

```js
"properties": {                           // CATEGORY PROPERTIES:
  "path": "brands/amenity/fast_food"      // "path" - the tree/key/value path for this category
  …
},
"items": [                                // An array of items belonging to this category
  …
  {                                         // ITEM PROPERTIES:
    "displayName": "McDonald's",            // "displayName" - Name to display in summary screens and lists
    "id": "mcdonalds-658eea",               // "id" - a unique identifier added and generated automatically
    "locationSet": {"include": ["001"]},    // "locationSet" - defines where this brand is valid ("001" = worldwide)
    "tags": {                               // "tags" - OpenStreetMap tags that every McDonald's should have
      "amenity": "fast_food",               //   The OpenStreetMap tag for a "fast food" restaurant
      "brand": "McDonald's",                //   `brand` - Brand name in the local language (English)
      "brand:wikidata": "Q38076",           //   `brand:wikidata` - Universal Wikidata identifier
      "cuisine": "burger",                  //   `cuisine` - What kind of fast food is served here
      "name": "McDonald's"                  //   `name` - Display name, also in the local language (English)
    }
  },
  …
```

There may also be items for McDonald's in other languages!
For example, this is how McDonald's should be mapped in Japan:

```js
  …
  {                                         // ITEM PROPERTIES:
    "displayName": "マクドナルド",            // "displayName" - Name to display in summary screens and lists
    "id": "マクドナルド-3e7699",              // "id" - a unique identifier added and generated automatically
    "locationSet": { "include": ["jp"] },   // "locationSet" - defines where this brand is valid ("jp" = Japan)
    "tags": {
      "amenity": "fast_food",
      "brand": "マクドナルド",                // `brand` - Brand name in the local language (Japanese)
      "brand:en": "McDonald's",             // `brand:en` - For non-English brands, tag the English version too
      "brand:ja": "マクドナルド",             // `brand:ja` - Add at least one `brand:xx` tag that matches `brand`
      "brand:wikidata": "Q38076",           // `brand:wikidata` - Same Universal wikidata identifier
      "cuisine": "burger",
      "name": "マクドナルド",                 // `name` - Display name, also in the local language (Japanese)
      "name:en": "McDonald's"               // `name:en` - For non-English names, tag the English version too
      "name:ja": "マクドナルド",              // `name:ja` - Add at least one `name:xx` tag that matches `name`
    }
  },
  …
```

&nbsp;

#### Item properties

##### `displayName` (required)

The `displayName` can contain anything, but it should be a short text appropriate for display in lists or as preset names in editor software.  This is different from the OpenStreetMap `name` tag.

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

##### `id` (generated)

Each item has a unique `id` generated for it.
When adding new data, you don't need to add an `id`.
Running `npm run build` will generate the `id` automatically. 
If you don't know how to run `npm run build` don't worry: a maintainer will be able to run it for you.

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

- Strings recognized by the [country-coder library](https://github.com/ideditor/country-coder#readme).<br/>
  These include [ISO 3166-1 2 or 3 letter country codes](https://en.wikipedia.org/wiki/List_of_countries_by_United_Nations_geoscheme), [UN M.49 numeric codes](https://en.wikipedia.org/wiki/UN_M49), and supported Wikidata QIDs.<br/>
  _Examples: `"de"`, `"001"`, `"conus"`, `"gb-sct"`, `"Q620634"`_<br/>
  👉 A current list of supported codes can be found at <https://ideditor.codes><br/>
  👉 See below for US States and international regions.

- Filenames for custom `.geojson` features. If you want to use your own features, you need to add them under the `features/*` folder of this project (see [Feature Files](Feature-Files) for details)<br/>
  Each `Feature` must have an `id` that ends in `.geojson`.<br/>
  _Examples: `"de-hh.geojson"`, `"us-nj.geojson"`_

- Circular areas defined as `[longitude, latitude, radius?]` Array.<br/>
  Radius is specified in kilometers and is optional. If not specified, it will default to a 25km radius.<br/>
  _Examples: `[8.67039, 49.41882]`, `[-88.3726, 39.4818, 32]`_


**`locationSet` Tips:**
- The M49 code for the whole world is `"001"`
- A current list of supported codes can be found at <https://ideditor.codes>
- You can view examples and learn more about working with `locationSets` in the [@ideditor/location-conflation](https://github.com/ideditor/location-conflation/blob/main/README.md) project.
- You can test locationSets on this interactive map:  https://location-conflation.com/

**States within the United States**

The NSI project already has `.geojson` files for [each state within the USA](https://github.com/osmlab/name-suggestion-index/tree/main/features/us). These state names follow the [ISO 3166-2:US](https://en.wikipedia.org/wiki/ISO_3166-2:US) standard, so if you wish to assign an area for [Florida](https://location-conflation.com/?locationSet=%7B%22include%22%3A%5B%22us-fl.geojson%22%5D%7D&referrer=nsi), you may use the `.geojson` file `us-fl.geojson`, for example:

```js
"locationSet": {"include": ["us-fl.geojson"]}
```

You can also use multiple states if need be, such as [Florida & Georgia](https://location-conflation.com/?locationSet=%7B%22include%22%3A%5B%22us-ga.geojson%22%2C%22us-fl.geojson%22%5D%7D&referrer=nsi), for example:

```js
"locationSet": {"include": ["us-ga.geojson","us-fl.geojson"]}
```

Or exclude states, such as everywhere in the [USA except for Florida & Georgia](https://location-conflation.com/?locationSet=%7B%22include%22%3A%20%5B%22us%22%5D%2C%20%22exclude%22%3A%5B%22us-ga.geojson%22%2C%22us-fl.geojson%22%5D%7D&referrer=nsi) for example:

```js
"locationSet": {
  "include": ["us"],
  "exclude": ["us-ga.geojson","us-fl.geojson"]
}
```

The two exceptions are Alaska and Hawaii, which are built-in to the [country-coder](https://github.com/ideditor/country-coder) project, and can be referenced directly without the `.geojson` file extension, for example:

```js
"locationSet": {"include": ["us-ak"]}
"locationSet": {"include": ["us-hi"]}
```

**Features outside of the United States**

Similar to US States, other areas of the world have their own internal (or administrative) borders, which can be referred to as either States, Provinces, Regions, Counties, Districts, etc. Some of these are already available within the NSI, and follow the local area's [ISO_3166-2](https://en.wikipedia.org/wiki/ISO_3166-2) naming conventions.

**List of available ISO_3166-2 compatible Features**

Below is a simplified list of available [ISO_3166-2](https://en.wikipedia.org/wiki/ISO_3166-2) compatible features within the NSI, which all require a `.geojson` extension, with a couple of exceptions where the `.geojson` extension is not needed.

|Location|Features|ISO Standard|Examples|Exceptions|
|-|-|-|:---:|:---:|
|[Australia](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27au%27%5D%20%7D&referrer=nsi)|[States within Australia](https://github.com/osmlab/name-suggestion-index/tree/main/features/au)|[ISO_3166-2:AU](https://en.wikipedia.org/wiki/ISO_3166-2:AU)|Queensland ([au-qld.geojson](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27au-qld.geojson%27%5D%20%7D&referrer=nsi))<br>Victoria ([au-vic.geojson](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27au-vic.geojson%27%5D%20%7D&referrer=nsi))|Tazmania ([au-tas](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27au-tas%27%5D%20%7D&referrer=nsi))|
|[Austria](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27at%27%5D%20%7D&referrer=nsi)|[States of Austria](https://github.com/osmlab/name-suggestion-index/tree/main/features/at)|[ISO 3166-2:AT](https://en.wikipedia.org/wiki/ISO_3166-2:AT)|Vienna ([at-9.geojson](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27at-9.geojson%27%5D%20%7D&referrer=nsi)) <br> Carinthia ([at-2.geojson](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27at-2.geojson%27%5D%20%7D&referrer=nsi))|None
|[Canada](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27ca%27%5D%20%7D&referrer=nsi)|[Canadian Provinces](https://github.com/osmlab/name-suggestion-index/tree/main/features/ca)|[ISO_3166-2:CA](https://en.wikipedia.org/wiki/ISO_3166-2:CA)|Alberta ([ca-ab.geojson](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27ca-ab.geojson%27%5D%20%7D&referrer=nsi))<br>Quebec ([ca-qc.geojson](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27ca-qc.geojson%27%5D%20%7D&referrer=nsi))|None|
|[France](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27fr%27%5D%20%7D&referrer=nsi)|[Regions within France](https://github.com/osmlab/name-suggestion-index/tree/main/features/fr)|[ISO_3166-2:FR](https://en.wikipedia.org/wiki/ISO_3166-2:FR)|Île-de-France ([fr-idf.geojson](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27fr-idf.geojson%27%5D%20%7D&referrer=nsi))<br>Provence-Alpes-Côte-d’Azur ([fr-pac.geojson](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27fr-pac.geojson%27%5D%20%7D&referrer=nsi))|None|
|[Germany](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27de%27%5D%20%7D&referrer=nsi)|[States within Germany](https://github.com/osmlab/name-suggestion-index/tree/main/features/de)|[ISO_3166-2:DE](https://en.wikipedia.org/wiki/ISO_3166-2:DE)|Berlin ([de-be.geojson](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27de-be.geojson%27%5D%20%7D&referrer=nsi))<br>Hessen ([de-he.geojson](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27de-he.geojson%27%5D%20%7D&referrer=nsi))|None|
|[Japan](https://location-conflation.com/?locationSet=%7B%22include%22%3A%5B%22jp%22%5D%7D&referrer=nsi)|[Prefectures of Japan](https://github.com/osmlab/name-suggestion-index/tree/main/features/jp)|[ISO 3166-2:JP](https://en.wikipedia.org/wiki/ISO_3166-2:JP)|Chiba ([jp-12.geojson](https://location-conflation.com/?locationSet=%7B%22include%22%3A%5B%22jp-12.geojson%22%5D%7D&referrer=nsi)) <br> Aichi ([jp-23.geojson](https://location-conflation.com/?locationSet=%7B%22include%22%3A%5B%22jp-23.geojson%22%5D%7D&referrer=nsi))|None
|[New Zealand](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27nz%27%5D%20%7D&referrer=nsi)|[Regions within New Zealand](https://github.com/osmlab/name-suggestion-index/tree/main/features/nz)|[ISO_3166-2:NZ](https://en.wikipedia.org/wiki/ISO_3166-2:NZ)|Marlborough ([nz-mbh.geojson](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27nz-mbh.geojson%27%5D%20%7D&referrer=nsi))<br>Wellington ([nz-wgn.geojson](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27nz-wgn.geojson%27%5D%20%7D&referrer=nsi))|None|
|[United States](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27us%27%5D%20%7D&referrer=nsi)|[States within the United States](https://github.com/osmlab/name-suggestion-index/tree/main/features/us)|[ISO_3166-2:US](https://en.wikipedia.org/wiki/ISO_3166-2:US)|New Jersey ([us-nj.geojson](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27us-nj.geojson%27%5D%20%7D&referrer=nsi))<br>California ([us-ca.geojson](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27us-ca.geojson%27%5D%20%7D&referrer=nsi))|Alaska ([us-ak](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27us-ak%27%5D%20%7D&referrer=nsi))<br>Hawaii ([us-hi](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27us-hi%27%5D%20%7D&referrer=nsi))|

There is partial support for Counties in [Great Britain (UK)](https://github.com/osmlab/name-suggestion-index/tree/main/features/gb) which follow the [ISO_3166-2:GB](https://en.wikipedia.org/wiki/ISO_3166-2:GB) standard. One exception is `gb-lon.geojson`, which represents London as a whole, but `gb-lon` isn't part of the [ISO_3166-2:GB](https://en.wikipedia.org/wiki/ISO_3166-2:GB) standard, as each London Borough has its own ISO value.

##### `tags` (required)

Each item requires a `tags` value.  This is just an Object containing all the OpenStreetMap tags that should be set on the feature.

Note for brands, that common tags with additional details such as "website" or "facebook" is not accepted directly. Instead a tag referencing the brand's [wikidata](https://www.wikidata.org/) entry ("[brand:wikidata](https://wiki.openstreetmap.org/wiki/Key:brand:wikidata)") containing those details can be included. If no such exists, consider [adding it](https://www.wikidata.org/wiki/Special:NewItem).

Offen related Wikidata property:
+ [P856-official website](https://www.wikidata.org/wiki/Property:P856)
+ [P2002-Twitter username](https://www.wikidata.org/wiki/Property:P2002) (don't include `@` symbol)
+ [P2013-Facebook ID](https://www.wikidata.org/wiki/Property:P2013) (everything that follows URL part 'https://www.facebook.com/')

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

&nbsp;

#### Identical names, multiple brands

Sometimes multiple brands use the same name - this is okay!

Make sure each entry has a distinct `locationSet`, and the index will generate unique identifiers for each one.

You should also give each entry a unique `displayName`, so everyone can tell them apart.


```js
  {
    "displayName": "Price Chopper (Kansas City)",
    "id": "pricechopper-9554e9",
    "locationSet": { "include": ["price_chopper_ks_mo.geojson"] },
    "tags": {
      "brand": "Price Chopper",
      "brand:wikidata": "Q7242572",
      "name": "Price Chopper",
      "shop": "supermarket"
    }
  },
  {
    "displayName": "Price Chopper (New York)",
    "id": "pricechopper-f86a3e",
    "locationSet": { "include": ["price_chopper_ny.geojson"] },
    "tags": {
      "brand": "Price Chopper",
      "brand:wikidata": "Q7242574",
      "name": "Price Chopper",
      "shop": "supermarket"
    }
  },
```


&nbsp;
<!-- &nbsp;

## What you can do

### :building_construction: &nbsp; Building the project

To rebuild the index, run:
* `npm run build`

This will output a lot of warnings, which you can help fix!
 -->

<!--
### :hocho: &nbsp; Remove generic names

Some of the common names in the index might not actually be brand names. We want to remove these
generic words from the index, so they are not suggested to mappers.

For example, "Универмаг" is just a Russian word for "Department store":

```js
"path": "brands/shop/department_store",
"items": [
  …
  {
    "displayName": "Универмаг",
    "id": "универмаг-d5eaac",
    "locationSet": { "include": ["ru"] },
    "tags": {
      "brand": "Универмаг",
      "name": "Универмаг",
      "shop": "department_store"
    }
  },
  …
```

To remove this generic name:
1. Delete the item from the appropriate file, in this case `data/brands/shop/department_store.json`
2. Edit `config/genericWords.json`. Add a regular expression matching the generic name.
3. Run `npm run build` - if the filter is working, the name will not be put back into `data/brands/shop/department_store.json`
4. `git diff` - to make sure that the items you wanted to discard are gone (and no others are affected)
5. If all looks ok, submit a pull request with your changes.

-->
