> The data from http://thematicmapping.org/downloads/world_borders.php is incomplete and has errors. Italy has a population of 5 mio!? Better get some professional data from DDS.

Now we'd like to give our countries different colors, depending on the population densitiy. This type of visualization is calle choropleth. For this purpose we join our geometry data with the data table and divide the population by the area of the country.

```C#
    // build the sql
    var query = string.Format(CultureInfo.InvariantCulture,
        @"SELECT WorldGeom.Id, AsBinary(Geometry), Pop/Area as PopDens FROM WorldGeom " +
        @"JOIN WorldData on WorldData.Id = WorldGeom.Id " +
        @"WHERE MBRIntersects(Geometry, BuildMbr({0}, {1}, {2}, {3}));",
        queryWindow.Left, queryWindow.Top, queryWindow.Right, queryWindow.Bottom);
```

To determine the color, we define a ```Classification``` class

```C#
    var choropleth = new Classification<double, Color>
    {
        MinValue = 0, // lower border for classification
        DefaultAttribute = Color.White, // color if key hits no class
        Values = new SortedList<double, Color> { // the classes
            { 50, Color.Green },
            { 100, Color.LightGreen },
            { 250, Color.Yellow }, 
            { 500,Color.Orange },
            { 1000, Color.Red },
            { 2500, Color.DarkRed },
            { double.MaxValue, Color.Purple } 
        }
    };
```

Now we can get the color from the ```popDens``` value

```C#
    double popDens = reader.IsDBNull(2)? -1 : reader.GetDouble(2);
    var color = choropleth.GetValue(popDens);
    var fill = new SolidBrush(Color.FromArgb(168, color.R, color.G, color.B));
```

We also build a legend in HTML to display the range of classes.

In this sample the rendering style cannot be changed from the client. But it's possible to add additional parameters to tile tiles handler that specify a style name or a palette that we can evaluate in our tiles handler.

The result: http://80.146.239.139/SpatialTutorial/07-ThematicTiles.html
