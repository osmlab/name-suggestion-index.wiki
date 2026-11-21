The `name-suggestion-index` package is an ES module. Loading it with `require()` needs Node 20.19+ or 22.12+.
TypeScript types are included. Bun loads the TypeScript source directly, and browsers can use `dist/js/nsi.iife.js`, which defines a global `nsi` object.

```bash
% bun add name-suggestion-index     # or npm, pnpm, yarn…
```

## Exports

- `Matcher` - Matches OpenStreetMap tags and names against the index (see below)
- `simplify(str)` - Normalizes a name for matching: lowercase, without whitespace, punctuation or diacritics
- `stemmer(str)` - Like `simplify`, but first removes a few noise words such as "bank", "store" or "express", to catch near-duplicate names
- `buildIDPresets(data, options)` - Builds iD-style presets from the index, for editors that make their own
- `buildJOSMPresets(data, options)` - Builds the JOSM presets XML
- Types for the index data, such as `NsiItem`, `NsiCategory` and `MatchHit`

## Using the Matcher

The matcher needs the index (`dist/json/nsi.json`) and, for location-aware matching, the custom features (`dist/json/featureCollection.json`) loaded into a [LocationConflation](https://github.com/rapideditor/location-conflation) instance.

```js
import LocationConflation from '@rapideditor/location-conflation';
import { Matcher } from 'name-suggestion-index';
import nsiJSON from 'name-suggestion-index/dist/json/nsi.json' with { type: 'json' };
import featuresJSON from 'name-suggestion-index/dist/json/featureCollection.json' with { type: 'json' };

const matcher = new Matcher();
matcher.buildMatchIndex(nsiJSON.nsi);
matcher.buildLocationIndex(nsiJSON.nsi, new LocationConflation(featuresJSON));

// match(key, value, name, [lon, lat]?)
const hits = matcher.match('amenity', 'restaurant', "Mc Donald's", [-73.99, 40.73]);
// [{ match: 'primary', itemID: 'mcdonalds-d35a75', kv: 'amenity/fast_food', nsimple: 'mcdonalds', area: 511207893.4 }, …]
```

`match()` returns `null` if nothing matched. Otherwise it returns an array of hits:
- `primary` hits (the name matched a tag like `name` or `name:xx`) come before `alternate` hits (it matched a tag like `brand` or `alt_name`, or a `matchNames` entry). Each points to an item by `itemID`, which you can look up in the `items` of `nsiJSON.nsi`.
- Within each group, hits are sorted by the `area` of the item's `locationSet` in km². If you pass a `[lon, lat]`, only items valid there are returned, most local first. Without one, the most widespread come first.
- An `excludeGeneric` or `excludeNamed` hit means the name is a generic word, or a common name that isn't a brand.

Tags that are in the same match group (`config/matchGroups.json`) match each other, which is why `amenity=restaurant` found the `amenity/fast_food` McDonald's above.
