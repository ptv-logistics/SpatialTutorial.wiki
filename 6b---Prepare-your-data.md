Now we are going to work with real-world data. For the tutorial i'm using some free [world country boundaries](https://github.com/ptv-logistics/SpatialTutorial/tree/master/ShapeImport/Data) together with population and area to create a thematic map.
 
A good commercial resource for spatial data is [DDS Digital Data Services](http://www.ddsgeo.com/index_en.php). They provide both geography and the corresponding socio-economic data. But you could also use the geometries and link it to your own data. You can download some test data [here](http://www.ddsgeo.com/service/testdata.html).

To visualize the spatial data, we have to import it into our database. The de-facto standard for exchanging geographic data are Shape Files (.shp). First we have to find a way to import them into our database. It is also possible to work on shape files directly, see https://github.com/ptv-logistics/ajaxmaps-shapefile, but there are many advantages having the geo data right in our database.

So [i've written a little console application](https://github.com/ptv-logistics/SpatialTutorial/tree/master/ShapeImport) that reads the shape file and writes the data into SpatialLite. I'm using [SharpMap](https://sharpmap.codeplex.com/) as 3rd-party library here, because it can handle shape files. After the import i can directly work with the spatial database via ADO.NET, so i don't need SharpMap there. (ToDo: explain SpatialLite initialization). 

[The code](https://github.com/ptv-logistics/SpatialTutorial/blob/master/ShapeImport/Program.cs) creates a db.sqlite database. Wenn can open it any SQLite tool and do qeries on the data.

[[images/DistrictsInSql.png]]

For our program we just [copy it to our web probject](https://github.com/ptv-logistics/SpatialTutorial/tree/master/App_Data).

