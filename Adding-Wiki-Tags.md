Contributing `*:wikipedia` and `*:wikidata` tags is a very useful task that anybody can help with. It involves a little bit of Internet research.

You can use the online file editor on GitHub to edit the category files under `/data/*` and send a Pull Request with your changes.


### Example #1 - Worldwide / English brands…

1. Find an entry in a file that is missing these tags:

    In `data/brands/amenity/fast_food.json`:

    ```js
    {
      "displayName": "Chipotle",
      "id": "chipotle-658eea",
      "locationSet": { "include": ["us"] }
      "matchNames": ["chipotle mexican grill"],
      "tags": {
        "amenity": "fast_food",
        "brand": "Chipotle",
        "cuisine": "mexican",
        "name": "Chipotle"
      }
    },
    ```

    &nbsp;

2. Google for that brand - if you are lucky, you might find a Wikipedia page right away.

    <img width="600px" alt="Google for Chipotle" src="https://raw.githubusercontent.com/osmlab/name-suggestion-index/main/docs/img/chipotle_1.png"/>

    &nbsp;

3. From the Wikipedia page URL, you can identify the `brand:wikipedia` value.

    OpenStreetMap expects this tag to be formatted like `"en:Chipotle Mexican Grill"`.
    * Copy the page name from the URL.
    * Add the language prefix - "en:" for the English Wikipedia.
    * Replace the underscores '\_' with spaces.

    On the brand's Wikipedia page, you can also find its "Wikidata item" link.  This appears
    under the "tools" menu in the sidebar.

    > <br></br>
    > 👉 Tip: [@maxerickson] has created a user script to make copying these values even easier - see [#1881]<br></br>
    > <br></br>

    [#1881]: https://github.com/osmlab/name-suggestion-index/issues/1881
    [@maxerickson]: https://github.com/maxerickson

    <img width="600px" alt="Chipotle Wikipedia" src="https://raw.githubusercontent.com/osmlab/name-suggestion-index/main/docs/img/chipotle_2.png"/>

    &nbsp;

4. On the brand's Wikidata page, you can identify the `brand:wikidata` value.  It is a code starting with 'Q' and several numbers.

    <img width="600px" alt="Chipotle Wikidata" src="https://raw.githubusercontent.com/osmlab/name-suggestion-index/main/docs/img/chipotle_3.png"/>

    &nbsp;

5. Update the brand file, in this case `brands/amenity/fast_food.json`:

    We can add the `"brand:wikipedia"` and `"brand:wikidata"` tags.

    ```js
    {
      "displayName": "Chipotle",
      "id": "chipotle-658eea",
      "locationSet": { "include": ["us"] }
      "matchNames": ["chipotle mexican grill"],
      "tags": {
        "amenity": "fast_food",
        "brand": "Chipotle",
        "brand:wikidata": "Q465751",                            // added
        "brand:wikipedia": "en:Chipotle Mexican Grill",         // added
        "cuisine": "mexican",
        "name": "Chipotle"
      }
    },
    ```

    _(comments added for clarity)_

    &nbsp;

6. (optional) Rebuild and submit a pull request.
    - Run `npm run build`
    - If it does not fail with an error, you can submit a pull request with your changes (warnings are OK).

    If you don't have a [local copy of the project](Info-for-Maintainers) for developement, just send the pull request anyway.
    GitHub will test your changes, and a maintainer will run `npm run build` later.


&nbsp;

### Example #2 - Regional / non-English brands...

This example uses a brand "かっぱ寿司".  I don't know what that is, so I will do some research.

1. Find an entry in a brand file that is missing these tags:

    In `data/brands/amenity/fast_food.json`:

    ```js
    {
      "displayName": "かっぱ寿司",
      "id": "e7198e-3e7699",
      "locationSet": {"include": ["jp"]},
      "tags": {
        "amenity": "fast_food",
        "brand": "かっぱ寿司",
        "name": "かっぱ寿司"
      }
    },
    ```

    &nbsp;

2. Google for that brand - if you are lucky, you might find the Wikipedia page right away.

    > <br></br>
    > 👉 Tip: You might want to narrow you search by Googling with a `site:` filter:  `"かっぱ寿司 site:ja.wikipedia.org"`<br></br>
    > <br></br>

    From these results, we can know that the brand is "Kappa Sushi", owned by a Japanese company
    called "Kappa Create".  We can also find the Wikipedia page.

    <img width="600px" alt="Google for かっぱ寿司" src="https://raw.githubusercontent.com/osmlab/name-suggestion-index/main/docs/img/kappa_1.png"/>

    &nbsp;

3. As with English brands, you can identify the `brand:wikipedia` value from the URL. Because this is a Japanese brand, we will link to the Japanese Wikipedia page.

    OpenStreetMap expects this tag to be formatted like `"ja:かっぱ寿司"`.
    - Copy the page name from the URL.
    - Add the language prefix "ja:".
    - Replace the underscores "\_" with spaces.

    Although I can not read Japanese, I can identify the "Wikidata item" link because
    it always appears in the sidebar and mouseover will show the Wikidata 'Q' code in the URL.

    <img width="600px" alt="Kappa Sushi Wikipedia" src="https://raw.githubusercontent.com/osmlab/name-suggestion-index/main/docs/img/kappa_3.png"/>

    &nbsp;

4. On the brand's Wikidata page, you can identify the `brand:wikidata` value.  It is a code starting with 'Q' and several numbers.

    Note: The Wikidata page looks a bit sparse - you can edit this too if you want to help!

    <img width="600px" alt="Kappa Sushi Wikidata" src="https://raw.githubusercontent.com/osmlab/name-suggestion-index/main/docs/img/kappa_4.png"/>

    &nbsp;

5. Update the brand file, in this case `brands/amenity/fast_food.json`:

    We can add:
    - `"brand:en"` and `"name:en"` tags to contain the English name "Kappa Sushi"
    - `"name:ja"` and `"brand:ja"` tags to contain the local name "かっぱ寿司"
    - `"brand:wikipedia"` and `"brand:wikidata"` tags
    - `"cuisine": "sushi"` OpenStreetMap tag
    - Also check the `"locationSet"` property to make sure it is accurate.

    It may seem redundant to add both `"name": "かっぱ寿司"` and also `"name:ja": "かっぱ寿司"` tags. We follow this convention because some validator software will complain if there is a `name` tag and no matching language tag, such as `name:ja`.  See also [issue #2245](https://github.com/osmlab/name-suggestion-index/issues/2245#issuecomment-471040751)

    > <br></br>
    > 👉 Important: When an item has any `name:xx` language tags, make sure there exists a `name:xx` tag that matches the `name` tag.<br></br>
    > <br></br>


    ```js
    {
      "displayName": "かっぱ寿司",
      "id": "kappasushi-3e7699",
      "locationSet": {"include": ["jp"]},
      "tags": {
        "amenity": "fast_food",
        "brand": "かっぱ寿司",
        "brand:en": "Kappa Sushi",             // added
        "brand:ja": "かっぱ寿司",               // added
        "brand:wikipedia": "ja:かっぱ寿司",     // added
        "brand:wikidata": "Q11263916",        // added
        "cuisine": "sushi",                   // added
        "name": "かっぱ寿司",
        "name:en": "Kappa Sushi",             // added
        "name:ja": "かっぱ寿司"                 // added
      }
    },
    ```

    _(comments added for clarity)_

    &nbsp;

6. (optional) Rebuild and submit a pull request.

    - Run `npm run build`
    - If it does not fail with an error, you can submit a pull request with your changes (warnings are OK).

    If you don't have a [local copy of the project](Info-for-Maintainers) for developement, just send the pull request anyway.
    GitHub will test your changes, and a maintainer will run `npm run build` later.

&nbsp;

## Add missing brands

If it exists, we want to know about it!

Some brands haven't been mapped enough on OpenStreetMap (50+ times) to be automatically added to the index.
If it is a notable brand, you can add it manually to establish a preferred tagging.

1. Before adding a new brand, the minimum information you should know is the correct tagging required for instances of the brand (`name`, `brand` and what it is - e.g. `amenity=fast_food`). Ideally you also have `brand:wikidata` and `brand:wikipedia` tags for the brand and any other appropriate tags - e.g. `cuisine`.

2. Add your new entry anywhere into the appropriate file under `data/**/*` (the files will be sorted alphabetically later) and using the `"tags"` key add all appropriate OSM tags. Refer to [Category Files](Category-Files) if you're not familiar with the syntax.

3. If the brand only has locations in a known set of countries add them to the `"locationSet"` property. This takes an array of [ISO 3166-1 alpha-2 country codes](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) in lowercase (e.g. `["de", "at", "nl"]`).

4. If instances of this brand are commonly mistagged add the `"matchNames": []` key to list these. Again, refer to [Category Files](Category-Files) for syntax.

5. (optional) Run `npm run build`

    If you don't have a [local copy of the project](Info-for-Maintainers) for developement, just send the pull request anyway.
    GitHub will test your changes, and a maintainer will run `npm run build` later.
