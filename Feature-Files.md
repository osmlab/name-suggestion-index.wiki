**Feature files** are optional `.geojson` files found under the `features/` folder.

Each feature file defines a custom region (aka [geofence](https://en.wikipedia.org/wiki/Geo-fence)). These can then be referenced by the `locationSet` property of [[index items|Item Property Reference#locationset]] to specify where a brand or organization is considered valid.

The `features/` folder is organized by country:
- `features/*`
  - `us/US-NJ.geojson`
  - `ca/CA-QC.geojson`
  - and so on…

See [[Regional Features]] for information on which countries and regions already have custom features.

## Naming conventions
When naming a `.geojson` file, consider if the area you've drawn matches an existing [ISO 3166-2](https://en.wikipedia.org/wiki/ISO_3166-2) area. For example, if you're adding a `.geojson` for Alberta in Canada, then the [ISO 3166-2:CA](https://en.wikipedia.org/wiki/ISO_3166-2:CA) value for the province (`CA-AB`) would be the ideal filename. As such, the existing feature for Alberta is located at [CA-AB.geojson](https://github.com/osmlab/name-suggestion-index/blob/main/features/ca/CA-AB.geojson).

## File contents

Each file should contain a single GeoJSON `Feature`.  (Note: A `FeatureCollection` containing a single `Feature` is ok too - the build script can handle this.)

Only `Polygon` and `MultiPolygon` geometries are supported.

The [[build script|Info for Maintainers#building-the-index]] will automatically generate an `id` property to match the filename. The `id` will be an all-lowercase version of the filename, and is used by the `locationSet` property of [[index items|Item Property Reference#locationset]] to reference features.

Feature files look like this:

```js
{
  "type": "Feature",
  "id": "us-nj.geojson",
  "properties": {},
  "geometry": {
    "type": "Polygon",
    "coordinates": […]
  }
}
```

## Data sources
- Prefer OpenStreetMap boundaries, simplified for NSI.
- Other sources are fine if anyone in any country can use, modify and redistribute them. Avoid data limited to one country, to non-commercial use, or to approved users. (See [#13236](https://github.com/osmlab/name-suggestion-index/pull/13236) for an example.)
- Name the source and its license in your pull request.

## GeoJSON Protips

- There are many online tools to create or modify `.geojson` files.
- You can draw and edit GeoJSON polygons with [geojson.io](http://geojson.io) - (Editing MultiPolygons does not work in drawing mode, but you can edit the code directly).
- You can get the geometry of a given OSM relation with [polygons.openstreetmap.fr](https://polygons.openstreetmap.fr/)
- You can simplify GeoJSON files with [mapshaper.org](https://mapshaper.org/)
- [[A step-by-step tutorial on how to create and edit GeoJSON files using QGIS|Creating and Editing Feature Files]]
- [More than you ever wanted to know about GeoJSON](https://macwright.org/2015/03/23/geojson-second-bite.html)

