I'm using [Leaflet](http://leaflet.cloudmade.com/) as library for my interactive map. Leaflet allows to add an arbitrary "tile provider" as base map. A tile provider is a web service that delivers images with size 256x256 like these http://xmap-eu-n-test.cloud.ptvgroup.com/WMS/GetTile/xmap-ajaxbg/2117/1391/12.png. Leaflet loads the tiles and "stitches" the map from the images. If the user pans the map, only the new tiles have to be loaded, which makes this approach efficent. A tile is the combination of x/y/z, where z is the level and x,y the position of the tile within this level, you can find a good detailed explanation here http://msdn.microsoft.com/en-us/library/bb259689.aspx. 

[[images/tiling.png]]

When using PTV xMapServer as tiled map, there's the restriction that only the background-part (terrain, roads) are rendered as tiles. The foreground-part (smybols and labels) has to be rendered as a single image for the whole map viewport. To support this in Leaflet, we've built Leaflet-Plugin https://github.com/ptv-logistics/Leaflet.NonTiledLayer. 

[A basic boilerplate code for an xMapServer map in Leaflet](https://github.com/ptv-logistics/SpatialTutorial/blob/master/01-XMapLeaflet.html)

The result:
http://80.146.239.139/SpatialTutorial/01-XMapLeaflet.html
