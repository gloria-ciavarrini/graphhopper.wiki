# Prepare your GraphHopper instance
## Configuration
You can configure the GraphHopper instance depending on your needs:
* _forServer()_ : Configures the underlying storage and response to be used on a well equipped server. Result also optimized for usage in the web module i.e. try reduce network IO.
* _forDesktop()_ : Configures the underlying storage to be used on a Desktop computer or within another Java application with enough RAM but no network latency.
* _forMobile()_ : Configures the underlying storage to be used on a less powerful machine like Android or Raspberry Pi with only few MB of RAM.

Example:

    GraphHopper hopper = new GraphHopper().forDesktop();

## Set OpenStreetMap File
You can use use an OpenStreetMap file (OSM) with your GraphHopper instance. 
This file can be an osm xml (.osm), a compressed xml (.osm.zip or .osm.gz) or a protobuf file (.pbf).
Simply use the method _setOSMFIle_ as follow:

     String osmFile = "files/input/my_map.osm.pbf";
     hopper.setOSMFile(osmFile);

## Select where to store GraphHopper files
You must decide where your GraphHopper instance can store his output file.

    String graphFolder = "files/output/GraphHopper";
    hopper.setGraphHopperLocation(graphFolder);

## Set the Encoding Manager
You can specify which vehicles can be read by this GraphHopper instance. An encoding manager defines how data from every vehicle is written (and read) into edges of the graph.
Possible vehicles are: CAR, BIKE, BIKE2, RACINGBIKE, MOUNTAINBIKE, FOOT, MOTORCYCLE.
    
    hopper.setEncodingManager(new EncodingManager("car"));

## Import or load 
Now you must import provided data from disc and creates graph. Depending on the settings the resulting graph will be stored to disc so on a second call this method will only load the graph from disc which is usually a lot faster.
It can take minutes if it imports or a few seconds for loading of course this is dependent on the area you import.
    
    hopper.importOrLoad();

