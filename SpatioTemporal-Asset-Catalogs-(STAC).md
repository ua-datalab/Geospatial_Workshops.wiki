<a href= style="float:right" target="blank" rel="geojson">![geojson](https://github.com/jeffgillan/cloud-native-geospatial/blob/main/docs/images/stac1.png){ width="200" height="200" } </a>

## Introduction to STAC 

[SpatioTemporal Asset Catalogs (STAC)](https://stacspec.org/en) are json and geojson files that describe (i.e., metadata) and catalog geospatial assets for ease of discovery and sharing across the web. The geospatial assets can be any type of geospatial data, including imagery, point clouds, datacubes, and vector data. Developing STAC has been an open collaborative effort across the geospatial community with the goal of standardizing the way geospatial assets are described and shared across the web. 

Using the STAC model, geospatial assets can be stored anywhere in cloud storage (like s3, blob, google cloud, or Cyverse). The json and geojson files that are used to describe and locate the assets can also be located anywhere, but are all indexed in a central place, the [STAC Index](https://stacindex.org/). ***By using this model we are essentially creating one giant open catalog of geospatial data.*** 


<figure markdown>
  ![Image title](https://github.com/jeffgillan/cloud-native-geospatial/blob/main/docs/images/stac1.png){ width="450" }
  <figcaption>The STAC distributed catalog model </figcaption>
</figure>
