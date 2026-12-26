---
layout: default
title: Geographic Location
parent: Bricks
grand_parent: Reference
nav_order: 12
---

# Geographic Location

- ⚙️ [component](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-geo-location/README.md)
- 🎯 A location on the Earth's surface, defined by its coordinates, and optionally by a shape.

![geographic location](img/geo-location01.png)

The only required data are **latitude** and **longitude**, in decimal degrees (negative for South and West). You can type them, place the point on the map, or use the current location of your browser.

You can also add:

- an **EID** and a **label**, to identify the location.
- an **altitude** in meters.
- a **radius** in meters, to express how approximate the location is.
- a **geometry**, i.e. the shape of the area. Draw a circle, rectangle or polygon on the map, or paste its code as WKT or GeoJSON. You can then set the point at the center of the shape.
- a **note**.
