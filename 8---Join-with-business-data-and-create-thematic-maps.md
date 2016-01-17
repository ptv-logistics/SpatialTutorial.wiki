> The data from http://thematicmapping.org/downloads/world_borders.php is incomplete and has errors. Italy has a population of 5 mio!? Better get some professional data from DDS.

    // build the sql
    var strSql = string.Format(CultureInfo.InvariantCulture,
        @"SELECT WorldGeom.Id, AsBinary(Geometry), Pop/Area as PopDens FROM WorldGeom " +
        @"JOIN WorldData on WorldData.Id = WorldGeom.Id " +
        @"WHERE MBRIntersects(Geometry, BuildMbr({0}, {1}, {2}, {3}));",
        queryWindow.Left, queryWindow.Top, queryWindow.Right, queryWindow.Bottom);

In this sample the rendering style cannot be changed from the client. But it's possible to add additional parameter to tile tiles handler that specify a stlye name or palettes.

The result: http://80.146.239.139/SpatialTutorial/07-ThematicTiles.html
