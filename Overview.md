## Build & Compile

See the [Readme](https://github.com/karussell/GraphHopper/blob/master/README.md)

## What you can do with GraphHopper

## Spatial Index

All spatial indices are using [spatial keys](http://karussell.wordpress.com/2012/05/23/spatial-keys-memory-efficient-geohashes/) to make them more memory efficient.

* In-memory, simple [quadtree](https://github.com/karussell/GraphHopper/blob/master/core/src/main/java/de/jetsli/graph/trees/QuadTreeSimple.java)
* Very lightweight [spatial index](https://github.com/karussell/GraphHopper/blob/master/core/src/main/java/de/jetsli/graph/storage/Location2IDIndex.java). This can be only used in combination with a Graph! E.g. you can have an index with under 30MB for dozens of millions of nodes in a Graph.
* A "Map<Coordinate,Long>" via on-disc or in-memory [SpatialHashtable]

## Shortest Path

There are several shortest path implementations [available](https://github.com/karussell/GraphHopper/tree/master/core/src/main/java/de/jetsli/graph/routing)

## Integration

You can use GraphHopper algorithms or data structures from other storages as well. As an example you can take a look into the [neo4j integration](https://github.com/karussell/GraphHopper/tree/master/perf-comparison/src/main/java/de/jetsli/compare/neo4j).

To import data with an external storage you can use this [class](https://github.com/karussell/GraphHopper/blob/master/perf-comparison/src/main/java/de/jetsli/compare/misc/StartWithExternalStorage.java).