Now we are going to work with real-world data. For the tutorial i'm using some free [world country boundaries](https://github.com/oliverheilig/SpatialTutorial/tree/master/ShapeImport/Data) together with population and area to create a thematic map.
 
A good commercial resource for spatial data is [DDS Digital Data Services](http://www.ddsgeo.com/index_en.php). They provide both geography and the corresponding socio-economic data. But you could also use the geometries and link it to your own data. You can download some test data [here](http://www.ddsgeo.com/service/testdata.html).

#### Prepare your data

To visualize the spatial data, we have to import it into our database. The de-facto standard for exchanging geographic data are Shape Files (.shp). First we have to find a way to import them into our database. In theory, it would be possible to work on shape files directly, but there are many advantages having the geo data right in our database.

So i've written a little console application which reads the shape file and writes the data into SpatialLite. (ToDo: explain SpatialLite initialization).

ToDo: explain http://80.146.239.139/SpatialTutorial/06-SpatialLiteTiles.html

###Step7: Join with business data and create thematic maps

ToDo: explain http://80.146.239.139/SpatialTutorial/06-SpatialLiteTiles.html

###Step7: Add click-interaction

###Step8-xxx: Advanced rendering, interaction, analysis