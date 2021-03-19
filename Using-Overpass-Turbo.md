Sometimes you might want to know the locations where a feature exists in OpenStreetMap.
Overpass Turbo can show them on a map:

1. Go to https://overpass-turbo.eu/

2. Enter your query like this, replacing the `name` and other OpenStreetMap tags.
Because we don't specify a bounding box, this will perform a global query.

    ```
    nwr["name"="かっぱ寿司"]["amenity"="fast_food"];
    out center;
    ```

    > <br></br>
    > 👉 Tip: The browsable index at <https://nsi.guide/> can open Overpass Turbo with the query already set up for you.<br></br>
    > <br></br>


3. Click run to view the results.

    As expected, the "かっぱ寿司" (Kappazushi) locations are all concentrated in Japan.

    <img width="600px" alt="Overpass search for かっぱ寿司" src="https://raw.githubusercontent.com/osmlab/name-suggestion-index/main/docs/img/overpass.png"/>

