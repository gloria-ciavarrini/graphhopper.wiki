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

To integrate your storage system you need to implement the [Storage](https://github.com/karussell/GraphHopper/blob/master/core/src/main/java/de/jetsli/graph/storage/Storage.java) and the [Graph](https://github.com/karussell/GraphHopper/blob/master/core/src/main/java/de/jetsli/graph/storage/Graph.java) interface. For the Graph it is important that a lookup of edges should not require a 'search' but instead use a direct access to the data. E.g. when implementing this for neo4j you will use the internal IDs rather than a lucene index where you lookup nodes by any external ID. This will give you dramatic speed-ups. In fact that is exactly the purpose of a graph database to look up your related items via O(1) instead O(log n) or something, but even a hashmap lookup is O(1) and should be avoided!

To import data with an external storage you can use this [class](https://github.com/karussell/GraphHopper/blob/master/perf-comparison/src/main/java/de/jetsli/compare/misc/StartWithExternalStorage.java).