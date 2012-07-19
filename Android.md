It is quite simple to make GraphHopper working on Android. (tested on 19th July 2012)

You just need to replace the artifact slf4j-log4j12 in the pom.xml with:

    <dependency>
        <groupId>org.slf4j</groupId>
        <artifactId>slf4j-android</artifactId>
        <version>1.6.1-RC1</version>
        <scope>runtime</scope>
    </dependency>

Then execute `mvn assembly:single` on the command line and use the jar file under the target folder (with dependencies!) to copy in your android libs folder.