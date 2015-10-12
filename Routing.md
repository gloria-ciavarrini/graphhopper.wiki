Did you have follow all the steps in the Basic section? If so, you can start routing! 

## GHRequest
The class GHRequest is a GraphHopper request wrapper to simplify requesting GraphHopper.
* **GHRequest**( GHPoint startPlace, GHPoint endPlace )

    Set routing request from a specified _startPlace_ to _endPlace_.
* **GHRequest**( double fromLat, double fromLon, double toLat, double toLon )

    Set routing request from specified startPlace (_fromLat_, _fromLon_) to endPlace (_toLat_, _toLon_).
* **GHRequest**( double fromLat, double fromLon, double toLat, double toLon, double startHeading, double endHeading)
    
    Set routing request from specified startPlace (_fromLat, fromLon_) to endPlace (_toLat, toLon_) with a preferred start and end heading. Headings are north based azimuth (clockwise) in (0,360) or NaN for equal preference.
* **GHRequest**( GHPoint startPlace, GHPoint endPlace, double startHeading, double endHeading )   

    Set routing request from specified _startPlace_ to _endPlace_ with a preferred start and end heading. Headings are north based azimuth (clockwise) in (0, 360) or NaN for equal preference.
* **GHRequest**( List<GHPoint> points )

    Set routing request using _points_ List of stopover points in order: start, 1st stop, 2nd stop, ..., end.
* **GHRequest**( List<GHPoint> points, List<Double> favoredHeadings )

    Set routing request using: 
    * _points_ List of stopover points in order: start, 1st stop, 2nd stop, ..., end;
    * _favoredHeadings_ List of favored headings for starting (start point) and arrival (via and end points).
Headings are north based azimuth (clockwise) in (0, 360) or NaN for equal preference.

### Options
* setVehicle
* setWeighting
* setAlgorithm

##