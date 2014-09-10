Now we can build an sql string from our tile key to query all gemetries which are within the tile.
```C#
// calc rect from tile key
var queryWindow = TransformTools.TileToWgs(x, y, z);

// build the sql
var strSql = string.Format(CultureInfo.InvariantCulture,
    "SELECT Id, AsBinary(Geometry) FROM WorldGeom " +
    "WHERE MBRIntersects(Geometry, BuildMbr({0}, {1}, {2}, {3}));",
    queryWindow.Left, queryWindow.Bottom, queryWindow.Right, queryWindow.Top);

using (SQLiteCommand command = new SQLiteCommand(strSql, Global.cn))
using (SQLiteDataReader reader = command.ExecuteReader())
{
    while (reader.Read())
    {
        int id = reader.GetInt32(0);
        byte[] wkb = reader[1] as byte[];
...
```
Now we need to get a graphics object from our wkb that we can draw into our graphics context. The tools class

https://github.com/oliverheilig/SpatialTutorial/blob/master/WkbTools.cs

Creates a GDI graphics object directrly from the wkb. It also does the transformatin on-the-fly, which makes it quite fast.

```C#
// create GDI path from wkb
var path = WkbToGdi.Parse(wkb, p => TransformTools.WgsToTile(x, y, z, p));

// fill polygon
var fill = new SolidBrush(Color.FromArgb(168, 0, 0, 255));
graphics.FillPath(fill, path);
fill.Dispose();

// draw outline
graphics.DrawPath(Pens.Black, path);
```
The result is blue semi-opaaue world polygons:
http://80.146.239.139/SpatialTutorial/06-SpatialLiteTiles.html

###Step8: Join with business data and create thematic maps

ToDo: explain http://80.146.239.139/SpatialTutorial/06-SpatialLiteTiles.html

###Step9: Add click-interaction

###Step10-xxx: Advanced rendering, interaction, analysis