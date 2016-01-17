> The data from http://thematicmapping.org/downloads/world_borders.php is incomplete and has errors. Italy has a population of 5 mio!? Better get some professional data from DDS.

Now we want to make our map interactive, so we can click on a country to get detailed information. We add a click hander function that makes a request on our middleware via jQuery and passes the latitude and longitude as paramters.

    map.on('click', function onMapClick(e) {
        $.ajax({
            url: "08-SpatialPickingHandler.ashx?lat=" + e.latlng.lat + "&lng=" + e.latlng.lng,
            type: "GET",
            success: function (data, status, xhr) {
                displayResult(data, e.latlng);
            }
        });
    });

The result: http://80.146.239.139/SpatialTutorial/08-SpatialPicking.html
