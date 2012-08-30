All queries are performed on [unterfranken](http://download.geofabrik.de/osm/europe/germany/bayern/) (=> path mean length is ~150km) with linux and 1.6.0_33 (same results for jdk1.7.0_05). Before measuring query time warmup queries (50) are performed. then 100 random queries are performed, but for every storage the same.

The mean query time is printed for some selected algorithms and is in seconds.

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
<td>0.45</td>
<td>0.10</td>
<td>0.13</td>
<td>0.05</td>
</tr>
<tr>
<td><a href="https://github.com/karussell/GraphHopper/blob/master/core/src/main/java/de/jetsli/graph/storage/MMapGraph.java">MMapGraph</a></td>
<td>300m</td>
<td>0.51</td>
<td>0.12</td>
<td>0.19</td>
<td>nyd[2]</td>
</tr>
<tr>
<td><a href="https://github.com/karussell/GraphHopper/blob/master/perf-comparison/src/main/java/de/jetsli/compare/neo4j/Neo4JGraphImpl.java">Neo4J</a></td>
<td>1500m</td>
<td>~1.6</td>
<td>0.73</td>
<td>1.19</td>
<td>nyd[2]</td>
</tr>
</table>

<small>
 [1] bi dijkstra skip = bidirectional dijkstra with an optimized graph (shortcuts for every 2-degree node)
<br/>
 [2] nyd = not yet done
</small>


Tests are run with an old Intel Core 2 Duo CPU P8600 @ 2.40GHz. E.g. as a reference the [encryption tool](http://en.wikipedia.org/wiki/John_the_Ripper) "john --test" gives me for "Traditional DES":

    Many salts:	1044K c/s real, 1050K c/s virtual
    Only one salt:	960486 c/s real, 960486 c/s virtual