It is simple to make GraphHopper working on Android. Move to the android branch and do `mvn -DskipTests=true clean install assembly:single` on the command line.

Use the jar file produced under the target folder (with dependencies!) and copy it into the libs folder of your android application, hit refresh in Eclipse (or use netbeans). As starting point you could use [this example](https://github.com/karussell/GraphHopper/tree/android/android-example).

Limitations:

 * For now OSMReader does not work on Android due to some javax.xml dependencies. But you can simply create the graphhopper files on your desktop and copy them to the Android storage. In the logs you should see something like: MemoryGraphSafe - found graph /mnt/sdcard/maps/graph-monaco with nodes:3037, edges:3221, edges segments:2, edges segmentSize:16384, created-at:Tue Sep 04 14:54:35 MESZ 2012

 * To avoid disc bound graph implementations like MemoryGraphSafe you should use DiscGraph. But [a memory bound a* algoritm](http://en.wikipedia.org/wiki/SMA*) is not yet implemented. Let me know if you need this!

Areas like Berlin already work:
![simple routing](http://karussell.files.wordpress.com/2012/09/graphhopper-android.png)