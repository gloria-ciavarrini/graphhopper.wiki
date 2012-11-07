## Installation

Nothing complex. Just enable maven in your IDE or use NetBeans. Then do "git clone https://github.com/graphhopper/graphhopper.git"

## Overview

To get a better understanding also take a look in the source code, especially in the unit tests! There are mainly three parts:

### 1. The Algorithms

In the routing package you'll find all kind of shortest path algorithms like Dijkstra or A* etc. For those algorithms you need a graph.

### 2. The Graph

To process algorihtms you need a Graph. At the moment there is one implementation GraphStorage which can be used: 
  * in-memory with a safe option (RAMDataAccess) and 
  * a memory mapped (MMapDataAccess).

In the subproject _graphhopper-experiments_ there are (very limited) neo4j and tinkerpop implementations.

For some algorithms there are special implementations. E.g. there is a LevelGraphStorage which is a Graph with the possibility to store shortcut edges and a level for every node. This special storage is necessary for _Contraction Hierarchies_. For this the graph needs also some preprocessing (which can take several hours for bigger areas) which is done in the OSMReader when configured or via API in PrepareContractionHierarchies. In order to use the shortcuts and get the benefits of the optimized graph you must use the algorithm returned from the preparation class via createAlgo().

At the moment every algorithm needs a kind of path extraction: from the shortest path tree one needs to determine the actual route, including the distance, time and exact latitude,longitude for every point. For bidirectional algorithms this is a bit more complicated and done in PathBidirRef. For Contraction Hierarchies one needs to additionally find the shortcutted node/edge and process this recursivly - this is done in Path4CH.

### 3. Data Import

The default import is done via OSMReader which imports OpenStreetMap data. You can configure it via API or use the run.sh script which utilizes the config.properties. You'll have to make sure that you allocate enough memory for your graph. The import process shouldn't take that long. Eg. complete germany takes about 20 minutes.

## Your Application

In order to integrate GraphHopper into your application you will need to query the graph by lat,lon. This is not included in the Graph interface. You'll need an Location2IDIndex. The data for the index should be placed in the same directory of the graph.

If you develop an Android application have a look into graphhopper-android, if you develop a web application there is graphhopper-web. 

graphhopper-web is optimized in order 
 * to return as less as possible data (a JavaScript ArrayBuffer, gzipped)
 * Cross Site Scripting enabled on the server site and client site (jQuery)
 * async via jquery deferred

Also have a look into the utilization of the GeoCoder called Nominatim.