If you want to build GraphHopper from source look at the [[Developers]] page. The following steps are simpler and only need the JRE, jetty, a war file and and an OSM file.

 * Make sure JRE6,7 or 8 is installed
 * Download the latest and greatest [war file](https://oss.sonatype.org/content/groups/public/com/graphhopper/graphhopper-web/0.2-SNAPSHOT/) of GraphHopper.
 * Download [jetty runner](http://www.eclipse.org/jetty/documentation/current/jetty-runner.html) - for example [9.0.4](http://repo1.maven.org/maven2/org/eclipse/jetty/jetty-runner/9.0.4.v20130625/jetty-runner-9.0.4.v20130625.jar)
 * Download the [config example](https://raw.github.com/graphhopper/graphhopper/master/config-example.properties).
 * Download e.g. [berlin-latest.osm.pbf](http://download.geofabrik.de/europe/germany/berlin.html)
 * execute: java -Dgraphhopper.config=config-example.properties -Dgraphhopper.osmreader.osm=berlin-latest.osm.pbf -jar jetty-runner-[version].jar --port 8989 graphhopper-web-[version].war
 * Go to [http://localhost:8989/](http://localhost:8989/) with your favourite browser.