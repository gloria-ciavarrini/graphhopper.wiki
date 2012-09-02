All queries are performed on [unterfranken](http://download.geofabrik.de/osm/europe/germany/bayern/) (=> path mean length is ~150km) with a 32bit ubuntu and 1.6.0_33 (same results for jdk1.7.0_05).

The mean query time is printed for some selected algorithms and is in ms. See [RoutingAlgorithmIntegrationTests.runShortestPathPerf](https://github.com/karussell/GraphHopper/blob/master/core/src/main/java/de/jetsli/graph/reader/RoutingAlgorithmIntegrationTests.java#L82) for more information.

<table>
<tr>
<th>Storage</td>
<th>-Xmx</td>
<th>dijkstra</td>
<th>astar</td>
<th>bidijkstra</td>
<th>bidijkstra skip[1]</td>
</tr>
<tr>
<td><a href="https://github.com/karussell/GraphHopper/blob/master/core/src/main/java/de/jetsli/graph/storage/MemoryGraphSafe.java">MemoryGraphSafe</a></td>
<td>300m</td>
<td>450</td>
<td>100</td>
<td>130</td>
<td>50</td>
</tr>
<tr>
<td><a href="https://github.com/karussell/GraphHopper/blob/master/core/src/main/java/de/jetsli/graph/storage/MMapGraph.java">MMapGraph</a></td>
<td>300m</td>
<td>510</td>
<td>120</td>
<td>190</td>
<td>nyd[2]</td>
</tr>
<tr>
<td><a href="https://github.com/karussell/GraphHopper/blob/master/perf-comparison/src/main/java/de/jetsli/compare/neo4j/Neo4JGraphImpl.java">Neo4J</a></td>
<td>1500m</td>
<td>~1600</td>
<td>730</td>
<td>1190</td>
<td>nyd[2]</td>
</tr>
</table>

<small>
 [1] bi dijkstra skip = bidirectional dijkstra with an optimized graph. Ie. shortcuts for every 2-degree node via biDijkstra.setEdgeFilter(new EdgePrioFilter(unterfrankenGraph));
<br/>
 [2] nyd = not yet done
</small>


Tests are run with an old Intel Core 2 Duo CPU P8600 @ 2.40GHz. E.g. as a reference the [encryption tool](http://en.wikipedia.org/wiki/John_the_Ripper) "john --test" gives me for "Traditional DES":

    Many salts:	1044K c/s real, 1050K c/s virtual
    Only one salt:	960486 c/s real, 960486 c/s virtual