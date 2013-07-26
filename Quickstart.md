If you want to build GraphHopper from source look at the [[Developers]] page. The following steps are simpler and only need the JRE, jetty, a war file and and an OSM file.

 * Make sure JRE6,7 or 8 is installed
 * Download the latest and greatest [war file](https://oss.sonatype.org/content/groups/public/com/graphhopper/graphhopper-web/0.2-SNAPSHOT/) of GraphHopper.
 * Download [jetty](http://download.eclipse.org/jetty/) 8 or 9 and unzip to `path/jetty`
 * Now copy the war to `path/jetty/webapps/gh-web.war`
 * Download https://raw.github.com/graphhopper/graphhopper/master/config-example.properties and copy to `path/jetty/config.properties`
 * Download e.g. berlin.pbf from [geofabrik](http://download.geofabrik.de/europe/germany/berlin.html) or elsewhere.
 * Execute `java -Djetty.port=8989 -Dgraphhopper.config=config.properties -Dgraphhopper.osmreader.osm=berlin.pbf -jar start.jar`
 * Go to [http://localhost:8989/](http://localhost:8989/) with your favourite browser.