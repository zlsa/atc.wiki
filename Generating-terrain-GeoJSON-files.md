You will need [qGIS](http://www.qgis.org/en/site/forusers/download.html). Much of the data acquisition can be done via [gpsvisualizer.com](http://gpsvisualizer.com). You will also need the Points2One plugin for qGIS, especially if you are also implementing a polygonal airspace boundary. See [this video](https://youtu.be/tWky-8QWFWo) for how to install Points2One.

In all, creating the terrain file should take about an hour to an hour and a half per airport.

1. Watch the following tutorial guide, **ONLY UP TO 35:56**
[Terrain Generation for ZLSA ATC Sim](https://youtu.be/tWky-8QWFWo)

2. Now that you have converted the lines to polygons, ignore the remainder of the video. From here, we must take the coordinates of the polygonal airspace and modify them so that QGIS can read them (same format as the delimited text layer from earlier). In QGIS, go to: Layer-->Add Layer-->Add Delimited Text Layer and the input file will be the new file with the airspace coordinates. Then, using Points2One, select the input file as the coordinates file and save the result in a new file. (Make sure to select 'Add Result to Canvas'). You should now have a polygon with the shape of your airspace. You can now follow the same steps as @erikquinn takes in his video, but instead of clipping the contour polygons to the ring, you must clip them to the airspace polygon.