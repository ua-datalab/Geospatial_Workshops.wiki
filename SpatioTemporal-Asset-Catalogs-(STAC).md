<img src="https://github.com/jeffgillan/cloud-native-geospatial/blob/main/docs/images/stac2.png" width=200>

### Watch a Recording of the Workshop

<a href="https://www.youtube.com/watch?v=2usf8Qo9qf8&list=PLohiBOvMMwCsICfZRYmnAIW3xNb1Gvpis&index=8">
    <img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/stac_video.png" alt="Example Image" width="400" height="250"/>
</a>

<br/>
<br/>


## Introduction to STAC 

[SpatioTemporal Asset Catalogs (STAC)](https://stacspec.org/en) are [json](https://en.wikipedia.org/wiki/JSON) and [geojson](https://en.wikipedia.org/wiki/GeoJSON) files that describe (i.e., metadata) and catalog geospatial assets for ease of discovery and sharing across the web. The geospatial assets can be any type of geospatial data, including imagery, point clouds, datacubes, and vector data. Developing STAC has been an open collaborative effort across the geospatial community with the goal of standardizing the way geospatial assets are described and shared across the web. Groups like NASA, European Space Agency, USGS, Google Earth Engine, Open Topography, Maxar, Planet, and Microsoft Planetary Computer are describing their geospatial data using the STAC protocol. 

Using the STAC model, geospatial assets can be stored anywhere in cloud storage (like s3, blob, google cloud, or Cyverse). The json and geojson files that are used to describe and locate the assets can also be located anywhere, but are all indexed in a central place, the [STAC Browser](https://radiantearth.github.io/stac-browser/#/) and the [STAC Index](https://stacindex.org/). ***By using this model we are essentially creating one giant open catalog of geospatial data.*** 


<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/stac_cloud.png" width=500>

<br/>
<br/>

## Catalog Structure

<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/catalog_structure.png" width=600>

STAC consists of nested and hierarchical json and geojson files that link to each other. 
There are four components to making a given STAC run. They can be used independently of one another, but most often they are all used together:

| Component | Definition | Format |
|-----------|------------|--------|
| `catalogs` | a file of links that provides a structure to organize and browse STAC Items and Collections | `JSON` |
| `collections` | additional information such as the extents, license, keywords, providers, etc that describe STAC Items | `JSON` |
| `item` | core atomic unit, representing a single spatiotemporal item | `GeoJSON` |
| `assets` | the actual datasets presented through STAC | [Geotiffs](https://github.com/ua-datalab/Geospatial_Workshops/wiki/Cloud-Optimized-Geotiffs), [Point Clouds](https://github.com/ua-datalab/Geospatial_Workshops/wiki/Cloud-Optimized-Point-Clouds), [Zarr](https://github.com/ua-datalab/Geospatial_Workshops/wiki/Intro-to-Zarr-&-Xarray), etc


### `catalogs` 

A `catalog` is a simple, flexible JSON file with links that provides the structure to organize and browse STAC `collections` & `items`. 

[`catalog` specification](https://github.com/radiantearth/stac-spec/blob/master/catalog-spec/catalog-spec.md)
**STAC Catalog Relation and Media Types**

[Catalog Json Example](https://github.com/radiantearth/stac-spec/blob/master/examples/catalog.json)

<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/catalog_json.png" width=500>


### `collections`

`collections` include important annotation metadata about multiple `catalogs` and `items`.

[`collection` specification](https://github.com/radiantearth/stac-spec/blob/master/collection-spec/collection-spec.md)

[Collection Json Example](https://github.com/radiantearth/stac-spec/blob/master/examples/collection.json)

<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/collection_json.png" width=500>


### `items` 

An `item` is described by [GeoJSON](https://cogeo.org) with metadata which describe an `asset` and links to the actual data hosted on the internet. 

[`item` specification](https://github.com/radiantearth/stac-spec/blob/master/item-spec/item-spec.md)

[Item Geojson Example](https://github.com/radiantearth/stac-spec/blob/master/examples/core-item.json)

<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/item_geojson.png" width=500>

<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/geojson-example.png" width=700>

<br/>
<br/>

## Static v. Dynamic Catalogs

Static STAC catalogs consist of the 4 STAC components hosted on a web server or in cloud storage. A dynamic STAC catalog is the same thing but is implemented in a data API. The API enables programmatic spatiotemporal queries of the STAC, whereas the static catalogs do not. The STAC API is a RESTful endpoint that enables search of STAC Items, specified in [OpenAPI](https://spec.openapis.org/oas/v3.1.0), following [OGC Web Feature Service 3.0](https://svn.osgeo.org/gdal/trunk/gdal/ogr/ogrsf_frmts/wfs/drv_wfs3.html).

<br/>
<br/>

## Browsing through STAC Catalogs 

The [Radiant Earth STAC Browser](https://radiantearth.github.io/stac-browser/#/) provides a nice graphical interface to browse through content and a map to preview the data. There will typically be descriptions of the data including the data provider, the data license, and the data format. There will also be links to download or stream the actual data from it's location in cloud storage.

<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/stac_browse.gif" width=850>

*Fig: Browsing Geospatial Data with STAC Browser*

<br/>
<br/>

## Programmatically Crawling STAC 
You can query and interact with STAC catalogs programmatically by using python libraries such as [pystac](https://pystac.readthedocs.io/en/latest/index.html) and [pystac_client](https://pystac-client.readthedocs.io/en/stable/index.html). 

Learn to access STAC using python tools with the Jupyter Notebook tutorial
[![Open Colab Notebook](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ua-datalab/Geospatial_Workshops/blob/main/notebooks/STAC_crawl.ipynb)



<br/>
<br/>

## Creating your own STACs

Generating your own STACs can be done manually, programmatically, or using a templated editor. 

Create a Catalog with the python library [PyStac](https://pystac.readthedocs.io/en/latest/index.html).

[Tutorials to read/write STAC ](https://stacspec.org/en/tutorials/intro-to-stac/) using the python library [Pystac](https://pystac.readthedocs.io/en/latest/index.html)

[Official STAC Learning Examples](https://stacindex.org/learn)

An example python script to create STAC can be found [here](https://github.com/cyverse-gis/cyverse-stac/blob/main/scripts/STAC_creation_latest.ipynb).


