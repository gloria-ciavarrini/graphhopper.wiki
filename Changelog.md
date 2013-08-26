For a feature overview have a look at [this page](http://graphhopper.com/#overview)

## 0.2 still in development
 * breaking changes:
    * web service returns distance in meters (not km)
 * translations - over 5 languages!
 * add graphhopper to your browser https://github.com/graphhopper/graphhopper/wiki/Add-GraphHopper-Maps-to-your-Browser
 * none-CH algorithms are 8% faster, CH algos improved by 1%
 * for CAR a load test gives us: 180 qps, from localhost to localhost it even was 300qps (8 core machine but nothing special or new)
 * several minor bug fixes and improvements

## 0.1
 * OSM import (osm or pbf)
 * fast routing via memory efficient handling in Java
 * optional CH routing
 * web service can be consumed from Java or JavaScript, highly compressed
 * initial android support
 * FOOT, CAR and BIKE. but also custom vehicles are supported
 * world wide coverage
 * instructions