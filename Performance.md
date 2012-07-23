All queries are performed on [unterfranken](http://download.geofabrik.de/osm/europe/germany/bayern/) on a dual core laptop with linux and 1.6.0_33 (same results for jdk1.7.0_05). Before measuring query time warmup queries (50) are performed. then 100 random queries are performed, but for every storage the same.

The mean query time is printed for some selected algorithms and is in seconds.

<table>
<tr>
<th>Storage</td>
<th>-Xmx</td>
<th>dijkstra</td>
<th>bi. dijkstra ref</td>
<th>astar</td>
</tr>
<tr>
<td><a href="https://github.com/karussell/GraphHopper/blob/master/core/src/main/java/de/jetsli/graph/storage/MemoryGraphSafe.java">MemoryGraphSafe</a></td>
<td>300m</td>
<td>0.45</td>
<td>0.13</td>
<td>0.10</td>
</tr>
<tr>
<td><a href="https://github.com/karussell/GraphHopper/blob/master/core/src/main/java/de/jetsli/graph/storage/MMapGraph.java">MMapGraph</a></td>
<td>300m</td>
<td>0.51</td>
<td>0.19</td>
<td>0.12</td>
</tr>
<tr>
<td><a href="https://github.com/karussell/GraphHopper/blob/master/perf-comparison/src/main/java/de/jetsli/compare/neo4j/Neo4JGraphImpl.java">Neo4J</a></td>
<td>1500m</td>
<td>~1.6</td>
<td>1.19</td>
<td>0.73</td>
</tr>
</table>