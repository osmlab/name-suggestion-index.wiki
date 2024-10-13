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

## How to Update State/Region GeoJSONs
_Originally posted by [@jdcarls2](https://github.com/jdcarls2) in [#5449 (comment)](https://github.com/osmlab/name-suggestion-index/pull/5449#issuecomment-942625255)_

Updating and refining boundaries between adjacent GeoJSONs is not too hard. It is recommended that users wishing to perform such edits use [QGIS](https://www.qgis.org/). While QGIS 3.20 is pictured below, the tools used have been in the application for many versions, and users who opt for the LTR will be as able to perform these edits as those on the latest release.

### Load the Data
Open a new project in QGIS. Browse to the repository in the **Browser** pane and find the features you wish to edit.

![Screenshot from 2021-10-13 12-08-29](https://user-images.githubusercontent.com/39384515/137180608-3d76bb66-9f8a-47e7-8214-594d0e47e7b3.png)

From there, you can simply drag the features into the map canvas. When adjusting a boundary, you **must** load all features which participate in that boundary. This will typically be between two or maybe three areas. While not strictly necessary, you may load *all* the features.

![Screenshot from 2021-10-13 12-14-10](https://user-images.githubusercontent.com/39384515/137181314-7a118b27-80b6-4b91-8e9a-90972ffb7358.png)

### Topological Editing / Snapping
This is what ensures your edits do not create overlaps or gaps, so it's *very important*. On the **Snapping Toolbar**, click the magnet icon to enable snapping. The toolbar may not be visible at first; go to **View** > **Toolbars** > **Snapping Toolbar** from the menu bar, or right-click the toolbar area and select the snapping toolbar from the context menu.

On the toolbar, you will see an icon with three ways joined by a shared node:

![image](https://user-images.githubusercontent.com/39384515/137183291-785d84ed-77f4-4b97-b46c-56f8b2802981.png)

Click this icon to enable topological editing.

### Enable Editing
In QGIS, there is an **Editing Toolbar**. (Look for the pencil icon.) With a layer selected in the **Layers** pane, click the pencil icon for *Toggle Editing*. You can also right-click the layer and find this command in the context menu.

![image](https://user-images.githubusercontent.com/39384515/137182074-a45a02f2-71f1-4c07-b3f4-ee6a3a6439f5.png)

**NOTE**: You will need to repeat this for *each* layer being editing. If I adjust the IL / IN boundary with editing only enabled on IL, I will only affect the IL GeoJSON.

### Vertex Editor
Near the *Toggle Editing* icon, you'll find the *Vertex Editor* icon, a hammer and screwdriver under a way/node. Click this to activate the Vertex Editor tool. The cursor will change to a crosshair, and as you hover over edges and nodes, they will highlight.

![image](https://user-images.githubusercontent.com/39384515/137184150-02aa6aff-35e9-4192-a020-45f9ce620747.png)

Click on a vertex to "pick it up", click again to "put it down". The same is true for edges and selections of multiple nodes, though in this context that is probably less useful. On the midpoint of any edge, a "helper node" is visible as a grey +. Clicking this will add a new vertex at that point, which can be dragged into the desired position.

### Saving Edits
When there are pending edits, the *Save* icon will be enabled on the toolbar. Simply click the icon to save your edits to the layer.

**NOTE**: As with *Toggle Editing*, this button only applies to the currently selected layer. It's possible to successfully edit two layers and inadvertently only save the edits to a single layer. Fortunately, the **Edit Toolbar** does have a quicker way to save multiple edits. To the left of *Toggle Editing* is the *Current Edits* icon, two red pencils.
Click this icon to open a small dropdown menu, where you can find the *Save for All Layers* command.

### After Saving
Once you've saved your edits, you may commit the changes. If possible, run `npm build` first, though someone else can do this after the fact as well.

### QGIS Suggestions
Here are a few things that might make your life easier using QGIS.

#### Reference Layers
For several versions, QGIS has come with the OSM carto tiles as a pre-configured XYZ Tile service, which you can find in the **Browser** pane. Drag this into your map to help guide your edits. You can also bring in aerial imagery, vector layers, etc.. Vector layers have the benefit of being "snappable".

![image](https://user-images.githubusercontent.com/39384515/137189103-f521e087-56d3-44d9-8b4f-16be5a3c624f.png)

By default, your vector layers come in as opaque areas. To make your reference layers actually useful, put them higher up on the layer list. For a raster layer like the OSM tiles, you can set the *Blending Mode* to something like *multiply* in order to view the layers below.

![image](https://user-images.githubusercontent.com/39384515/137189609-3f311e68-e4d1-4877-a6c5-b86ead809f79.png)

#### Use Groups
You can add layers to groups in the **Layers** pane. This makes it easier to keep different regions, reference layers, etc., separate, and keeps the layer list from getting too long.

![image](https://user-images.githubusercontent.com/39384515/137190653-f2661ce5-c162-480a-a80a-9c15eb1aecd6.png)

#### Save a QGIS Project
Load *all* the features from the NSI repo and save your QGIS project. This will help save you setup time if you need to adjust other boundaries in the future.