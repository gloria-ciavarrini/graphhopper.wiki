# Deprecated Wikis

The wiki pages are deprecated for >= 0.3, please refer to the documentation [in the source](https://github.com/graphhopper/graphhopper/blob/master/docs/web/quickstart.md).

### Old quickstart:

If you want to build GraphHopper from source look at the [[Developers]] page. The following steps are simpler and only need the JRE, jetty, a war file and and an OSM file.

 1. Download the [graphhopper war file](http://oss.sonatype.org/content/groups/public/com/graphhopper/graphhopper-web/0.2/graphhopper-web-0.2.war)
 2. Download [jetty runner](http://www.eclipse.org/jetty/documentation/current/jetty-runner.html). For example [version 9.0.4](http://repo1.maven.org/maven2/org/eclipse/jetty/jetty-runner/9.0.4.v20130625/jetty-runner-9.0.4.v20130625.jar).
 3. Download the [config example](https://raw.github.com/graphhopper/graphhopper/master/config-example.properties).
 4. Download an OSM file. For example [berlin-latest.osm.pbf](http://download.geofabrik.de/europe/germany/berlin.html)
 5. Now start jetty via: java -Dgraphhopper.config=config-example.properties -Dgraphhopper.osmreader.osm=berlin-latest.osm.pbf -jar jetty-runner-[version].jar --port 8989 graphhopper-web-[version].war   
 6. Go to [http://localhost:8989/](http://localhost:8989/) and you should see a map of Berlin. You should be able to click on the map and a route appears.

## Troubleshooting

 * Make sure JRE7 or 8 is installed. If not get Java [here](http://java.com). Attention: JRE6 will only work with an older [jetty-runner of version 8](http://repo2.maven.org/maven2/org/mortbay/jetty/jetty-runner/)
 * Regarding step 5:
    * The folder should contain the following files: berlin-latest.osm.pbf, config-example.properties, `graphhopper-web-[version].war` and `jetty-runner-[version].jar`
    * The first time you execute this it'll take ~30 seconds (for Berlin), further starts will only load the graph and should be nearly instantaneous. You should see log statements but no exceptions and the last entry should be something like: ServerConnector:main: Started ServerConnector@35541d{HTTP/1.1}{0.0.0.0:8989}
 * Join the [mailing list](http://graphhopper.com/#developers) and do not hesitate to ask questions!