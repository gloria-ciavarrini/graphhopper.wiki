All queries are performed on [unterfranken](http://download.geofabrik.de/osm/europe/germany/bayern/) on a dual core laptop with linux and 1.6.0_33 (same results for jdk1.7.0_05). Before measuring query time 50 warmup queries are performed. 100 routes are then randomly created. But for every storage the same random routes are choosen. The mean query time is in seconds.

<table>
<tr>
<th>Storage</td>
<th>-Xmx</td>
<th>dijkstra</td>
<th>bi. dijkstra ref</td>
<th>astar</td>
</tr>
<tr>
<td>MemoryGraphSafe</td>
<td>300m</td>
<td>0.45</td>
<td>0.13</td>
<td>0.10</td>
</tr>
<tr>
<td>MMapGraph</td>
<td>300m</td>
<td>0.51</td>
<td>0.19</td>
<td>0.12</td>
</tr>
<tr>
<td>Neo4J</td>
<td>1500m</td>
<td>~1.6</td>
<td>1.19</td>
<td>0.73</td>
</tr>
</table>