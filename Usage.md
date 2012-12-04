The following command will make a part of Germany routable:

> ./run.sh unterfranken.osm ui

  1. it downloads 40MB, unzips it to 450MB and creates road-files for graphhopper in unterfranken-gh (40MB)
  2. it builds the graphhopper jars
  3. if you leave the 'ui' away and specify osmreader.runshortestpath=true in the config.properties it'll run some shortest path queries on it

When executing the command again, then the existing graphhopper road-files and jars will be used. So, the UI should pop up fast (~2 seconds).
After the UI popped up you can drag to move the map or scroll to zoom like in ordinary maps apps.
Click once to select a departure and another click to select the destination.
Then a route should pop up like in this SHINY ;) image ![from karussell](http://karussell.files.wordpress.com/2012/06/graphhopper.png)

[Performance comparison table](https://github.com/graphhopper/graphhopper/wiki/Performance/) of different algorithms. And visualization of
 * [a bidirectional Dijkstra](http://karussell.files.wordpress.com/2012/06/bidijkstra.gif)
 * [A*](http://karussell.files.wordpress.com/2012/07/astar.gif)

If you want to import full Germany do:

> ./run.sh germany.osm ui

 1. For Germany it takes approx 25 minutes for the import and roughly 1 minute for the ugly&slow UI to pop up.
 2. At the moment the UI is a bit rough and simple so, don't click or drag too much as it takes some time for this large road network


Further Links
---------------
 * [Faster Dijkstra](http://karussell.wordpress.com/2012/12/03/make-your-dijkstra-faster/)
 * [Simple Routing - full Germany](http://karussell.wordpress.com/2012/07/16/running-shortest-path-algorithms-on-the-german-road-network-within-a-1-5gb-jvm/)
 * [Spatial Key](http://karussell.wordpress.com/2012/05/23/spatial-keys-memory-efficient-geohashes/)
 * [Speed up your Quad-tree](http://karussell.wordpress.com/2012/05/29/tricks-to-speed-up-neighbor-searches-of-quadtrees-geo-spatial-java/)
 * [Spatial Hashtable](http://karussell.wordpress.com/2012/06/17/failed-experiment-memory-efficient-spatial-hashtable/)
 * [Author@Twitter](https://twitter.com/timetabling)
