Not all canonical chains in the world can be accurately divided into specific categories such as brand/operator. It's not always clear if an entity is notable enough to be added to the index. Sometimes it's difficult to determine what language or set of data to use. Ambiguity always exists. 

Therefore, we often need community discussion and the judgment of the maintainer to determine what the best course of action is for the NSI.

The following is a list of some classic cases to help contributors and new maintainers judge.

---

# Notability

At least 30 locations (brands/operators) or instances (flags/transit networks) globally are recommended before including an entity in NSI. This threshold may be lower in some situations such as in a OSM data shortage region, where at least 10 elements (currently or will have in the future) is the recommended threshold.

In any case, entities must have a page on [[Wikidata|Glossary#wikidata]] to be fully integrated into the NSI, and to show up in editors that use NSI as a reference for tag presets (e.g., OSM's iD editor). As a result, new entity suggestions that do not include a [[Wikidata tag|Adding Wikidata Tags]] (`*:wikidata`) will probably not be accepted.

The [[nsi_collector project|Info for Maintainers#collecting-names-from-the-osm-planet]] has a threshold of 50 entries in `planet.osm` (global presence in OSM data) to include a name in its data. See [collect_osm.js#L33-L39](https://github.com/ideditor/nsi-collector/blob/0594a6049c45e3bb91a96d6d29b443b164aff360/collect_osm.js#L33-L39) (how this data is used is unclear, it seems to have been an early method to populate NSI as it seems to not be updated regularly any more).


See also discussions in [#9002](https://github.com/osmlab/name-suggestion-index/discussions/9002) and [#9052](https://github.com/osmlab/name-suggestion-index/pull/9052).

---

# Specific Key & Value

## Brand or Operator?

* https://github.com/osmlab/name-suggestion-index/issues/5625#issuecomment-958218478
* https://github.com/osmlab/name-suggestion-index/pull/5924#issuecomment-999635804

## Restaurant or Cafe?

Waiting......

## Is an amenity a restaurant or fast_food?

* amenity=restaurant for a place where a host seats you and a waiter takes your order (aka "table service")
* amenity=fast_food for a place where you order food from a counter (includes ["fast casual"](https://en.wikipedia.org/wiki/Fast_casual_restaurant) style)

See [comment to #4987](https://github.com/osmlab/name-suggestion-index/pull/4987#issuecomment-803636623) and OSM wiki for [sustenance amenities](https://wiki.openstreetmap.org/wiki/Key:amenity#Sustenance), [restaurant amenities](https://wiki.openstreetmap.org/wiki/Tag:amenity%3Drestaurant) & [fast_food amenities](https://wiki.openstreetmap.org/wiki/Tag:amenity%3Dfast_food). 

## Attitude about adding `vegetarian` and `vegan` key:

* https://github.com/osmlab/name-suggestion-index/pull/4855 (A long time discuss about those 2 tag)
* Rejected case: https://github.com/osmlab/name-suggestion-index/pull/5727
* Merged case: https://github.com/osmlab/name-suggestion-index/pull/5801

## Can we add `website` or `phone`?

No. See [[Item Property Reference|Item Property Reference#tags]] for detailed information.

## Can we add `wikipedia`?

> [!warning]
> **April 2022 Update**
> 
> The use of `*:wikipedia` tag has been discontinued ([issue #6481](https://github.com/osmlab/name-suggestion-index/issues/6481))

No. See <https://github.com/osmlab/name-suggestion-index/commit/e3d25ab090e60f2a0eb4324230f79c2a30535bbd> for more information.

## Can we add `payment`?

Yes, but entries must "stick to a minimalistic set of tags".

See [#6703](https://github.com/osmlab/name-suggestion-index/pull/6703)

Also there are some situations which don't need payment: [#4696](https://github.com/osmlab/name-suggestion-index/issues/4696) [#4105](https://github.com/osmlab/name-suggestion-index/issues/4105) [#4976](https://github.com/osmlab/name-suggestion-index/issues/4976) [#6701](https://github.com/osmlab/name-suggestion-index/issues/6701)

## How many `cuisine`/`clothes` should I add?

Only those values that represent the restaurant or clothing store's defining specialty or theme. You don't need to copy the menu or wardrobe list; after all, NSI isn't a food delivery or fashion website.

## What about amenity related tag such as `WLAN`/`wheelchair`?

I don't know

## What about tags that require an on ground survey?

Like `outdoor_seating` or `smoking`? See comments to [#7269](https://github.com/osmlab/name-suggestion-index/issues/7269#issuecomment-1298408128).

---

# Localized topics
## Language of an entry

Currently, the decision of which language to use for an entry is mostly based on https://wiki.openstreetmap.org/wiki/Multilingual_names. This is not a hard and fast rule, though, and it may vary from case to case.

## Should I use the Wikidata entry of a local branch of a brand or the global brand if both exist？

The local branch's Wikidata entry is OK if it has more correct data associated. See [PR #7812 for addition of local McDonald's Wikidata](https://github.com/osmlab/name-suggestion-index/pull/7812).