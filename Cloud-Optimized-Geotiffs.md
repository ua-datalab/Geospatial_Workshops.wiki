
<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/cog_santa_cruz.png" width=400>
<br/>

<img src="https://github.com/jeffgillan/cloud-native-geospatial/blob/main/docs/images/cog_logo.png" width=250>

<br/>
<br/>
<br/>

## Modes of Getting Data Through HTTP

### Traditional Download
1. The typical model of getting geospatial data is to download it to your local hard disk and analyze it using local resources. Because geospatial data can often be quite large, you may be filling up your local hard disk unnecessarily. Very often we are concerned with a small area of interest, but need to download a large file (e.g., satellite imagery scene). 

### Load Full Files Into Memory
2. Alternatively, many applications (QGIS, ArcGIS, python) can retrieve data from a url in cloud storage and bring it into the memory of your application. They data is not 'downloaded', but temporarily loaded in your application. However, large file sizes can quickly max out your memory. 

### Stream File Portions
3. To counteract the limitations of large file downloads and memory usage, we can stream subsets of geospatial data from cloud storage directly into an application for analysis. A useful analogy is how much of society consumes audio and video media nowadays. We have moved from downloading songs and movies to streaming them. We can do the same thing with geographic data! 

<br/>
<br/>

## TIFF

The [TIFF file format (Tagged Image File Format)](https://en.wikipedia.org/wiki/TIFF) is an old format dating back to 1992. TIFF are great for high-resolution verbatim [raster images](https://en.wikipedia.org/wiki/Raster_graphics). TIFF are still used a bit in high-end photography, but where it has really grown a second life is in digital cartography. The variation called [GeoTIFF](https://en.wikipedia.org/wiki/GeoTIFF) has been widely adopted as a way to share satellite images and other satellite data.

While the GeoTIFF file format has long been thought of as only suitable for raw data: if you wanted to display it on a map, you’d convert it into tiles. If you wanted a static image, you’d render it into a PNG or JPEG. But ***Cloud-Optimized GeoTIFF*** means that GeoTIFFs can be a bit more accessible than they used to be. 

<br/>
<br/>

## Cloud Optimized GeoTIFF (COG)
A [Cloud Optimized GeoTIFF (COG)](https://www.cogeo.org/) is a regular [GeoTIFF file](https://www.ogc.org/standards/geotiff), aimed at being hosted on a HTTP file server, with an internal organization that enables more efficient workflows on the cloud. We can stream portions of a GeoTIFF file from a server into a client application without having to download the full file.


COGs have three major features that are baked into the file: 

* [Internal tiling](#tiling)
* [Internal overview structures](#overviews)
* [HTTP GET Range Requests](#https-get-range-request)

### Tiling

Tiles are small, regular, and independent parts of a larger map. They are typically 256x256 pixels in size. COGs have tiles explicitly specified in their format structure, whereas regular GeoTIFFs may not. Tiling is a way to speed up map display because only the tiles that are visible in the current view need to be loaded.

<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/tiles.png" width=400>

### Overviews 

Overviews are downsampled thumbnail images of the tile. A COG will have many overviews matched to each [Zoom Level](https://wiki.openstreetmap.org/wiki/Zoom_levels).

<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/tiles_overviews.png" width=400>

<br/>



### HTTP(s) GET Range Request

The HTTP GET Range Request, also known as [Byte Serving](https://en.wikipedia.org/wiki/Byte_serving), allows a client to request specific chunks of the COG using a combination of the tiles and overviews. If you are zoomed into a specific portion of the COG, then you only request the tiles that are visible in the current view. This is the same technology that enables streaming of other media types like video and audio. 


Check out the [COG Specification](https://github.com/cogeotiff/cog-spec/blob/master/spec.md)
___

<br/>
<br/>

## Example COGs on the internet
There are numerous cloud based data stores hosting COGs, take a look through a few of these:


* [Microsoft Planetary Computer Catalog](https://planetarycomputer.microsoft.com/catalog) - most of the imagery datasets in Planetary Computer are hosted as COGs. You can also view the catalog through the Planetary Computer [STAC API browser](https://radiantearth.github.io/stac-browser/#/external/planetarycomputer.microsoft.com/api/stac/v1/)

* [ESA Sentinel-2 COGs](https://registry.opendata.aws/sentinel-2-l2a-cogs/)


* [Planet](https://www.planet.com/) is streaming out their imagery as COGs. You can also do simple analysis of COGs directly within the Planet platform. 

* This [example COG](https://ps2.d2s.org/sharemap?file_id=c5779119-63a4-4b84-9435-6c37414105e6&symbology=eyJyZWQiOnsiaWR4IjoxLCJtYXgiOjI1NSwibWluIjowLCJ1c2VyTWF4IjoyNTUsInVzZXJNaW4iOjB9LCJibHVlIjp7ImlkeCI6MywibWF4IjoyNTUsIm1pbiI6MCwidXNlck1heCI6MjU1LCJ1c2VyTWluIjowfSwibW9kZSI6Im1pbk1heCIsImdyZWVuIjp7ImlkeCI6MiwibWF4IjoyNTUsIm1pbiI6MCwidXNlck1heCI6MjU1LCJ1c2VyTWluIjowfSwibWVhblN0ZERldiI6Miwib3BhY2l0eSI6MTAwfQ==) is a drone orthomosaic that is hosted in [Data-to-Science](https://ps2.d2s.org) platform. 

* Here is another [example COG](https://ps2.d2s.org/sharemap?file_id=2755d0e2-b9ea-48c6-baa6-cc60c328248c&symbology=eyJtYXgiOjE1MCwibWluIjo0LCJtb2RlIjoibWluTWF4Iiwib3BhY2l0eSI6MTAwLCJ1c2VyTWF4IjoxNTAsInVzZXJNaW4iOjQsImNvbG9yUmFtcCI6Im5pcHlfc3BlY3RyYWwiLCJtZWFuU3RkRGV2IjoyfQ==) showing a drone imagery classification in [Data-to-Science](https://ps2.d2s.org) platform. 
___

<br/>
<br/>

## Applications that can use COGs

**COGs are geotiffs**, so any software application that can read and work with geotiffs will be able to read and work with COGs. This includes QGIS, ArcGIS, and Google Earth Engine.

* Learn how to Stream COGs into QGIS with this [tutorial](https://www.gillanscience.com/cloud-native-geospatial/cog/#stream-cogs-into-qgis)

* You can stream COGs into ArcGIS Pro following this [tutorial](https://opengislab.com/blog/2021/4/25/accessing-cloud-optimized-geotiffs-in-arcgis-pro).


* You can [import](https://developers.google.com/earth-engine/guides/image_overview) and [export](https://developers.google.com/earth-engine/guides/exporting_images) Cloud Optimized Geotiffs in GEE

___

<br/>
<br/>

## Creating Your Own COGs

Creating COGs can be accomplished using:

* ArcGIS Pro 3.3 can write COGs

* [GDAL](https://gdal.org)command line tool. See [this tutorial](https://www.gillanscience.com/cloud-native-geospatial/cog/#create-cogs-with-gdal) on using GDAL.

* [Cogger](https://github.com/airbusgeo/cogger) is a rapid COG generator from GeoTIFF

* In the python ecosystem [rio-cogeo](https://github.com/cogeotiff/rio-cogeo) is a RasterIO plugin to create and validate COGs. This is a python binding, meaning you still have to have GDAL installed on the computer where you are running the python code.  

___

<br/>

## Stream COGs out of Cyverse Data Store

Please see [this tutorial](https://www.gillanscience.com/cloud-native-geospatial/cog/#use-cyverse-to-store-and-share-your-cog) to learn how to use the Cyverse Data Store and stream COGs from it. 

___

<br/>

## Jupyter Notebook Example

To solidify our understanding of COGs, let's do a hands-on example using a Jupyter Notebook hosted in Google Colab. The Notebook will show you how to write code to bring COGs into your python environment and do some simple analysis. [![Open Colab Notebook](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ua-datalab/Geospatial_Workshops/blob/main/notebooks/COGs.ipynb)

___

<br/>

## If I have COGs, do I still need a tile server? 
The breakthrough of COGs is that they have internal tiling which allows them to be streamed into applications without the need for an additional tile server. For most individuals and small organizations, this should be all you need. 

However, there are a few reasons why you might still want to use a tile server with COGs:

* Performance: Tile servers can cache tiles in memory, which can improve performance by reducing the number of times that tiles need to be read from disk.

* Scalability: Tile servers can be scaled to handle large numbers of requests.

* Security: Tile servers can be used to encrypt tiles, which can help to protect them from unauthorized access. If you are streaming COGs to a large number of clients or if you need to ensure that your tiles are secure, then I recommend using a tile server. However, if you are only streaming COGs to a small number of clients and you do not need to worry about security, then you can use the built-in tiles in COGs.

## How are COGs different from XYZ and WMTS tiles?

Web mapping tile services (WMTS) and XYZ tiles are primarily designed for efficient map display in web environments. Their main goal is to provide quick and seamless map visualizations over the internet by serving small, pre-defined tiles at multiple zoom levels. These tiles are ideal for web maps where users might pan and zoom around the globe, as the small tiles can be fetched and displayed rapidly.

However, for analysis purposes – where users might want to compute statistics, apply algorithms, or extract detailed information from imagery or raster data – these tiling methods are not optimal. The reason is that analysis often requires access to raw, high-resolution data rather than the downsampled or potentially lossy representations provided by these tiles.

That's where formats like Cloud Optimized GeoTIFFs (COGs) come into play. COGs are designed to allow for efficient access to high-resolution raster datasets, making them more suited for analytical purposes. With COGs, one can access and process only specific portions of a large raster without downloading the entire file, making it efficient for cloud-based analysis workflows.

**In summary, COGs are designed for efficient access to high-resolution raster data, while XYZ and WMTS tiles are designed for efficient map display.**

<br/>

___

<br/>
<br/>


### Additional Resources

[COGS in Production blog post by Sean Rennie](https://sean-rennie.medium.com/cogs-in-production-e9a42c7f54e4)

[Blog on COGs](https://www.postholer.com/portfolio/index.php?example=serverless)

[Mapscaping on COGS](https://mapscaping.com/complete-guide-to-cloud-optimized-geotiffs/)
 