This page contains useful information for maintainers, including how to clone and build the project.

You don't need to know all of this if you just want to contribute to the index!

- [Prerequisites](#prerequisites)
- [Project Setup](#project-setup)
- [Building the index](#building-the-index)
- [Syncing with Wikidata](#syncing-with-wikidata)
- [Releasing](#releasing)
- [Testing nsi.guide](#testing-nsiguide)
- [Other commands](#other-commands)
- [Collecting names from the OSM planet](#collecting-names-from-the-osm-planet)


&nbsp;

## Prerequisites

This project uses **GitHub** to track issues and manage our source code.
- Check out the [Git Guides](https://github.com/git-guides) to learn more.

This project uses **Bun** as our development environment.
- Check out the [Bun Docs](https://bun.com/docs) to learn more.
- (It's similar to other JavaScript tools like Node/Jest/Esbuild/Vite, so knowing any of those already will help you a lot).
- Bun supports both JavaScript and TypeScript.


### Optional programs
- [GitHub Desktop](https://www.desktop.github.com/): a visual interface that can be used instead of using git commands
- [Visual Studio Code](https://code.visualstudio.com/): a powerful IDE that has a built-in terminal to run bun commands

&nbsp;

## Project Setup

If you want to contribute to name-suggestion-index, you'll probably need to:
- [Install Bun](https://bun.com/docs/installation)
- `git clone` name-suggestion-index
- `cd` into the project folder
- `bun install` the dependencies

#### Updates

- `git pull origin --rebase` is a good way to keep your local copy of the code updated
- rerun `bun install` whenever dependencies are updated in `package.json`


&nbsp;

## Building the index

- `bun run build`
  - Takes a few seconds and should be run whenever the `data/*` or `config/*` files change
  - Processes custom locations under `features/**/*.geojson` into `dist/json/featureCollection.json`
  - Sorts the name lists from the [nsi-collector](#collecting-names-from-the-osm-planet) package into `dist/json/filtered/*` "keep" and "discard" name lists
  - Merges new items found in the "keep" lists into the `data/*` files
  - Generates ids
  - [[Outputs warnings|Resolving Warnings]] to suggest updates to `data/**/*.json`
  - Make sure to check in code when done, with something like `git add . && git commit -m 'bun run build'`


&nbsp;

## Syncing with Wikidata

- `bun run wikidata`
  - Requires a [secrets file](https://github.com/osmlab/name-suggestion-index/wiki/Secrets-File)
  - Takes about 10 minutes and should be run occasionally to keep NSI in sync with Wikidata
  - Fetches related Wikidata names, descriptions, logos, then updates the files in `dist/wikidata/*`
  - Updates the Wikidata pages to contain the current [NSI identifiers](https://www.wikidata.org/wiki/Property:P8253) (see [[Editing Wikidata|Editing Wikidata#the-nsi-identifier-p8253]])
    - A normal run makes a handful of edits. If it says it's about to make thousands, stop it and investigate (see [#13076](https://github.com/osmlab/name-suggestion-index/issues/13076) for an example)
  - Outputs warnings to suggest fixes on Wikidata for missing social accounts, or other common errors


&nbsp;

## Releasing

- `bun run dist`
  - Takes about one minute and generates all the files in `dist/*`
  - The semantic version number of the project is updated automatically:
  `major.minor.patch` where patch is the date in `yyyymmdd` format
  - Rebuilds the JOSM presets, taginfo file, other output files
  - Should be run whenever the index is in a good state (build and wikidata sync has happened successfully)

To publish an official release, follow the steps in the [Release Checklist](/osmlab/name-suggestion-index/blob/main/RELEASE.md).
  - Official releases are stable forever and available via NPM or on CDNs like JSDelivr
  - Projects which pull name-suggestion-index from NPM or a CDN (such as Rapid) will appear updated soon after publishing
  - Publishing the code to NPM requires rights to run `bun publish`


&nbsp;

## Testing nsi.guide

<https://nsi.guide> is a web application written in ReactJS that lets anyone browse the index.

- `bun run build:js`  (or just `build`)
  - Rebuilds the ReactJS code for <https://nsi.guide>
  - The source code for this application can be found under `nsiguide/*`
- `bun run start`
  - Start the local server, listens on `http://127.0.0.1:8080/`


&nbsp;

## Other commands

- `bun run check` - Lints and type-checks the TypeScript code
- `bun run test` - Runs tests against the TypeScript code
- `bun run all` - Runs everything (`clean`, `check`, `build`, `test`, `package`), as done before a release
- `bun run` - Lists other available commands


&nbsp;

## Collecting names from the OSM planet

New: This lives over in https://github.com/ideditor/nsi-collector now.

Once nsi-collector publishes a new version:
- Run `bun add --dev --exact @ideditor/nsi-collector@latest` to grab the new version
- Run `bun run build` to sort the collected names and merge new items into `data/*`. Now that unique `id` properties are generated, it is possible that this command will fail.
- This can happen if there are *multiple* new items that end up with the same `id` (e.g. "MetroBus" vs "Metrobus")
    - Tip: Try limiting the `locationSet` for each entry that has the same name.
    - Tip: Try adding parentheses at the end of each entry that has the same name, such as "MetroBus (New York)" vs "MetroBus (Las Vegas)".
- You'll need to just pick one to keep, then keep trying to run `bun run build` until the duplicate `id` issues are gone.
