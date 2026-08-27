# peaker-packs

Regional data packs for **[Peaker](https://github.com/V3RON/peaker)**, an app
that labels visible mountain peaks over a live camera feed.

Each pack bundles the peaks of one mountain range with the terrain elevation
data needed to work out which of them are actually visible from where you are
standing. The app downloads a pack once, over Wi-Fi, and then works with no
network at all.

This repository holds the published packs and the catalogue that lists them.
The generator that produces them lives in
[`tools/packgen`](https://github.com/V3RON/peaker/tree/main/tools/packgen).

## The catalogue

The app reads a single fixed URL to discover what is available:

```
https://v3ron.github.io/peaker-packs/index.json
```

```json
{
  "formatVersion": 1,
  "packs": [
    {
      "id": "pl-tatry",
      "name": "Tatry",
      "version": 3,
      "bbox": [48.0, 18.0, 51.0, 22.0],
      "sizeBytes": 26798127,
      "url": "https://github.com/V3RON/peaker-packs/releases/download/pl-tatry-v3/pl-tatry-v3.zip"
    }
  ]
}
```

`bbox` is `[south, west, north, east]` — not the more common
west/south/east/north order. Both parse; the wrong one silently selects the
wrong pack.

`version` is the **content** version, meaning the vintage of the data. It is
not the pack *format* version, which lives inside each pack's manifest and
governs compatibility. The app refuses a pack whose format major version it
does not recognise.

## What is in a pack

A zip containing a manifest, the peak database as gzipped JSON, and one raw
`int16` elevation tile per 1°×1° cell of the covered area. A pack's coverage
extends well beyond the range itself, because deciding whether a peak is
hidden means modelling the terrain between you and it — out to 150 km.

That is why packs are tens of megabytes rather than a few. Download on Wi-Fi.

## Publishing

Packs are published as GitHub Release assets, one release per pack version:

| | |
|---|---|
| Release tag | `{id}-v{version}` — e.g. `pl-tatry-v3` |
| Asset name | `{id}-v{version}.zip` |
| Download URL | `https://github.com/V3RON/peaker-packs/releases/download/{id}-v{version}/{id}-v{version}.zip` |

After uploading, regenerate `index.json` and commit it to the default branch,
where GitHub Pages serves it. Keep the tag convention exactly as above — the
app builds download URLs from it.

## Licence and attribution

**The packs in this repository are published under the Open Database License
(ODbL) v1.0.** See [`LICENSE`](LICENSE). This is not a choice: the peak data
derives from OpenStreetMap, and ODbL's share-alike obligation carries to any
derived database.

Peak data © OpenStreetMap contributors, available under the Open Database
License — <https://www.openstreetmap.org/copyright>.

Terrain data: produced using Copernicus WorldDEM-90 © DLR e.V. 2010-2014 and
© Airbus Defence and Space GmbH 2014-2018 provided under COPERNICUS by the
European Union and ESA; all rights reserved.

If you redistribute these packs or anything derived from them, you must carry
both notices and license the result under ODbL.

## Accuracy

Read this before trusting a pack for anything that matters.

Terrain is Copernicus GLO-90, sampled roughly every 90 metres. Summits are
smoothed, narrow ridges can vanish, and peak prominence computed from this
data can be wrong in **both** directions — under-reported where the search is
truncated, over-reported where smoothing sinks a peak's parent summit. Where
OpenStreetMap carries a surveyed prominence value, packs prefer it.

These packs support a navigation *aid*, not navigation. Do not use them to
decide where it is safe to walk.
