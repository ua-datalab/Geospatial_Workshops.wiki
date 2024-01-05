
<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/circuit_landscape.jpeg" width=400>

***

### tutorials

https://carpentries-incubator.github.io/geospatial-python/05-access-data.html

USGS Earth Explorer json API - https://m2m.cr.usgs.gov/

## Data Sources
NOAA

NEON

Nasa Earth Data

Earth Explorer

National Map

<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/national_map.jpg" width=150>

US Census Data

Data.gov

3DEP

National Hydrography

Open Topo

Geonadir

Open Aerial

AZGEO Data Hub

<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/azgeo_data_hub.png" width=150>

Pima County Geospatial Data Portal

https://opensourcegisdata.com/state/arizona.html



### Public Satellite Imagery

<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/nasa_fleet.jpg" width=800>

Sentinel 
Landsat
MODIS
GEDI
SWOT


### Commercial Satellite Imagery 
Planet Labs

Maxar

Capella Space (radar data)

Umbra Space (radar). The use STAC

Satellite Imagery Corporation

[Satellogic](https://satellogic.com/)

## Commercial Imagery Analytics Companies
Vibrant Planet

Space 4 Good 

Regrow

Descartes Labs

Chloris Geospatial

Earthshot Labs

Carbon Mapper

Sylvera

Renoster

Skoog

Boomitra

TreeSwift

Gaia AI





## Introduction

[**Earth science or geoscience**](https://en.wikipedia.org/wiki/Earth_science) includes all fields of natural science related to the planet Earth. This is a branch of science dealing with the physical, chemical, and biological complex constitutions and synergistic linkages. Earth science encompasses four main branches of study the [biosphere](https://en.wikipedia.org/wiki/Biosphere), the [hydrosphere](https://en.wikipedia.org/wiki/Hydrosphere), the  [atmosphere](https://en.wikipedia.org/wiki/Atmosphere), and the [lithosphere](https://en.wikipedia.org/wiki/Lithosphere), each of which is further broken down into more specialized fields.

[Python](https://www.python.org) is a widely used, open-source programming language. In Earth science, scientific programming languages like Python, help you speed up and automate lengthy tasks like selecting and downloading large datasets or performing repetitive calculations that you might otherwise have to do manually.

Depending on the type of scientific application sensor or measuring device, geoscience associated data is stored in many [formats and data types](https://gisgeography.com/gis-formats/). We need to be aware of this, so we can plan how to read data into our analysis environment.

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
* [**pooch**]. _Pooch_ is a data file downloader.  
* [**pystac**](https://pystac.readthedocs.io/en/stable/). _PySTAC_ is a library for working with [SpatioTemporal Asset Catalogs (_STAC_)](https://stacspec.org/en).
* [**stackstac**](https://pypi.org/project/stackstac/). Load a _STAC_ collection into xarray with dask.
* [**xarray**](https://docs.xarray.dev/en/stable/index.html). _Xarray_ is an open source project and Python package that introduces labels in the form of dimensions, coordinates, and attributes on top of raw NumPy-like arrays, which allows for more intuitive, more concise, and less error-prone user experience.
* [**xarray-spatial**](https://xarray-spatial.org). _Xarray-Spatial_ implements common raster analysis functions using Numba and provides an easy-to-install, easy-to-extend codebase for raster analysis.
* [**zarr**](https://zarr.readthedocs.io/en/stable/). _Zarr_ is a format for the storage of chunked, compressed, N-dimensional arrays.









## Command Line Tools

GDAL 

PDAL

LASTools

Whitebox Tools

Point Cloud Library

## Satellite Imagery
Capella Space - Synthetic Aperture Radar
Planet - multi-spectral, 
Sentinel and sentinel hub

## Spatial Analytics Platforms

* [Apache Sedona](https://sedona.apache.org/1.5.0/)
* [Earthmover](https://earthmover.io/)
* [Wherobots](https://wherobots.com/).

***

## Other References

*  [A course on Geographic Data Science](https://darribas.org/gds_course/content/home.html). University of Liverpool. Dani Arribas-Bel.
*  [An Introduction to Earth and Environmental Data Science](https://earth-env-data-science.github.io/intro.html). Ryan Abernathey.
* [Earth Lab](https://www.earthdatascience.org). Resources developed by [Earth Lab at University of Colorado](https://earthlab.colorado.edu), Boulder. The website contains, course lessons and blog posts related to earth data science.
*   [Geographic Data Science with Python](https://geographicdata.science/book/intro.html). Sergio J. Rey, Dani Arribas-Bel, Levi J. Wolf.
*  [Geospatial Data Science](https://github.com/mszell/geospatialdatascience). Michael Szell. University of Copenhagen.
*  [Introduction to Python for Geographic Data Analysis](https://pythongis.org/index.html). Henrikki Tenkan
en, Vuokko Heikinheimo & David Whipp.
*  [Introduction to Spatial Data Programming with Python](https://geobgu.xyz/py/index.html).  Michael Dorman. Department of Geography and Environmental Development, Ben-Gurion University of the Negev.
* [Jupyter Meets the Earth](https://jupytearth.org/index.html). 
* [Project Pythia](https://projectpythia.org). An education and training hub for the geoscientific Python community.
* [Spatial Data Management](https://geog-414.gishub.org/index.html). Qiusheng Wu. University of Tennessee, Knoxville.
*  [The Ultimate List of GIS Formats and Geospatial File Extensions](https://gisgeography.com/gis-formats/). GISGeography.

## List of general Geo-Data Science Applications

A collection of available online resources 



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

## Datasets 

- [GeoPlatform.gov](https://www.geoplatform.gov/). A Geospatial Platform initiative by the
[Federal Geographic Data Committee](https://www.fgdc.gov/)
- [Remote sensing datasets](https://github.com/satellite-image-deep-learning/remote-sensing-datasets)
- [STAC - SpatioTemporal Assets Catalogs](https://stacspec.org/en). The SpatioTemporal Asset Catalog (STAC) specification provides a common structure for describing and cataloging spatiotemporal assets.
- [STAC Index](https://www.stacindex.org/). Repository for STAC Catalogs, Collections, APIs, Software and Tools.


### Medium articles

- [How to Learn Geospatial Data Science in 2023](https://towardsdatascience.com/how-to-learn-geospatial-data-science-in-2023-441d8386284e). Mauricio Cordeiro. Towards Data Science, Medium.

### Other application examples:

- [Geospatial DuckDB](https://tech.marksblogg.com/duckdb-geospatial-gis.html).
- [Maxar's Open Satellite Feed](https://tech.marksblogg.com/maxar-open-data-free-satellite-imagery.html)
- [Sentinel-1 RTC data workflows with xarray](https://e-marshall.github.io/sentinel1_rtc/intro.html). Emma Marshall.
- [Using xarray to examine cloud-based glacier surface velocity data](https://e-marshall.github.io/itslive/intro.html). Emma Marshall.

***
Created: 08/18/2022;
Updated: 11/22/2023

Carlos Lizárraga.

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/4/4b/CC_BY-NC-SA.svg/800px-CC_BY-NC-SA.svg.png?20181117113353" width="150" height="50"/> [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)


[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)

