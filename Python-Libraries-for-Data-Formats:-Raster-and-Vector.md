(**This page: https://github.com/ua-datalab/Geospatial_Workshops/wiki/Python-Libraries-for-Data-Formats:-Raster-and-Vector**)

<img src="https://images.unsplash.com/photo-1446776811953-b23d57bd21aa?q=80&w=1772&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D" width=840>

(Image credit: [NASA, Unsplash](https://unsplash.com/@nasa))

### Watch a Recording of the Workshop



<a href="https://www.youtube.com/watch?v=xSfQpG8SLg4">
    <img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/23Jan24_raster_vector_python.png" alt="Example Image" width="400" height="250"/>
</a>

## Introduction

[**Earth science or geoscience**](https://en.wikipedia.org/wiki/Earth_science) includes all fields of natural science related to the planet Earth. This is a branch of science dealing with the physical, chemical, and biological complex constitutions and synergistic linkages. Earth science encompasses four main branches of study the [biosphere](https://en.wikipedia.org/wiki/Biosphere), the [hydrosphere](https://en.wikipedia.org/wiki/Hydrosphere), the  [atmosphere](https://en.wikipedia.org/wiki/Atmosphere), and the [lithosphere](https://en.wikipedia.org/wiki/Lithosphere), each of which is further broken down into more specialized fields.

[Python](https://www.python.org) is a widely used, open-source programming language. In Earth science, scientific programming languages like Python, help you speed up and automate lengthy tasks like selecting and downloading large datasets or performing repetitive calculations that you might otherwise have to do manually.

Depending on the type of scientific application sensor or measuring device, geoscience associated data is stored in many [formats and data types](https://gisgeography.com/gis-formats/). We need to be aware of this, so we can plan how to read data into our analysis environment.

<img src="https://miro.medium.com/v2/resize:fit:2000/format:webp/1*fsbAbFwpsG2ZbSkHdqBkoQ.png" width=840>

(Image credit: Florent Poux. Towards Data Science, Medium.)

***

## Geospatial Data File Formats

### Vector File Formats

These files are composed of vertices and paths. The basic elements for vector data are points, lines and polygons (areas). 

| Extension | File type | Description |
| :--: | :--: | :-- |
|  .shp, .shx, .dbf | [Shapefile](https://en.wikipedia.org/wiki/Shapefile)  | The ESRI Shapefile has become an industry standard geospatial data format. | 
| .GEOJSON, .JSON | [Geographic JavaScript Object Notation (GeoJSON)](https://en.wikipedia.org/wiki/GeoJSON) | GeoJSON is an [open standard](https://en.wikipedia.org/wiki/Open_standard) format designed for representing [simple geographical features](https://en.wikipedia.org/wiki/Simple_Features), along with their non-spatial attributes. It is based on the [JSON](https://en.wikipedia.org/wiki/JSON) format. |
| .KML, .KMZ | [Keyhole Markup Language](https://en.wikipedia.org/wiki/Keyhole_Markup_Language) | KML is an [XML](https://en.wikipedia.org/wiki/XML) notation for expressing geographic annotation and visualization within two-dimensional maps and three-dimensional [Earth](https://en.wikipedia.org/wiki/Earth) browsers. | 

### Raster File Formats

| Extension | File type | Description |
| :--: | :--: | :-- |
| .dem | [Digital Elevation Model (DEM)](https://en.wikipedia.org/wiki/Digital_elevation_model) | DEM is a raster format used by the USGS to record elevation information. |
| .tif | [GeoTIFF](https://en.wikipedia.org/wiki/GeoTIFF) | As part of the header of the TIFF file, this provides the Lat/Long boundary extent of the data. |
| .cog | [Cloud Optimized TIFF (COG)](https://www.cogeo.org/) | An imagery format for cloud-native geospatial processing. | 
| .LAS, .LAZ,.XYZ | [LiDAR point cloud](https://en.wikipedia.org/wiki/LAS_file_format) | File format designed for the interchange and archiving of [lidar](https://en.wikipedia.org/wiki/Lidar) [point cloud](https://en.wikipedia.org/wiki/Point_cloud) data. | 
| .COPC | [Cloud Optimized Point Cloud](https://copc.io/) | A COPC file is a LAZ 1.4 file that stores point data organized in a clustered octree. |

### Multitemporal File Formats

| Extension | File type | Description |
| :--: | :--: | :-- |
| .nc | [Network Common Data Form (NetCDF)](https://en.wikipedia.org/wiki/NetCDF) | NetCDF is a data format that allows access, and sharing of [array-oriented](https://en.wikipedia.org/wiki/Array_programming) scientific data. |
| .hdf | [Hierarchical Data Format (HDF)](https://en.wikipedia.org/wiki/Hierarchical_Data_Format) | HDF is a set of file formats (HDF4, HDF5) designed to store and organize large amounts of data. | 
| .GRIB | [General Regularly-distributed Information in Binary form (GRIB)](https://en.wikipedia.org/wiki/GRIB) | GRIB is a concise data format commonly used in [meteorology](https://en.wikipedia.org/wiki/Meteorology) to store historical and [forecast](https://en.wikipedia.org/wiki/Weather_forecast) weather data. | 

***

## Basic Python Libraries

There is a set of basic general Python libraries that allows us to perform data analysis and data visualization. They involve a set of data structures, available mathematical operations, defined statistical analysis functions and a collection of different functions to visualize data properties.

* [**numpy**](https://numpy.org). _NumPy_ is the fundamental library for scientific computing in Python. It provides a multidimensional array object, various derived objects (such as masked arrays and matrices), and an assortment of routines for fast operations on arrays, including mathematical, logical, shape manipulation, sorting, selecting, I/O, discrete Fourier transforms, basic linear algebra, basic statistical operations, random simulation and more.
* [**matplotlib**](https://matplotlib.org). _Matplotlib_ is the main plotting library for Python. It provides an object-oriented API for embedding plots into applications using general-purpose GUI toolkits. A more popular and user friendly visualization library derived from Matplotlib is [_Seaborn_](https://seaborn.pydata.org).
* [**pandas**](https://pandas.pydata.org/). _Pandas_ is a Python software library for data manipulation and analysis. In particular, it offers data structures and operations for manipulating numerical tables and time series. It is free software released under the three-clause BSD license.
* [**scipy**](https://scipy.org). SciPy is a free and open-source Python library used for scientific computing and technical computing. It includes modules for optimization, linear algebra, integration, interpolation, special functions, FFT, signal and image processing, ODE solvers and other tasks common in science and engineering.

## Python Libraries for Geospatial Data

There is a collection of available Python Libraries to work with spatially distribuited data. We mention a list of the most relevant ones.

### Essential General Python Libraries

* [**arraylake**](https://docs.earthmover.io/). _Arraylake_ is a data lake platform for managing multidimensional arrays and metadata in the cloud. 
* [**dask**](https://www.dask.org). _Dask_ is a flexible library for parallel computing in Python.
* [**kerchunk**](https://fsspec.github.io/kerchunk/). Kerchunk is a library that provides a unified way to represent a variety of chunked, compressed data formats (e.g. NetCDF/HDF5, GRIB2, TIFF, …), allowing efficient access to the data from traditional file systems or cloud object storage.
*  [**numba**](https://numba.pydata.org). _Numba_ is an open source [JIT compiler](https://en.wikipedia.org/wiki/Just-in-time_compilation) that translates a subset of Python and NumPy code into fast machine code.
* [**pooch**](https://www.fatiando.org/pooch/latest/). _Pooch_ is a data file downloader.  
* [**pystac**](https://pystac.readthedocs.io/en/stable/). _PySTAC_ is a library for working with [SpatioTemporal Asset Catalogs (_STAC_)](https://stacspec.org/en).
* [**stackstac**](https://pypi.org/project/stackstac/). Load a _STAC_ collection into xarray with dask.
* [**torchgeo**](https://torchgeo.readthedocs.io/en/stable/tutorials/getting_started.html). _Torchgeo_ is a geospatial machine learning library.
* [**xarray**](https://docs.xarray.dev/en/stable/index.html). _Xarray_ is an open-source project and Python package that introduces labels in the form of dimensions, coordinates, and attributes on top of raw NumPy-like arrays, which allows for a more intuitive, more concise, and less error-prone user experience.
* [**xarray-spatial**](https://xarray-spatial.org). _Xarray-Spatial_ implements common raster analysis functions using Numba and provides an easy-to-install, easy-to-extend codebase for raster analysis.
* [**xCDAT**](https://xcdat.readthedocs.io/en/latest/index.html). _xCDAT_ (Xarray Climate Data Analysis Tools) is an extension of [xarray](https://github.com/pydata/xarray) for climate data analysis on structured grids.
* [**zarr**](https://zarr.readthedocs.io/en/stable/). _Zarr_ is a format for the storage of chunked, compressed, N-dimensional arrays.

### Essential Geospatial Python Libraries for Raster Data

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

### Essential Python Libraries for Geospatial Data Visualization

<img src="https://hvplot.holoviz.org/assets/diagram.svg" width=640>

* [**Matplotlib**](https://matplotlib.org/). _Matplotlib_ is the main library for creating static, animated, and interactive visualizations in Python.
* [**Bokeh**](https://bokeh.org/). _Bokeh_ is an interactive visualization library for modern web browsers.
* [**Datashader**](https://datashader.org/). _Datashader_ is a graphics pipeline system for creating meaningful representations of large datasets.
* [**Folium**](https://python-visualization.github.io/folium/latest/). _Folium_ builds on the data wrangling strengths of the Python ecosystem and the mapping strengths of the [Leaflet.js](https://leafletjs.com/) library. 
* [**GeoPandas**](https://geopandas.org/en/stable/). _GeoPandas is an open source project to make working with geospatial data in python easier.
* [**geoplotlib**](https://github.com/andrea-cuttone/geoplotlib). _Geoplotlib_ is a python toolbox for visualizing geographical data and making maps.
* [**GeoViews**](https://geoviews.org/). _GeoViews_ is a Python library that makes it easy to explore and visualize geographical, meteorological, and oceanographic datasets.
* [**Holoviews**](https://www.holoviews.org/). _HoloViews_ is an [open-source](https://github.com/holoviz/holoviews/blob/main/LICENSE.txt) Python library designed to make data analysis and visualization seamless and simple. 
* [**hvPlot**](https://hvplot.holoviz.org/). API for data exploration and visualization.
* [**ipyleaflet**](https://ipyleaflet.readthedocs.io/en/latest/)._Ipyleaflet_ is a [Jupyter widget](https://ipywidgets.readthedocs.io/) for [Leaflet.js](https://leafletjs.com/) , enabling interactive maps in the Jupyter notebook.  
* [**kepler.gl**](https://kepler.gl/). _Kepler.gl_ is a geospatial analysis tool for large-scale data sets.
* [**samgeo**](https://samgeo.gishub.org). A Python package for segmenting geospatial data with the Segment Anything Model (SAM).

***

📝 [**See Jupyter Notebook Examples**](https://github.com/ua-datalab/Geospatial_Workshops/tree/main/notebooks) 👈 

more [**Planetary Computer Examples**](https://github.com/microsoft/PlanetaryComputerExamples)

***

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

***

## General Geospatial Data Science References


### Geospatial data analysis using Python


* [A course on Geographic Data Science](https://darribas.org/gds_course/content/home.html). University of Liverpool. Dani Arribas-Bel.
* [An Introduction to Earth and Environmental Data Science](https://earth-env-data-science.github.io/intro.html). Ryan Abernathey.
* [Cloud-Based Remote Sensing with Google Earth Engine: Fundamentals and Applications](https://www.eefabook.org/). Rebecca Moore, Google Earth & Earth Engine.
* [Earth Lab](https://www.earthdatascience.org). Resources developed by [Earth Lab at University of Colorado](https://earthlab.colorado.edu), Boulder. The website contains, course lessons and blog posts related to earth data science.
*  [Geographic Data Science with Python](https://geographicdata.science/book/intro.html). Sergio J. Rey, Dani Arribas-Bel, Levi J. Wolf.
*  [Geospatial Data Science](https://github.com/mszell/geospatialdatascience). Michael Szell. University of Copenhagen.
*  [Introduction to Python for Geographic Data Analysis](https://pythongis.org/index.html). Henrikki Tenkan
en, Vuokko Heikinheimo & David Whipp.
*  [Introduction to Spatial Data Programming with Python](https://geobgu.xyz/py/index.html).  Michael Dorman. Department of Geography and Environmental Development, Ben-Gurion University of the Negev.
* [Jupyter Meets the Earth](https://jupytearth.org/index.html). 
* [Project Pythia](https://projectpythia.org). An education and training hub for the geoscientific Python community.
* [Spatial Data Management](https://geog-414.gishub.org/index.html). Qiusheng Wu. University of Tennessee, Knoxville. 
* [The Ultimate List of GIS Formats and Geospatial File Extensions](https://gisgeography.com/gis-formats/). GISGeography.

### Geospatial data analysis using R.

* [CRAN Task View: Analysis of Spatial Data](https://cran.r-project.org/web/views/Spatial.html)
* [Geocomputation with R](https://r.geocompx.org/). Robin Lovelace, Jakub Nowosad, Jannes Muenchow.
* [Get Spatial! Using R as GIS](https://mhallwor.github.io/_pages/welcome). Michael T. Hallworth & Clark S. Rushing.
* [Introduction to visualising spatial data in R](https://github.com/Robinlovelace/Creating-maps-in-R/blob/master/intro-spatial-rl.pdf). Robin Lovelace, James Cheshire, Rachel Oldroyd, and others.
* [Spatial Data Science. With Applications in R](https://r-spatial.org/book/). Edzer Pebesma (Universität Münster), Roger Bivand (Norwegian School of Economics).
* [Spatial Data Science with R and "terra"](https://rspatial.org/). 

## List of general Geospatial Data Science Applications

Below you will find a collection of available online resources: 

### Geospatial Applications

- [ASF HyP3](https://hyp3-docs.asf.alaska.edu/). Alaska Satellite Facility's Hybrid Pluggable Processing Pipeline - Synthetic Aperture Radar.
- [Fatiando a Terra](https://www.fatiando.org/). Open-source Python Tools for Geophysics.
- [Felt](https://felt.com/). Online GIS and map-making platform. 
- [Google Earth Engine](https://code.earthengine.google.com/)
- [MS Planetary Computer](https://planetarycomputer.microsoft.com/)
- [OSGeo](https://www.osgeo.org/). The Open Source Geospatial Foundation.
- [Pangeo](https://pangeo.io/). A community platform for Big Data geoscience. ([Discourse group](https://discourse.pangeo.io/)).
- [Planet](https://www.planet.com/)
- [Planet Labs Data Tutorials](https://datainsight.arizona.edu/resources/planet-labs-data). UArizona Institute for Computation and Data-Enabled Insight. 
- [Project Pythia](https://projectpythia.org/). Education group for the [Pangeo Project](https://pangeo.io/)
- [Project Pythia: Cookbooks Gallery](https://cookbooks.projectpythia.org/)
- [Project Pythia: Resources](https://projectpythia.org/resource-gallery.html)
- [Sentinel Hub](https://www.sentinel-hub.com/). Sinergise (now owned by Planet).

## Geospatial Datasets 

- [GeoPlatform.gov](https://www.geoplatform.gov/). A Geospatial Platform initiative by the
[Federal Geographic Data Committee](https://www.fgdc.gov/)
- [Remote sensing datasets](https://github.com/satellite-image-deep-learning/remote-sensing-datasets)
- [STAC - SpatioTemporal Assets Catalogs](https://stacspec.org/en). The SpatioTemporal Asset Catalog (STAC) specification provides a common structure for describing and cataloging spatiotemporal assets.
- [STAC Index](https://www.stacindex.org/). Repository for STAC Catalogs, Collections, APIs, Software and Tools.


### Medium articles

- [How to Learn Geospatial Data Science in 2023](https://towardsdatascience.com/how-to-learn-geospatial-data-science-in-2023-441d8386284e). Mauricio Cordeiro. Towards Data Science, Medium.
- [3D Geospatial Data Integration with Python: The Ultimate Guide](https://towardsdatascience.com/3d-spatial-data-integration-with-python-7ef8ef14589a).  Florent Poux. Towards Data Science, Medium. 

### Other application examples:

- [Geospatial DuckDB](https://tech.marksblogg.com/duckdb-geospatial-gis.html).
- [Maxar's Open Satellite Feed](https://tech.marksblogg.com/maxar-open-data-free-satellite-imagery.html)
- [Sentinel-1 RTC data workflows with xarray](https://e-marshall.github.io/sentinel1_rtc/intro.html). Emma Marshall.
- [Using xarray to examine cloud-based glacier surface velocity data](https://e-marshall.github.io/itslive/intro.html). Emma Marshall.

***
Created: 08/18/2022;
Updated: 09/10/2024

Carlos Lizárraga.

