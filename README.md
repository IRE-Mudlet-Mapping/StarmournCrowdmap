# Starmourn Crowdmap

The community-maintained Starmourn map for Mudlet.

- [Map explorer](https://ire-mudlet-mapping.github.io/StarmournCrowdmap/)
- [Open the explorer at the previous starting area](https://ire-mudlet-mapping.github.io/StarmournCrowdmap/?area=14)
- [Contributing map updates](CONTRIBUTING.md)

`Map/map` is the canonical binary map. `Map/changelog.txt` and
`Map/version.txt` track updates. `crowdmap.json` configures the shared
[Crowdmap Platform](https://github.com/IRE-Mudlet-Mapping/CrowdmapPlatform)
workflows at `@v1`.

GitHub Pages serves the root of `gh-pages`. Publication generates the shared
explorer and `Map/map.json`, `Map/map_mini.json`, `Map/mapExport.json`, and
`Map/colors.json` alongside the binary map, version, and changelog. The shared
explorer uses JSON in place of the legacy `Map/mapExport.js` and
`Map/colors.js` files. The existing `Map/current.js` file stays published.
The shared explorer uses its own default view and accepts `?area=14` for the
previous starting area.

The organization's Actions event policy must allow `pull_request_target`
for the Danger, JSON diff, and visual diff callers. Visual diff uses the
organization's Cloudinary credentials. Dependabot tracks GitHub Actions
references, and repository auto-merge remains disabled.
