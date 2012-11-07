## Installation

Nothing complex. Just enable maven in your IDE or use NetBeans. Then do "git clone https://github.com/graphhopper/graphhopper.git"

## Overview

There are 3 parts

### 1. The Algorithms

In the routing package you'll find all kind of shortest path algorithms like Dijkstra or A* etc. For those algorithms you need a graph (see next section).

### 2. The Graph

To process algorihtms you need a Graph. At the moment there are two implementations: in-memory (with a safe option) and memory mapped. In the subproject _graphhopper-experiments_ there are (very limited) neo4j and tinkerpop implementations.

For some algorithms there are special implementations. E.g. there is a LevelGraphStorage which is a Graph with the possibility to store shortcut edges and a level for every node. This special storage is necessary for _Contraction Hierarchies_. For this the graph needs also some preprocessing (which can take several hours for bigger areas) which is done in the OSMReader when configured or via API in PrepareContractionHierarchies. In order to use the shortcuts and get the benefits of the optimized graph you must use the algorithm returned from the preparation class via createAlgo().

### 3. Data Import

The default import is done via OSMReader which imports OpenStreetMap data. You can configure it via API or use the run.sh script which utilizes the config.properties. You'll have to make sure that you allocate enough memory for your graph. The import process shouldn't take that long. Eg. complete germany takes about 20 minutes.

## Your Application

In order to integrate GraphHopper into your application you will need to query the graph by lat,lon. This is not included in the Graph interface. You'll need an Location2IDIndex.

If you develop an Android application have a look into graphhopper-android, if you develop a web application there is graphhopper-web. 

graphhopper-web is optimized in order 
 * to return as less as possible data (a JavaScript ArrayBuffer, gzipped)
 * Cross Site Scripting enabled on the server site and client site (jQuery)
 * async via jquery deferred

Also have a look into the utilization of the GeoCoder called Nominatim.


