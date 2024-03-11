<img src="https://github.com/jeffgillan/cloud-native-geospatial/blob/main/docs/images/stac2.png" width=200>


## Introduction to STAC 

[SpatioTemporal Asset Catalogs (STAC)](https://stacspec.org/en) are [json](https://en.wikipedia.org/wiki/JSON) and [geojson](https://en.wikipedia.org/wiki/GeoJSON) files that describe (i.e., metadata) and catalog geospatial assets for ease of discovery and sharing across the web. The geospatial assets can be any type of geospatial data, including imagery, point clouds, datacubes, and vector data. Developing STAC has been an open collaborative effort across the geospatial community with the goal of standardizing the way geospatial assets are described and shared across the web. 

Using the STAC model, geospatial assets can be stored anywhere in cloud storage (like s3, blob, google cloud, or Cyverse). The json and geojson files that are used to describe and locate the assets can also be located anywhere, but are all indexed in a central place, the [STAC Browser](https://radiantearth.github.io/stac-browser/#/) and the [STAC Index](https://stacindex.org/). ***By using this model we are essentially creating one giant open catalog of geospatial data.*** 


<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/stac_cloud.png" width=500>

## Catalog Structure

<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/Catalog-layout.jpeg" width=500>

STAC consists of nested and hierarchical json and geojson files
There are four components to making a given STAC run. They can be used independently of one another, but most often they are all used together:

| Component | Definition | Format |
|-----------|------------|--------|
| `catalogs` | a file of links that provides a structure to organize and browse STAC Items and Collections | `JSON` |
| `collections` | additional information such as the extents, license, keywords, providers, etc that describe STAC Items | `JSON` |
| `item` | core atomic unit, representing a single spatiotemporal `asset` | `GeoJSON` |
| `assets` | the actual datasets presented through STAC | [Geotiffs](https://github.com/ua-datalab/Geospatial_Workshops/wiki/Cloud-Optimized-Geotiffs), [Point Clouds](https://github.com/ua-datalab/Geospatial_Workshops/wiki/Cloud-Optimized-Point-Clouds), [Zarr](https://github.com/ua-datalab/Geospatial_Workshops/wiki/Intro-to-Zarr-&-Xarray), etc


| `API` | a RESTful endpoint that enables search of STAC Items, specified in [OpenAPI](https://spec.openapis.org/oas/v3.1.0), following [OGC Web Feature Service 3.0](https://svn.osgeo.org/gdal/trunk/gdal/ogr/ogrsf_frmts/wfs/drv_wfs3.html) | Web Service |

### `asset`

The `assets` are the actual datasets presented through the STAC. 

The `assets` are typically stored in cloud optimized formats like [GeoTIFF (COG)](./cog.md) (`.tif`), [point cloud (COPC)](./copc.md) (`.laz`), or [datacubes](./zarr.md) like HDF5, NetCDF, Xarray, or Zarr (`.hdf`, `.nc`, `.DataArray`, `.zarr`).

within the `assets` block,  the `"href": "https://storage.googleapis.com/open-cogs/stac-examples/20201211_223832_CS2.tif"` points directly to the physical file on the internet.

When the asset file is in a cloud optimized format, it can be read dynamically without downloading the entire file.




### `items` 

An `item` is described by [GeoJSON](https://cogeo.org) with metadata which describe an `asset` and links to the actual data hosted on the internet. 

[`item` specification](https://github.com/radiantearth/stac-spec/blob/master/item-spec/item-spec.md)

`items` enable the client (a STAC Browser) to scan a `catalog` and present the metadata and to preview the `asset`.



### `catalogs` 

A `catalog` is a simple, flexible JSON file with links that provides the structure to organize and browse STAC `items`. 

[`catalog` specification](https://github.com/radiantearth/stac-spec/blob/master/catalog-spec/catalog-spec.md)


**STAC Catalog Relation and Media Types**

`Self`: Absolute URL to the JSON file

`Root`: URL to root `catalog` or `collection`

`Parent`: URL to a Parent STAC Specification (could be an `item`, `catalog`, or `collection`)

`Child`: URL to a Child STAC Specification (`item`, `catalog`, or `collection`)





### `collections`

`collections` include important annotation metadata about multiple `catalogs` and `items`.

[`collection` specification](https://github.com/radiantearth/stac-spec/blob/master/collection-spec/collection-spec.md)

A simple `collection` contains a minimum of three `JSON` items:

| Component | Definition | Format |
|-----------|------------|--------|
| `simple-item` | | `JSON` |
| `core-item` | | `JSON` |
| `extended-item` | | `JSON` |

## Browsing through STAC Catalogs 

Browsing through STAC catalogs to find data or imagery of interest can be done basically two way

* The [Radiant Earth STAC Browser](https://radiantearth.github.io/stac-browser/#/) provides a nice graphical interface to browse through content and a map to preview the data. There will typically be descriptions of the data including the data provider, the data license, and the data format. There will also be links to download or stream the actual data from it's location in cloud storage.



<img src="https://github.com/jeffgillan/cloud-native-geospatial/blob/main/docs/images/stac_5.png" width=600>

*Fig: Browsing Geospatial Data with STAC Browser*



* You can query and interact with STAC catalogs programmatically by using python libraries such as [pystac](https://pystac.readthedocs.io/en/latest/index.html) and [pystac_client](https://pystac-client.readthedocs.io/en/stable/index.html). 

[STAC Spec on GitHub](https://github.com/radiantearth/stac-spec)





### API 

The STAC API 

[`API` specification]()

## Creating your own STACs

Generating your own STACs can be done manually, programmatically, or using a templated editor. 

[Create a Catalog with PyStac](https://pystac.readthedocs.io/en/latest/index.html), a python library

[Tutorials to read/write STAC ](https://stacspec.org/en/tutorials/intro-to-stac/) using the python library [Pystac](https://pystac.readthedocs.io/en/latest/index.html)

[Official STAC Learning Examples](https://stacindex.org/learn)


* [Microsoft Planetary Computer STACs](https://planetarycomputer.microsoft.com/catalog)

* [Microsoft Planetary Computer Jupyter Notebook Examples](https://github.com/microsoft/PlanetaryComputerExamples)
