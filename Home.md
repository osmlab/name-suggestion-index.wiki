**name-suggestion-index** - Canonical features for OpenStreetMap


### :bulb: &nbsp; About the name-suggestion-index

The goal of **name-suggestion-index** is to maintain a [canonical](https://en.wikipedia.org/wiki/Canonicalization)
list of common map features to promote consistent spelling and tagging in [OpenStreetMap](https://www.openstreetmap.org).

By _canonical_ we mean that this index contains the _most correct tags_ for each kind of feature.
Each item in the index is also linked to a [Wikidata](https://www.wikidata.org/) QID identifer.

Why this is useful:
- This helps people contribute to OpenStreetMap because they can pick common features from a list
(e.g. "McDonald's", "Starbucks", "Tesco") and not need to worry about the tags being added.
- We can support localization of the features, ("Starbucks", Старбакс", "星巴克"), by showing appropriate
labels for features in different parts of the world.
- Users of OpenStreetMap data can use and understand the data better when it is tagged consistently.
- By linking the features to Wikidata identifiers, we can show rich data alongside the map features (e.g. brand logos)

[Watch the video](https://2019.stateofthemap.us/program/sat/mapping-brands-with-the-name-suggestion-index.html)
from our talk at State of the Map US 2019 to learn more about this project!


### :world_map: &nbsp; About OpenStreetMap

[OpenStreetMap](https://openstreetmap.org) is a free, editable map of the whole world that is being built by volunteers.
Features on the map are defined using _tags_.  Each tag is a `key=value` pair of text strings.

For example, a McDonald's restaurant might have these tags:
```js
  "amenity": "fast_food",
  "cuisine": "burger",
  "name": "McDonald's",
  and more tags to record its address, opening hours, and so on…
```

The `amenity=fast_food` tag identifies it as a fast food restaurant.


### Browse the index

👉 You can browse the index at <https://nsi.guide/>.


### More Info

Check out the resources in the sidebar for documentation about the **name-suggestion-index** project:

#### For Contributors
- [Overview](Contributing)

#### For Developers
- [Distributed files](Dev#distributed-files)
- [Downloading the data](Dev#downloading-the-data)
- [API Reference](API-Reference)

#### For Maintainers
- [Info for Maintainers](Info-for-Maintainers)
