# Frontend

The demo frontend is written as an Angular app. The source code is in an other
git repo https://github.com/OpenHistoricalDataMap/ohdm-angular-frontend

For handling the tile request to the MapntikTileServer it uses the library
[OpenLayers](https://openlayers.org/). The source code for the map handling
is in [map.component.ts](https://github.com/OpenHistoricalDataMap/ohdm-angular-frontend/blob/master/src/app/map/map.component.ts).

![angular frontend](_static/frontend.png)

For faster tile request, use multiple domains. Each web browser has a limit how
many `HTTP` connection can be use at once. Therefore, to extend the limits, use multiple
domains. In OpenLayers you can set a multiple domains in an array with `OlXYZ`.

    this.source = new OlXYZ({
        urls: [
            "https://a.ohdm.net/" + mapDate.year + "/" + mapDate.month + "/" + mapDate.day + "/{z}/{x}/{y}/tile.png",
            "https://b.ohdm.net/" + mapDate.year + "/" + mapDate.month + "/" + mapDate.day + "/{z}/{x}/{y}/tile.png",
            "https://c.ohdm.net/" + mapDate.year + "/" + mapDate.month + "/" + mapDate.day + "/{z}/{x}/{y}/tile.png",
        ],
    });
