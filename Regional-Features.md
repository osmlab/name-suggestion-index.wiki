The NSI project has a collection of `.geojson` features corresponding to the internal or administrative borders of several countries for use with the [`locationSet` property](Item-Property-Reference#locationset). These features represent a country's subdivisions, which can be referred to as either "states", "provinces", "regions", "counties", "districts", etc. The features use the local area's [ISO 3166-2](https://en.wikipedia.org/wiki/ISO_3166-2) naming conventions for their file names and `id` values.


## List of available ISO 3166-2 compatible features
Below is a simplified, non-exhaustive list of available [ISO 3166-2](https://en.wikipedia.org/wiki/ISO_3166-2) compatible features within the NSI, which all require the `.geojson` extension when referenced. The table also lists a couple of exceptions where the `.geojson` extension is not needed; these subdivisions are built-in to the [country-coder](https://github.com/rapideditor/country-coder) project and thus can be referenced directly without the `.geojson` file extension. For a full list of available features, please [browse the NSI's features folder](https://github.com/osmlab/name-suggestion-index/tree/main/features).

|Location|Features|ISO Standard|Examples|Exceptions|
|-|-|-|:---:|:---:|
|[Australia](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27au%27%5D%20%7D&referrer=nsi)|[States within Australia](https://github.com/osmlab/name-suggestion-index/tree/main/features/au)|[ISO 3166-2:AU](https://en.wikipedia.org/wiki/ISO_3166-2:AU)|Queensland ([au-qld.geojson](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27au-qld.geojson%27%5D%20%7D&referrer=nsi))<br>Victoria ([au-vic.geojson](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27au-vic.geojson%27%5D%20%7D&referrer=nsi))|Tazmania ([au-tas](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27au-tas%27%5D%20%7D&referrer=nsi))|
|[Austria](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27at%27%5D%20%7D&referrer=nsi)|[States of Austria](https://github.com/osmlab/name-suggestion-index/tree/main/features/at)|[ISO 3166-2:AT](https://en.wikipedia.org/wiki/ISO_3166-2:AT)|Vienna ([at-9.geojson](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27at-9.geojson%27%5D%20%7D&referrer=nsi)) <br> Carinthia ([at-2.geojson](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27at-2.geojson%27%5D%20%7D&referrer=nsi))|None
|[Canada](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27ca%27%5D%20%7D&referrer=nsi)|[Canadian Provinces](https://github.com/osmlab/name-suggestion-index/tree/main/features/ca)|[ISO 3166-2:CA](https://en.wikipedia.org/wiki/ISO_3166-2:CA)|Alberta ([ca-ab.geojson](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27ca-ab.geojson%27%5D%20%7D&referrer=nsi))<br>Quebec ([ca-qc.geojson](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27ca-qc.geojson%27%5D%20%7D&referrer=nsi))|None|
|[France](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27fr%27%5D%20%7D&referrer=nsi)|[Regions within France](https://github.com/osmlab/name-suggestion-index/tree/main/features/fr)|[ISO 3166-2:FR](https://en.wikipedia.org/wiki/ISO_3166-2:FR)|Île-de-France ([fr-idf.geojson](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27fr-idf.geojson%27%5D%20%7D&referrer=nsi))<br>Provence-Alpes-Côte-d’Azur ([fr-pac.geojson](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27fr-pac.geojson%27%5D%20%7D&referrer=nsi))|None|
|[Germany](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27de%27%5D%20%7D&referrer=nsi)|[States within Germany](https://github.com/osmlab/name-suggestion-index/tree/main/features/de)|[ISO 3166-2:DE](https://en.wikipedia.org/wiki/ISO_3166-2:DE)|Berlin ([de-be.geojson](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27de-be.geojson%27%5D%20%7D&referrer=nsi))<br>Hessen ([de-he.geojson](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27de-he.geojson%27%5D%20%7D&referrer=nsi))|None|
|[Japan](https://location-conflation.com/?locationSet=%7B%22include%22%3A%5B%22jp%22%5D%7D&referrer=nsi)|[Prefectures of Japan](https://github.com/osmlab/name-suggestion-index/tree/main/features/jp)|[ISO 3166-2:JP](https://en.wikipedia.org/wiki/ISO_3166-2:JP)|Chiba ([jp-12.geojson](https://location-conflation.com/?locationSet=%7B%22include%22%3A%5B%22jp-12.geojson%22%5D%7D&referrer=nsi)) <br> Aichi ([jp-23.geojson](https://location-conflation.com/?locationSet=%7B%22include%22%3A%5B%22jp-23.geojson%22%5D%7D&referrer=nsi))|None
|[New Zealand](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27nz%27%5D%20%7D&referrer=nsi)|[Regions within New Zealand](https://github.com/osmlab/name-suggestion-index/tree/main/features/nz)|[ISO 3166-2:NZ](https://en.wikipedia.org/wiki/ISO_3166-2:NZ)|Marlborough ([nz-mbh.geojson](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27nz-mbh.geojson%27%5D%20%7D&referrer=nsi))<br>Wellington ([nz-wgn.geojson](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27nz-wgn.geojson%27%5D%20%7D&referrer=nsi))|None|
|[United States](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27us%27%5D%20%7D&referrer=nsi)|[States within the United States](https://github.com/osmlab/name-suggestion-index/tree/main/features/us)|[ISO 3166-2:US](https://en.wikipedia.org/wiki/ISO_3166-2:US)|New Jersey ([us-nj.geojson](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27us-nj.geojson%27%5D%20%7D&referrer=nsi))<br>California ([us-ca.geojson](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27us-ca.geojson%27%5D%20%7D&referrer=nsi))|Alaska ([us-ak](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27us-ak%27%5D%20%7D&referrer=nsi))<br>Hawaii ([us-hi](https://location-conflation.com/?locationSet=%7B%20include%3A%20%5B%27us-hi%27%5D%20%7D&referrer=nsi))|

There is partial support for Counties in [Great Britain (UK)](https://github.com/osmlab/name-suggestion-index/tree/main/features/gb) which follow the [ISO 3166-2:GB](https://en.wikipedia.org/wiki/ISO_3166-2:GB) standard. One exception is `gb-lon.geojson`, which represents London as a whole, but `gb-lon` isn't part of the [ISO 3166-2:GB](https://en.wikipedia.org/wiki/ISO_3166-2:GB) standard, as each London Borough has its own ISO value.

## Using the features
The file names of the regional features follow the [ISO 3166-2](https://en.wikipedia.org/wiki/ISO_3166-2) standard for that country; e.g., `US-FL.geojson` for the feature representing the [US state of Florida](https://location-conflation.com/?locationSet=%7B%22include%22%3A%5B%22us-fl.geojson%22%5D%7D&referrer=nsi). If you wish to assign a `locationSet` area confined to a single region, you may use the `id` of the `.geojson` feature for that region, such as `us-fl.geojson` for Florida (note the difference in case from the feature's file name). For example:

```js
"locationSet": {"include": ["us-fl.geojson"]}
```

You can also use multiple regions if need be, such as [Florida & Georgia](https://location-conflation.com/?locationSet=%7B%22include%22%3A%5B%22us-ga.geojson%22%2C%22us-fl.geojson%22%5D%7D&referrer=nsi), for example:

```js
"locationSet": {"include": ["us-ga.geojson","us-fl.geojson"]}
```

Or exclude regions, such as everywhere in the [USA except for Florida & Georgia](https://location-conflation.com/?locationSet=%7B%22include%22%3A%20%5B%22us%22%5D%2C%20%22exclude%22%3A%5B%22us-ga.geojson%22%2C%22us-fl.geojson%22%5D%7D&referrer=nsi) for example:

```js
"locationSet": {
  "include": ["us"],
  "exclude": ["us-ga.geojson","us-fl.geojson"]
}
```

As previously mentioned, the subdivisions built-in to the [country-coder](https://github.com/rapideditor/country-coder) project can be referenced directly without the `.geojson` file extension:

```js
"locationSet": {"include": ["us-ak"]}
"locationSet": {"include": ["us-hi"]}
```

## Adding and editing features
See [[Creating and Editing Feature Files]] for guidance on how to add new features or edit existing features using [QGIS](https://www.qgis.org/).