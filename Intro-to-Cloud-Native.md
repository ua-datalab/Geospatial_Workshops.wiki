<img src="https://github.com/jeffgillan/cloud-native-geospatial/blob/main/docs/images/cloudy.gif" width=400>


The future of geographic information systems (GIS) and geoinformatics is in the cloud. Geospatial data are some of the largest and most important data produced today. Working with the massive volume of GIS data that are now hosted on commercial cloud requires GIS specialists and researchers to take a cloud-native approach to working with their data.  

Geospatial data formats are evolving toward being completely cloud-native, meaning that they can be instantly searched, queried, and analyzed on the cloud using cyberGIS without the expectation that they be downloaded to a local workstation or laptop for analysis. There is already a growing ecosystem of software applications for working with these data which are open-source and open-access.  

## Let's Use the Cloud!

<img align="right" width="300" height="300" src="https://github.com/jeffgillan/cloud-native-geospatial/blob/main/docs/images/cloud_graphic.png">


GIS and Remote Sensing have become essential tools in many industries and fields of study. The amount of data being collected, analyzed, and available on the web is growing exponentially. So much so that the traditional model of downloading data to your individual desktop computers (for analysis and storage) is becoming a major limitation. 

Cloud Native Geospatial aims to shift the 'Download' model by moving many aspects of data storage, sharing, and compute onto the web using cloud infrastructure. These advances hold the potential to foster collaborations, promote data-driven discovery, drive scientific innovation, increase transparency and improve reproducibility.


<img align="right" width="300" height="300" src="https://github.com/jeffgillan/cloud-native-geospatial/blob/main/docs/images/cloud_storage.png">

### Data Storage
In a Cloud Native model, geospatial data should be stored in cloud object storage and be available to anyone through a public url. Commercial object storage providers include [Amazon S3](https://aws.amazon.com/s3/), [Google Cloud Storage](https://cloud.google.com/storage), and [Microsoft Azure Blob Storage](https://azure.microsoft.com/en-us/services/storage/blobs/). For the academic and research communities, storage options include [Cyverse Data Store](https://cyverse.org/data-store) and [Open Storage Network](https://www.openstoragenetwork.org/).

Utilizing existing cloud storage infrastructure eliminates the need for data providers to maintain their own servers (and APIs) and allows them to focus more on their mission. It empowers individuals to easily share their data on the web while eliminating costly local storage. Cloud storage is also a great solution for never losing your data due to hardware failure. [Abernathey et al. (2021)](https://doi.org/10.1109/MCSE.2021.3059437) provides a excellent overview of the benefits of cloud storage.

### Data Sharing 
Sharing of geospatial data from cloud storage can be greatly improved with the use of **Cloud Native Formats**. These formats are designed to be used in the cloud and are built for http streaming. This means that users can view and analyze data without downloading the entire dataset. Analagously, this is like going from the original [Napster](https://en.wikipedia.org/wiki/Napster) model of downloading music to the Spotify model of streaming music.

There is a cloud native format to fit almost any geospatial data type. For example, [GeoJSON](geojson.md) is a cloud native format for vector data, [Cloud Optimized GeoTIFF (COG)](cog.md) is a cloud native format for raster data, and [Cloud Optimized Point Cloud (COPC)](copc.md) is a cloud native format for point cloud data. [Zarr](zarr.md) is cloud native formats that can be used for multi-dimensional raster data.

<center>
<a href="https://geojson.io" style="float:left" target="blank" rel="geojson">![geojson](https://brands.home-assistant.io/_/geo_json_events/logo.png){ width="200" height="25" } </a>

<a href="https://cogeo.org" style="float:right" target="blank" rel="cog">![cog](https://www.cogeo.org/images/logo/Cog-02.png){ width="200" height="50" } </a> 

<a href="https://stacspec.org" style="float:center" target="blank" rel="stac">![stac](https://d33wubrfki0l68.cloudfront.net/22691a3c3002324451ed99f4009de8aab761e1b7/d24da/public/images-original/stac-01.png){ width="200" height="25" } </a>
</center> 

<center>
<a href="https://zarr.readthedocs.io" style="float:left" target="blank" rel="zarr">![zarr](https://zarr.readthedocs.io/en/stable/_static/logo1.png){ width="100" } </a>
<a href="https://docs.xarray.dev" style="float:center" target="blank" rel="xarray">![xarray](https://docs.xarray.dev/en/stable/_static/dataset-diagram-logo.png){ width="200" } </a> 
<a href="https://copc.io" style="float:right" target="blank" rel="copc">![copc](https://copc.io/COPC_IO-Logo-2color.png){ width="200" } </a> 
</center>