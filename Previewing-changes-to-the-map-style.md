The map style is a template that is used to render raster tiles for all of the sources. It changes to the style can be previewed with kosmtik.

1. Create or download an mbtiles file of vector tiles. A sample file can be downloaded at http://data.openbounds.org/USAHunting/generated/US/MT/deerelklion-2016-2017.pbf.mbtiles
1. create a file named localconfig.js in the StyleTemplate.tm2 directory. The file should contain the following, but with the url change to the path of the mbtiles file you have downloaded:

    ```
    exports.LocalConfig = function (localizer, project) {
        project.mml.source[0] = {
            protocol: "mbtiles:",
            url: "mbtiles:///Users/jesse/downloads/deerelklion-2016-2017.pbf.mbtiles"
        }
        console.log("Style source config:" + JSON.stringify(project.mml.source[0]));
    };
    ```
1. cd into the directory where you have kosmtik installed
1. Install the `kosmtik-mbtiles-source` plugin, `node index.js plugins --install kosmtik-mbtiles-source`
1. Run kosmtik `node index.js serve ~/OpenHuntingData/StyleTemplate.tm2/project.yml`