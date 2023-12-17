### Essential Geospatial Python libraries For Raster Data

* [**GDAL**](https://gdal.org/). _GDAL_ is a translator library for [_raster_](https://en.wikipedia.org/wiki/Raster_graphics) and [_vector_](https://en.wikipedia.org/wiki/Vector_graphics) geospatial data formats that is released under an MIT style Open Source License by the [_Open Source Geospatial Foundation_](https://www.osgeo.org/).
* [**RasterFrames**](https://rasterframes.io/). _RasterFrames_ brings together Earth-observation (EO) data access, cloud computing, and DataFrame-based data science. The recent explosion of EO data from public and private satellite operators presents both a huge opportunity and a huge challenge to the data analysis community.
* [**rasterio**](https://rasterio.readthedocs.io/en/latest/index.html). _Rasterio_ allows access to geospatial [_raster_](https://en.wikipedia.org/wiki/Raster_graphics) data.
* [**rasterstats**](https://pythonhosted.org/rasterstats/index.html). _Rasterstats_ is a Python module for summarizing geospatial raster datasets based on vector geometries. It includes functions for zonal statistics and interpolated point queries. The command-line interface allows for easy interoperability with other [_GeoJSON_](https://geojson.org/) tools.
* [**RSGISLib**](http://rsgislib.org/about.html).The _Remote Sensing and Geographical Information Systems software Library (RSGISLib)_, contains a number of algorithms for processing and analysing remote sensing data that are the product of research carried out by the authors and their collaborators. 

### Essential Geospatial Python libraries For Vector Data

* [**fiona**](https://fiona.readthedocs.io/en/latest/). _Fiona_ focuses on reading and writing data in standard Python IO style and relies upon familiar Python types and protocols such as files, dictionaries, mappings, and iterators. Fiona can read and write real-world data using multi-layered GIS formats and zipped virtual file systems and integrates readily with other Python GIS packages such as [pyproj](https://pypi.org/project/pyproj/), [Rtree](https://pypi.org/project/Rtree/), and [Shapely](https://shapely.readthedocs.io/en/stable/).

* [**GDAL/OGR**](https://gdal.org/programs/index.html#vector-programs). Several software programs use the GDAL/OGR libraries to allow them to read and write multiple GIS formats.
* [**geomesa**](https://www.geomesa.org/). GeoMesa is an open source suite of tools that enables large-scale geospatial querying and analytics on distributed computing systems. GeoMesa provides spatio-temporal indexing on top of the Accumulo, HBase, Google Bigtable and Cassandra databases for massive storage of point, line, and polygon data. GeoMesa also provides near real time stream processing of spatio-temporal data by layering spatial semantics on top of Apache Kafka. 
* [**geopandas**](https://geopandas.org/en/stable/). _GeoPandas_ is an open source Python library for working geospatial data. GeoPandas extends the datatypes used by [pandas](https://pandas.pydata.org/) to allow spatial operations on geometric types. Geometric operations are performed by [shapely](https://shapely.readthedocs.io/en/stable/). GeoPandas further depends on [fiona](https://fiona.readthedocs.io/en/latest/) for file access and [matplotlib](https://matplotlib.org/) for data visualization.
* [**pyproj**](https://pypi.org/project/pyproj/). Python interface to [_PROJ_](https://proj.org/) (cartographic projections and coordinate transformations library).
* [**shapely**](https://shapely.readthedocs.io/en/stable/). _Shapely_ is a BSD-license Python package for manipulation and analysis of planar geometric objects. 

### Essential Geospatial Python libraries For Point Clouds

* [**PDAL**](https://pdal.io/en/latest/index.html). _PDAL_ is a C++ library for translating and manipulating [point cloud data](https://en.wikipedia.org/wiki/Point_cloud). It is very much like the [GDAL](https://gdal.org/) library which handles raster and vector data. 
* [**laspy**](https://laspy.readthedocs.io/en/latest/index.html). [LAS](https://www.asprs.org/divisions-committees/lidar-division/laser-las-file-format-exchange-activities) (and its compressed counterpart LAZ), is a popular format for lidar point cloud and full waveform, _laspy_ reads and writes these formats and provides a Python API via Numpy Arrays.
* [**numpy**](https://numpy.org). _NumPy_ is the fundamental library for scientific computing in Python. When combined with a reader/writer library like _LasPy_, we can store point cloud data in a NumPy array, as well as filter/process the data. NumPy is also good for general use across the geospatial domain.

## R packages

RGDAL

lidR

raster

sf

rgeos

sp

randomForests

C50

ForestTools

ggplot2

rTLS

TreeLS

spatstat

gstat

doParallel

Tmap


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [  CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[UArizona DataLab](https://www.datascience.arizona.edu/education/uarizona-data-lab), Data Science Institute, University of Arizona, 2023.

<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29_0.svg" width="256">