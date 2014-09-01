```C#
 var strSql = string.Format("SELECT Id, AsBinary(Geometry) FROM WorldGeom WHERE MBRIntersects(Geometry, BuildMbr({0}, {1}, {2}, {3}));",
                    sx1, sy2, sx2, sy1);
```

ToDo: explain http://80.146.239.139/SpatialTutorial/06-SpatialLiteTiles.html

###Step8: Join with business data and create thematic maps

ToDo: explain http://80.146.239.139/SpatialTutorial/06-SpatialLiteTiles.html

###Step9: Add click-interaction

###Step10-xxx: Advanced rendering, interaction, analysis