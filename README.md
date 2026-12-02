# poe2-layout-runs

Saved zone runs from [poe2-layout-detection](https://github.com/Alzucard/poe2-layout-detection):
stitched Path of Exile 2 zone maps with routes and labels, grouped into layouts.

```
<Zone>/<instance id>/     e.g. Clearfell/G1_2_1628456714
    map.png               the stitched layout (white = walls/outline)
    path.png              the route drawn on the map
    labels.png            the labels on the map, green ring = entrance
    meta.json             zone, seed, labels, route, ...
<Zone>/layouts.json       instance id -> layout letter, orientation, mirrored
```

Zones with several floors (Temple of Kopec) also have `map_floor2.png`, `path_floor2.png`,
`labels_floor2.png` and `floors.png`.

The formats of `meta.json` and `layouts.json` are described in the
[poe2-layout-detection README](https://github.com/Alzucard/poe2-layout-detection#output).

Licensed under [MIT-0](LICENSE): use the data however you like, no attribution needed.
