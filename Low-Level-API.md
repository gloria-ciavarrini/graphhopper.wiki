Use this raw API with care and only if you know what you're doing. This API will likely break more often than the preferred 'graphHopper.route' API.

###  Usage with Location2Index

```java
// Creating and saving the graph
GraphBuilder gb = new GraphBuilder().location("some-folder-gh").store(true);
GraphStorage graph = gb.create();
// Make a weighted edge between two nodes. False means the edge is directed.
graph.edge(fromId, toId, cost, false);
// Store to disc
graph.flush();

// Load graph
GraphStorage graph = gb.load();
// Load index
Location2IDIndex index = new Location2IDQuadtree(graph, dir);
// for newer versions instead do:
// Location2IDIndex index = new Location2NodesNtree(graph, dir);
if (!index.loadExisting())
    throw new IllegalStateException("location2id index cannot be loaded!");
// calculate path
int fromId = index.findID(latitudeFrom, longituteFrom);
int toId = index.findID(latitudeTo, longituteTo);
Path path = new DijkstraSimple().calcPath(fromId, toId);
```

### Usage without Location2Index

```java
// Creating and saving the graph
GraphBuilder gb = new GraphBuilder().location("some-folder-gh").store(true);
GraphStorage graph = gb.create();
// Make a weighted edge between two nodes. False means the edge is directed.
graph.edge(fromId, toId, cost, false);
// Store to disc
graph.flush();

// Loading and using the graph
GraphStorage graph = gb.load();
Path path = new DijkstraSimple().calcPath(fromId, toId);
```

### LevelGraph - speed-up queries

```java
// Creating and saving the graph
GraphBuilder gb = new GraphBuilder().location("some-folder-gh").store(true).levelGraph(true);
GraphStorage graph = gb.create();
// Make a weighted edge between two nodes. False means the edge is directed.
graph.edge(fromId, toId, cost, false);
// Prepare the graph for fast querying ...
new PrepareContractionHierarchies().graph(graph).doWork();
graph.flush();

// Loading and using the graph
GraphStorage graph = gb.load();
algorithm = new PrepareContractionHierarchies().graph(graph).createAlgo();
Path path = algorithm.calcPath(fromId, toId);
```