TODO this is outdated information from 2012

All queries are performed on [unterfranken](http://download.geofabrik.de/osm/europe/germany/bayern/) with a 32bit ubuntu and 1.6.0_33. similar results for jdk1.7.0_05. The path length is ~150km on average.

The average query time is printed for some selected algorithms and is in ms. See [RoutingAlgorithmIntegrationTests.runShortestPathPerf](https://github.com/graphhopper/graphhopper/blob/master/src/main/java/com/graphhopper/routing/util/RoutingAlgorithmSpecialAreaTests.java#L116) for more information. edges:872k, nodes:815k

<table>
<tr>
<th>Storage</td>
<th>-Xmx</td>
<th>Dijkstra</td>
<th>A*</td>
<th>bi-Dijkstra</td>
<th>bi-Dijkstra[1]</td>
<th>bi-Dijkstra[3]</td>
<th>bi-A*[4]</td>
<th>bi-A*[1][4]</td>
</tr>
<tr>
<td><a href="https://github.com/graphhopper/graphhopper/blob/master/src/main/java/com/graphhopper/storage/GraphStorage.java">GraphStorage[2]</a></td>
<td>300m</td>
<td>300</td>
<td>120</td>
<td>200</td>
<td>67</td>
<td>3</td>
<td>85</td>
<td>27</td>
</tr>
<td><a href="https://github.com/graphhopper/graphhopper-experiments/blob/master/src/main/java/com/graphhopper/compare/neo4j/Neo4JGraphImpl.java">Neo4J</a></td>
<td>1500m</td>
<td>~1600</td>
<td>730</td>
<td>1190</td>
<td>-</td>
<td>-</td>
<td>-</td>
<td>-</td>
</tr>
</table>

<small>
 [1] a bidirectional algorithm on an optimized graph where every 2-degree node is avoided
<br/>
 [2]
 RAMDirectory is used
<br/>
 [3] contraction hierarchy
<br/>
 [4] paths from bidirectional A* are not always optimal. See code.
</small>


Tests are run with an old Intel Core 2 Duo CPU P8600 @ 2.40GHz. E.g. as a reference the [encryption tool](http://en.wikipedia.org/wiki/John_the_Ripper) "john --test" gives me for "Traditional DES":

    Many salts:	1044K c/s real, 1050K c/s virtual
    Only one salt:	960486 c/s real, 960486 c/s virtual