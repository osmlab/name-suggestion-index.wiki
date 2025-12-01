Not all canonical chains in the world can be accurately divided into specific categories such as brand/operator. It's not always clear if an entity is notable enough to be added to the index. Sometimes it's difficult to determine what language or set of data to use. Ambiguity always exists. 

Therefore, we often need community discussion and the judgment of the maintainer to determine what the best course of action is for the NSI.

The following is a list of some classic cases to help contributors and new maintainers judge.

---

# Notability

At least 30 locations (brands/operators) or instances (flags/transit networks) globally are recommended before including an entity in NSI. This threshold may be lower in some situations such as in a OSM data shortage region, where at least 10 elements (currently or will have in the future) is the recommended threshold.

In any case, entities must have a page on [[Wikidata|Glossary#wikidata]] to be fully integrated into the NSI, and to show up in editors that use NSI as a reference for tag presets (e.g., OSM's iD editor). As a result, new entity suggestions that do not include a [[Wikidata tag|Adding Wikidata Tags]] (`*:wikidata`) will probably not be accepted.

The [[nsi-collector project|Info for Maintainers#collecting-names-from-the-osm-planet]] uses `planet.osm` (a global summary of OSM data) to automatically add names/brands, operators, and transit networks to the NSI if they are not already present in the index and they meet specific usage thresholds in OSM. The inclusion threshold is set to 50 entries for names and brands, and to 10 entries for operators and transit networks. (See [collect_osm.js#L33-L39](https://github.com/ideditor/nsi-collector/blob/0594a6049c45e3bb91a96d6d29b443b164aff360/collect_osm.js#L33-L39).)

See also discussions in [#8399](https://github.com/osmlab/name-suggestion-index/discussions/8399), [#9002](https://github.com/osmlab/name-suggestion-index/discussions/9002) and [#9052](https://github.com/osmlab/name-suggestion-index/pull/9052).

For batch new creation of administration flag, keep only first level administration region (such as state in America, prefecture in Japan, province in China), such as [#11139](https://github.com/osmlab/name-suggestion-index/pull/11139)

---

# Common situations and scenarios

Many common issues were compiled into a list at [#2099](https://github.com/osmlab/name-suggestion-index/issues/2099).

---

# Determining keys and values

## Should an entry be under `brands` or `operators`?
See discussions at [#5625](https://github.com/osmlab/name-suggestion-index/issues/5625#issuecomment-958218478) and [#5924](https://github.com/osmlab/name-suggestion-index/pull/5924#issuecomment-999635804).

## Is an amenity a `restaurant` or `cafe`?

_(discussion examples needed)_

## Is an amenity a `restaurant` or `fast_food`?

* amenity=restaurant for a place where a host seats you and a waiter takes your order (aka "table service")
* amenity=fast_food for a place where you order food from a counter (includes ["fast casual"](https://en.wikipedia.org/wiki/Fast_casual_restaurant) style)

See [comment to #4987](https://github.com/osmlab/name-suggestion-index/pull/4987#issuecomment-803636623) and OSM wiki for [sustenance amenities](https://wiki.openstreetmap.org/wiki/Key:amenity#Sustenance), [restaurant amenities](https://wiki.openstreetmap.org/wiki/Tag:amenity%3Drestaurant) and [fast_food amenities](https://wiki.openstreetmap.org/wiki/Tag:amenity%3Dfast_food).

## How many `cuisine`/`clothes` values should I add?

Only those values that represent the restaurant or clothing store's defining specialty or theme. You don't need to copy the menu or wardrobe list; after all, NSI isn't a food delivery or fashion website.

---

# Adding specific keys

| `key` | Allowed? | Reference/links to further information |
| --- | --- | --- |
| amenity related tags such as `WLAN` / `wheelchair` | generally no | [#10456](https://github.com/osmlab/name-suggestion-index/pull/10456) |
| contact tags like `website` or `phone` | no | [[Item Property Reference#tags]]
| tags that require an on ground survey, such as `outdoor_seating` or `smoking` | case-by-case basis | [#7269](https://github.com/osmlab/name-suggestion-index/issues/7269#issuecomment-1298408128), [#10306](https://github.com/osmlab/name-suggestion-index/pull/10306#issuecomment-2699169091) |
| `drink:*` | generally no | [#8270 (review)](https://github.com/osmlab/name-suggestion-index/pull/8270#pullrequestreview-1485814869), although a single instance of the tag may be useful for branded beverage vending machines ([#3571](https://github.com/osmlab/name-suggestion-index/pull/3571)) |
| `old_name` | generally no | [#9738](https://github.com/osmlab/name-suggestion-index/pull/9738) (discussion that led to an accepted case); [#9939](https://github.com/osmlab/name-suggestion-index/pull/9939) (discussion that led to `matchNames` being used instead) |
| `operator` / `operator:*` for brands | generally no | [#9716](https://github.com/osmlab/name-suggestion-index/pull/9716), [#9989](https://github.com/osmlab/name-suggestion-index/pull/9989), [#10131](https://github.com/osmlab/name-suggestion-index/pull/10131) - use [Wikidata](https://github.com/osmlab/name-suggestion-index/wiki/Editing-Wikidata) to specify owners/operators of non-franchised brands (and to store information relating to said owners/operators), and edit OSM directly to specify owners/operators of individual locations of franchised brands; see row below for guidance on `operator:type` |
| `operator:type` | yes, for [specific categories](https://github.com/search?q=repo%3Aopenstreetmap%2Fid-tagging-schema%20operator%2Ftype&type=code) | [commit 85ae54e](https://github.com/osmlab/name-suggestion-index/commit/85ae54e7d0c80745b66b02b09dd1588bc9a60a70), [#10856](https://github.com/osmlab/name-suggestion-index/pull/10856#issuecomment-2774072483) - this tag should also be supplied for `operator` tags included inside `brand` presets in the relevant categories
| `payment` / `payment:*` | yes, within reason | Entries must "stick to a minimalistic set of tags" when using `payment` - see [#6703](https://github.com/osmlab/name-suggestion-index/pull/6703). Also, there are some situations which don't need payment: [#4696](https://github.com/osmlab/name-suggestion-index/issues/4696), [#4105](https://github.com/osmlab/name-suggestion-index/issues/4105), [#4976](https://github.com/osmlab/name-suggestion-index/issues/4976), [#6701](https://github.com/osmlab/name-suggestion-index/issues/6701) |
| `vegetarian` and `vegan` | case-by-case basis | [#4855](https://github.com/osmlab/name-suggestion-index/pull/4855) (a long discussion about those two tags); [#5727](https://github.com/osmlab/name-suggestion-index/pull/5727) (rejected case); [#5801](https://github.com/osmlab/name-suggestion-index/pull/5801) (merged case) |
| `wikipedia` / `*:wikipedia` | no | [#6481](https://github.com/osmlab/name-suggestion-index/issues/6481); [commit e3d25ab](https://github.com/osmlab/name-suggestion-index/commit/e3d25ab090e60f2a0eb4324230f79c2a30535bbd) |

---

# Localized topics
## Language of an entry

Currently, the decision of which language to use for an entry is mostly based on https://wiki.openstreetmap.org/wiki/Multilingual_names. This is not a hard and fast rule, though, and it may vary from case to case.

## Should I use the Wikidata entry of a local branch of a brand or the global brand if both exist？

The local branch's Wikidata entry is OK if it has more correct data associated. See [PR #7812 for addition of local McDonald's Wikidata](https://github.com/osmlab/name-suggestion-index/pull/7812).

## Itemized `locationSets` vs. specifying a "global" presence
This is up to the discretion of contributors and maintainers and should be evaluated on a per-item basis. As a general rule of thumb, if a `locationSet` for an entity can be narrowed to a few areas, this should be done to avoid potential overlapping with other entities that have the same name. Otherwise, if the name of the entity is unique enough, there is no harm in using the UN M49 code for "global" (`001`) as the `locationSet` if the alternative would be specifying a laundry list of various countries from around the world. From a technical standpoint, there is no difference in end-user performance when comparing a custom `locationSet` to using "`001`".

See discussion at [#7101](https://github.com/osmlab/name-suggestion-index/issues/7101).