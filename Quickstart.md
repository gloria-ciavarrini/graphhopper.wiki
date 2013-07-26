If you want to build GraphHopper from source look at the [[Developers]] page, where you additionally would need git, JDK instead JRE and some tooling. The following steps do only need the JRE, jetty, a war file and and OSM file.

 * Make sure JRE6,7 or 8 is installed
 * Download the latest and greatest [war file](https://oss.sonatype.org/content/groups/public/com/graphhopper/graphhopper-web/0.2-SNAPSHOT/) of GraphHopper.
 * Download [jetty](http://download.eclipse.org/jetty/) 8 or 9 and unzip to "path/jetty".
 * Now copy the war to "path/jetty/webapps/gh-web.war"
 * https://github.com/graphhopper/graphhopper/blob/master/config-example.properties
 * Execute `java -jar start.jar`
 * Go to http://localhost:8080/gh-web/ with your favourite browser.